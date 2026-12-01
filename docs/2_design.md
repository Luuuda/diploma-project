# РОЗДІЛ 2. ОБҐРУНТУВАННЯ АРХІТЕКТУРНИХ РІШЕНЬ ТА ПРОЄКТУВАННЯ СИСТЕМИ

Навігація: [SRS](srs.md) · [ADR-001](adr/0001-choice-of-technology.md) · [Розділ 1](1_analysis.md) · [README](README.md)

Розділ послідовно обґрунтовує архітектурний стиль (2.1), моделює систему за ієрархічною моделлю C4 (2.2–2.3), специфікує контур безпеки (2.4), контракти (2.5), сценарії використання (2.6), моделі даних (2.7) та підсумовує інтеграційний аудит (2.8). Архітектуру спроєктовано за ієрархічною моделлю C4 (Simon Brown) на основі вимог [SRS](srs.md). Діаграми описано кодом Mermaid.js (Diagrams-as-Code) і рендеряться безпосередньо в GitHub та PKM Workspace. Елементи позначено в нотації C4: тип (`Person`, `Software System`, `Container`, `Component`), технологія та відповідальність. Кожен зв'язок містить протокол взаємодії.

> Нотація: нативний синтаксис C4 у Mermaid (`C4Context`, `C4Container`, `C4Component`; елементи `Person`, `System`, `System_Ext`, `Container`, `ContainerDb`, `ContainerQueue`, `Component`). Розміщення задано порядком оголошення елементів (сітка по 4 в рядку), положення підписів зв'язків — директивами `UpdateRelStyle`. Діаграми однаково рендеряться в GitHub на екранах шириною від 1280 px.

---

---

## 2.1 Обґрунтування архітектурного стилю та патернів проєктування

### 2.1.1 Макрорівень: подієво-керована мікросервісна архітектура

**Обраний стиль.** EventMarket побудовано як подієво-керовану мікросервісну архітектуру з шістьма прикладними контейнерами (API Gateway, Catalog, Order, Inventory, Payment, Notification; C4 Рівень 2, підрозділ 2.2). Розподілена транзакція замовлення реалізується за патерном Choreography-based Saga через Apache Kafka (ADR-001). Синхронна взаємодія залишена лише там, де клієнтові потрібна негайна відповідь: SPA → API Gateway (REST/HTTPS), API Gateway → сервіси (gRPC) та Order Service → Catalog Service (gRPC, читання цін). Глибина синхронного ланцюга не перевищує двох мережевих викликів після шлюзу.

**Зв'язок стилю з NFR.** Вибір стилю зумовлений чотирма вимогами SRS, які модульний моноліт виконує гірше:

| Вимога SRS | Механізм, що її забезпечує | Числовий аргумент |
| --- | --- | --- |
| SRS-NFR-PERF-02: p95 ≤ 200 мс для `POST /v1/orders` при 500 RPS | Синхронний шлях завершується відповіддю `202 Accepted` після однієї транзакції PostgreSQL і одного gRPC-виклику до Catalog | Бюджет p95: шлюз (JWT, Rate Limiting) ≤ 15 мс, `BatchGetPrices` ≤ 40 мс (дедлайн 300 мс), транзакція `orders + outbox + idempotency_keys` ≤ 60 мс; резерв — 85 мс. Резервування, авторизація платежу та сповіщення не входять у цей бюджет |
| SRS-NFR-SCAL-01, SRS-NFR-SCAL-02: 1000 RPS у піку, приріст пропускної здатності ≥ 1,6 раза при подвоєнні реплік | Незалежне масштабування консюмерів через групи споживачів Kafka | Топіки Saga мають 12 партицій, тому кількість реплік консюмера масштабується лінійно до 12; HPA масштабує Inventory окремо від Catalog, бо їхні профілі навантаження різні (запис у Redis проти читання цін) |
| SRS-NFR-CONS-03: 0 втрачених подій | Transactional Outbox у кожному сервісі-видавці | Зміна стану і подія фіксуються одним `COMMIT`; Relay публікує з `acks=all`, тому аварійна зупинка між `COMMIT` і публікацією не втрачає подію |
| SRS-NFR-REL-01: ≤ 1 % помилок при зупинці pod | Відсутність тимчасової зв'язності (temporal coupling) між учасниками Saga | Зупинка Payment Service не блокує прийняття замовлень: події накопичуються в Kafka (retention 7 діб) і обробляються після відновлення |

**Ціна рішення та її контроль.** Мікросервіси вводять три ризики, які архітектура приймає явно:

1. **Eventual Consistency.** Між відповіддю `202` і кінцевим статусом замовлення існує вікно, у якому покупець бачить `PENDING`. Вікно обмежене SRS-NFR-PERF-04 (p95 ≤ 3 с), а інваріанти, які не можуть бути «згодом узгодженими», забезпечуються атомарно в межах одного сервісу: відсутність перепродажу — Lua-скриптом Redis (SRS-NFR-CONS-01), відсутність подвійного списання — унікальним `payments.order_id` і ключем ідемпотентності провайдера, що дорівнює `order_id` (SRS-NFR-CONS-02). Зависання Saga обмежує TTL резерву 15 хв, після якого замовлення скасовується з причиною `RESERVATION_EXPIRED`.
2. **Каскадні збої.** Кожен синхронний виклик має дедлайн (Order → Catalog — 300 мс) і Circuit Breaker (`sony/gobreaker`: Open при частці помилок ≥ 50 % у вікні 20 запитів, Half-Open через 30 с; SRS-NFR-REL-04). Якщо Catalog недоступний, Order Service за ≤ 1 мс повертає `503` з `Retry-After` замість утримання з'єднань, тому пул горутин і з'єднань PostgreSQL не вичерпується. Асинхронні виклики повторюються до 5 разів (100 мс × 2ⁿ, jitter ±20 %) і передаються в Dead Letter Topic, тому «отруєне» повідомлення не блокує партицію.
3. **Single Point of Failure.** Stateless-сервіси мають не менше 2 реплік; Kafka — 3 брокери з `replication.factor=3` і `min.insync.replicas=2`, тобто кластер витримує втрату одного брокера без втрати запису. PostgreSQL і Redis у прототипі працюють в одному екземплярі, що є свідомо прийнятим SPOF: для PostgreSQL задано RPO ≤ 5 хв і RTO ≤ 30 хв (SRS-NFR-REL-05), стан Redis відновлюється з Inventory DB, а розбіжність контролює метрика `inventory_drift_items` (SRS-NFR-CONS-04). Перехід на реплікацію (Patroni, Redis Sentinel) винесено за межі прототипу через ресурсний бюджет.

**Ресурсний бюджет (FinOps).** Обмеження CON-05 (8 vCPU, 16 GiB RAM) не дозволяє розгорнути окремий кластер PostgreSQL для кожного сервісу. Тому принцип «база даних на сервіс» реалізовано як окрему базу даних і окрему роль PostgreSQL для кожного сервісу в одному екземплярі СУБД: роль `order_svc` не має прав на `inventory_db`, отже ізоляція схем зберігається, а накладні витрати — ні. Оцінка пам'яті: 12 pod прикладних сервісів × 256 MiB = 3 GiB; Kafka 3 × 2 GiB = 6 GiB; PostgreSQL 2 GiB; Redis (2 екземпляри) 0,75 GiB; Keycloak 1 GiB; Prometheus, Grafana, Jaeger і OpenTelemetry Collector разом 2 GiB. Сумарно ≈ 14,75 GiB, що вкладається в 16 GiB із запасом 1,25 GiB.

**Чому хореографія, а не оркестрація.** Saga має три учасники й лінійний потік подій, тому оркестратор додав би окремий stateful-компонент і ще одну точку відмови без зменшення кількості подій. Недолік хореографії — складність простежити стан розподіленої транзакції — компенсується `trace_id` у кожному повідомленні (W3C Trace Context, SRS-NFR-OBS-01) і таблицею `order_status_history`. Критерій перегляду рішення: поява четвертого учасника Saga або гілок, що залежать від результатів кількох кроків, — тоді оркестрація оформлюється окремим ADR.

**Відхилені альтернативи.** Модульний моноліт виконав би SRS-NFR-PERF-02 простіше, але не дає незалежного масштабування Inventory і змушує розгортати всю систему при зміні одного модуля. Синхронна оркестрація через REST створює ланцюг Order → Inventory → Payment, у якому Latency складається, а відмова провайдера платежів блокує прийняття замовлень, що суперечить SRS-NFR-REL-01.

### 2.1.2 Мікрорівень: патерни коду критичних сервісів

Внутрішня структура сервісів відповідає Clean Architecture (Ports and Adapters). Нижче перелічено патерни Order Service (C4 Рівень 3, підрозділ 2.3) і проблему зв'язності, яку розв'язує кожен із них.

| Патерн | Реалізація в коді | Яку проблему зв'язності розв'язує |
| --- | --- | --- |
| Ports and Adapters + Dependency Inversion | Інтерфейси `PriceProvider`, `UnitOfWork`, `OrderReader` у пакеті `application/port`; адаптери в `adapter/out`. Правило «domain та application не імпортують `pgx`, `grpc`, `sarama`» перевіряє `depguard` у golangci-lint | Залежність бізнес-логіки від драйверів БД і брокера. Use case тестується з фейковими портами без Testcontainers |
| Aggregate (DDD) | `Order` інкапсулює позиції, суму і скінченний автомат статусів; методи `Confirm()`, `Cancel(reason)` повертають помилку для недопустимого переходу | Розпорошення інваріантів (SRS-FUN-11) між обробниками; інваріант перевіряється в одному місці |
| Unit of Work | `pgx Unit of Work` відкриває одну транзакцію на команду і передає її репозиторіям через `context`; у межах транзакції записуються `orders`, `order_items`, `outbox`, `idempotency_keys` або `processed_events` | Подвійний запис (Dual Write) у БД і брокер; часткова фіксація змін |
| Repository (лише читання) | Порт `OrderReader` з методами `GetByIDForOwner(ctx, orderID, customerID)` та `ListByOwner(ctx, customerID, cursor, limit)` | Розкид SQL по обробниках; власник замовлення входить у сигнатуру методу, тому запит без `customer_id` неможливо написати (OWASP API1 BOLA) |
| Transactional Outbox + Idempotent Consumer | Таблиці `outbox` та `processed_events`; Outbox Relay Worker (`FOR UPDATE SKIP LOCKED`, пакет 100) | Тимчасова зв'язність із Kafka і повторна доставка at-least-once |
| Розділення команд і запитів (без повного CQRS) | Окремі компоненти `CreateOrder Use Case` (запис) і `Order Query Handler` (читання) над однією схемою PostgreSQL | Зміна моделі читання не зачіпає інваріанти запису. Повний CQRS з окремим сховищем читання не застосовано: 500 RPS читання обслуговує індекс `(customer_id, created_at DESC)`, а окреме сховище додало б ще одне джерело Eventual Consistency |
| Dependency Injection (конструкторна) | Усі залежності створюються в composition root (`cmd/order/main.go`) і передаються через конструктори; DI-контейнер не використовується | Приховані глобальні залежності. Пули `pgxpool.Pool` і клієнти gRPC існують в одному екземплярі на процес, але не є глобальними Singleton-змінними, тому тести створюють власні екземпляри |
| Strategy | У Catalog Service інтерфейс `PriceConverter` має реалізації для UAH (без конвертації) та EUR/USD (курс НБУ на `rate_date`) | Розгалуження `switch currency` у бізнес-логіці; нова валюта додається новою реалізацією без зміни use case |
| Circuit Breaker, Retry з backoff | `sony/gobreaker` у Catalog gRPC Client і клієнті платіжного провайдера; Retry / DLT Handler у консюмерах | Каскадні збої та «шторм повторів» при відмові залежності |

**Залишкова зв'язність.** Патерни не усувають дві форми зв'язності, які контролюються інструментально: зв'язність за схемою подій (Protobuf-схеми реєструються в Schema Registry з режимом `BACKWARD`, несумісна зміна блокує CI; SRS-NFR-QUAL-02) і зв'язність за даними цін (Order Service зберігає знімок ціни в `order_items.unit_price_minor`, тому зміна ціни після прийняття замовлення не змінює його суму).

### 2.1.3 Архітектурні рішення (Architecture Decision Records)

| ADR | Рішення | Статус | Вимоги-драйвери |
| --- | --- | --- | --- |
| ADR-001 | Apache Kafka (KRaft) як брокер подій замість RabbitMQ і NATS JetStream | Approved | SRS-NFR-REL-02, SRS-NFR-SCAL-02, SRS-NFR-CONS-03, SRS-FUN-13 |

Контейнер Apache Kafka на діаграмі Рівня 2 та компоненти Outbox Relay Worker і Saga Event Consumer на діаграмі Рівня 3 реалізують рішення ADR-001.

---

## 2.2 Контекстне та контейнерне моделювання системи (C4 Model: Levels 1–2)

<a id="c4-level1"></a>

### 2.2.1 C4 Рівень 1. System Context Diagram

```mermaid
%%{init: {"c4": {"width": 165, "c4ShapeMargin": 60, "diagramMarginX": 20}}}%%
C4Context
    title C4 Рівень 1. System Context — EventMarket

    Person(customer, "Покупець", "Переглядає каталог, створює замовлення, отримує сповіщення")
    Person(catalogManager, "Менеджер каталогу", "Веде товари та регіональні ціни")
    Person(warehouseOperator, "Оператор складу", "Поповнює та коригує залишки")

    Person(sre, "Інженер експлуатації (SRE)", "Моніторить метрики, траси, Dead Letter Topic")
    System(eventMarket, "EventMarket", "Подієво-орієнтована мікросервісна платформа обробки замовлень маркетплейсу")
    System_Ext(fxProvider, "Джерело курсів валют", "API НБУ: курси UAH / EUR / USD, 1 раз на добу")
    System_Ext(paymentProvider, "Платіжний провайдер", "Емуляція PSP: авторизація та повернення платежів")
    System_Ext(mailProvider, "Поштовий сервіс", "SMTP-провайдер (Mailpit у тестовому середовищі)")

    Rel(customer, eventMarket, "Каталог, замовлення, статус", "REST/HTTPS, JSON")
    Rel(catalogManager, eventMarket, "Керування товарами й цінами", "REST/HTTPS, JSON")
    Rel(warehouseOperator, eventMarket, "Керування залишками", "REST/HTTPS, JSON")
    Rel(sre, eventMarket, "Моніторинг", "HTTPS")
    Rel(eventMarket, fxProvider, "Курси валют", "REST/HTTPS")
    Rel(eventMarket, paymentProvider, "Авторизація / повернення платежу", "REST/HTTPS, JSON")
    Rel(eventMarket, mailProvider, "Email-сповіщення", "SMTP + STARTTLS")

    UpdateRelStyle(customer, eventMarket, $offsetX="-45", $offsetY="0")
    UpdateRelStyle(catalogManager, eventMarket, $offsetX="0", $offsetY="30")
    UpdateRelStyle(sre, eventMarket, $offsetX="-15", $offsetY="0")
    UpdateRelStyle(eventMarket, fxProvider, $offsetX="-30", $offsetY="0")
    UpdateRelStyle(eventMarket, paymentProvider, $offsetX="0", $offsetY="-40")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

#### Опис вузлів і зв'язків

| Вузол | Тип C4 | Роль | Протокол взаємодії | Вимоги |
| --- | --- | --- | --- | --- |
| Покупець | Person | Перегляд каталогу, створення замовлення, перевірка статусу | REST/HTTPS, JSON | [SRS-FUN-04](srs.md#srs-fun-04), [SRS-FUN-08](srs.md#srs-fun-08), [SRS-FUN-10](srs.md#srs-fun-10) |
| Менеджер каталогу | Person | Ведення товарів і регіональних цін | REST/HTTPS, JSON | [SRS-FUN-07](srs.md#srs-fun-07) |
| Оператор складу | Person | Поповнення та коригування залишків | REST/HTTPS, JSON | [SRS-FUN-17](srs.md#srs-fun-17) |
| Інженер експлуатації (SRE) | Person | Моніторинг метрик, трас, Dead Letter Topic | HTTPS (Grafana, Jaeger) | [SRS-NFR-OBS-01](srs.md#srs-nfr-obs-01), [SRS-NFR-OBS-02](srs.md#srs-nfr-obs-02) |
| EventMarket | Software System | Прийняття замовлень та узгодження стану замовлень, залишків і платежів | — | [SRS, розд. 2](srs.md#2-контекст-системи-system-context) |
| Платіжний провайдер | Software System, Ext | Авторизація та повернення платежів (емуляція) | REST/HTTPS, JSON | [SRS-FUN-18](srs.md#srs-fun-18), [SRS-FUN-19](srs.md#srs-fun-19) |
| Джерело курсів валют (API НБУ) | Software System, Ext | Офіційні курси UAH/EUR/USD | REST/HTTPS, JSON | [SRS-FUN-05](srs.md#srs-fun-05) |
| Поштовий сервіс | Software System, Ext | Доставка email-сповіщень | SMTP + STARTTLS | [SRS-FUN-25](srs.md#srs-fun-25) |

<a id="c4-level2"></a>

### 2.2.2 C4 Рівень 2. Container Diagram (бізнес-потік)

```mermaid
%%{init: {"c4": {"width": 165, "c4ShapeMargin": 60, "diagramMarginX": 20}}}%%
C4Container
    title C4 Рівень 2. Container Diagram — EventMarket

    Person(customer, "Користувачі", "Ролі: customer, catalog_manager, warehouse_operator")

    System_Boundary(em, "EventMarket") {
        Container(spa, "Web SPA", "React, TypeScript", "Демонстраційний клієнт")
        Container(idp, "Identity Provider", "Keycloak, OIDC", "Видача JWT RS256, ролі RBAC")
        ContainerDb(gwRedis, "Rate Limit Store", "Redis", "Стан Token Bucket")
        ContainerDb(invDb, "Inventory DB", "PostgreSQL", "reservations, outbox")

        Container(ingress, "Ingress Controller", "NGINX Ingress", "Термінація TLS, маршрутизація /v1 та /auth")
        Container(gateway, "API Gateway", "Go, Gin", "Перевірка JWT, маршрутизація, Rate Limiting")
        Container(inventory, "Inventory Service", "Go, gRPC", "Резервування залишків")
        ContainerDb(invRedis, "Stock Store", "Redis", "Залишки, Lua-скрипти")

        Container(catalog, "Catalog Service", "Go, gRPC", "Товари, регіональні ціни, курси")
        Container(order, "Order Service", "Go, gRPC", "Замовлення, ініціація Saga, Outbox")
        Container(sp1, " ", " ", " ")
        Container(sp2, " ", " ", " ")

        Container(sp3, " ", " ", " ")
        ContainerDb(orderDb, "Order DB", "PostgreSQL", "orders, outbox, processed_events")
        ContainerQueue(kafka, "Apache Kafka", "KRaft, 3 брокери", "Топіки Saga та DLT; RF=3, SASL_SSL")
        ContainerDb(notifDb, "Notification DB", "PostgreSQL", "Статус доставки")

        ContainerDb(catalogDb, "Catalog DB", "PostgreSQL", "Товари, ціни, курси")
        ContainerDb(paymentDb, "Payment DB", "PostgreSQL", "payments, outbox")
        Container(payment, "Payment Service", "Go", "Авторизація та повернення платежів")
        Container(notification, "Notification Service", "Go", "Сповіщення uk / en")

    }

    Boundary(ext, "Зовнішні системи", "External") {
        Container(sp4, " ", " ", " ")
        System_Ext(fxProvider, "API НБУ", "Курси валют")
        System_Ext(paymentProvider, "Платіжний провайдер", "Емуляція PSP")
        System_Ext(mailProvider, "SMTP-провайдер", "Доставка email")
    }

    Rel(customer, spa, "Використовує", "HTTPS")
    Rel(spa, ingress, "API, вхід", "HTTPS")
    Rel(ingress, gateway, "/v1/*", "HTTP/1.1")
    Rel(ingress, idp, "Вхід: Code + PKCE", "OIDC/HTTP")
    Rel(gateway, idp, "Отримання JWKS", "HTTPS")
    Rel(gateway, gwRedis, "Ліміти", "RESP/TCP")
    Rel(gateway, catalog, "Каталог, ціни", "gRPC/HTTP2")
    Rel(gateway, order, "Замовлення", "gRPC/HTTP2")
    Rel(gateway, inventory, "Залишки", "gRPC/HTTP2")
    Rel(order, catalog, "Ціни", "gRPC/HTTP2")
    Rel(catalog, catalogDb, "Читання/запис", "SQL/TCP")
    Rel(order, orderDb, "Замовлення + outbox", "SQL/TCP")
    Rel(inventory, invRedis, "Резервування", "RESP/TCP, EVALSHA")
    Rel(inventory, invDb, "Резерви + outbox", "SQL/TCP")
    BiRel(order, kafka, "Події Saga", "Kafka/TCP")
    BiRel(inventory, kafka, "Події Saga", "Kafka/TCP")
    BiRel(payment, kafka, "Події Saga", "Kafka/TCP")
    Rel(kafka, notification, "Статуси", "Kafka/TCP")
    Rel(notification, notifDb, "Доставка", "SQL/TCP")
    Rel(payment, paymentDb, "Платежі + outbox", "SQL/TCP")
    Rel(catalog, fxProvider, "Курси валют", "REST/HTTPS")
    Rel(payment, paymentProvider, "Авторизація / повернення", "REST/HTTPS")
    Rel(notification, mailProvider, "Надсилання листа", "SMTP + STARTTLS")

    UpdateElementStyle(sp1, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp2, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp3, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp4, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")

    UpdateRelStyle(ingress, gateway, $offsetX="-30", $offsetY="0")
    UpdateRelStyle(gateway, inventory, $offsetX="-30", $offsetY="0")
    UpdateRelStyle(order, catalog, $offsetX="-30", $offsetY="0")
    UpdateRelStyle(inventory, invRedis, $offsetX="0", $offsetY="80")
    UpdateRelStyle(inventory, kafka, $offsetX="0", $offsetY="40")
    UpdateRelStyle(payment, paymentDb, $offsetX="0", $offsetY="60")
    UpdateRelStyle(catalog, fxProvider, $offsetX="-30", $offsetY="0")

    UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```

#### Опис контейнерів

| Контейнер | Технологія | Відповідальність | Вимоги | Рішення |
| --- | --- | --- | --- | --- |
| <a id="container-web-spa"></a>Web SPA | React, TypeScript | Демонстраційний клієнт; отримує токен за OIDC Authorization Code + PKCE | [SRS-NFR-SEC-01](srs.md#srs-nfr-sec-01) | — |
| <a id="container-ingress"></a>Ingress Controller | NGINX Ingress | Термінація TLS 1.2+, єдина вхідна точка кластера | [SRS-NFR-SEC-02](srs.md#srs-nfr-sec-02) | — |
| <a id="container-identity-provider"></a>Identity Provider | Keycloak (OIDC) | Видача JWT (RS256, TTL ≤ 15 хв), ролі `customer`, `catalog_manager`, `warehouse_operator` | [SRS-NFR-SEC-01](srs.md#srs-nfr-sec-01) | — |
| <a id="container-api-gateway"></a>API Gateway | Go, Gin | Перевірка JWT за JWKS, маршрутизація `/v1/*`, Rate Limiting (Token Bucket у Redis) | [SRS-FUN-01](srs.md#srs-fun-01), [SRS-FUN-02](srs.md#srs-fun-02), [SRS-FUN-03](srs.md#srs-fun-03) | — |
| <a id="container-catalog-service"></a>Catalog Service + Catalog DB | Go, gRPC; PostgreSQL | Товари, регіональні ціни, курси; gRPC-читання цін для Order Service (окремий gRPC-метод читання цін без зміни даних) | [SRS-FUN-04…07](srs.md#srs-fun-04), [SRS-NFR-PERF-03](srs.md#srs-nfr-perf-03) | — |
| <a id="container-order-service"></a>Order Service + Order DB | Go, gRPC; PostgreSQL | Життєвий цикл замовлення, ініціація Saga, Transactional Outbox, Idempotency-Key | [SRS-FUN-08…13](srs.md#srs-fun-08), [SRS-FUN-21](srs.md#srs-fun-21), [SRS-NFR-PERF-02](srs.md#srs-nfr-perf-02) | [ADR-001](adr/0001-choice-of-technology.md) |
| <a id="container-inventory-service"></a>Inventory Service + Stock Store + Inventory DB | Go, gRPC; Redis; PostgreSQL | Атомарне резервування Lua-скриптом, TTL резерву, синхронізація з PostgreSQL | [SRS-FUN-14…17](srs.md#srs-fun-14), [SRS-NFR-CONS-01](srs.md#srs-nfr-cons-01), [SRS-NFR-CONS-04](srs.md#srs-nfr-cons-04) | — |
| <a id="container-payment-service"></a>Payment Service + Payment DB | Go; PostgreSQL | Авторизація і повернення платежів, Circuit Breaker, ключ ідемпотентності `order_id` | [SRS-FUN-18…20](srs.md#srs-fun-18), [SRS-NFR-CONS-02](srs.md#srs-nfr-cons-02) | — |
| <a id="container-notification-service"></a>Notification Service + Notification DB | Go; PostgreSQL | Локалізовані сповіщення uk/en, дедуплікація за `event_id` | [SRS-FUN-25](srs.md#srs-fun-25) | — |
| <a id="container-kafka"></a>Apache Kafka | KRaft, 3 брокери | Топіки `order.events`, `inventory.events`, `payment.events`, `*.dlt`; ключ партиціонування `order_id`; ≥ 12 партицій | [SRS-FUN-22…24](srs.md#srs-fun-22), [SRS-NFR-REL-02](srs.md#srs-nfr-rel-02), [SRS-NFR-SCAL-02](srs.md#srs-nfr-scal-02) | [ADR-001](adr/0001-choice-of-technology.md) |
| Rate Limit Store | Redis | Стан Token Bucket; ізольований від Stock Store | [SRS-FUN-03](srs.md#srs-fun-03) | — |

#### Протоколи взаємодії

| Від → До | Протокол | Призначення |
| --- | --- | --- |
| Користувачі → Web SPA | HTTPS | Завантаження клієнта |
| Web SPA → Ingress Controller | REST / HTTPS (TLS 1.2+), JSON; OIDC | Виклики `/v1/*` з токеном `Authorization: Bearer`; вхід через `/auth/*` |
| Ingress Controller → API Gateway | HTTP/1.1 (у межах кластера) | Проксування `/v1/*` після термінації TLS |
| Ingress Controller → Identity Provider | OIDC / HTTP (у межах кластера) | Вхід за Authorization Code + PKCE |
| API Gateway → Identity Provider | HTTPS | Отримання та кешування JWKS |
| API Gateway → Rate Limit Store | RESP / TCP | Атомарне списання токенів bucket |
| API Gateway → Catalog / Order / Inventory | gRPC / HTTP2 | Синхронні команди та запити; передача `Idempotency-Key` і `traceparent` у metadata |
| Order Service → Catalog Service | gRPC / HTTP2 | Читання актуальних цін (лише читання) |
| Сервіси → власні БД | SQL / TCP (pgx) | Локальні ACID-транзакції, таблиці `outbox` і `processed_events` |
| Inventory Service → Stock Store | RESP / TCP (`EVALSHA`) | Атомарне резервування |
| Order / Inventory / Payment ↔ Kafka | Kafka protocol / TCP, SASL_SSL | Публікація подій relay-процесом, споживання подій Saga |
| Kafka → Notification Service | Kafka protocol / TCP, SASL_SSL | Події зміни статусу замовлення |
| Payment Service → Платіжний провайдер | REST / HTTPS | Авторизація та повернення |
| Catalog Service → API НБУ | REST / HTTPS | Курси валют |
| Notification Service → SMTP-провайдер | SMTP + STARTTLS | Надсилання листа |

**Потік Saga (choreography).** `OrderCreated` (Order) → `InventoryReserved` / `InventoryRejected` (Inventory) → `PaymentAuthorized` / `PaymentFailed` (Payment) → `OrderConfirmed` / `OrderCancelled` (Order). Компенсації: `InventoryReleased`, `PaymentRefunded`. Центральний координатор відсутній: кожен сервіс реагує на події зі свого топіка-джерела ([SRS-FUN-21](srs.md#srs-fun-21), [SRS-FUN-22](srs.md#srs-fun-22)).

<a id="c4-level2-infra"></a>

### 2.2.3 C4 Рівень 2. Інфраструктура подій і спостережуваність

```mermaid
%%{init: {"c4": {"width": 165, "c4ShapeMargin": 60, "diagramMarginX": 20}}}%%
C4Container
    title C4 Рівень 2 (доповнення). Інфраструктура подій і спостережуваність

    Person(sre, "Інженер експлуатації (SRE)", "Моніторинг, алерти, розбір DLT")

    System_Boundary(em, "EventMarket") {
        ContainerDb(jaeger, "Jaeger", "Tracing backend", "Траси Saga")
        Container(grafana, "Grafana", "Dashboards", "Latency, throughput, lag, DLT")
        ContainerDb(prometheus, "Prometheus + Alertmanager", "TSDB", "Метрики, алерти lag і DLT")
        Container(exporter, "Kafka Exporter", "Prometheus exporter", "Метрики consumer lag")

        Container(sp1, " ", " ", " ")
        Container(otel, "OpenTelemetry Collector", "OTLP", "Прийом і маршрутизація телеметрії")
        Container(services, "Go-сервіси", "Gateway, Catalog, Order, Inventory, Payment, Notification", "Публікація подій, експорт телеметрії")
        ContainerQueue(kafka, "Apache Kafka", "KRaft, 3 брокери", "RF=3, min.insync.replicas=2, SASL_SSL")

        Container(sp2, " ", " ", " ")
        Container(sp3, " ", " ", " ")
        Container(registry, "Schema Registry", "Protocol Buffers", "Сумісність схем BACKWARD")
        Container(sp4, " ", " ", " ")
    }

    Rel(services, kafka, "Події", "Kafka/TCP")
    Rel(services, registry, "Схеми подій", "REST/HTTPS")
    Rel(exporter, kafka, "Offset", "Kafka/TCP")
    Rel(services, otel, "Траси, метрики", "OTLP/gRPC :4317")
    Rel(otel, jaeger, "Траси", "OTLP/gRPC")
    Rel(otel, prometheus, "Метрики", "HTTP")
    Rel(prometheus, exporter, "Scrape /metrics", "HTTP")
    Rel(grafana, prometheus, "PromQL", "HTTP")
    Rel(grafana, jaeger, "Запити трас", "HTTP")
    Rel(sre, grafana, "Дашборди, алерти", "HTTPS")

    UpdateElementStyle(sp1, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp2, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp3, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp4, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")

    UpdateRelStyle(services, kafka, $offsetX="-30", $offsetY="0")
    UpdateRelStyle(services, otel, $offsetX="0", $offsetY="80")
    UpdateRelStyle(prometheus, exporter, $offsetX="0", $offsetY="60")
    UpdateRelStyle(grafana, jaeger, $offsetX="-30", $offsetY="0")

    UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```

| Контейнер | Відповідальність | Протокол | Вимоги |
| --- | --- | --- | --- |
| Schema Registry | Реєстр схем подій Protocol Buffers, перевірка сумісності `BACKWARD` | REST / HTTPS | [SRS-NFR-QUAL-02](srs.md#srs-nfr-qual-02) |
| OpenTelemetry Collector | Прийом трас і метрик від сервісів, маршрутизація до Jaeger і Prometheus | OTLP / gRPC :4317 | [SRS-NFR-OBS-01](srs.md#srs-nfr-obs-01) |
| Kafka Exporter | Метрики consumer lag для Prometheus | Kafka / TCP; HTTP `/metrics` | [SRS-NFR-SCAL-01](srs.md#srs-nfr-scal-01) |
| Prometheus + Alertmanager | Зберігання метрик, алерти lag > 5 000 і приросту DLT | HTTP | [SRS-NFR-OBS-02](srs.md#srs-nfr-obs-02) |
| Jaeger | Зберігання трас, вимірювання тривалості Saga | OTLP / gRPC | [SRS-NFR-PERF-04](srs.md#srs-nfr-perf-04) |
| Grafana | Дашборди Latency, throughput, consumer lag, розмір DLT | HTTPS | [SRS-NFR-OBS-01](srs.md#srs-nfr-obs-01) |

---

<a id="c4-level3"></a>

---

## 2.3 Компонентне моделювання та опис серверного ядра (C4 Model: Level 3)

### 2.3.1 Діаграма компонентів Order Service

**Обраний сервіс:** Order Service ([C4 Container](#container-order-service)) — ініціатор Saga, власник Transactional Outbox і єдиний сервіс, що знаходиться на синхронному критичному шляху прийняття замовлення ([SRS-NFR-PERF-02](srs.md#srs-nfr-perf-02)). Внутрішня структура відповідає Clean Architecture: залежності спрямовані до доменного ядра, інфраструктурні адаптери реалізують порти (Go-інтерфейси) і впроваджуються через конструктори (Dependency Injection у `main`, composition root).

```mermaid
%%{init: {"c4": {"width": 145, "c4ShapeMargin": 45, "diagramMarginX": 15}}}%%
C4Component
    title C4 Рівень 3. Component Diagram — Order Service (Go, Clean Architecture)

    Container(otel, "OpenTelemetry Collector", "OTLP", "Телеметрія")
    Container(catalog, "Catalog Service", "Go, gRPC", "Ціни")
    Container(sp1, " ", " ", " ")
    Container(sp2, " ", " ", " ")
    Container(gateway, "API Gateway", "Go, Gin", "Вхідні запити CreateOrder / GetOrder")

    Container_Boundary(svc, "Order Service") {
        Component(telemetry, "Telemetry", "OpenTelemetry SDK, slog", "Траси, метрики, журнал без PII")
        Component(sp3, " ", " ", " ")
        Component(sp4, " ", " ", " ")
        Component(errorMapper, "Global Error Handler", "Recovery interceptor", "panic і доменні помилки → gRPC status")
        Component(grpcServer, "gRPC Server", "grpc-go", "CreateOrder, GetOrder, ListOrders")

        Component(sp5, " ", " ", " ")
        Component(catClient, "Catalog gRPC Client", "grpc-go", "Timeout 300 мс, Circuit Breaker")
        Component(createUC, "CreateOrder Use Case", "Application", "PENDING + OrderCreated в одній транзакції")
        Component(validationIc, "Validation Interceptor", "protovalidate", "Валідація DTO, Idempotency-Key")
        Component(authIc, "Auth Interceptor", "gRPC middleware", "Перевірка JWT, sub і ролей (Guard)")

        Component(sp6, " ", " ", " ")
        Component(portPrice, "PriceProvider", "Port, Go interface", "Актуальні ціни")
        Component(aggregate, "Order Aggregate", "Domain", "Інваріанти, машина станів")
        Component(portUow, "UnitOfWork", "Port, Go interface", "Транзакція: orders, outbox, processed_events")
        Component(getQ, "Order Query Handler", "Application", "GetOrder, ListOrders з перевіркою власника")

        Component(sp7, " ", " ", " ")
        Component(idemGuard, "Idempotency Guard", "Inbound", "Пропуск оброблених event_id")
        Component(sagaH, "Saga Reaction Handler", "Application", "CONFIRMED / CANCELLED, компенсації")
        Component(txm, "pgx Unit of Work", "pgx", "BEGIN / COMMIT, репозиторії в транзакції")
        Component(portRepo, "OrderReader", "Port, Go interface", "Читання замовлень")

        Component(consumer, "Saga Event Consumer", "IBM/sarama ConsumerGroup", "inventory.events, payment.events")
        Component(retryDlt, "Retry / DLT Handler", "Inbound", "Backoff 100 мс × 2^n, 5 спроб")
        Component(sp8, " ", " ", " ")
        Component(sp9, " ", " ", " ")
        Component(pgRepo, "PostgreSQL Reader", "pgx", "Реалізація OrderReader")

        Component(sp10, " ", " ", " ")
        Component(producer, "Kafka Producer", "IBM/sarama", "Idempotent, acks=all, key=order_id")
        Component(relay, "Outbox Relay Worker", "goroutine", "FOR UPDATE SKIP LOCKED, пакет 100")
        Component(sp11, " ", " ", " ")
        Component(sp12, " ", " ", " ")

    }

    Boundary(ext, "Залежності сервісу", "Containers") {
        ContainerQueue(kafka, "Apache Kafka", "KRaft", "order.events, *.dlt")
        Container(sp13, " ", " ", " ")
        ContainerDb(orderDb, "Order DB", "PostgreSQL", "orders, outbox, processed_events")
    }

    Rel(gateway, grpcServer, "Команди й запити", "gRPC/HTTP2")
    Rel(grpcServer, authIc, "Виклик", "interceptor")
    Rel(authIc, validationIc, "Виклик", "interceptor")
    Rel(validationIc, errorMapper, "Помилки", "recover")
    Rel(validationIc, getQ, "Запити", "інтерфейс, DI")
    Rel(validationIc, createUC, "CreateOrder", "інтерфейс, DI")
    Rel(getQ, portRepo, "Читання", "інтерфейс")
    Rel(createUC, aggregate, "Створення", "виклик методу")
    Rel(createUC, portUow, "Транзакція", "інтерфейс")
    Rel(createUC, portPrice, "Ціни", "інтерфейс")
    Rel(sagaH, aggregate, "Переходи стану", "виклик методу")
    Rel(sagaH, portUow, "Транзакція", "інтерфейс")
    Rel(idemGuard, sagaH, "Подія", "DI")
    Rel(pgRepo, portRepo, "Реалізує", "DIP")
    Rel(txm, portUow, "Реалізує", "DIP")
    Rel(catClient, portPrice, "Реалізує", "DIP")
    Rel(consumer, idemGuard, "Подія", "виклик функції")
    Rel(consumer, retryDlt, "Збій", "виклик")
    Rel(retryDlt, producer, "У DLT", "виклик функції")
    Rel(relay, producer, "Публікація", "виклик функції")
    Rel(kafka, consumer, "Fetch", "Kafka/TCP")
    Rel(producer, kafka, "Produce", "Kafka/TCP, SASL_SSL")
    Rel(pgRepo, orderDb, "SELECT", "SQL/TCP")
    Rel(txm, orderDb, "Транзакція", "SQL/TCP")
    Rel(relay, txm, "Вибірка outbox", "виклик функції")
    Rel(catClient, catalog, "GetPrices", "gRPC/HTTP2")
    Rel(telemetry, otel, "Експорт", "OTLP/gRPC")

    UpdateElementStyle(sp1, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp2, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp3, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp4, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp5, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp6, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp7, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp8, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp9, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp10, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp11, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp12, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")
    UpdateElementStyle(sp13, $bgColor="transparent", $borderColor="transparent", $fontColor="transparent")

    UpdateRelStyle(authIc, validationIc, $offsetX="-30", $offsetY="0")
    UpdateRelStyle(validationIc, createUC, $offsetX="120", $offsetY="80")
    UpdateRelStyle(consumer, retryDlt, $offsetX="-30", $offsetY="0")
    UpdateRelStyle(relay, producer, $offsetX="0", $offsetY="80")
    UpdateRelStyle(txm, orderDb, $offsetX="0", $offsetY="-40")
    UpdateRelStyle(relay, txm, $offsetX="0", $offsetY="20")
    UpdateRelStyle(catClient, catalog, $offsetX="0", $offsetY="-60")

    UpdateLayoutConfig($c4ShapeInRow="5", $c4BoundaryInRow="1")
```

### 2.3.2 Рівні серверного ядра та їхні компоненти

Order Service поділено на три рівні. Залежності в коді спрямовані лише всередину: Inbound і Outbound залежать від Core, Core не залежить ні від чого, крім стандартної бібліотеки Go. Назви компонентів у таблиці збігаються з елементами діаграми C4 Рівня 3.

| Рівень | Компонент (C4 L3) | Інтерфейс | Інваріанти та обмеження |
| --- | --- | --- | --- |
| Inbound | gRPC Server | `OrderService.CreateOrder`, `GetOrder`, `ListOrders` (`order_service.proto`); `MaxRecvMsgSize` 64 KiB | Приймає з'єднання лише з pod API Gateway (Kubernetes NetworkPolicy); дедлайн запиту успадковується від шлюзу, максимум 2 с |
| Inbound | Auth Interceptor | Unary interceptor; читає metadata `authorization` | Перевіряє JWT повторно (RS256, `iss`, `aud`, `exp`, `nbf`; JWKS кешується на 10 хв). Формує `Principal{sub, roles}` у `context`. Без валідного токена запит не доходить до Core |
| Inbound | Validation Interceptor | Unary interceptor; правила `protovalidate`, згенеровані з анотацій `.proto` | Відхиляє порушення діапазонів (1..50 позицій, кількість 1..100, pattern SKU та `idempotency-key`) з кодом `INVALID_ARGUMENT`. Невідомі поля відкидаються при десеріалізації Protobuf |
| Inbound | Global Error Handler | Recovery interceptor | Перетворює panic і доменні помилки на gRPC status за таблицею відповідності; назовні передає лише код, загальне повідомлення і `trace_id`, без стеку та SQL |
| Inbound | Saga Event Consumer | Sarama ConsumerGroup на `inventory.events`, `payment.events` | Фіксує offset лише після `COMMIT` транзакції обробника (at-least-once) |
| Inbound | Idempotency Guard | `Seen(ctx, group, eventID) (bool, error)` | Перевірка і запис `processed_events` виконуються в одній транзакції зі зміною стану |
| Inbound | Retry / DLT Handler | `Handle(ctx, msg, err)` | До 5 спроб, 100 мс × 2ⁿ, jitter ±20 %; після цього подія передається в `<topic>.dlt` з заголовками `x-error`, `x-attempts` |
| Core | CreateOrder Use Case | `Execute(ctx, cmd CreateOrderCommand) (OrderAccepted, error)` | Ціни бере лише з `PriceProvider`, ціна з клієнта не приймається; повторний `Idempotency-Key` повертає збережену відповідь |
| Core | Order Query Handler | `Get(ctx, orderID)`, `List(ctx, cursor, limit)` | `customer_id` береться з `Principal`, а не з параметрів запиту; чуже замовлення повертає `NOT_FOUND` |
| Core | Saga Reaction Handler | `React(ctx, event EventEnvelope) error` | Застосовує подію до агрегату та записує наступну подію або компенсацію в `outbox` в одній транзакції |
| Core | Order Aggregate | `NewOrder(...)`, `Confirm()`, `Cancel(reason)` | Дозволені лише переходи `PENDING → CONFIRMED` та `PENDING → CANCELLED`; сума = Σ(ціна × кількість) у мінімальних одиницях `int64` |
| Core | Порти `PriceProvider`, `UnitOfWork`, `OrderReader` | Go-інтерфейси в пакеті `application/port` | Не містять типів `pgx`, `grpc`, `sarama` (перевіряє `depguard`) |
| Outbound | Catalog gRPC Client | Реалізує `PriceProvider` через `BatchGetPrices` | Дедлайн 300 мс, Circuit Breaker; `UNAVAILABLE` перетворюється на доменну помилку `ErrPricingUnavailable` |
| Outbound | pgx Unit of Work | Реалізує `UnitOfWork`: `Do(ctx, func(tx) error) error` | Одна транзакція `READ COMMITTED` на команду; `orders` змінюються через `UPDATE … WHERE version = $v` (optimistic locking) |
| Outbound | PostgreSQL Reader | Реалізує `OrderReader` | Лише параметризовані запити (`sqlc`), кожен запит містить `WHERE customer_id = $1` |
| Outbound | Outbox Relay Worker | Фонова goroutine | `SELECT … FOR UPDATE SKIP LOCKED LIMIT 100`; `published_at` встановлюється лише після `acks=all` |
| Outbound | Kafka Producer | Sarama `SyncProducer` | `enable.idempotence=true`, `acks=all`, ключ `order_id`, заголовок `traceparent`, SASL_SSL |
| Cross-cutting | Telemetry | OpenTelemetry SDK, `log/slog` | JSON-журнал із маскуванням email, телефону та адреси; `trace_id` у кожному записі |

### 2.3.3 Шлях даних через рівні ядра

#### Команда `CreateOrder` (синхронний шлях)

1. **Inbound.** gRPC Server приймає `CreateOrderRequest`. Auth Interceptor перевіряє JWT і роль `customer`; Validation Interceptor перевіряє обмеження полів. На цьому етапі відхиляються некоректні запити (`UNAUTHENTICATED`, `PERMISSION_DENIED`, `INVALID_ARGUMENT`), тому Core отримує лише валідну команду `CreateOrderCommand{customerID := Principal.sub, region, locale, items, idemKey}`.
2. **Core.** CreateOrder Use Case відкриває `UnitOfWork`, читає `idempotency_keys` за (`customer_id`, `idem_key`). Якщо ключ знайдено і SHA-256 тіла збігається, повертається збережена відповідь; якщо не збігається — `ALREADY_EXISTS` (409).
3. **Core → Outbound.** Use case викликає `PriceProvider.Prices(skus, region)`. Catalog gRPC Client виконує `BatchGetPrices` з дедлайном 300 мс. Відсутній або архівний SKU повертає `FAILED_PRECONDITION` (422).
4. **Core.** `Order Aggregate` створюється зі статусом `PENDING` і знімком цін.
5. **Outbound.** pgx Unit of Work в одній транзакції записує `orders`, `order_items`, `outbox` (`OrderCreated`) та `idempotency_keys` і виконує `COMMIT`. gRPC Server повертає `order_id`, шлюз відповідає `202 Accepted`.
6. **Outbound (асинхронно).** Outbox Relay Worker публікує `OrderCreated` у `order.events`.

**Подія Saga (асинхронний шлях).** Saga Event Consumer отримує `PaymentAuthorized` → Idempotency Guard перевіряє `event_id` → Saga Reaction Handler блокує рядок `orders` (`SELECT … FOR UPDATE`), викликає `Order.Confirm()` і записує `OrderConfirmed` в `outbox` та `event_id` у `processed_events` в одній транзакції → Consumer фіксує offset. Помилка інфраструктури передається Retry / DLT Handler.

**Запит `GetOrder` / `ListOrders` (шлях читання).** Order Query Handler передає в PostgreSQL Reader пару (`order_id`, `customer_id`) або (`customer_id`, курсор). Запит без `customer_id` неможливо сформувати, бо інтерфейс `OrderReader` не має методів без власника.

**Як компоненти ізолюють домен від інфраструктури.** Core не знає про Kafka, PostgreSQL і gRPC: подія для Core — це запис в `outbox` через `UnitOfWork`, ціна — результат `PriceProvider`. Тому заміна брокера або драйвера БД змінює лише адаптери Outbound, а модульні тести Core виконуються без мережі (SRS-NFR-QUAL-01: покриття domain і application ≥ 70 %).

### 2.3.4 Алгоритми критичних вузлів

Позначення: `:=` — присвоювання; `=` — порівняння; `AND`, `OR`, `NOT` — логічні оператори; `Items[i]` — i-й елемент масиву позицій (1 ≤ i ≤ n); `≠`, `≤` — відношення.

#### 2.3.4.1 Алгоритм 1. Прийняття замовлення з Idempotency-Key та Transactional Outbox

Компонент: CreateOrder Use Case ([C4 Рівень 3](#c4-level3)); вимоги [SRS-FUN-08](srs.md#srs-fun-08), [SRS-FUN-09](srs.md#srs-fun-09), [SRS-FUN-12](srs.md#srs-fun-12).

1. Ввід: `Req := (customer_id, key, region, locale, Items[1..n])`.
2. Якщо `n < 1 OR n > 50 OR NOT valid(Req)`, то вивід `400` і кінець.
3. `h := SHA256(Req.body)`; `rec := SELECT idempotency_keys WHERE customer_id = Req.customer_id AND idem_key = Req.key`.
4. Якщо `rec ≠ NULL AND rec.expires_at > now()`: якщо `rec.request_hash = h`, то вивід `rec.response_code, rec.response_body`, інакше вивід `409`; кінець.
5. `PriceMap := Catalog.BatchGetPrices(Items[1..n].sku, Req.region)` з дедлайном 300 мс; якщо `grpc_error OR timeout`, то вивід `503` і кінець.
6. `i := 1`; `total := 0`. Поки `i ≤ n`: якщо `PriceMap[Items[i].sku] = NULL OR PriceMap[Items[i].sku].active = FALSE`, то вивід `422` і кінець; інакше `total := total + PriceMap[Items[i].sku].amount_minor × Items[i].quantity`; `i := i + 1`.
7. `order_id := UUIDv7()`; `BEGIN`; `INSERT orders (status := PENDING, total_minor := total)`; `INSERT order_items[1..n]`; `INSERT outbox (event_type := 'OrderCreated')`; `INSERT idempotency_keys (key, h, order_id, 202)`.
8. Якщо `unique_violation(idempotency_keys)` (конкурентний дубль), то `ROLLBACK`; повторне читання `rec`; перехід до кроку 4.
9. Якщо `COMMIT = OK`, то вивід `202 (order_id, PENDING)`, інакше вивід `500`. Кінець.

```mermaid
flowchart TD
    S(["Початок"]) --> IN[/"Ввід: Req := (customer_id, key, region, locale, Items[1..n])"/]
    IN --> D1{"n < 1 OR n > 50 OR NOT valid(Req)"}
    D1 -- "Так" --> E400[/"Вивід: 400 ValidationError"/]
    D1 -- "Ні" --> P1["h := SHA256(Req.body)"]
    P1 --> P2["rec := SELECT idempotency_keys WHERE customer_id = Req.customer_id AND idem_key = Req.key"]
    P2 --> D2{"rec ≠ NULL AND rec.expires_at > now()"}
    D2 -- "Так" --> D3{"rec.request_hash = h"}
    D3 -- "Так" --> O1[/"Вивід: rec.response_code, rec.response_body"/]
    D3 -- "Ні" --> E409[/"Вивід: 409 Conflict"/]
    D2 -- "Ні" --> P3["PriceMap := Catalog.BatchGetPrices(Items[1..n].sku, Req.region), дедлайн 300 мс"]
    P3 --> D4{"grpc_error OR timeout"}
    D4 -- "Ні" --> P4["i := 1; total := 0"]
    D4 -- "Так" --> E503[/"Вивід: 503 ServiceUnavailable"/]
    P4 --> D5{"i ≤ n"}
    D5 -- "Ні" --> P6["order_id := UUIDv7(); BEGIN"]
    D5 -- "Так" --> D6{"PriceMap[Items[i].sku] = NULL OR PriceMap[Items[i].sku].active = FALSE"}
    D6 -- "Так" --> E422[/"Вивід: 422 UnknownSku(Items[i].sku)"/]
    D6 -- "Ні" --> P5["total := total + PriceMap[Items[i].sku].amount_minor × Items[i].quantity; i := i + 1"]
    P5 --> D5
    P6 --> P7["INSERT orders (status := PENDING, total_minor := total); INSERT order_items[1..n]"]
    P7 --> P8["INSERT outbox (event_type := 'OrderCreated'); INSERT idempotency_keys (key, h, order_id, 202)"]
    P8 --> D7{"unique_violation(idempotency_keys)"}
    D7 -- "Так" --> P9["ROLLBACK; rec := SELECT idempotency_keys WHERE customer_id = Req.customer_id AND idem_key = Req.key"]
    P9 --> D3
    D7 -- "Ні" --> D8{"COMMIT = OK"}
    D8 -- "Ні" --> E500[/"Вивід: 500 InternalError"/]
    D8 -- "Так" --> O2[/"Вивід: 202 (order_id, PENDING)"/]
    E400 --> F(["Кінець"])
    O1 --> F
    E409 --> F
    E503 --> F
    E422 --> F
    E500 --> F
    O2 --> F
```

#### 2.3.4.2 Алгоритм 2. Атомарне резервування залишків (Redis Lua + Outbox)

Компонент: Inventory Service, обробник події `OrderCreated`; вимоги [SRS-FUN-14](srs.md#srs-fun-14), [SRS-FUN-15](srs.md#srs-fun-15), [SRS-NFR-CONS-01](srs.md#srs-nfr-cons-01). Кроки 2–5 виконуються одним Lua-скриптом, тому між перевіркою та зменшенням залишку інша операція виконатися не може.

1. Ввід: `E := OrderCreated (order_id, Items[1..n])`; `TTL := 900`. Якщо `n = 0`, то `result := REJECTED`; перехід до кроку 7.
2. Якщо `EXISTS res-E.order_id = 1`, то `result := ALREADY_RESERVED`; перехід до кроку 6.
3. `i := 1`. Поки `i ≤ n`: `a := GET stock-Items[i].sku`; якщо `a = NULL OR a < Items[i].quantity`, то `result := REJECTED`; `bad := Items[i].sku`; перехід до кроку 6; інакше `i := i + 1`.
4. `j := 1`. Поки `j ≤ n`: `DECRBY stock-Items[j].sku Items[j].quantity`; `HSET res-E.order_id Items[j].sku Items[j].quantity`; `j := j + 1`.
5. `EXPIRE res-E.order_id TTL`; `result := RESERVED`.
6. Якщо `redis_error OR timeout`, то вивід `TransientError` (повтор виконує алгоритм 3) і кінець. Якщо `result = ALREADY_RESERVED`, то кінець (подію вже записано під час першої обробки).
7. `BEGIN`. Якщо `result = RESERVED`, то `INSERT reservations (status := ACTIVE, expires_at := now() + TTL)`, `INSERT reservation_items[1..n]`, `INSERT outbox ('InventoryReserved')`; інакше `INSERT outbox ('InventoryRejected', sku := bad)`.
8. `INSERT processed_events (group, E.event_id)`; `COMMIT`. Кінець.

```mermaid
flowchart TD
    S(["Початок"]) --> IN[/"Ввід: E := OrderCreated (order_id, Items[1..n]); TTL := 900"/]
    IN --> D0{"n = 0"}
    D0 -- "Ні" --> L0
    D0 -- "Так" --> PR0["result := REJECTED; bad := NULL"]
    subgraph LUA ["Lua-скрипт reserve.lua: атомарне виконання в Redis"]
        L0{"EXISTS res-E.order_id = 1"}
        L0 -- "Так" --> L11["result := ALREADY_RESERVED"]
        L1 --> L2{"i ≤ n"}
        L2 -- "Ні" --> L7["j := 1"]
        L3 --> L4{"a = NULL OR a < Items[i].quantity"}
        L4 -- "Так" --> L6["result := REJECTED; bad := Items[i].sku"]
        L5 --> L2
        L4 -- "Ні" --> L5["i := i + 1"]
        L2 -- "Так" --> L3["a := GET stock-Items[i].sku"]
        L7 --> L8{"j ≤ n"}
        L8 -- "Так" --> L9["DECRBY stock-Items[j].sku Items[j].quantity; HSET res-E.order_id Items[j].sku Items[j].quantity; j := j + 1"]
        L9 --> L8
        L8 -- "Ні" --> L10["EXPIRE res-E.order_id TTL; result := RESERVED"]
        L0 -- "Ні" --> L1["i := 1"]
    end
    L6 --> DE
    L10 --> DE
    L11 --> DE
    DE{"redis_error OR timeout"}
    DE -- "Так" --> OE[/"Вивід: TransientError, повтор за алгоритмом 3"/]
    DE -- "Ні" --> D1{"result = ALREADY_RESERVED"}
    D1 -- "Так" --> F
    D1 -- "Ні" --> P1["BEGIN"]
    PR0 --> P1
    P1 --> D2{"result = RESERVED"}
    D2 -- "Так" --> P2["INSERT reservations (status := ACTIVE, expires_at := now() + TTL); INSERT reservation_items[1..n]; INSERT outbox ('InventoryReserved')"]
    D2 -- "Ні" --> P3["INSERT outbox ('InventoryRejected', sku := bad)"]
    P2 --> P4["INSERT processed_events (group, E.event_id); COMMIT"]
    P3 --> P4
    P4 --> F(["Кінець"])
    OE --> F
```

#### 2.3.4.3 Алгоритм 3. Обробка подій Saga з дедуплікацією, повторами та Dead Letter Topic

Компонент: Saga Event Consumer + Saga Reaction Handler (Order Service); вимоги [SRS-FUN-21…24](srs.md#srs-fun-21), [SRS-NFR-REL-03](srs.md#srs-nfr-rel-03).

1. Ввід: `Batch[1..m] := poll (inventory.events, payment.events)`; `k := 1`.
2. Поки `k ≤ m`: `M := Batch[k]`; `attempt := 0`.
3. Якщо `M.event_id = NULL OR NOT schema_valid(M)`, то `produce (M.topic + '.dlt', M)`; перехід до кроку 9.
4. `BEGIN`. Якщо `EXISTS processed_events (group, M.event_id)`, то `ROLLBACK`; перехід до кроку 9.
5. `o := SELECT orders WHERE order_id = M.order_id FOR UPDATE`. Якщо `o = NULL`, то `ROLLBACK`; `produce (M.topic + '.dlt', M)`; перехід до кроку 9.
6. Якщо `o.status = PENDING AND M.type = 'PaymentAuthorized'`, то `o.status := CONFIRMED`; `INSERT outbox ('OrderConfirmed')`. Інакше якщо `o.status = PENDING AND (M.type = 'InventoryRejected' OR M.type = 'PaymentFailed')`, то `o.status := CANCELLED`; `o.cancel_reason := reason(M.type)`; `INSERT outbox ('OrderCancelled')`. Для змінених замовлень `o.version := o.version + 1`; `INSERT order_status_history`.
7. `INSERT processed_events (group, M.event_id)`; `COMMIT`.
8. Якщо `db_error OR timeout`, то `ROLLBACK`; `attempt := attempt + 1`; якщо `attempt < 5`, то `sleep (100 × 2^attempt мс ± 20 %)` і перехід до кроку 4, інакше `produce (M.topic + '.dlt', M)`.
9. `commit_offset (M)`; `k := k + 1`. Кінець після `k > m`.

Події `InventoryReserved` та повторні події для замовлень у кінцевому статусі не змінюють агрегат і лише фіксуються в `processed_events`. Компенсації виконують сервіси-учасники: Inventory звільняє резерв за `OrderCancelled` або `PaymentFailed`, Payment повертає авторизований платіж за `OrderCancelled`.

```mermaid
flowchart TD
    S(["Початок"]) --> IN[/"Ввід: Batch[1..m] := poll (inventory.events, payment.events)"/]
    IN --> P0["k := 1"]
    P0 --> D0{"k ≤ m"}
    D0 -- "Ні" --> F(["Кінець"])
    D0 -- "Так" --> P1["M := Batch[k]; attempt := 0"]
    P1 --> D1{"M.event_id = NULL OR NOT schema_valid(M)"}
    D1 -- "Так" --> PD["produce (M.topic + '.dlt', M)"]
    D1 -- "Ні" --> P2["BEGIN"]
    P2 --> D2{"EXISTS processed_events (group, M.event_id)"}
    D2 -- "Так" --> PRB["ROLLBACK"]
    D2 -- "Ні" --> P3["o := SELECT orders WHERE order_id = M.order_id FOR UPDATE"]
    P3 --> D3{"o = NULL"}
    D3 -- "Так" --> PRB2["ROLLBACK"]
    PRB2 --> PD3["produce (M.topic + '.dlt', M)"]
    PD3 --> PN
    D3 -- "Ні" --> D4{"o.status = PENDING AND M.type = 'PaymentAuthorized'"}
    D4 -- "Так" --> P4["o.status := CONFIRMED; INSERT outbox ('OrderConfirmed')"]
    D4 -- "Ні" --> D5{"o.status = PENDING AND (M.type = 'InventoryRejected' OR M.type = 'PaymentFailed')"}
    D5 -- "Так" --> P5["o.status := CANCELLED; o.cancel_reason := reason(M.type); INSERT outbox ('OrderCancelled')"]
    D5 -- "Ні" --> P7
    P4 --> P6["o.version := o.version + 1; INSERT order_status_history"]
    P5 --> P6
    P6 --> P7["INSERT processed_events (group, M.event_id); COMMIT"]
    P7 --> D6{"db_error OR timeout"}
    D6 -- "Ні" --> PN["commit_offset (M);<br/>k := k + 1"]
    D6 -- "Так" --> P8["ROLLBACK; attempt := attempt + 1"]
    P8 --> D7{"attempt < 5"}
    D7 -- "Ні" --> PD2["produce (M.topic + '.dlt', M)"]
    D7 -- "Так" --> P9["sleep (100 × 2^attempt мс ± 20 %)"]
    P9 --> C1o(("A"))
    C1i(("A")) --> P2
    PD --> PN
    PD2 --> PN
    PRB --> PN
    PN --> C2o(("B"))
    C2i(("B")) --> D0
```

#### 2.3.4.4 Обробка крайових випадків

| Ситуація | Алгоритм | Поведінка |
| --- | --- | --- |
| Порожній або завеликий список позицій | 1, 2 | `n < 1 OR n > 50` → 400; `n = 0` у події → `REJECTED` |
| Повторний HTTP-запит (мережевий retry клієнта) | 1 | Повернення збереженої відповіді за `Idempotency-Key`; інше тіло → 409 |
| Два одночасні запити з одним ключем | 1 | `unique_violation` → `ROLLBACK` → повторне читання ключа |
| Catalog Service недоступний | 1 | Дедлайн 300 мс, Circuit Breaker → 503 з `Retry-After` |
| Повторна доставка `OrderCreated` | 2 | `EXISTS res-order_id` → без повторного списання |
| Недостатній залишок однієї позиції | 2 | Жодна позиція не списується (перевірка до зменшення) → `InventoryRejected` |
| Redis недоступний | 2, 3 | `TransientError` → до 5 повторів з backoff → DLT |
| Повторна доставка події Saga | 3 | `processed_events` → пропуск |
| «Отруєне» повідомлення (некоректна схема) | 3 | Негайно в DLT, партиція не блокується |
| Подія для невідомого замовлення | 3 | DLT для ручного розбору (алерт [SRS-NFR-OBS-02](srs.md#srs-nfr-obs-02)) |
| Подія для замовлення в кінцевому статусі | 3 | Без зміни стану (ідемпотентність переходів) |
| Нескінченний цикл повторів | 3 | Обмеження `attempt < 5`, максимальна сумарна затримка ≈ 3,1 с |

---

---

## 2.4 Контур безпеки програмного рішення (Application Security)

Контур безпеки спроєктовано за OWASP API Security Top 10 (2023) та OWASP ASVS 4.0.3 (рівень L2). Кожен механізм прив'язано до компонента C4 (підрозділи 2.2–2.3), який його виконує, і до вимоги SRS, за якою його перевіряють. Модель довіри — Zero Trust у межах кластера: кожен сервіс повторно перевіряє токен і не покладається лише на перевірку в API Gateway.

### 2.4.1 Автентифікація та керування сесіями

| Механізм | Параметри | Компонент | Вимога |
| --- | --- | --- | --- |
| Протокол входу | OpenID Connect, Authorization Code + PKCE (`S256`); Implicit Flow і Resource Owner Password Credentials вимкнено в realm | Keycloak, Web SPA | SRS-NFR-SEC-01 |
| Зберігання паролів | Argon2id у Keycloak: пам'ять 7168 KiB, 5 ітерацій, паралелізм 1, довжина хешу 32 байти, сіль 16 байт. Політика паролів realm: довжина ≥ 12, перевірка за списком скомпрометованих паролів | Keycloak | SRS-NFR-SEC-01 |
| Захист від підбору пароля | Keycloak Brute Force Detection: після 5 невдалих спроб — блокування на 60 с із подвоєнням до 15 хв | Keycloak | OWASP API2 |
| Access-токен | JWT, підпис RS256, TTL 900 с (15 хв), claims `iss`, `aud=eventmarket-api`, `sub`, `realm_access.roles` | Keycloak | SRS-NFR-SEC-01 |
| Refresh-токен | TTL 30 хв, ротація при кожному використанні (Revoke Refresh Token, Max Reuse = 0): повторне використання старого токена анулює сесію | Keycloak | OWASP API2 |
| Перевірка токена | Дозволений лише алгоритм `RS256` (токени з `alg=none` або `HS256` відхиляються, захист від algorithm confusion); перевірка `iss`, `aud`, `exp`, `nbf` з допуском розбіжності годинника 30 с; JWKS кешується на 10 хв і оновлюється при невідомому `kid` не частіше 1 разу на 30 с | API Gateway (JWT middleware), Auth Interceptor кожного сервісу | SRS-FUN-01 |
| Зберігання токенів у браузері | Токени зберігаються лише в пам'яті SPA (не в `localStorage` і `sessionStorage`), тому XSS-скрипт не може прочитати їх із постійного сховища; Content-Security-Policy: `default-src 'self'; script-src 'self'; frame-ancestors 'none'` | Web SPA, Ingress | OWASP ASVS V3 |

### 2.4.2 Авторизація (RBAC + ABAC)

1. **RBAC на рівні маршрутів.** API Gateway зіставляє маршрут із дозволеною роллю з claim `realm_access.roles` до виклику сервісу: `POST /orders`, `GET /orders`, `GET /orders/{orderId}` — `customer`; `PUT /products/{sku}/prices/{region}` — `catalog_manager`; `POST /inventory/stock-adjustments` — `warehouse_operator`. Невідповідність ролі → `403`.
2. **RBAC у сервісі (defense in depth).** Auth Interceptor кожного gRPC-сервісу повторно перевіряє роль для методу за таблицею `method → roles`, тому прямий виклик сервісу в обхід шлюзу (наприклад, із скомпрометованого pod) також отримує `PERMISSION_DENIED`.
3. **ABAC власника (захист від BOLA/IDOR, OWASP API1).** Атрибут власника — `sub` токена. Ідентифікатор покупця не приймається в URL, query чи тілі запиту. Порт `OrderReader` має лише методи з параметром `customerID`, а SQL-запит містить умову `WHERE order_id = $1 AND customer_id = $2`. Чуже замовлення повертає `404`, а не `403`, щоб не розкривати факт існування ресурсу. Ідентифікатори — UUIDv7, тому перебір сусідніх значень не дає валідних ідентифікаторів.
4. **Мережева ізоляція.** Kubernetes NetworkPolicy за замовчуванням забороняє вхідний трафік; Order, Catalog та Inventory приймають з'єднання лише від pod API Gateway (і Order — Catalog), бази даних — лише від свого сервісу.

### 2.4.3 Валідація вхідних даних і захист від ін'єкцій

| Загроза (OWASP) | Механізм | Компонент |
| --- | --- | --- |
| Mass Assignment (API3) | Тіла запитів валідуються за схемою OpenAPI (`kin-openapi` request validator) з `additionalProperties: false`: зайве поле (наприклад, `status`, `price`, `customerId`) → `400`. DTO явно відображаються на команди Core; поля `status`, `total`, `customer_id` заповнює лише сервер | API Gateway; Validation Interceptor |
| Некоректні значення (API8) | `protovalidate` у сервісах: діапазони (1..50 позицій, 1..100 одиниць, `delta` −100000..100000 без 0), регулярні вирази SKU та `Idempotency-Key`, enum регіону й валюти | Validation Interceptor |
| SQL Injection | Лише параметризовані запити (`pgx` з плейсхолдерами `$1`, код генерує `sqlc`); конкатенація SQL заборонена правилами `gosec` G201/G202 у golangci-lint | PostgreSQL Reader, pgx Unit of Work |
| Ін'єкція в Redis | Lua-скрипт резервування фіксований і викликається через `EVALSHA`; дані передаються лише як `KEYS`/`ARGV`, динамічна генерація скрипта відсутня | Inventory Service |
| Підміна ціни | Ціна не входить у контракт `CreateOrderRequest`; Order Service отримує ціну лише з Catalog Service | CreateOrder Use Case |
| Десеріалізація подій | Події Kafka десеріалізуються лише за зареєстрованою схемою Protobuf; повідомлення з невідомою схемою одразу потрапляє в DLT | Saga Event Consumer |

### 2.4.4 Захист від зловживань і DoS (API4)

| Обмеження | Значення | Компонент |
| --- | --- | --- |
| Rate Limiting | Token Bucket у Redis, ключ `rl:{sub}`: 100 запитів/хв, ємність 20; перевищення → `429` з `Retry-After` | API Gateway (SRS-FUN-03) |
| Розмір тіла запиту | 64 KiB (`http.MaxBytesReader`) → `413`; gRPC `MaxRecvMsgSize` 64 KiB | API Gateway, gRPC Server |
| Тайм-аути HTTP-сервера | `ReadHeaderTimeout` 5 с, `ReadTimeout` 10 с, `WriteTimeout` 15 с, `IdleTimeout` 60 с (захист від Slowloris) | API Gateway |
| Розмір сторінки | `limit` ≤ 50 для `GET /orders`; курсор ≤ 256 символів | API Gateway, Order Query Handler |
| CORS | Дозволений лише origin `https://app.eventmarket.local`; методи `GET, POST, PUT`; заголовки `Authorization, Content-Type, Idempotency-Key, If-Match`; `Access-Control-Allow-Credentials: false`; `Max-Age` 600 с | API Gateway |
| Транспорт | TLS 1.2+ на Ingress, HSTS `max-age=31536000`; Kafka — SASL_SSL (SCRAM-SHA-512); PostgreSQL — `sslmode=verify-full` | Ingress, Kafka Producer, pgx |

### 2.4.5 Секрети, залежності та ланцюг постачання

1. **Секрети.** Паролі БД, облікові дані Kafka та ключі платіжного провайдера зберігаються в Kubernetes Secrets із шифруванням etcd (EncryptionConfiguration, `aescbc`) і монтуються як файли. Файли `.env` внесено в `.gitignore`; Gitleaks виконується як pre-commit hook і в CI (SRS-NFR-SEC-02). Ротація паролів БД — кожні 90 днів.
2. **Сканування залежностей і образів.** У CI виконуються `govulncheck` (вразливості модулів Go), Trivy (образи та IaC: 0 CRITICAL, 0 HIGH із виправленням; SRS-NFR-SEC-04), golangci-lint із `gosec`, OWASP ZAP baseline (SRS-NFR-SEC-03). Dependabot створює Pull Request для оновлень залежностей. Сторонні GitHub Actions закріплено за SHA коміту.
3. **Образи контейнерів.** Базовий образ `gcr.io/distroless/static` без оболонки; процес запускається від користувача без root, `readOnlyRootFilesystem: true`.

### 2.4.6 Журналювання подій безпеки (Audit Logging)

| Подія | Де фіксується | Поля |
| --- | --- | --- |
| Зміна регіональної ціни | `regional_prices.updated_by`, `version` + структурований запис `audit` у журналі | `sub`, `sku`, `region`, стара й нова сума, `trace_id` |
| Коригування залишку | `stock_adjustments.operator_id`, `idem_key` (незмінний журнал: роль сервісу не має прав `UPDATE`/`DELETE` на таблицю) | `sub`, `sku`, `delta`, `reason`, `trace_id` |
| Відмови автентифікації та авторизації (`401`, `403`) | JSON-журнал slog, метрика `security_events_total{type}` | `sub` (якщо відомий), маршрут, IP-адреса клієнта, `trace_id` |
| Можливий перебір чужих ресурсів | `404` на `GET /orders/{orderId}` для існуючого замовлення іншого власника; алерт Prometheus при > 20 таких подіях на `sub` за 5 хв | `sub`, `order_id`, `trace_id` |
| Перевищення лімітів (`429`, `413`) | Метрика `security_events_total`, алерт при > 100 подіях/хв | `sub`, маршрут |

Журнали не містять токенів, паролів і PII у відкритому вигляді: маскувальник slog замінює email, телефон і адресу (SRS-NFR-SEC-05), а заголовок `Authorization` вилучається з журналів доступу.

### 2.4.7 Залишкові ризики

| Ризик | Причина прийняття | Компенсуючий захід |
| --- | --- | --- |
| Трафік між сервісами всередині кластера без mTLS | Service Mesh перевищує ресурсний бюджет CON-05 | NetworkPolicy, повторна перевірка JWT у кожному сервісі |
| Відкликаний access-токен дійсний до закінчення TTL | Перевірка токена без звернення до Keycloak на кожен запит (вимога SRS-NFR-PERF-02) | TTL 15 хв, ротація refresh-токенів |
| Одна репліка Redis для Rate Limiting | Ресурсний бюджет | При недоступності Redis шлюз застосовує локальний ліміт у пам'яті pod (fail-closed для мутуючих запитів) |

---

## 2.5 Специфікація міжсервісних контрактів та топологія API-маршрутів

Контракти спроєктовано за підходом API-First і збережено як вихідні файли в каталозі [api/](api/):

| Файл | Формат | Взаємодія (C4 Рівень 2) | Вимоги |
| --- | --- | --- | --- |
| [openapi.yaml](api/openapi.yaml) | OpenAPI 3.0.3 (YAML) | Web SPA → Ingress → [API Gateway](#container-api-gateway) | [SRS-FUN-01…10](srs.md#srs-fun-01), [SRS-FUN-17](srs.md#srs-fun-17), [SRS-NFR-SEC-03](srs.md#srs-nfr-sec-03) |
| [order_service.proto](api/proto/eventmarket/order/v1/order_service.proto) | gRPC proto3 | API Gateway → [Order Service](#container-order-service) | [SRS-FUN-08…11](srs.md#srs-fun-08) |
| [catalog_service.proto](api/proto/eventmarket/catalog/v1/catalog_service.proto) | gRPC proto3 | Order Service → [Catalog Service](#container-catalog-service) (лише читання) | [SRS-FUN-06](srs.md#srs-fun-06) |
| [saga_events.proto](api/proto/eventmarket/events/v1/saga_events.proto) | Protobuf (Schema Registry, BACKWARD) | Order ↔ Inventory ↔ Payment через [Apache Kafka](#container-kafka) | [SRS-FUN-21…23](srs.md#srs-fun-21), [SRS-NFR-QUAL-02](srs.md#srs-nfr-qual-02) |

Помилки повертаються у форматі `application/problem+json` (RFC 9457) з полем `traceId` для кореляції з Jaeger. Відповідність кодів gRPC і HTTP: `INVALID_ARGUMENT` → 400, `UNAUTHENTICATED` → 401, `PERMISSION_DENIED` → 403, `NOT_FOUND` → 404, `ALREADY_EXISTS` → 409, `FAILED_PRECONDITION` → 422, `UNAVAILABLE` → 503. Синтаксис перевірено інструментами `openapi-spec-validator` (OpenAPI 3.0) та `protoc` 3 (усі чотири `.proto`).

---

### 2.5.1 Карта інтерфейсних маршрутів системи

Базовий URL зовнішнього API — `https://api.eventmarket.local/v1`. Усі зовнішні маршрути вимагають заголовок `Authorization: Bearer <JWT>`. Тип `Money` = {`amountMinor`: int64 ≥ 0, `currency`: enum UAH | EUR | USD}. Ідентифікатор покупця не передається в жодному маршруті: його визначає `sub` токена.

#### Зовнішні маршрути (Web SPA → Ingress → API Gateway)

| ID маршруту | Метод | Топологічний шлях (URI) | Вхідні параметри / Payload | Відповідь і коди | Призначення та контейнер-обробник |
| --- | --- | --- | --- | --- | --- |
| API-REQ-01 | `POST` | `/v1/orders` | Header: `Idempotency-Key` (string 8..64, `^[A-Za-z0-9_-]{8,64}$`, обов'язковий), `Accept-Language` (uk, en). Body `CreateOrderRequest`: `region` (enum UA, EU, US), `items[1..50]` {`sku` (string 3..64), `quantity` (int32 1..100)}; `additionalProperties: false` | `202` `OrderAccepted` {`orderId` uuid, `status`, `createdAt`} + `Location`; 400, 401, 403, 409, 413, 415, 422, 429, 500, 503 | Прийняття замовлення, роль `customer`. API Gateway → gRPC `OrderService.CreateOrder` → Order Service |
| API-REQ-02 | `GET` | `/v1/orders` | Query: `limit` (int32 1..50, за замовчуванням 20), `pageToken` (string ≤ 256, base64url), `status` (enum PENDING, CONFIRMED, CANCELLED) | `200` `OrderPage` {`items[≤50]` `OrderSummary`, `nextPageToken`}; 400, 401, 403, 429, 500 | Список власних замовлень, роль `customer`. API Gateway → `OrderService.ListOrders` → Order Service |
| API-REQ-03 | `GET` | `/v1/orders/{orderId}` | Path: `orderId` (uuid) | `200` `Order` + `ETag`; 400, 401, 404, 429, 500 | Статус замовлення лише власнику, роль `customer`. API Gateway → `OrderService.GetOrder` → Order Service |
| API-REQ-04 | `GET` | `/v1/products/{sku}` | Path: `sku` (string 3..64). Query: `region` (enum, обов'язковий). Header: `Accept-Language` | `200` `Product` {`sku`, `name` ≤ 200, `description` ≤ 5000, `status`, `price` Money, `fxRateDate`}; 400, 401, 404, 429, 500 | Картка товару з регіональною ціною, будь-яка автентифікована роль. API Gateway → `CatalogService.GetProduct` → Catalog Service |
| API-REQ-05 | `PUT` | `/v1/products/{sku}/prices/{region}` | Path: `sku`, `region` (enum). Header: `If-Match` (версія ціни). Body `RegionalPriceInput`: `amountMinor` (int64 ≥ 1); `additionalProperties: false` | `200` Money + `ETag`; 400, 401, 403, 404, 412, 413, 415, 429, 500, 503 | Встановлення регіональної ціни, роль `catalog_manager`. API Gateway → `CatalogService.UpsertRegionalPrice` → Catalog Service |
| API-REQ-06 | `POST` | `/v1/inventory/stock-adjustments` | Header: `Idempotency-Key` (обов'язковий). Body `StockAdjustmentInput`: `sku`, `delta` (int32 −100000..100000, ≠ 0), `reason` (enum RESTOCK, CORRECTION); `additionalProperties: false` | `201` `StockLevel` {`sku`, `available`, `reserved`}; 400, 401, 403, 404, 409, 413, 415, 429, 500, 503 | Поповнення або списання залишку, роль `warehouse_operator`. API Gateway → `InventoryService.CreateStockAdjustment` → Inventory Service |

#### Внутрішні gRPC-маршрути (у межах кластера, metadata: `authorization`, `idempotency-key`, `traceparent`)

| ID маршруту | RPC | Повне ім'я методу | Вхідні параметри | Викликач → обробник |
| --- | --- | --- | --- | --- |
| API-RPC-01 | `rpc` | `/eventmarket.order.v1.OrderService/CreateOrder` | `region`, `locale`, `items[1..50]`, `idempotency_key` | API Gateway → Order Service |
| API-RPC-02 | `rpc` | `/eventmarket.order.v1.OrderService/ListOrders` | `page_size` (1..50), `page_token`, `status` | API Gateway → Order Service |
| API-RPC-03 | `rpc` | `/eventmarket.order.v1.OrderService/GetOrder` | `order_id` (UUID) | API Gateway → Order Service |
| API-RPC-04 | `rpc` | `/eventmarket.catalog.v1.CatalogService/GetProduct` | `sku`, `region`, `locale` | API Gateway → Catalog Service |
| API-RPC-05 | `rpc` | `/eventmarket.catalog.v1.CatalogService/UpsertRegionalPrice` | `sku`, `region`, `amount_minor`, `expected_version` | API Gateway → Catalog Service |
| API-RPC-06 | `rpc` | `/eventmarket.catalog.v1.CatalogService/BatchGetPrices` | `skus[1..50]`, `region` | Order Service (Catalog gRPC Client) → Catalog Service |
| API-RPC-07 | `rpc` | `/eventmarket.inventory.v1.InventoryService/CreateStockAdjustment` | `sku`, `delta`, `reason`, `idempotency_key` | API Gateway → Inventory Service |

#### Асинхронні канали (Apache Kafka, схема `EventEnvelope`, ключ партиціонування `order_id`)

| ID каналу | Топік | Події | Видавець → споживачі |
| --- | --- | --- | --- |
| EVT-01 | `order.events` | `OrderCreated`, `OrderConfirmed`, `OrderCancelled` | Order Service → Inventory, Payment, Notification |
| EVT-02 | `inventory.events` | `InventoryReserved`, `InventoryRejected`, `InventoryReleased` | Inventory Service → Order, Payment |
| EVT-03 | `payment.events` | `PaymentAuthorized`, `PaymentFailed`, `PaymentRefunded` | Payment Service → Order, Inventory, Notification |
| EVT-04 | `<topic>.dlt` | Повідомлення після 5 невдалих спроб | Retry / DLT Handler → SRE (Grafana, ручний розбір) |

Відповідність коду: кожен рядок таблиць має `operationId` в `openapi.yaml` або RPC у `.proto`; набір маршрутів збігається з контрактами в каталозі `docs/api/` (перевірено `openapi-spec-validator` і `protoc`).

### 2.5.2 Наскрізні потоки даних (Data Flows)

#### DF-01. Створення замовлення (`POST /v1/orders`)

1. Web SPA формує JSON-тіло `CreateOrderRequest` (типово 0,3–4 KiB для 1–50 позицій), генерує `Idempotency-Key` (UUIDv4 без дефісів) і надсилає HTTPS-запит із заголовком `Authorization: Bearer <JWT>`. Перед запитом браузер виконує CORS preflight `OPTIONS`; шлюз відповідає лише для origin `https://app.eventmarket.local` (кешування preflight — 600 с).
2. Ingress (NGINX) завершує TLS 1.2+, обмежує тіло `client_max_body_size 64k` і передає запит на API Gateway по HTTP/1.1 з заголовками `X-Request-Id` і `traceparent`.
3. API Gateway послідовно виконує middleware: перевірка `Content-Type: application/json` (інакше `415`), `MaxBytesReader` 64 KiB (інакше `413`), перевірка JWT (RS256, `iss`, `aud`, `exp`; інакше `401`), RBAC — роль `customer` (інакше `403`), Token Bucket за `sub` (інакше `429` з `Retry-After`), валідація тіла за схемою OpenAPI з `additionalProperties: false` (інакше `400` у форматі RFC 9457).
4. Шлюз перетворює JSON на `CreateOrderRequest` (Protobuf), додає metadata `authorization`, `idempotency-key`, `traceparent` і викликає `OrderService.CreateOrder` з дедлайном 2 с.
5. Order Service повторно перевіряє JWT і роль, валідує повідомлення (`protovalidate`), перевіряє `Idempotency-Key`, отримує ціни через `CatalogService.BatchGetPrices` (дедлайн 300 мс) і в одній транзакції PostgreSQL записує `orders`, `order_items`, `outbox`, `idempotency_keys`.
6. Шлюз повертає `202 Accepted`, заголовок `Location: /v1/orders/{orderId}` і тіло `OrderAccepted`. Відповідь не містить внутрішніх ідентифікаторів чи SQL-помилок.
7. Outbox Relay Worker публікує `OrderCreated` в `order.events` (`acks=all`); далі Saga продовжується асинхронно (підрозділ 2.6, UC-01).

#### DF-02. Отримання списку замовлень (`GET /v1/orders?limit=20&pageToken=…`)

1. SPA надсилає GET-запит без тіла; у query передаються лише параметри пагінації та фільтра. Конфіденційні дані (токен, ідентифікатор покупця) у URL не передаються, тому вони не потрапляють у журнали доступу Ingress.
2. API Gateway перевіряє `limit` (1..50) і формат `pageToken`, виконує перевірки JWT, RBAC і Rate Limiting, викликає `OrderService.ListOrders`.
3. Order Query Handler декодує курсор (`created_at`, `order_id`) і виконує keyset-запит `WHERE customer_id = $1 AND (created_at, order_id) < ($2, $3) ORDER BY created_at DESC, order_id DESC LIMIT $4 + 1` за індексом (`customer_id`, `created_at` DESC). Зайвий рядок визначає наявність наступної сторінки.
4. Відповідь містить не більше 50 записів `OrderSummary` (≈ 8 KiB) і `nextPageToken`; підроблений курсор не дає доступу до чужих замовлень, бо `customer_id` береться з токена.

#### DF-03. Коригування залишку (`POST /v1/inventory/stock-adjustments`)

1. SPA оператора складу надсилає тіло `StockAdjustmentInput` (< 1 KiB) з `Idempotency-Key`.
2. API Gateway виконує ті самі перевірки, що й у DF-01, з роллю `warehouse_operator`, і викликає `InventoryService.CreateStockAdjustment`.
3. Inventory Service у транзакції PostgreSQL перевіряє `idem_key`, оновлює `stock_items` з умовою `available + delta ≥ 0` і записує `stock_adjustments`; після `COMMIT` синхронізує ключ `stock:{sku}` у Redis (UC-02).
4. Шлюз повертає `201 Created` з актуальним `StockLevel`.

**Мережеві інваріанти всіх потоків.** Максимальне тіло запиту — 64 KiB; списки — лише з курсорною пагінацією (≤ 50 елементів); мутуючі маршрути (`POST`, `PUT`) вимагають Bearer-токен і роль; повторювані команди (`POST`) вимагають `Idempotency-Key`; кожен запит несе `traceparent`; помилки повертаються у форматі `application/problem+json` з `traceId`.

---

## 2.6 Моделювання користувацького досвіду та транзакційних сценаріїв (Use Cases)

### 2.6.1 Діаграма прецедентів

Діаграму прецедентів спроєктовано в CASE-інструменті StarUML за нотацією UML 2.5 (файл моделі `docs/uml/EventMarket_UseCase.mdj`).

![Рис. 2.x. Діаграма прецедентів системи EventMarket (StarUML)](uml/EventMarket_UseCase.png)

**Межі системи (Subject).** Прямокутник `EventMarket` охоплює функції шести прикладних сервісів. Identity Provider (Keycloak), платіжний провайдер і поштовий сервіс розташовано поза межами системи як вторинних акторів, бо їхній код не розробляється в межах проєкту.

| Елемент | Тип | Призначення |
| --- | --- | --- |
| Користувач | Абстрактний первинний актор | Узагальнює всіх автентифікованих користувачів; асоційований із прецедентом «Автентифікуватися» |
| Покупець, Менеджер каталогу, Оператор складу | Первинні актори | Успадковують права актора «Користувач» (узагальнення) і мають власні прецеденти за ролями `customer`, `catalog_manager`, `warehouse_operator` |
| Інженер експлуатації (SRE) | Первинний актор | Моніторинг Saga та Dead Letter Topic |
| Keycloak (Identity Provider), Платіжний провайдер, Поштовий сервіс (SMTP) | Вторинні актори | Зовнішні системи, до яких звертаються прецеденти (направлена асоціація від прецедента до актора) |
| «include» | Обов'язкова залежність | «Оформити замовлення» завжди включає «Розрахувати регіональну ціну», «Зарезервувати залишки», «Авторизувати платіж»; «Переглянути картку товару» повторно використовує «Розрахувати регіональну ціну» (DRY) |
| «extend» | Умовне розширення | «Повернути збережену відповідь» (повторний `Idempotency-Key`), «Скасувати замовлення з компенсацією» (`InventoryRejected`, `PaymentFailed`, TTL резерву), «Повернути платіж» (скасування після авторизації), «Повторно обробити повідомлення DLT» |
| Узагальнення прецедентів | Ієрархія | «Поповнити залишок» (`RESTOCK`) і «Списати залишок» (`CORRECTION`) є окремими випадками «Скоригувати залишок товару» |

Специфікації нижче описують два прецеденти з найбільшим транзакційним ризиком: UC-01 (розподілена транзакція Saga з грошима) та UC-02 (зміна залишку у двох сховищах — PostgreSQL і Redis).

### 2.6.2 UC-01. Оформлення замовлення з резервуванням і оплатою

| Поле | Значення |
| --- | --- |
| ID та назва | UC-01. Оформлення замовлення з резервуванням залишків і авторизацією платежу |
| Первинний актор | Покупець (роль `customer`) |
| Вторинні актори | Keycloak (видача та перевірка JWT), Платіжний провайдер (авторизація платежу), Поштовий сервіс (SMTP) |
| Короткий опис | Покупець оформлює замовлення; система фіксує його без перепродажу залишків і без подвійного списання коштів та повідомляє покупця про підтвердження |
| Трасування | SRS-FUN-08, 09, 12–14, 18, 21–25; SRS-NFR-PERF-02, PERF-04, CONS-01…03; API-REQ-01, API-REQ-03; DF-01 |

#### Preconditions (передумови)

| Тип | Передумова |
| --- | --- |
| Продуктова | Покупець автентифікований у Keycloak, має дійсний access-токен (не старший за 15 хв) з роллю `customer` |
| Продуктова | У кошику SPA є від 1 до 50 позицій, кількість кожної — 1..100; усі SKU мають статус `ACTIVE` і регіональну ціну для обраного регіону (UA, EU або US) |
| Продуктова | SPA згенерувала `Idempotency-Key` для цієї спроби оформлення |
| Інфраструктурна | API Gateway, Order, Catalog, Inventory, Payment, Notification мають статус Ready (readiness-проба `/readyz` повертає `200`) |
| Інфраструктурна | Kafka: щонайменше 2 з 3 брокерів у ISR для топіків `order.events`, `inventory.events`, `payment.events` (`min.insync.replicas=2`) |
| Інфраструктурна | Order DB приймає транзакції; у пулі `pgxpool` є вільне з'єднання; міграції схеми застосовано (таблиці `orders`, `order_items`, `outbox`, `idempotency_keys`, `processed_events`) |
| Інфраструктурна | Redis Inventory містить ключі `stock:{sku}` для всіх позицій (після старту виконано синхронізацію з Inventory DB, `inventory_drift_items = 0`) |
| Інфраструктурна | Circuit Breaker клієнтів Catalog і платіжного провайдера в стані Closed або Half-Open |

#### Main Success Scenario (Happy Path)

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | Покупець підтверджує оформлення кошика | SPA надсилає `POST /v1/orders` з `Authorization: Bearer`, `Idempotency-Key`, тілом `{region, items[]}`. API Gateway перевіряє розмір тіла (≤ 64 KiB), JWT (RS256, `iss`, `aud`, `exp`), роль `customer`, ліміт Token Bucket за `sub`, схему OpenAPI |
| 2 | — | Шлюз викликає gRPC `OrderService.CreateOrder`. Auth Interceptor повторно перевіряє JWT; Validation Interceptor перевіряє діапазони полів |
| 3 | — | CreateOrder Use Case відкриває транзакцію і виконує `SELECT response, request_hash FROM idempotency_keys WHERE customer_id = $1 AND idem_key = $2` — запис відсутній |
| 4 | — | Catalog gRPC Client викликає `BatchGetPrices(skus, region)` (дедлайн 300 мс); Catalog Service читає `regional_prices` за PK (`sku`, `region`) і повертає ціни в мінімальних одиницях |
| 5 | — | Order Aggregate обчислює `total := Σ(amount_minor × quantity)`, статус `PENDING`. pgx Unit of Work в одній транзакції виконує `INSERT` в `orders`, `order_items`, `outbox` (`OrderCreated`), `idempotency_keys` (відповідь, SHA-256 тіла, `expires_at = now() + 24 год`) і `COMMIT` |
| 6 | Покупець бачить екран «Замовлення прийнято, очікуйте підтвердження» | Шлюз повертає `202 Accepted`, `Location: /v1/orders/{orderId}`, тіло `{orderId, status: PENDING, createdAt}` |
| 7 | — | Outbox Relay Worker вибирає подію (`FOR UPDATE SKIP LOCKED`), публікує в `order.events` з ключем `order_id` і `acks=all`, встановлює `published_at` |
| 8 | — | Inventory Service отримує `OrderCreated`, виконує Lua-скрипт: перевіряє `stock:{sku} ≥ quantity` для всіх позицій, зменшує залишки і створює `res:{order_id}` з TTL 900 с; у транзакції PostgreSQL записує `reservations` (`ACTIVE`), `outbox` (`InventoryReserved`), `processed_events` |
| 9 | — | Payment Service отримує `InventoryReserved`, викликає API платіжного провайдера з ключем ідемпотентності `order_id`; провайдер повертає `authorized`; сервіс у транзакції записує `payments` (`AUTHORIZED`, UNIQUE `order_id`), `outbox` (`PaymentAuthorized`), `processed_events` |
| 10 | — | Order Service отримує `PaymentAuthorized`; Idempotency Guard перевіряє `event_id`; Saga Reaction Handler виконує `SELECT … FOR UPDATE`, `Order.Confirm()`, `UPDATE orders SET status = 'CONFIRMED', version = version + 1`, `INSERT` в `order_status_history`, `outbox` (`OrderConfirmed`), `processed_events` і `COMMIT` |
| 11 | — | Inventory Service отримує `OrderConfirmed`, переводить резерв у `COMMITTED` і видаляє TTL ключа `res:{order_id}` |
| 12 | Покупець відкриває сторінку замовлення | SPA опитує `GET /v1/orders/{orderId}` (інтервал 1 с, не більше 10 разів); Order Query Handler виконує `SELECT … WHERE order_id = $1 AND customer_id = $2` і повертає `status: CONFIRMED`, `ETag` |
| 13 | Покупець отримує лист «Замовлення підтверджено» | Notification Service отримує `OrderConfirmed`, перевіряє UNIQUE `notifications.event_id`, формує лист мовою `locale` і надсилає через SMTP + STARTTLS; записує статус `SENT` |

#### Postconditions (постумови)

1. У Order DB існує рядок `orders` зі статусом `CONFIRMED`, `version = 2`, сумою та знімком цін у `order_items`; `order_status_history` містить переходи `PENDING → CONFIRMED`.
2. `idempotency_keys` містить ключ запиту на 24 год: повторний запит повертає ту саму відповідь без нового замовлення.
3. У Inventory DB `reservations.status = COMMITTED`; у Redis залишок зменшено на замовлену кількість; `inventory_drift_items = 0`.
4. У Payment DB існує один рядок `payments` зі статусом `AUTHORIZED` для `order_id`.
5. У кожній `outbox` події позначено `published_at`; у кожній `processed_events` зафіксовано оброблені `event_id`.
6. Трасування в Jaeger містить один `trace_id` для кроків 1–13; тривалість від кроку 7 до кроку 10 — p95 ≤ 3 с (SRS-NFR-PERF-04).

#### Alternative Flows

##### AF-01A. Повторне надсилання запиту після мережевого тайм-ауту (тип 1)

| Поле | Значення |
| --- | --- |
| Старт із кроку | 1 |
| Умова-тригер | SPA не отримала відповіді (тайм-аут 10 с або розрив з'єднання) і повторно надсилає запит із тим самим `Idempotency-Key` і тим самим тілом |
| Повернення на крок | 6 |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | Покупець натискає «Повторити» (або SPA повторює запит автоматично) | Кроки 1–2 Happy Path |
| 2 | — | На кроці 3 запис у `idempotency_keys` знайдено, SHA-256 тіла збігається. Use case повертає збережену відповідь без виклику Catalog і без нових записів у БД |
| 3 | — | Перехід до кроку 6: покупець отримує `202` з тим самим `orderId` |

##### AF-01B. Зміна регіону під час оформлення (тип 1)

| Поле | Значення |
| --- | --- |
| Старт із кроку | 1 |
| Умова-тригер | Покупець змінює регіон доставки (наприклад, UA → EU) після формування кошика |
| Повернення на крок | 1 |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | Покупець обирає інший регіон | SPA запитує `GET /v1/products/{sku}?region=EU` для кожної позиції; Catalog Service повертає ціну в EUR і `fxRateDate` |
| 2 | Покупець підтверджує нову суму | SPA генерує новий `Idempotency-Key` (тіло змінилося) і повертається до кроку 1 Happy Path |

##### AF-01C. SKU архівовано або немає ціни для регіону (тип 2)

| Поле | Значення |
| --- | --- |
| Старт із кроку | 4 |
| Умова-тригер | `BatchGetPrices` повертає SKU в `not_found_skus` або з `active = false` |
| Повернення на крок | 1 |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | — | Use case виконує `ROLLBACK` (записів ще немає), повертає `FAILED_PRECONDITION`; шлюз відповідає `422` (RFC 9457) з переліком недоступних SKU в `errors[]`. Ключ ідемпотентності не зберігається |
| 2 | Покупець бачить «Товар SKU-1001 більше недоступний» і видаляє позицію з кошика | SPA генерує новий `Idempotency-Key` і повертається до кроку 1 Happy Path |

##### AF-01D. `Idempotency-Key` уже використано з іншим тілом (тип 2)

| Поле | Значення |
| --- | --- |
| Старт із кроку | 3 |
| Умова-тригер | Запис ключа знайдено, але SHA-256 тіла не збігається (покупець змінив кошик, а SPA не згенерувала новий ключ) |
| Повернення на крок | 1 |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | — | Use case повертає `ALREADY_EXISTS`; шлюз відповідає `409` з посиланням на перше замовлення |
| 2 | Покупець підтверджує оформлення ще раз | SPA генерує новий ключ і повертається до кроку 1 Happy Path |

##### AF-01E. Недостатній залишок (тип 2)

| Поле | Значення |
| --- | --- |
| Старт із кроку | 8 |
| Умова-тригер | Lua-скрипт виявляє `stock:{sku} < quantity` хоча б для однієї позиції |
| Повернення на крок | 1 (нове замовлення) |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | — | Скрипт не змінює жодного залишку (перевірка всіх позицій до зменшення). Inventory Service записує `outbox` (`InventoryRejected`, перелік SKU) |
| 2 | — | Order Service встановлює `CANCELLED`, `cancel_reason = INVENTORY_REJECTED`, публікує `OrderCancelled`. Платіж не ініціюється |
| 3 | Покупець бачить статус «Скасовано: недостатньо товару» і лист із переліком SKU | Notification Service надсилає лист. Покупець може змінити кількість і почати з кроку 1 Happy Path з новим ключем |

#### Exception Flows

##### EF-01A. Платіжний провайдер недоступний

| Поле | Значення |
| --- | --- |
| Назва збою | Тайм-аут або помилка 5xx платіжного провайдера |
| Умова тригеру | На кроці 9 виклик провайдера перевищує дедлайн 5 с або повертає 5xx; Circuit Breaker переходить в Open після ≥ 50 % помилок у вікні 20 запитів |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | Покупець бачить статус «Обробляємо оплату» (`PENDING`) | Retry / DLT Handler Payment Service повторює виклик до 5 разів (100 мс × 2ⁿ, jitter ±20 %) з тим самим ключем ідемпотентності `order_id`, тому повтор не створює другого списання. Offset Kafka не фіксується до завершення обробки |
| 2 | — | Якщо спроби вичерпано або Circuit Breaker в Open: Payment Service у транзакції записує `payments` (`FAILED`, код помилки) і `outbox` (`PaymentFailed`, `reason = PROVIDER_UNAVAILABLE`) |
| 3 | — | Inventory Service отримує `PaymentFailed`: Lua-скрипт повертає залишки (`INCRBY`), видаляє `res:{order_id}`, у транзакції записує `reservations.status = RELEASED` і `InventoryReleased` |
| 4 | Покупець бачить «Оплата не пройшла, кошти не списано. Спробуйте пізніше» і отримує лист | Order Service встановлює `CANCELLED`, `cancel_reason = PAYMENT_FAILED`, записує `OrderCancelled`. Метрика `saga_compensations_total` збільшується; при зростанні > 5 % за 5 хв SRE отримує алерт |

##### EF-01B. Order DB недоступна під час прийняття замовлення

| Поле | Значення |
| --- | --- |
| Назва збою | Відмова PostgreSQL на синхронному шляху |
| Умова тригеру | На кроці 3 або 5 немає з'єднання (`pgxpool` тайм-аут 1 с) або `COMMIT` повертає помилку |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | — | Транзакція відкочується (`ROLLBACK` або розрив з'єднання до `COMMIT` — PostgreSQL не фіксує жодного рядка). Оскільки подія `OrderCreated` записується лише в `outbox` тієї самої транзакції, у Kafka нічого не потрапляє, тому резерв і платіж не ініціюються |
| 2 | Покупець бачить «Сервіс тимчасово недоступний, спробуйте через 5 с»; кошик зберігається в SPA | Order Service повертає `UNAVAILABLE`, шлюз — `503` з `Retry-After: 5`. Readiness-проба Order Service повертає `503`, і Kubernetes виводить pod з балансування до відновлення БД |
| 3 | Повторне натискання з тим самим `Idempotency-Key` | Запит обробляється як новий (ключ не був збережений), повторне створення замовлення неможливе |

##### EF-01C. Kafka недоступна після фіксації замовлення

| Поле | Значення |
| --- | --- |
| Назва збою | Менше 2 брокерів у ISR, публікація неможлива |
| Умова тригеру | На кроці 7 продюсер отримує `NOT_ENOUGH_REPLICAS` або тайм-аут |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | Покупець бачить `PENDING` | Outbox Relay Worker не встановлює `published_at` і повторює публікацію кожні 500 мс; подія залишається в `outbox`, тому не втрачається (SRS-NFR-CONS-03). Прийняття нових замовлень продовжується, бо крок 5 не залежить від Kafka |
| 2 | — | Метрика `outbox_unpublished_events` > 1000 протягом 2 хв → алерт SRE |
| 3 | Покупець отримує підтвердження із затримкою | Після відновлення брокерів Relay публікує події в порядку `created_at`; Saga продовжується з кроку 8 |

##### EF-01D. Збій Order Service після авторизації платежу

| Поле | Значення |
| --- | --- |
| Назва збою | Pod Order Service зупинився під час обробки `PaymentAuthorized` |
| Умова тригеру | На кроці 10 процес завершився до `COMMIT` або до фіксації offset |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | Покупець бачить `PENDING` до 30 с | Транзакція не зафіксована → стан не змінено. Offset не зафіксовано → Kafka повторно доставляє `PaymentAuthorized` іншій репліці після ребалансування групи (session timeout 10 с) |
| 2 | — | Якщо збій стався після `COMMIT`, але до фіксації offset, повторна подія відкидається Idempotency Guard за `processed_events` — статус не змінюється вдруге, `OrderConfirmed` не дублюється |
| 3 | Покупець бачить `CONFIRMED` | Крок 11 Happy Path |

##### EF-01E. Резерв прострочено (Saga зависла)

| Поле | Значення |
| --- | --- |
| Назва збою | Немає події `PaymentAuthorized` або `PaymentFailed` протягом 15 хв після резервування |
| Умова тригеру | Payment Service недоступний довше TTL резерву |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | — | Фоновий процес Inventory Service щохвилини вибирає `reservations WHERE status = 'ACTIVE' AND expires_at < now()` (частковий індекс), повертає залишки в Redis, встановлює `EXPIRED` і публікує `InventoryReleased` з причиною `RESERVATION_EXPIRED` |
| 2 | Покупець бачить «Час на оплату вичерпано, замовлення скасовано» | Order Service встановлює `CANCELLED`, `cancel_reason = RESERVATION_EXPIRED`. Якщо пізніше надходить `PaymentAuthorized`, Order Service відхиляє перехід (замовлення в кінцевому статусі) і публікує компенсацію; Payment Service виконує повернення платежу (прецедент «Повернути платіж») |

### 2.6.3 UC-02. Коригування залишку товару

| Поле | Значення |
| --- | --- |
| ID та назва | UC-02. Коригування залишку товару (поповнення або списання) |
| Первинний актор | Оператор складу (роль `warehouse_operator`) |
| Вторинні актори | Keycloak |
| Короткий опис | Оператор вносить фактичний прихід або списання товару; система змінює доступний залишок в PostgreSQL і Redis без від'ємних значень і без подвійного застосування |
| Трасування | SRS-FUN-16, SRS-FUN-17, SRS-NFR-CONS-01, SRS-NFR-CONS-04; API-REQ-06, API-RPC-07; DF-03 |

#### Preconditions (передумови)

| Тип | Передумова |
| --- | --- |
| Продуктова | Оператор автентифікований, токен містить роль `warehouse_operator`; відкрито форму коригування товару |
| Продуктова | SKU існує в `stock_items`; оператор указав `delta ≠ 0` у межах −100000..100000 і причину `RESTOCK` (поповнення) або `CORRECTION` (списання чи інвентаризація) |
| Інфраструктурна | Inventory Service у стані Ready; Inventory DB приймає транзакції; роль сервісу має права `INSERT` на `stock_adjustments` і не має прав `UPDATE`/`DELETE` на цю таблицю |
| Інфраструктурна | Redis Inventory доступний; метрика `inventory_drift_items = 0` |

#### Main Success Scenario (Happy Path)

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | Оператор вводить SKU, кількість і причину та підтверджує | SPA надсилає `POST /v1/inventory/stock-adjustments` з `Idempotency-Key` і тілом `{sku, delta, reason}`. API Gateway перевіряє розмір тіла, JWT, роль `warehouse_operator`, Rate Limiting, схему з `additionalProperties: false` |
| 2 | — | Шлюз викликає `InventoryService.CreateStockAdjustment`; Auth Interceptor і Validation Interceptor повторно перевіряють токен, роль і діапазон `delta` |
| 3 | — | Сервіс відкриває транзакцію і перевіряє `SELECT … FROM stock_adjustments WHERE operator_id = $1 AND idem_key = $2` — запис відсутній |
| 4 | — | `UPDATE stock_items SET available = available + $delta, version = version + 1 WHERE sku = $sku AND available + $delta >= 0 RETURNING available, reserved` — оновлено 1 рядок |
| 5 | — | `INSERT INTO stock_adjustments (sku, delta, reason, operator_id, idem_key, request_hash)` і `COMMIT` |
| 6 | — | Після `COMMIT` сервіс виконує `INCRBY stock:{sku} delta` у Redis і записує метрику `inventory_adjustments_total{reason}` |
| 7 | Оператор бачить оновлений залишок | Шлюз повертає `201 Created` з `StockLevel {sku, available, reserved}` |

#### Postconditions (постумови)

1. `stock_items.available` змінено на `delta`, `version` збільшено на 1; значення не менше 0 (CHECK `available >= 0`).
2. `stock_adjustments` містить незмінний запис із `operator_id` (`sub` токена), причиною, `idem_key` і хешем тіла — журнал аудиту.
3. Значення `stock:{sku}` у Redis дорівнює `available` у PostgreSQL; `inventory_drift_items = 0`.

#### Alternative Flows

##### AF-02A. Оператор змінює тип операції (тип 1)

| Поле | Значення |
| --- | --- |
| Старт із кроку | 1 |
| Умова-тригер | Оператор обирає «Списання (CORRECTION)» замість «Поповнення (RESTOCK)» |
| Повернення на крок | 1 |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | Оператор перемикає тип операції | SPA змінює знак `delta` на від'ємний і показує поточний залишок з `GET`-запиту картки товару |
| 2 | Оператор підтверджує | Повернення до кроку 1 Happy Path |

##### AF-02B. Списання більше за доступний залишок (тип 2)

| Поле | Значення |
| --- | --- |
| Старт із кроку | 4 |
| Умова-тригер | `available + delta < 0`: `UPDATE` повертає 0 рядків |
| Повернення на крок | 1 |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | — | Сервіс виконує `ROLLBACK`, повертає `FAILED_PRECONDITION`; шлюз відповідає `409` з поточним `available` у `detail`. Redis не змінюється |
| 2 | Оператор бачить «Неможливо списати 30 од.: доступно 12» і виправляє кількість | Повернення до кроку 1 Happy Path з новим `Idempotency-Key` |

##### AF-02C. Повторне надсилання форми (тип 1)

| Поле | Значення |
| --- | --- |
| Старт із кроку | 3 |
| Умова-тригер | Запис з тим самим `operator_id` та `idem_key` уже існує, хеш тіла збігається |
| Повернення на крок | 7 |

| Крок | Дія актора | Реакція та відповідь системи |
| --- | --- | --- |
| 1 | — | Сервіс не змінює залишок і повертає поточний `StockLevel`; шлюз відповідає `201` (та сама відповідь). Інший хеш тіла → `409` |

#### Exception Flows

##### EF-02A. Redis недоступний після фіксації в PostgreSQL

| Поле | Значення |
| --- | --- |
| Назва збою | Розбіжність залишку між PostgreSQL і Redis |
| Умова тригеру | На кроці 6 `INCRBY` повертає помилку з'єднання після успішного `COMMIT` |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | Оператор бачить `201` і нове значення залишку (джерело істини — PostgreSQL) | Сервіс не відкочує транзакцію PostgreSQL; SKU записується в журнал помилок синхронізації з `trace_id`, а метрика `inventory_redis_sync_failures_total` збільшується |
| 2 | — | Фоновий процес звірки кожні 10 с порівнює `stock_items.available − Σ активних резервів` зі значенням у Redis і перезаписує ключ (`SET` у Lua-скрипті з перевіркою версії). Метрика `inventory_drift_items` повертається до 0 не пізніше ніж через 60 с після відновлення Redis (SRS-NFR-CONS-04) |
| 3 | — | До завершення звірки нові резервування для цього SKU відхиляються як `TransientError` і повторюються (EF-01 Inventory), тому перепродаж неможливий |

##### EF-02B. Inventory DB недоступна

| Поле | Значення |
| --- | --- |
| Назва збою | Відмова PostgreSQL під час коригування |
| Умова тригеру | На кроці 3–5 немає з'єднання або `COMMIT` повертає помилку |

| Крок | Дії для UI / користувача | Технічні дії сервера та БД |
| --- | --- | --- |
| 1 | — | Транзакція не зафіксована; Redis не змінювався (крок 6 виконується лише після `COMMIT`) |
| 2 | Оператор бачить «Сервіс складу тимчасово недоступний, дані не змінено» | Сервіс повертає `UNAVAILABLE`, шлюз — `503` з `Retry-After: 5`; подія журналюється з `trace_id` |
| 3 | Оператор повторює з тим самим `Idempotency-Key` | Після відновлення БД запит виконується як новий (ключ не був збережений) |

---

## 2.7 Проєктування та документування моделей даних (ERD / NoSQL Schema)

Шар збереження даних реалізовано за принципом «база даних на сервіс» ([SRS, CON-03](srs.md#23-обмеження-constraints)): кожен контейнер володіє власною базою PostgreSQL 16, міжсервісні зовнішні ключі відсутні, а посилання між сервісами (`order_id`, `sku`, `customer_id`) є логічними і узгоджуються через події Saga. Атомарне резервування залишків виконується в Redis ([SRS-FUN-14](srs.md#srs-fun-14)), PostgreSQL Inventory DB є джерелом відновлення ([SRS-FUN-16](srs.md#srs-fun-16)).

### Загальні правила моделі даних

| Правило | Рішення | Обґрунтування |
| --- | --- | --- |
| Ідентифікатори | `UUID` версії 7 (генерується застосунком) | Часова впорядкованість зберігає локальність B-Tree індексу; ідентифікатор відомий до запису в БД і передається в події |
| Грошові суми | `BIGINT` у мінімальних одиницях валюти (`*_minor`) + `CHAR(3)` ISO 4217 | Відсутність похибок округлення `FLOAT`; збіг з `int64` у Protobuf і `integer/int64` в OpenAPI |
| Дати й час | `TIMESTAMPTZ` (UTC) | Однозначність для мультирегіональних даних |
| Статуси | PostgreSQL `ENUM` | Обмеження допустимих значень на рівні СУБД; збіг з enum в API |
| Optimistic locking | `version INTEGER` в агрегатах | Виявлення конкурентних змін (`UPDATE … WHERE version = $v`) |
| Soft delete | `deleted_at` лише для `products` | Замовлення та платежі не видаляються (аудит), товари архівуються |
| Службові таблиці | `outbox`, `processed_events` у кожній БД сервісу-учасника Saga | Transactional Outbox ([SRS-FUN-12](srs.md#srs-fun-12)), Idempotent Consumer ([SRS-FUN-23](srs.md#srs-fun-23)) |

### 2.7.1 Order DB (Order Service)

```mermaid
erDiagram
    direction LR
    orders ||--|{ order_items : "містить"
    orders ||--o{ order_status_history : "журнал статусів"
    orders ||--o| idempotency_keys : "створене за ключем"
    orders ||--o{ outbox : "події агрегату"

    orders {
        UUID order_id PK "UUIDv7"
        UUID customer_id "sub із JWT"
        CHAR(2) region "UA, EU, US"
        CHAR(3) currency "ISO 4217"
        VARCHAR(5) locale "uk, en"
        BIGINT total_minor "сума в копійках/центах"
        order_status status "ENUM"
        VARCHAR(32) cancel_reason "NULL, якщо не скасовано"
        INTEGER version "optimistic locking"
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }
    order_items {
        UUID order_id PK, FK
        SMALLINT line_no PK "1..50"
        VARCHAR(64) sku
        INTEGER quantity "1..100"
        BIGINT unit_price_minor "ціна на момент замовлення"
    }
    order_status_history {
        BIGINT id PK "IDENTITY"
        UUID order_id FK
        order_status from_status "NULL для першого запису"
        order_status to_status
        UUID event_id "подія-причина"
        TIMESTAMPTZ changed_at
    }
    idempotency_keys {
        UUID customer_id PK
        VARCHAR(64) idem_key PK "заголовок Idempotency-Key"
        CHAR(64) request_hash "SHA-256 тіла запиту"
        UUID order_id FK, UK
        SMALLINT response_code
        JSONB response_body
        TIMESTAMPTZ expires_at "created_at + 24 год"
    }
    outbox {
        UUID event_id PK "UUIDv7"
        UUID aggregate_id "order_id"
        VARCHAR(64) event_type "OrderCreated, OrderConfirmed..."
        BYTEA payload "Protobuf"
        JSONB headers "traceparent, schema_id"
        TIMESTAMPTZ created_at
        TIMESTAMPTZ published_at "NULL = не опубліковано"
    }
    processed_events {
        VARCHAR(64) consumer_group PK
        UUID event_id PK
        TIMESTAMPTZ processed_at
    }
```

| Таблиця | Поле | Тип | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `orders` | `order_id` | `UUID` | PK | UUIDv7 замовлення |
| | `customer_id` | `UUID` | NOT NULL | `sub` із JWT; перевірка власника ([SRS-FUN-10](srs.md#srs-fun-10)) |
| | `region` | `CHAR(2)` | CHECK IN ('UA','EU','US') | Регіон ціноутворення |
| | `currency` | `CHAR(3)` | CHECK IN ('UAH','EUR','USD') | Валюта замовлення |
| | `locale` | `VARCHAR(5)` | CHECK IN ('uk','en') | Мова сповіщень |
| | `total_minor` | `BIGINT` | CHECK ≥ 0 | Сума замовлення |
| | `status` | `order_status` | NOT NULL, DEFAULT 'PENDING' | `PENDING`, `CONFIRMED`, `CANCELLED` ([SRS-FUN-11](srs.md#srs-fun-11)) |
| | `cancel_reason` | `VARCHAR(32)` | CHECK (`status` = 'CANCELLED') = (`cancel_reason` IS NOT NULL) | `INVENTORY_REJECTED`, `PAYMENT_FAILED`, `RESERVATION_EXPIRED` |
| | `version` | `INTEGER` | NOT NULL, DEFAULT 1 | Optimistic locking, повертається як `ETag` |
| | `created_at`, `updated_at` | `TIMESTAMPTZ` | NOT NULL | Час створення та зміни |
| `order_items` | `order_id`, `line_no` | `UUID`, `SMALLINT` | PK (складений); FK → `orders` ON DELETE CASCADE | Позиція замовлення, 1..50 |
| | `sku` | `VARCHAR(64)` | NOT NULL | Логічне посилання на Catalog |
| | `quantity` | `INTEGER` | CHECK BETWEEN 1 AND 100 | Кількість |
| | `unit_price_minor` | `BIGINT` | CHECK ≥ 0 | Знімок ціни на момент замовлення |
| `order_status_history` | `id` | `BIGINT` | PK, IDENTITY | Журнал переходів статусу (аудит) |
| | `order_id` | `UUID` | FK → `orders` | |
| | `from_status`, `to_status` | `order_status` | `from_status` NULL для першого запису | |
| | `event_id` | `UUID` | NULL для команди API | Подія Saga, що спричинила перехід |
| `idempotency_keys` | `customer_id`, `idem_key` | `UUID`, `VARCHAR(64)` | PK (складений) | Ключ повторюваної команди ([SRS-FUN-09](srs.md#srs-fun-09)) |
| | `request_hash` | `CHAR(64)` | NOT NULL | SHA-256 тіла запиту (hex) |
| | `order_id` | `UUID` | FK → `orders`, UNIQUE | |
| | `response_code`, `response_body` | `SMALLINT`, `JSONB` | NOT NULL | Збережена відповідь першої обробки |
| | `expires_at` | `TIMESTAMPTZ` | NOT NULL | `created_at + 24 год` |
| `outbox` | `event_id` | `UUID` | PK | Ідентифікатор події (дорівнює `EventEnvelope.event_id`) |
| | `aggregate_id` | `UUID` | NOT NULL | `order_id`, ключ партиціонування Kafka |
| | `event_type` | `VARCHAR(64)` | NOT NULL | Тип події Saga |
| | `payload` | `BYTEA` | NOT NULL | Серіалізований Protobuf `EventEnvelope` |
| | `headers` | `JSONB` | NOT NULL | `traceparent`, `schema_id` |
| | `published_at` | `TIMESTAMPTZ` | NULL до публікації | Встановлюється relay після `acks=all` ([SRS-FUN-13](srs.md#srs-fun-13)) |
| `processed_events` | `consumer_group`, `event_id` | `VARCHAR(64)`, `UUID` | PK (складений) | Дедуплікація подій |

### 2.7.2 Catalog DB (Catalog Service)

```mermaid
erDiagram
    direction LR
    products ||--|{ product_translations : "локалізація"
    products ||--o{ regional_prices : "ціни за регіонами"
    fx_rates |o--o{ regional_prices : "курс перерахунку"

    products {
        VARCHAR(64) sku PK
        product_status status "ENUM: ACTIVE, ARCHIVED"
        BIGINT base_price_minor "у UAH"
        INTEGER version
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
        TIMESTAMPTZ deleted_at "soft delete"
    }
    product_translations {
        VARCHAR(64) sku PK, FK
        VARCHAR(5) locale PK "uk, en"
        VARCHAR(200) name
        TEXT description
    }
    regional_prices {
        VARCHAR(64) sku PK, FK
        CHAR(2) region PK "UA, EU, US"
        CHAR(3) currency "ISO 4217"
        BIGINT amount_minor
        BIGINT fx_rate_id FK "NULL для UA"
        INTEGER version "If-Match, optimistic locking"
        UUID updated_by "sub із JWT (аудит)"
        TIMESTAMPTZ updated_at
    }
    fx_rates {
        BIGINT fx_rate_id PK "IDENTITY"
        CHAR(3) base_currency "UAH"
        CHAR(3) quote_currency "EUR, USD"
        NUMERIC rate "NUMERIC(18,8)"
        DATE rate_date UK "UK разом з валютами"
        TIMESTAMPTZ fetched_at
    }
```

| Таблиця | Ключ | Призначення |
| --- | --- | --- |
| `products` | PK `sku` | Товар; `status` ENUM (`ACTIVE`, `ARCHIVED`), `deleted_at` для soft delete, базова ціна в UAH |
| `product_translations` | PK (`sku`, `locale`), FK → `products` | Назва та опис мовою `uk`/`en` ([SRS-FUN-04](srs.md#srs-fun-04)) |
| `regional_prices` | PK (`sku`, `region`), FK → `products`, FK → `fx_rates` | Ціна для регіону; `fx_rate_id` фіксує курс перерахунку ([SRS-FUN-05](srs.md#srs-fun-05)) |
| `fx_rates` | PK `fx_rate_id`, UNIQUE (`base_currency`, `quote_currency`, `rate_date`) | Офіційний курс НБУ; `NUMERIC(18,8)` |

### 2.7.3 Inventory DB (Inventory Service) та Stock Store (Redis)

```mermaid
erDiagram
    direction LR
    stock_items ||--o{ reservation_items : "резервується"
    reservations ||--|{ reservation_items : "містить"
    stock_items ||--o{ stock_adjustments : "коригування"

    stock_items {
        VARCHAR(64) sku PK
        INTEGER available "CHECK >= 0"
        INTEGER reserved "CHECK >= 0"
        INTEGER version
        TIMESTAMPTZ updated_at
    }
    reservations {
        UUID reservation_id PK
        UUID order_id UK "одне резервування на замовлення"
        reservation_status status "ENUM"
        TIMESTAMPTZ expires_at "created_at + 15 хв"
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }
    reservation_items {
        UUID reservation_id PK, FK
        VARCHAR(64) sku PK, FK
        INTEGER quantity "1..100"
    }
    stock_adjustments {
        BIGINT id PK "IDENTITY"
        VARCHAR(64) sku FK
        INTEGER delta "+ поповнення, - списання"
        VARCHAR(32) reason "RESTOCK, CORRECTION"
        UUID operator_id "sub із JWT"
        VARCHAR(64) idem_key UK "Idempotency-Key, UK разом з operator_id"
        CHAR(64) request_hash "SHA-256 тіла запиту"
        TIMESTAMPTZ created_at
    }
```

```mermaid
classDiagram
    direction LR
    class StockKey {
        <<Redis String>>
        key : stock-SKU
        value : INTEGER available
        TTL : немає
    }
    class ReservationKey {
        <<Redis Hash>>
        key : res-ORDER_ID
        field : sku
        value : INTEGER quantity
        TTL : 900 с
    }
    class RateLimitKey {
        <<Redis Hash, Rate Limit Store>>
        key : rl-SUB
        tokens : INTEGER 0..20
        ts : INTEGER unix ms
        TTL : 120 с
    }
    ReservationKey ..> StockKey : SKU → stock-SKU
```

| Сховище / таблиця | Ключ | Призначення |
| --- | --- | --- |
| `stock_items` | PK `sku` | Залишок; CHECK `available` ≥ 0 AND `reserved` ≥ 0 |
| `reservations` | PK `reservation_id`, UNIQUE `order_id` | Резервування; `status` ENUM (`ACTIVE`, `CONFIRMED`, `RELEASED`, `EXPIRED`); `expires_at` для TTL ([SRS-FUN-15](srs.md#srs-fun-15)) |
| `reservation_items` | PK (`reservation_id`, `sku`), FK → `reservations`, FK → `stock_items` | Позиції резервування |
| `stock_adjustments` | PK `id`, FK → `stock_items` | Журнал поповнень і коригувань оператором складу ([SRS-FUN-17](srs.md#srs-fun-17)) |
| `outbox`, `processed_events` | як в Order DB | Події `InventoryReserved`, `InventoryRejected`, `InventoryReleased` |
| Redis `stock-SKU` | String | Доступний залишок; змінюється лише Lua-скриптом `reserve.lua` |
| Redis `res-ORDER_ID` | Hash, TTL 900 с | Позиції резерву; ідемпотентність повторної обробки `OrderCreated` |
| Redis `rl-SUB` | Hash, TTL 120 с | Стан Token Bucket API Gateway (окремий екземпляр Rate Limit Store) |

Позначення `SKU`, `ORDER_ID`, `SUB` у ключах Redis підставляються значеннями; фактичний формат ключа — `stock:{sku}`.

### 2.7.4 Payment DB та Notification DB

```mermaid
erDiagram
    payments ||--o{ payment_attempts : "спроби виклику PSP"

    payments {
        UUID payment_id PK
        UUID order_id UK "ключ ідемпотентності PSP"
        BIGINT amount_minor
        CHAR(3) currency
        payment_status status "ENUM"
        VARCHAR(64) psp_reference "ID транзакції у PSP"
        VARCHAR(32) failure_code
        INTEGER version
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }
    payment_attempts {
        BIGINT id PK "IDENTITY"
        UUID payment_id FK
        VARCHAR(16) operation "AUTHORIZE, REFUND"
        SMALLINT http_status
        INTEGER latency_ms
        TIMESTAMPTZ created_at
    }
```

```mermaid
erDiagram
    notifications ||--o{ delivery_attempts : "спроби доставки"

    notifications {
        UUID notification_id PK
        UUID event_id UK "дедуплікація події"
        UUID order_id
        UUID customer_id "email отримується з IdP"
        notification_channel channel "ENUM: EMAIL"
        VARCHAR(5) locale "uk, en"
        VARCHAR(64) template_code
        notification_status status "ENUM"
        TIMESTAMPTZ created_at
        TIMESTAMPTZ sent_at
    }
    delivery_attempts {
        BIGINT id PK "IDENTITY"
        UUID notification_id FK
        SMALLINT attempt_no "1..5"
        VARCHAR(16) smtp_code
        TIMESTAMPTZ attempted_at
    }
```

| Таблиця | Ключ | Призначення |
| --- | --- | --- |
| `payments` | PK `payment_id`, UNIQUE `order_id` | Один платіж на замовлення; `order_id` є ключем ідемпотентності PSP ([SRS-FUN-18](srs.md#srs-fun-18)); `status` ENUM (`AUTHORIZED`, `FAILED`, `REFUNDED`); реквізити картки не зберігаються ([SRS, CON-06](srs.md#23-обмеження-constraints)) |
| `payment_attempts` | PK `id`, FK → `payments` | Журнал викликів PSP для аналізу Circuit Breaker ([SRS-FUN-20](srs.md#srs-fun-20)) |
| `notifications` | PK `notification_id`, UNIQUE `event_id` | Сповіщення; email не зберігається, отримується з IdP за `customer_id` ([SRS-NFR-SEC-05](srs.md#srs-nfr-sec-05)) |
| `delivery_attempts` | PK `id`, FK → `notifications` | Спроби доставки SMTP, не більше 5 |

### 2.7.5 План індексування

| Таблиця | Індекс | Тип | Запит, який оптимізує |
| --- | --- | --- | --- |
| `orders` | PK (`order_id`) | B-Tree | `GetOrder`, `SELECT … FOR UPDATE` у Saga Reaction Handler |
| `orders` | (`customer_id`, `created_at` DESC) | B-Tree | Перевірка власника та майбутній список замовлень покупця |
| `orders` | (`created_at`) WHERE `status` = 'PENDING' | B-Tree, частковий | Моніторинг замовлень, що зависли в `PENDING` |
| `order_status_history` | (`order_id`, `changed_at`) | B-Tree | Історія замовлення |
| `idempotency_keys` | PK (`customer_id`, `idem_key`) | B-Tree | Пошук ключа на кожному `POST /orders` |
| `idempotency_keys` | (`expires_at`) | B-Tree | Щогодинне видалення прострочених ключів |
| `outbox` (усі БД) | (`created_at`) WHERE `published_at` IS NULL | B-Tree, частковий | `SELECT … ORDER BY created_at LIMIT 100 FOR UPDATE SKIP LOCKED` у Outbox Relay ([SRS-NFR-PERF-05](srs.md#srs-nfr-perf-05)) |
| `outbox`, `processed_events` | партиціонування `RANGE (created_at / processed_at)` по добі | Партиції | Видалення історії через `DROP PARTITION` (outbox — 2 доби, processed_events — 14 діб > retention Kafka 7 діб) |
| `processed_events` | PK (`consumer_group`, `event_id`) | B-Tree | Перевірка дубліката на кожну подію |
| `regional_prices` | PK (`sku`, `region`) | B-Tree | `BatchGetPrices` за списком SKU ([SRS-NFR-PERF-03](srs.md#srs-nfr-perf-03)) |
| `reservations` | (`expires_at`) WHERE `status` = 'ACTIVE' | B-Tree, частковий | Фонове звільнення прострочених резервів |
| `reservation_items` | (`sku`) | B-Tree | Обслуговування FK і звірка з Redis ([SRS-NFR-CONS-04](srs.md#srs-nfr-cons-04)) |
| `stock_adjustments` | (`sku`, `created_at`) | B-Tree | Журнал коригувань товару |
| `payments` | UNIQUE (`order_id`) | B-Tree | Ідемпотентна авторизація ([SRS-NFR-CONS-02](srs.md#srs-nfr-cons-02)) |
| `notifications` | UNIQUE (`event_id`); (`order_id`) | B-Tree | Дедуплікація та пошук сповіщень замовлення |

GIN- та векторні індекси (HNSW, IVF) не застосовуються: система не виконує повнотекстового чи семантичного пошуку ([SRS, Scope](srs.md#13-обсяг-scope)).

---

---

## 2.8 Інтеграційний аудит та висновок про готовність архітектури до реалізації

### 2.8.1 Матриця узгодженості типів

| Атрибут | БД (2.7) | OpenAPI (2.5) | Protobuf (2.5) | Алгоритми (2.3.4) |
| --- | --- | --- | --- | --- |
| Ідентифікатор замовлення | `orders.order_id UUID` | `orderId: string, format: uuid` | `string order_id` | `order_id := UUIDv7()` |
| Сума | `total_minor BIGINT`, `unit_price_minor BIGINT` | `Money.amountMinor: integer, int64` | `Money.amount_minor int64` | `total := total + … amount_minor × quantity` |
| Валюта | `CHAR(3)` CHECK IN (UAH, EUR, USD) | `Currency` enum (UAH, EUR, USD) | `string currency` (ISO 4217) | — |
| Регіон | `CHAR(2)` CHECK IN (UA, EU, US) | `Region` enum (UA, EU, US) | `string region` | `Req.region` |
| Статус замовлення | ENUM `order_status` (PENDING, CONFIRMED, CANCELLED) | `OrderStatus` enum | `OrderStatus` (з `UNSPECIFIED = 0`) | `o.status := CONFIRMED / CANCELLED` |
| Причина скасування | `cancel_reason VARCHAR(32)` | `CancelReason` enum | `CancelReason` enum; `OrderCancelled.reason` | `o.cancel_reason := reason(M.type)` |
| Idempotency-Key | `idem_key VARCHAR(64)` | header, 8..64, pattern | metadata `idempotency-key`, 8..64 | `Req.key` |
| Кількість | `quantity INTEGER` CHECK 1..100 | `quantity: int32, 1..100` | `int32 quantity` | `Items[i].quantity` |
| Кількість позицій | `line_no SMALLINT` 1..50 | `items: 1..50` | `repeated items` (1..50) | `n > 50 → 400` |
| Час | `TIMESTAMPTZ` | `string, format: date-time` | `google.protobuf.Timestamp` | `now()` |
| TTL резерву | `reservations.expires_at`, Redis TTL 900 с | — | `InventoryReserved.expire_time` | `TTL := 900` |
| Ідентифікатор події | `outbox.event_id`, `processed_events.event_id UUID` | — | `EventEnvelope.event_id` | `M.event_id` |

Іменування часових полів відрізняється за конвенціями шарів (`created_at` у SQL, `createdAt` у JSON, `create_time` у Protobuf за Google AIP-142); відображення виконують адаптери, тип і семантика збігаються.

### 2.8.2 Виявлені та усунені розбіжності

| ID | Розбіжність | Шари | Виправлення |
| --- | --- | --- | --- |
| IM-01 | Сума в API як `number` (double), у БД `BIGINT` | API ↔ БД | `Money.amountMinor: integer/int64` в OpenAPI, `int64` у Protobuf |
| IM-02 | Алгоритм 3 записує `cancel_reason`, а в БД поля не було | Логіка ↔ БД | Додано `orders.cancel_reason` з CHECK; enum `CancelReason` в API і Protobuf |
| IM-03 | Алгоритм 1 брав ціну з `Items[i].price`, хоча API ціну не приймає | Логіка ↔ API | Ціна береться з `PriceMap` (Catalog gRPC); знімок у `unit_price_minor` |
| IM-04 | `Idempotency-Key`: в API до 64 символів, у БД `VARCHAR(255)` | API ↔ БД | `VARCHAR(64)`, однаковий pattern в API і `.proto` |
| IM-05 | Алгоритм 2 використовує TTL резерву, у БД не було `expires_at` | Логіка ↔ БД | Додано `reservations.expires_at`, частковий індекс, причина `RESERVATION_EXPIRED` |
| IM-06 | Алгоритм 3 веде журнал статусів, таблиці не було | Логіка ↔ БД | Додано `order_status_history` |
| IM-07 | `orderId` в API `uuid`, у чернетці БД `SERIAL` | API ↔ БД | `UUID` (v7) у всіх таблицях |
| IM-08 | `Order` у `.proto` без `version`, хоча API повертає `ETag` | API ↔ gRPC | Додано `int32 version = 9` |
| IM-09 | Маршрути `getProduct`, `upsertRegionalPrice`, `createStockAdjustment` не мали gRPC-методів, хоча на C4 Рівня 2 шлюз викликає Catalog та Inventory через gRPC | API ↔ gRPC | Додано `CatalogService.GetProduct`, `UpsertRegionalPrice` та `inventory_service.proto` |
| IM-10 | `If-Match` для ціни без поля версії в `regional_prices` | API ↔ БД | Додано `regional_prices.version` і `updated_by` (аудит) |
| IM-11 | `Idempotency-Key` для коригування залишку не мав місця збереження | API ↔ БД | Додано `stock_adjustments.idem_key`, `request_hash`, UNIQUE (`operator_id`, `idem_key`) |
| IM-12 | Немає списку замовлень, хоча індекс (`customer_id`, `created_at` DESC) спроєктовано | API ↔ БД | Додано `GET /orders` і `ListOrders` з курсорною пагінацією (≤ 50) |
| IM-13 | Обмеження мережевого рівня (64 KiB, `Content-Type`) не відображено в контракті | API | Додано відповіді `413`, `415`; `429` і `503` для всіх мутуючих маршрутів |

### 2.8.3 Production Readiness Report

| Критерій | Статус |
| --- | --- |
| Кожне поле запитів і відповідей API має місце збереження в БД відповідного сервісу | Виконано |
| Типи та діапазони значень збігаються в БД, OpenAPI, Protobuf і алгоритмах (табл. 2.8.1) | Виконано |
| Кожна сутність, з якою працюють алгоритми, існує в схемі даних | Виконано |
| Усі негативні сценарії алгоритмів мають код помилки в контракті | Виконано |
| Контракти синтаксично валідні (`openapi-spec-validator`, `protoc`) | Виконано |
| Між сервісами немає зовнішніх ключів (database per service) | Виконано |
| Кожен маршрут матриці 2.5.1 має `operationId` або RPC у контрактах, кожен крок UC-01 і UC-02 — компонент C4 Рівня 3 або контейнер Рівня 2 | Виконано |
| Критичні блокери (showstoppers) | Відсутні |

**Висновок.** Специфікації даних, контрактів і алгоритмів узгоджені та готові до реалізації в Розділі 3. Залишкові ризики, які потребують перевірки під час реалізації: обсяг `outbox` у піку (≈ 1 000 рядків/с при 500 RPS) — контролюється добовим партиціонуванням; розбіжність Redis і PostgreSQL після відмови Redis — контролюється метрикою `inventory_drift_items` ([SRS-NFR-CONS-04](srs.md#srs-nfr-cons-04)); актуальність курсів валют — не старше 24 год ([SRS-FUN-05](srs.md#srs-fun-05)).

---

## Висновки до розділу 2

1. Для EventMarket обрано подієво-керовану мікросервісну архітектуру з хореографічною Saga, Transactional Outbox та Idempotent Consumer. Синхронний шлях прийняття замовлення обмежено двома мережевими викликами після шлюзу і завершено відповіддю `202 Accepted`, що узгоджує вимогу p95 ≤ 200 мс при 500 RPS з гарантіями 0 втрачених подій, 0 перепроданих одиниць і 0 подвійних платежів. Ризики стилю — Eventual Consistency, каскадні збої, SPOF сховищ і ресурсний бюджет 8 vCPU / 16 GiB — зафіксовано з числовими механізмами контролю (TTL резерву 15 хв, Circuit Breaker, RF = 3 для Kafka, RPO ≤ 5 хв, оцінка пам'яті ≈ 14,75 GiB).
2. Модель C4 трьох рівнів, Use Case діаграма та специфікації UC-01 і UC-02 описують систему від меж і акторів до компонентів Order Service. Кожен крок сценаріїв, включно з альтернативними потоками й виключеннями (відмова платіжного провайдера, БД, Kafka, Redis, процесу після оплати), трасується на компонент і вимогу SRS, а реакція на збій визначає відкат транзакції, повтор або компенсацію Saga. Контур безпеки специфікує механізми за OWASP API Security Top 10: Argon2id, JWT RS256 з TTL 15 хв, RBAC + ABAC власника, схеми з `additionalProperties: false`, параметризовані запити, Rate Limiting 100 запитів/хв, ліміт тіла 64 KiB та журнал аудиту.
3. Контракти (OpenAPI 3.0.3, чотири `.proto`), моделі даних і алгоритми узгоджено інтеграційним аудитом: виявлено й усунено 13 розбіжностей, критичних блокерів немає. Документація ведеться за підходом Docs-as-Code і перевіряється автоматичним Quality Gate (markdownlint у GitHub Actions). Архітектура готова до реалізації прототипу в Розділі 3.
