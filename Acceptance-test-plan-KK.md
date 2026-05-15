# Қабылдау тестілерінің жоспары

**Language / Тіл / Язык:** [English](Acceptance-test-plan) · [Русский](Acceptance-test-plan-RU) · Қазақша

---

Спецификацияның §23-і 47 тексерілетін қабылдау критерийін тізімдейді. Бұл бет — контрибьюторларға арналған карта: бүгін қай критерий қамтылған, тест қайда тұрады және қай кезең қалғанын қосады.

> 1–9 кезеңдер жабылуы бойынша статус (MVP көлемі). §23-тің әр MVP-критерийі төмендегі кестелерде автоматтандырылған тестпен бекітілген; қалған ашық жолдар — §24 бойынша пост-MVP немесе JVM-харнесс алмастыра алмайтын тек құрылғыда тексерулер.

## Бүгінгі қамту

### 1-кезең — жергілікті ядро (T82–T85)

| §23 # | Критерий | Тест |
|---:|---|---|
| #1 | Қосымша желілік қосылымсыз жұмыс істейді | `app/src/test/.../acceptance/T82` (1-кезеңде no-network) |
| #4 | Барлық деректер тек құрылғыда сақталады | `app/src/test/.../acceptance/T82` (#1-мен бірдей қақпа) |
| #19 | Дерекқор сақталу кезінде шифрленген | `app/src/test/.../acceptance/T83` (шифрленген ДҚ) |
| #20 | «Барлық деректерді өшіру» әрбір сақтау бетін сенімді тазалайды | `app/src/test/.../acceptance/T84` (wipe-all) |
| #21 | Жалған дабылды жабу белсенді науқанды тазалайды | `app/src/test/.../acceptance/T85` (жалған дабылды жабу) |

### 2-кезең — паттерн қозғалтқышы (T47–T51)

| §23 # | Критерий | Тест |
|---:|---|---|
| #12 | §A қосымшасынан жүйелік паттерн мысал тізбегімен сәйкес келіп, күтілетін ескерту шығарады | `app/src/test/.../acceptance/PatternMatchAcceptanceTest` |
| #14 | Өшірілген паттерн скорингке үлес қоспайды | `app/src/test/.../acceptance/DisabledPatternAcceptanceTest` |
| #17 | Әрбір ескерту ≥ 3 нақты себепті көрсетеді (немесе 3-тен кем болса барлық қолжетімді себептерді) | `app/src/test/.../acceptance/ExplainabilityAcceptanceTest` |
| §6.4 | Паттерн пакеттері орындалатын кодты қамти алмайды (парсинг кезінде қабылданбау) | `core/patterns/src/test/.../PatternSecurityTest` |
| (E2E) | End-to-end FAST_ATTACK демосы түсіндірмемен ≥ 1 2-кезең паттернін іске қосады | `app/src/test/.../acceptance/PatternEngineEndToEndTest` |

2-кезең жұмысы күшейтетін бар 1-кезең критерийлері (жаңа тест жоқ, бірақ көбірек қамту):

- **#6** — Байланысты оқиғалардан `RiskSession`. 2-кезең матчері коррелятор қарастыратын қосымша байланыстарды өндіреді.
- **#10** — Қайта есептеу < 500 мс. Паттернді сәйкестендіру кідірісі — осы бюджеттің бөлігі; ол `PatternEngineEndToEndTest`-те өлшенеді.

### 3-кезең — автоматты қоңырау бақылаушысы (T01–T52)

Тесттер `:app/src/test/.../acceptance/` (қабылдау) және `:feature:calls/src/test/...` (юнит + шекаралар) ішінде орналасқан.

| Критерий (§23 спецификациясы) | Тест |
|---|---|
| #22 — Ешбір жерде `RECORD_AUDIO` рұқсаты жоқ | `NoAudioPermissionTest` (`:app` мерженген манифесті) + `ManifestPrivacyBoundaryTest` (`:feature:calls` манифест фрагменті) |
| #25 — Авто қоңырау тіркеуі қоңырау аяқталғаннан кейін 2 с ішінде дұрыс нөмір / бағыт / `durationSec`-пен `CallEvent` өндіреді | `Acceptance25AutoCaptureTest` (`:app`) + `Acceptance25LatencyTest` (`:feature:calls`) — Robolectric өңдеу кідірісі спецификацияның 2-с бюджетінен әлдеқайда төмен; нақты құрылғыда өлшеу — 9-кезеңнің бөлігі |
| #26 — Мульти-SIM `simSlot` Android 12+-да сақталған `CallEvent`-ке таралады | `Acceptance26MultiSimTest` (`:app` және `:feature:calls`) |
| #27 — Рұқсаттан бас тарту қосымшаны құлатпай қолмен енгізуге өтеді | `Acceptance27DeniedPermissionsTest` (`:app`) + `Acceptance27DeniedFallbackTest` (`:feature:calls`) |
| #28 — Мерженген манифест default-Phone / default-Call-Screening рөлдеріне талап етпейді; `BIND_INCALL_SERVICE`, `BIND_SCREENING_SERVICE`, `CALL_PHONE`, `PROCESS_OUTGOING_CALLS` жоқ | `Acceptance28NoDefaultPhoneRoleTest` (`:app`) + `ManifestPrivacyBoundaryTest` (`:feature:calls`) |
| #45 — Авто-тіркеу өшірулі болғанда «Менде күмәнді қоңырау болды» батырмасы бір тапта қолжетімді | `:app` `StatusScreen` + `StatusViewModel.recordSuspiciousCallStub()` ішінде қосылған; толық Compose-UI қолжетімдік тесті 8-кезеңге кейінге қалдырылған |
| §17.0.3 — Foreground-сервистің тұрақты хабарландыруы («Алаяқтық белгілеріне бақылау жасаудамын — Соңғы 24 сағ: N оқиға, M ескерту.») бақылаушы жұмыс істеп тұрғанда көрінеді | `PassiveTransparencyNotificationTest` (`:app`) + `CallObserverServiceTest` / `CallObserverLifecycleTest` (`:feature:calls`) |
| §20.1 — Рұқсаттар берілу/бас тарту және бақылаушының іске қосылу/тоқтау туралы әрекеттер журналы жазбалары телефон нөмірлерін, SMS денесін немесе тыйым салынған детальдар кілттерін қамтымайды | `Stage3ActionLogTest` (`:app`) + `CallObserverActionLogTest` (`:feature:calls`); сущность деңгейіндегі тыйым салынған кілттер инварианты бұны құрастыру кезінде бекітеді |
| §2.1 / §4.2.1 — `CallLog` проекциясы дәл бес бағанмен шектелген; дыбыс мазмұнының бағандарына тыйым салынған | `CallLogColumnAllowlistTest` (`:feature:calls`) |
| §5.1 — Авто-тіркеу мен қолмен енгізу жолдары бір нөмір үшін байттық тең `PhoneHash` өндіреді | `CallEntryDigestTest` (`:core:database`) |

3-кезең күшейтетін бар 1 / 2-кезеңдердің критерийлері:

- **#5** — күмәнді оқиғаларды тіркеу. 1-кезең тек қолмен енгізуді қамтыды; 3-кезең авто-жолды қосады.
- **#10** — жаңа оқиға бойынша тәуекелді қайта есептеу. Авто-тіркелген `CallEvent` 1-кезеңде орналасқан сол қайта есептеу жолын іске қосады (бар `StatusViewModel.refresh()` құбыры арқылы).

### 4-кезең — автоматты SMS бақылаушысы (T01–T40)

Тесттер `:app/src/test/.../acceptance/` (қабылдау) және `:feature:sms/src/test/...` (юнит + шекаралар) ішінде орналасқан.

| Критерий (§23 спецификациясы) | Тест |
|---|---|
| #29 — Авто SMS тіркеуі келгеннен кейін 2 с ішінде дұрыс `SmsEvent` өндіреді (жіберуші хеші, дене үзіндісі ≤ 200 таңба, simSlot, категория, кілт сөз сәйкестіктері) | `Acceptance29AutoSmsCaptureTest` (`:app`) + `SmsBroadcastReceiverTest` / `AutoSmsCaptureTest` (`:feature:sms`) — Robolectric өңдеу кідірісі 2-с бюджетінен әлдеқайда төмен; нақты өлшеу — 9-кезеңнің бөлігі |
| #30 — Тек алдыңғы планда жұмыс істейтін content-provider сканерлеуі app standby кезінде өткізіп алған broadcast-ты қалпына келтіреді | `Acceptance30ColdLaunchSweepTest` (`:app`) + `Acceptance30SweepRecoveryTest` (`:feature:sms`) |
| #31 — Мульти-SIM `simSlot` Android 12+-да сақталған `SmsEvent`-ке таралады | `Acceptance31MultiSimSmsTest` (`:app` және `:feature:sms`) |
| #32 — SMS рұқсаттарынан бас тарту қосымшаны құлатпай қолмен қоюға өтеді | `Acceptance32DeniedSmsPermissionsTest` (`:app`) + `Acceptance32DeniedFallbackTest` (`:feature:sms`) |
| #33 — Мерженген манифест default-SMS рөлін (`SMS_DELIVER_ACTION`) талап етпейді; `RECEIVE_MMS`, `RECEIVE_WAP_PUSH`, `SEND_SMS` жоқ; `*DeliverReceiver` атты ресивер жоқ | `Acceptance33NoDefaultSmsRoleTest` (`:app`) + `ManifestPrivacyBoundaryTest` (`:feature:sms`) |
| #34 — Код базасының ешбір жерінде SMS-провайдерге жазулар жоқ | `Acceptance34NoSmsProviderWriteTest` (`:app`, `content://sms/...` URI-ларын және `SmsManager.send*` шақыру бетін қабылдамайтын дереккөздер ағашын сканерлеу) |
| #45 — Авто-тіркеу өшірулі болғанда «Менде күмәнді SMS болды» батырмасы бір тапта қолжетімді | `:app` `StatusScreen` + `StatusViewModel.recordSuspiciousSmsStub()` ішінде қосылған; толық Compose UI-sheet 8-кезеңге кейінге қалдырылған |
| §17.0.3 — Тұрақты ашықтық хабарландыруының мәтіні `PassiveCounters` арқылы **қоңыраулар + SMS** жинақтайды | `Stage4NotificationBodyReflectsSmsTest` (`:app`) + `PassiveNotificationCopySumsCallsAndSmsTest` (`:feature:sms`) |
| §20.1 — Sweep күй өзгерістері мен SMS рұқсаттарының берілу туралы әрекеттер журналы жазбалары жіберушіні, денені, телефонды, URL-ді, OTP-ді немесе пайдаланушы мәтінін қамтымайды | `Stage4ActionLogTest` (`:app`) + `SmsObserverActionLogTest` (`:feature:sms`) |
| §5.1 — Қолмен қою мен авто-тіркеу арасындағы жіберушінің тұзды хешінің сәйкестігі | `SmsEntryDigestTest` (`:core:database`) |
| §2.1 / §16.3 — Авто-жолда SMS дене үзіндісі үнсіз 200 ашық мәтін таңбасына дейін қысқартылады, шифр сақталу кезінде ≤ 512 байт | `SmsBodyExcerptBoundaryTest` (`:feature:sms`) |
| §2.1 / §4.2.2 — `Telephony.Sms.Inbox` проекциясы дәл бес бағанмен шектелген | `SmsColumnAllowlistTest` (`:feature:sms`) |

4-кезең күшейтетін бар 1–3-кезеңдер критерийлері:

- **#5** — күмәнді оқиғаларды тіркеу. 3-кезең қоңыраулар авто-жолын қосты; 4-кезең SMS авто-жолын қосады.
- **#10** — жаңа оқиға бойынша тәуекелді қайта есептеу. Авто-тіркелген `SmsEvent` 3-кезеңдегі қоңыраулармен бірдей `CorrelationOrchestrator` қайта есептеу жолы арқылы өтеді.

### 5-кезең — жаңа сайтты қолмен енгізу (T01–T37)

Тесттер `:app/src/test/.../acceptance/` (қабылдау) және `:feature:web/src/test/...` (юнит + шекаралар) ішінде орналасқан. Жоспардың тапсырмалық тесттері спецификацияның #5, #18, #24, #45 критерийлеріне және §5.4 / §16.4 / §20.1 / §22 / §2.1-ге тікелей сілтейді.

| Критерий (§23 спецификациясы) | Тест |
|---|---|
| #5 — Сайтты қолмен енгізу `domainHash` (тұзды, `ManualEntry.WebSubmitter`-мен байттық тең), `domainCanonical` (eTLD+1) және `webRiskScore` (оркестратор есептеген, толтырғыш 0 емес) сақтайды | `Acceptance5ManualWebCaptureTest` (`:app`) + `WebManualCaptureTest` (`:feature:web`) |
| #18 — Сайттан кейінгі сұрақ маркері (`post_site_question=triggered`) тек балл ≥ HIGH_THRESHOLD (60) болғанда іске қосылады; low / medium-да ешқашан; critical-да да іске қосылады | `Acceptance18PostSiteQuestionGatingTest` (`:app`) + `PostSiteQuestionTriggerTest` (`:feature:web`) |
| #24 — Сақталған `domainCanonical` 6 шапқыншыл енгізуде (жолдар, query, fragment, порттар, userinfo, аралас регистр) `/`, `?`, `#`, `://`, `:`, `@` немесе бос орын таңбаларын тасымалдамайды | `Acceptance24NoFullUrlTest` (`:app`) + `DomainNormalizerBoundaryTest` (`:feature:web`) |
| #45 — «Менде күмәнді сайт болды» батырмасы басты экраннан бір тапта әрекеттер журналына жетеді | `Acceptance45ManualSiteButtonTest` (`:app`) |
| §5.4 — APK ішіндегі қазақстандық банктер / мемлекеттік органдар / телекомдар каталогына қарсы Левенштейн ≤ 2 ұқсас домен анықтауы | `LookalikeDetectorTest` (`:feature:web`); seed-каталог инварианттары `LookalikeSeedCatalogTest`-те |
| §16.4 — Кез келген тіркеу жолынан сақталған жолдарда канондық пішін таңба-классы инварианты | `WebEventCanonicalInvariantTest` (`:core:domain`) + 5-кезең қабылдау тестілеріндегі сквозной тіркеу жолы фикстуралары |
| §20.1 — Әрекеттер журналы домен / seed / URL / енгізілген мәтінді тасымалдамайды; веб-құбырдың әр шығаруында тек күй маркерлері (`marker`, `distance`, `outcome`) қалады | `WebActionLogBoundaryTest` (`:feature:web`) + `Stage5ActionLogTest` (`:app`) |
| §20.1 — `LookalikeMatch.toString` енгізілген мәтінді мен сәйкес seed-ті әдейі шығармайды; тек арақашықтық қалады | `LookalikeMatchToStringTest` (`:feature:web`) |
| §22 5-кезең бюджеті — `:feature:web` қалыпқа келтіруші + детектор + резолвер таза Kotlin / Android тәуелділіктерінсіз, сондықтан детерминистік фикстура тесттері JVM тест қабатында миллисекундтарда орындалады | `DomainNormalizerTest`, `LookalikeDetectorTest`, `DomainStatusResolverTest` (`:feature:web`) |
| §2.1 дереккөздер сканы — `feature/web/src/main` немесе `app/src/main`-да ешқайда `Intent.ACTION_VIEW`, `HttpURLConnection`, шикі `URL(`, `OkHttp` / `Retrofit` / `Volley`, `WebView` / `WebViewClient` / `loadUrl` / `loadData` жоқ | `Acceptance5NoUrlFetchTest` (`:app`) — дереккөздер ағашын сканерлеу; сәйкестіктерге тек түсініктемелерде рұқсат етіледі, орындалатын кодта ешқашан жоқ |

5-кезең күшейтетін бар 1–4-кезеңдер критерийлері:

- **#5** — күмәнді оқиғаларды тіркеу. 5-кезең қолмен веб-жолын қосады; `WebEvent` авто-тіркелген қоңыраулар мен SMS-пен бірдей `CorrelationOrchestrator` қайта есептеу жолы арқылы өтеді.
- **#10** — жаңа оқиға бойынша тәуекелді қайта есептеу. Қолмен тіркелген `WebEvent` 1-кезеңде жасалған сол қайта есептеу жолын іске қосады.

### 6-кезең — синхрондау + қолтаңба (T01–T57)

Тестілер `:core:crypto/src/test/...` (Ed25519 + канондық JSON + архив оқушы + верификатор), `:core:sync/src/test/...` (downloader, store, settings, оркестратор, жергілікті импорттаушы, шекара) және `:app/src/test/.../acceptance/`-те жатыр.

| Критерий (§23 спецификациясы) | Тест |
|---|---|
| #1 — Қосымша авиарежимде іске қосылады және жұмыс істейді; синхрондау күйі мөрленген (жаңа орнатуда `enabled=false / lastSyncAt=null / lastSyncResult=null`; қосудың өзі желілік шақыруды бастамайды) | `Acceptance1AirplaneModeUnchangedTest` (`:app`) |
| #4 — Әдепкі орнатуда нөл сыртқы желілік трафик: `SyncOrchestrator.runOnce` `SyncSettings.enabled = false` болғанда downloader құрастырылғанға *дейін* `SyncOutcome.Disabled` қайтарады | `Acceptance4ZeroEgressDefaultTest` (`:app`, Robolectric — нақты `SyncOrchestrator` + throwing-downloader stub; әдепкі баптаулар stub-ты қол жетпейтін етеді) |
| #20 — `Repositories.wipeAll(bundleStore = …)` `BundleStoreLike` shim арқылы синхрондалған bundle store-ды тазалайды | `RepositoriesWipeAllBundleStoreTest` (`:core:database`) |
| §2.1 — `INTERNET` тек `:core:sync` манифесінде жарияланған | `Acceptance2NoTelemetrySdkTest` (`:app`, JVM scan + merged-manifest scan) |
| §7.4 — `BundleVerifier` төрт тексеруді ретімен жүргізеді (қолтаңба → SHA-256 → `schemaVersion` → `minAppVersion`) all-or-nothing | `BundleVerifierTest` (`:core:crypto`) |
| §7.4 — N=1 rollback семантикасы: жаңа пакет активациясы `current` → `previous`-ке айналады; staging-and-rename атомды | `BundleStoreTest` (`:core:sync`) |
| §7.5 — `local` арнасы манифесттің `source` өрісіне қарамастан `channel=local` тегін қояды | `LocalBundleImporterTest` (`:core:sync`) |
| §20.1 — Sync action log тек step labels және allowlisted key/value жұптарын тасиды | `SyncActionLogBoundaryTest` (`:core:sync`) |
| §7.5 — `SeedPatternLoader` `filesDir/sync/current/patterns/*.json`-ды APK ішіндегі seed-каталог үстіне қояды | `SeedPatternLoaderTest` (`:core:sync`) |

### 7-кезең — экспорт (T01–T40)

Тестілер `:feature:export/src/test/...` мен `:app/src/test/.../acceptance/`-те жатыр. Үш §8.2 категория × төрт §8.5 формат × үш §8.4 анонимизация опциясы.

| Критерий (§23 спецификациясы) | Тест |
|---|---|
| #1 — Экспорт авиарежимде жұмыс істейді; алдын ала көрсетілім→жазу жолы желіні талап етпейді | `Acceptance1ExportOfflineTest` (`:app`) |
| #15 — SAF-құжатқа writer эмиттейтін байттар `ExportOrchestrator.preview(...)` рендерлеген байттарға тең — әр §8.2 категория × §8.5 формат × §8.4 анонимизация бойынша SHA-256 байт-теңдігі | `Acceptance15PreviewBytesEqualWrittenBytesTest` (`:app` — толық 3 × 4 × 3 sweep) |
| #16 — Анонимизация мақсатты мәндерді барлық төрт форматта жояды: `NumbersLast4`, `DomainZoneOnly`, `DatesDayOnly` | `Acceptance16AnonymizationStripsTargetValuesTest` (`:app`) |
| #20 — `Repositories.wipeAll(...)` `export_profile` жолдарын тазалайды | `Acceptance20ExportProfileWipedTest` (`:core:database`) |
| §2.1 — Ешбір өндірістік манифест `WRITE_EXTERNAL_STORAGE` немесе `MANAGE_EXTERNAL_STORAGE` жарияламайды; `:feature:export` — жалғыз `openOutputStream` тұтынушысы | `Acceptance2NoExternalStorageTest` (`:app`, дереккөздер ағашын + мерженген манифестті сканерлеу) |
| §17.5 — `ExportSheet` пайдаланушы алдын ала көрсетілімді айналдырғанша «Save…» түймесін бұғаттайды | `ExportSheetGatingTest` (`:feature:export`) |
| §16.10 — Room `export_profile` кестесі соңғы категория + формат + анонимизация опцияларын сақтайды | `ExportProfileRepositoryTest` (`:core:database`) |

### 8-кезең — UX және қабылдау (T01–T60)

Тестілер `:feature:settings/src/test/...` (таза логика), `:app/src/test/.../acceptance/` (қабылдау) және `:app/src/test/.../ui/` (Compose-tree пішіні)-те жатыр. Он екі жаңа қабылдау тесті `Stage8AcceptanceSuite`-те жинақталған.

| Критерий (§23 спецификациясы) | Тест |
|---|---|
| #2 — Бірінші іске қосуда тіркеу жоқ | `Acceptance2NoRegistrationOnFirstLaunchTest` (`:app`) |
| #14 — Жүйелік паттернді Паттерндер экранынан өшіру оның скорингке қосылуын болдырмайды | `Acceptance14DisablePatternUiTest` (`:app`) |
| #17 — Әр ескерту ≥3 нақты себепті көрсетеді | `Acceptance17ExplainabilityRendersAtLeastThreeReasonsTest` (`:app`) |
| #18 — Post-call / post-SMS / post-site сұрақтары, бір науқанда дубль жоқ | `Acceptance18PostCallSmsSiteQuestionsTest` (`:app`) |
| #20 — Privacy экранының «Барлық деректерді жою» әрекеті `Repositories.wipeAll(...)`-ды end-to-end іске қосады | `Acceptance20DeleteAllViaPrivacyTest` (`:app`) |
| #42 — High-тен төмен сұрақ жоқ | `Acceptance42NoQuestionBelowHighTest` (`:app`) |
| #43 — 24 сағ ішінде науқанға ең көп үш сұрақ | `Acceptance43AtMostThreeQuestionsPerCampaignTest` (`:app`) |
| #44 — Wizard gating `advancedRulesEnabled = false`-те (әдепкі) | `Acceptance44WizardGatingTest` (`:app`) |
| #45 — Қолмен енгізу автотіркеу рұқсаттары бас тартылғанда да кез келген негізгі қойындыдан бір тапта қолжетімді | `Acceptance45ManualEntryReachableHomeTest` (`:app`) |
| §22 Stage 8 — Онбординг тәртібі — §22 буквальді тізбегі SDK-қолданылмайтын қадамдары өткізілгенімен | `OnboardingSdkAwareSequenceTest` (`:app`) |
| §11.5 — Critical-те Pause-before-action modal | `PauseBeforeActionAtCriticalTest` (`:app`) |
| §19A — Educational cards 24 сағ-та бір рет және `UserSettings.educationalCardsEnabled`-пен шарттаулы | `EducationalCardOncePer24hTest` (`:app`) |
| §2.1 — `:feature:settings` нөл рұқсат жариялайды; өндірістік UI-да inline ағылшын литералдары жоқ | Кеңейтілген `Acceptance2NoExternalStorageTest` + `Stage8NoInlineEnglishLiteralsTest` (`:app`) |
| §7 (Заңдық үкім жоқ) — UI-жолдар *«мүмкін алаяқтық»* / *«алаяқтық болуы мүмкін»*-ді пайдаланады | `Stage8NoLegalVerdictTest` (`:app`) |

### 9-кезең — нақты уақыттағы ескерту беті (T01–T57)

Тестілер `:feature:alerts/src/test/...` (арналар, мазмұн, builder'лар, activity-лар, gates, cooldown'дар, dispatcher, pipeline, permission gates, onboarding helpers) мен `:app/src/test/.../acceptance/` (сым, кідіріс, §23 #35–#41)-те жатыр. 9-кезең сонымен қатар құрылғыдағы өлшеу үшін `scripts/verify-alert-latency.ps1`-ді жеткізеді.

| Критерий (§23 спецификациясы) | Тест |
|---|---|
| #35 — Қоңырау кезіндегі critical-risk → 2 с ішінде full-screen alert | `AlertLatencyTest` (`:feature:alerts`, JVM бюджеті) + `Acceptance35CriticalDuringCallTest` (`:app`, толық құбыр) |
| #36 — SMS келуіндегі critical-risk → 3 с ішінде full-screen alert | `AlertLatencySmsTest` (`:feature:alerts`) + `Acceptance36CriticalOnSmsTest` (`:app`) |
| #37 — High-risk → 5 с ішінде full-screen-intent | `Acceptance37HighRiskTest` (`:app`) |
| #38 — Low / medium → дыбыс пен вибрациясыз; тек §17.0.3 көрінеді | `AlertBandTest` (band routing) + `Acceptance38NoAlertBelowHighTest` (`:app`) |
| #39 — Overlay banner тек permission granted ∧ band == critical ∧ relevant foreground app кезінде; permission denied → full-screen бәрібір, app құламайды | `OverlayGateTest` + `OverlayDeniedFullScreenStillFiresTest` + `Acceptance39OverlayGatingTest` (`:app`) |
| #40 — Қатты сәтсіздік: `POST_NOTIFICATIONS` denied → тұрақты қызыл banner + active monitoring disabled | `NotificationPermissionGateTest` + `Stage9LoudFailureBannerTest` + `Acceptance40LoudFailureTest` (`:app`) |
| #41 — Пассивті мониторинг ашық: foreground-service ongoing-notification санауыштармен бірге көрінеді | `Acceptance41PassiveTransparencyTest` (`:app`) |
| §4.4.4 — Cooldown: бір науқан 24 сағ-та ең көп екі рет | `CampaignCooldownTest` (`:feature:alerts`) |
| §17.0.1 — Құпиялылық редакциясы: шикі телефон / домен / OTP / SMS дене фрагменті жоқ | `AlertContentTest` + `CriticalAlertActivityPrivacyTest` |
| §2.1 — `:feature:alerts` манифесі дәл `USE_FULL_SCREEN_INTENT` + `SYSTEM_ALERT_WINDOW` жариялайды | `AlertsManifestBoundaryTest` + `Stage9PrivacyBoundarySourceScanTest` + `Stage9MergedManifestTest` (`:app`) |
| §22 Stage 8 — `:feature:alerts` 8-кезеңнің онбордингі үшін `OnboardingPermissionSteps.nextRequiredStep(...)`, `AlertPermissionRequester.justifications`, `AlertPermissionResultLogger.log(...)`-ты жеткізеді | `OnboardingPermissionStepsTest` + `AlertPermissionRequesterTest` + `AlertPermissionResultLoggerTest` |
| §4.4 — Capture-hook сым: `AntiFraudApplication.onCreate` `AlertPipeline.installInto(this)`-ды орнатады | `Stage9CaptureHookWiringTest` (`:app`) |

## Әлі ашық қалғаны

1–9 кезеңдер жабылуымен §23-тің MVP-беті толығымен автоматтандырылған тестілермен бекітілген (жоғарыдағы әр кезең кестесін қараңыз). Қалған ашық жұмыс үш категорияға бөлінеді: **пост-MVP функциялар**, JVM-харнесс алмастыра алмайтын **құрылғыда тексерулер** және әр болашақ PR жасылдай сақтауы тиіс **үздіксіз шекаралар**.

| Категория | Критерий (§23 спецификациясы) | Мәртебесі / бірге келеді |
|---|---|---|
| **Пост-MVP функция** | #13 — пайдаланушы жасаған паттерн мысал тізбегімен сәйкес келеді | §24 бойынша кейінге қалдырылған (пайдаланушы паттерн шебері); §23 #44 қазір `advancedRulesEnabled = false`-те wizard gating-ті бекітеді (Stage 8 `Acceptance44WizardGatingTest`) |
| **Құрылғыда тексеру** | #10 — нақты құрылғыда науқанды қайта есептеу бюджеті | JVM-баламалы тайминг `AlertLatencyTest` / `AlertLatencySmsTest` + §11.4 scoring-қабатымен; құрылғыдағы өлшеу `scripts/verify-alert-latency.ps1` арқылы (9-кезең) |
| **Құрылғыда тексеру** | OEM матрицасы — ескерту беті Samsung / Xiaomi / stock Pixel-де іске қосылады | 9-кезең харнесс + минималды Pixel / One UI / MIUI жолдарын жеткізеді; матрицаны кеңейту (GMS-сіз Huawei, қосымша OEM-дер) — пост-MVP. [Нақты уақыттағы ескерту беті](Real-time-alert-surface-KK)-ні қараңыз |
| **Құрылғыда тексеру** | Battery-saver / Doze бақылаушы сервисті үнсіз өшірмейді | 3-кезең `phoneCall` foreground-сервис түрін жариялайды; 3-кезеңнің онбордингі `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`-ты қосады. Нақты-құрылғыда OEM kill тәртібін қамту — скрипт арқылы қолмен тексеру |
| **Үздіксіз шекара** | §2.1 — әр модульде аналитикалық SDK литералдары жоқ, тыйым салынған рұқсаттар жоқ, толық URL жоқ, сыртқы сақтау жоқ, аудио жоқ, a11y жоқ | Әр коммитте `Acceptance2NoTelemetrySdkTest`, `Acceptance2NoExternalStorageTest`, `AlertsManifestBoundaryTest`, `Stage9MergedManifestTest` және `:feature:calls` / `:feature:sms` / `:feature:web` / `:feature:alerts` / `:feature:settings` ішіндегі модуль шекара тестерімен бекітілген. [Құпиялылық шекаралары](Privacy-boundaries-KK)-ні қараңыз |
| **Үздіксіз шекара** | Қосымша С қосымшасынан тыс рұқсат сұраныстарын қабылдамайды | `:app` мерженген манифесін + модуль манифесттерін сканерлеу; жаңа рұқсаттар `main`-ге жеткенше Қосымша С-ны айқын жаңартуды талап етеді |
| **Үздіксіз шекара** | §2.1 ережелерінің барлығы автоматтандырылған тестілермен қамтылған | Әр құпиялылық ережесінің кем дегенде бір pinning-тесті бар. Жаңа ережелер сол PR-да сәйкес тестпен бірге келуі тиіс |
| **Тек релиз** | Құрастыру дереккөзден қайта жасалады | Release-gate тексеру; бүгін CI бөлігі емес |

> §23 нөмірлеуі осы бет бойы спецификация реттілігіне сәйкес. Бұрын шамалас нөмірлеу пайдаланылған жерде, жоғарыдағы кезең кестелері енді нақты тест класс атаулары мен модуль жолдарын көрсетеді.

## Тест конвенциялары

- **Қабылдау тестілері `:app`-та тұрады** `app/src/test/kotlin/com/qalqan/antifraud/acceptance/` астында, олар толық дерек жолын өткізеді.
- **`@RunWith(RobolectricTestRunner::class) + @Config(sdk = [34]) + org.junit.Test`** — JUnit 4 JUnit Vintage engine арқылы, convention-плагин баптауына сәйкес.
- **`Repositories.inMemory(ctx, InMemoryCryptoBox())`** сетап үшін. Тестілерде ешқашан `KeyStoreCryptoBox`-ты инстанциалаңыз.
- **`@After` `repos.close()` шақырады**, осылайша әр тест өз ДҚ өмірлік циклін иеленеді.
- **Әр критерий §23 нөмірі немесе критерий мәні бойынша аталған өз тест класын алады.** Бір тестке бір концепт.
- **Құпиялылық шекаралары тесттері міндетті.** §2.1-ті қозғайтын жаңа функция ереженің сақталатынын дәлелдейтін тестпен бірге келуі тиіс. [Құпиялылық шекаралары](Privacy-boundaries-KK) бетін қараңыз.

## Бұл бет қашан өзгереді

Әр кезең жабылғанда сәйкес кезең кестесін жаңа тест класс атауы + модуль жолымен кеңейтіңіз. Кезең жазылғандай тестке келмейтін кез келген критерийді белгілеңіз (сирек; ауытқуды осында құжаттаңыз, спецификацияда емес). 1–9 кезеңдер енді жабылған; жаңа қабылдау жұмысы жоғарыдағы корзиналар бойынша пост-MVP follow-up ретінде келеді.
