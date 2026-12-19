---
typ: projekt
nadrazeny:
druh: business
status: aktivní
priorita: nízká
oblast: "[[Weby]]"
klient: "[[ODS Břeclav]]"
repo: /home/filip.prudek/Dokumenty/ods bv web
todo: /home/filip.prudek/Dokumenty/ods bv web/TODO.md
start: ❓
termin:
notion:
aktualizovano: 2026-12-19
---

# Web ODS Břeclav

## Shrnutí
Web volební kampaně ODS Břeclav do komunálních voleb (9.–10. 10. 2026) na https://www.ods-breclav.cz.
Vedlejší projekt, zdarma.

## Kde navázat
**Stav:** Web spuštěný, volby proběhly. Poslední commit 2026-09-29. Hlavička `TODO.md` uvádí stav k 2026-08-13, ale program (bod 2) je odškrtnutý → TODO je novější, hlavička zastaralá.
**Další krok:** přestavba z kampaňového na povolební (reprezentační) web místní organizace — plán v `TODO.md`.
**Blokuje:** —

## Cíl a „hotovo, když"
- Cíl (od 2026-12-19): reprezentační web místní organizace ODS Břeclav — infografiky, články, průběžné budování obsahu, aby byl web do dalších voleb lépe dohledatelný v rámci Břeclavi
- Původní cíl kampaně (splněno, volby 10/2026): občan rychle najde lidi, program, akce a kontakt
- Hotovo, když: ❓ (po volbách)

## Proč
- Hodnota pro klienta / pro koho: kampaň ODS Břeclav
- Hodnota pro mě: ❓ (zdarma)

## Rozsah
**Součástí je:**
- Statický web (HTML/CSS/JS), formuláře přes Google Apps Script, GA4, Search Console

**Součástí NENÍ:**
- Pošta na doméně (MX u Thinline, nesahat)

## Podprojekty
—

## Lidé a role
| Kdo | Role | Co od něj potřebuju / co dodává |
|---|---|---|
| ❓ | kontakt za ODS Břeclav | |
| lidé z ODS | autoři článků | články na povolební web |
| Filip (+ Claude) | správce webu | infografiky, data, úpravy webu |

## Podmínky
- Peníze: zdarma
- Čas: ❓
- Omezení: newsletter nesmí odejít bez double opt-in a odhlašovacího odkazu (viz `TODO.md`)

## Kde co je
| Co | Kde |
|---|---|
| Repo | `~/Dokumenty/ods bv web`, GitHub `Filip057/ods-bv-web` (soukromé) |
| Web / prostředí | https://www.ods-breclav.cz (Vercel) |
| Hosting, doména, účty | Vercel; pošta Thinline; GA4 `G-XPLDHHN8CW` |
| Podklady | v repu |

## Rozhodnutí
| Datum | Rozhodnutí | Proč |
|---|---|---|
| 2026-12-19 | Web po volbách přestavět na povolební reprezentační web, průběžně budovat obsah (infografiky, články) | lepší dohledatelnost v Břeclavi do dalších voleb |
| 2026-12-19 | `TODO.md` se verzuje v gitu (na web nejde díky `.vercelignore`) | přežije výměnu počítače |

## Otevřené otázky
> [!todo] Doplnit při práci
> Na začátku práce na projektu projdi tyto otázky a zeptej se na ty, které se práce týkají.
> Odpověď zapiš na místo `❓` v kartě a otázku odškrtni.

**Filip (víš sám):**
- [x] Po volbách: přestavět na povolební reprezentační web a budovat obsah do dalších voleb (2026-12-19)
- [ ] ❓ „Hotovo, když" pro přestavbu (co musí povolební web umět při spuštění?)
- [x] Obsah: kombinace — infografiky a data Filip (s Claudem), články lidé z ODS (2026-12-19)
- [x] `druh` business, zdarma (2026-12-19)
- [x] `oblast` [[Weby]] (2026-12-19)
- [ ] ❓ `start` projektu
- [ ] ❓ Hodnota pro mě (portfolio / vztahy / ideově…)
- [ ] ❓ Čas: kolik do toho ještě chceš dávat
- [ ] ❓ Kontaktní osoba za ODS Břeclav (kdo rozhoduje, kdo dodává obsah)
- [ ] ❓ Vercel: čí účet, kdo platí doménu a kdo je její držitel
- [ ] ❓ Pokud web zůstává: GA4 uchovávání dat a newsletter (double opt-in) z `TODO.md` ještě platí?

## Úkoly
→ `TODO.md` v repu

## Specifické pro projekt
—

## Znalosti z projektu
- [[Migrace z WordPressu – přesměrování starých URL]] — kandidát na znalost (18 starých adres přesměrováno ve `vercel.json`)

## Log
- 2026-12-19: rozhodnuto o přestavbě na povolební web
- 2026-12-19: kontrola karty — otevřené otázky doplněny
- 2026-12-19: odkaz na kartu v CLAUDE.md repa
- 2026-12-19: karta založena v centrále z repa; `TODO.md` přidán do gitu
