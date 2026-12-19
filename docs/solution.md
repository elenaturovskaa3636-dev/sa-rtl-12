# Модель решения

Используется выбранный в ОМ2 вариант C2: одно приложение возвратов и одна база данных. Расчет, управление исполнением, история и фоновая сверка находятся внутри приложения. В рамках недельного прототипа касса и кабинет оператора — два интерфейса одного приложения, а заказы, акции, лояльность и платежи заменены имитациями с подготовленными данными. Это упрощение реализации, а не изменение границ исходной архитектуры. Разделять расчет и исполнение на отдельные сервисы и очереди не нужно.

## 1. Контекст и контейнеры

Схемы из ОМ2

- [Контекст C1](../materials/diagrams/01-context-c1.png)
- [Выбранный вариант C2](../materials/diagrams/02-single-service-c2.png)
- [Альтернативный вариант C2](../materials/diagrams/03-split-services-c2.png)

```mermaid
flowchart TB
    Buyer["Покупатель"] --> Cashier["Кассир"]
    Cashier --> POS["Касса"]
    Support["Поддержка"] --> Office["Кабинет оператора"]
    Finance["Финансы"] --> Office
    POS -->|"I1: расчет, подтверждение, статус"| Service
    Office -->|"I2: история, сверка"| Service
    subgraph Boundary["Система возвратов — единое приложение"]
      Service["Расчет и исполнение; фоновая сверка"]
      DB[("База возвратов")]
      Service -->|"I8: чтение и запись"| DB
    end
    Service -->|"I3: заказ, резерв, итог"| Orders["Заказы"]
    Service -->|"I4: версия правил"| Promo["Акции"]
    Service -->|"I5: бонусные операции"| Loyalty["Лояльность"]
    Service -->|"I6: оплата и возврат"| Payment["Платежи"]
    Payment -.->|"I7: событие статуса"| Service
```

Сплошные связи I1–I6 и I8 — синхронные запросы с ответом. Пунктир I7 — асинхронное событие. Интернет-магазин из полной C1 ОМ2 сам не реализуется: его исторический заказ доступен по ссылке на имитацию системы заказов. В показе не нужно подключение к сети магазинов.

## 2. Интеграции

Интерфейсы ниже логические, реализация может быть обычными функциями внутри приложения. Важно, чтобы имитация внешнего сервиса имела собственное состояние и отвечала на повтор с тем же ключом прежним результатом.

| Связь | Данные запроса / ответ | Имитация для показа и поведение при отказе |
| --- | --- | --- |
| I1. Касса → сервис | quote(request_id, purchase_ref, items) → return_id, calc_version, суммы по позиции, expires_at, status; confirm(return_id, calc_version) → status; getStatus(return_id) | Повтор quote с теми же данными дает тот же результат; конфликт состава отклоняется. Повтор confirm читает статус, не создает новое задание |
| I2. Кабинет → сервис | history(return_id), reconcile(return_id) → расчет, операции, попытки, события, причина | История доступна по роли. Сверка запускает проверку текущего этапа, а не новый возврат |
| I3. Сервис → заказы | search(purchase_ref) → order_id, version, positions, discounts, links, history; reserve(operation_id, order_id, version, items, limits) → reservation_id, status; complete/release/getStatus(operation_id, reservation_id при наличии) → status | Seed заказа ORD-001. Резерв количества и лимитов атомарный, при конфликте версии или остатка — отказ. Фиксация обновляет остаток A и версию заказа. При неясном результате — сверка по ключу |
| I4. Сервис → акции | getRule(promotion_id, rule_version) → исторические условия | PROMO10/V1. При неизвестной версии автоматический расчет не выполняется |
| I5. Сервис → лояльность | getBonus(loyalty_ref, исходные bonus_op_id) → списания, начисления, срок и остатки; adjust(operation_id, loyalty_ref, restore, revoke, bonus_op_ids) → status; getStatus(operation_id) | Локальные операции SP-001, EA-001, EA-002. Применяется одна атомарная корректировка (+200 и -35 по разным исходным записям). Повтор прежнего operation_id возвращает результат; при отказе после выплаты — сверка только бонусного шага |
| I6. Сервис → платежи | getPayment(payment_ref) → paid_amount, currency, refundable_amount, status; refund(operation_id, payment_ref, amount) → принят/отказ/неизвестно; getStatus(operation_id) → status, status_version | Оплата PAY-001. Имитация может провести выплату и потерять ответ. Статус запрашивается по operation_id. Не создавать другой денежный ключ при неизвестном результате |
| I7. Платежи → сервис | event_id, operation_id, status, status_version, external_ref | В норме приходит успех; режим сбоя задерживает событие и позволяет доставить его повторно. Уникальный event_id; старые версии не меняют состояние, более ранний отказ не отменяет подтвержденный успех |
| I8. Сервис → база | снимок, расчет, возврат, задание, операция, попытка, событие, аудит | Запись подтверждения и задания одной транзакцией. Ключ внешней операции и попытка сохраняются до вызова. Если запись не удалась, вызов не выполняется |

Имитация должна иметь два режима: обычный успех и потеря ответа после фактического изменения своего локального состояния. Во втором режиме тест может отдельно доставить отложенное событие, доставить его повторно и отправить событие с более ранней версией. Эти действия доступны только в демонстрационной среде; обычный пользователь не меняет режимы и не отправляет платежные события вручную.

Источники достоверных данных (ОМ2): заказы — состав, исходные цены, скидки, история и резерв; акции — историческое правило; лояльность — бонусный счет и операции; платежи — факт оплаты и выплаты; сервис возвратов — расчет и состояние процесса. Связь чека и заказа берется из заказов/кассы. Неоднозначные совпадения не выбираются автоматически. В прототипе эти владельцы моделируются локальными имитациями.

## 3. Диаграмма последовательности

Схемы из ОМ2

- [Расчет](../materials/diagrams/04-calculation.png) ([PlantUML](../materials/diagrams/04-calculation.puml))
- [Исполнение](../materials/diagrams/05-execution.png) ([PlantUML](../materials/diagrams/05-execution.puml))
- [Сверка](../materials/diagrams/06-reconciliation.png) ([PlantUML](../materials/diagrams/06-reconciliation.puml))

```mermaid
sequenceDiagram
    actor K as Кассир
    participant C as Касса
    participant S as Сервис возвратов
    participant D as База
    participant O as Заказы
    participant A as Акции
    participant L as Лояльность
    participant P as Платежи
    K->>C: Выбрать CHK-001, A (1 шт.)
    C->>S: I1 quote(request_id, purchase_ref, items)
    S->>D: I8 Проверить request_id и состав
    D-->>S: Новая запись или прежний результат
    alt Повторный ключ
        S-->>C: Прежний расчет или конфликт состава
    else Новый расчет
        S->>O: I3 Поиск покупки, остатки и версия
        O-->>S: ORD-001, version=1, позиции, ссылки
        S->>A: I4 PROMO10, V1
        A-->>S: Историческое правило
        S->>L: I5 LOY-001, исходные операции
        L-->>S: Списания, начисления, сроки
        S->>P: I6 PAY-001
        P-->>S: Оплата 1240, остаток 1240
        alt Данные верны и действие разрешено
            S->>S: Проверить остатки, условие акции, рассчитать 700 / 200 / 35
            S->>D: I8 Сохранить снимок и расчет
            D-->>S: return_id, calc_version
            S-->>C: Расчет и срок подтверждения
            C-->>K: Показать суммы покупателю
        else Нет данных или правило не выполнено
            S->>D: I8 Записать причину
            S-->>C: Автоматический расчет недоступен
            C-->>K: Передать на проверку
        end
    end
```

После получения действительного расчета начинается отдельная часть того же пути.

```mermaid
sequenceDiagram
    actor K as Кассир
    participant C as Касса
    participant S as Сервис возвратов
    participant D as База
    participant O as Заказы
    participant P as Платежи
    participant L as Лояльность
    K->>C: Подтвердить согласованный расчет
    C->>S: I1 confirm(return_id, calc_version)
    S->>D: I8 Проверка версии и срока, однократное подтверждение и задание
    D-->>S: Новое задание / прежний статус / конфликт
    alt Новое действительное подтверждение
        S-->>C: В обработке
        S->>D: I8 Создать RESERVE и попытку
        S->>O: I3 reserve(operation_id, version, items, limits)
        O-->>S: reservation_id, status
        S->>D: I8 Записать результат резерва
        alt Резерв подтвержден и данные актуальны
            S->>D: I8 Создать MONEY и попытку
            S->>P: I6 refund(operation_id, PAY-001, 700)
            P-->>S: Принят / неизвестно / отказ
            S->>D: I8 Записать ответ
            opt Получено событие
                P-)S: I7 event_id, operation_id, status, version
                S->>D: I8 Сохранить событие, исключить дубль, обновить статус
            end
            alt Выплата подтверждена
                S->>D: I8 Создать BONUS и попытку
                S->>L: I5 adjust(operation_id, LOY-001, 200, 35, bonus_op_ids)
                L-->>S: status
                S->>D: I8 Записать результат BONUS
                alt Бонусы подтверждены
                    S->>D: I8 Создать COMPLETE и попытку
                    S->>O: I3 complete(operation_id, reservation_id, return_id)
                    O-->>S: status
                    S->>D: I8 Записать результат; завершить только при успехе
                else Бонусы не подтверждены
                    S->>D: I8 Ожидание / ручная проверка; выплату не повторять
                end
            else Выплата не подтверждена
                S->>D: I8 Сохранить этап, ждать сверку
            end
        else Резерв не подтвержден
            S->>D: I8 Сохранить причину; выплаты нет
        end
    else Повтор / конфликт
        S-->>C: Прежний статус или требуется новый расчет
    end
    C->>S: I1 getStatus(return_id)
    S->>D: I8 Чтение состояния
    D-->>S: Статус, суммы, причина
    S-->>C: Результат или ожидание
    C-->>K: Показать результат
```

Ответ «принят» не равен успешной денежной операции. При отсутствии события или неизвестном результате фоновый обработчик раз в 30 секунд запрашивает статус через I3/I5/I6 по сохраненному operation_id; уполномоченный оператор может запустить эту же проверку сразу через I2. После подтвержденного успеха возобновляется первый еще не выполненный этап. Если точно установлено, что операция не проведена и повтор допустим, она повторяется с прежним ключом. После 5 минут неизвестности или при окончательном отказе нужна ручная проверка. Если отказ точно произошел до любых необратимых операций, резерв снимается через отдельную операцию RELEASE; неизвестный результат снятия оставляет возврат на ручной проверке. После выплаты резерв не снимается до финальной фиксации.

## 4. Данные и связи

Схемы из ОМ2

- [Покупка и расчет](../materials/diagrams/07-purchase-erd.png)
- [Исполнение и аудит](../materials/diagrams/08-operations-erd.png)
- [Статусы возврата](../materials/diagrams/09-states.png)

Модель ОМ2 сохранена. Ниже схема логических сущностей для прототипа. Первичный ключ — PK, внешний — FK; денежные поля в копейках (целый тип) или DECIMAL, не float. Метки у связей обозначают кратность.

```mermaid
erDiagram
    PURCHASE ||--o{ PURCHASE_LINK : links
    PURCHASE ||--o{ PURCHASE_SNAPSHOT : captures
    PURCHASE_SNAPSHOT ||--|{ PURCHASE_ITEM : contains
    PURCHASE_ITEM ||--o{ APPLIED_DISCOUNT : has
    PURCHASE_SNAPSHOT ||--o{ RETURN : grounds
    RETURN ||--|{ RETURN_ITEM : contains
    PURCHASE_ITEM ||--o{ RETURN_ITEM : selected
    RETURN o|--o{ RETURN : previous
    RETURN ||--o{ OPERATION : executes
    OPERATION ||--o{ OPERATION_ATTEMPT : attempts
    OPERATION o|--o{ PAYMENT_EVENT : receives
    RETURN o|--o{ AUDIT : logs
```

| Сущность | Ключевые поля и типы |
| --- | --- |
| Purchase | purchase_id PK UUID/строка, order_ref unique строка |
| PurchaseLink | link_id PK UUID, purchase_id FK, source строка, external_ref строка; (source, external_ref) unique |
| PurchaseSnapshot | snapshot_id PK UUID, purchase_id FK, order_version int, payment_ref и loyalty_ref строки, currency строка, paid_amount деньги, source_payload JSON (исходные операции, сроки, условия и остатки), captured_at datetime |
| PurchaseItem | item_id PK UUID, snapshot_id FK, order_line_ref строка, quantity int, gross_amount и paid_amount деньги, spent_bonus и earned_bonus int |
| AppliedDiscount | discount_id PK UUID, item_id FK, promotion_ref, promo_code, discount_type, rule_version строки, amount деньги |
| Return | return_id PK UUID, snapshot_id FK, previous_return_id nullable FK, request_id unique UUID, request_hash строка, calc_version int, rule_set_version строка, status строка, money_amount деньги, restore_bonus и revoke_bonus int, reservation_ref nullable строка, expires_at и created_at datetime, confirmed_at nullable datetime, next_retry_at nullable datetime, reason nullable строка |
| ReturnItem | return_item_id PK UUID, return_id FK, item_id FK, snapshot_id FK, quantity int, money_amount деньги, restore_bonus и revoke_bonus int |
| Operation | operation_id PK UUID, return_id FK, kind строка (RESERVE, MONEY, BONUS, COMPLETE, RELEASE), status строка, external_ref nullable строка, status_version nullable int, payload JSON, next_retry_at nullable datetime |
| OperationAttempt | attempt_id PK UUID, operation_id FK, attempt_no int, started_at datetime, finished_at nullable datetime, result строка, error_code nullable строка |
| PaymentEvent | event_id PK строка, operation_id nullable FK, status строка, status_version nullable int, received_at datetime, payload JSON |
| Audit | audit_id PK UUID, return_id nullable FK, request_id nullable UUID, actor_ref строка, action строка, details JSON, created_at datetime |

При реализации допустимы технические имена таблиц в нижнем регистре. Снимок и расчет неизменяемы после подтверждения; новый расчет получает новый return_id, предыдущую ссылку и увеличенную версию. Минимум одна позиция на возврат. Составные FK (return_id, snapshot_id) и (item_id, snapshot_id) либо эквивалентное транзакционное ограничение не допускают позицию из другой покупки. Уникальны (snapshot_id, order_line_ref), (return_id, item_id), (return_id, kind), (operation_id, attempt_no). При повторном request_id проверяется хеш нормализованного состава. Остатки считаются по исходной покупке и order_line_ref, не по снимку. Для имитаций хранятся отдельно исходный заказ, резервы, результаты выплат и бонусных операций с уникальными operation_id; повтор вызова возвращает сохраненный результат. Все данные и журнал сохраняются при перезапуске.

Статусы операции: создана, отправлена, неизвестно, успешна, отклонена. Возврат имеет статусы из [task.md](task.md#5-статусы-и-права). Ноль выполненных необратимых операций и снятый резерв позволяют закрыть ошибку до выплаты; при частичном или неизвестном исполнении возврат нельзя пометить завершенным. Успех фиксируется только после подтверждения всех обязательных этапов.

В ОМ2 были C1, два варианта C2, PlantUML и полная модель данных; исходные материалы находятся в [предыдущей работе](../materials/RTL-12_OM1_OM2.docx). Для реализации недельного прототипа использовать текущие текстовые схемы и правила.
