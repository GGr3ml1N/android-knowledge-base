# kotlin.Result: семантика и границы

## nullable vs Result
- `null` — отсутствие данных, нормальный исход («не найдено»).
- `Result` — успех/провал операции (исключение, сбой, невалидный ввод).
Заворачивать отсутствие в failure — размывать семантику: каждый потребитель обрабатывает «ошибку», которой нет. Для чтений-отсутствий nullable/пустой список идиоматичнее; Result — для операций, которые реально могут упасть (запись в БД, парсинг, сеть). Осознанный выбор «absence = failure» допустим, но тогда различать NoSuchElementException и инфраструктурные сбои внутри failure.

## Границы обёртки
Оборачивать там, где ошибка становится ожидаемым исходом для следующего слоя (БД-граница), а не каждую функцию. Явные Result в сигнатурах по цепочке лучше, чем catch на вызове: забытая обёртка на call-site пропускает ошибку и роняет скоуп корутины.

## Отмена — не ошибка
`kotlin.runCatching` глотает CancellationException → отменённая корутина продолжает жить как «обработавшая ошибку», structured concurrency ломается. Свой хелпер обязан rethrow'ить отмену до общего catch:
```kotlin
suspend inline fun <R> runCatchingSuspend(crossinline block: suspend () -> R): Result<R> =
    try { Result.success(block()) }
    catch (e: CancellationException) { throw e }
    catch (e: Throwable) { Result.failure(e) }
```
suspend-inline + crossinline suspend-блок позволяет вызывать внутри suspend-функции (например QueryResult.await()).

## Flow<Result<T>>
Двойной канал ошибок: сам Flow падает исключением, Result внутри — ошибки-как-значения. Выбрать один: `.catch { emit(Result.failure(it)) }` в источнике → выше только fold, catch не нужен. `distinctUntilChanged` на Flow<Result> работает (Result сравнивается по значению).

## Потребление
`result.fold(onSuccess = ..., onFailure = ...)` или onSuccess/onFailure-цепочки. В MVI failure → Label/Message об ошибке, не throw в скоуп executor'а.

#done
