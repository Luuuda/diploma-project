# Документація кваліфікаційної роботи

**Тема:** Розробка масштабованої подієво-орієнтованої екосистеми для мультинаціонального маркетплейсу

**Студент:** Андрющенко Людмила Анатоліївна
**Науковий керівник:** Добровольський Юрій Георгійович
**Спеціальність:** F2/121 Інженерія програмного забезпечення
**Рівень:** Бакалавр

[![Docs Quality Gate](https://github.com/Luuuda/diploma-project/actions/workflows/docs-linter.yml/badge.svg)](https://github.com/Luuuda/diploma-project/actions/workflows/docs-linter.yml)

**Зведений моноліт пояснювальної записки (Розділи 1–2, Google Docs):** [відкрити документ](https://docs.google.com/document/d/https://drive.google.com/drive/folders/1WLneofwm-3MEOKyEV1ghUs_j0SHIyWh2?hl=ru/edit)

## Структура пояснювальної записки

- [Thesis Proposal](proposal.md)
- [Вступ](0_intro.md)
- [Розділ 1. Аналіз аналогів та технічне завдання](1_analysis.md)
- [Розділ 2. Обґрунтування архітектурних рішень та проєктування системи](2_design.md)
  - [2.1 Обґрунтування архітектурного стилю та патернів проєктування](2_design.md#21-обґрунтування-архітектурного-стилю-та-патернів-проєктування)
  - [2.2 Контекстне та контейнерне моделювання системи (C4 Model: Levels 1–2)](2_design.md#22-контекстне-та-контейнерне-моделювання-системи-c4-model-levels-12)
  - [2.3 Компонентне моделювання та опис серверного ядра (C4 Model: Level 3)](2_design.md#23-компонентне-моделювання-та-опис-серверного-ядра-c4-model-level-3)
  - [2.4 Контур безпеки програмного рішення (Application Security)](2_design.md#24-контур-безпеки-програмного-рішення-application-security)
  - [2.5 Специфікація міжсервісних контрактів та топологія API-маршрутів](2_design.md#25-специфікація-міжсервісних-контрактів-та-топологія-api-маршрутів)
  - [2.6 Моделювання користувацького досвіду та транзакційних сценаріїв (Use Cases)](2_design.md#26-моделювання-користувацького-досвіду-та-транзакційних-сценаріїв-use-cases)
  - [2.7 Проєктування та документування моделей даних (ERD / NoSQL Schema)](2_design.md#27-проєктування-та-документування-моделей-даних-erd--nosql-schema)
  - [2.8 Інтеграційний аудит та висновок про готовність архітектури до реалізації](2_design.md#28-інтеграційний-аудит-та-висновок-про-готовність-архітектури-до-реалізації)
  - [Висновки до розділу 2](2_design.md#висновки-до-розділу-2)
- [Розділ 3. Реалізація, тестування та розгортання](3_implementation.md)
- [Висновки](4_conclusions.md)

## Контроль якості документації

Кожен Pull Request у гілку `main` перевіряє workflow [docs-linter.yml](../.github/workflows/docs-linter.yml): markdownlint-cli2 сканує `docs/**/*.md` за правилами [.markdownlint.json](../.markdownlint.json). Локальна перевірка: `npx markdownlint-cli2 "docs/**/*.md"`.

## Специфікація та архітектурні рішення

- [Специфікація вимог (SRS, ISO/IEC/IEEE 29148)](srs.md)
- [Каталог ADR](adr/)
  - [ADR-001: Вибір брокера подій — Apache Kafka (KRaft)](adr/0001-choice-of-technology.md)
- [API-контракти](api/)
  - [OpenAPI 3.0: зовнішній REST API](api/openapi.yaml)
  - [gRPC: Order Service](api/proto/eventmarket/order/v1/order_service.proto)
  - [gRPC: Catalog Service](api/proto/eventmarket/catalog/v1/catalog_service.proto)
  - [gRPC: Inventory Service](api/proto/eventmarket/inventory/v1/inventory_service.proto)
  - [Protobuf: події Saga](api/proto/eventmarket/events/v1/saga_events.proto)
- [UML-модель прецедентів (StarUML)](uml/EventMarket_UseCase.mdj)

## Календарний план

| № | Назва етапу | Термін виконання | Статус |
| --- | --- | --- | --- |
| 1 | Аналіз аналогів і формування вимог | Жовтень 2026 | In Progress |
| 2 | Обґрунтування технологічного стеку | Листопад 2026 | To Do |
| 3 | Проєктування архітектури (C4, UML, AsyncAPI, ADR) | Листопад – Грудень 2026 | Done |
| 4 | Алгоритмізація критичних вузлів і реалізація базового ядра (Saga, Outbox, Redis) | Грудень 2026 – Лютий 2027 | To Do |
| 5 | Проєктування API, схеми розгортання та CI/CD | Березень 2027 | To Do |
| 6 | Інструментальний аудит: тестування, SAST, k6, chaos | Квітень 2027 | To Do |
| 7 | Апробація результатів і підготовка публікації | Квітень 2027 | To Do |

Травень 2027 зарезервовано під нормоконтроль і передзахист.
