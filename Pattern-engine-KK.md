# Паттерн қозғалтқышы

**Language / Тіл / Язык:** [English](Pattern-engine) · [Русский](Pattern-engine-RU) · Қазақша

---

Паттерн қозғалтқышы — қосымша науқан оқиғаларын аталған, түсіндірілетін тәуекелге айналдыратын тетік. 2-кезең толық жергілікті құбырды жеткізді; қолтаңба, синхрондау және пайдаланушы паттернінің UI-і кейінірек келеді.

> Беделді дереккөз: §6 спецификациясы + А қосымшасы. Бұл бет спецификациямен қайшы келсе, спецификация жеңеді.

## Паттерн дегеніміз не

`ScenarioPattern` — типтелген Kotlin value-объектіге парсинг жасалатын JSON-құжат. Ол ешқандай орындалатын кодты тасымалдамайды — тек матчер оқитын декларативті өрістер.

```json
{
  "patternId": "bank_security_otp_after_call_v1",
  "name": "Bank security service / OTP after a call",
  "category": "bankFraud",
  "version": "1.0.0",
  "enabled": true,
  "userCreated": false,
  "source": "system",
  "conditions": [
    { "eventType": "CallEvent", "field": "isKnownContact", "operator": "equals", "value": false, "weight": 20 },
    { "eventType": "SmsEvent",  "field": "containsCode",   "operator": "equals", "value": true,  "timeWindowHours": 24, "weight": 30 }
  ],
  "correlation": { "maxCampaignAgeDays": 14, "linkStrength": 0.9 },
  "warning": {
    "level": "high",
    "title": "Possible fraud scheme",
    "message": "An unknown call is linked with an SMS code. Do not share the code with anyone."
  },
  "recommendation": "If someone asks for an SMS code, hang up and verify by calling your bank's official number."
}
```

| Өріс | Шектер (А қосымшасы) | Ескертулер |
|---|---|---|
| `name` | 1–120 таңба | бос емес |
| `description` | ≤ 1000 таңба | қосымша |
| `version` | semver (`\d+\.\d+\.\d+`) | қатаң — `-rc1` сияқты суффикстер жоқ |
| `conditions` | ≥ 1 | бос тізім парсинг кезінде қабылданбайды |
| `condition.weight` | 0–100 | әр шартқа |
| `condition.timeWindowHours` | 1–336 (= 14 күн), берілген болса | қосымша |
| `warning.title` | 1–80 таңба | |
| `warning.message` | 1–600 таңба | |
| `correlation.maxCampaignAgeDays` | 1–14 | әдепкі 14, 14 күндік белсенді горизонтпен үйлестірілген (§11.4) |
| `correlation.linkStrength` | 0.0–1.0 | әдепкі 0.0 |
| `recommendation` | ≤ 600 таңба | қосымша |

Шектер дата-кластардың `init {}` блоктарында қолданылады. Moshi-дың рефлективті парсері мен сол `init`-блоктар бірге runtime JSON Schema валидаторын алмастырады — схеманың үшінші тарап runtime-ы жоқ.

## Операторлар (А қосымшасы)

Матчер алты оператор бойынша диспетчерлеу жасайды. Әрқайсысы оқиға түрі бойынша аксессор қайтаратын мәнді қабылдайды (Boolean, Number, String немесе өріс белгісіз болса null):

| Оператор | Тәртіп | Тип сәйкессіздігіндегі тәртіп |
|---|---|---|
| `equals` | мән-теңдік | тип сәйкессіз → false |
| `in` | тізім құрайды | `value` тізім емес → false |
| `greaterThan` / `lessThan` | `Number.toDouble()` кеңейтуінен кейінгі сандық салыстыру | екі жақтың бірі сандық емес → false |
| `contains` | жолдық `haystack.contains(needle)` | екі жақтың бірі жолдық емес → false |
| `matches` | тұрақты өрнек `Regex(pattern).matches(actual)` | actual жолдық емес немесе тұрақты өрнек жарамсыз → false |

Сәйкессіздіктер ерекше жағдай шығарудың орнына `false` қайтарады — паттерндерді интерпретациялау дизайн бойынша қателікке төзімді (§6.4: «интерпретатор кез келген белгісіз операторды немесе өрісті қабылдамауы керек»; біз мұны парсинг кезінде істейміз, ал орындау кезінде матчер кеңпейіл болып қалады).

## Оқиға түрлері

2-кезең 1-кезең деректерді қазірдің өзінде өндіретін төрт оқиға түріне арналған интерпретаторларды жеткізеді. А қосымшасының қалған үш түрі JSON-да танылады, бірақ **парсинг кезінде қабылданбайды**, осылайша оларға сілтейтін жүктелген паттерн үнсіз елемеуге ұшырамайды.

| Оқиға түрі | Интерпретатор жеткізілген бе? | Матчер шешетін өрістер |
|---|---|---|
| `CallEvent` | иә | `isKnownContact`, `isRepeated`, `direction`, `durationSec`, `simSlot` |
| `SmsEvent` | иә | `containsCode`, `containsLink`, `containsFinancialKeyword`, `containsSecurityKeyword`, `smsCategory`, `simSlot` |
| `WebEvent` | иә | `domainDisplayLocal`, `isNewDomain`, `domainStatus`, `webRiskScore` |
| `UserAnswerEvent` | иә | `questionCode`, `answerCode` |
| `ContactEvent`, `ManualEvent`, `PatternEvent` | жоқ — парсинг қабылдамайды | кейінгі кезеңдерде келеді |

Енумдар өздерінің `.name`-і арқылы беріледі (мысалы, `"INCOMING"`, `"OTP"`, `"NEW"`), сонда JSON `value` жолмен сәйкес келе алады. Белгісіз өрістер аксессордан `null` қайтарады, бағалаушы оны `false` ретінде қабылдайды.

## Сәйкестендіру семантикасы

`PatternMatcher.match(pattern, events): MatchResult` — бір паттернді науқан оқиғаларына қарсы өткізеді.

- **Шарттардың AND-ы.** Әр шарт кіріс тізімінен кемінде бір сәйкес оқиға табуы керек.
- **Өшірілген паттерндер ешқашан іске қосылмайды.** Acceptance §23 #14.
- **Уақыт терезесі бойынша скоуптау.** Шартта `timeWindowHours` болса, матчер тек кіріс тізіміндегі *ең соңғы* оқиғадан осы терезе ішіндегі `occurredAt`-ы бар оқиғаларды қарастырады. Шекара қосады (ең жаңасынан дәл N сағат бұрынғы оқиға терезеде болады).
- **Салмақ жинақталуының шегі.** Іске қосылған салмақ — бұл іске қосылған шарттар салмақтарының қосындысы, **60**-пен шектелген (`MatchResult.PATTERN_RISK_CAP`) — `:core:scoring`-тегі `PatternRisk` қолданатын дәл сол шек (§11.1 / §11.4).
- **Шартқа бірінші сәйкестік.** Матчер әр шартты қанағаттандыратын бірінші оқиғаны `triggeringEventIds`-ке шарттар жарияланған тәртіппен жазады. Түсіндіруші осы тізімді пайдаланады.

`BatchPatternMatcher.matchAll(patterns, events)` кіріс тәртібіндегі әр паттернге бір `MatchResult` қайтарады. `BatchPatternMatcher.triggeredWeights(...)` сәйкес келген паттерндерге сүзеді және олардың салмақтарын қайтарады — `CampaignRiskScorer.compute(..., triggeredPatternWeights = ...)` қазірден қабылдайтын пішін.

## Түсіндіру беті (§14)

§14.1 бойынша: *әрбір ескерту себепті түсіндіруі тиіс, кемінде үш нақты себепті немесе барлық қолжетімді себептерді (қайсысы аз болса) тізіп беруі керек.*

`PatternExplainer.explain(matches)` сәйкес келген паттерндерге сүзілген `(pattern, MatchResult)` жұптарын тұтынып, `Explanation` шығарады:

- `level` — іске қосылған паттерндер арасындағы максималды `WarningLevel` (`MEDIUM < HIGH < CRITICAL`).
- `reasons` — `ConditionPhraser` өндірген, мәтін бойынша дедуплицияланған, реттелген әр шарттың тіркестер тізімі.
- Себептер саны = `min(targetMin, totalTriggeredConditions)`, мұндағы `targetMin = 3`. Сәйкес келген жиын ішінде 3-тен аз шарт іске қосылса, барлық қолжетімді себептер шығарылады.

`ConditionPhraser` — әр `(eventType, field, operator, value)` кортежі адамға арналған ағылшын тілінде нені білдіретіндігінің жалғыз ақиқат көзі. Тіркестер әдейі қысқа және локальге бейтарап; §17 UI кейіннен локализацияланған тұжырымдарды ауыстыруы мүмкін.

## Паттерн күйі

Паттернді жеке-жеке қосу/өшіру `pattern_state` Room кестесінде сақталады (схема v2, 2-кезең):

| Бағана | Тип | Ескертулер |
|---|---|---|
| `pattern_id` | TEXT PRIMARY KEY | `ScenarioPattern.patternId.value`-ге сәйкес келеді |
| `enabled` | INTEGER NOT NULL | seed әдепкісін қайта анықтайды |
| `updated_at` | TEXT NOT NULL | ISO-8601 `Instant` |

`PatternStateRepository` `isEnabled(patternId, default)`, `setEnabled(patternId, enabled, at)` және `resetToDefaults()` ұсынады. Қайта орнату қайта анықтаулар кестесін тазалайды, сондықтан кейінгі оқулар seed JSON-ның `enabled` өрісіне қайтады. `Repositories.wipeAll()` оқиға кестелерімен бірге `pattern_state`-ті тазалайды; сақтау мерзімі бойынша тазалаушы (1-кезең) бұл кестеге **тимейді** — қайта анықтаулар 30 күндік сақтау мерзімінен аман қалады.

## Seed-каталогы

APK ішінде `core/patterns/src/main/resources/patterns/seed/` жолы бойынша бес жүйелік паттерн жеткізіледі:

| `patternId` | Санат | Ескерту деңгейі | Триггер эскизі |
|---|---|---|---|
| `bank_security_otp_after_call_v1` | bankFraud | high | белгісіз қоңырау + 24 сағ ішінде кодпен SMS |
| `unknown_call_then_link_sms_v1` | deliveryScam | high | белгісіз қоңырау + 24 сағ ішінде сілтеме бар SMS |
| `authority_spoof_call_v1` | authoritySpoof | high | белгісіз қоңырау + пайдаланушы Q1-ге («қоңырау шалушы өзін банк немесе мемлекеттік орган қызметкеріміз деп таныстырды») YES жауап береді |
| `new_lookalike_domain_visit_v1` | bankFraud | high | жаңа доменге кіру + домен ірі қазақстандық банктерге қарсы regex-ке сәйкес келеді (5-кезеңнің Левенштейн ұқсастық тексеруі келгенше — толтырғыш) |
| `multistage_pressure_campaign_v1` | unknownSocialEngineering | critical | белгісіз қоңырау + пайдаланушы Q3-ге («қазір әрекет етуді сұрады») YES жауап береді |

`SeedPatternLoader.load()` оларды classpath-тан оқиды (`Class.getResourceAsStream`), осылайша юнит-тестілер Android контексінсіз орындалады. Тізім компиляция уақытында бекітілген; жүктеп алынатын паттерндер 6-кезең синхрондау арнасы арқылы келеді.

## Оркестраторға қосу

`CorrelationOrchestrator` `patternProvider: () -> List<ScenarioPattern>` қабылдайды (бұл маңызды емес шақырушылар үшін әдепкі `null`). Әр `absorb()` сайын ол `BatchPatternMatcher.triggeredWeights(patternProvider(), campaignEvents)` арқылы іске қосылған салмақтарды есептеп, оларды `CampaignRiskScorer.compute(..., triggeredPatternWeights = ...)`-ке береді. Нәтижелі `Outcome` іске қосылған салмақтарды тасымалдайды, осылайша `:app` статус экраны үшін `Explanation` құра алады.

`StatusViewModel` қосылған паттерндер тізімін runtime-да құрады: `SeedPatternLoader.load().map { p -> p.copy(enabled = repos.patternState.isEnabled(p.patternId.value, default = p.enabled)) }`. Бұл лямбданы оркестратор шақырады; Баптаулар арқылы пайдаланушы өзгерістері (8-кезең) келесі демо-жүгірісте көрінеді.

## Кейінге қалдырылғандар

- **Паттерн қолтаңбасын тексеру** (§6.4 + §7.4) — `:core:crypto` (Ed25519 тексеруі) синхрондау арнасымен бірге 6-кезеңде келеді. In-APK seed-паттерндер қолтаңбаланған APK-ның бөлігі ретінде сенімді; жүктеп алынатын паттерндер синхрондау келгенде қолтаңба тексеруін талап етеді.
- **Синхрондау арнасы** (§7) — тек жүктеп алу HTTPS-клиенті, қолтаңбаланған паттерн пакеттері, кері қайтару семантикасы. [Жаңарту пакеттері және қолтаңба](Update-packages-and-signing-KK) бетін қараңыз.
- **Пайдаланушы паттернінің шебері** (§17.3, §19.17) — пост-MVP. MVP пайдаланушысы жүйелік паттерндерді қосып/өшіріп, әдепкіге қайтара алады; жаңа паттерндерді жасай алмайды.
- **«Қолтаңбаланған паттерн» индикаторы** UI-де — 6-кезең / 8-кезең.
- **`ContactEvent`, `ManualEvent`, `PatternEvent` интерпретаторлары** — парсер бұл түрлерді enum мәндері ретінде қазірден қабылдайды, бірақ оларға сілтейтін паттерндерді қабылдамайды, осылайша оларды үнсіз елемеу мүмкін емес. Интерпретаторлар тиісті сигнал көзі жеткізілгенде келеді.
- **Левенштейн ұқсас домен детекторы** — 5-кезең (веб-арна) жеткізілгенде `new_lookalike_domain_visit_v1`-дегі толтырғыш regex-ті алмастырады.

## Қабылдау тестілерінің қамтуы

§23 критерийлері 2-кезең тестілерімен `:app/src/test/kotlin/com/qalqan/antifraud/acceptance/` ішінде дәлелденген:

- **#12** — `PatternMatchAcceptanceTest`: жүйелік паттерн мысал тізбегімен сәйкес келіп, күтілетін ескерту шығарады.
- **#14** — `DisabledPatternAcceptanceTest`: өшірілген паттерн скорингке үлес қоспайды.
- **#17** — `ExplainabilityAcceptanceTest`: әр ескерту ≥3 нақты себепті көрсетеді (немесе аз болса барлық қолжетімдіні).

§6.4 парсинг кезіндегі қауіпсіздік тексерісі `core/patterns/src/test/kotlin/.../PatternSecurityTest.kt`-те тұрады: парсер белгісіз операторларды қабылдамайды (мысалы, `"operator": "exec"`); JSON жоғарғы деңгей белгісіз өрістері үнсіз еленбейді, бірақ типтелген `ScenarioPattern`-де құрылымдық тұрғыдан қол жеткізілмейді.
