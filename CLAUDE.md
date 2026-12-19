# Centrála — pravidla systému

Tohle je Filipův centrální systém: **projektové řízení + knowledge base + verzovaná
konfigurace Clauda**. Je to zároveň Obsidian vault a git repo (záloha na GitHubu,
push dělá Filip). Cokoliv tady je, musí přežít výměnu počítače.

## Struktura

| Složka / soubor | Co tam patří |
|---|---|
| `Prehled.md` | **Rozcestník všech aktivních projektů** — 1 řádek = 1 projekt (stav, další krok). Čti jako první. |
| `Inbox.md` | Rychlé poznámky (i z mobilu). Při zpracování je rozřaď a smaž. |
| `Projekty/` | 1 složka = 1 projekt: `Projekty/<Název>/<Název>.md` (karta projektu) + další poznámky projektu. |
| `Klienti/` | 1 soubor = 1 klient (`typ: klient`). Kontakt, firmy, společné podmínky; projekty klienta se vypisují samy (Bases). |
| `Oblasti/` | Dlouhodobé oblasti bez konce (weby, PPC, e-commerce, AI…). Projekty oblasti se vypisují samy (Bases). |
| `Znalosti/` | Knowledge base — návody, postupy, poznatky z práce. Obecné, znovupoužitelné. |
| `Archiv/` | Dokončené / zastavené projekty (přesunout sem, nemazat). |
| `Sablony/` | Šablony poznámek. |
| `claude/` | Verzovaná konfigurace Clauda (globální CLAUDE.md, skills, agents) — symlinkováno do `~/.claude`. |

## Standard projektu (pevné koleje)

Každý projekt — business i osobní — vypadá stejně. Cíl: kompletní, spolehlivý kontext,
ze kterého Claude i agenti pracují bez domýšlení.

### Složka projektu
```
Projekty/<Název>/
├── <Název>.md        # karta projektu podle Sablony/projekt.md (povinná)
├── Zápis YYYY-MM-DD – téma.md   # schůzky, cally (volitelné)
├── <téma>.md         # research, nabídky… (volitelné)
└── Podklady/         # surové podklady od klienta (texty, obrázky, PDF) — původní názvy,
                      # bez úprav; do repa se kopíruje jen to, co web potřebuje
```
Každá další poznámka ve složce je odkázaná z karty (sekce „Specifické pro projekt").

### Karta projektu
- **Vždy všechny sekce šablony, ve stejném pořadí.** Nevíme → `❓` a otázka do
  „Otevřené otázky". Netýká se → `—`. Prázdná sekce = nevyplněná, ne „nic".
- **Nikdy nedomýšlet.** Co není v kartě, repu ani ve zdroji, neexistuje — zeptej se.
- „Shrnutí" a „Kde navázat" jsou nahoře: stačí je přečíst pro rychlé navázání.
- „Rozhodnutí" a „Log" se jen doplňují, nepřepisují.
- Unikátní věci projektu patří do „Specifické pro projekt" nebo do vlastní poznámky ve složce,
  ne do nových sekcí mezi standardní.

### Rozdělení kontextu (nic se neopakuje)
| Kde | Co |
|---|---|
| Karta projektu (centrála) | proč, pro koho, cíl, rozsah, lidé, podmínky, rozhodnutí, stav |
| `CLAUDE.md` v repu | jak technicky: stack, příkazy, konvence, struktura kódu |
| `TODO.md` v repu | úkoly kódového projektu |

### Podprojekty
**Pravidlo: 1 projekt = 1 zadání = 1 výsledek.** Řeší-li projekt víc problémů / má víc
výsledků, rozděl ho na podprojekty.

| Úroveň | Kdy | Kam |
|---|---|---|
| Podprojekt | vlastní výsledek, dá se dodat/uzavřít nezávisle na ostatních | podsložka s vlastní kartou |
| Fáze / milník | kroky k jednomu výsledku, jdou po sobě | v kartě (Kde navázat / Úkoly) |
| Úkol | konkrétní krok na hodiny–dny | `TODO.md` / Úkoly |

**Test:** dá se to dokončit a předat, i kdybychom ostatní části neudělali? Ano → podprojekt.

Pojistky proti tříštění:
- **Max. 1 úroveň** (projekt → podprojekty). Potřebuje-li podprojekt další dělení, je to
  samostatný projekt.
- **Nadřazená karta** drží společný kontext (klient, lidé, podmínky, přístupy, celkový cíl)
  a tabulku „Podprojekty"; sama úkoly nemá (`—`).
- **Karta podprojektu** = stejná šablona, `nadrazeny: "[[…]]"`; sdílené sekce nekopíruj,
  napiš `→ viz [[Nadřazený]]`.
- **Nezakládat dopředu:** nápad je jen řádek v tabulce se statusem `nápad`. Složka a karta
  vzniknou, až se na něm začne pracovat.
- Široké téma bez jednoho výsledku (např. „marketing") není podprojekt, ale oblast —
  rozpadne se na konkrétní podprojekty.

```
Projekty/<Projekt>/
├── <Projekt>.md                 # nadřazená karta
└── <Podprojekt>/
    └── <Podprojekt>.md          # karta podprojektu
```

### Založení projektu
Nový projekt zakládej rozhovorem s Filipem: projdi sekce šablony postupně a ptej se.
Zapiš jen to, co Filip potvrdil; zbytek jako `❓`.

### Kontrola projektu („zkontroluj projekt")
Projdi kartu a vypiš: prázdné sekce, `❓` otázky, zastaralé „Kde navázat"
(starší než poslední práce), nesoulad s `TODO.md`, neodkázané poznámky ve složce.

## Centrální řízení (Claude Desktop) a víc počítačů

**Zdroj pravdy je git, ne session.** Historie sessions v Claude Desktopu je lokální
na počítači a mezi počítači se nesynchronizuje. Proto musí být všechno, na čem záleží,
v souborech, které jsou v gitu a na GitHubu:

| Co | Kde | Na GitHubu |
|---|---|---|
| Stav, kontext, rozhodnutí projektu | karta v `Projekty/` | repo `centrala` |
| Úkoly kódového projektu | `TODO.md` v repu projektu (verzovaný) | repo projektu |
| Technika projektu | `CLAUDE.md` v repu projektu (verzovaný, nahoře odkaz na kartu) | repo projektu |
| Konfigurace Clauda | `claude/` (symlinky do `~/.claude`) | repo `centrala` |
| Hesla, FTP, osobní údaje | správce hesel; podklady v `_privatni/` (gitignorované) | **nikdy** |

### Hranice: centrála × repo projektu
**Každý kódový projekt = vlastní složka v `~/Dokumenty/` + vlastní soukromé GitHub repo**,
ze kterého se nasazuje (Vercel, Cloudflare Pages, Wedos…). Centrála kód nikdy neobsahuje;
řídí projekty, neprovozuje je.

**Test, kam co patří:** potřebuje to build / nasazení / vývojář v repu, aby web fungoval?
→ **repo**. Je to o tom, *proč, pro koho, kdy, za kolik, kdo rozhodl*? → **centrála**.

| Patří do repa | Patří do centrály |
|---|---|
| kód, obsah webu, obrázky | karta projektu: cíl, klient, lidé, podmínky, rozhodnutí, stav |
| brand tokeny (barvy, fonty, logo) v kódu | brand jako zadání (co klient chce, odkud podklady) |
| `CLAUDE.md`: stack, příkazy, konvence, deploy | `Prehled.md`: stav všech projektů na jednom místě |
| `TODO.md`: technické úkoly | zápisy ze schůzek, nabídky, research, komunikace s klientem |
| konfigurace nasazení, přesměrování, SEO v kódu | znalosti použitelné napříč projekty (`Znalosti/`) |

Pravidla:
- **Repo musí jít sestavit samo**, bez centrály (Vercel/Cloudflare centrálu nevidí). Co build
  potřebuje, se do repa **zkopíruje** (např. barvy z podkladů do `tailwind.config`).
- **Centrála na repo jen odkazuje** (pole `repo` v kartě, cesty k `TODO.md`), kód ani úkoly
  nekopíruje.
- **Každé repo má v `CLAUDE.md` nahoře odkaz na svou kartu v centrále**, ať session v repu
  ví, odkud si brát kontext.
- **Session v repu** z centrály čte (karta, `Znalosti/`, pravidla) a zapisuje do ní jen
  „Kde navázat", „Log", „Rozhodnutí" v kartě a řádek v `Prehled.md`. Nic dalšího.
- **Session v centrále** smí do repa sahat jen kvůli úkolům a dokumentaci (`TODO.md`,
  `CLAUDE.md`). Větší změny kódu dělej v samostatné session v repu.
- Nový kódový projekt: složka `~/Dokumenty/<nazev>` + `git init` + soukromé repo
  `Filip057/<nazev>` (zakládá Filip) + karta v `Projekty/`.

**Jak se pracuje:**
- **Hlavní session = centrála** (složka `~/Dokumenty/centrala`). Tady se plánuje, zakládají
  projekty, aktualizuje `Prehled.md` a karty. Do repa projektů se z ní dá sahat přímo
  (absolutní cesty).
- **Větší práce na projektu** (kód webu, marketing) → samostatná session ve složce repa
  projektu, spuštěná z centrály. Na konci session: `TODO.md` v repu aktualizovaný,
  „Kde navázat" + „Log" v kartě a řádek v `Prehled.md` aktualizované.
- **Konec práce na počítači = commit** (centrála i repa) a Filip pushne. Na druhém počítači
  nejdřív `git pull` ve všech repech.
- **Názvy:** složka projektu bez diakritiky (`Projekty/Web-Nova-Kostelecka/`), karta
  s diakritikou (`Web Nová Kostelecká.md`) — wikilinky jdou na název karty.

**Nový počítač:**
```bash
git clone https://github.com/Filip057/centrala.git ~/Dokumenty/centrala
ln -s ~/Dokumenty/centrala/claude/CLAUDE.md ~/.claude/CLAUDE.md
# repa projektů: viz pole `repo` v kartách → git clone do stejných cest
```

## Kde jsou úkoly (zdroj pravdy)

- **Kódový projekt** (má repo): úkoly v `TODO.md` v kořeni repa. Karta projektu
  obsahuje jen kontext, odkaz na repo a aktuální stav — úkoly **nekopírovat**.
- **Projekt bez repa** (konzultace, nápady): úkoly přímo v kartě projektu,
  sekce `## Úkoly` s checkboxy `- [ ]`.

## Pravidla práce

1. **Na začátku práce na projektu** přečti jeho kartu v `Projekty/<Název>/` a jeho `TODO.md`.
   Shrň, kde jsme skončili a co je další krok. Projdi „Otevřené otázky" a zeptej se na ty,
   které se týkají dnešní práce; odpověď zapiš na místo `❓` a otázku odškrtni.
   Každý `❓` v kartě musí mít svou otázku v „Otevřených otázkách" (dělené na „Filip" a „Na klientku").
   Totéž platí pro kartu klienta v `Klienti/` — projdi i její otevřené otázky.
2. **Když spolu vymyslíme plán**, zapiš ho do `TODO.md` / sekce Úkoly hned — ne až na konci.
3. **Po dokončení kroku** odškrtni úkol, aktualizuj „Kde navázat" + „Log" v kartě
   a řádek projektu v `Prehled.md` (stav, další krok, datum).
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
| `klient` | `Klienti/` | Pro koho pracuju — společný kontext všech jeho projektů |
| `podklad` | `Projekty/<P>/` | Inventura, research, zápis — poznámka k projektu (`projekt: "[[…]]"`), odkázaná z karty |

**Propojení jako databáze:** projekt má `klient: "[[Klient]]"` (pro koho) a `oblast: "[[Oblast]]"`
(jaký typ práce). Karta klienta i oblasti obsahuje blok ` ```base ` s filtrem
`file.hasLink(this.file)` → seznam projektů se aktualizuje sám, ručně se neudržuje.
Co platí pro všechny projekty klienta (fakturace, lidé, kanál komunikace), patří do karty
klienta, ne do každého projektu.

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
# projekt (úplný vzor: Sablony/projekt.md)
typ: projekt
nadrazeny: "[[…]]"                 # jen u podprojektu
druh: business | osobní
status: nápad | aktivní | čeká | pozastaveno | hotovo | zrušeno
priorita: vysoká | střední | nízká
oblast: "[[…]]"
klient: "[[…]]"                        # karta v Klienti/; osobní projekt: —
repo: /home/filip.prudek/Dokumenty/…   # nebo prázdné
todo: cesta k TODO.md                   # nebo "v této poznámce"
start: YYYY-MM-DD
termin: YYYY-MM-DD                      # nebo prázdné
notion: URL původní stránky             # dokud nepřevedeno
aktualizovano: YYYY-MM-DD

# klient
typ: klient
druh: firma | osoba | organizace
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
