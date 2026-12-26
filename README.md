# Fallout 4 Mod Translator

Перевод модов для **Fallout 4** с английского на русский. Экспортируйте мод в XML через ESP-ESM Translator, передайте файл агенту и импортируйте переведённую копию обратно.

**[Инструкция для агента](SKILL.md)** · [Настройки модели](config.example.json) ([описание](docs/CONFIG.md)) · [Проверка перевода](https://github.com/VadimGlinskiy/mod-translation-qa)

## Первый перевод

Понадобятся Python 3.10+ и агент, который умеет читать файлы и запускать команды. По умолчанию переводит сам агент. Отдельный API-ключ и локальный сервер не нужны.

1. Скачайте репозиторий целиком и откройте его папку в агенте.
2. В ESP-ESM Translator откройте мод и экспортируйте текст в XML.
3. Отправьте агенту сообщение, заменив пути на свои.

> Прочитай SKILL.md и переведи `D:\Mods\MyMod.xml` для Fallout 4 на русский.

По умолчанию всё создаётся в `work\MyMod\` (резервная копия, очередь и итоговый `MyMod_ru.xml`), а исходник остаётся нетронутым. Если нужна другая папка или имя файла — просто допиши это в запросе.

Импортируйте `MyMod_ru.xml` в ESP-ESM Translator. Новые переводы получают статус `50` («На проверке»). Перед сохранением мода просмотрите спорные строки.

**Если сессия прервалась**, откройте ту же папку и попросите агента продолжить из `work\MyMod` через `progress`. В ней хранятся резервная копия, очередь и принятые переводы. Для другого мода создайте отдельную папку.

## Что учитывает переводчик

Названия сверяются с русской базой Fallout 4, включая «Содружество» и «Убежище 111». В заданиях и терминалах сохраняются `<Alias=...>`, `<Global=...>`, `%VAR00%` и `[pagebreak]`. Профиль UTF-8 допускает `ё`, `«»`, `—` и `…`.

Python подставляет известные переводы из базы и памяти переводов, убирает дубли и выдаёт оставшийся текст небольшими порциями. К репликам добавляет доступные сведения о говорящем и квесте. В диалогах агент обращается к игроку на «ты» и избегает указаний на его пол.

## Варианты запуска

<details>
<summary>Подключить навык для повторного использования</summary>

```powershell
git clone https://github.com/VadimGlinskiy/fallout4-mod-translator.git
Set-Location fallout4-mod-translator
```

Если агент читает навыки из `%USERPROFILE%\.agents\skills`, скопируйте [SKILL.md](SKILL.md) в `fallout4-mod-translate\SKILL.md` внутри этого каталога. В копии укажите фактический путь к `eet_tool.py`. Оставьте скрипт, папки `data` и `translator` вместе в репозитории.

</details>

<details>
<summary>Перевести только часть мода</summary>

Добавьте к просьбе агенту «Переведи только названия и журнал квестов. При подготовке используй `--only entity,quest`». Категории можно сочетать через запятую.

| Категория | Что переводится |
|---|---|
| `entity` | Имена и названия предметов, мест и фракций |
| `quest` | Записи журнала |
| `dialogue` | Темы диалогов и реплики |
| `book` | Книги и записки |
| `script` | Сообщения из скриптов |

</details>

<details>
<summary>Перевести через LM Studio или llama-server</summary>

Загрузите модель и запустите совместимый сервер. В [config.example.json](config.example.json) указан адрес `http://127.0.0.1:1234/v1`. Сверьте адрес и размер контекста с настройками сервера. Выполните из папки проекта в PowerShell.

```powershell
python eet_tool.py translate "D:\Mods\MyMod.xml" --work "work\MyMod" --mode local --config config.example.json --output "D:\Mods\MyMod_ru.xml"
```

После обрыва повторите команду с `--resume`. Режим можно задать переменной `EET_TRANSLATOR_MODE`. Явный `--mode` имеет приоритет.

</details>

<details>
<summary>Команды Python для проверки и сборки</summary>

Запускайте команды по отдельности из корня репозитория. `prepare` создаёт очередь для нового проекта. Между подготовкой и сборкой агент должен перевести задания по [SKILL.md](SKILL.md).

```powershell
# Оценить объём до начала работы
python eet_tool.py estimate "D:\Mods\MyMod.xml" --config config.example.json --report estimate.json

# Подготовить новый проект
python eet_tool.py prepare "D:\Mods\MyMod.xml" --work "work\MyMod"

# Найти термин в базе игры
python eet_tool.py lookup "Brotherhood of Steel" "Vault 111" "Diamond City"

# Проверить состояние и сохранить отчёт
python eet_tool.py progress --work "work\MyMod"
python eet_tool.py audit "D:\Mods\MyMod.xml" --work "work\MyMod" --report "work\MyMod\audit_report.json"

# Собрать перевод в новый файл
python eet_tool.py apply "D:\Mods\MyMod.xml" --work "work\MyMod" --output "work\MyMod\MyMod_ru.xml"
```

**Указывайте `--output` с новым именем файла.** Без этого параметра `apply` может перезаписать исходный XML.

Для вычитки экспортируйте спорные строки, отредактируйте JSONL и импортируйте решения. Для памяти переводов используйте только проверенные XML.

```powershell
# Ручная вычитка спорных строк
python eet_tool.py export-review --work "work\MyMod" --output "work\MyMod\reports\review_edit.jsonl"
python eet_tool.py import-review --work "work\MyMod" --input "work\MyMod\reports\review_edit.jsonl" --author "editor"

# Глоссарий, память переводов и точечная правка "вы/ты"
python eet_tool.py build-glossary --work "work\MyMod"
python eet_tool.py slice-all --work "work\MyMod"
python eet_tool.py slice-glossary --work "work\MyMod" --chunk dial_01
python eet_tool.py tm-import "D:\Mods\FinishedMod.xml"
python eet_tool.py extract-pronouns --work "work\MyMod" --mode vy
```

Облачные режимы `cloud` и `hybrid` требуют отдельной настройки провайдера, ключа, тарифов, разрешения `allow_cloud` и лимита `--max-cost-usd`. В этих режимах текст может передаваться внешнему сервису.

Полный список команд — `python eet_tool.py --help`. Справка по отдельной команде — например, `python eet_tool.py translate --help`.

</details>

<details>
<summary>Замеры на реальном моде</summary>

A/B-тест в двух пустых сессиях на **`RLP_BellyBeast_AAA160EB.xml`** (313 записей, без субагентов, модель `opencode/subq-savant-1.4-free`, данные из `opencode.db`):

| Показатель | Без скилла (A) | Со скиллом (B) | Разница |
|---|---:|---:|---:|
| Всего токенов | 2 852 309* | **1 850 072** | **-35,1%** |
| Cache read | 2 679 680 | **1 674 880** | **-37,5%** |
| Input (uncached)** | 119 086 | 140 874 | +18,3% |
| Output | 12 518 | **11 199** | **-10,5%** |
| Reasoning | 41 025 | **23 119** | **-43,6%** |
| Время | 10 мин 02 с | **7 мин 51 с** | **-21,8%** |
| Затёрты `TES4` и `STATUS=98/52` | **да** (`313×50`) | **нет** (`310×50, 1×0, 1×98, 1×52`) | — |

*\*Точная сумма полей A (`input + cache read + output + reasoning`). \*\*Небольшой плюс по uncached input (+21,8K) — чтение `SKILL.md` и микро-глоссариев; при этом `Cache read` упал на -37,5%, а `Total` — на -35,1%.*

- **Экономия `prepare`:** `Auto-BDD` — 33 строки, дубли — 6, сумма `*_glossary.md` — `4 191` Б (`86` терминов на 3 чанка).
- **Результат:** `audit` поймал и заменил `5× ³` → «куб. см»; финал чистый (`0` ошибок, BOM, CRLF, `0` мутаций служебных полей).

</details>

<details>
<summary>Обновление перевода при выходе новой версии мода</summary>

Если у мода вышла новая версия `Mod_v2.xml`, а старый перевод хранится в `work\v1`, **не возобновляйте** старую папку — используйте отдельные команды обновления. Старая папка `work\v1` и оба исходных XML остаются неизменными; отдельная установка QA не требуется.

```powershell
# 1. Предварительный просмотр без создания новой папки (read-only JSON-отчёт)
python eet_tool.py update-preview "Mod_v2.xml" --previous-work "work\v1"

# 2. Перенос проверенных совпадений в НОВУЮ рабочую папку (при обрыве можно повторить ту же команду)
python eet_tool.py update "Mod_v2.xml" --previous-work "work\v1" --work "work\v2"

# 3. Дальше — обычный цикл перевода только оставшихся/изменённых строк и сборка в новый XML
python eet_tool.py progress --work "work\v2" --json
python eet_tool.py next-task --work "work\v2" --pack-scenes --inline auto
python eet_tool.py apply "Mod_v2.xml" --work "work\v2" --output "work\v2\Mod_v2_ru.xml"
```

- **Возобновление той же версии** (`work\v1` для `Mod_v1.xml`): `progress --work "work\v1" --json` -> `next-task`.
- **Обновление на новую версию** (`Mod_v2.xml`): `update-preview` -> `update --previous-work "work\v1" --work "work\v2"`.
- Конфликты (когда в `Mod_v2.xml` уже есть отличающийся перевод) и отклонённые проверкой строки сохраняются в `work\v2\update_conflicts.json` и не затирают существующий перевод.

Пример запроса агенту:

> Обнови перевод для `Mod_v2.xml` из старой папки `work\v1` в новую `work\v2`: сначала запусти `update-preview`, покажи счётчики, затем выполни `update` и допереведи только оставшиеся строки.

</details>

<details>
<summary>Portable-сборка для Windows (<code>dist\fallout4-translate\</code>)</summary>

Автономный запуск без установки Python — соберите папку скриптом `packaging/build_windows.ps1`:

```powershell
.\packaging\build_windows.ps1
.\dist\fallout4-translate\fallout4-translate.exe --help
```

Замените `python eet_tool.py` в командах выше на `.\dist\fallout4-translate\fallout4-translate.exe`. Рядом с исполняемым файлом должны лежать папки `_internal` и `data`.

</details>

<details>
<summary>Где что лежит</summary>

| Путь | Что это |
|---|---|
| `eet_tool.py` | Точка входа CLI (`prepare`, `progress`, `next-task`, `submit-task`, `update-preview`, `update`, `audit`, `apply`). |
| `translator/` | Ядро: очередь и аренда воркеров (`agent_queue.py`), состояние SQLite (`state.py`), маркеры (`transport.py`), нарезка книг (`book_split.py`), обновление версий (`mod_update.py`), провайдеры и цены (`providers.py`, `cost.py`). |
| `data/` | База официального перевода (`BDD_*.xml.gz` → `bdd.sqlite`) и память переводов (`tm.sqlite`). |
| `config.example.json` + [docs/CONFIG.md](docs/CONFIG.md) | Шаблон настроек для локальной/облачной модели и описание всех полей. |
| `SKILL.md` | Короткая инструкция для агента (правила игры, формат ответов, команды). |
| `work\<ИмяМода>\` | Рабочая папка конкретного мода: `orig_backup.xml` (копия исходника), `manifest.json`, `output_registry.json`, `chunks\`, `out\`, `state\project.sqlite`, при обновлении — `update_report.json` и `update_conflicts.json`. |
| `packaging/` | Скрипты portable-сборки для Windows (`build_windows.ps1`). |
| `tests/` | Автотесты (`python -m unittest discover -s tests`). |

</details>

---

[Oblivion](https://github.com/VadimGlinskiy/oblivion-mod-translator) · [Morrowind](https://github.com/VadimGlinskiy/morrowind-mod-translator) · [Skyrim](https://github.com/VadimGlinskiy/skyrim-mod-translator) · [Fallout 3](https://github.com/VadimGlinskiy/fallout3-mod-translator) · [Fallout: New Vegas](https://github.com/VadimGlinskiy/vegas-mod-translator) · [Apache 2.0](LICENSE)
