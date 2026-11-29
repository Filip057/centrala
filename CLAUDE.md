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

## Metodika poznámek

Syntaxi Obsidianu (wikilinky, embedy, callouty, properties, Bases) řeší skill
`obsidian-markdown` / `obsidian-bases`. Tady jsou pravidla, **co a jak** psát a linkovat.

### Typy poznámek
Každá poznámka má property `typ`. Šablony jsou v `Sablony/`.

| typ | Kde | Účel |
|---|---|---|
| `projekt` | `Projekty/` | Práce s cílem a koncem |
| `oblast` | `Oblasti/` | Rozcestník (MOC) oblasti — linkuje na znalosti a projekty |
| `znalost` | `Znalosti/` | Jeden znovupoužitelný poznatek / postup |

### Atomicita a názvy
- **1 znalost = 1 téma.** Když poznámka řeší dvě věci, rozděl ji.
- **Název = výstižné téma**, aby šlo poznat obsah z odkazu: `Google firemní profil – ověření videem`,
  ne `Poznámky GBP 2`. Názvy poznámek čitelně česky (s diakritikou), složky bez diakritiky.
- Synonyma a zkratky do `aliases` (např. `GBP`), ať se poznámka najde a dá se na ni odkázat.

### Linkování
- **Než vytvoříš novou poznámku, hledej existující** (názvy souborů + `aliases`). Rozšíření
  existující poznámky má přednost před novou.
- **Linkuj při prvním výskytu pojmu v textu**, ne jen v seznamu na konci. Odkaz má mít kontext:
  proč tam je.
- **Žádné sirotky:** každá znalost má aspoň jeden příchozí odkaz (z rozcestníku své oblasti)
  a property `zdroj` s odkazem na projekt, kde vznikla.
- Na zatím neexistující poznámku smíš odkázat (`[[Téma]]`) — značí, co stojí za sepsání.
- Odkazuj, nekopíruj: stejná informace žije na jednom místě, jinde je na ni odkaz nebo embed.

### Rozcestníky (MOC)
- Každá oblast má poznámku v `Oblasti/` se seznamem svých znalostí a projektů
  (u každé jeden řádek: k čemu je).
- Při vytvoření znalosti ji hned přidej do rozcestníku její oblasti.

### Properties a tagy
- Struktura = složky + linky. Typ a stav = properties. **Tagy střídmě**, jen průřezové stavy
  (např. `#k-overeni`).
- Stejný typ poznámky = stejné properties (nad nimi fungují Bases). Hodnoty-odkazy piš jako
  `"[[Poznámka]]"`.

### Práce se soubory mimo Obsidian (Claude)
- Claude edituje soubory přímo, ne přes Obsidian → **při přejmenování nebo přesunu poznámky
  oprav všechny odkazy na ni** (grep `[[Starý název` napříč vaultem), jinak se rozbijí.
- Rozhodnutí zapisuj s datem a důvodem; historii nepřepisuj, doplňuj.
- Krátce a věcně. Dlouhé zdroje (zápisy, exporty) shrň a ponech jen podstatné.

### Zpracování inboxu („zpracuj inbox")
Projdi `Inbox.md`, ke každé položce navrhni, kam patří (projekt / znalost / úkol / smazat),
a po odsouhlasení ji zařaď, prolinkuj a z inboxu odstraň.

## Properties podle typu

```yaml
# projekt
typ: projekt
status: aktivní | čeká | nápad | pozastaveno | hotovo
klient: …
oblast: "[[…]]"
repo: /home/filip.prudek/Dokumenty/…   # nebo prázdné
todo: cesta k TODO.md                   # nebo "v této poznámce"
notion: URL původní stránky             # dokud nepřevedeno
aktualizovano: YYYY-MM-DD

# oblast
typ: oblast
aktualizovano: YYYY-MM-DD

# znalost
typ: znalost
oblast: "[[…]]"
zdroj: "[[projekt]]"
aliases: []
vytvoreno: YYYY-MM-DD
aktualizovano: YYYY-MM-DD
```
