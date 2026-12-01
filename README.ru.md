# storelingo

ИИ-локализация карточек Google Play и App Store. Работает с метаданными fastlane — сам fastlane не нужен.

[![npm](https://img.shields.io/npm/v/storelingo)](https://www.npmjs.com/package/storelingo) [![CI](https://github.com/Alisher23/storelingo/actions/workflows/ci.yml/badge.svg)](https://github.com/Alisher23/storelingo/actions/workflows/ci.yml) [![GitHub Marketplace](https://img.shields.io/badge/Marketplace-storelingo-blue?logo=github)](https://github.com/marketplace/actions/storelingo)

> Статус: ранняя версия. Покрыт автотестами на Windows, macOS и Linux, но ещё мало проверялся на реальных аккаунтах магазинов. Начните с `pull` и `push --dry-run`, а если что-то не так — [откройте issue](https://github.com/Alisher23/storelingo/issues).

[English version](README.md)

## Зачем

- **Лимиты магазинов соблюдаются.** У каждого поля есть лимит символов (считаются кодовые точки Unicode). Если перевод длиннее, storelingo просит модель сократить его, до 2 раз. Текст никогда не обрезается механически; если он всё равно не помещается, файл не пишется, а в отчёте будет ошибка.
- **Ключевые слова локализуются под поиск, а не переводятся дословно.** Ключевые слова App Store подбираются так, как ищут люди на целевом рынке, затем нормализуются (через запятую, без пробелов, без дублей, без слов из названия и подзаголовка).
- **Ручные правки защищены.** Если вы отредактировали переведённый файл руками, storelingo это заметит и пропустит его (перезаписать можно через `--force`).
- **Инкрементально.** Lock-файл помнит, что уже переведено, поэтому в модель уходят только изменившиеся поля.
- **Своя модель.** Claude (по умолчанию) или любой OpenAI-совместимый endpoint, включая локальный Ollama.

## Быстрый старт

```bash
npx storelingo init
export ANTHROPIC_API_KEY=sk-ant-...
npx storelingo translate
git diff
npx storelingo check
```

`init` задаёт несколько вопросов и создаёт `storelingo.config.json` и папки fastlane. Положите исходные тексты в эти папки и запустите `translate`. Проверьте результат через `git diff` и закоммитьте `storelingo.lock.json` вместе с переводами.

Требуется Node.js >= 22.13. Чтобы зафиксировать версию для команды, добавьте storelingo в проект: `npm install --save-dev storelingo`. Для запуска в CI есть [GitHub Action](https://github.com/Alisher23/storelingo/blob/main/docs/github-action.ru.md).

## Пример

Настоящий запуск на приложении с временем намаза для Кыргызстана: страница написана на русском и переведена на кыргызский, узбекский и английский (14 полей, около 10 000 токенов).

Короткое описание Google Play, лимит 80 символов:

| Локаль | Текст | Длина |
|---|---|---|
| `ru-RU` (исходник) | Время намаза по ДУМК, виджеты, экран блокировки, Коран с таджвидом и кыбла | 74 |
| `ky-KG` | КМДБ боюнча намаз убактысы, виджеттер, кулпу экраны, тажвиддүү Куран, кыбыла | 76 |
| `uz` | QMDI boʻyicha namoz vaqtlari, vidjetlar, qulf ekrani, tajvidli Qurʼon va qibla | 78 |
| `en-US` | Muftiyat prayer times, widgets, lock screen, Quran with tajweed & qibla | 71 |

Название организации стало принятой в каждом языке аббревиатурой (ДУМК → КМДБ → QMDI → Muftiyat), и каждая строка уложилась в лимит.

Ключевые слова App Store подбираются под поиск, а не переводятся. Русские `намаз,азан,коран,кыбла,…` превратились в:

```
namaz,adhan,azan,athan,mosque,dua,tasbih,islamic,ramadan,muslim,tajweed,kyrgyzstan,bishkek,osh
```

Сюда вошли варианты написания, которые люди действительно ищут (`adhan`, `azan`, `athan`), а слов prayer, quran и qibla нет: они уже есть в английском названии («…: Prayer Times») и подзаголовке («Salah, Quran & Qibla»), которые Apple и так учитывает в поиске.

```
$ npx storelingo translate
warning: App Store does not support ky; skipped
warning: App Store does not support uz; skipped
Translated 14 fields; unchanged 0; edited manually 0; unsupported locales 2; failed 0. Tokens: 5725 in / 4656 out.
```

## Структура папок

storelingo читает и пишет стандартные деревья fastlane (пути меняются через `paths`):

```
fastlane/metadata/android/          # Google Play (fastlane supply)
  en-US/
    title.txt
    short_description.txt
    full_description.txt
    video.txt                       # не переводится
    changelogs/<versionCode>.txt
  ru-RU/ ...

fastlane/metadata/                  # App Store (fastlane deliver)
  en-US/
    name.txt
    subtitle.txt
    description.txt
    keywords.txt
    promotional_text.txt
    release_notes.txt
    marketing_url.txt               # ссылки не переводятся
    support_url.txt
    privacy_url.txt
  ru/ ...
```

Папки `android`, `default`, `review_information` и `trade_representative_contact_information` внутри `fastlane/metadata` не считаются локалями App Store. Файлы пишутся в UTF-8 без BOM с переводами строк `\n` (переводы строк в ответе модели нормализуются до записи); завершающий перевод строки берётся из исходника.

Пути к метаданным и `storelingo.lock.json` считаются от текущей папки, поэтому запускайте storelingo из корня проекта. `paths.play` и `paths.appstore` обязаны оставаться внутри проекта: абсолютные пути и выход через `..` отклоняются с ошибкой конфигурации (код выхода 2). storelingo также не следует по символическим ссылкам в папках метаданных и для lock-файла (код выхода 2), потому что конфиг и эти файлы могут прийти из чужого репозитория.

Для Google Play переводится самый свежий changelog (с наибольшим номером версии) исходной локали.

## Конфигурация

`storelingo.config.json` в корне проекта:

```json
{
  "sourceLocale": "en-US",
  "targetLocales": ["ru", "de", "tr", "ar", "uz"],
  "stores": {
    "play": { "packageName": "com.example.app" },
    "appstore": { "appId": "1234567890" }
  },
  "translator": {
    "provider": "anthropic",
    "model": "claude-opus-5-5",
    "effort": "medium",
    "concurrency": 4
  },
  "context": "Prayer times and Quran app for Muslims in Central Asia.",
  "glossary": {
    "doNotTranslate": ["Quran Widgets"],
    "terms": { "ru": { "prayer": "намаз" } }
  },
  "paths": {}
}
```

| Ключ | Обязателен | Описание |
|---|---|---|
| `sourceLocale` | да | Код локали storelingo для исходных текстов, например `en-US`. |
| `targetLocales` | да | Непустой список кодов локалей storelingo, на которые переводить, без повторов. |
| `stores.play.packageName` | нужен хотя бы один магазин | Включает Google Play. |
| `stores.appstore` | нужен хотя бы один магазин | Включает App Store. Для `translate` и `check` достаточно `{}`, даже если приложения ещё нет в App Store Connect. |
| `stores.appstore.appId` | для `pull` / `push` | Числовой Apple ID приложения (App Store Connect → App Information). |
| `stores.appstore.platform` | нет (по умолчанию `IOS`) | `IOS`, `MAC_OS`, `TV_OS` или `VISION_OS`: платформа, с версией которой работает storelingo. |
| `translator.provider` | да | `anthropic` или `openai-compatible`. |
| `translator.model` | `anthropic`: нет (по умолчанию `claude-opus-5-5`); `openai-compatible`: да | Название модели. |
| `translator.effort` | нет, только `anthropic` | `low`, `medium` (по умолчанию), `high`, `xhigh` или `max`. |
| `translator.baseUrl` | только `openai-compatible` | Базовый URL API. Должен быть `https://`, кроме `localhost`, `127.0.0.1` и `[::1]`. |
| `translator.concurrency` | нет (по умолчанию `4`) | Сколько локалей переводить параллельно, от 1 до 16. |
| `context` | нет | Короткое описание приложения; добавляется в каждый запрос. |
| `glossary.doNotTranslate` | нет | Термины, которые остаются без изменений (названия брендов). |
| `glossary.terms` | нет | Предпочитаемые переводы по целевым локалям: `{ "<локаль>": { "<исходный термин>": "<перевод>" } }`. |
| `paths.play` | нет | Корень метаданных Play (по умолчанию `fastlane/metadata/android`). Относительный путь внутри проекта. |
| `paths.appstore` | нет | Корень метаданных App Store (по умолчанию `fastlane/metadata`). Относительный путь внутри проекта. |

Неизвестные ключи отклоняются, поэтому опечатка вроде `glossary.doNotTranslte` будет показана как ошибка, а не молча проигнорирована.

### Переводчики и API-ключи

Ключи берутся только из переменных окружения. Они никогда не попадают в конфиг, lock-файл и логи.

| Переменная | Для чего |
|---|---|
| `ANTHROPIC_API_KEY` | Claude (`provider: "anthropic"`). |
| `OPENAI_API_KEY` | OpenAI-совместимый провайдер, **только** если хост в `baseUrl` — `api.openai.com`. |
| `STORELINGO_TRANSLATOR_API_KEY` | Любой другой OpenAI-совместимый хост (OpenRouter, endpoint Gemini и т.д.). |
| `STORELINGO_TRANSLATOR_API_HOST` | Хост, к которому разрешено обращаться OpenAI-совместимому провайдеру. Обязателен для любого нелокального хоста, кроме `api.openai.com`, даже без ключа; единственный хост, который получает `STORELINGO_TRANSLATOR_API_KEY`. |
| `STORELINGO_PLAY_SERVICE_ACCOUNT` | `pull` / `push` для Google Play: путь к JSON-ключу сервисного аккаунта или сам JSON. См. [Google Play](#google-play). |
| `STORELINGO_ASC_ISSUER_ID` | `pull` / `push` для App Store: Issuer ID командного API-ключа App Store Connect. См. [App Store](#app-store). |
| `STORELINGO_ASC_KEY_ID` | `pull` / `push` для App Store: Key ID этого ключа. |
| `STORELINGO_ASC_PRIVATE_KEY` | `pull` / `push` для App Store: путь к закрытому ключу `.p8` или его содержимое (последовательности `\n` буквально принимаются как переводы строк). |

Правила для `openai-compatible`:

- `api.openai.com`: используется `OPENAI_API_KEY`; другие переменные не нужны.
- Любой другой нелокальный хост: `STORELINGO_TRANSLATOR_API_HOST` обязан совпадать с именем хоста из `baseUrl`, **даже если ключ не задан**; иначе storelingo остановится с ошибкой конфигурации (код выхода 2) и ничего не отправит. `STORELINGO_TRANSLATOR_API_KEY`, если задан, отправляется только на этот хост.
- Локальные серверы (`localhost`, `127.0.0.1`, `[::1]`, например Ollama): переменные не нужны. `STORELINGO_TRANSLATOR_API_KEY` отправляется на локальный сервер, только если `STORELINGO_TRANSLATOR_API_HOST` указывает на него; если ключ задан, а хост не совпадает, storelingo остановится с ошибкой конфигурации.
- `baseUrl` обязан быть `https://`; обычный `http://` разрешён только для `localhost`, `127.0.0.1` и `[::1]`. Другие схемы (`file:`, `data:` и т.п.) отклоняются.

Зачем это нужно: `storelingo.config.json` может прийти из чужого репозитория. Без таких правил вредоносный конфиг мог бы указать `baseUrl` на свой сервер и собрать любой API-ключ из вашего окружения или ещё не опубликованные тексты листинга. Запросы и ключи уходят только на тот хост, который вы явно разрешили.

OpenRouter:

```json
{
  "translator": {
    "provider": "openai-compatible",
    "baseUrl": "https://openrouter.ai/api/v1",
    "model": "anthropic/claude-sonnet-5-5"
  }
}
```

```bash
export STORELINGO_TRANSLATOR_API_KEY=sk-or-...
export STORELINGO_TRANSLATOR_API_HOST=openrouter.ai
npx storelingo translate
```

Локальный Ollama (без ключа):

```json
{
  "translator": {
    "provider": "openai-compatible",
    "baseUrl": "http://localhost:11434/v1",
    "model": "qwen3:32b"
  }
}
```

## Команды

```
storelingo [--config <path>] [--verbose] [--no-color] <command>
```

| Команда | Что делает |
|---|---|
| `init [--force]` | Интерактивная настройка: создаёт `storelingo.config.json` и папки fastlane. `--force` перезаписывает существующий конфиг. |
| `translate [--locale <code...>] [--force]` | Переводит изменившиеся поля на целевые локали. `--locale` ограничивает запуск частью `targetLocales`. `--force` переводит всё заново, включая файлы, которые вы правили руками. |
| `check` | Офлайн-проверка: лимиты символов, отсутствующие обязательные поля, формат ключевых слов. API не вызывает. |
| `pull [--store <store>] [--force]` | Скачивает текущие тексты из магазина в папки fastlane. Локальные файлы, отличающиеся от магазина, остаются нетронутыми, если не указан `--force`. Магазин не меняет. |
| `push [--store <store>] [--dry-run] [--yes]` | Запускает `check`, показывает diff с живой карточкой и после подтверждения загружает. `--dry-run` только показывает diff. Вне терминала нужен `--yes` или `--dry-run`. |

`--store` принимает `play` или `appstore`. Без него `pull` и `push` обрабатывают все настроенные магазины: сначала Google Play, затем App Store, у каждого свой diff и своё подтверждение. С `--store` магазин должен быть настроен (`stores.play` или `stores.appstore`), иначе команда останавливается с ошибкой конфигурации.

Глобальные флаги: `--config <path>` (по умолчанию `storelingo.config.json`), `--verbose` (отладочный вывод), `--no-color`, `--version`, `--help`.

Коды выхода:

| Код | Значение |
|---|---|
| `0` | Успех. |
| `1` | `check` нашёл ошибки, часть переводов не удалась, `push` заблокирован ошибками `check` или проблемой карточки, либо произошла ошибка во время работы (например, исходная локаль не поддерживается одним из магазинов, файл не удалось прочитать или записать, Google Play отказал в доступе (`E_AUTH_PLAY`), изменения уже на проверке (`E_IN_REVIEW`), App Store Connect отказал в доступе (`E_AUTH_ASC`), для изменений нет редактируемой версии App Store (`E_NO_EDITABLE_VERSION`) или API магазина вернул ошибку (`E_STORE`)). |
| `2` | Неверное использование или конфиг: неверный флаг, `--locale` вне `targetLocales`, нет или некорректный конфиг, `paths` за пределами проекта, символическая ссылка в папках метаданных или на месте lock-файла, повреждённый lock-файл, нет API-ключа или хост `baseUrl` не разрешён через `STORELINGO_TRANSLATOR_API_HOST`, нет или некорректен `STORELINGO_PLAY_SERVICE_ACCOUNT`, нет или некорректны `STORELINGO_ASC_ISSUER_ID`, `STORELINGO_ASC_KEY_ID` или `STORELINGO_ASC_PRIVATE_KEY`, ответ 404 Google Play или App Store («app not found or not accessible»), значение `--store`, отличное от `play` и `appstore`, `--store` для ненастроенного магазина, либо `push` без `--yes` вне терминала. |

## Google Play

`pull` и `push` работают через Google Play Android Publisher API от имени сервисного аккаунта. Один раз выполните [руководство по настройке Google Play](https://github.com/Alisher23/storelingo/blob/main/docs/google-play-setup.ru.md) (проект Google Cloud, ключ сервисного аккаунта, доступ в Play Console), затем:

```bash
export STORELINGO_PLAY_SERVICE_ACCOUNT=/path/to/play-service-account.json
npx storelingo pull
npx storelingo translate
npx storelingo check
npx storelingo push --dry-run
npx storelingo push
```

Как это работает:

- `push` проверяет конфиг, `--store` и правило про терминал (вне терминала нужен `--yes` или `--dry-run`) до любых сетевых запросов. Затем запускает `check` и останавливается при ошибках (код выхода 1).
- Одна правка (edit) Play на один `push`: все изменённые карточки загружаются и фиксируются вместе. Фиксация идёт с `changesInReviewBehavior=ERROR_IF_IN_REVIEW`, поэтому изменения, уже находящиеся на проверке, никогда не отменяются; если они есть, `push` останавливается с `E_IN_REVIEW` (код выхода 1) и ничего не меняет.
- Если последний запрос фиксации не получил внятного ответа (сетевая ошибка, тайм-аут или ответ HTTP 429/5xx), storelingo сообщает «commit status is unknown». Проверьте Play Console или запустите `push --dry-run`, чтобы увидеть, совпадает ли карточка с вашими файлами.
- Google проверяет изменения карточки перед публикацией.
- Список изменений (release notes) пока не загружается; используйте для него `fastlane supply`.
- Языки, которые есть только в Google Play, никогда не удаляются. Для нового языка нужны `title`, `short_description` и `full_description`.
- `pull` ничего не фиксирует в магазине и не трогает `storelingo.lock.json`. У скачанных переводов нет записи в lock-файле, поэтому `translate` считает их ручными правками и пропускает; переведите их заново через `translate --force` (можно с `--locale`).
- Ключ сервисного аккаунта читается только из `STORELINGO_PLAY_SERVICE_ACCOUNT` (путь или сам JSON). Токены запрашиваются на фиксированном адресе Google; `token_uri` из файла ключа игнорируется.

## App Store

`pull` и `push` работают через API App Store Connect с командным API-ключом. Один раз выполните [руководство по настройке App Store](https://github.com/Alisher23/storelingo/blob/main/docs/app-store-setup.ru.md) (API-ключ с ролью App Manager, Apple ID приложения), затем:

```bash
export STORELINGO_ASC_ISSUER_ID=...
export STORELINGO_ASC_KEY_ID=...
export STORELINGO_ASC_PRIVATE_KEY=/path/to/AuthKey_XXXXXXXXXX.p8
npx storelingo pull --store appstore
npx storelingo translate
npx storelingo check
npx storelingo push --store appstore --dry-run
npx storelingo push --store appstore
```

Как это работает:

- **Не атомарно.** У API нет транзакций. `push` сначала считает весь diff, затем применяет его по одному языку. Если запрос падает посреди работы, уже применённые языки остаются применёнными; ошибка перечисляет три группы («already applied: ...; failed (may be partly applied): ...; not attempted: ...»; «none», если группа пуста; язык со сбоем может быть применён частично, например app info обновлён, а версия нет) и предлагает повторить `storelingo push`. Это сообщение появляется при любом сбое обновления App Store, в том числе на первом языке. Отправляются только изменённые поля. Повторный запуск безопасен в любом случае: он заново читает магазин и отправляет только то, что ещё отличается.
- **Поля идут в тот ресурс, который может их принять.** `name`, `subtitle` и `privacy_url` идут в редактируемый app info. `description`, `keywords`, `release_notes`, `marketing_url` и `support_url` идут в редактируемую версию. `promotional_text` идёт в редактируемую версию, а если её нет, в живую. Версия редактируема в состояниях `PREPARE_FOR_SUBMISSION`, `DEVELOPER_REJECTED`, `REJECTED` или `METADATA_REJECTED` (app info: первые три); живая означает `READY_FOR_DISTRIBUTION`. `pull` читает редактируемые ресурсы, если они есть, иначе живые.
- **Пропущенные строки.** Изменение, которому некуда попасть, не отправляется никогда. В diff оно показано как `<locale>/<field>: skipped (<причина>)`, где причина: «no editable version in App Store Connect», «no editable app info in App Store Connect» или «Apple shows release notes only for updates» (для первой версии приложения release notes не отправляются), а в начале `push` печатает примечание. Если пропущены все изменения, `push` печатает пропущенные строки и останавливается с `E_NO_EDITABLE_VERSION` (код выхода 1, в том числе с `--dry-run`): создайте новую версию в App Store Connect и повторите. Без новой версии можно изменить только промо-текст, и на живой версии он вступает в силу сразу; остальное выходит вместе с версией, которую вы готовите.
- **Новым языкам** локально нужны `name`, `description` и `keywords`, а также и редактируемый app info, и редактируемая версия.
- Запрос, создающий локализацию, никогда не повторяется. Если он не получил внятного ответа, storelingo сообщает `E_STORE` «status is unknown»; запустите `push --dry-run`, чтобы увидеть, создана ли она.
- storelingo никогда не отправляет ничего на ревью, не удаляет языки и не трогает цены, билды, скриншоты и категории.
- Ключ читается только из переменных `STORELINGO_ASC_*` и никогда не попадает в логи и сообщения об ошибках. Не добавляйте `.p8` в git (`init` дописывает `*.p8` в `.gitignore`).

## GitHub Action

Запускайте storelingo в CI через `uses: Alisher23/storelingo@v0.5.1` (закрепляйте релизный тег или SHA коммита). Он может переводить при push и коммитить результат либо только запускать офлайн-проверку `check` в pull request'ах без секретов. Workflow, параметры и заметки по безопасности смотрите в [руководстве по GitHub Action](https://github.com/Alisher23/storelingo/blob/main/docs/github-action.ru.md).

## Как работает перевод

1. Для каждого магазина и целевой локали storelingo решает по каждому полю: пропустить, если исходник пуст или отсутствует; перевести, если целевой файл отсутствует или пуст (только пробелы); пропустить, если вы правили переведённый файл руками; пропустить, если исходник не изменился с прошлого запуска; иначе перевести.
2. Один запрос на магазин и локаль несёт все выбранные поля вместе с `context`, списком `doNotTranslate`, `terms` этой локали и лимитом каждого поля. В запросе просят естественный, идиоматичный текст и сохранение переносов строк и маркированных списков.
3. JSON-ответ проверяется; невалидный ответ повторяется один раз.
4. Поле длиннее лимита отправляется на сокращение, максимум 2 раза. Если оно всё ещё не помещается, для этого поля ничего не пишется, а в отчёте будет ошибка.
5. `keywords` App Store нормализуются кодом после ответа: trim, через запятую без пробелов, без дублей, без слов из названия и подзаголовка (только что переведённых или текущих `name.txt` / `subtitle.txt` локали, если они в этом запуске не переводятся).
6. Переводы записываются в папки fastlane. `storelingo.lock.json` хранит хэши исходника и записанного результата. Целевой файл, чей хэш не совпал с lock-файлом, считается отредактированным вами и пропускается, если не указан `--force`. Lock пишется атомарно после каждого поля; коммитьте его в git.
7. Запуск продолжается после отдельных сбоев. В конце storelingo печатает сводку (переведено, без изменений, правлено вручную, не поддерживается, ошибки, токены) и завершается с кодом 1, если что-то не удалось. Успешные поля уже сохранены.

## Коды локалей

В `sourceLocale` и `targetLocales` storelingo использует собственные коды локалей (например `ru`, `de`, `es-419`, `zh-Hans`) и сам сопоставляет их с кодами каждого магазина: `ru` — это `ru-RU` в Google Play и `ru` в App Store, `es-419` — `es-MX` в App Store, `zh-Hans` — `zh-CN` в Google Play. Папки fastlane используют коды магазинов.

Некоторые языки есть только в одном магазине. Например, `ky` (киргизский), `kk` (казахский) и `uz` (узбекский) есть только в Google Play. Если магазин не поддерживает целевую локаль, она пропускается для этого магазина с предупреждением и учитывается как «не поддерживается» в сводке; второй магазин переводится как обычно. Исходная локаль должна поддерживаться каждым настроенным магазином.

## Стоимость

Модель по умолчанию — `claude-opus-5-5` с `effort: "medium"`. Для более дешёвых запусков укажите в блоке `translator` `"model": "claude-sonnet-5-5"` или `"claude-haiku-5-5"`. Отправляются только изменившиеся поля, поэтому повторные запуски небольшие. После каждого запуска печатаются суммы входных и выходных токенов, по ним можно прикинуть стоимость по прайсу вашего провайдера.

## Поддерживаемые языки

Сгенерировано из `src/locales/table.ts`. «—» значит, что магазин этот язык не поддерживает.

| Код | Язык (English) | Google Play | App Store |
|---|---|---|---|
| `ar` | Arabic | `ar` | `ar-SA` |
| `az` | Azerbaijani | `az-AZ` | — |
| `ca` | Catalan | `ca` | `ca` |
| `cs` | Czech | `cs-CZ` | `cs` |
| `da` | Danish | `da-DK` | `da` |
| `de` | German | `de-DE` | `de-DE` |
| `el` | Greek | `el-GR` | `el` |
| `en-AU` | English (Australia) | `en-AU` | `en-AU` |
| `en-CA` | English (Canada) | `en-CA` | `en-CA` |
| `en-GB` | English (United Kingdom) | `en-GB` | `en-GB` |
| `en-US` | English (United States) | `en-US` | `en-US` |
| `es-ES` | Spanish (Spain) | `es-ES` | `es-ES` |
| `es-419` | Spanish (Latin America) | `es-419` | `es-MX` |
| `fa` | Persian | `fa` | — |
| `fi` | Finnish | `fi-FI` | `fi` |
| `fr-CA` | French (Canada) | `fr-CA` | `fr-CA` |
| `fr-FR` | French (France) | `fr-FR` | `fr-FR` |
| `he` | Hebrew | `iw-IL` | `he` |
| `hi` | Hindi | `hi-IN` | `hi` |
| `hr` | Croatian | `hr` | `hr` |
| `hu` | Hungarian | `hu-HU` | `hu` |
| `id` | Indonesian | `id` | `id` |
| `it` | Italian | `it-IT` | `it` |
| `ja` | Japanese | `ja-JP` | `ja` |
| `kk` | Kazakh | `kk` | — |
| `ko` | Korean | `ko-KR` | `ko` |
| `ky` | Kyrgyz | `ky-KG` | — |
| `ms` | Malay | `ms` | `ms` |
| `nl` | Dutch | `nl-NL` | `nl-NL` |
| `no` | Norwegian | `no-NO` | `no` |
| `pl` | Polish | `pl-PL` | `pl` |
| `pt-BR` | Portuguese (Brazil) | `pt-BR` | `pt-BR` |
| `pt-PT` | Portuguese (Portugal) | `pt-PT` | `pt-PT` |
| `ro` | Romanian | `ro` | `ro` |
| `ru` | Russian | `ru-RU` | `ru` |
| `sk` | Slovak | `sk` | `sk` |
| `sv` | Swedish | `sv-SE` | `sv` |
| `th` | Thai | `th` | `th` |
| `tr` | Turkish | `tr-TR` | `tr` |
| `uk` | Ukrainian | `uk` | `uk` |
| `uz` | Uzbek | `uz` | — |
| `vi` | Vietnamese | `vi` | `vi` |
| `zh-Hans` | Chinese (Simplified) | `zh-CN` | `zh-Hans` |
| `zh-Hant` | Chinese (Traditional) | `zh-TW` | `zh-Hant` |

## Планы

- v0.2 (готово): Google Play `pull` / `push`
- v0.3 (готово): App Store `pull` / `push`
- v0.4 (готово): GitHub Action
- Позже: скриншоты, RuStore, Huawei AppGallery

## Участие в проекте

См. [CONTRIBUTING.md](https://github.com/Alisher23/storelingo/blob/main/CONTRIBUTING.md). Чтобы добавить язык или поправить лимит символов, обычно достаточно изменить один файл с данными. Репозиторий: https://github.com/Alisher23/storelingo

## Лицензия

MIT
