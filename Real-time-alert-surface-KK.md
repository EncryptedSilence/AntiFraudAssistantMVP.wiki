# Нақты уақыттағы ескерту беті

**Language / Тіл / Язык:** [English](Real-time-alert-surface) · [Русский](Real-time-alert-surface-RU) · Қазақша

---

> Кезең мәртебесі: **9-кезеңде жеткізілді.** Беделді спецификация: §4.4 + §17.0. Бұл бет — контрибьютор үшін серіктес: не қондырылды, оны қандай тестер бекітеді және нақты құрылғыда тексеру үшін не ашық қалады.

## Неліктен бұл — толыққанды ішкі жүйе

Араласусыз бақылау қолмен енгізумен бірдей сәтсіздікке ұшырайды: пайдаланушы тым кеш біледі. Белсенді фишинг қоңырауы кезінде шегеруге болатын push-хабарландыру тілді жылжытпайды. Қосымшаға қауіпті әрекет болып *жатқан кезде* пайдаланушыны кіріс қоңыраумен бірдей ОЖ басымдығымен үзетін бет қажет.

9-кезең бұл бетті бөлек `:feature:alerts` Android-library модулінде жүзеге асырады, осылайша ескерту сымдары оларға тәуелді болмауы тиіс модульдерге ешқашан компиляцияланбайды. `:feature:calls` және `:feature:sms` `:feature:alerts`-қа compile-time тәуелділігін алмайды; оның орнына `companion` `captureHookFactory` кеңейту нүктелерін ашады, оларды `AntiFraudApplication.onCreate` процесс басталғанда қосады.

## Үш бет

| Бет | Триггер | Жүзеге асырылуы |
|---|---|---|
| Full-screen-intent хабарландыруы (негізгі) | жолақ == HIGH ∨ CRITICAL, берілген `POST_NOTIFICATIONS` және (Android 14+) Параметрлердегі `USE_FULL_SCREEN_INTENT` ауыстырғышы | `Notification.fullScreenIntent`, `antifraud_critical` арнасында (`IMPORTANCE_HIGH`, `CATEGORY_CALL`) `CriticalAlertActivity` ашады. `AlertNotificationBuilder` full-screen + heads-up нұсқаларын бір өтуде жинайды; heads-up — 14+ -те бас тарту кезінде §4.4.3 fallback. |
| Overlay-баннер (қосалқы, шарттаулы) | жолақ == CRITICAL ∧ `SYSTEM_ALERT_WINDOW` берілген ∧ `RelevantForegroundAppDetector` банктік қосымша немесе ұқсас домендегі браузерді анықтаған | `OverlayBannerActivity` (`TYPE_APPLICATION_OVERLAY`, single-task, мөлдір). 30 с авто-жабылу. Рұқсатсыз — үнсіз өткізіледі; full-screen бәрібір іске қосылады. |
| Пассивті ашықтық (әрқашан қосулы) | foreground-сервис жұмыс істеп тұрғанда (3 + 4-кезеңдер базалық сызығы) | 3-кезеңнен бар төмен басымдықты `antifraud_passive_observer` арнасы. Енді мәтін *«Соңғы 24 сағ: N оқиға, M ескерту.»*, мұндағы `M` `AlertPipeline` ескерту жариялаған сайын ұлғаяды. Importance / дыбыс / вибрация өзгермеген (`IMPORTANCE_LOW`, үнсіз). |

Үш бет тәуелсіз: сыни жолақ permission-қақпалары есебімен негізгі бетті сөзсіз іске қосады, ал қосалқы — `OverlayGate`-тің үш шарты қанағаттандырылғанда ғана. Medium / low жолақтары ешбірін іске қоспайды — тек пассивті ашықтық хабарландыруы көрінеді.

## `AlertPipeline` — оқиғалар ескертулерге қалай айналады

```
CallEvent / SmsEvent сақталды
        │
        ▼
captureHookFactory AlertPipeline.onCallCaptured(e) / .onSmsCaptured(e) шақырады
        │
        ▼
CorrelationOrchestrator.absorb(event) → жаңартылған RiskCampaign
        │
        ▼
CampaignRiskScorer.compute(campaign, patterns, answers, sensitivity) → балл
        │
        ▼
AlertBand.of(score)  →  CRITICAL / HIGH / MEDIUM / LOW
        │
        ▼
CampaignCooldown.canFire(campaignId, now)?  (§4.4.4 ≤2 ескерту / науқан / 24 сағ)
        │
        ▼
AlertDispatcher.route(band, content)
        │
        ├──► CRITICAL → AlertNotificationBuilder.full-screen + OverlayGate? → OverlayBannerActivity
        ├──► HIGH     → AlertNotificationBuilder.full-screen
        └──► MEDIUM / LOW → үзу беті жоқ; пассивті хабарландыру келесі жаңартуда жаңартылады
```

`AlertPipeline.installInto(application)` — сым кіру нүктесі. `AntiFraudApplication.onCreate` оны процесс басталғанда бір рет шақырады, бұл `CallObserverService.captureHookFactory` мен `SmsBroadcastReceiver.captureHookFactory`-ді бар бақылаушылармен қатар құбырды шақыратын тіркелген хуктарға орнатады.

## Ескерту мазмұны мен түсіндірмесі

`AlertContent` — хабарландыру мен activity екеуінде де рендерленетін data-class. Ол:

- локализацияланатын тақырыпты;
- 2–4 түсіндірме жолын (құрылыс бойынша телефон / домен / SMS мәтіні / OTP жоқ);
- екі түйме атауын (`Кідіртіп тексер`, `Жабу`);
- «Неге бұл ескерту» сілтемесінің мақсатын (науқан деректері экранына deep-link) тасиды.

`AlertContent.init` үлгілерге сәйкес келетін кез келген жолды қабылдамайды:

- E.164 / 7+ цифр қатары → телефон нөмірінің ағуы;
- жалпы домен синтаксисі (`[a-z0-9-]+\.[a-z]+`) → доменнің ағуы;
- 4–8 цифрлы OTP қатары;
- ~80 таңбадан асатын SMS мәтінінің фрагменті.

`AlertExplanationProvider.explain(campaign, patterns, …)` §23 #17 бойынша ≥3 себеп қайтарады — бар `PatternExplainer` (2-кезең) алдыңғы N себепті іске қосылған паттерндерден береді; `AlertExplanationProvider` балл талдауынан жалпы-бірақ-шын себептермен толтырады.

## Кідіріс бюджеттері (§4.4.2)

Мақсаттар міндетті, тілек емес. 9-кезең тест қабатындағы JVM-баламалы өлшеулермен бекітілген; құрылғыда — `scripts/verify-alert-latency.ps1` арқылы.

| Триггер | Мақсат | Бекітеді |
|---|---:|---|
| Белсенді қоңырау кезіндегі сыни шешім | Балл 80-ден асқаннан кейін < 2 с | `AlertLatencyTest` + `Acceptance35CriticalDuringCallTest` |
| SMS-тен туындаған сыни шешім | broadcast-тан кейін < 3 с | `AlertLatencySmsTest` + `Acceptance36CriticalOnSmsTest` |
| Қоңырау IDLE немесе SMS келгенде High | < 5 с | `Acceptance37HighRiskTest` |
| Medium / low | дыбыс пен вибрациясыз | `Acceptance38NoAlertBelowHighTest` + `AlertBandTest` |

## Деградациялық режимдер (§4.4.3 — *қатты* сәтсіздік)

| Бас тарту | Тәртіп |
|---|---|
| `POST_NOTIFICATIONS` бас тартылды (Android 13+) | Home экранындағы тұрақты қызыл баннер: *«Хабарландырулар өшірілген — ескертулер іске қосыла алмайды.»* Белсенді бақылау өшірілген ретінде белгіленген. `NotificationPermissionGateTest` + `Stage9LoudFailureBannerTest` бекітеді. |
| `USE_FULL_SCREEN_INTENT` бас тартылды (Android 14+) | `antifraud_critical`-те heads-up `IMPORTANCE_HIGH`-қа құламыз. Мазмұны сол; тек экран ұстауы жоғалады. `FullScreenIntentPermissionGateTest` бекітеді. |
| `SYSTEM_ALERT_WINDOW` берілмеген | Overlay-баннер толығымен өткізіп жіберіледі. Full-screen бет бәрібір іске қосылады. Қосымша құламайды. `OverlayDeniedFullScreenStillFiresTest` бекітеді. |
| `PACKAGE_USAGE_STATS` берілмеген | Дөрекі `ActivityManager` детекторына құламыз; overlay-қақпасының шешімі «идеалдан гөрі рұқсат етуші», бірақ әлі де жолақ + рұқсатпен шектелген. |

## Құпиялылық шекарасы

`:feature:alerts` манифесті дәл екі рұқсатты жариялайды: `USE_FULL_SCREEN_INTENT` және `SYSTEM_ALERT_WINDOW`. `AlertsManifestBoundaryTest` `RECORD_AUDIO`, accessibility, default-Phone, default-SMS, `BIND_INCALL_SERVICE`, `BIND_SCREENING_SERVICE`, `CALL_PHONE`, `PROCESS_OUTGOING_CALLS`, `SEND_SMS`, `RECEIVE_MMS`, `RECEIVE_WAP_PUSH` жоқтығын бекітеді. `Stage9PrivacyBoundarySourceScanTest` — `feature/alerts/src/main` бойынша бастапқы код ағашын сканерлеу, аналитикалық SDK литералдарын (Firebase / Crashlytics / Sentry / …) және желілік шақыру литералдарын (`HttpURLConnection` / `OkHttp` / …) қабылдамайды. Ескерту жолы бар `ApplicationActionLogger`-ді жазады; ешқашан желілік шақыру жасамайды.

## Қабылдау тестілерінің қамтуы (§23 #35–#41)

| §23 # | Критерий | Тестілер |
|---:|---|---|
| #35 | Қоңырау кезіндегі сыни → 2 с ішінде full-screen | `AlertLatencyTest` (JVM) + `Acceptance35CriticalDuringCallTest` (`:app`, толық құбыр) |
| #36 | SMS-тегі сыни → 3 с ішінде full-screen | `AlertLatencySmsTest` + `Acceptance36CriticalOnSmsTest` |
| #37 | High → 5 с ішінде full-screen-intent | `Acceptance37HighRiskTest` |
| #38 | Low / medium → дыбыс пен вибрациясыз | `AlertBandTest` + `Acceptance38NoAlertBelowHighTest` |
| #39 | Overlay тек рұқсат ∧ жолақ == critical ∧ маңызды foreground-қосымша анықталған кезде; бас тартылса — full-screen бәрібір, құламайды | `OverlayGateTest` + `Acceptance39OverlayGatingTest` + `OverlayDeniedFullScreenStillFiresTest` |
| #40 | Қатты сәтсіздік: `POST_NOTIFICATIONS` бас тартылды → тұрақты қызыл баннер + мониторинг өшірілген | `NotificationPermissionGateTest` + `Stage9LoudFailureBannerTest` + `Acceptance40LoudFailureTest` |
| #41 | Пассивті мониторинг ашық: foreground-сервис хабарландыруы санауыштармен бірге көрінеді | `Acceptance41PassiveTransparencyTest` |
| §17.0.1 | Құпиялылық редакциясы — шикі телефон / домен / мәтін / OTP жоқ | `AlertContentTest` + `CriticalAlertActivityPrivacyTest` |
| §4.4.4 | Cooldown — бір науқанға 24 сағ ішінде ≤ 2 ескерту | `CampaignCooldownTest` + `Acceptance41PassiveTransparencyTest` |
| §2.1 | Жаңа тыйым салынған рұқсат жоқ; аналитикалық литералдар жоқ | `AlertsManifestBoundaryTest` + `Stage9PrivacyBoundarySourceScanTest` + `Stage9MergedManifestTest` |

## 8-кезеңдегі онбордингпен интеграция

9-кезең 8-кезеңнің `OnboardingSequencer`-і пайдаланатын үш көмекшіні жеткізді:

- `OnboardingPermissionSteps.nextRequiredStep(context)` келесі қажетті қадамды (14+ -те full-screen-intent, содан кейін overlay) немесе екеуі де берілгенде `null` қайтарады.
- `AlertPermissionRequester.justifications` — §22 8-кезең үшін екі plain-language негіздеме жолының канондық дереккөзі (full-screen intent + overlay). 8-кезең оларды `app/src/main/res/values/strings.xml`-ге байт-байтпен айналайды.
- `AlertPermissionResultLogger.log(actionLogger, permission, granted)` — осы екі рұқсат үшін әрекеттер журналының канондық жазушысы. `PERMISSION_GRANTED` / `PERMISSION_DENIED`-ті `permission=<canonical Android permission name>` арқылы жазады.

## OEM матрицасы — құрылғыдағы тексеру

JVM тестілері оны жаба алмайды. `scripts/verify-alert-latency.ps1` ADB арқылы синтетикалық сыни оқиғаны жүргізіп, қосылған құрылғыдағы time-to-FSI-ді өлшейді. Ағымдағы MVP өлшеулері:

- **Stock Pixel (Android 14)** — < 2 с. Runtime берілгеннен кейін, тәртіп спецификацияға сәйкес.
- **Samsung One UI 6** — App Info > Notifications-те full-screen-intent-ті қосқаннан кейін < 2 с. OEM «Optimize battery usage» параметрін қоңырау бақылаушы foreground-сервиске өшіру керек; 3-кезеңдегі батареяны оңтайландырудан босату ағыны мұны қамтиды.
- **Xiaomi MIUI / HyperOS** — бұғатталған экрандағы full-screen intent «Display pop-up windows while running in background» autostart рұқсатын талап етеді. 3-кезеңдегі онбординг қадамы оны эмпирикалық түрде қамтиды; MIUI-арнайы deep-link — post-MVP, өйткені ОЖ тұрақты Intent action ұсынбайды.

Samsung / Xiaomi / Huawei құрылғыларындағы агрессивті процесс жоюлары әлі де foreground-сервисті тоқтата алады; 9-кезең 3-кезеңнің жауабын мұра етеді (foreground-сервистің `phoneCall` түріне сүйенеміз) және wake-локтарды **қоспайды**. §2.1 рухы OEM-арнайы батарея айналып өту фокустарына тыйым салады.

## Әдейі ашық қалдырылған follow-up'тар

- Паттернге арналған ескерту дыбысын баптау — `:feature:settings` post-MVP.
- Жеке «Неге бұл ескерту» терең шолу беті — `:feature:settings` post-MVP. 9-кезең ≥3 себепті ішінде көрсетеді.
- 5 минуттық cooldown-нан тыс heads-up snooze — post-MVP.
- 8-кезеңнің `OnboardingPermissionSteps.nextRequiredStep(...)` үшін host-`ActivityResultLauncher`-і. Қазір onboarding `AlertPermissionResultLogger.log(...)` арқылы беруді жазады, бірақ әлі Grant түймесінен `Settings.ACTION_MANAGE_APP_USE_FULL_SCREEN_INTENT` / `ACTION_MANAGE_OVERLAY_PERMISSION` deep-link-терін іске қоспайды. Пайдаланушылар бұл рұқсаттарды бүгін жүйелік параметрлерден тікелей береді; 9-кезеңдегі runtime қақпалары (`NotificationPermissionGate` / `FullScreenIntentPermissionGate`) бас тартылған жолды дұрыс өңдейді.
- Huawei / non-GMS құрылғыларындағы кідірісті өлшеу.

## Бұл беттің ауқымынан тыс

- Қоңырауды алдын ала тексеру / қоңырауды бұғаттау. §2.1 оған тыйым салады. Қосымша ақпаратты шығарады; бұғаттамайды.
- Хабарландыру мәтінін локализациялау. §24 #11 — орыс негізгі, KZ + EN пост-MVP-да қосылады.
- Бұғаттаушы диалогтарға арналған A11y-сервис. §2.1 accessibility-сервистерге тыйым салады.

## Бұл бет қашан өзгереді

Жаңарту кезінде:

- матрицаға жаңа OEM жолы пайда болғанда;
- permission-қақпасына жаңа деградациялық жол қосылғанда;
- `AlertPipeline` сымдары өзгергенде (жаңа оқиға дереккөзі, жаңа cooldown, …);
- §23 #35–#41 критерийлерінің біреуін бекітетін жаңа қабылдау тесті қосылғанда.
