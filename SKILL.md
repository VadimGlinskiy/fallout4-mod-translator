---
name: fallout4-mod-translate
description: "Translate Fallout 4 mod XML files (ESP-ESM Translator) from English to literary Russian in the official-localization canon with the token-efficient `eet_tool.py` toolkit (SQLite BDD index, compact chunks, micro-glossaries, cp1251/gender/HTML QA, byte-preserving XML write). Use whenever the user asks to translate a Fallout 4 mod `.xml` file."
---

# Fallout 4 Mod Translation (Official Canon + `eet_tool.py`)

Use `D:\Projects\fallout4-mod-translator\eet_tool.py` for ALL mechanical steps: XML validation, BDD matching, deduplication, compact chunking, micro-glossary slicing, QA auditing and byte-preserving XML writing. Spend LLM tokens ONLY on literary translation.

## 1. Non-Negotiable Style & Technical Rules

1. **Official Fallout 4 Lore Canon:** verify names, locations, factions, perks, terminals and items against `D:\Projects\fallout4-mod-translator\data\bdd.sqlite` via `eet_tool.py lookup <term>`. Real examples: `Brotherhood of Steel -> Братство Стали`, `Vault 111 -> Убежище 111`, `Diamond City -> Даймонд-сити`. Batch queries in one call.
2. **Glyph Safety:** this BDD actually uses `ё`, `«`, `»`, `—`, `–`, `…` and curly quotes, so none of these typographic characters is blocked. `cp1251` is still checked: a character the encoding cannot represent is a `cp1251` error. Zero spaces before `!` or `?`.
3. **Addressing the Player:** always **«ты»** in `INFO.NAM1`, `INFO.RNAM` and `DIAL.FULL`; «вы» only for genuine plural. Engine messages may use impersonal phrasing.
4. **Strictly Gender-Neutral Sole Survivor (Выживший):** the player can be any sex. Never write masculine or feminine past-tense verbs or short adjectives about the player in `INFO.NAM1`, `INFO.RNAM`, `DIAL.FULL` or quest text. Shared multi-sex NPC lines stay neutral too.
5. **Literary Quality:** match each NPC's role, personality and `EmotionType`. Keep poems in meter, localize wordplay, and preserve every token 1-to-1.
6. **Fallout 4 Fields:** `INFO.NAM1`/`INFO.RNAM` = dialogue, `DIAL.FULL` = topic, `QUST.NNAM`/`CNAM` = quest text, `OMOD.FULL`/`DESC`, `COBJ.DESC`, `TERM.UNAM`/`ITXT`/`RNAM`/`BTXT`, `MESG.*`, `NOTE.*`, `PERK.*`, `KYWD.FULL`. Groups and fields come from `DEFGRUPS.txt`.

## 2. Tag & Format Safety (blocking)

Check every translated line against its original. These tokens must survive exactly, including case and punctuation:

- `<Alias=...>`, `<Alias.Pronoun=...>`, `<Alias.PronounCap=...>`, `<Alias.PronounObj=...>`, `<Alias.PronounPos=...>`, `<Alias.PronounPosObj=...>`;
- `<Global=...>`, `<Token=...>`;
- `[pagebreak]` and all book/terminal HTML tags (`<p>`, `<br>`, `<font>`, `<i>`, `<b>`, `<DIV>`, `<mag>`, `<dur>`, `<area>` when present);
- `%s`, `%d`, `%.0f`, `%VAR00%` and similar format specifiers.

`audit` reports these as `tag_err`, and `apply` refuses to write while any `tag_err` remains.

## 3. Standard Pipeline

```powershell
$TOOL = "D:\Projects\fallout4-mod-translator\eet_tool.py"
```

### Step A - Prepare & Validate
```powershell
python $TOOL prepare "<path_to_mod.xml>" --work "D:\Projects\fallout4-mod-translator\work\<ModName>"
```
- `prepare` auto-matches the BDD and `data\tm.sqlite` (if present), deduplicates books and identical INFO lines, and emits compact chunks.
- If XML is truncated or malformed, stop and ask the user to re-export from ESP-ESM Translator.
- **Resuming:** progress persists in `work\<ModName>\out\*.json`. If `prepare` marks chunks `[DONE]`, skip them and translate only `[TODO]` chunks.
- Check `work\<ModName>\status_issues.json` (all `STATUS=80` plus broken `98/99`). Save reviewed fixes to `out\status_fixes.json`. Never auto-promote `98` to `99`.

### Step B - Translate Entities First, Lock Glossary
- Translate `chunks/ent_*.txt` -> `out/ent_*.json` as `{ "<idx>": "<Russian>" }`.
- Then:
```powershell
python $TOOL build-glossary --work "D:\Projects\fallout4-mod-translator\work\<ModName>"
```

### Step C - Translate Quests, Books/Terminals and Dialogues
```powershell
python $TOOL slice-all --work "D:\Projects\fallout4-mod-translator\work\<ModName>"
```
- Translate `quests.txt` -> `out/quests.json` and write a short `PLOT_SUMMARY.md`.
- Translate `books_*.json` (books, messages, terminal text, perk descriptions) and `dial_*.txt`.
- Small/medium mods (`<= ~1,000` entries): translate chunks directly in one session. Large mods (`> ~1,000` entries): use isolated contexts/subagents (verify `out/<chunk>.json` exists on disk after each!) to keep `Cache read` down. Keep player gender neutral on the **first pass**. For each chunk use only its `_glossary.md`, `PLOT_SUMMARY.md` (dialogues), the chunk itself, optional `_1c_refs.json`, and Section 1 rules.
- Output `{ "<idx>": "<Russian>" }` to `out/<name>.json`. For dialogues translate ONLY non-`[CTX]` lines from `chunks/<name>.keys.json`.
- Keep each chunk lean: **1 read -> 1 JSON write -> 1 check**.

### Step D - Audit & Write
```powershell
python $TOOL apply "<path_to_mod.xml>" --work "D:\Projects\fallout4-mod-translator\work\<ModName>"
```
- `apply` audits, backs up, writes byte-preservingly (BOM, CRLF, untouched tags) and sets `<STATUS>50</STATUS>` («На проверке», NEVER `99`). It re-parses the written XML before replacing the file.
- Fix every blocker: `missing`, `glyph_err`, `cp1251`, `space_err`, `tag_err`, `unreviewed_80`. `vy_err` and `ya_err` are heuristic warnings — do NOT spawn separate fix-workers for them; spot-fix only real issues in one pass.

## 4. Session Discipline
- Chain `build-glossary; slice-all` in one command.
- Do not re-read finished `out/*.json`.
- Call `apply` directly instead of a separate `audit` first.

## 5. BDD Re-indexing
`data\BDD_Fallout4_EN-RU.xml.gz` auto-indexes into `data\bdd.sqlite` on first run:
```powershell
python $TOOL index-bdd --bdd "data\BDD_Fallout4_EN-RU.xml.gz"
python $TOOL index-bdd --bdd "D:\Projects\ESP\BDD\BDD_Fallout4_EN-RU.eet" --dump-xml "data\BDD_Fallout4_EN-RU.xml.gz"
```
`data\bdd.sqlite` and `data\tm.sqlite` are gitignored and rebuilt locally.
