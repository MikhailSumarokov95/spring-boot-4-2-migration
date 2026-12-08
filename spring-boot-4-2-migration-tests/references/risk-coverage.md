# Инвентаризация рисков и карта покрытия

Читать применимые разделы по результатам обследования проекта. Это перечень направлений для поиска сценариев, а не утверждение, что все перечисленные функции изменились в Boot 4. Для каждой используемой библиотеки установить исходную resolved version и предполагаемую целевую линию по BOM и официальному пути перехода. Проверить переходы Boot, Framework, Security, Data, Jackson, ORM, тестовых и сторонних интеграций. При неизвестной точной целевой версии явно указать допущение и проверить применимые переходы, не выбирать случайную версию.

## Обследование

- Изучить effective POM, dependency tree, активные профили, plugin/processor/generator configuration и зависимости тестового classpath. Искать фактическое использование в исходниках, resources, автоконфигурациях, generated sources и настройках окружений. Для каждого семейства определить затронутые контракты, включая транзитивные изменения и изменившиеся defaults.
- Найти все HTTP/gRPC endpoints, consumers/producers, scheduled jobs, batch jobs, listeners, публичные сервисы, repositories и другие входы. Проследить от каждого входа до значимых ветвей, persistence, security и внешних эффектов. Выявить сценарии, которые зависят от Spring proxies, binding, validation, conversion, ORM, сериализации, concurrency или сторонних интеграций.
- Учитывать release notes и migration guides для всех пересекаемых версий. При сомнении открыть исходники и тесты upstream на соответствующих тегах, сопоставить вызовы проекта и реализации. Не передавать приватный код в поиск. Для внутренней библиотеки использовать документацию и доступные локальные исходники. Если точный риск неизвестен, пометить его как неподтверждённый и проверить наблюдаемый контракт.
- Для каждой области зафиксировать применимость, каждый значимый сценарий, источник ожидаемого поведения, риск и уровень теста. Группировать эквивалентные варианты параметризованными тестами, но не скрывать разные контракты одной строкой. Оценивать приоритет по возможному воздействию, а не количеству строк кода.

## Направления покрытия

| Область | Проверяемые контракты (если используются) |
|---|---|
| HTTP MVC/WebFlux, REST, validation | Маршруты, path matching, binding и conversion, обязательные/неизвестные параметры, ошибки и статусы, response headers, content negotiation, exception handlers, multipart, кодировки, pagination/sorting, фильтрация. |
| Security | Реальные filter chains, matcher order, JWT claims/authorities, authentication, method security, hasPermission/PermissionEvaluator, role prefixes, разграничение ресурсов и tenant, 401/403, CSRF/CORS, сессии, отрицательные и разрешённые сценарии. |
| Jackson и другие codecs | REST/message/storage JSON, даты/таймзоны, null/отсутствие поля, enum, unknown properties, naming, модули, custom serializers/deserializers, polymorphism, числовая точность, XML при использовании, round-trip с существующими форматами. |
| Persistence | Реальные запросы и specifications, predicates, joins, projections, сортировка, pagination, null, типы UUID/JSON/даты, constraints, lazy loading, cascade, optimistic/pessimistic locking и конкурентные операции, транзакции/rollback/propagation, миграции схемы. |
| Kafka/RabbitMQ/другие messaging | Реальный формат сообщений и headers, keys, routing, ack/commit, повторная доставка, ordering, retry/DLT, idempotency, transactions, error handling, consumer groups. |
| gRPC и внешние клиенты | Generated contracts, request/response, interceptors, metadata, deadlines, status mapping, TLS/auth, timeout, retry, redirects, encoding, обработка недоступности и ошибок внешней системы. |
| Spring container/configuration | Context startup, configuration properties, profiles, env overrides, conditions, bean selection/order, auto-configuration, AOP/proxies, events, lifecycle и применение defaults. |
| Cache/Redis | Key/value format, TTL, invalidation, cache prefixes, transactions, ошибки, multi-tenant isolation. |
| Async/reactive/scheduling/batch/retry | Context propagation, thread/transaction boundaries, cancellation, error propagation, повторный запуск, идемпотентность, commit/checkpoint, time-dependent logic. |
| Business logic | Расчёты, округления, валюты/даты, ограничения, branching, бизнес-валидация, состояние и переходы, фильтрация и права, реакции на null/ошибки, взаимодействия затронутых компонентов. |
| Observability/packaging | Health/readiness, metrics/traces при наличии бизнес-значимых контрактов, masking/redaction, запуск executable artifact и значимых профилей, generated code и discovery тестов. |

## Полнота

Для каждого риска ответить: какой реально используемый сценарий может измениться, какое наблюдаемое поведение надо сохранить, чем оно проверяется, был ли тест реально выполнен. Сценарий без возможности автоматизированной проверки оставить с причиной и способом дальнейшей проверки (например, недоступная инфраструктура или внешнее окружение). Не обозначать его NOT_APPLICABLE, если он применим, но заблокирован. Чистые функции проверять unit-тестами там, где их семантика зависит от обновляемого стека или они входят в затронутые контракты; не писать тесты на бессодержательные getters ради метрики.
