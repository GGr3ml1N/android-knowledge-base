# Kotlin на JVM: стирание типов и видимость

## Platform declaration clash
Одноимённые расширения с дженерик-приёмниками (`List<A>.toModel()`, `List<B>.toModel()`) после стирания дают одну JVM-сигнатуру → compile error на Android/JVM. На Kotlin/Native (iOS) ошибки нет — баг прячется до Android-сборки.
Фиксы: `@JvmName("aToModel")` на каждое (доступен в commonMain) либо переименование функций по типам.

## internal выглядит public в байткоде
Kotlin-`internal` компилируется в public JVM-члены с манглированным именем (суффикс-хеш модуля, напр. `getUnit-mlR-ZEE`). Из Java видно, из Kotlin другого модуля — «cannot access: it is internal». IDE показывает declaration в библиотеке, но использовать нельзя: internal ограничен модулем compilation.
Пример: `QueryResult.Companion.Unit` в SQLDelight — internal; сконструировать свой нельзя (реализации sealed-интерфейса тоже internal).

## Companion-члены
Обращение через имя типа: `QueryResult.Unit` (нужен import типа). Видимость члена companion проверяется по Kotlin-метаданным, не по javap.

#done
