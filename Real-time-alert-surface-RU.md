# Поверхность оповещений в реальном времени

**Language / Тіл / Язык:** [English](Real-time-alert-surface) · Русский · [Қазақша](Real-time-alert-surface-KK)

---

> Статус этапа: **поставлен в Этапе 9.** Авторитетная спецификация: §4.4 + §17.0. Эта страница — компаньон для контрибьютора: что приземлилось, какие тесты это закрепляют и что остаётся открытым для проверки на реальном устройстве.

## Почему это полноценная подсистема

Наблюдение без вмешательства даёт тот же провал, что и ручной ввод: пользователь узнаёт слишком поздно. Push-уведомление, которое можно смахнуть во время активного фишингового звонка, не сдвигает стрелку. Приложению нужна поверхность, которая прерывает пользователя *в момент, когда* происходит опасное действие, с тем же приоритетом ОС, что и входящий звонок.

Этап 9 реализует эту поверхность в выделенном Android-library модуле `:feature:alerts`, чтобы проводка оповещений никогда не компилировалась в модули, которые от неё зависеть не должны. `:feature:calls` и `:feature:sms` не получают compile-time зависимости от `:feature:alerts`; вместо этого они открывают `companion` расширения `captureHookFactory`, которые `AntiFraudApplication.onCreate` подключает при старте процесса.

## Три поверхности

| Поверхность | Триггер | Реализация |
|---|---|---|
| Full-screen-intent уведомление (основная) | полоса == HIGH ∨ CRITICAL с выданным `POST_NOTIFICATIONS` и (на Android 14+) переключателем `USE_FULL_SCREEN_INTENT` в Настройках | `Notification.fullScreenIntent`, открывающий `CriticalAlertActivity` на канале `antifraud_critical` (`IMPORTANCE_HIGH`, `CATEGORY_CALL`). `AlertNotificationBuilder` собирает full-screen + heads-up в одном проходе; heads-up — это §4.4.3 fallback на 14+ при отказе. |
| Overlay-баннер (вторичная, gating) | полоса == CRITICAL ∧ выдан `SYSTEM_ALERT_WINDOW` ∧ `RelevantForegroundAppDetector` обнаружил банковское приложение или браузер на домене-двойнике | `OverlayBannerActivity` (`TYPE_APPLICATION_OVERLAY`, single-task, прозрачный). Авто-скрытие через 30 с. Без разрешения — молча пропускается; full-screen всё равно срабатывает. |
| Пассивная прозрачность (всегда включена) | foreground-сервис запущен (базовая линия Этапов 3 + 4) | Существующий низкоприоритетный канал `antifraud_passive_observer` из Этапа 3. Тело теперь читается *«За 24 ч: N событий, M оповещений.»*, где `M` инкрементируется, когда `AlertPipeline` публикует оповещение. Importance / звук / вибрация без изменений (`IMPORTANCE_LOW`, тишина). |

Три поверхности независимы: критическая полоса всегда зажигает основную (с учётом permission-шлюзов), вторичная — только при выполнении трёх условий `OverlayGate`. Полосы medium/low не зажигают ни одной — только пассивная прозрачность остаётся видимой.

## `AlertPipeline` — как событие становится оповещением

```
CallEvent / SmsEvent сохранён
        │
        ▼
captureHookFactory вызывает AlertPipeline.onCallCaptured(e) / .onSmsCaptured(e)
        │
        ▼
CorrelationOrchestrator.absorb(event) → обновлённая RiskCampaign
        │
        ▼
CampaignRiskScorer.compute(campaign, patterns, answers, sensitivity) → оценка
        │
        ▼
AlertBand.of(score)  →  CRITICAL / HIGH / MEDIUM / LOW
        │
        ▼
CampaignCooldown.canFire(campaignId, now)?  (≤2 оповещения / кампанию / 24 ч §4.4.4)
        │
        ▼
AlertDispatcher.route(band, content)
        │
        ├──► CRITICAL → AlertNotificationBuilder.full-screen + OverlayGate? → OverlayBannerActivity
        ├──► HIGH     → AlertNotificationBuilder.full-screen
        └──► MEDIUM / LOW → нет прерывающей поверхности; пассивное уведомление обновляется при следующем рефреше
```

`AlertPipeline.installInto(application)` — точка входа проводки. `AntiFraudApplication.onCreate` вызывает её один раз при старте процесса, что устанавливает `CallObserverService.captureHookFactory` и `SmsBroadcastReceiver.captureHookFactory` в зацепленные хуки, вызывающие конвейер параллельно с существующими наблюдателями.

## Содержимое оповещения и объяснимость

`AlertContent` — это data-class, рендерящийся и в уведомлении, и в activity. Несёт:

- локализуемый заголовок;
- 2–4 строки объяснения (сырые строки — никаких телефонов / доменов / тел SMS / OTP по построению);
- две подписи кнопок (`Поставить на паузу и проверить`, `Закрыть`);
- цель ссылки «Почему это оповещение» (deep-link на экран деталей кампании).

`AlertContent.init` отвергает любую строку, попадающую под:

- E.164 / 7+ цифр подряд → утечка номера телефона;
- общий синтаксис домена (`[a-z0-9-]+\.[a-z]+`) → утечка домена;
- 4–8-значный OTP;
- фрагмент тела SMS длиннее ~80 символов.

`AlertExplanationProvider.explain(campaign, patterns, …)` возвращает ≥3 причины по §23 #17 — существующий `PatternExplainer` (Этап 2) поставляет первые N причин из сработавших паттернов; `AlertExplanationProvider` добивает общими-но-правдивыми причинами из разбора оценки.

## Бюджеты задержки (§4.4.2)

Цели обязательные, не пожеланиями. Закреплены JVM-эквивалентными измерениями в тестовом слое Этапа 9; на устройстве — через `scripts/verify-alert-latency.ps1`.

| Триггер | Цель | Закрепляет |
|---|---:|---|
| Критическое решение во время активного звонка | < 2 с после того как оценка превысит 80 | `AlertLatencyTest` + `Acceptance35CriticalDuringCallTest` |
| Критическое решение по приходу SMS | < 3 с после broadcast | `AlertLatencySmsTest` + `Acceptance36CriticalOnSmsTest` |
| High при IDLE звонка или приходе SMS | < 5 с | `Acceptance37HighRiskTest` |
| Medium / low | без звука и вибрации | `Acceptance38NoAlertBelowHighTest` + `AlertBandTest` |

## Деградационные пути (§4.4.3 — *громкий* отказ)

| Отказ | Поведение |
|---|---|
| `POST_NOTIFICATIONS` отозваны (Android 13+) | Постоянный красный баннер в приложении на Home: *«Уведомления отключены — оповещения не могут срабатывать.»* Активный мониторинг помечен как отключённый. Закреплено `NotificationPermissionGateTest` + `Stage9LoudFailureBannerTest`. |
| `USE_FULL_SCREEN_INTENT` отозван (Android 14+) | Проваливаемся в heads-up `IMPORTANCE_HIGH` на `antifraud_critical`. Содержимое то же; теряется только захват экрана. Закреплено `FullScreenIntentPermissionGateTest`. |
| `SYSTEM_ALERT_WINDOW` не выдан | Overlay-баннер пропускается полностью. Full-screen всё равно срабатывает. Приложение не падает. Закреплено `OverlayDeniedFullScreenStillFiresTest`. |
| `PACKAGE_USAGE_STATS` не выдан | Падаем на грубый детектор `ActivityManager`; решение overlay-gate становится «чуть более разрешительным, чем идеал», но всё равно ограничено полосой + разрешением. |

## Граница приватности

Манифест `:feature:alerts` объявляет ровно два разрешения: `USE_FULL_SCREEN_INTENT` и `SYSTEM_ALERT_WINDOW`. `AlertsManifestBoundaryTest` закрепляет отсутствие `RECORD_AUDIO`, accessibility, default-Phone, default-SMS, `BIND_INCALL_SERVICE`, `BIND_SCREENING_SERVICE`, `CALL_PHONE`, `PROCESS_OUTGOING_CALLS`, `SEND_SMS`, `RECEIVE_MMS`, `RECEIVE_WAP_PUSH`. `Stage9PrivacyBoundarySourceScanTest` — это скан дерева исходников по `feature/alerts/src/main`, отвергающий аналитические литералы (Firebase / Crashlytics / Sentry / …) и литералы сетевых вызовов (`HttpURLConnection` / `OkHttp` / …). Путь оповещения пишет существующий `ApplicationActionLogger`; сетевых вызовов не делает.

## Карта приёмочного покрытия (§23 #35–#41)

| §23 # | Критерий | Тесты |
|---:|---|---|
| #35 | Критический во время звонка → full-screen за 2 с | `AlertLatencyTest` (JVM) + `Acceptance35CriticalDuringCallTest` (`:app`, полный конвейер) |
| #36 | Критический по SMS → full-screen за 3 с | `AlertLatencySmsTest` + `Acceptance36CriticalOnSmsTest` |
| #37 | High → full-screen-intent за 5 с | `Acceptance37HighRiskTest` |
| #38 | Low / medium → без звука и вибрации | `AlertBandTest` + `Acceptance38NoAlertBelowHighTest` |
| #39 | Overlay срабатывает только при разрешение ∧ полоса == critical ∧ релевантное foreground-приложение; при отказе — full-screen всё равно срабатывает, без падения | `OverlayGateTest` + `Acceptance39OverlayGatingTest` + `OverlayDeniedFullScreenStillFiresTest` |
| #40 | Громкий отказ: `POST_NOTIFICATIONS` отозваны → постоянный красный баннер + мониторинг отключён | `NotificationPermissionGateTest` + `Stage9LoudFailureBannerTest` + `Acceptance40LoudFailureTest` |
| #41 | Пассивный мониторинг прозрачен: уведомление foreground-сервиса остаётся видимым со счётчиками | `Acceptance41PassiveTransparencyTest` |
| §17.0.1 | Редакция приватности — никаких сырых номеров / доменов / тел / OTP | `AlertContentTest` + `CriticalAlertActivityPrivacyTest` |
| §4.4.4 | Cooldown — не более двух оповещений / кампанию / 24 ч | `CampaignCooldownTest` + `Acceptance41PassiveTransparencyTest` |
| §2.1 | Никаких новых запрещённых разрешений; никаких аналитических литералов | `AlertsManifestBoundaryTest` + `Stage9PrivacyBoundarySourceScanTest` + `Stage9MergedManifestTest` |

## Интеграция с онбордингом Этапа 8

Этап 9 поставил три помощника, которые потребляет `OnboardingSequencer` Этапа 8:

- `OnboardingPermissionSteps.nextRequiredStep(context)` возвращает следующий обязательный шаг (full-screen-intent на 14+, затем overlay) либо `null`, когда оба выданы.
- `AlertPermissionRequester.justifications` — канонический источник двух plain-language §22 строк обоснования (full-screen intent + overlay). Этап 8 зеркалит их в `app/src/main/res/values/strings.xml` побайтово.
- `AlertPermissionResultLogger.log(actionLogger, permission, granted)` — канонический writer журнала действий для этих двух разрешений. Пишет `PERMISSION_GRANTED` / `PERMISSION_DENIED` с `permission=<canonical Android permission name>`.

## Матрица OEM — проверка на устройстве

JVM-тесты эту часть не закроют. `scripts/verify-alert-latency.ps1` гонит синтетическое критическое событие через ADB и измеряет time-to-FSI на подключённом устройстве. Текущие MVP-измерения:

- **Stock Pixel (Android 14)** — < 2 с. После выдачи runtime — поведение соответствует спецификации.
- **Samsung One UI 6** — < 2 с после включения full-screen-intent в App Info > Notifications. OEM-настройку «Оптимизация батареи» нужно отключить для foreground-сервиса наблюдателя звонков; flow освобождения от оптимизации батареи Этапа 3 это уже покрывает.
- **Xiaomi MIUI / HyperOS** — full-screen на заблокированном экране требует разрешения autostart «Display pop-up windows while running in background». Шаг онбординга Этапа 3 покрывает это эмпирически; MIUI-специфичный deep-link — post-MVP, так как стабильного Intent action ОС не предоставляет.

Агрессивные kill'ы процесса на Samsung / Xiaomi / Huawei всё ещё могут остановить foreground-сервис; Этап 9 наследует ответ Этапа 3 (полагаемся на контракт foreground-сервиса `phoneCall`) и **не** добавляет wake-локов. Дух §2.1 запрещает OEM-специфичные обходы батареи.

## Открытые follow-up'ы (намеренно отложены)

- Кастомизация звука оповещения на паттерн — пост-MVP в `:feature:settings`.
- Отдельный экран «Почему это оповещение» — пост-MVP в `:feature:settings`. Этап 9 показывает ≥3 причины inline.
- Snooze heads-up за пределами 5-минутного cooldown — пост-MVP.
- Host-`ActivityResultLauncher` Этапа 8 для `OnboardingPermissionSteps.nextRequiredStep(...)`. Сейчас onboarding пишет грант через `AlertPermissionResultLogger.log(...)`, но ещё не запускает deep-link `Settings.ACTION_MANAGE_APP_USE_FULL_SCREEN_INTENT` / `ACTION_MANAGE_OVERLAY_PERMISSION` из кнопки Grant. Пользователи выдают эти разрешения из системных Настроек напрямую сегодня; runtime-шлюзы Этапа 9 обрабатывают путь «отказано» корректно.
- Измерения задержки на Huawei / non-GMS устройствах.

## Вне области этой страницы

- Pre-call screening / отклонение звонков. §2.1 это запрещает. Приложение информирует; не блокирует.
- Локализация текста уведомлений. §24 #11 — русский основной, KZ + EN добавляются пост-MVP.
- A11y-сервис для блокирующих диалогов. §2.1 запрещает accessibility-сервисы.

## Когда меняется эта страница

Обновляйте при:

- появлении новой OEM-строки в матрице;
- добавлении нового деградационного пути в permission-шлюз;
- изменении проводки `AlertPipeline` (новый источник событий, новый cooldown, …);
- добавлении нового приёмочного теста, закрепляющего один из критериев §23 #35–#41.
