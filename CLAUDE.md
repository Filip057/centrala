# Centrála — pravidla systému

Tohle je Filipův centrální systém: **projektové řízení + knowledge base + verzovaná
konfigurace Clauda**. Je to zároveň Obsidian vault a git repo (záloha na GitHubu,
push dělá Filip). Cokoliv tady je, musí přežít výměnu počítače.

## Struktura

| Složka / soubor | Co tam patří |
|---|---|
| `Prehled.md` | **Rozcestník všech aktivních projektů** — 1 řádek = 1 projekt (stav, další krok). Čti jako první. |
| `Inbox.md` | Rychlé poznámky (i z mobilu). Při zpracování je rozřaď a smaž. |
| `Projekty/` | 1 soubor = 1 projekt s jasným cílem a koncem. |
| `Oblasti/` | Dlouhodobé oblasti bez konce (kariéra, PPC, e-commerce, AI…). |
| `Znalosti/` | Knowledge base — návody, postupy, poznatky z práce. Obecné, znovupoužitelné. |
| `Archiv/` | Dokončené / zastavené projekty (přesunout sem, nemazat). |
| `Sablony/` | Šablony poznámek. |
| `claude/` | Verzovaná konfigurace Clauda (globální CLAUDE.md, skills, agents) — symlinkováno do `~/.claude`. |

## Kde jsou úkoly (zdroj pravdy)

- **Kódový projekt** (má repo): úkoly v `TODO.md` v kořeni repa. Poznámka v `Projekty/`
  obsahuje jen kontext, odkaz na repo a aktuální stav — úkoly **nekopírovat**.
- **Projekt bez repa** (konzultace, nápady): úkoly přímo v jeho poznámce v `Projekty/`,
  sekce `## Úkoly` s checkboxy `- [ ]`.

## Pravidla práce

1. **Na začátku práce na projektu** přečti jeho poznámku v `Projekty/` a jeho `TODO.md`.
   Shrň, kde jsme skončili a co je další krok.
2. **Když spolu vymyslíme plán**, zapiš ho do `TODO.md` / sekce Úkoly hned — ne až na konci.
3. **Po dokončení kroku** odškrtni úkol a aktualizuj řádek projektu v `Prehled.md`
   (stav, další krok, datum).
4. **Knowledge base:** když při práci vznikne obecně použitelný poznatek (postup, řešení
   problému, rozhodnutí s důvodem), navrhni Filipovi poznámku do `Znalosti/`. Zapisuj
   až po souhlasu. Projektově specifické věci patří do projektu, ne do Znalostí.
5. **Odkazy** mezi poznámkami piš jako Obsidian `[[wikilinky]]`.
6. **Data:** absolutní data (YYYY-MM-DD), nikdy „včera / příští týden".
7. **Firemní obsah Mergada sem nepatří** (interní procesy, data klientů Mergada) —
   ten zůstává ve firemních nástrojích (Profitak IS, firemní wiki).

## Frontmatter projektu

```yaml
status: aktivní | čeká | nápad | pozastaveno | hotovo
klient: …
repo: /home/filip.prudek/Dokumenty/…   # nebo prázdné
todo: cesta k TODO.md                   # nebo "v této poznámce"
notion: URL původní stránky             # dokud nepřevedeno
aktualizovano: YYYY-MM-DD
```
