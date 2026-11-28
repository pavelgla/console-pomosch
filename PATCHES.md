# PATCHES.md — правки форка поверх апстрима RustDesk

Реестр по факту диффа, не по намерению. Заведён 16.08.2026 волной `w-full-debrand` — предыдущие
волны ребренда (T6–T71, начиная с 22.06.2026) в реестр задним числом не сведены, история по ним —
в `~/projects/helpdesk/_SUMMARY.md` и коммитах ветки `rebrand`.

## Волна `w-all-platforms` (16.10.2026) — rpm и подписанный macOS

Спека: `~/projects/helpdesk/docs/superpowers/specs/2026-10-16-all-platforms-design.md`.
План: `~/projects/helpdesk/plans/all-platforms.md`.
Приёмка: `~/projects/helpdesk/tests/t74-all-platforms.sh`.

- **rpm x86_64.** Новый `res/rpm-consolehelp.spec`: пакет `consolehelp`, Vendor `Console LLC`,
  пути как у deb (`/usr/share/consolehelp`, юнит в `/usr/lib/systemd/system`, оба `.desktop`,
  иконки), `AutoReqProv: no` (иначе rpmbuild впишет в Requires `.so` из бандла), `systemctl`
  в скриптлетах только при запущенном systemd, `%preun`/`%postun` различают удаление и
  обновление. Без `/etc/pam.d`, `startwm.sh`, `xorg.conf` (PAM-файл deb — debian-стек).
  Апстримовые `res/rpm*.spec` не тронуты и не вызываются (ссылаются на удалённые ребрендом
  `rustdesk.service`/`.desktop`). `flutter-build.yml`, джоб `build-rustdesk-linux`: на месте
  комментария «rpm/suse пакеты отключены» — `rpmbuild` для x86_64 и шаг «Publish rpm package»
  (`consolehelp-*-x86_64.rpm`).
- **macOS: подпись Developer ID и нотаризация.** Апстримовый шаг «Codesign app and create signed
  dmg» (`codesign --deep` без `--entitlements`) заменён на `res/macos/sign-notarize.sh`: подпись
  изнутри наружу с hardened runtime и `--timestamp`, приложение — с `Release.entitlements`,
  dmg, `rcodesign notary-submit --staple`. После него `res/macos/smoke.sh` на том же раннере:
  `stapler validate`, `spctl` ждёт `Notarized Developer ID`, клиент `--server` стартует и
  получает `keep_alive` от `rs.console10.ru`. Шаг «Rename rustdesk» убран (давал двойной
  суффикс архитектуры), dmg называется `consolehelp-<версия>-<arch>.dmg`.
  `Release.entitlements`: добавлены `cs.allow-unsigned-executable-memory` и
  `cs.disable-library-validation` (hardened runtime). Входы `flutter-build.yml`:
  `require-signing` (тег: без `MACOS_P12_BASE64` джоб падает первым шагом; сбой подписи
  краснит джоб) и `macos-only` (остальные джобы, кроме `generate-bridge`, пропускаются).
  `flutter-tag.yml` передаёт `require-signing: true`, nightly — нет (сбой нотаризации там
  `continue-on-error`). Новый `macos-dispatch.yml` — ручной прогон только macOS с артефактом.

## Волна `w-rustore` (02.10.2026) — Android-клиент в RuStore

Спека: `~/projects/helpdesk/docs/superpowers/specs/2026-10-01-rustore-android-design.md`.
План: `~/projects/helpdesk/plans/rustore-android.md`.
Приёмка: `~/projects/helpdesk/tests/t73-rustore.sh`.

- **applicationId.** `flutter/android/app/build.gradle`: `com.carriez.flutter_hbb` →
  `ru.console10.consolehelp` (тот же id, что bundle id на iOS и macOS). Kotlin-пакет
  `com.carriez.flutter_hbb` и `namespace` (он же атрибут `package` в `AndroidManifest.xml`, AGP 7.3.1)
  не тронуты: это внутреннее имя классов. **На будущее:** при переходе на AGP 8+ атрибут `package`
  в манифесте перестанет задавать namespace, понадобится явный
  `namespace "com.carriez.flutter_hbb"` в `android { }`. Побочный эффект для пользователей: новое
  приложение получает пустую приватную папку, у поставившего его вместо старого APK меняется ID
  устройства, постоянный пароль и настройки сбрасываются.
- **Экран согласия (только Android).** Новый `flutter/lib/mobile/pages/consent_page.dart`
  (`ConsentGate`: ссылки на `https://console10.ru/helpdesk/privacy` и `/oferta`, кнопка «Принимаю»)
  и подключение в `flutter/lib/main.dart` (`home:` на Android оборачивает `HomePage`). Флаг
  `consent-accepted` лежит в локальных опциях, на сервер не уходит. Хранилище передаётся в
  `ConsentGate` снаружи, чтобы виджет не тянул FFI-мост. Тест: `flutter/test/consent_gate_test.dart`.
  Причина: RuStore отклонил Переклик 11.09 за отсутствие политики и условий на старте.
- **Адрес политики в «О программе».** `flutter/lib/mobile/pages/settings_page.dart`:
  `helpdesk.console10.ru/privacy` → `console10.ru/helpdesk/privacy` (тот же адрес, что в карточке).
  Десктопные `install_page.dart` и `desktop_setting_page.dart` не тронуты (волна только про Android).
- **Имя службы Accessibility.** `src/lang/ru.rs` и `src/lang/en.rs`, `android_input_permission_tip2`:
  «Консоль Помощь Input» → «Консоль Помощь — ввод», как метка службы в `AndroidManifest.xml`.
- **Подпись в CI.** `.github/workflows/flutter-build.yml`, обе Android-джобы
  (`build-rustdesk-android`, `build-rustdesk-android-universal`): первым шагом «Проверить секреты
  подписи Android» (при `UPLOAD_ARTIFACT == 'true'`) — нет любого из `ANDROID_SIGNING_KEY`,
  `ANDROID_ALIAS`, `ANDROID_KEY_STORE_PASSWORD`, `ANDROID_KEY_PASSWORD`, джоба падает. Шаги
  «Publish unsigned apk package» удалены из обеих джоб: Gradle подписывает debug-ключом
  (`sed ... signingConfigs.debug` оставлен как есть), и без переподписи `sign-android-release`
  такой файл уходил в релиз. Без `upload-artifact` (CI-прогоны, nightly) поведение прежнее.
  Имя артефакта универсальной джобы: `rustdesk-${VERSION}-${{ matrix.job.arch }}.apk` (матрицы в
  джобе нет, выходило `rustdesk-1.4.8-.apk`) → `rustdesk-${VERSION}-universal${suffix}.apk`.

## Волна `debrand-full` (16.08.2026) — полная зачистка видимых следов RustDesk

Спека: `~/projects/helpdesk/docs/superpowers/specs/2026-08-16-full-debrand.md`.
План: `~/projects/helpdesk/plans/full-debrand.md`.
Приёмка: `~/projects/helpdesk/tests/t71-debrand.sh` (79 ассертов, все группы ниже).

- **Группа A — Windows exe-метаданные.** `libs/portable/Cargo.toml` (name/description/winres),
  `flutter/windows/runner/Runner.rc` (InternalName/OriginalFilename), `src/platform/windows.rs`
  (заголовок окна вывода — заменён литерал на `crate::get_app_name()`), синхронное
  переименование `RuntimeBroker_rustdesk.exe` → `RuntimeBroker_consolehelp.exe` в
  `libs/portable/src/main.rs`, `res/msi/Package/Components/RustDesk.wxs`,
  `res/msi/CustomActions/CustomActions.cpp`. Побочно задета переименованием crate `name`:
  `Cargo.lock`, `libs/portable/Cargo.lock`, `build.py`, `.github/workflows/flutter-build.yml`
  (имя промежуточного артефакта сборки) — механические правки вслед за rename, не отдельный патч.
- **Группа B — CI.** `.github/workflows/flutter-build.yml`: `build-for-windows-sciter` переведён
  из закомментированного `# if: false` в активный `if: false` — публиковал
  `rustdesk-*-x86-sciter.exe` в релиз, апстримовый sciter-UI (`src/ui/index.tis`) ребрендингу не
  поддаётся. `.github/workflows/fdroid.yml`: job `update-fdroid-version-file` — `if: false`, мы
  не публикуемся в F-Droid.
- **Группа C — Linux.** `flutter/linux/my_application.cc` (GTK-заголовок окна и имя иконки в
  теме — литерал `rustdesk` → `consolehelp`), `res/consolehelp-link.desktop` (Name, TryExec,
  MimeType, StartupWMClass), `res/consolehelp.desktop` (StartupWMClass).
- **Группа D — macOS.** `flutter/macos/Runner/Configs/AppInfo.xcconfig` (PRODUCT_NAME,
  PRODUCT_COPYRIGHT), `flutter/macos/Runner.xcodeproj/project.pbxproj` (три вхождения
  `PRODUCT_BUNDLE_IDENTIFIER` → `ru.console10.consolehelp`, тот же id, что у iOS-сборки),
  `flutter/macos/Runner/Info.plist` (URL-схема → `consolehelp`), `Cargo.toml`
  (`[package.metadata.bundle] identifier`), `build.py`/`flutter-build.yml` (DMG: имя `.app`,
  иконка, volname — синхронно с PRODUCT_NAME). macOS ещё не раздаётся с лендинга (готовится),
  правка сделана заранее, чтобы не разъезжаться с уже отребренженным iOS.
- **Группа E — iOS.** `flutter/ios/Runner/Info.plist`: URL-схема `com.carriez.rustdesk`/
  `rustdesk` → `consolehelp` (согласована с macOS/Linux). **Уже в TestFlight** — требует новой
  сборки и заливки после мержа этой волны, приёмка на устройстве — отдельным циклом.
- **Группа F — Android.** `flutter/android/app/src/main/res/values/strings.xml` (app_name,
  accessibility_service_description — реально видна в Настройки → Спец. возможности), новый
  `values-ru/strings.xml` (RU-перевода этой строки не было вовсе), `AndroidManifest.xml`
  (`android:scheme` → `consolehelp`).
- **Группа G — локализация.** `src/lang/en.rs` и 47 из 51 файлов `src/lang/*.rs` — добавлены
  явные переводы трёх ключей (`About RustDesk`, `Show RustDesk`, `Keep RustDesk background
  service`), у которых раньше не было записи и рантайм (`src/lang.rs::translate_locale`)
  подставлял `get_app_name()` как фолбэк — не утечка бренда, но разнобой (латиница вместо
  согласованного текста). `ru.rs` не трогался (полон с T71), `template.rs` не трогался (штатные
  пустые заглушки для переводчиков).

## Сознательно НЕ патчено (известные ограничения, зафиксированы решением Павла 16.08)

- **Принтер-драйвер** (`res/msi/CustomActions/RemotePrinter.cpp`,
  `res/msi/preprocess.py::replace_app_name_in_custom_actions`) — апстрим принудительно откатывает
  имя драйвера на «RustDesk v4 Printer Driver» / `RustDeskPrinterDriver.inf`. Переименование
  требует новой подписи Microsoft WHQL для .inf/каталога — вне объёма ребренда. Виден в
  «Принтеры и сканеры» Windows только тем, кто туда целенаправленно зашёл.
- **`RustDeskTempTopMostWindow.exe`** (`.github/workflows/third-party-RustDeskTempTopMostWindow.yml`)
  — собирается из внешнего репозитория `rustdesk-org/RustDeskTempTopMostWindow` на пине коммита.
  Переименование потребовало бы форка ещё одного апстримового репозитория ради имени процесса,
  видимого только при целенаправленном поиске в Диспетчере задач в момент активной сессии.
- **Прямое подключение по IP не шифруется** (режим 2, редакция «Контур») — решение волны
  «Редакции» 08.08.2026, не относится к этой волне, упоминается для полноты картины ограничений
  форка. Подробности — `deploy/contour/RUNBOOK.md` в `~/projects/helpdesk`.
- **Функциональные ссылки на `rustdesk.com/docs/...`** в подсказках о правах доступа
  (X11/Wayland/macOS) — не бренд-метка, а рабочая документация, аналога которой у нас нет.

## Волна `w-appstore-ios` (19.08.2026) — манифест приватности iOS

Спека: `~/projects/helpdesk/docs/superpowers/specs/2026-08-19-appstore-ios-design.md`.
План: `~/projects/helpdesk/plans/appstore-ios.md`, Task 4.
Приёмка: `~/projects/helpdesk/tests/t72-appstore.sh`.

- **Новый `flutter/ios/Runner/PrivacyInfo.xcprivacy`.** Проверен код iOS-реализаций пяти плагинов,
  закреплённых в `flutter/pubspec.lock` на дату волны: `path_provider_foundation 2.4.1`,
  `package_info_plus 4.2.0`, `device_info_plus 9.1.2`, `sqflite 2.2.0`, `file_picker 5.5.0`.
  Из четырёх категорий required-reason API (`UserDefaults`, `FileTimestamp`, `DiskSpace`,
  `SystemBootTime`) в исходниках этих версий нашлось обращение только к одной: `file_picker`
  (`ios/Classes/FileUtils.m:92`) вызывает `[[NSFileManager defaultManager]
  attributesOfItemAtPath:path error:nil]` — это сигнатура из официального списка File Timestamp
  API. Причина — `C617.1` (метаданные файлов внутри контейнера приложения: `file_picker` читает
  атрибуты уже выбранных пользователем файлов из своей временной директории).
  `NSUserDefaults`, `statfs`/`getattrlist`/`volumeAvailableCapacity` (DiskSpace) и
  `systemUptime`/`mach_absolute_time` (SystemBootTime) в исходниках всех пяти плагинов не
  встретились — эти три категории в манифест не включены. `path_provider_foundation 2.4.1` несёт
  собственный `PrivacyInfo.xcprivacy` с пустым `NSPrivacyAccessedAPITypes` — сверка подтверждает
  вывод независимо. `NSPrivacyCollectedDataTypes` оставлен пустым: ни один из проверенных
  плагинов сам не передаёт данные за пределы устройства. Шаблон из `~/projects/conv42` (три
  категории: `UserDefaults`+`FileTimestamp`+`DiskSpace`) не подошёл — там иной набор пакетов
  (включая `shared_preferences`, которого в этом форке нет) и более новые версии
  `package_info_plus`/`device_info_plus`.
- **`flutter/ios/Runner.xcodeproj/project.pbxproj`.** Файл добавлен в таргет `Runner`: запись в
  `PBXFileReference` (`8D2520E5B200F258E5B7BE57`), в `PBXBuildFile` (`3AB5E0DCBB1D5B8D14BD0825`,
  `in Resources`), в группу `Runner` (`PBXGroup`) и в `PBXResourcesBuildPhase` таргета `Runner`.
  `plutil -lint` недоступен на Linux (нет macOS-инструментов); проверена балансировка скобок
  файла и однократное появление обеих новых записей в ожидаемых секциях — строгий линт переносится
  на CI-прогон сборки (`ios-build.yml`).

## w-help10 Ф2 (29.11.2026) — клиент Help10 1.4.8-15

Спека `~/projects/helpdesk/docs/superpowers/specs/2026-11-19-help10-design.md` (§Ф2 и «Дополнение 29.11.2026»),
тест `~/projects/helpdesk/tests/t77-help10-client.sh`. Внутренний `APP_NAME` = `ConsoleHelp` не тронут.

- **Адреса** (`libs/hbb_common` коммит `035331c`, `src/config.rs`): `RENDEZVOUS_SERVERS = ["rs.help10.ru"]`,
  `API_SERVER = "https://api.help10.ru"`, `RS_PUB_KEY` прежний.
- **Отображаемое имя.** `src/common.rs`: `DISPLAY_NAME = "Help10"`, `get_display_name()`. `src/lang.rs` подставляет
  его вместо `get_app_name()`. `src/tray.rs` (подсказка трея) и `src/platform/delegate.rs` («Quit …») тоже переведены на него.
  `src/lang/*.rs` (50 файлов, 189 строк): «Консоль Помощь» и «ConsoleHelp» → «Help10».
- **Flutter.** `common.dart`: `kAppDisplayName = 'Help10'`. На него переведены заголовки дочерних окон в `getWindowName()`
  (главное окно ОС осталось `APP_NAME`, по нему `FindWindowW`), `main.dart` (заголовок MaterialApp),
  `home_page.dart`, `tabbar_widget.dart`, `update_progress.dart`, «новая версия» в `desktop_home_page.dart` и подпись
  в `common.dart`. Ссылки `helpdesk.console10.ru` и `console10.ru/helpdesk/*` → `help10.ru` в `connection_page`
  (desktop/mobile), `desktop_setting_page`, `install_page`, `settings_page`, `consent_page` и `test/consent_gate_test.dart`.
  Имя принтера (`appName`) не менялось.
- **Android.** `AndroidManifest.xml`: label «Help10» и «Help10 — ввод». `strings.xml`: `app_name` и описание службы
  доступности. `MainService.kt`: заголовок уведомления и имя канала (id канала `RustDesk` прежний).
  `BootReceiver.kt`: тост. `pubspec.yaml`: `1.4.8+67` (versionCode 66 → 67), description.
- **iOS / macOS.** `ios/Runner/Info.plist`: `CFBundleDisplayName` и `CFBundleName` = Help10. `macos/Runner/Info.plist`:
  добавлен `CFBundleDisplayName` = Help10, `CFBundleName` остался `$(PRODUCT_NAME)` = ConsoleHelp. `build.py`: volname
  dmg «Help10 Installer», deb `Homepage: https://help10.ru`.
- **Windows.** `Runner.rc`: ProductName и FileDescription. `res/msi/preprocess.py`: новый параметр `--display-name`
  (ARP DisplayName, Description, лицензия, строки wxl). `--app-name` по-прежнему задаёт exe, службу, папку и UpgradeCode;
  `replace_app_name_in_custom_actions` идёт от него же. ARP-ссылки → help10.ru. `flutter-build.yml` передаёт
  `--display-name "Help10"`. `Package.ru-ru.wxl` и `License.rtf`: имя и сайт.
- **Linux.** `res/consolehelp*.desktop` и `consolehelp.service` (Name/Description), `rpm-consolehelp.spec` (Summary, URL,
  описание), `libs/portable/Cargo.toml`.
- `res/macos/smoke.sh`: `HOST=rs.help10.ru`.
- **Известные ограничения:** заголовок главного окна в панели задач, `/Applications/ConsoleHelp.app` и заголовки
  диалогов MSI (`Package Name`) остаются ConsoleHelp.
