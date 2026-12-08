# Этап 3.5.x → 4.0.10

Основание: S14–S20 в [sources.md](sources.md). Применять к используемым компонентам; официальный Migration Guide и changelog проверять целиком по обнаруженным маркерам, а release notes зависимостей — по фактическим версиям. Таблицы ниже помогают обнаружить регрессии, не заменяют эти источники.

## Подготовка на Boot 3.5.x

- Определить фактическую версию во всех effective POM. Согласно официальному Migration Guide сначала перейти на актуальный стабильный патч 3.5.x, доступный по политике и лицензии проекта. Подтвердить точный релиз и доступность; сохранить выбор в DECISIONS.md. Не использовать `3.5.x` как Maven-версию. Не понижать уже более новый патч. Если сеть запрещена, использовать подтверждённые локальные сведения; недоказанный выбор патча отметить BLOCKED.
- Зафиксировать исходные dependency tree, effective POM, overrides, тесты, запуск и SCA. Аудит по [dependency-audit.md](dependency-audit.md) повторять и для подготовительного обновления 3.5.x, и для 4.0.10. До перехода установить совместимые версии внешних BOM, стартеров и генераторов. При отсутствии поддержки предложить официального преемника и получить согласие на замену библиотеки.
- Проверить удаляемые API Boot 3.x и используемые deprecated API компонентов, подготовить необходимые замены и обновить API, ставшие deprecated при переходе, по правилам SKILL.md с проверкой семантики. Для Spring Security 6.5 использовать официальный guide подготовки к 7.0 (S18); проверить Lambda DSL, path matchers, method security, кастомные permission evaluators и префиксы ролей. Сохранять существующие правила доступа, включая явный пустой префикс, если он применялся. Не добавлять роли и не менять `hasPermission` на `hasRole` ради компиляции.
- Сверить JDK/CI, Maven, compiler и toolchains с требованиями Boot 4.0. Java ≥17, Servlet 6.1 / Jakarta EE 11; Kotlin ≥2.2 и native-image ≥25 только если используются. Проверить внешний servlet container, плагины и драйверы. Не обновлять Java автоматически, если текущая версия поддерживается.
- Пройти gate 3.5.x по [validation.md](validation.md); зафиксировать контракты для сравнения после перехода.

## Переход на 4.0.10

После аудита зависимостей и прохождения baseline начать с OpenRewrite по разделу ниже, пока исходный Boot ещё на 3.5.x. Затем синхронизировать Boot parent/BOM/plugin и runtime artifacts с 4.0.10. Применить официальный путь каждой связанной библиотеки, получив согласие только на предлагаемые замены сторонних библиотек; проверить версию и реальный API целевых артефактов. Не обновлять управляемые компоненты произвольно поверх BOM. Для Spring Framework 7, Spring Security 7, Spring Data, Hibernate, Spring Kafka, AMQP, Batch, Session и других используемых проектов читать соответствующие официальные release/migration notes, ссылки на которые есть в S14.

| Маркер | Действие / проверка |
|---|---|
| Стартеры, auto-config imports, `spring.factories`, собственные starters | Boot 4 разделён на модули. Найти соответствующие технологические runtime/test starters и актуальные пакеты по таблицам S14 и локальным JAR. Проверить auto-configuration conditions и регистрацию расширений. Classic starters допустимы временно для диагностики; удалить временные после перехода и проверить фактический classpath. |
| `spring-boot-starter-undertow`, снятые интеграции, executable launch scripts | Проверить раздел removed features. Если нужна замена реализации другой библиотекой, предложить её и дождаться явного согласия. Проверить Servlet 6.1, развёртывание WAR, запуск `java -jar`, Docker/CI. |
| `ObjectMapper`, custom serializers/deserializers, Jackson annotations/modules | Boot 4 предпочитает Jackson 3. Проверить реальные потребители mapper, переход с `com.fasterxml.jackson` на `tools.jackson` и настройки auto-config. Аннотации Jackson сохраняют прежний пакет/GA. Мигрировать по официальному guide (S14/S19), не делать слепую глобальную замену. |
| Jackson defaults и свойства | Проверить `JsonMapper`/`XmlMapper`, customizers, module discovery, `spring.jackson.*` и изменения defaults. Сравнить JSON-контракты (null, dates, enums, неизвестные поля, полиморфизм, порядок). `spring.jackson.use-jackson2-defaults` допустим при подтверждённой необходимости сохранения поведения. Jackson 2 может оставаться для требующих его библиотек; `spring-boot-jackson2` — временный deprecated bridge, проверить его поддержку на последующих этапах. Для auto-config Jackson 2 в Boot 4 проверить свойства `spring.jackson2.*`; прежние `spring.jackson.*` из Boot 3 переносить по фактическому потребителю и metadata, не переименовывать глобально. Для Jackson 3 использовать применимые `spring.jackson.*` (S14). Не удалять Jackson 2 вслепую. |
| Security DSL, `AntPathRequestMatcher`, `MvcRequestMatcher`, OAuth2/JWT, method security | Проверить S18 и целевой Security API. При замене matchers проверить context/servlet paths, порядок правил, allow/deny, 401/403, CSRF/CORS, redirects, роли/authorities, JWT и `PermissionEvaluator`. Не ослаблять авторизацию для прохождения сборки. |
| `@MockBean`, `@SpyBean`, `MockitoTestExecutionListener`, test slices, `MockMvc`, `TestRestTemplate`, `WebTestClient` | Проверить удалённые тестовые API, перейти на Framework `@MockitoBean`/`@MockitoSpyBean` с сохранением bean scope, qualifiers и поведения mocks; отдельно проверить `@Mock`/`@Captor` и `MockitoExtension`. Подключить соответствующие Boot test modules; при необходимости явно настроить `@AutoConfigureMockMvc` и другие auto-config annotations. Сравнить число тестов и результаты. |
| JPA/Hibernate, JDBC, Flyway/Liquibase, Redis/MongoDB | Проверить JPA API, запросы, типы, SQL, транзакции и совместимость данных. Для MongoDB проверить UUID/BigDecimal representation и свойства; не мигрировать данные или менять схему без отдельного основания. |
| Kafka/AMQP, retry, Batch | Проверить изменения API retry/configuration и фактическую семантику доставки; если Batch ранее хранил метаданные в БД, сохранить JDBC-вариант вместо нового in-memory default. |
| `spring.session.redis.*`, `spring.session.mongodb.*`, Actuator, `PathRequest` | Проверить переименования свойств сессий, новые default probes и доступ к static resources (включая `/fonts/**`). Сохранить ожидаемые cookie/session, exposure и security. |
| `PropertyMapper`, `alwaysApplyingWhenNonNull`, `always()` | Проверить передачу null в адаптеры, предикаты и получатели: в 4.0 null по умолчанию пропускается, прежний метод удалён. Использовать `always()` только если прежний контракт требует вызова с null. |
| `HttpMessageConverters`, `HttpMessageConverter` beans | Проверить отдельно client/server converters, порядок и замены defaults. Для прежних пользовательских converter beans проверить переход на `ClientHttpMessageConvertersCustomizer` / `ServerHttpMessageConvertersCustomizer`. Сравнить media types и JSON. |
| Maven `optional`, `includeOptional`, `loaderImplementation`, WAR | Проверить реальный состав executable JAR: optional-зависимости по умолчанию исключаются; `includeOptional` использовать при необходимости сохранения состава. Удалить CLASSIC loader. Для внешнего Tomcat проверить runtime starter и forwarded headers, включая ранее используемый framework filter. |
| Spring Retry, Spring Authorization Server | Проверить прекращение отдельного управления версиями Spring Retry и Authorization Server. Для прямого Spring Retry подтвердить совместимую версию или предложить согласуемый переход на возможности Framework; проверить число попыток, задержки и исключения. Проверить overrides Authorization Server относительно Security BOM. |
| Logback, DevTools | Если применимо, сравнить кодировку логов и поведение live reload с baseline; сохранять требуемые настройки. |
| Properties, `EnvironmentPostProcessor`, `BootstrapRegistry`, nullable annotations | Сверить changelog S16 и metadata, deployment/env/profile keys. Проверить актуальные пакеты, `spring.factories`, JSpecify только где применимо. При необходимости использовать временный properties migrator и удалить после устранения замечаний. |

## OpenRewrite: подготовка и запуск на исходном Boot 3.5.x

OpenRewrite автоматизирует механические изменения POM, Java API, стартеров и свойств конфигурации. Это стандартный первый инструмент данного скилла для перехода 3.5 → 4.0, но Spring Boot не требует его для ручной миграции. Рецепт не заменяет аудит сторонних библиотек, CVE overrides и проверки поведения. Не запускать агрегатный рецепт на уже мигрированном проекте без конкретной необходимости.

1. Проверить существующую конфигурацию и доступные артефакты. Подобрать точные совместимые стабильные версии плагина и пакета рецептов по S20–S22 и разрешённым Maven-репозиториям, проверить лицензию и требования доступа. Не использовать RELEASE, LATEST, диапазоны или SNAPSHOT. Зафиксировать версии, источник и фактическую доступность в DECISIONS.md. Использовать уже настроенный вариант, если он применим. Не добавлять внешние репозитории и credentials без разрешения.
2. Если конфигурации нет, временно добавить плагин в `build/plugins` корневого POM, который охватывает нужный Maven reactor (при нескольких независимых reactor — в соответствующие корни). Учитывать наследование и pluginManagement. Пакет рецептов добавлять как зависимость плагина, а не приложения. Не привязывать rewrite:run к фазам стандартной сборки или CI.

   ```xml
   <plugin>
       <groupId>org.openrewrite.maven</groupId>
       <artifactId>rewrite-maven-plugin</artifactId>
       <version>PLUGIN_VERSION</version>
       <configuration>
           <activeRecipes>
               <recipe>org.openrewrite.java.spring.boot4.UpgradeSpringBoot_4_0</recipe>
           </activeRecipes>
           <exportDatatables>true</exportDatatables>
           <failOnInvalidActiveRecipes>true</failOnInvalidActiveRecipes>
       </configuration>
       <dependencies>
           <dependency>
               <groupId>org.openrewrite.recipe</groupId>
               <artifactId>rewrite-spring</artifactId>
               <version>RECIPE_VERSION</version>
           </dependency>
       </dependencies>
   </plugin>
   ```

   PLUGIN_VERSION и RECIPE_VERSION — заполнить подтверждёнными конкретными версиями до запуска. Сохранить исходную конфигурацию проекта и diff перед добавлением. Если политика проекта запрещает временное изменение POM, допустим эквивалентный вызов Maven с полными координатами плагина и параметром `rewrite.recipeArtifactCoordinates` по S21.

3. Используя Maven Wrapper (на Windows `mvnw.cmd`), реальные профили и настройки проекта, выполнить `./mvnw rewrite:discover`, подтвердить точный ID рецепта, затем изучить его состав через `rewrite:discover -Ddetail=true -Drecipe=org.openrewrite.java.spring.boot4.UpgradeSpringBoot_4_0 -Drecursion=5` и исходники соответствующего релиза. Выполнить `./mvnw rewrite:dryRun`. Сохранить exit code, путь к `target/rewrite/rewrite.patch`, отчётам и предупреждениям о разборе исходников. При проблемах classpath или разбора устранить причину либо явно проверить пропущенные модули вручную.
4. Проверить каждую предлагаемую группу изменений: версии, смену библиотек, JDK, BOM/overrides, Jackson, security, тесты, API и свойства. Исключить не требуемый миграцией рефакторинг, форматирование, неподтверждённые удаления CVE overrides и несогласованные замены библиотек. Сохранить проверенные переходы с новых deprecated API. При сомнении обратиться к официальным источникам. Если весь dryRun допустим, до `run` сохранить воспроизводимый pre-run snapshot изменяемых файлов, включая незакоммиченные правки и index, либо использовать изолированную копию. Выполнить `./mvnw rewrite:run` и проверить фактический diff. Иначе выбрать подходящие подрецепты с новым dryRun либо выполнить нужные изменения вручную. Если фактический diff отличается от проверенного dryRun, повторно проверить каждую группу, исключить только собственные недопустимые hunks и новые файлы, затем сверить результат с pre-run snapshot. При невозможности надёжно отделить изменения использовать изолированную копию и переносить только проверенные изменения. Не откатывать пользовательские правки.
5. Если рецепт выбирает иной патч Boot, привести результат к согласованному маршруту 4.0.10 с проверкой совместимости; не понижать исходный проект. После последнего необходимого запуска и проверки diff удалить временный Maven-плагин OpenRewrite, его зависимости, свойства, профили и другие добавленные для него настройки POM, сохранив ранее существующую конфигурацию. Повторить аудит зависимостей и API, вручную завершить пропущенные миграции. Выполнить контрольную сборку, тесты и запуск уже без временной конфигурации.
6. Если OpenRewrite недоступен, запрещён политикой, не применим к проекту или не может безопасно выполнить переход, записать причину в DECISIONS.md, удалить уже добавленную временную конфигурацию OpenRewrite и выполнить ручную миграцию по S14–S19. Не оставлять миграцию незавершённой только из-за отсутствия инструмента.

## Gate 4.0

Проверить [validation.md](validation.md), [component-checks.md](component-checks.md) по фактическим компонентам, полный аудит зависимостей, отсутствие непредусмотренных остатков Boot 3 и временных инструментов. Проверить контракты относительно baseline 3.5.x, а также оставшиеся compatibility bridges и их применимость на 4.1/4.2. Если проект уже на 4.x, восстановить доступные доказательства для текущей версии; не заявлять, что отсутствовавшие исторические проверки выполнены. Критичные незакрытые ошибки блокируют следующий этап.
