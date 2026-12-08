# Этап 4.1.3: изменения для проверки

Основание: S1, S6, S7. Чек-лист ниже — краткая рабочая выжимка, не исчерпывающий changelog. Сначала искать маркеры в исходниках, POM, тестах и deployment-конфигурации; неприменимое отметить N/A. Не менять работающие новые API.

| Маркер | Действие / проверка |
|---|---|
| Deprecated Boot API | Проверить компиляцию с новым classpath, устранить удалённые API, проверить новые deprecations и их официальные замены по правилам SKILL.md. |
| `jarmode=layertools` | Использовать поддерживаемый `tools`, проверить команды извлечения слоёв и Dockerfile. |
| AOT и `skipTests` | Проверить CI: `skipTests` больше не пропускает test AOT в Boot Maven plugin; не обходить тесты через `maven.test.skip`. |
| `spring.data.jpa.repositories.bootstrap-mode` | Для deferred проверить наличие подходящего `AsyncTaskExecutor`; для lazy проверить инициализацию и ошибки при первом запросе. |
| `server.tomcat.basedir` | Временная база Tomcat теперь очищается при закрытии контекста; проверить сохранность нужных файлов. |
| `ReactorClientHttp*Builder` | Проверить влияние системных proxy properties на маршрутизацию исходящих запросов. |
| Derby, jOOQ | Derby deprecated; не заменять СУБД автоматически. Проверить JDK для фактической версии jOOQ. |
| Spring gRPC 1.0 | Проверить перенос автоконфигурации и стартеров в Boot 4.1 / gRPC 1.1; не переписывать другой gRPC стек. |
| Jackson / cookies | Проверить пользовательские handlers, mapper beans и тесты cookie handling. |
| Observability | Проверить автоматически применяемые Kafka/Rabbit conventions и OTEL env vars. |
| Elasticsearch | `spring.elasticsearch.socket-keep-alive` теперь true по умолчанию. |

## Удалённые свойства (S7)

| Старое | Замена / проверка |
|---|---|
| `logging.file.clean-history-on-start` | `logging.logback.rollingpolicy.clean-history-on-start` |
| `logging.file.max-history` | `logging.logback.rollingpolicy.max-history` |
| `logging.file.max-size` | `logging.logback.rollingpolicy.max-file-size` |
| `logging.file.total-size-cap` | `logging.logback.rollingpolicy.total-size-cap` |
| `logging.pattern.rolling-file-name` | `logging.logback.rollingpolicy.file-name-pattern` |
| `spring.data.redis.lettuce.cluster.refresh.adaptive` | adaptive triggers включены по умолчанию; проверить topology refresh. |
| `spring.datasource.oracleucp.role-name` | Нет указанной замены; проверить настройку UCP. |

Конфигурационный changelog 4.1 сравнивает 4.0.7 с 4.1.0, а не точные версии этого проекта. Поэтому проверять реальные metadata и effective POM 4.0.10/4.1.3, а не считать таблицу исчерпывающей.
