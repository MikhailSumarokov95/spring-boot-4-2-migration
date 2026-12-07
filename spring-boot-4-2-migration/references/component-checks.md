# Проверки по компонентам (читать только применимые разделы)

Это тестовые рекомендации, а не утверждение, что каждый компонент обязательно изменился в 4.2. Не добавлять библиотеку ради проверки. Версии, API и совместимость устанавливать из фактического classpath; при неизвестности — официальный источник.

## HTTP / Security / Jackson
- Сравнить статус, body, headers, content type, redirects, validation/error responses, сериализацию дат, null, enums, неизвестных полей, polymorphism. Сохранить JSON контракты (Jackson 2 и 3 могут легитимно сосуществовать, не удалять Jackson 2 вслепую; annotations имеют старые координаты).
- Проверить Security filter chains, matcher order, JWT claims/authorities, 401/403, CSRF/CORS, session/cookies, method security, Actuator exposure, forwarded headers. Никаких permitAll/отключения security для зелёных тестов.
- HTTP clients: timeouts, proxy, TLS, redirects, encoding, retries. Не переводить RestTemplate на другой клиент автоматически.

## Data / PostgreSQL / Redis
- Проверить Hibernate/JPA API и типы JDBC, query results, lazy relations, transaction propagation/rollback, locking, pagination, timezone, UUID/JSON. Не менять схему или DDL auto-policy для устранения ошибок.
- Flyway/Liquibase: проверить на локальной тестовой БД миграции и validate; не repair/clean production, не менять историю миграций. Проверить версии драйверов и server compatibility.
- Redis: database, key/value serialization, TTL, cache prefixes, transactions, topology/failover.

## Kafka / RabbitMQ
- Kafka client и Spring Kafka — разные версии. Проверить broker compatibility, key/value serializers, headers, schema registry, consumer groups, offsets/ack, retries/DLT, idempotency, transactions, shutdown, custom factory/admin beans. Не менять формат сообщений и настройки доставки без причины.
- RabbitMQ: сохранить AMQP 0.9, если он использовался; проверить starter, message conversion, routing, confirm/return, ack/requeue и DLQ. Использовать только локальный broker/testcontainers.

## gRPC / внешние BOM / внутренние стартеры
- Установить фактически используемый стек (Spring gRPC, сторонние starters или grpc-java). Проверить generated code и plugin/processor versions, client/server startup, TLS, interceptors, deadlines, status mapping, proto compatibility. Не менять proto contracts и не переносить стек автоматически.
- Spring Cloud: проверить gateway filters, Feign, discovery, config import/refresh, compatibility verifier. Spring AI/Modulith: если используются, определить отдельную совместимую версию из официального источника, не гадать. Для SpringDoc, MapStruct, Lombok и внутренних starters проверить поддерживаемые версии, JDK и compiler, автоконфигурации и runtime linkage. Отсутствие данных по внутренней библиотеке — блокер, не доказательство совместимости.

## Observability / tests / packaging
- Проверить метрики, cardinality, health/readiness/liveness, traces, baggage, OTLP exporters, logging redaction и dashboard assumptions. Не отключать экспорт/health ради запуска.
- Testcontainers: проверить модули, JUnit/Mockito/Byte Buddy, Docker availability, integration test count, skipped tests и slices. Запускать только разрешённые тестовые окружения.
- Проверить executable JAR/WAR, Dockerfile, layer extraction, native/AOT только если используются. Не менять CI и base image без технической необходимости.
