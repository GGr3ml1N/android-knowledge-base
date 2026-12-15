# FitnessNotes — состояние проекта

Путь: `~/StudioProjects/fitness-notes`. Ветка: `ui/main-screen` (от `master`).
KMP-приложение для записи тренировок (тренировка → упражнения → подходы), Android + iOS, UI общий на Compose Multiplatform.

Стек: Kotlin 2.3, Compose Multiplatform 1.10, Decompose 3.5, MVIKotlin 4.3, Koin 4.2 (annotations + compiler plugin), SQLDelight 2.2, kotlinx-datetime.

Обновлено: 2026-12-16.

## Статус

Закоммичено: ff85a83 (тренировочный flow + документация), d934c16 (пост-merge чистка + KDoc), 87bb607 (удаление с подтверждением + UI-полировка), e0884ab (батч строковых моделей и CRUD-правил подходов). Незакоммичен батч Result-контрактов (чтения и записи) — сообщение в `.commit/commit.md` устарело, перегенерировать перед коммитом; коммит за пользователем. Тесты зелёные на всех таргетах 12-15 (кейсы updateRepBlockWeight и toWorkout failure), `:androidapp:assembleDebug` зелёный.

## Реализовано (код)

- **БД**: Workout (id, name, start_timestamp) → WorkoutExercise → RepBlock; каскады, авто-order_index, VIEW workoutFullInfo; полный CRUD в .sq, включая updateRepBlockWeight, getRepBlockById/getRepBlockCount, getLastIdInserted.
- **Data/Domain**: I*Dao + реализации в dao/impl, I*Repository + реализации, интеракторы вместо use cases. Диспетчеры через Koin: SQL = IO.limitedParallelism(1), IO, DEFAULT. Database обёртки transaction/transactionWithResult. insertWorkoutExercise возвращает id; удаление последнего подхода удаляет упражнение в одной транзакции.
- **Presentation-модели**: WorkoutModel/WorkoutExerciseModel/RepBlockModel в presentation/training/model — reps/weight сырыми строками, isRepsValid/isWeightValid вычисляются через toLongOrNull/toDoubleOrNull; @Immutable переехал сюда из domain-моделей.
- **Store**: сообщения несут сырые строки; executor парсит и пишет в БД только при успешном парсинге (невалидное не персистится); оптимистичный dispatch + debounce 500 мс; reducer сливает эмиссии БД через mergeWorkouts (сырая строка сохраняется, если её парс равен пришедшему); AddWorkoutExercise создаёт первый подход; сбор состояния lifecycle-aware. Presentation перестроен: trainings + diary (модели в diary/model, общие для обоих сторов).
- **Result-контракты (вариант A, «за явность»)**: все чтения DAO — Flow<Result<...>> с .catch { emit(Result.failure(it)) }; все записи (insert/update/delete трёх сущностей) обёрнуты runCatchingSuspend на DAO-границе, возвращают Result<Unit>/Result<Long> по цепочке DAO → репозиторий → интерактор; executor'ы делают fold и публикуют Label.WriteError/WorkoutsLoadError вместо смерти скоупа. runCatchingSuspend — suspend-inline с rethrow CancellationException; явный тип-параметр runCatchingSuspend<Unit> вместо хвостового Unit (стиль пользователя).
- **UI полей**: полностью управляемые строками модели; isError красит border цветом error; RepInputField/OutlinedNumberField вынесены; подсказки и подписи («Масса», «Повтор») в ресурсах; cursorBrush задан.
- **Удаление**: long press по карточке и кнопка → ConfirmationDialog (переиспользуемый, presentation/components/); удаление упражнения тоже через диалог; разделители между подходами; кнопки добавления/удаления в одном ряду.
- **Стандарты кода**: именованные аргументы везде, где возможно; KDoc публичного API data/domain; правило в AGENTS.md.
- **Идентичность списков**: Column + key(id), не вложенный LazyColumn; remember внутри key без ключей-значений.

## UI-решения и артефакты (12-10–15)

- **Палитра**: Color.kt генерится M3-утилкой в зелёных тонах — руками НЕ редактировать. Дизайн только на уровне компонентов.
- **Карточка**: surface + BorderStroke(secondaryContainer), БЕЗ elevation — тёмные углы давала тень, не связка background+border.
- **Ripple**: clip ДО clickable; ripple родителя проступает сквозь прозрачные поля; под непрозрачным фоном скрыт.
- **Зазор TextButton-рядов**: внутренний M3 minimumInteractiveComponentSize резервирует 48.dp; фикс — requiredHeight снаружи (BUTTON_REQUIRED_HEIGHT = 40).
- **Modifier-цепочка**: параметр modifier первым (внешние инструкции снаружи), внутренние отступы после background/clip; .then(modifier) в конце — ошибка.
- **Поля ввода и нормализация**: value прямо из нормализованной модели ломает ввод (съеденная точка, откат пустого, прыжок курсора, NumberFormatException на промежуточных строках). Решение — сырые строки в presentation-моделях + производный isError; labels только для одноразовых событий, не для персистентной подсветки.
- **Receiver-shadowing в reducer**: лямбда с receiver'ом затеняет msg.* голоым именем — copy(weight = weight) был silent no-op (задержка ввода веса); всегда квалифицировать msg.*.
- **Эмиссии БД**: distinctUntilChanged гасит повторные записи того же значения; гибрид «сырое UI + форс-0 в БД» давал асимметрию стирания; принята семантика skip-write при невалидном вводе.
- **JVM erasure**: одноимённые расширения List<X>.toModel() clashed на Android (на iOS молчит) — переименованы по типам.

## Закрытые проблемы

- Пост-merge хвосты, тесты-«бомбы» DateUtilsTest, xcode-select, позиционные remember, диалог в переиспользуемый компонент.
- Скрытие клавиатуры по тапу мимо полей (12-11), CurrentTimeZone getter (12-11).
- No-op reducer веса (receiver-shadowing) — 12-14.
- Снап сырого ввода нормализованной эмиссией БД — mergeWorkouts (12-14).
- Асимметрия стирания поля — семантика skip-write (12-15).
- JVM clash toModel — переименование (12-14).
- Устаревшие моки после смены контрактов DAO + отсутствующий кейс updateRepBlockWeight — 12-15, тесты зелёные.
- Смерть скоупа Store от необёрнутых записей — 12-15: Result на всех записях (вариант A), fold в executor'ах.
- QueryResult.Unit — internal в SQLDelight (манглированный getter в байткоде), из модуля недоступен; вместо него явный тип-параметр runCatchingSuspend<Unit> или хвостовое Unit.

## Прочие замечания (открыто)

- MainStore — состояние-плейсхолдер Any(); lifecycle Store без essenty.
- enabled = isExpanded у полей имён: редактирование только в раскрытом виде — следить за UX.
- contentDescription = null у интерактивных иконок (стрелка, удаление, FAB) — недоступно для TalkBack.
- TrainingListScreen: fabVisibility от непустоты списка — пустышка; задумка прятать при скролле не реализована.
- IconButton удаления подхода: weight + фиксированный size конфликтуют; touch-target 28.dp < 48.
- currentDay в MainScreen не обновляется после полуночи; preview arrayListOf()/лишний @FlowPreview; гуляющий ритм отступов.
- Проверить, убран ли отладочный LaunchedEffect(debug) в TrainingScreen после перехода на lifecycle-aware сбор.

## Не реализовано

- Таб «Дневник», выбор даты в TopBar, экран истории.
- Единицы («кг») и номера подходов в строке подхода.
- Тесты Store/Component.
- WAL-режим (отложено).

## Планы

<!-- Сюда дописывать планы на будущее -->

- Ближайшее: перегенерировать commit-message и закоммитить батч Result-контрактов.
- Подписка на labels в экранах: пробросить val labels: Flow<Label> в DiaryComponent/TrainingsComponent (store.labels); в экране LaunchedEffect(component) { component.labels.collect { when (label) { WriteError/WorkoutsLoadError → snackbarHostState.showSnackbar(...) } } } + SnackbarHost в Scaffold. Навигационные labels — при необходимости в скоупе компонента (образец: MainComponentImpl).
- Пройти остаток UI-ревью — fabVisibility от скролла, contentDescription, touch-target удаления, мелочи (отступы/типографика, единицы и номера подходов).
- Отложено: WAL (PRAGMA journal_mode=WAL, на iOS вручную в DriverFactory); раздельные диспетчеры чтения/записи при необходимости.
- Архитектурное решение: интеракторы — дефолт (по одному на агрегат); use case выносить только при появлении настоящей бизнес-логики. Упражнения/подходы — часть агрегата Workout.
- Переиспользуемые UI-компоненты складывать в presentation/components/ (ConfirmationDialog уже там).
- При смене контракта DAO/репозитория — сразу обновлять моки и добавлять тест-кейс на новый метод.
