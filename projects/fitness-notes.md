# FitnessNotes — состояние проекта

Путь: `~/StudioProjects/fitness-notes`. Ветка: `ui/main-screen` (от `master`).
KMP-приложение для записи тренировок (тренировка → упражнения → подходы), Android + iOS, UI общий на Compose Multiplatform.

Стек: Kotlin 2.3, Compose Multiplatform 1.10, Decompose 3.5, MVIKotlin 4.3, Koin 4.2 (annotations + compiler plugin), SQLDelight 2.2, kotlinx-datetime.

Обновлено: 2026-12-11.

## Статус

Ветка функционально завершена: полный CRUD тренировок/упражнений/подходов за текущий день, удаление с подтверждением. Идёт UI-итерация по скриншотам. Много незакоммиченных изменений (коммит за пользователем; сообщение в `.commit/commit.md` устарело — перегенерировать перед коммитом). Тесты зелёные на всех таргетах (последний полный прогон 12-10).

## Реализовано (код)

- **БД**: Workout (id, name, start_timestamp) → WorkoutExercise → RepBlock; каскады, авто-order_index, VIEW workoutFullInfo; полный CRUD в .sq.
- **Data/Domain**: I*Dao + реализации в dao/impl, I*Repository + реализации, интеракторы (Workout/WorkoutExercise/RepBlock) вместо use cases (легаси удалены). Диспетчеры через Koin: SQL = IO.limitedParallelism(1) для всех операций с БД, IO, DEFAULT (@Named(DispatcherName.X)).
- **Стандарты кода**: именованные аргументы везде, где возможно (~80 вызовов; исключения — trailing-лямбды и вызовы функциональных типов); KDoc покрыт публичный API data/domain (@property для полей, override наследуют KDoc интерфейса). Правило про именованные аргументы в AGENTS.md.
- **Presentation**: единый State(currentDate, workoutList); bootstrapper + подписка на Flow БД; оптимистичные обновления имени/повторений с debounce 500 мс; reducer очищает список при пустой эмиссии.
- **Идентичность списков**: вложенные списки — Column + key(exercise.id)/key(repBlock.id), НЕ LazyColumn (вложенный вертикальный lazy внутри item внешнего падает на infinite constraints). remember внутри key — без ключей-значений; начальные значения полей из модели.
- **Удаление**: long press по карточке (combinedClickable) → ConfirmationDialog; диалог вынесен в переиспользуемый `presentation/components/ConfirmationDialog.kt` (stateless, видимость у вызывающей стороны). DeleteBlock (error-цвет) подключён через onDelete-колбэк из WorkoutExerciseItems.
- **UI-механика**: компактные кнопки добавления (TextButton + подпись «Упражнение»/«Подход»), стрелка раскрытия с поворотом animateFloatAsState, капитализация имён (KeyboardCapitalization.Sentences), имя упражнения создаётся пустым (плейсхолдер вместо литеры).

## UI-решения и артефакты (12-10–11)

- **Палитра**: Color.kt генерится M3-утилкой в зелёных тонах — руками НЕ редактировать (правило в памяти). Дизайн только на уровне компонентов.
- **Карточка**: surface + BorderStroke(1.dp, secondaryContainer), БЕЗ elevation — тёмные углы давала тень (spot+ambient складываются в углах), не связка background+border.
- **Ripple**: clip должен стоять ДО clickable в цепочке, иначе индикация вылезает за скруглённые углы; ripple родителя проступает сквозь прозрачные поля как затемнение (indication = null или сужение области клика). Порядок clickable/background влияет на видимость ripple (под непрозрачным фоном он скрыт).
- **Поля веса/повторов**: surface + border outlineVariant; decorationBox Box без размера = wrap content → textAlign Center не центрирует по пилюле (убрать decorationBox у числовых полей или Box.fillMaxSize).
- **Зазор между TextButton-рядами**: contentPadding + defaultMinSize не помогают — внутри M3 minimumInteractiveComponentSize резервирует 48.dp layout-места; фикс — Modifier.requiredHeight снаружи (у пользователя константа BUTTON_REQUIRED_HEIGHT = 40).
- **Блок упражнения**: зелёный tint (secondaryContainer/primaryContainer — пользователь тюнит), clip перед clickable.
- Пользовательские тюнинги: enabled = isExpanded у полей имён, цвета текстов onSecondaryContainer/onPrimaryContainer, обводки у AddNewBlock/DeleteBlock, отступы padding(start = 16.dp).

## Закрытые проблемы

- Пост-merge хвосты (дубли импортов, пакет TopBar, STABLE_TIME_ZONE в интеракторе, getWorkoutsByDate, регресс пустого списка) — исправлены пользователем, проверены.
- Тесты-«бомбы» DateUtilsTest → фиксированный Instant + явный UTC.
- xcode-select → Xcode.app, iOS-тесты линкуются.
- Позиционные remember в forEach → key()-идентичность.
- Диалог удаления вынесен в переиспользуемый компонент.

## Прочие замечания (открыто)

- Поле веса: onValueChange с интентом закомментирован — редактирование веса не реализовано (нужен UpdateRepBlockWeight в контракте/DAO/интеракторе).
- ~~Скрытие клавиатуры по тапу мимо полей~~ — закрыто 12-11: pointerInput + detectTapGestures(onTap = focusManager.clearFocus()) на Scaffold в MainScreen.
- MainStore — состояние-плейсхолдер Any(); lifecycle Store без essenty.
- ~~CURRENT_TIME_ZONE вычисляется один раз~~ — закрыто 12-11: CurrentTimeZone теперь getter, пересчитывается при каждом обращении.
- enabled = isExpanded у полей имён: редактирование только в раскрытом виде — следить за UX.

## Не реализовано

- Таб «Дневник», выбор даты в TopBar, экран истории.
- Редактирование веса, единицы («кг») и номера подходов в строке подхода.
- Тесты Store/Component.
- WAL-режим (отложено).

## Планы

<!-- Сюда дописывать планы на будущее -->

- Ближайшее: перегенерировать commit-message под текущий набор изменений и закоммитить; добить дизайн (типографика/отступы), клавиатуру, вес.
- Отложено: WAL (PRAGMA journal_mode=WAL, на iOS вручную в DriverFactory); раздельные диспетчеры чтения/записи при необходимости.
- Архитектурное решение: интеракторы — дефолт (по одному на агрегат); use case выносить только при появлении настоящей бизнес-логики. Упражнения/подходы — часть агрегата Workout.
- Переиспользуемые UI-компоненты складывать в presentation/components/ (ConfirmationDialog уже там).
