# Этап 4.2.0: обязательные проверки

Основание: S2, S8, S9. Проверять только применимые пункты, включая deployment, env/Helm и тесты. Не включать новые возможности без необходимости. Таблица — ориентиры для локального анализа, не полный список изменений.

| Маркер | Действие / проверка |
|---|---|
| `spring-boot-starter-amqp`, `org.springframework.boot.amqp` | Для существующего RabbitMQ AMQP 0.9 сохранить протокол: `spring-boot-starter-rabbitmq`, соответствующий test starter (проверить GA), `spring-boot-rabbitmq`, пакеты `org.springframework.boot.rabbitmq`. Старое имя AMQP starter теперь означает AMQP 1.0! `spring.rabbitmq.*` сохраняются. |
| `server.forward-headers-strategy` | Перенести в `server.request.header.forwarded.strategy`: `native` → `web-server`, `framework`/`none` сохраняются. Не оставлять оба ключа. |
| ForwardedHeaderFilter/Transformer | Проверить выбор одного семейства заголовков, доверенный proxy, URL/redirect и spoofing. По умолчанию `X-Forwarded-*`; RFC 7239 требует `server.request.header.forwarded.naming=rfc-7239`. Prefix игнорируется без `server.request.header.forwarded.use-prefix=true`. Tomcat native не поддерживает RFC/prefix, Jetty native — prefix. `framework` применять только при соответствующей архитектуре и границе доверия. |
| Tomcat redirects | `server.tomcat.{additional-tld-skip-patterns,redirect-context-root,use-relative-redirects}` → `server.tomcat.servlet.*` с тем же суффиксом. Relative redirects теперь true; сохранить прежнее поведение при необходимости. |
| WebFlux multipart | По умолчанию 1MB disk usage per part, 50 parts вместо unlimited. Проверить реальные размеры uploads и безопасные лимиты, не ставить unlimited автоматически. |
| Redis master/replica | Настроенный database теперь учитывается вместо принудительного 0. Проверить ожидаемый DB, ключи и данные. |
| SSL bundles / embedded LDAP | Проверить fail-fast при неподдерживаемых cipher/protocol options в gRPC, LDAP, OTLP. Не ослаблять TLS; при необходимости отдельный bundle с эквивалентной политикой. Для embedded LDAP SSL нужен bundle, клиент берёт данные из embedded config. |
| Janino | Boot больше не управляет версией. Если используется отдельно — явно подтвердить совместимую версию. Проверить logback config; не заменять logging stack без причины. |
| `management.metrics.observations.ignored-meters` | Удалено; активный LongTaskTimer больше не создаётся по умолчанию. Если нужен, проверить `management.metrics.observations.include-active-long-task-timer=true`. Проверить выборочные исключения метрик. |
| Micrometer conventions/global registry | Проверить конфликт старых/новых conventions и тесты глобального registry; test auto-config по умолчанию не добавляет registry глобально. |
| GraphQL HTTP/SSE | Проверить допустимые методы (по умолчанию POST), клиентские GET/OPTIONS, auth. |
| `SPRING_APPLICATION_JSON` | Проверить null/пустые объекты/массивы: теперь обрабатываются как пустые строки. Проверить порядок Set/Map binding. |
| Buildpacks | Ubuntu 26.04 вместо 24.04; проверить base images, native libs, reproducibility. Для Cloud Bindings проверить известную несовместимость (`EnvironmentPostProcessor`); не отключать bindings без проверки фактической конфигурации сервисов. |
| Maven `useTestClasspath` | Deprecated; при переходе на актуальный параметр использовать `testClasspath=all` для эквивалента true, `off` для false, проверить конкретный run/start goal. |

## API и настройки, ставшие deprecated при переходе

`RestTemplate`/`TestRestTemplate`, их builders и auto-config, Pulsar starter, `KafkaProperties.buildProperties`, `RabbitProperties.determine…`, `spring.mvc.pathmatch.matching-strategy`. Проверить, когда появилось deprecation, и при новом deprecation по умолчанию перейти на официально рекомендованный API (RestClient/RestTestClient, KafkaConfigBuilder и т. п.) после подтверждения эквивалентности используемого поведения. Если безопасный переход невозможен, обосновать сохранение в DECISIONS.md. Не менять протокол или библиотеку без соблюдения правил сохранения поведения и согласования замен из SKILL.md. Удалённые или несовместимые API требуют миграции.

Проверить также удалённые deprecated Boot API через компиляцию и runtime. Использовать local metadata и при необходимости временный `spring-boot-properties-migrator` той же версии, удалить после проверки. Changelog 4.2 сравнивает 4.1.3 и 4.2.0.
