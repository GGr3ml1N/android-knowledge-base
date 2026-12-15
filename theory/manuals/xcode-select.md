# xcode-select и Kotlin/Native

`xcode-select` переключает активный набор инструментов разработчика для консольных команд (xcrun, clang, xcodebuild):
- `/Library/Developer/CommandLineTools` — урезанный набор, БЕЗ xcodebuild и iOS SDK;
- `/Applications/Xcode.app/Contents/Developer` — полный Xcode.

Kotlin/Native при **линковке** iOS-бинарников (включая тестовые, linkDebugTest*) вызывает xcodebuild → при активном CommandLineTools падает MissingXcodeException, хотя компиляция в klib проходит. Симптом: `./gradlew :shared:allTests` падает на link-тасках, ordinary compile зелёный.

Диагностика: `xcode-select -p`, `xcrun xcodebuild -version`.
Фикс: `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer` (нужен интерактивный терминал для пароля).

#done
