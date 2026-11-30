# РОЗДІЛ 2. ПРОЄКТУВАННЯ АРХІТЕКТУРИ

Навігація: [SRS](srs.md) · [ADR-001](adr/0001-choice-of-technology.md) · [Розділ 1](1_analysis.md) · [README](README.md)

Архітектуру спроєктовано за ієрархічною моделлю C4 (Simon Brown) на основі вимог [SRS](srs.md). Діаграми описано кодом Mermaid.js (Diagrams-as-Code) і рендеряться безпосередньо в GitHub та PKM Workspace. Елементи позначено в нотації C4: тип (`Person`, `Software System`, `Container`, `Component`), технологія та відповідальність. Кожен зв'язок містить протокол взаємодії.

> Нотація: нативний синтаксис C4 у Mermaid (`C4Context`, `C4Container`, `C4Component`; елементи `Person`, `System`, `System_Ext`, `Container`, `ContainerDb`, `ContainerQueue`, `Component`). Розміщення задано порядком оголошення елементів (сітка по 4 в рядку), положення підписів зв'язків — директивами `UpdateRelStyle`. Діаграми однаково рендеряться в GitHub на екранах шириною від 1280 px.

---

## 2.1 Контекстне та контейнерне моделювання системи (C4 Model)

<a id="c4-level1"></a>
### 2.1.1 C4 Рівень 1. System Context Diagram

```mermaid
%%{init: {"c4": {"width": 175, "diagramMarginX": 20}}}%%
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
    Rel(sre, eventMarket, "Дашборди, траси, алерти", "HTTPS")
    Rel(eventMarket, fxProvider, "Курси валют", "REST/HTTPS")
    Rel(eventMarket, paymentProvider, "Авторизація / повернення платежу", "REST/HTTPS, JSON")
    Rel(eventMarket, mailProvider, "Email-сповіщення", "SMTP + STARTTLS")

    UpdateRelStyle(customer, eventMarket, $offsetX="-90", $offsetY="-10")
    UpdateRelStyle(warehouseOperator, eventMarket, $offsetX="40", $offsetY="-10")
    UpdateRelStyle(sre, eventMarket, $offsetX="-70", $offsetY="-50")
    UpdateRelStyle(eventMarket, fxProvider, $offsetX="-35", $offsetY="-50")
    UpdateRelStyle(eventMarket, paymentProvider, $offsetX="-110", $offsetY="0")
    UpdateRelStyle(eventMarket, mailProvider, $offsetX="25", $offsetY="0")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

**Опис вузлів і зв'язків**

| Вузол | Тип C4 | Роль | Протокол взаємодії | Вимоги |
|---|---|---|---|---|
| Покупець | Person | Перегляд каталогу, створення замовлення, перевірка статусу | REST/HTTPS, JSON | [SRS-FUN-04](srs.md#srs-fun-04), [SRS-FUN-08](srs.md#srs-fun-08), [SRS-FUN-10](srs.md#srs-fun-10) |
| Менеджер каталогу | Person | Ведення товарів і регіональних цін | REST/HTTPS, JSON | [SRS-FUN-07](srs.md#srs-fun-07) |
| Оператор складу | Person | Поповнення та коригування залишків | REST/HTTPS, JSON | [SRS-FUN-17](srs.md#srs-fun-17) |
| Інженер експлуатації (SRE) | Person | Моніторинг метрик, трас, Dead Letter Topic | HTTPS (Grafana, Jaeger) | [SRS-NFR-OBS-01](srs.md#srs-nfr-obs-01), [SRS-NFR-OBS-02](srs.md#srs-nfr-obs-02) |
| EventMarket | Software System | Прийняття замовлень та узгодження стану замовлень, залишків і платежів | — | [SRS, розд. 2](srs.md#2-контекст-системи-system-context) |
| Платіжний провайдер | Software System, Ext | Авторизація та повернення платежів (емуляція) | REST/HTTPS, JSON | [SRS-FUN-18](srs.md#srs-fun-18), [SRS-FUN-19](srs.md#srs-fun-19) |
| Джерело курсів валют (API НБУ) | Software System, Ext | Офіційні курси UAH/EUR/USD | REST/HTTPS, JSON | [SRS-FUN-05](srs.md#srs-fun-05) |
| Поштовий сервіс | Software System, Ext | Доставка email-сповіщень | SMTP + STARTTLS | [SRS-FUN-25](srs.md#srs-fun-25) |

<a id="c4-level2"></a>
### 2.1.2 C4 Рівень 2. Container Diagram (бізнес-потік)

```mermaid
%%{init: {"c4": {"width": 175, "diagramMarginX": 20}}}%%
C4Container
    title C4 Рівень 2. Container Diagram — EventMarket

    Person(customer, "Користувачі", "Ролі: customer, catalog_manager, warehouse_operator")

    System_Boundary(em, "EventMarket") {
        Container(spa, "Web SPA", "React, TypeScript", "Демонстраційний клієнт")
        Container(ingress, "Ingress Controller", "NGINX Ingress", "Термінація TLS, маршрутизація /v1 та /auth")
        Container(gateway, "API Gateway", "Go, Gin", "Перевірка JWT, маршрутизація, Rate Limiting")
        ContainerDb(gwRedis, "Rate Limit Store", "Redis", "Стан Token Bucket")

        Container(idp, "Identity Provider", "Keycloak, OIDC", "Видача JWT RS256, ролі RBAC")
        Container(catalog, "Catalog Service", "Go, gRPC", "Товари, регіональні ціни, курси")
        Container(order, "Order Service", "Go, gRPC", "Замовлення, ініціація Saga, Outbox")
        Container(inventory, "Inventory Service", "Go, gRPC", "Резервування залишків")

        ContainerDb(catalogDb, "Catalog DB", "PostgreSQL", "Товари, ціни, курси")
        ContainerDb(orderDb, "Order DB", "PostgreSQL", "orders, outbox, processed_events")
        ContainerDb(invRedis, "Stock Store", "Redis", "Залишки, Lua-скрипти")
        ContainerDb(invDb, "Inventory DB", "PostgreSQL", "reservations, outbox")

        Container(payment, "Payment Service", "Go", "Авторизація та повернення платежів")
        ContainerQueue(kafka, "Apache Kafka", "KRaft, 3 брокери", "Топіки Saga та DLT, RF=3")
        Container(notification, "Notification Service", "Go", "Сповіщення uk / en")
        ContainerDb(notifDb, "Notification DB", "PostgreSQL", "Статус доставки")

        ContainerDb(paymentDb, "Payment DB", "PostgreSQL", "payments, outbox")
    }

    Boundary(ext, "Зовнішні системи", "External") {
        System_Ext(fxProvider, "API НБУ", "Курси валют")
        System_Ext(paymentProvider, "Платіжний провайдер", "Емуляція PSP")
        System_Ext(mailProvider, "SMTP-провайдер", "Доставка email")
    }

    Rel(customer, spa, "Використовує", "HTTPS")
    Rel(spa, ingress, "API та вхід", "REST/HTTPS, OIDC")
    Rel(ingress, gateway, "Проксування /v1/*", "HTTP/1.1")
    Rel(ingress, idp, "Вхід: Code + PKCE", "OIDC/HTTP")
    Rel(gateway, idp, "Отримання JWKS", "HTTPS")
    Rel(gateway, gwRedis, "Token Bucket", "RESP/TCP")
    Rel(gateway, catalog, "Каталог, ціни", "gRPC/HTTP2")
    Rel(gateway, order, "Замовлення", "gRPC/HTTP2")
    Rel(gateway, inventory, "Залишки", "gRPC/HTTP2")
    Rel(order, catalog, "Читання цін", "gRPC/HTTP2")
    Rel(catalog, catalogDb, "Читання/запис", "SQL/TCP")
    Rel(order, orderDb, "Замовлення + outbox", "SQL/TCP")
    Rel(inventory, invRedis, "Резервування", "RESP/TCP, EVALSHA")
    Rel(inventory, invDb, "Резерви + outbox", "SQL/TCP")
    BiRel(order, kafka, "Події Saga", "Kafka/TCP, SASL_SSL")
    BiRel(inventory, kafka, "Події Saga", "Kafka/TCP, SASL_SSL")
    BiRel(payment, kafka, "Події Saga", "Kafka/TCP, SASL_SSL")
    Rel(kafka, notification, "Події статусу", "Kafka/TCP, SASL_SSL")
    Rel(notification, notifDb, "Статус доставки", "SQL/TCP")
    Rel(payment, paymentDb, "Платежі + outbox", "SQL/TCP")
    Rel(catalog, fxProvider, "Курси валют", "REST/HTTPS")
    Rel(payment, paymentProvider, "Авторизація / повернення", "REST/HTTPS")
    Rel(notification, mailProvider, "Надсилання листа", "SMTP + STARTTLS")

    UpdateRelStyle(spa, ingress, $offsetX="-50", $offsetY="-40")
    UpdateRelStyle(ingress, gateway, $offsetX="-30", $offsetY="-40")
    UpdateRelStyle(gateway, gwRedis, $offsetX="-25", $offsetY="-40")
    UpdateRelStyle(order, catalog, $offsetX="-35", $offsetY="-40")
    UpdateRelStyle(payment, kafka, $offsetX="-50", $offsetY="-45")
    UpdateRelStyle(kafka, notification, $offsetX="-50", $offsetY="-45")
    UpdateRelStyle(notification, notifDb, $offsetX="-30", $offsetY="-45")
    UpdateRelStyle(order, kafka, $offsetX="-110", $offsetY="70")
    UpdateRelStyle(inventory, kafka, $offsetX="60", $offsetY="95")
    UpdateRelStyle(inventory, invRedis, $offsetX="-20", $offsetY="-20")
    UpdateRelStyle(gateway, idp, $offsetX="20", $offsetY="-10")

    UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```

**Опис контейнерів**

| Контейнер | Технологія | Відповідальність | Вимоги | Рішення |
|---|---|---|---|---|
| <a id="container-web-spa"></a>Web SPA | React, TypeScript | Демонстраційний клієнт; отримує токен за OIDC Authorization Code + PKCE | [SRS-NFR-SEC-01](srs.md#srs-nfr-sec-01) | — |
| <a id="container-ingress"></a>Ingress Controller | NGINX Ingress | Термінація TLS 1.2+, єдина вхідна точка кластера | [SRS-NFR-SEC-02](srs.md#srs-nfr-sec-02) | — |
| <a id="container-identity-provider"></a>Identity Provider | Keycloak (OIDC) | Видача JWT (RS256, TTL ≤ 15 хв), ролі `customer`, `catalog_manager`, `warehouse_operator` | [SRS-NFR-SEC-01](srs.md#srs-nfr-sec-01) | — |
| <a id="container-api-gateway"></a>API Gateway | Go, Gin | Перевірка JWT за JWKS, маршрутизація `/v1/*`, Rate Limiting (Token Bucket у Redis) | [SRS-FUN-01](srs.md#srs-fun-01), [SRS-FUN-02](srs.md#srs-fun-02), [SRS-FUN-03](srs.md#srs-fun-03) | — |
| <a id="container-catalog-service"></a>Catalog Service + Catalog DB | Go, gRPC; PostgreSQL | Товари, регіональні ціни, курси; gRPC-читання цін для Order Service (CQRS: окрема модель читання) | [SRS-FUN-04…07](srs.md#srs-fun-04), [SRS-NFR-PERF-03](srs.md#srs-nfr-perf-03) | — |
| <a id="container-order-service"></a>Order Service + Order DB | Go, gRPC; PostgreSQL | Життєвий цикл замовлення, ініціація Saga, Transactional Outbox, Idempotency-Key | [SRS-FUN-08…13](srs.md#srs-fun-08), [SRS-FUN-21](srs.md#srs-fun-21), [SRS-NFR-PERF-02](srs.md#srs-nfr-perf-02) | [ADR-001](adr/0001-choice-of-technology.md) |
| <a id="container-inventory-service"></a>Inventory Service + Stock Store + Inventory DB | Go, gRPC; Redis; PostgreSQL | Атомарне резервування Lua-скриптом, TTL резерву, синхронізація з PostgreSQL | [SRS-FUN-14…17](srs.md#srs-fun-14), [SRS-NFR-CONS-01](srs.md#srs-nfr-cons-01), [SRS-NFR-CONS-04](srs.md#srs-nfr-cons-04) | — |
| <a id="container-payment-service"></a>Payment Service + Payment DB | Go; PostgreSQL | Авторизація і повернення платежів, Circuit Breaker, ключ ідемпотентності `order_id` | [SRS-FUN-18…20](srs.md#srs-fun-18), [SRS-NFR-CONS-02](srs.md#srs-nfr-cons-02) | — |
| <a id="container-notification-service"></a>Notification Service + Notification DB | Go; PostgreSQL | Локалізовані сповіщення uk/en, дедуплікація за `event_id` | [SRS-FUN-25](srs.md#srs-fun-25) | — |
| <a id="container-kafka"></a>Apache Kafka | KRaft, 3 брокери | Топіки `order.events`, `inventory.events`, `payment.events`, `*.dlt`; ключ партиціонування `order_id`; ≥ 12 партицій | [SRS-FUN-22…24](srs.md#srs-fun-22), [SRS-NFR-REL-02](srs.md#srs-nfr-rel-02), [SRS-NFR-SCAL-02](srs.md#srs-nfr-scal-02) | [ADR-001](adr/0001-choice-of-technology.md) |
| Rate Limit Store | Redis | Стан Token Bucket; ізольований від Stock Store | [SRS-FUN-03](srs.md#srs-fun-03) | — |

**Протоколи взаємодії**

| Від → До | Протокол | Призначення |
|---|---|---|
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
### 2.1.3 C4 Рівень 2. Інфраструктура подій і спостережуваність

```mermaid
%%{init: {"c4": {"width": 175, "diagramMarginX": 20}}}%%
C4Container
    title C4 Рівень 2 (доповнення). Інфраструктура подій і спостережуваність

    Person(sre, "Інженер експлуатації (SRE)", "Моніторинг, алерти, розбір DLT")

    System_Boundary(em, "EventMarket") {
        Container(grafana, "Grafana", "Dashboards", "Latency, throughput, lag, DLT")
        Container(services, "Go-сервіси", "Gateway, Catalog, Order, Inventory, Payment, Notification", "Публікація подій, експорт телеметрії")
        ContainerQueue(kafka, "Apache Kafka", "KRaft, 3 брокери", "RF=3, min.insync.replicas=2")
        Container(exporter, "Kafka Exporter", "Prometheus exporter", "Метрики consumer lag")

        ContainerDb(jaeger, "Jaeger", "Tracing backend", "Траси Saga")
        Container(otel, "OpenTelemetry Collector", "OTLP", "Прийом і маршрутизація телеметрії")
        ContainerDb(prometheus, "Prometheus + Alertmanager", "TSDB", "Метрики, алерти lag і DLT")
        Container(registry, "Schema Registry", "Protocol Buffers", "Сумісність схем BACKWARD")
    }

    Rel(services, kafka, "Публікація / споживання", "Kafka/TCP, SASL_SSL")
    Rel(services, registry, "Схеми подій", "REST/HTTPS")
    Rel(exporter, kafka, "Offset груп", "Kafka/TCP")
    Rel(services, otel, "Траси, метрики", "OTLP/gRPC :4317")
    Rel(otel, jaeger, "Траси", "OTLP/gRPC")
    Rel(otel, prometheus, "Метрики", "Remote write/HTTP")
    Rel(prometheus, exporter, "Scrape /metrics", "HTTP")
    Rel(grafana, prometheus, "PromQL", "HTTP")
    Rel(grafana, jaeger, "Запити трас", "HTTP")
    Rel(sre, grafana, "Дашборди, алерти", "HTTPS")


    UpdateRelStyle(services, kafka, $offsetX="-45", $offsetY="-45")
    UpdateRelStyle(exporter, kafka, $offsetX="-30", $offsetY="-45")
    UpdateRelStyle(otel, jaeger, $offsetX="-25", $offsetY="-45")
    UpdateRelStyle(otel, prometheus, $offsetX="-35", $offsetY="-45")
    UpdateRelStyle(grafana, prometheus, $offsetX="-60", $offsetY="-30")
    UpdateRelStyle(services, registry, $offsetX="60", $offsetY="10")

    UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```

| Контейнер | Відповідальність | Протокол | Вимоги |
|---|---|---|---|
| Schema Registry | Реєстр схем подій Protocol Buffers, перевірка сумісності `BACKWARD` | REST / HTTPS | [SRS-NFR-QUAL-02](srs.md#srs-nfr-qual-02) |
| OpenTelemetry Collector | Прийом трас і метрик від сервісів, маршрутизація до Jaeger і Prometheus | OTLP / gRPC :4317 | [SRS-NFR-OBS-01](srs.md#srs-nfr-obs-01) |
| Kafka Exporter | Метрики consumer lag для Prometheus | Kafka / TCP; HTTP `/metrics` | [SRS-NFR-SCAL-01](srs.md#srs-nfr-scal-01) |
| Prometheus + Alertmanager | Зберігання метрик, алерти lag > 5 000 і приросту DLT | HTTP | [SRS-NFR-OBS-02](srs.md#srs-nfr-obs-02) |
| Jaeger | Зберігання трас, вимірювання тривалості Saga | OTLP / gRPC | [SRS-NFR-PERF-04](srs.md#srs-nfr-perf-04) |
| Grafana | Дашборди Latency, throughput, consumer lag, розмір DLT | HTTPS | [SRS-NFR-OBS-01](srs.md#srs-nfr-obs-01) |

---

<a id="c4-level3"></a>
## 2.2 Компонентне моделювання критичного сервісу системи

**Обраний сервіс:** Order Service ([C4 Container](#container-order-service)) — ініціатор Saga, власник Transactional Outbox і єдиний сервіс, що знаходиться на синхронному критичному шляху прийняття замовлення ([SRS-NFR-PERF-02](srs.md#srs-nfr-perf-02)). Внутрішня структура відповідає Clean Architecture: залежності спрямовані до доменного ядра, інфраструктурні адаптери реалізують порти (Go-інтерфейси) і впроваджуються через конструктори (Dependency Injection у `main`, composition root).

```mermaid
%%{init: {"c4": {"width": 175, "diagramMarginX": 20}}}%%
C4Component
    title C4 Рівень 3. Component Diagram — Order Service (Go, Clean Architecture)

    Container(gateway, "API Gateway", "Go, Gin", "Вхідні запити CreateOrder / GetOrder")

    Container_Boundary(svc, "Order Service") {
        Component(grpcServer, "gRPC Server", "grpc-go", "OrderAPI: CreateOrder, GetOrder")
        Component(authIc, "Auth Interceptor", "gRPC middleware", "Перевірка JWT, sub і ролей (Guard)")
        Component(validationIc, "Validation Interceptor", "protovalidate", "Валідація DTO, Idempotency-Key")
        Component(errorMapper, "Global Error Handler", "Recovery interceptor", "panic і доменні помилки → gRPC status")

        Component(getQ, "GetOrder Query", "Application", "Читання з перевіркою власника")
        Component(createUC, "CreateOrder Use Case", "Application", "PENDING + OrderCreated в одній транзакції")
        Component(sagaH, "Saga Reaction Handler", "Application", "CONFIRMED / CANCELLED, компенсації")
        Component(idemGuard, "Idempotency Guard", "Inbound", "Пропуск оброблених event_id")

        Component(portRepo, "OrderReader", "Port, Go interface", "Читання замовлень")
        Component(aggregate, "Order Aggregate", "Domain", "Інваріанти, машина станів")
        Component(portUow, "UnitOfWork", "Port, Go interface", "Транзакція: orders, outbox, processed_events")
        Component(portPrice, "PriceProvider", "Port, Go interface", "Актуальні ціни")

        Component(pgRepo, "PostgreSQL Reader", "pgx", "Реалізація OrderReader")
        Component(producer, "Kafka Producer", "IBM/sarama", "Idempotent, acks=all, key=order_id")
        Component(txm, "pgx Unit of Work", "pgx", "BEGIN / COMMIT, репозиторії в транзакції")
        Component(catClient, "Catalog gRPC Client", "grpc-go", "Timeout 300 мс, Circuit Breaker")

        Component(consumer, "Saga Event Consumer", "IBM/sarama ConsumerGroup", "inventory.events, payment.events")
        Component(retryDlt, "Retry / DLT Handler", "Inbound", "Backoff 100 мс × 2^n, 5 спроб")
        Component(relay, "Outbox Relay Worker", "goroutine", "FOR UPDATE SKIP LOCKED, пакет 100")
        Component(telemetry, "Telemetry", "OpenTelemetry SDK, slog", "Траси, метрики, журнал без PII")
    }

    Boundary(deps, "Залежності сервісу", "Containers") {
        ContainerQueue(kafka, "Apache Kafka", "KRaft", "order.events, *.dlt")
        ContainerDb(orderDb, "Order DB", "PostgreSQL", "orders, outbox, processed_events")
        Container(catalog, "Catalog Service", "Go, gRPC", "Ціни")
        Container(otel, "OpenTelemetry Collector", "OTLP", "Телеметрія")
    }

    Rel(gateway, grpcServer, "CreateOrder / GetOrder", "gRPC/HTTP2")
    Rel(grpcServer, authIc, "Ланцюжок", "unary interceptor")
    Rel(authIc, validationIc, "Ланцюжок", "unary interceptor")
    Rel(validationIc, errorMapper, "Помилки", "recover")
    Rel(validationIc, getQ, "GetOrder", "інтерфейс, DI")
    Rel(validationIc, createUC, "CreateOrder", "інтерфейс, DI")
    Rel(getQ, portRepo, "Читання", "інтерфейс")
    Rel(createUC, aggregate, "Створення", "виклик методу")
    Rel(createUC, portUow, "Транзакція", "інтерфейс")
    Rel(createUC, portPrice, "Ціни", "інтерфейс")
    Rel(sagaH, aggregate, "Переходи стану", "виклик методу")
    Rel(sagaH, portUow, "Транзакція", "інтерфейс")
    Rel(idemGuard, sagaH, "Нова подія", "інтерфейс, DI")
    Rel(pgRepo, portRepo, "Реалізує", "DIP")
    Rel(txm, portUow, "Реалізує", "DIP")
    Rel(catClient, portPrice, "Реалізує", "DIP")
    Rel(consumer, idemGuard, "Подія", "виклик функції")
    Rel(consumer, retryDlt, "Помилка обробки", "виклик функції")
    Rel(retryDlt, producer, "У DLT", "виклик функції")
    Rel(relay, producer, "Публікація", "виклик функції")
    Rel(kafka, consumer, "Fetch", "Kafka/TCP")
    Rel(producer, kafka, "Produce", "Kafka/TCP, SASL_SSL")
    Rel(pgRepo, orderDb, "SELECT", "SQL/TCP")
    Rel(txm, orderDb, "Транзакція", "SQL/TCP")
    Rel(relay, orderDb, "Вибірка outbox", "SQL/TCP")
    Rel(catClient, catalog, "GetPrices", "gRPC/HTTP2")
    Rel(telemetry, otel, "Експорт", "OTLP/gRPC")

    UpdateRelStyle(grpcServer, authIc, $offsetX="-35", $offsetY="-45")
    UpdateRelStyle(authIc, validationIc, $offsetX="-35", $offsetY="-45")
    UpdateRelStyle(validationIc, errorMapper, $offsetX="-25", $offsetY="-45")
    UpdateRelStyle(idemGuard, sagaH, $offsetX="-30", $offsetY="-45")
    UpdateRelStyle(consumer, retryDlt, $offsetX="-60", $offsetY="-50")
    UpdateRelStyle(createUC, portUow, $offsetX="-30", $offsetY="35")
    UpdateRelStyle(sagaH, aggregate, $offsetX="-70", $offsetY="-25")
    UpdateRelStyle(sagaH, portUow, $offsetX="10", $offsetY="-30")
    UpdateRelStyle(createUC, portPrice, $offsetX="110", $offsetY="10")
    UpdateRelStyle(consumer, idemGuard, $offsetX="-40", $offsetY="-10")
    UpdateRelStyle(producer, kafka, $offsetX="-90", $offsetY="30")
    UpdateRelStyle(pgRepo, orderDb, $offsetX="-30", $offsetY="85")
    UpdateRelStyle(txm, orderDb, $offsetX="-20", $offsetY="-30")
    UpdateRelStyle(relay, orderDb, $offsetX="95", $offsetY="-20")
    UpdateRelStyle(catClient, catalog, $offsetX="30", $offsetY="40")

    UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```

**Опис компонентів**

| Шар | Компонент | Роль | Взаємодія | Вимоги |
|---|---|---|---|---|
| Inbound | gRPC Server | Реалізація `OrderAPI` (`CreateOrder`, `GetOrder`) | gRPC / HTTP2 від API Gateway | [SRS-FUN-08](srs.md#srs-fun-08), [SRS-FUN-10](srs.md#srs-fun-10) |
| Inbound | <a id="comp-telemetry"></a>Telemetry Interceptor | Створює span (otelgrpc), метрики Latency, передає `trace_id` у контекст | Unary interceptor, перший у ланцюжку | [SRS-NFR-OBS-01](srs.md#srs-nfr-obs-01) |
| Inbound | <a id="comp-auth-interceptor"></a>Auth Interceptor | Повторна перевірка JWT (defense in depth), витяг `sub` і ролей у контекст | Unary interceptor | [SRS-NFR-SEC-01](srs.md#srs-nfr-sec-01), [SRS-NFR-SEC-03](srs.md#srs-nfr-sec-03) |
| Inbound | Validation Interceptor | Валідація DTO (protovalidate): кількість > 0, валюта ISO 4217, формат `Idempotency-Key` | Unary interceptor; помилка → `INVALID_ARGUMENT` | [SRS-NFR-SEC-03](srs.md#srs-nfr-sec-03) |
| Inbound | Recovery Interceptor + Global Error Mapper | Перехоплення panic; перетворення доменних помилок на gRPC status без розкриття внутрішніх деталей | Unary interceptor, останній у ланцюжку | [SRS-NFR-SEC-03](srs.md#srs-nfr-sec-03) |
| Inbound | <a id="comp-saga-consumer"></a>Saga Event Consumer | Споживання `inventory.events`, `payment.events` (Sarama ConsumerGroup); фіксація offset після обробки | Kafka / TCP; виклик Idempotency Guard | [SRS-FUN-21](srs.md#srs-fun-21), [SRS-FUN-22](srs.md#srs-fun-22) |
| Inbound | Idempotency Guard | Перевірка `event_id` у `processed_events` у тій самій транзакції, що й зміна стану | Порт `IdempotencyStore` | [SRS-FUN-23](srs.md#srs-fun-23) |
| Inbound | Retry / DLT Handler | Повторні спроби 100 мс × 2ⁿ з jitter, 5 спроб, передача в `order.events.dlt` | Виклик Kafka Producer | [SRS-FUN-24](srs.md#srs-fun-24), [SRS-NFR-REL-03](srs.md#srs-nfr-rel-03) |
| Application | CreateOrder Use Case | Перевірка `Idempotency-Key`, отримання цін, створення агрегату, запис замовлення й `OrderCreated` в одній транзакції | Порти через DI | [SRS-FUN-08](srs.md#srs-fun-08), [SRS-FUN-09](srs.md#srs-fun-09), [SRS-FUN-12](srs.md#srs-fun-12) |
| Application | GetOrder Query | Читання замовлення з перевіркою `owner_id == sub` | Порт `OrderRepository` | [SRS-FUN-10](srs.md#srs-fun-10) |
| Application | Saga Reaction Handler | Застосування подій Saga до агрегату; запис наступної події або компенсації в outbox | Порти `TxManager`, `OrderRepository`, `OutboxWriter` | [SRS-FUN-21](srs.md#srs-fun-21), [SRS-FUN-22](srs.md#srs-fun-22) |
| Domain | Order Aggregate | Інваріанти та машина станів (`PENDING → CONFIRMED / CANCELLED`); не залежить від інфраструктури | Виклики методів агрегату | [SRS-FUN-11](srs.md#srs-fun-11) |
| Ports | `OrderRepository`, `OutboxWriter`, `TxManager`, `PriceProvider`, `IdempotencyStore` | Go-інтерфейси, оголошені в шарі application; забезпечують Dependency Inversion | Реалізуються адаптерами outbound | [SRS-NFR-QUAL-01](srs.md#srs-nfr-qual-01) |
| Outbound | PostgreSQL Repositories | Реалізація портів на pgx: `orders`, `outbox`, `idempotency_keys`, `processed_events` | SQL / TCP | [SRS-FUN-12](srs.md#srs-fun-12) |
| Outbound | pgx Tx Manager | Unit of Work: одна транзакція для бізнес-даних, outbox і `processed_events` | SQL / TCP | [SRS-FUN-12](srs.md#srs-fun-12), [SRS-NFR-CONS-03](srs.md#srs-nfr-cons-03) |
| Outbound | Catalog gRPC Client | Реалізація `PriceProvider`; timeout 300 мс, Circuit Breaker | gRPC / HTTP2 | [SRS-FUN-06](srs.md#srs-fun-06), [SRS-NFR-REL-04](srs.md#srs-nfr-rel-04) |
| Outbound | <a id="comp-outbox-relay"></a>Outbox Relay Worker | Фонова goroutine: вибірка неопублікованих подій (`FOR UPDATE SKIP LOCKED`, пакет 100), публікація, позначка `published_at` після `acks=all` | SQL / TCP; виклик Kafka Producer | [SRS-FUN-13](srs.md#srs-fun-13), [SRS-NFR-PERF-05](srs.md#srs-nfr-perf-05) |
| Outbound | Kafka Producer | Sarama з `Idempotent=true`, `acks=all`, ключ `order_id`; заголовок `traceparent` | Kafka / TCP, SASL_SSL | [SRS-NFR-REL-02](srs.md#srs-nfr-rel-02), [ADR-001](adr/0001-choice-of-technology.md) |
| Cross-cutting | Telemetry (OpenTelemetry SDK, slog) | Траси, метрики, JSON-журнал з маскуванням PII | OTLP / gRPC до OTel Collector | [SRS-NFR-OBS-01](srs.md#srs-nfr-obs-01), [SRS-NFR-SEC-05](srs.md#srs-nfr-sec-05) |

**Обґрунтування взаємодії компонентів.**

1. **Dependency Inversion.** Use cases залежать лише від портів. Конкретні адаптери (pgx, grpc-go, Sarama) створюються в composition root і передаються через конструктори. Доменний шар не імпортує пакети інфраструктури; правило перевіряється лінтером `depguard` у golangci-lint.
2. **Відсутність подвійного запису.** Use case не викликає Kafka Producer напряму. Подія потрапляє в Kafka лише через `outbox` і Outbox Relay Worker ([SRS-FUN-12](srs.md#srs-fun-12), [SRS-FUN-13](srs.md#srs-fun-13)).
3. **Ідемпотентність на двох рівнях:** HTTP/gRPC-команди дедуплікуються за `Idempotency-Key`, події Kafka — за `event_id` у тій самій транзакції, що й зміна стану.
4. **Шлях читання.** `GetOrder` проходить через application-шар, щоб гарантувати перевірку власника ([SRS-FUN-10](srs.md#srs-fun-10), OWASP API1 BOLA).

---

## 2.3 Документування архітектурних рішень (Architecture Decision Records)

| ADR | Рішення | Статус | Вимоги-драйвери |
|---|---|---|---|
| [ADR-001](adr/0001-choice-of-technology.md) | Apache Kafka (KRaft) як брокер подій замість RabbitMQ і NATS JetStream | Approved | [SRS-NFR-REL-02](srs.md#srs-nfr-rel-02), [SRS-NFR-SCAL-02](srs.md#srs-nfr-scal-02), [SRS-NFR-CONS-03](srs.md#srs-nfr-cons-03), [SRS-FUN-13](srs.md#srs-fun-13) |

Контейнер [Apache Kafka](#container-kafka) на діаграмі Рівня 2 та компоненти [Outbox Relay Worker](#comp-outbox-relay) і [Saga Event Consumer](#comp-saga-consumer) на діаграмі Рівня 3 реалізують рішення [ADR-001](adr/0001-choice-of-technology.md).

# РОЗДІЛ 2. ПРОЄКТУВАННЯ АРХІТЕКТУРИ

Навігація: [SRS](srs.md) · [ADR-001](adr/0001-choice-of-technology.md) · [Розділ 1](1_analysis.md) · [README](README.md)

Архітектуру спроєктовано за ієрархічною моделлю C4 (Simon Brown) на основі вимог [SRS](srs.md). Діаграми описано кодом Mermaid.js (Diagrams-as-Code) і рендеряться безпосередньо в GitHub та PKM Workspace. Елементи позначено в нотації C4: тип (`Person`, `Software System`, `Container`, `Component`), технологія та відповідальність. Кожен зв'язок містить протокол взаємодії.

> Нотація: нативний синтаксис C4 у Mermaid (`C4Context`, `C4Container`, `C4Component`; елементи `Person`, `System`, `System_Ext`, `Container`, `ContainerDb`, `ContainerQueue`, `Component`). Розміщення задано порядком оголошення елементів (сітка по 4 в рядку), положення підписів зв'язків — директивами `UpdateRelStyle`. Діаграми однаково рендеряться в GitHub на екранах шириною від 1280 px.

---

## 2.1 Контекстне та контейнерне моделювання системи (C4 Model)

<a id="c4-level1"></a>
### 2.1.1 C4 Рівень 1. System Context Diagram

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

**Опис вузлів і зв'язків**

| Вузол | Тип C4 | Роль | Протокол взаємодії | Вимоги |
|---|---|---|---|---|
| Покупець | Person | Перегляд каталогу, створення замовлення, перевірка статусу | REST/HTTPS, JSON | [SRS-FUN-04](srs.md#srs-fun-04), [SRS-FUN-08](srs.md#srs-fun-08), [SRS-FUN-10](srs.md#srs-fun-10) |
| Менеджер каталогу | Person | Ведення товарів і регіональних цін | REST/HTTPS, JSON | [SRS-FUN-07](srs.md#srs-fun-07) |
| Оператор складу | Person | Поповнення та коригування залишків | REST/HTTPS, JSON | [SRS-FUN-17](srs.md#srs-fun-17) |
| Інженер експлуатації (SRE) | Person | Моніторинг метрик, трас, Dead Letter Topic | HTTPS (Grafana, Jaeger) | [SRS-NFR-OBS-01](srs.md#srs-nfr-obs-01), [SRS-NFR-OBS-02](srs.md#srs-nfr-obs-02) |
| EventMarket | Software System | Прийняття замовлень та узгодження стану замовлень, залишків і платежів | — | [SRS, розд. 2](srs.md#2-контекст-системи-system-context) |
| Платіжний провайдер | Software System, Ext | Авторизація та повернення платежів (емуляція) | REST/HTTPS, JSON | [SRS-FUN-18](srs.md#srs-fun-18), [SRS-FUN-19](srs.md#srs-fun-19) |
| Джерело курсів валют (API НБУ) | Software System, Ext | Офіційні курси UAH/EUR/USD | REST/HTTPS, JSON | [SRS-FUN-05](srs.md#srs-fun-05) |
| Поштовий сервіс | Software System, Ext | Доставка email-сповіщень | SMTP + STARTTLS | [SRS-FUN-25](srs.md#srs-fun-25) |

<a id="c4-level2"></a>
### 2.1.2 C4 Рівень 2. Container Diagram (бізнес-потік)

```mermaid
%%{init: {"c4": {"width": 165, "c4ShapeMargin": 60, "diagramMarginX": 20}}}%%
C4Container
    title C4 Рівень 2. Container Diagram — EventMarket

    Person(customer, "Користувачі", "Ролі: customer, catalog_manager, warehouse_operator")

    System_Boundary(em, "EventMarket") {
        Container(spa, "Web SPA", "React, TypeScript", "Демонстраційний клієнт")
        Container(ingress, "Ingress Controller", "NGINX Ingress", "Термінація TLS, маршрутизація /v1 та /auth")
        Container(gateway, "API Gateway", "Go, Gin", "Перевірка JWT, маршрутизація, Rate Limiting")
        ContainerDb(gwRedis, "Rate Limit Store", "Redis", "Стан Token Bucket")

        Container(idp, "Identity Provider", "Keycloak, OIDC", "Видача JWT RS256, ролі RBAC")
        Container(catalog, "Catalog Service", "Go, gRPC", "Товари, регіональні ціни, курси")
        Container(order, "Order Service", "Go, gRPC", "Замовлення, ініціація Saga, Outbox")
        Container(inventory, "Inventory Service", "Go, gRPC", "Резервування залишків")

        ContainerDb(catalogDb, "Catalog DB", "PostgreSQL", "Товари, ціни, курси")
        ContainerDb(orderDb, "Order DB", "PostgreSQL", "orders, outbox, processed_events")
        ContainerDb(invRedis, "Stock Store", "Redis", "Залишки, Lua-скрипти")
        ContainerDb(invDb, "Inventory DB", "PostgreSQL", "reservations, outbox")

        Container(payment, "Payment Service", "Go", "Авторизація та повернення платежів")
        ContainerQueue(kafka, "Apache Kafka", "KRaft, 3 брокери", "Топіки Saga та DLT; RF=3, SASL_SSL")
        Container(notification, "Notification Service", "Go", "Сповіщення uk / en")
        ContainerDb(notifDb, "Notification DB", "PostgreSQL", "Статус доставки")

        ContainerDb(paymentDb, "Payment DB", "PostgreSQL", "payments, outbox")
    }

    Boundary(ext, "Зовнішні системи", "External") {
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

    UpdateRelStyle(ingress, gateway, $offsetX="-15", $offsetY="0")
    UpdateRelStyle(gateway, gwRedis, $offsetX="-15", $offsetY="0")
    UpdateRelStyle(order, catalog, $offsetX="-30", $offsetY="0")
    UpdateRelStyle(inventory, invRedis, $offsetX="-15", $offsetY="0")
    UpdateRelStyle(order, kafka, $offsetX="-30", $offsetY="0")
    UpdateRelStyle(inventory, kafka, $offsetX="105", $offsetY="0")
    UpdateRelStyle(payment, kafka, $offsetX="-15", $offsetY="0")
    UpdateRelStyle(kafka, notification, $offsetX="-15", $offsetY="0")
    UpdateRelStyle(notification, notifDb, $offsetX="-15", $offsetY="0")

    UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```

**Опис контейнерів**

| Контейнер | Технологія | Відповідальність | Вимоги | Рішення |
|---|---|---|---|---|
| <a id="container-web-spa"></a>Web SPA | React, TypeScript | Демонстраційний клієнт; отримує токен за OIDC Authorization Code + PKCE | [SRS-NFR-SEC-01](srs.md#srs-nfr-sec-01) | — |
| <a id="container-ingress"></a>Ingress Controller | NGINX Ingress | Термінація TLS 1.2+, єдина вхідна точка кластера | [SRS-NFR-SEC-02](srs.md#srs-nfr-sec-02) | — |
| <a id="container-identity-provider"></a>Identity Provider | Keycloak (OIDC) | Видача JWT (RS256, TTL ≤ 15 хв), ролі `customer`, `catalog_manager`, `warehouse_operator` | [SRS-NFR-SEC-01](srs.md#srs-nfr-sec-01) | — |
| <a id="container-api-gateway"></a>API Gateway | Go, Gin | Перевірка JWT за JWKS, маршрутизація `/v1/*`, Rate Limiting (Token Bucket у Redis) | [SRS-FUN-01](srs.md#srs-fun-01), [SRS-FUN-02](srs.md#srs-fun-02), [SRS-FUN-03](srs.md#srs-fun-03) | — |
| <a id="container-catalog-service"></a>Catalog Service + Catalog DB | Go, gRPC; PostgreSQL | Товари, регіональні ціни, курси; gRPC-читання цін для Order Service (CQRS: окрема модель читання) | [SRS-FUN-04…07](srs.md#srs-fun-04), [SRS-NFR-PERF-03](srs.md#srs-nfr-perf-03) | — |
| <a id="container-order-service"></a>Order Service + Order DB | Go, gRPC; PostgreSQL | Життєвий цикл замовлення, ініціація Saga, Transactional Outbox, Idempotency-Key | [SRS-FUN-08…13](srs.md#srs-fun-08), [SRS-FUN-21](srs.md#srs-fun-21), [SRS-NFR-PERF-02](srs.md#srs-nfr-perf-02) | [ADR-001](adr/0001-choice-of-technology.md) |
| <a id="container-inventory-service"></a>Inventory Service + Stock Store + Inventory DB | Go, gRPC; Redis; PostgreSQL | Атомарне резервування Lua-скриптом, TTL резерву, синхронізація з PostgreSQL | [SRS-FUN-14…17](srs.md#srs-fun-14), [SRS-NFR-CONS-01](srs.md#srs-nfr-cons-01), [SRS-NFR-CONS-04](srs.md#srs-nfr-cons-04) | — |
| <a id="container-payment-service"></a>Payment Service + Payment DB | Go; PostgreSQL | Авторизація і повернення платежів, Circuit Breaker, ключ ідемпотентності `order_id` | [SRS-FUN-18…20](srs.md#srs-fun-18), [SRS-NFR-CONS-02](srs.md#srs-nfr-cons-02) | — |
| <a id="container-notification-service"></a>Notification Service + Notification DB | Go; PostgreSQL | Локалізовані сповіщення uk/en, дедуплікація за `event_id` | [SRS-FUN-25](srs.md#srs-fun-25) | — |
| <a id="container-kafka"></a>Apache Kafka | KRaft, 3 брокери | Топіки `order.events`, `inventory.events`, `payment.events`, `*.dlt`; ключ партиціонування `order_id`; ≥ 12 партицій | [SRS-FUN-22…24](srs.md#srs-fun-22), [SRS-NFR-REL-02](srs.md#srs-nfr-rel-02), [SRS-NFR-SCAL-02](srs.md#srs-nfr-scal-02) | [ADR-001](adr/0001-choice-of-technology.md) |
| Rate Limit Store | Redis | Стан Token Bucket; ізольований від Stock Store | [SRS-FUN-03](srs.md#srs-fun-03) | — |

**Протоколи взаємодії**

| Від → До | Протокол | Призначення |
|---|---|---|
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
### 2.1.3 C4 Рівень 2. Інфраструктура подій і спостережуваність

```mermaid
%%{init: {"c4": {"width": 165, "c4ShapeMargin": 60, "diagramMarginX": 20}}}%%
C4Container
    title C4 Рівень 2 (доповнення). Інфраструктура подій і спостережуваність

    Person(sre, "Інженер експлуатації (SRE)", "Моніторинг, алерти, розбір DLT")

    System_Boundary(em, "EventMarket") {
        Container(grafana, "Grafana", "Dashboards", "Latency, throughput, lag, DLT")
        Container(services, "Go-сервіси", "Gateway, Catalog, Order, Inventory, Payment, Notification", "Публікація подій, експорт телеметрії")
        ContainerQueue(kafka, "Apache Kafka", "KRaft, 3 брокери", "RF=3, min.insync.replicas=2, SASL_SSL")
        Container(exporter, "Kafka Exporter", "Prometheus exporter", "Метрики consumer lag")

        ContainerDb(jaeger, "Jaeger", "Tracing backend", "Траси Saga")
        Container(otel, "OpenTelemetry Collector", "OTLP", "Прийом і маршрутизація телеметрії")
        ContainerDb(prometheus, "Prometheus + Alertmanager", "TSDB", "Метрики, алерти lag і DLT")
        Container(registry, "Schema Registry", "Protocol Buffers", "Сумісність схем BACKWARD")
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

    UpdateRelStyle(services, kafka, $offsetX="-15", $offsetY="0")
    UpdateRelStyle(exporter, kafka, $offsetX="-15", $offsetY="0")
    UpdateRelStyle(services, otel, $offsetX="0", $offsetY="-50")
    UpdateRelStyle(otel, jaeger, $offsetX="-30", $offsetY="0")
    UpdateRelStyle(grafana, prometheus, $offsetX="130", $offsetY="45")

    UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```

| Контейнер | Відповідальність | Протокол | Вимоги |
|---|---|---|---|
| Schema Registry | Реєстр схем подій Protocol Buffers, перевірка сумісності `BACKWARD` | REST / HTTPS | [SRS-NFR-QUAL-02](srs.md#srs-nfr-qual-02) |
| OpenTelemetry Collector | Прийом трас і метрик від сервісів, маршрутизація до Jaeger і Prometheus | OTLP / gRPC :4317 | [SRS-NFR-OBS-01](srs.md#srs-nfr-obs-01) |
| Kafka Exporter | Метрики consumer lag для Prometheus | Kafka / TCP; HTTP `/metrics` | [SRS-NFR-SCAL-01](srs.md#srs-nfr-scal-01) |
| Prometheus + Alertmanager | Зберігання метрик, алерти lag > 5 000 і приросту DLT | HTTP | [SRS-NFR-OBS-02](srs.md#srs-nfr-obs-02) |
| Jaeger | Зберігання трас, вимірювання тривалості Saga | OTLP / gRPC | [SRS-NFR-PERF-04](srs.md#srs-nfr-perf-04) |
| Grafana | Дашборди Latency, throughput, consumer lag, розмір DLT | HTTPS | [SRS-NFR-OBS-01](srs.md#srs-nfr-obs-01) |

---

<a id="c4-level3"></a>
## 2.2 Компонентне моделювання критичного сервісу системи

**Обраний сервіс:** Order Service ([C4 Container](#container-order-service)) — ініціатор Saga, власник Transactional Outbox і єдиний сервіс, що знаходиться на синхронному критичному шляху прийняття замовлення ([SRS-NFR-PERF-02](srs.md#srs-nfr-perf-02)). Внутрішня структура відповідає Clean Architecture: залежності спрямовані до доменного ядра, інфраструктурні адаптери реалізують порти (Go-інтерфейси) і впроваджуються через конструктори (Dependency Injection у `main`, composition root).

```mermaid
%%{init: {"c4": {"width": 165, "c4ShapeMargin": 60, "diagramMarginX": 20}}}%%
C4Component
    title C4 Рівень 3. Component Diagram — Order Service (Go, Clean Architecture)

    Container(gateway, "API Gateway", "Go, Gin", "Вхідні запити CreateOrder / GetOrder")

    Container_Boundary(svc, "Order Service") {
        Component(grpcServer, "gRPC Server", "grpc-go", "OrderAPI: CreateOrder, GetOrder")
        Component(authIc, "Auth Interceptor", "gRPC middleware", "Перевірка JWT, sub і ролей (Guard)")
        Component(validationIc, "Validation Interceptor", "protovalidate", "Валідація DTO, Idempotency-Key")
        Component(errorMapper, "Global Error Handler", "Recovery interceptor", "panic і доменні помилки → gRPC status")

        Component(getQ, "GetOrder Query", "Application", "Читання з перевіркою власника")
        Component(createUC, "CreateOrder Use Case", "Application", "PENDING + OrderCreated в одній транзакції")
        Component(sagaH, "Saga Reaction Handler", "Application", "CONFIRMED / CANCELLED, компенсації")
        Component(idemGuard, "Idempotency Guard", "Inbound", "Пропуск оброблених event_id")

        Component(portRepo, "OrderReader", "Port, Go interface", "Читання замовлень")
        Component(aggregate, "Order Aggregate", "Domain", "Інваріанти, машина станів")
        Component(portUow, "UnitOfWork", "Port, Go interface", "Транзакція: orders, outbox, processed_events")
        Component(portPrice, "PriceProvider", "Port, Go interface", "Актуальні ціни")

        Component(pgRepo, "PostgreSQL Reader", "pgx", "Реалізація OrderReader")
        Component(producer, "Kafka Producer", "IBM/sarama", "Idempotent, acks=all, key=order_id")
        Component(txm, "pgx Unit of Work", "pgx", "BEGIN / COMMIT, репозиторії в транзакції")
        Component(catClient, "Catalog gRPC Client", "grpc-go", "Timeout 300 мс, Circuit Breaker")

        Component(consumer, "Saga Event Consumer", "IBM/sarama ConsumerGroup", "inventory.events, payment.events")
        Component(retryDlt, "Retry / DLT Handler", "Inbound", "Backoff 100 мс × 2^n, 5 спроб")
        Component(relay, "Outbox Relay Worker", "goroutine", "FOR UPDATE SKIP LOCKED, пакет 100")
        Component(telemetry, "Telemetry", "OpenTelemetry SDK, slog", "Траси, метрики, журнал без PII")
    }

    Boundary(deps, "Залежності сервісу", "Containers") {
        ContainerQueue(kafka, "Apache Kafka", "KRaft", "order.events, *.dlt")
        ContainerDb(orderDb, "Order DB", "PostgreSQL", "orders, outbox, processed_events")
        Container(catalog, "Catalog Service", "Go, gRPC", "Ціни")
        Container(otel, "OpenTelemetry Collector", "OTLP", "Телеметрія")
    }

    Rel(gateway, grpcServer, "CreateOrder / GetOrder", "gRPC/HTTP2")
    Rel(grpcServer, authIc, "Виклик", "interceptor")
    Rel(authIc, validationIc, "Виклик", "interceptor")
    Rel(validationIc, errorMapper, "Помилки", "recover")
    Rel(validationIc, getQ, "GetOrder", "інтерфейс, DI")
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
    Rel(relay, orderDb, "Вибірка outbox", "SQL/TCP")
    Rel(catClient, catalog, "GetPrices", "gRPC/HTTP2")
    Rel(telemetry, otel, "Експорт", "OTLP/gRPC")

    UpdateRelStyle(grpcServer, authIc, $offsetX="-15", $offsetY="0")
    UpdateRelStyle(authIc, validationIc, $offsetX="-15", $offsetY="0")
    UpdateRelStyle(createUC, portUow, $offsetX="0", $offsetY="-40")
    UpdateRelStyle(createUC, portPrice, $offsetX="0", $offsetY="-40")
    UpdateRelStyle(producer, kafka, $offsetX="0", $offsetY="50")

    UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```

**Опис компонентів**

| Шар | Компонент | Роль | Взаємодія | Вимоги |
|---|---|---|---|---|
| Inbound | gRPC Server | Реалізація `OrderAPI` (`CreateOrder`, `GetOrder`) | gRPC / HTTP2 від API Gateway | [SRS-FUN-08](srs.md#srs-fun-08), [SRS-FUN-10](srs.md#srs-fun-10) |
| Inbound | <a id="comp-telemetry"></a>Telemetry Interceptor | Створює span (otelgrpc), метрики Latency, передає `trace_id` у контекст | Unary interceptor, перший у ланцюжку | [SRS-NFR-OBS-01](srs.md#srs-nfr-obs-01) |
| Inbound | <a id="comp-auth-interceptor"></a>Auth Interceptor | Повторна перевірка JWT (defense in depth), витяг `sub` і ролей у контекст | Unary interceptor | [SRS-NFR-SEC-01](srs.md#srs-nfr-sec-01), [SRS-NFR-SEC-03](srs.md#srs-nfr-sec-03) |
| Inbound | Validation Interceptor | Валідація DTO (protovalidate): кількість > 0, валюта ISO 4217, формат `Idempotency-Key` | Unary interceptor; помилка → `INVALID_ARGUMENT` | [SRS-NFR-SEC-03](srs.md#srs-nfr-sec-03) |
| Inbound | Recovery Interceptor + Global Error Mapper | Перехоплення panic; перетворення доменних помилок на gRPC status без розкриття внутрішніх деталей | Unary interceptor, останній у ланцюжку | [SRS-NFR-SEC-03](srs.md#srs-nfr-sec-03) |
| Inbound | <a id="comp-saga-consumer"></a>Saga Event Consumer | Споживання `inventory.events`, `payment.events` (Sarama ConsumerGroup); фіксація offset після обробки | Kafka / TCP; виклик Idempotency Guard | [SRS-FUN-21](srs.md#srs-fun-21), [SRS-FUN-22](srs.md#srs-fun-22) |
| Inbound | Idempotency Guard | Перевірка `event_id` у `processed_events` у тій самій транзакції, що й зміна стану | Порт `IdempotencyStore` | [SRS-FUN-23](srs.md#srs-fun-23) |
| Inbound | Retry / DLT Handler | Повторні спроби 100 мс × 2ⁿ з jitter, 5 спроб, передача в `order.events.dlt` | Виклик Kafka Producer | [SRS-FUN-24](srs.md#srs-fun-24), [SRS-NFR-REL-03](srs.md#srs-nfr-rel-03) |
| Application | CreateOrder Use Case | Перевірка `Idempotency-Key`, отримання цін, створення агрегату, запис замовлення й `OrderCreated` в одній транзакції | Порти через DI | [SRS-FUN-08](srs.md#srs-fun-08), [SRS-FUN-09](srs.md#srs-fun-09), [SRS-FUN-12](srs.md#srs-fun-12) |
| Application | GetOrder Query | Читання замовлення з перевіркою `owner_id == sub` | Порт `OrderRepository` | [SRS-FUN-10](srs.md#srs-fun-10) |
| Application | Saga Reaction Handler | Застосування подій Saga до агрегату; запис наступної події або компенсації в outbox | Порти `TxManager`, `OrderRepository`, `OutboxWriter` | [SRS-FUN-21](srs.md#srs-fun-21), [SRS-FUN-22](srs.md#srs-fun-22) |
| Domain | Order Aggregate | Інваріанти та машина станів (`PENDING → CONFIRMED / CANCELLED`); не залежить від інфраструктури | Виклики методів агрегату | [SRS-FUN-11](srs.md#srs-fun-11) |
| Ports | `OrderRepository`, `OutboxWriter`, `TxManager`, `PriceProvider`, `IdempotencyStore` | Go-інтерфейси, оголошені в шарі application; забезпечують Dependency Inversion | Реалізуються адаптерами outbound | [SRS-NFR-QUAL-01](srs.md#srs-nfr-qual-01) |
| Outbound | PostgreSQL Repositories | Реалізація портів на pgx: `orders`, `outbox`, `idempotency_keys`, `processed_events` | SQL / TCP | [SRS-FUN-12](srs.md#srs-fun-12) |
| Outbound | pgx Tx Manager | Unit of Work: одна транзакція для бізнес-даних, outbox і `processed_events` | SQL / TCP | [SRS-FUN-12](srs.md#srs-fun-12), [SRS-NFR-CONS-03](srs.md#srs-nfr-cons-03) |
| Outbound | Catalog gRPC Client | Реалізація `PriceProvider`; timeout 300 мс, Circuit Breaker | gRPC / HTTP2 | [SRS-FUN-06](srs.md#srs-fun-06), [SRS-NFR-REL-04](srs.md#srs-nfr-rel-04) |
| Outbound | <a id="comp-outbox-relay"></a>Outbox Relay Worker | Фонова goroutine: вибірка неопублікованих подій (`FOR UPDATE SKIP LOCKED`, пакет 100), публікація, позначка `published_at` після `acks=all` | SQL / TCP; виклик Kafka Producer | [SRS-FUN-13](srs.md#srs-fun-13), [SRS-NFR-PERF-05](srs.md#srs-nfr-perf-05) |
| Outbound | Kafka Producer | Sarama з `Idempotent=true`, `acks=all`, ключ `order_id`; заголовок `traceparent` | Kafka / TCP, SASL_SSL | [SRS-NFR-REL-02](srs.md#srs-nfr-rel-02), [ADR-001](adr/0001-choice-of-technology.md) |
| Cross-cutting | Telemetry (OpenTelemetry SDK, slog) | Траси, метрики, JSON-журнал з маскуванням PII | OTLP / gRPC до OTel Collector | [SRS-NFR-OBS-01](srs.md#srs-nfr-obs-01), [SRS-NFR-SEC-05](srs.md#srs-nfr-sec-05) |

**Обґрунтування взаємодії компонентів.**

1. **Dependency Inversion.** Use cases залежать лише від портів. Конкретні адаптери (pgx, grpc-go, Sarama) створюються в composition root і передаються через конструктори. Доменний шар не імпортує пакети інфраструктури; правило перевіряється лінтером `depguard` у golangci-lint.
2. **Відсутність подвійного запису.** Use case не викликає Kafka Producer напряму. Подія потрапляє в Kafka лише через `outbox` і Outbox Relay Worker ([SRS-FUN-12](srs.md#srs-fun-12), [SRS-FUN-13](srs.md#srs-fun-13)).
3. **Ідемпотентність на двох рівнях:** HTTP/gRPC-команди дедуплікуються за `Idempotency-Key`, події Kafka — за `event_id` у тій самій транзакції, що й зміна стану.
4. **Шлях читання.** `GetOrder` проходить через application-шар, щоб гарантувати перевірку власника ([SRS-FUN-10](srs.md#srs-fun-10), OWASP API1 BOLA).

---

## 2.3 Документування архітектурних рішень (Architecture Decision Records)

| ADR | Рішення | Статус | Вимоги-драйвери |
|---|---|---|---|
| [ADR-001](adr/0001-choice-of-technology.md) | Apache Kafka (KRaft) як брокер подій замість RabbitMQ і NATS JetStream | Approved | [SRS-NFR-REL-02](srs.md#srs-nfr-rel-02), [SRS-NFR-SCAL-02](srs.md#srs-nfr-scal-02), [SRS-NFR-CONS-03](srs.md#srs-nfr-cons-03), [SRS-FUN-13](srs.md#srs-fun-13) |

Контейнер [Apache Kafka](#container-kafka) на діаграмі Рівня 2 та компоненти [Outbox Relay Worker](#comp-outbox-relay) і [Saga Event Consumer](#comp-saga-consumer) на діаграмі Рівня 3 реалізують рішення [ADR-001](adr/0001-choice-of-technology.md).

---

## 2.4 Проєктування та моделювання баз даних

Шар збереження даних реалізовано за принципом «база даних на сервіс» ([SRS, CON-03](srs.md#23-обмеження-constraints)): кожен контейнер володіє власною базою PostgreSQL 16, міжсервісні зовнішні ключі відсутні, а посилання між сервісами (`order_id`, `sku`, `customer_id`) є логічними і узгоджуються через події Saga. Атомарне резервування залишків виконується в Redis ([SRS-FUN-14](srs.md#srs-fun-14)), PostgreSQL Inventory DB є джерелом відновлення ([SRS-FUN-16](srs.md#srs-fun-16)).

**Загальні правила моделі даних**

| Правило | Рішення | Обґрунтування |
|---|---|---|
| Ідентифікатори | `UUID` версії 7 (генерується застосунком) | Часова впорядкованість зберігає локальність B-Tree індексу; ідентифікатор відомий до запису в БД і передається в події |
| Грошові суми | `BIGINT` у мінімальних одиницях валюти (`*_minor`) + `CHAR(3)` ISO 4217 | Відсутність похибок округлення `FLOAT`; збіг з `int64` у Protobuf і `integer/int64` в OpenAPI |
| Дати й час | `TIMESTAMPTZ` (UTC) | Однозначність для мультирегіональних даних |
| Статуси | PostgreSQL `ENUM` | Обмеження допустимих значень на рівні СУБД; збіг з enum в API |
| Optimistic locking | `version INTEGER` в агрегатах | Виявлення конкурентних змін (`UPDATE … WHERE version = $v`) |
| Soft delete | `deleted_at` лише для `products` | Замовлення та платежі не видаляються (аудит), товари архівуються |
| Службові таблиці | `outbox`, `processed_events` у кожній БД сервісу-учасника Saga | Transactional Outbox ([SRS-FUN-12](srs.md#srs-fun-12)), Idempotent Consumer ([SRS-FUN-23](srs.md#srs-fun-23)) |

### 2.4.1 Order DB (Order Service)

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
|---|---|---|---|---|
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

### 2.4.2 Catalog DB (Catalog Service)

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
|---|---|---|
| `products` | PK `sku` | Товар; `status` ENUM (`ACTIVE`, `ARCHIVED`), `deleted_at` для soft delete, базова ціна в UAH |
| `product_translations` | PK (`sku`, `locale`), FK → `products` | Назва та опис мовою `uk`/`en` ([SRS-FUN-04](srs.md#srs-fun-04)) |
| `regional_prices` | PK (`sku`, `region`), FK → `products`, FK → `fx_rates` | Ціна для регіону; `fx_rate_id` фіксує курс перерахунку ([SRS-FUN-05](srs.md#srs-fun-05)) |
| `fx_rates` | PK `fx_rate_id`, UNIQUE (`base_currency`, `quote_currency`, `rate_date`) | Офіційний курс НБУ; `NUMERIC(18,8)` |

### 2.4.3 Inventory DB (Inventory Service) та Stock Store (Redis)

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
|---|---|---|
| `stock_items` | PK `sku` | Залишок; CHECK `available` ≥ 0 AND `reserved` ≥ 0 |
| `reservations` | PK `reservation_id`, UNIQUE `order_id` | Резервування; `status` ENUM (`ACTIVE`, `CONFIRMED`, `RELEASED`, `EXPIRED`); `expires_at` для TTL ([SRS-FUN-15](srs.md#srs-fun-15)) |
| `reservation_items` | PK (`reservation_id`, `sku`), FK → `reservations`, FK → `stock_items` | Позиції резервування |
| `stock_adjustments` | PK `id`, FK → `stock_items` | Журнал поповнень і коригувань оператором складу ([SRS-FUN-17](srs.md#srs-fun-17)) |
| `outbox`, `processed_events` | як в Order DB | Події `InventoryReserved`, `InventoryRejected`, `InventoryReleased` |
| Redis `stock-SKU` | String | Доступний залишок; змінюється лише Lua-скриптом `reserve.lua` |
| Redis `res-ORDER_ID` | Hash, TTL 900 с | Позиції резерву; ідемпотентність повторної обробки `OrderCreated` |
| Redis `rl-SUB` | Hash, TTL 120 с | Стан Token Bucket API Gateway (окремий екземпляр Rate Limit Store) |

Позначення `SKU`, `ORDER_ID`, `SUB` у ключах Redis підставляються значеннями; фактичний формат ключа — `stock:{sku}`.

### 2.4.4 Payment DB та Notification DB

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
|---|---|---|
| `payments` | PK `payment_id`, UNIQUE `order_id` | Один платіж на замовлення; `order_id` є ключем ідемпотентності PSP ([SRS-FUN-18](srs.md#srs-fun-18)); `status` ENUM (`AUTHORIZED`, `FAILED`, `REFUNDED`); реквізити картки не зберігаються ([SRS, CON-06](srs.md#23-обмеження-constraints)) |
| `payment_attempts` | PK `id`, FK → `payments` | Журнал викликів PSP для аналізу Circuit Breaker ([SRS-FUN-20](srs.md#srs-fun-20)) |
| `notifications` | PK `notification_id`, UNIQUE `event_id` | Сповіщення; email не зберігається, отримується з IdP за `customer_id` ([SRS-NFR-SEC-05](srs.md#srs-nfr-sec-05)) |
| `delivery_attempts` | PK `id`, FK → `notifications` | Спроби доставки SMTP, не більше 5 |

### 2.4.5 План індексування

| Таблиця | Індекс | Тип | Запит, який оптимізує |
|---|---|---|---|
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

## 2.5 Специфікація міжсервісних контрактів (API)

Контракти спроєктовано за підходом API-First і збережено як вихідні файли в каталозі [api/](api/):

| Файл | Формат | Взаємодія (C4 Рівень 2) | Вимоги |
|---|---|---|---|
| [openapi.yaml](api/openapi.yaml) | OpenAPI 3.0.3 (YAML) | Web SPA → Ingress → [API Gateway](#container-api-gateway) | [SRS-FUN-01…10](srs.md#srs-fun-01), [SRS-FUN-17](srs.md#srs-fun-17), [SRS-NFR-SEC-03](srs.md#srs-nfr-sec-03) |
| [order_service.proto](api/proto/eventmarket/order/v1/order_service.proto) | gRPC proto3 | API Gateway → [Order Service](#container-order-service) | [SRS-FUN-08…11](srs.md#srs-fun-08) |
| [catalog_service.proto](api/proto/eventmarket/catalog/v1/catalog_service.proto) | gRPC proto3 | Order Service → [Catalog Service](#container-catalog-service) (лише читання) | [SRS-FUN-06](srs.md#srs-fun-06) |
| [saga_events.proto](api/proto/eventmarket/events/v1/saga_events.proto) | Protobuf (Schema Registry, BACKWARD) | Order ↔ Inventory ↔ Payment через [Apache Kafka](#container-kafka) | [SRS-FUN-21…23](srs.md#srs-fun-21), [SRS-NFR-QUAL-02](srs.md#srs-nfr-qual-02) |

**Ендпоінти зовнішнього REST API** (базовий шлях `/v1`, схема безпеки `bearerAuth` — JWT RS256):

| Метод і шлях | Операція | Роль | Успіх | Помилки |
|---|---|---|---|---|
| `POST /orders` | `createOrder` | `customer` | `202` + `Location` | 400, 401, 403, 409, 422, 429, 500, 503 |
| `GET /orders/{orderId}` | `getOrder` | `customer` (власник) | `200` + `ETag` | 400, 401, 404, 429, 500 |
| `GET /products/{sku}?region=` | `getProduct` | будь-яка | `200` | 400, 401, 404, 429, 500 |
| `PUT /products/{sku}/prices/{region}` | `upsertRegionalPrice` | `catalog_manager` | `200` | 400, 401, 403, 404, 412, 500 |
| `POST /inventory/stock-adjustments` | `createStockAdjustment` | `warehouse_operator` | `201` | 400, 401, 403, 404, 409, 500 |

Помилки повертаються у форматі `application/problem+json` (RFC 9457) з полем `traceId` для кореляції з Jaeger. Відповідність кодів gRPC і HTTP: `INVALID_ARGUMENT` → 400, `UNAUTHENTICATED` → 401, `PERMISSION_DENIED` → 403, `NOT_FOUND` → 404, `ALREADY_EXISTS` → 409, `FAILED_PRECONDITION` → 422, `UNAVAILABLE` → 503. Синтаксис перевірено інструментами `openapi-spec-validator` (OpenAPI 3.0) та `protoc` 3 (усі три `.proto`).

---

## 2.6 Моделювання логіки критичних вузлів

Позначення: `:=` — присвоювання; `=` — порівняння; `AND`, `OR`, `NOT` — логічні оператори; `Items[i]` — i-й елемент масиву позицій (1 ≤ i ≤ n); `≠`, `≤` — відношення.

### 2.6.1 Алгоритм 1. Прийняття замовлення з Idempotency-Key та Transactional Outbox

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
    D4 -- "Так" --> E503[/"Вивід: 503 ServiceUnavailable"/]
    D4 -- "Ні" --> P4["i := 1; total := 0"]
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

### 2.6.2 Алгоритм 2. Атомарне резервування залишків (Redis Lua + Outbox)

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
    D0 -- "Так" --> PR0["result := REJECTED; bad := NULL"]
    D0 -- "Ні" --> L0
    subgraph LUA ["Lua-скрипт reserve.lua: атомарне виконання в Redis"]
        L0{"EXISTS res-E.order_id = 1"}
        L0 -- "Ні" --> L1["i := 1"]
        L1 --> L2{"i ≤ n"}
        L2 -- "Так" --> L3["a := GET stock-Items[i].sku"]
        L3 --> L4{"a = NULL OR a < Items[i].quantity"}
        L4 -- "Ні" --> L5["i := i + 1"]
        L5 --> L2
        L4 -- "Так" --> L6["result := REJECTED; bad := Items[i].sku"]
        L2 -- "Ні" --> L7["j := 1"]
        L7 --> L8{"j ≤ n"}
        L8 -- "Так" --> L9["DECRBY stock-Items[j].sku Items[j].quantity; HSET res-E.order_id Items[j].sku Items[j].quantity; j := j + 1"]
        L9 --> L8
        L8 -- "Ні" --> L10["EXPIRE res-E.order_id TTL; result := RESERVED"]
        L0 -- "Так" --> L11["result := ALREADY_RESERVED"]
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

### 2.6.3 Алгоритм 3. Обробка подій Saga з дедуплікацією, повторами та Dead Letter Topic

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
    PRB2 --> PD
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
    D7 -- "Ні" --> PD
    D7 -- "Так" --> P9["sleep (100 × 2^attempt мс ± 20 %)"]
    P9 --> P2
    PD --> PN
    PRB --> PN
    PN --> D0
```

### 2.6.4 Обробка крайових випадків

| Ситуація | Алгоритм | Поведінка |
|---|---|---|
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

## 2.7 Інтеграційний аудит та верифікація цілісності доменів

### 2.7.1 Матриця узгодженості типів

| Атрибут | БД (2.4) | OpenAPI (2.5) | Protobuf (2.5) | Алгоритми (2.6) |
|---|---|---|---|---|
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

### 2.7.2 Виявлені та усунені розбіжності

| ID | Розбіжність | Шари | Виправлення |
|---|---|---|---|
| IM-01 | Сума в API як `number` (double), у БД `BIGINT` | API ↔ БД | `Money.amountMinor: integer/int64` в OpenAPI, `int64` у Protobuf |
| IM-02 | Алгоритм 3 записує `cancel_reason`, а в БД поля не було | Логіка ↔ БД | Додано `orders.cancel_reason` з CHECK; enum `CancelReason` в API і Protobuf |
| IM-03 | Алгоритм 1 брав ціну з `Items[i].price`, хоча API ціну не приймає | Логіка ↔ API | Ціна береться з `PriceMap` (Catalog gRPC); знімок у `unit_price_minor` |
| IM-04 | `Idempotency-Key`: в API до 64 символів, у БД `VARCHAR(255)` | API ↔ БД | `VARCHAR(64)`, однаковий pattern в API і `.proto` |
| IM-05 | Алгоритм 2 використовує TTL резерву, у БД не було `expires_at` | Логіка ↔ БД | Додано `reservations.expires_at`, частковий індекс, причина `RESERVATION_EXPIRED` |
| IM-06 | Алгоритм 3 веде журнал статусів, таблиці не було | Логіка ↔ БД | Додано `order_status_history` |
| IM-07 | `orderId` в API `uuid`, у чернетці БД `SERIAL` | API ↔ БД | `UUID` (v7) у всіх таблицях |
| IM-08 | `Order` у `.proto` без `version`, хоча API повертає `ETag` | API ↔ gRPC | Додано `int32 version = 9` |

### 2.7.3 Production Readiness Report

| Критерій | Статус |
|---|---|
| Кожне поле запитів і відповідей API має місце збереження в БД відповідного сервісу | Виконано |
| Типи та діапазони значень збігаються в БД, OpenAPI, Protobuf і алгоритмах (табл. 2.7.1) | Виконано |
| Кожна сутність, з якою працюють алгоритми, існує в схемі даних | Виконано |
| Усі негативні сценарії алгоритмів мають код помилки в контракті | Виконано |
| Контракти синтаксично валідні (`openapi-spec-validator`, `protoc`) | Виконано |
| Між сервісами немає зовнішніх ключів (database per service) | Виконано |
| Критичні блокери (showstoppers) | Відсутні |

**Висновок.** Специфікації даних, контрактів і алгоритмів узгоджені та готові до реалізації в Розділі 3. Залишкові ризики, які потребують перевірки під час реалізації: обсяг `outbox` у піку (≈ 1 000 рядків/с при 500 RPS) — контролюється добовим партиціонуванням; розбіжність Redis і PostgreSQL після відмови Redis — контролюється метрикою `inventory_drift_items` ([SRS-NFR-CONS-04](srs.md#srs-nfr-cons-04)); актуальність курсів валют — не старше 24 год ([SRS-FUN-05](srs.md#srs-fun-05)).
