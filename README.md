# Fallout 4 Mod Translator

Скрипт `eet_tool.py` и скилл `SKILL.md`, чтобы переводить моды на Fallout 4 на русский по канону официальной локализации. Работает с XML из ESP-ESM Translator (EET4). Нужен только Python 3.10+.

Репозиторий только для Fallout 4. Для Fallout 3 и New Vegas есть отдельные репозитории.

## Что лежит в репозитории

- `eet_tool.py` - инструмент на стандартной библиотеке Python.
- `SKILL.md` - правила перевода, проверки тегов и порядок работы агента.
- `data/BDD_Fallout4_EN-RU.xml.gz` - база перевода Fallout 4: 162 571 запись, 9,6 МБ.

`data/bdd.sqlite` (около 87 МБ) и `data/tm.sqlite` не коммитятся: они собираются локально.

## Как работает

1. **База в репозитории.** `data/BDD_Fallout4_EN-RU.xml.gz` при первом запуске превращается в `data/bdd.sqlite`. В базе 56 групп и 91 пара `GRUP.CHAMP`, в том числе `INFO.NAM1`, `INFO.RNAM`, `TERM.ITXT`, `TERM.UNAM`, `OMOD.FULL`, `OMOD.DESC`, `QUST.NNAM`, `MESG.DESC`, `BOOK.DESC`, `PERK.DESC` и другие поля из `DEFGRUPS.txt`.
2. **Подготовка.** `prepare` чистит XML, подставляет известные строки из BDD и `tm.sqlite`, убирает дубли книг и одинаковых реплик, режет мод на куски и складывает проблемные статусы в `status_issues.json`.
3. **Короткие глоссарии.** `slice-all` дает каждому куску только реально встречающиеся в нем термины.
4. **Проверка и запись.** `audit` проверяет пропуски, символы, `cp1251`, пробелы перед знаками, сохранность тегов и форматов, «вы» и род игрока. `apply` пишет перевод, сохраняет BOM и CRLF и ставит `STATUS=50` («На проверке»).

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

| Что мерили | Без скилла (A) | Со скиллом и `eet_tool.py` (B)* | Разница |
|---|---:|---:|---:|
| Всего токенов | 3 084 706 | 3 123 946 | +1,3% |
| Cache read | 2 844 160 | **2 809 728** | **-1,2%** |
| Input (uncached) | 180 933 | 263 520 | +45,6% |
| Output | 15 326 | **15 156** | **-1,1%** |
| Reasoning | 44 287 | **35 542** | **-19,7%** |
| Output + Reasoning | 59 613 | **50 698** | **-15,0%** |
| Время | 10 мин 52 с | **9 мин 36 с** | **-11,7%** |
| Затерты `TES4` и старые `STATUS=98/52` | **да** (`313×50`) | **нет** (`310×50, 1×0, 1×98, 1×52`) | — |

*На этом крошечном моде (313 строк) в B попало разовое падение первого `prepare` (`SCRIPT_FIELDS = {}` -> `set()`), вопрос пользователю и правка кода, что и дало небольшой плюс по `Input`/`Total` (+39 240 токенов, `1,3%`). В самой сессии эта правка отдельно по токенам не выделялась, поэтому вычитать ее «на глаз» не стали.

- **Экономия `prepare`:** `Auto-BDD` — 33 строки сразу по официальному канону, дубли — 6, `Auto-TM` — 0.
- **Качество и безопасность:** B оставил `TES4` и старые `STATUS=98/52` нетронутыми и прошел `audit` с `0` критических ошибок (BOM, CRLF, `0` одиночных LF, `0` мутаций служебных полей). A перезаписал все 313 записей в `STATUS=50`.

## Лицензия

[Apache 2.0](LICENSE)
