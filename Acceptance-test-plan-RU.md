# План приёмочных тестов

**Language / Тіл / Язык:** [English](Acceptance-test-plan) · Русский · [Қазақша](Acceptance-test-plan-KK)

---

§23 спецификации перечисляет 47 проверяемых приёмочных критериев. Эта страница — карта для контрибьюторов: какой критерий покрыт сегодня, где живёт тест и какой этап добавляет остальные.

> Статус на закрытие этапов 1–9 (объём MVP). Каждый MVP-критерий §23 закреплён автоматизированным тестом в таблицах ниже; оставшиеся открытые строки — пост-MVP по §24 или верификации только на устройстве, которые JVM-харнесс не может заменить.

## Покрытие сегодня

### Этап 1 — локальное ядро (T82–T85)

| §23 # | Критерий | Тест |
|---:|---|---|
| #1 | Приложение работает без сетевого подключения | `app/src/test/.../acceptance/T82` (no-network в этапе 1) |
| #4 | Все данные хранятся только на устройстве | `app/src/test/.../acceptance/T82` (тот же шлюз, что и #1) |
| #19 | База данных шифрована при хранении | `app/src/test/.../acceptance/T83` (шифрованная БД) |
| #20 | «Стереть все данные» надёжно очищает каждую поверхность хранения | `app/src/test/.../acceptance/T84` (wipe-all) |
| #21 | Закрытие ложной тревоги очищает активную кампанию | `app/src/test/.../acceptance/T85` (закрытие ложной тревоги) |

### Этап 2 — движок паттернов (T47–T51)

| §23 # | Критерий | Тест |
|---:|---|---|
| #12 | Системный паттерн из Приложения §A совпадает с примером последовательности и производит ожидаемое предупреждение | `app/src/test/.../acceptance/PatternMatchAcceptanceTest` |
| #14 | Отключённый паттерн не вносит вклад в скоринг | `app/src/test/.../acceptance/DisabledPatternAcceptanceTest` |
| #17 | Каждое предупреждение показывает ≥ 3 конкретные причины (или все доступные причины, если их меньше 3) | `app/src/test/.../acceptance/ExplainabilityAcceptanceTest` |
| §6.4 | Пакеты паттернов не могут содержать исполняемый код (отвержение на этапе парсинга) | `core/patterns/src/test/.../PatternSecurityTest` |
| (E2E) | End-to-end демо FAST_ATTACK триггерит ≥ 1 паттерн этапа 2 с объяснением | `app/src/test/.../acceptance/PatternEngineEndToEndTest` |

Существующие критерии этапа 1, которые работа этапа 2 укрепляет (без новых тестов, но с большим покрытием):

- **#6** — `RiskSession` из связанных событий. Матчер этапа 2 производит дополнительные связи, которые рассматривает коррелятор.
- **#10** — Пересчёт < 500 мс. Латентность сопоставления паттернов — часть этого бюджета; она измеряется в `PatternEngineEndToEndTest`.

### Этап 3 — автоматический наблюдатель звонков (T01–T52)

Тесты лежат в `:app/src/test/.../acceptance/` (приёмочные) и `:feature:calls/src/test/...` (юнит + границы).

| Критерий (§23 спецификации) | Тест |
|---|---|
| #22 — Нигде нет разрешения `RECORD_AUDIO` | `NoAudioPermissionTest` (мерженый манифест `:app`) + `ManifestPrivacyBoundaryTest` (фрагмент манифеста `:feature:calls`) |
| #25 — Автозахват звонков производит `CallEvent` с корректным номером / направлением / `durationSec` в течение 2 с после завершения звонка | `Acceptance25AutoCaptureTest` (`:app`) + `Acceptance25LatencyTest` (`:feature:calls`) — латентность обработки Robolectric значительно меньше 2-секундного бюджета спецификации; измерение на реальном устройстве — часть Этапа 9 |
| #26 — Мульти-SIM `simSlot` пробрасывается в сохранённый `CallEvent` на Android 12+ | `Acceptance26MultiSimTest` (`:app` и `:feature:calls`) |
| #27 — Отказ в разрешениях не валит приложение и переходит к ручному вводу | `Acceptance27DeniedPermissionsTest` (`:app`) + `Acceptance27DeniedFallbackTest` (`:feature:calls`) |
| #28 — Мерженый манифест не претендует на роли default-Phone / default-Call-Screening; нет `BIND_INCALL_SERVICE`, `BIND_SCREENING_SERVICE`, `CALL_PHONE`, `PROCESS_OUTGOING_CALLS` | `Acceptance28NoDefaultPhoneRoleTest` (`:app`) + `ManifestPrivacyBoundaryTest` (`:feature:calls`) |
| #45 — Кнопка «У меня был подозрительный звонок» доступна в один тап, когда автозахват отключён | Подключено в `:app` `StatusScreen` + `StatusViewModel.recordSuspiciousCallStub()`; полный UI-тест на доступность отложен до Этапа 8 |
| §17.0.3 — Постоянное уведомление foreground-сервиса («Слежу за признаками мошенничества — За 24 ч: N событий, M оповещений.») видно, пока работает наблюдатель | `PassiveTransparencyNotificationTest` (`:app`) + `CallObserverServiceTest` / `CallObserverLifecycleTest` (`:feature:calls`) |
| §20.1 — Записи журнала действий о выдаче/отказе в разрешениях и старте/остановке наблюдателя не содержат номеров телефонов, тел SMS или запрещённых ключей деталей | `Stage3ActionLogTest` (`:app`) + `CallObserverActionLogTest` (`:feature:calls`); инвариант запрещённых ключей сущности закрепляет это на этапе конструирования |
| §2.1 / §4.2.1 — Проекция `CallLog` ограничена ровно пятью столбцами; столбцы голосового содержимого запрещены | `CallLogColumnAllowlistTest` (`:feature:calls`) |
| §5.1 — Пути хешей автозахвата и ручного ввода производят байт-в-байт идентичный `PhoneHash` для одного и того же номера | `CallEntryDigestTest` (`:core:database`) |

Существующие критерии этапов 1 / 2, которые усиливает Этап 3:

- **#5** — захват подозрительных событий. Этап 1 покрывал только ручной ввод; Этап 3 добавляет авто-путь.
- **#10** — пересчёт риска по новому событию. Автозахваченный `CallEvent` запускает тот же путь пересчёта, что и Этап 1 (через существующий конвейер `StatusViewModel.refresh()`).

### Этап 4 — автоматический наблюдатель SMS (T01–T40)

Тесты лежат в `:app/src/test/.../acceptance/` (приёмочные) и `:feature:sms/src/test/...` (юнит + границы).

| Критерий (§23 спецификации) | Тест |
|---|---|
| #29 — Автозахват SMS производит корректный `SmsEvent` (хеш отправителя, извлечение тела ≤ 200 символов, simSlot, категория, попадания по ключевым словам) в течение 2 с с момента поступления | `Acceptance29AutoSmsCaptureTest` (`:app`) + `SmsBroadcastReceiverTest` / `AutoSmsCaptureTest` (`:feature:sms`) — латентность обработки Robolectric значительно меньше 2-секундного бюджета; реальное измерение — часть Этапа 9 |
| #30 — Сканирование content-provider только на переднем плане восстанавливает broadcast, пропущенный в app standby | `Acceptance30ColdLaunchSweepTest` (`:app`) + `Acceptance30SweepRecoveryTest` (`:feature:sms`) |
| #31 — Мульти-SIM `simSlot` пробрасывается в сохранённый `SmsEvent` на Android 12+ | `Acceptance31MultiSimSmsTest` (`:app` и `:feature:sms`) |
| #32 — Отказ в разрешениях SMS не валит приложение и переходит к ручной вставке | `Acceptance32DeniedSmsPermissionsTest` (`:app`) + `Acceptance32DeniedFallbackTest` (`:feature:sms`) |
| #33 — Мерженый манифест не претендует на роль default-SMS (`SMS_DELIVER_ACTION`); нет `RECEIVE_MMS`, `RECEIVE_WAP_PUSH`, `SEND_SMS`; нет ресивера с именем `*DeliverReceiver` | `Acceptance33NoDefaultSmsRoleTest` (`:app`) + `ManifestPrivacyBoundaryTest` (`:feature:sms`) |
| #34 — Нигде в кодовой базе нет записей в SMS-провайдер | `Acceptance34NoSmsProviderWriteTest` (`:app`, сканирование дерева исходников, отвергающее URI `content://sms/...` и поверхность вызовов `SmsManager.send*`) |
| #45 — Кнопка «У меня была подозрительная SMS» доступна в один тап, когда автозахват отключён | Подключено в `:app` `StatusScreen` + `StatusViewModel.recordSuspiciousSmsStub()`; полный Compose UI-sheet отложен до Этапа 8 |
| §17.0.3 — Тело постоянного уведомления прозрачности суммирует **звонки + SMS** через `PassiveCounters` | `Stage4NotificationBodyReflectsSmsTest` (`:app`) + `PassiveNotificationCopySumsCallsAndSmsTest` (`:feature:sms`) |
| §20.1 — Записи журнала действий о изменениях состояния sweep'а и выдаче/отказе SMS-разрешений не содержат отправителя, тела, телефона, URL, OTP или пользовательского текста | `Stage4ActionLogTest` (`:app`) + `SmsObserverActionLogTest` (`:feature:sms`) |
| §5.1 — Согласованность солёного хеша отправителя между ручной вставкой и автозахватом | `SmsEntryDigestTest` (`:core:database`) |
| §2.1 / §16.3 — Извлечение тела SMS молча обрезается до 200 символов открытого текста на авто-пути, а шифр ≤ 512 байт в покое | `SmsBodyExcerptBoundaryTest` (`:feature:sms`) |
| §2.1 / §4.2.2 — Проекция `Telephony.Sms.Inbox` ограничена ровно пятью столбцами | `SmsColumnAllowlistTest` (`:feature:sms`) |

Существующие критерии этапов 1–3, которые усиливает Этап 4:

- **#5** — захват подозрительных событий. Этап 3 добавил авто-путь звонков; Этап 4 добавляет авто-путь SMS.
- **#10** — пересчёт риска по новому событию. Автозахваченный `SmsEvent` идёт через тот же путь пересчёта `CorrelationOrchestrator`, что и звонки Этапа 3.

### Этап 5 — ручной ввод нового сайта (T01–T37)

Тесты лежат в `:app/src/test/.../acceptance/` (приёмочные) и `:feature:web/src/test/...` (юнит + границы). Тесты задач плана отсылают к критериям спецификации #5, #18, #24, #45 и §5.4 / §16.4 / §20.1 / §22 / §2.1 напрямую.

| Критерий (§23 спецификации) | Тест |
|---|---|
| #5 — Ручной ввод сайта сохраняет `domainHash` (солёный хеш, байт-в-байт идентичный с `ManualEntry.WebSubmitter`), `domainCanonical` (eTLD+1) и `webRiskScore` (рассчитанный оркестратором, а не заглушку 0) | `Acceptance5ManualWebCaptureTest` (`:app`) + `WebManualCaptureTest` (`:feature:web`) |
| #18 — Маркер пост-сайтового вопроса (`post_site_question=triggered`) срабатывает iff оценка ≥ HIGH_THRESHOLD (60); никогда на low / medium; также срабатывает на critical | `Acceptance18PostSiteQuestionGatingTest` (`:app`) + `PostSiteQuestionTriggerTest` (`:feature:web`) |
| #24 — Сохранённый `domainCanonical` не несёт ни `/`, ни `?`, ни `#`, ни `://`, ни `:`, ни `@`, ни пробельных символов на 6 враждебных входах (пути, query, fragment, порты, userinfo, смешанный регистр) | `Acceptance24NoFullUrlTest` (`:app`) + `DomainNormalizerBoundaryTest` (`:feature:web`) |
| #45 — Кнопка «У меня был подозрительный сайт» доходит до журнала действий за один тап с домашнего экрана | `Acceptance45ManualSiteButtonTest` (`:app`) |
| §5.4 — Обнаружение доменов-двойников Левенштейном ≤ 2 против встроенного в APK каталога казахстанских банков / госорганов / телекомов | `LookalikeDetectorTest` (`:feature:web`); инварианты seed-каталога в `LookalikeSeedCatalogTest` |
| §16.4 — Инвариант класса символов канонической формы на сохранённых строках с любого пути захвата | `WebEventCanonicalInvariantTest` (`:core:domain`) + фикстуры сквозного пути захвата в приёмочных тестах Этапа 5 |
| §20.1 — Журнал действий не несёт ни домен / seed / URL / введённый ввод; выживают только маркеры состояния (`marker`, `distance`, `outcome`) на каждой эмиссии веб-конвейера | `WebActionLogBoundaryTest` (`:feature:web`) + `Stage5ActionLogTest` (`:app`) |
| §20.1 — `LookalikeMatch.toString` намеренно опускает введённый ввод и совпавший seed; выживает только расстояние | `LookalikeMatchToStringTest` (`:feature:web`) |
| §22 Бюджет Этапа 5 — нормализатор + детектор + резолвер `:feature:web` — чистый Kotlin / без Android-зависимостей, поэтому детерминированные тесты с фикстурами выполняются на JVM-слое за миллисекунды | `DomainNormalizerTest`, `LookalikeDetectorTest`, `DomainStatusResolverTest` (`:feature:web`) |
| §2.1 скан исходников — нигде в `feature/web/src/main` или `app/src/main` нет ни `Intent.ACTION_VIEW`, ни `HttpURLConnection`, ни сырых `URL(`, ни `OkHttp` / `Retrofit` / `Volley`, ни `WebView` / `WebViewClient` / `loadUrl` / `loadData` | `Acceptance5NoUrlFetchTest` (`:app`) — скан дерева исходников, разрешающий совпадения только в комментариях, никогда в исполняемом коде |

Существующие критерии этапов 1–4, которые усиливает Этап 5:

- **#5** — захват подозрительных событий. Этап 5 добавляет путь ручного веба; `WebEvent` идёт через тот же путь пересчёта `CorrelationOrchestrator`, что и автозахваченные звонки и SMS.
- **#10** — пересчёт риска по новому событию. Захваченный вручную `WebEvent` запускает тот же путь пересчёта, что Этап 1 проложил.

### Этап 6 — синхронизация + подпись (T01–T57)

Тесты лежат в `:core:crypto/src/test/...` (Ed25519 + канонический JSON + читатель архива + верификатор), `:core:sync/src/test/...` (загрузчик, store, settings, оркестратор, локальный импортёр, граница) и `:app/src/test/.../acceptance/`.

| Критерий (§23 спецификации) | Тест |
|---|---|
| #1 — Приложение запускается и работает в авиарежиме; состояние синхронизации запечатано (`enabled=false / lastSyncAt=null / lastSyncResult=null` на свежем установке; переключение само по себе не запускает сетевой звонок) | `Acceptance1AirplaneModeUnchangedTest` (`:app`) |
| #4 — Нулевой исходящий трафик на дефолтной установке: `SyncOrchestrator.runOnce` возвращает `SyncOutcome.Disabled` *до* конструирования загрузчика, когда `SyncSettings.enabled = false` | `Acceptance4ZeroEgressDefaultTest` (`:app`, Robolectric — реальный `SyncOrchestrator` + throwing-downloader stub; настройки по умолчанию делают stub недосягаемым) |
| #20 — `Repositories.wipeAll(bundleStore = …)` очищает синхронизированный bundle store через `BundleStoreLike` shim в дополнение к storage-поверхностям Этапа 1 | `RepositoriesWipeAllBundleStoreTest` (`:core:database`) |
| §2.1 — `INTERNET` объявлен исключительно в манифесте `:core:sync`; ни одного литерала телеметрического SDK в production-исходниках | `Acceptance2NoTelemetrySdkTest` (`:app`, JVM scan + merged-manifest scan) |
| §7.4 — `BundleVerifier` прогоняет четыре проверки по порядку (подпись → SHA-256 каждого файла → поддерживаемая `schemaVersion` → `minAppVersion`) all-or-nothing | `BundleVerifierTest` (`:core:crypto`) — каждый режим сбоя даёт свой sealed-class вариант |
| §7.4 — Семантика N=1 rollback: активация нового пакета ротирует `current` → `previous`; staging-and-rename атомарна | `BundleStoreTest` (`:core:sync`) |
| §7.5 — `local` канал помечает импорты `channel=local` независимо от поля `source` манифеста; та же конвейер верификации для обоих каналов | `LocalBundleImporterTest` (`:core:sync`) |
| §20.1 — Sync action log несёт только step labels (`sync_completed`, `sync_failed`, `local_bundle_imported`) и allowlisted key/value пары; пин forbidden-key set (`url`, `domain`, `host`, `ip`, `exception`, `message`, `cause`, `stacktrace`, `code`, `body`) и rejects URL / host / port substrings | `SyncActionLogBoundaryTest` (`:core:sync`) |
| §7.5 — `SeedPatternLoader` оверлеит `filesDir/sync/current/patterns/*.json` поверх in-APK seed-каталога | `SeedPatternLoaderTest` (`:core:sync`) |

### Этап 7 — экспорт (T01–T40)

Тесты лежат в `:feature:export/src/test/...` и `:app/src/test/.../acceptance/`. Три §8.2 категории × четыре §8.5 формата × три §8.4 опции анонимизации.

| Критерий (§23 спецификации) | Тест |
|---|---|
| #1 — Экспорт работает в авиарежиме; путь предпросмотр→запись не требует сети | `Acceptance1ExportOfflineTest` (`:app`) |
| #15 — Байты, эмитированные writer'ом в SAF-документ, равны байтам, отрендеренным `ExportOrchestrator.preview(...)` — побайтовое SHA-256 равенство на каждой §8.2 категории × §8.5 формате × §8.4 анонимизации | `Acceptance15PreviewBytesEqualWrittenBytesTest` (`:app` — исчерпывающий 3 × 4 × 3 sweep) |
| #16 — Анонимизация удаляет целевые значения во всех четырёх форматах: `NumbersLast4` оставляет только последние четыре цифры, `DomainZoneOnly` — только eTLD-зону, `DatesDayOnly` округляет временные метки до локальной даты | `Acceptance16AnonymizationStripsTargetValuesTest` (`:app`) |
| #20 — `Repositories.wipeAll(...)` очищает строки `export_profile` | `Acceptance20ExportProfileWipedTest` (`:core:database`) |
| §2.1 — Ни один продакшен-манифест не объявляет `WRITE_EXTERNAL_STORAGE` или `MANAGE_EXTERNAL_STORAGE`; `:feature:export` — единственный потребитель `openOutputStream` | `Acceptance2NoExternalStorageTest` (`:app`, scan дерева исходников + мерженого манифеста; расширено в T55 Этапа 8) |
| §17.5 — `ExportSheet` блокирует кнопку «Save…», пока пользователь не прокрутил предпросмотр; SAF-запись не invokable до подтверждения предпросмотра | `ExportSheetGatingTest` (`:feature:export`) |
| §16.10 — Room-таблица `export_profile` сохраняет последние категорию + формат + опции анонимизации; переживает запуски; очищается на wipe | `ExportProfileRepositoryTest` (`:core:database`) |

### Этап 8 — UX и приёмка (T01–T60)

Тесты лежат в `:feature:settings/src/test/...` (чистая логика), `:app/src/test/.../acceptance/` (приёмка) и `:app/src/test/.../ui/` (форма Compose-tree). Двенадцать новых приёмочных тестов агрегируются в `Stage8AcceptanceSuite`.

| Критерий (§23 спецификации) | Тест |
|---|---|
| #2 — Нет регистрации на первом запуске: путь OnboardingRoute → HomeRoute не несёт account-промпта | `Acceptance2NoRegistrationOnFirstLaunchTest` (`:app`) |
| #14 — Отключение системного паттерна через экран Паттерны предотвращает его вклад в скоринг (повторно валидирует Этап 2 через production UI) | `Acceptance14DisablePatternUiTest` (`:app`) |
| #17 — Каждое предупреждение показывает ≥ 3 конкретных причины через UI-путь | `Acceptance17ExplainabilityRendersAtLeastThreeReasonsTest` (`:app`) |
| #18 — Post-call / post-SMS / post-site вопросы, без дубликата на кампанию | `Acceptance18PostCallSmsSiteQuestionsTest` (`:app`) |
| #20 — Действие «Удалить все данные» Privacy-экрана запускает `Repositories.wipeAll(bundleStore = …)` end-to-end через production UI | `Acceptance20DeleteAllViaPrivacyTest` (`:app`) |
| #42 — Нет вопроса ниже high: подаёт синтетическую кампанию на `RiskBand.MEDIUM` и утверждает `QuestionFatigueGate.nextPrompt(...) == null` | `Acceptance42NoQuestionBelowHighTest` (`:app`) |
| #43 — Не более трёх вопросов на кампанию за 24 ч | `Acceptance43AtMostThreeQuestionsPerCampaignTest` (`:app`) |
| #44 — Wizard gating при `advancedRulesEnabled = false` (default) | `Acceptance44WizardGatingTest` (`:app`) |
| #45 — Ручной ввод доступен в один тап из любой главной вкладки даже с отказанными разрешениями автозахвата | `Acceptance45ManualEntryReachableHomeTest` (`:app`) |
| §22 Stage 8 — Порядок онбординга — литеральная §22 последовательность с пропуском SDK-неприменимых шагов | `OnboardingSdkAwareSequenceTest` (`:app`) |
| §11.5 — Pause-before-action modal на critical: non-cancelable `AlertDialog` с двумя кнопками | `PauseBeforeActionAtCriticalTest` (`:app`) |
| §19A — Educational cards раз в 24 ч и шарттаулы по `UserSettings.educationalCardsEnabled` | `EducationalCardOncePer24hTest` (`:app`) |
| §2.1 — `:feature:settings` объявляет нулевые разрешения; нет inline английских литералов в продакшен-UI-исходниках | `Acceptance2NoExternalStorageTest` расширено в T55 Stage 8 + `Stage8NoInlineEnglishLiteralsTest` (`:app`) |
| §7 (Нет юридического вердикта) — UI-строки используют *«возможное мошенничество»* / *«может быть мошенничеством»*, никогда *«является мошенничеством»* / *«подтверждено»* / *«мошенник»* / *«преступник»* | `Stage8NoLegalVerdictTest` (`:app`) |

### Этап 9 — поверхность оповещений в реальном времени (T01–T57)

Тесты лежат в `:feature:alerts/src/test/...` (каналы, контент, builder'ы, activity, gates, cooldown'ы, dispatcher, pipeline, permission gates, onboarding helpers) и `:app/src/test/.../acceptance/` (проводка, латентность, §23 #35–#41). Этап 9 также поставляет `scripts/verify-alert-latency.ps1` для замера на устройстве.

| Критерий (§23 спецификации) | Тест |
|---|---|
| #35 — Critical-risk во время звонка → full-screen alert за 2 с | `AlertLatencyTest` (`:feature:alerts`, JVM-бюджет) + `Acceptance35CriticalDuringCallTest` (`:app`, полный конвейер) |
| #36 — Critical-risk на SMS arrival → full-screen alert за 3 с | `AlertLatencySmsTest` (`:feature:alerts`) + `Acceptance36CriticalOnSmsTest` (`:app`) |
| #37 — High-risk → full-screen-intent notification за 5 с | `Acceptance37HighRiskTest` (`:app`) |
| #38 — Low / medium → нет уведомления со звуком или вибрацией; только §17.0.3 ongoing-notification видимо | `AlertBandTest` (band routing) + `Acceptance38NoAlertBelowHighTest` (`:app`) |
| #39 — Overlay banner срабатывает только при permission granted ∧ band == critical ∧ relevant foreground app; permission denied → full-screen всё равно срабатывает, app не падает | `OverlayGateTest` (eight-row truth table) + `OverlayDeniedFullScreenStillFiresTest` + `Acceptance39OverlayGatingTest` (`:app`) |
| #40 — Громкий отказ: `POST_NOTIFICATIONS` denied → постоянный in-app красный banner + active monitoring disabled | `NotificationPermissionGateTest` + `Stage9LoudFailureBannerTest` + `Acceptance40LoudFailureTest` (`:app`) |
| #41 — Passive monitoring прозрачно: foreground-service ongoing-notification остаётся видимым с live event / alert counts | `Acceptance41PassiveTransparencyTest` (`:app`) |
| §4.4.4 — Cooldown: same campaign warned at most twice in 24 h | `CampaignCooldownTest` (`:feature:alerts`) |
| §17.0.1 — Privacy redaction: нет raw phone / domain / OTP / SMS body fragment в notification или activity content | `AlertContentTest` (`init`-time rejection) + `CriticalAlertActivityPrivacyTest` (Compose-tree assertion) |
| §2.1 — Манифест `:feature:alerts` объявляет ровно `USE_FULL_SCREEN_INTENT` + `SYSTEM_ALERT_WINDOW`; нет analytics SDK литералов; нет network-call литералов | `AlertsManifestBoundaryTest` + `Stage9PrivacyBoundarySourceScanTest` + `Stage9MergedManifestTest` (`:app`) |
| §22 Stage 8 — `:feature:alerts` поставляет `OnboardingPermissionSteps.nextRequiredStep(...)`, `AlertPermissionRequester.justifications`, `AlertPermissionResultLogger.log(...)` для онбординга Этапа 8 | `OnboardingPermissionStepsTest` + `AlertPermissionRequesterTest` + `AlertPermissionResultLoggerTest` |
| §4.4 — Capture-hook wiring: `AntiFraudApplication.onCreate` устанавливает `AlertPipeline.installInto(this)`, который зацепляет `captureHookFactory` companion'ы на `CallObserverService` и `SmsBroadcastReceiver` | `Stage9CaptureHookWiringTest` (`:app`) |

## Что ещё открыто

С закрытием этапов 1–9 MVP-сценарий §23 полностью закреплён автоматизированными тестами (см. таблицы по этапам выше). Оставшиеся открытые работы распадаются на три категории: **пост-MVP функции**, **проверки на устройстве**, которые JVM-харнесс не может заменить, и **непрерывные границы**, которые каждый будущий PR должен сохранять зелёными.

| Категория | Критерий (§23 спецификации) | Статус / появится с |
|---|---|---|
| **Пост-MVP функция** | #13 — пользовательский паттерн совпадает с примером | Отложено по §24 (мастер пользовательских паттернов); §23 #44 закрепляет gating мастера за `advancedRulesEnabled = false` (Этап 8 `Acceptance44WizardGatingTest`) |
| **Проверка на устройстве** | #10 — бюджет латентности пересчёта кампании на реальном устройстве | JVM-эквивалентные тайминги держатся через `AlertLatencyTest` / `AlertLatencySmsTest` + §11.4 scoring-слой; измерение на устройстве — `scripts/verify-alert-latency.ps1` (Этап 9) |
| **Проверка на устройстве** | Матрица OEM — поверхность оповещений срабатывает на Samsung / Xiaomi / stock Pixel | Этап 9 поставляет харнесс + минимальные строки Pixel / One UI / MIUI; расширение матрицы (Huawei без GMS, дополнительные OEM) — пост-MVP. См. [Поверхность оповещений в реальном времени](Real-time-alert-surface-RU) |
| **Проверка на устройстве** | Battery-saver / Doze не отключают молча сервис наблюдателя | Этап 3 объявляет `phoneCall` foreground-service type; онбординг Этапа 3 включает `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`. Реально-устройственное покрытие OEM kill behavior — ручная проверка через скрипт |
| **Непрерывная граница** | §2.1 — нет аналитических SDK литералов, нет запрещённых разрешений, нет полных URL, нет external storage, нет аудио, нет a11y, manifest scope на каждом модуле | Закреплено каждым коммитом `Acceptance2NoTelemetrySdkTest`, `Acceptance2NoExternalStorageTest`, `AlertsManifestBoundaryTest`, `Stage9MergedManifestTest` и manifest-boundary тестами в `:feature:calls` / `:feature:sms` / `:feature:web` / `:feature:alerts` / `:feature:settings`. См. [Границы приватности](Privacy-boundaries-RU) |
| **Непрерывная граница** | Приложение отвергает запросы разрешений вне Приложения C | Сканирование мерженого манифеста `:app` + per-module манифестов; новые разрешения требуют явного обновления Приложения C до попадания в `main` |
| **Непрерывная граница** | Все правила §2.1 покрыты автоматизированными тестами | У каждого правила приватности есть как минимум один pinning-тест (см. [Границы приватности](Privacy-boundaries-RU)). Новые правила должны появиться с соответствующим тестом в том же PR |
| **Только релиз** | Сборка воспроизводима из исходников | Release-gate проверка; не часть CI сегодня |

> Нумерация §23 во всей странице следует авторитетному упорядочиванию спецификации. Где более ранний черновик использовал приближённую нумерацию, таблицы по этапам выше теперь указывают на фактические имена классов тестов и пути модулей.

## Конвенции тестов

- **Приёмочные тесты живут в `:app`** под `app/src/test/kotlin/com/qalqan/antifraud/acceptance/`, чтобы они проходили полный путь данных.
- **`@RunWith(RobolectricTestRunner::class) + @Config(sdk = [34]) + org.junit.Test`** — JUnit 4 через JUnit Vintage engine, соответствует настройке convention-плагина.
- **`Repositories.inMemory(ctx, InMemoryCryptoBox())`** для сетапа. Никогда не инстанцировать `KeyStoreCryptoBox` в тестах.
- **`@After` вызывает `repos.close()`**, чтобы каждый тест владел собственным жизненным циклом БД.
- **Каждый критерий получает свой класс тестов**, названный по номеру §23 или сути критерия. Один концепт на тест.
- **Тесты границ приватности обязательны.** Новая функция, трогающая §2.1, должна появиться с тестом, доказывающим, что правило соблюдается. См. [Границы приватности](Privacy-boundaries-RU).

## Когда меняется эта страница

Обновляйте при закрытии каждого этапа: расширяйте соответствующую таблицу этапа новым именем класса теста + путём модуля. Отмечайте любые критерии, которые этап обнаружил невозможными к тестированию как написано (редко; документируйте отклонение здесь, не в спецификации). Этапы 1–9 теперь закрыты; новая приёмочная работа появляется как пост-MVP follow-up по корзинам выше.
