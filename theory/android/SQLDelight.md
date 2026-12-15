# SQLDelight: практика

## VIEW и кратность строк
JOIN-view (тренировка × упражнение × подход) денормализован: запрос по id тренировки возвращает N строк — по одной на комбинацию, плюс вырожденные строки с null от LEFT JOIN для пустых веток; 0 строк только если тренировки нет. Плоские строки сворачиваются маппером в иерархию (groupBy по id, mapNotNull по null-веткам); ORDER BY порядков нужен для стабильной группировки. Скалярную сущность без детей спрашивать у таблицы, не у view.

## execute* и QueryResult
- Мутаторы возвращают `QueryResult<Long>` (app.cash.sqldelight.db), не Unit: последним выражением лямбды он утекает в тип обёртки (Result<QueryResult<Long>>). Завершать блок явным Unit или `runCatchingSuspend<Unit> { ... }`.
- `QueryResult.await()` — public suspend; `Companion.Unit` — internal (см. [[JVM interop]]).
- `executeAsOne()` бросает на пустом результате; для «может не быть» — executeAsOneOrNull.

## Транзакции и last_insert_rowid
`last_insert_rowid()` connection-scoped: без транзакции на пуле соединений между insert и select может вклиниться чужая вставка. `transactionWithResult { insert(); getLastIdInserted().executeAsOne() }` держит одно соединение и атомарность (откат при сбое второго шага).

## Foreign keys
SQLite по умолчанию НЕ проверяет FK (PRAGMA foreign_keys=OFF на соединение). Включено ли у драйвера — зависит от платформы/конфигурации: без pragma вставка с несуществующим родителем проходит молча (сирота), с pragma — падает. Включать явно в обоих DriverFactory, иначе поведение платформ разъезжается.

## Ошибки
Любая операция (чтение тоже) может бросить SQLiteException: busy, IO, диск, повреждение, схема после миграции. Обёртка Result на DAO-границе + catch в Flow — см. [[Result]].

#done
