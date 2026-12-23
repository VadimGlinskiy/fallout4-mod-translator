# Fallout 4 Mod Translator

Скрипт `eet_tool.py` и скилл `SKILL.md`, чтобы переводить моды на Fallout 4 на русский по канону официальной локализации. Работает с XML из ESP-ESM Translator (EET4). Нужен только Python 3.10+.

Репозиторий только для Fallout 4. Для Fallout 3 и New Vegas есть отдельные репозитории.

## Что лежит в репозитории

- `eet_tool.py` - инструмент на стандартной библиотеке Python.
- `SKILL.md` - правила перевода, проверки тегов и порядок работы агента.
- `data/BDD_Fallout4_EN-RU.xml.gz` - база перевода Fallout 4: 162 571 запись, 9,6 МБ.

`data/bdd.sqlite` (около 87 МБ) и `data/tm.sqlite` не коммитятся: они собираются локально.

## Как работает (простыми словами)

1. **Выгрузка из игры.** Ты открываешь мод (`.esp`/`.esm`) в программе ESP-ESM Translator и сохраняешь его в `.xml`.
2. **Подготовка (делает скрипт за пару секунд).** Скрипт делает резервную копию оригинала, выкидывает служебный код и мусор, сам подставляет готовые переводы ванильных имён/предметов/книг из официальной базы (и из прошлых твоих модов через `tm.sqlite`), убирает дубли и делит оставшийся текст на аккуратные пронумерованные пачки.
3. **Словарь мода.** Сначала нейросеть переводит только короткую пачку с именами персонажей, названиями мест и предметов. Из этого скрипт собирает единый словарь мода, чтобы один и тот же персонаж или предмет везде назывался одинаково.
4. **Короткие шпаргалки на каждую пачку.** Для каждого куска текста скрипт вырезает только те термины из словаря и официальной базы, которые реально встречаются в этом куске — нейросеть не перечитывает всю базу заново.
5. **Перевод по кускам (можно прерываться).** Нейросеть переводит журнал квестов, пишет короткий пересказ сюжета, а затем переводит книги и диалоги. Каждый готовый кусок сразу сохраняется отдельным файлом в папке `work` — если сессия оборвётся, следующий запуск с тем же промптом сам пропустит готовое (`[DONE]`) и продолжит с места остановки (`[TODO]`).
6. **Проверка на ошибки.** Перед записью скрипт сам проверяет весь перевод: нет ли пропусков, не потерялись ли теги и плейсхолдеры, нет ли запрещённых символов шрифта, не пролезло ли «вы» вместо «ты» и не перепутан ли пол игрока.
7. **Безопасная сборка обратно.** Если ошибок нет, скрипт аккуратно подставляет все переводы по номерам во временный файл, перепроверяет целостность XML и только потом заменяет `.xml` (не трогая служебные поля, BOM и CRLF). Всем новым строчкам ставится статус `50` («На проверке», не зелёный `99`) — загружаешь `.xml` обратно в ESP-ESM Translator, пробегаешься глазами и собираешь готовый мод.

## Теги и форматы

Для Fallout 4 проверяются 1-в-1:

- `<Alias=...>`, `<Alias.Pronoun=...>`, `<Alias.PronounCap=...>`, `<Alias.PronounObj=...>`, `<Alias.PronounPos=...>`, `<Alias.PronounPosObj=...>`;
- `<Global=...>`, `<Token=...>`;
- `[pagebreak]` и HTML-теги книг и терминалов;
- `%s`, `%d`, `%.0f`, `%VAR00%` и другие подстановки.

Если тег потерян или изменен, `audit` показывает `tag_err`, а `apply` не записывает файл.

## Символы

Проверено по `bdd.sqlite`: официальная база реально использует `ё`, `«`, `»`, `—`, `–`, `…` и фигурные кавычки. Поэтому эти символы не запрещены. Обычный `cp1251`-контроль остается: если символ не помещается в кодировку, `audit` покажет ошибку `cp1251`.

## Как пользоваться

```powershell
cd D:\Projects\fallout4-mod-translator

# найти канон
python eet_tool.py lookup "Brotherhood of Steel" "Vault 111" "Diamond City"

# подготовить мод
python eet_tool.py prepare "D:\Projects\ESP\MyFallout4Mod.xml" --work "work\MyFallout4Mod"

# после перевода сущностей
python eet_tool.py build-glossary --work "work\MyFallout4Mod"
python eet_tool.py slice-all --work "work\MyFallout4Mod"

# проверить и записать
python eet_tool.py apply "D:\Projects\ESP\MyFallout4Mod.xml" --work "work\MyFallout4Mod"
```

Скилл подключается копированием `SKILL.md` в `C:\Users\<имя>\.agents\skills\fallout4-mod-translate\SKILL.md`. Если репозиторий лежит не в `D:\Projects\fallout4-mod-translator`, поправь путь внутри скилла.

Готовый `.xml` заливается обратно в ESP-ESM Translator. Строки будут со статусом `50`.

## Команды вручную

```powershell
python eet_tool.py lookup "Brotherhood of Steel" "Vault 111" "Diamond City"
python eet_tool.py prepare "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"
python eet_tool.py build-glossary --work "work\MyMod"
python eet_tool.py slice-glossary --work "work\MyMod" --chunk dial_01
python eet_tool.py slice-all --work "work\MyMod"
python eet_tool.py tm-import "D:\Projects\ESP\FinishedMod.xml"
python eet_tool.py extract-pronouns --work "work\MyMod" --mode vy  # выгрузить старые диалоги с "вы" (или --mode ty) в chunks\pronouns.txt
python eet_tool.py audit "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"
python eet_tool.py apply "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"
```

## BDD

`index-bdd` понимает `.xml`, `.xml.gz` и бинарный `.eet` (EET4):

```powershell
python eet_tool.py index-bdd --bdd "data\BDD_Fallout4_EN-RU.xml.gz"
python eet_tool.py index-bdd --bdd "D:\Projects\ESP\BDD\BDD_Fallout4_EN-RU.eet" --dump-xml "data\BDD_Fallout4_EN-RU.xml.gz"
```

## Тест на реальном моде

A/B-тест в двух отдельных пустых сессиях на **`RLP_BellyBeast_AAA160EB.xml`** (313 записей, без сабагентов). Одна и та же модель (`opencode/subq-savant-1.4-free`), цифры из `opencode.db`:

| Что мерили | Без скилла (A) | Со скиллом и `eet_tool.py` (B) | Разница |
|---|---:|---:|---:|
| Всего токенов | 2 852 309* | **1 850 072** | **-35,1%** |
| Cache read | 2 679 680 | **1 674 880** | **-37,5%** |
| Input (uncached)** | 119 086 | 140 874 | +18,3% |
| Output | 12 518 | **11 199** | **-10,5%** |
| Reasoning | 41 025 | **23 119** | **-43,6%** |
| Время | 10 мин 02 с | **7 мин 51 с** | **-21,8%** |
| Затерты `TES4` и старые `STATUS=98/52` | **да** (`313×50`) | **нет** (`310×50, 1×0, 1×98, 1×52`) | — |

*Точная сумма полей A (`input + cache read + output + reasoning`).
**Плюс по `Input (uncached)` (+21,8K) — чтение `SKILL.md`, микро-глоссариев и вывода команд `eet_tool.py`; при этом `Cache read` упал на `-37,5%`, а `Total` — на `-35,1%`.

- **Экономия `prepare`:** `Auto-BDD` — 33 строки сразу по официальному канону, дубли — 6, `Auto-TM` — 0. Сумма `*_glossary.md` — `4 191` Б (`86` терминов на 3 чанка).
- **Качество и безопасность:** `audit` поймал и заменил `5× ³` -> «куб. см»; финал полностью чист (`BOM`, `CRLF`, `0` одиночных LF, `0` мутаций служебных полей, `0` критических ошибок). A перезаписал все 313 записей в `STATUS=50`.

## Другие игры

- [TES III: Morrowind](https://github.com/VadimGlinskiy/morrowind-mod-translator)
- [TES IV: Oblivion](https://github.com/VadimGlinskiy/oblivion-mod-translator)
- [TES V: Skyrim](https://github.com/VadimGlinskiy/skyrim-mod-translator)
- [Fallout 3](https://github.com/VadimGlinskiy/follaut3-mod-translator)
- [Fallout: New Vegas](https://github.com/VadimGlinskiy/vegas-mod-translator)
- **Fallout 4** (этот репозиторий)

## Лицензия

[Apache 2.0](LICENSE)
