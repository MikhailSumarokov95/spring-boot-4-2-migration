# Удаление прежних CVE overrides

Обязательный этап, включая overrides из фактической исходной версии Boot 3.5.x или 4.x. Не терять их происхождение при обновлении BOM. До изменений сохранить список из Git diff/history и baseline.

В `migration/DEPENDENCY_OVERRIDES.md` вести таблицу:

| GA/группа | POM/профиль/свойство | причина/CVE | исходная | BOM 4.2 | фактическая после | решение | доказательство |
|---|---|---|---|---|---|---|---|

Искать явные dependency versions, `*.version`, management entries, imported BOMs, exclusions, forced transitive dependencies, profiles, parent POM и plugin versions. Не считать каждую явную версию override: unmanaged зависимости и build plugins могут нуждаться в версии.

При переходе на Boot 4 проверить смысл version properties: `jackson-bom.version` в Boot 3 управлял Jackson 2, в Boot 4 — Jackson 3 (`tools.jackson`), а Jackson 2 управляется `jackson-2-bom.version`. Сверить [официальный список свойств Boot 4.0](https://docs.spring.io/spring-boot/4.0/appendix/dependency-versions/properties.html), опубликованные BOM фактических версий, parent/imported BOM, effective POM и resolved artifacts. Перенести прежний Jackson 2 override на корректное управление только если он всё ещё необходим; не перенести номер 2.x на BOM Jackson 3 и не переименовывать намеренный override Jackson 3 в уже мигрированном проекте. Сохранить исходное CVE-обоснование, проверить обе фактически используемые линии отдельно.

Для каждой логической группы (например, Netty/Jackson/Logback) определить, зачем она была зафиксирована. Сопоставить затронутые CVE и диапазоны исправленных версий с конкретным артефактом и advisory/SCA, а не только номером версии. Проверить обычную версию Boot BOM без override. При известном баге проверить fix/regression. Если причина не установлена или SCA недоступен — INVESTIGATE, сохранить до подтверждения. Не удалять исключение, если это возвращает нежелательный starter, logging binding, конфликт или уязвимость.

Решения: REMOVE (безопасно), KEEP (доказанная необходимость), REPLACE (штатный совместимый BOM), INVESTIGATE (блокер/нехватка данных). Удалять по группам, подтверждать effective POM и dependency tree по всем affected modules/profiles, запускать целевые тесты и сравнивать результаты SCA. Если проверка не прошла — отменить только собственное изменение конкретной группы, не сбрасывать пользовательский diff.

Опционально использовать уже установленный OpenRewrite `org.openrewrite.maven.RemoveRedundantDependencyVersions` только если discover подтверждает его наличие; отдельный dryRun и проверка diff. Не применять широкие настройки удаления несовпадающих версий. Рецепт не знает причины CVE override, не заменяет аудит properties/exclusions/BOM/plugin dependencies. Не активировать вместе со старым UpgradeSpringBoot_4_0. Если нет рецепта, ручное адресное удаление достаточно.

Успех: каждый оставшийся override обоснован; фактические версии совпадают с ожидаемыми; ранее устранённые CVE не вернулись по доступным данным. Если старая CVE неизвестна, доказательства недоступны или сканер не запустился — не утверждать безопасность и не считать этот пункт завершённым.
