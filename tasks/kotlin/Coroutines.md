# Корутины — задачи для подготовки к собеседованию

## 🟢 Легкая 1. Задержка без блокировки

Напиши функцию, которая выводит в консоль «Привет» через 2 секунды после запуска, но **не блокирует** поток. Затем ответь на вопросы:
- В чём разница между `delay()` и `Thread.sleep()`?
	- delay приостанавливает функцию, Thread.sleep приостанавливает поток, на котором исполняется программу
- Что произойдёт, если внутри `launch` на `Dispatchers.Main` вызвать `Thread.sleep(2000)`?
	- Если в рамках Android, то Dispatcher.Main связан с main thread. Если вызвать `Thread.sleep(2000)`, то main thread уснет

```kotlin
fun main() = runBlocking {  
    val job = launch {  
        printMessageAfterTwoSecond()  
    }  
  
    job.join()  
}

suspend fun printMessageAfterTwoSecond() {  
    delay(2000L)  
    print("Hello world")  
}
```

<details>
<summary>Подсказка</summary>

`delay()` — suspend-функция, она приостанавливает корутину, а не поток. `Thread.sleep()` блокирует поток целиком: на Main-потоке это заморозит UI (ANR).

</details>

---

## 🟢 Легкая 2. launch vs async

Есть две suspend-функции, имитирующие сетевые запросы:

```kotlin
suspend fun getUser(): String {
    delay(1000)
    return "User"
}

suspend fun getOrders(): String {
    delay(1000)
    return "Orders"
}

fun main(): Unit = runBlocking {  
    val userAsync = async { getUser() }  
    val orderAsync = async { getOrders() }  
    val list = listOf(userAsync, orderAsync)  
    list.awaitAll().forEach { println(it) }  
}
```

Напиши код, который получает **оба результата параллельно** (суммарное время ~1 секунда, а не 2) и выводит их. Ответь:
- Чем `launch` отличается от `async`?
	- `launch` не возвращает результат (Job), async возвращает `Deferred<T>` на который можно вызывать await() и вытащить данные   
- Когда `async` всё-таки выполняется последовательно, а не параллельно?
	- Если последовательно сразу вызывать `await()` на `async {}`
	- Если `coroutineStart = CoroutineStart.LAZY`
	- Если диспатчер однопоточный

<details>
<summary>Подсказка</summary>

`async` возвращает `Deferred<T>`, у которого результат забирают через `await()`. Если вызвать `await()` сразу после первого `async`, второй запрос ещё не запустится — сначала создай оба `Deferred`, потом делай `await()`.

</details>

---

## 🟡 Средняя 1. Отмена предыдущего запроса (debounce вручную)

Пользователь печатает текст в поисковой строке, на каждый введённый символ вызывается `onQueryChanged(query: String)`. Напиши реализацию, которая:
- запускает поиск (`suspend fun search(query: String)`) с задержкой 300 мс после последнего ввода;
- при новом вводе **отменяет** предыдущий незавершённый поиск;
- не роняет приложение при отмене.

Ответь:
- Почему `CancellationException` нельзя глотать в `catch (e: Exception)`?
- Что такое кооперативная отмена и как проверить, что корутина отменена, внутри долгого цикла?

<details>
<summary>Подсказка</summary>

Храни `Job` текущего поиска, при новом запросе делай `job?.cancel()` и запускай новый. `ensureActive()` / `isActive` — для проверки отмены в циклах. `catch (e: Exception)` поймает и `CancellationException` — её нужно либо пробрасывать, либо ловить отдельно до общего `catch`.

</details>

---

## 🟡 Средняя 2. Ошибка в одной корутине не должна ронять другие

Экран загружает два блока данных параллельно: профиль и ленту новостей. Если загрузка профиля падает с ошибкой, лента всё равно должна загрузиться и отобразиться (и наоборот). Напиши код на `async` + `coroutineScope`/`supervisorScope` и объясни:
- Чем `supervisorScope` отличается от `coroutineScope` при обработке исключений?
- Почему исключение в `async`, о котором никто не вызвал `await()`, может «потеряться»?
- Где в иерархии Job'ов живёт `CoroutineExceptionHandler` и когда он работает?

<details>
<summary>Подсказка</summary>

В обычном `coroutineScope` падение дочерней корутины отменяет весь scope. `supervisorScope` изолирует ошибки детей — исключение нужно ловить внутри каждого `async` (например, `runCatching`) или при `await()`.

</details>

---

## 🔴 Тяжёлая 1. Race condition на счётчике

Код запускает 1000 корутин, каждая инкрементирует общий счётчик 1000 раз. Итоговое значение `counter` почти всегда меньше 1 000 000.

```kotlin
var counter = 0

suspend fun main() = coroutineScope {
    repeat(1000) {
        launch(Dispatchers.Default) {
            repeat(1000) { counter++ }
        }
    }
    println(counter) // почему не 1_000_000?
}
```

Задания:
- Объясни, почему теряются инкременты (что происходит на уровне потоков и операции `counter++`).
- Исправь код **тремя разными способами**: `Mutex`, `AtomicInteger`, ограничение на однопоточный диспетчер. Сравни их по производительности и области применения.

<details>
<summary>Подсказка</summary>

`counter++` — не атомарная операция: чтение → инкремент → запись, потоки переплетаются. `Mutex.withLock {}` — приостанавливает, не блокируя поток; `AtomicInteger.incrementAndGet()` — lock-free CAS; `newSingleThreadContext` / actor-паттерн — сериализация доступа.

</details>

---

## 🔴 Тяжёлая 2. Ограничение параллелизма (rate limiter)

Нужно выполнить 100 сетевых запросов, но сервер принимает **не более 5 одновременных** соединений. Результаты должны вернуться в виде `List<Result>` в том же порядке, что и входные данные.

Напиши функцию:

```kotlin
suspend fun <T, R> List<T>.mapConcurrent(
    concurrency: Int,
    transform: suspend (T) -> R
): List<R>
```

Ответь:
- Как реализовать лимит через `Semaphore`? Что будет, если забыть `release()` в `finally`?
- Как альтернативой можно решить задачу через `Channel` + фиксированное число воркеров (worker pool)?
- Почему нельзя просто нарезать список на чанки по 5 и выполнять чанки последовательно — в чём минус такого решения?

<details>
<summary>Подсказка</summary>

`Semaphore(concurrency)` + `withPermit { }` внутри `map { async { } }` — каждый элемент запускается сразу, но одновременно выполняется не больше `concurrency`. Чанкование даст «ступеньки»: чанк ждёт самый медленный запрос, а канал с воркерами и семафор подхватывают следующий элемент сразу после освобождения слота.

</details>
