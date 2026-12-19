---
typ: projekt
nadrazeny:
druh: ❓
status: aktivní
priorita: ❓
oblast: "[[]]"
klient: Eliška (E&H účetní kancelář s.r.o.)
repo: /home/filip.prudek/Dokumenty/web_ucetni
todo: /home/filip.prudek/Dokumenty/web_ucetni/TODO.md
start: ❓
termin:
notion:
aktualizovano: 2026-12-19
---

# Web E&H účetní kancelář

## Shrnutí
Web účetní kanceláře E&H (klientka Eliška, společník Honza) na https://www.ehucetnikancelar.cz,
postavený v Astru. Web běží; teď jde hlavně o SEO a lokální viditelnost (Google firemní profil, firmy.cz).

## Kde navázat
**Stav:** Web ostrý na Vercelu, Search Console ověřená, hlavní stránka zaindexovaná (2026-11-16). Poslední commit v repu 2026-11-16.
**Další krok:** viz `TODO.md` — hlavně Google firemní profil (čeká na nové ověřovací video od Honzy) a založení firmy.cz.
**Blokuje:** Honza — ověřovací video do Google firemního profilu.
**Čeká na push:** skutečné reference z Google recenzí (v `main` 2026-12-19) — do pushnutí je na ostrém webu pořád smyšlené znění.

## Cíl a „hotovo, když"
- Cíl: ❓ (z TODO: dostat E&H do výsledků Googlu pro „účetní Břeclav" a online po ČR)
- Hotovo, když: ❓

## Proč
- Hodnota pro klienta / pro koho: ❓
- Hodnota pro mě: ❓

## Rozsah
**Součástí je:**
- Web (Astro), nasazení, doména, SEO, Google firemní profil, firmy.cz (podle `TODO.md`)

**Součástí NENÍ:**
- Doména ehucetnikancelar.com a e-mail na ní (spravuje někdo jiný, nesahat)

## Podprojekty
—

## Lidé a role
| Kdo | Role | Co od něj potřebuju / co dodává |
|---|---|---|
| Eliška | klientka, rozhoduje | schvaluje texty a návrhy |
| Honza (Jan) | ❓ role ve firmě | ověřovací video do Google profilu, reference |

## Podmínky
- Peníze: ❓
- Čas: ❓
- Omezení: Vercel Hobby podle podmínek nesmí sloužit komerčně → zvážit přesun (viz Otevřené otázky)

## Kde co je
| Co | Kde |
|---|---|
| Repo | `~/Dokumenty/web_ucetni`, GitHub `Filip057/web_ucetni` (soukromé) |
| Web / prostředí | https://www.ehucetnikancelar.cz (Vercel, auto-deploy z `main`) |
| Hosting, doména, účty | Doména a DNS: Wedos. Hosting: Vercel (Filipův účet ❓). Formulář: Formspree (klientčin). Search Console: Filip. |
| Podklady | v repu (gitignorované): `PODKLADY-EH.md`, `PODKLADY-FIRMY-CZ.md`, `REPORT-KLIENT-*` |

## Rozhodnutí
| Datum | Rozhodnutí | Proč |
|---|---|---|
| 2026-11-15 | Hlavní adresa s `www` (varianta B) | jedna adresa = žádná duplicita pro Google (podrobně v `TODO.md`) |
| 2026-12-19 | Reference = jen skutečné recenze z Google profilu, doslovně, bez strukturovaných dat Review | schválila klientka; smyšlené reference jsou klamavé, Google nepovoluje Review schema pro vlastní firmu |
| 2026-12-19 | Založen technický `CLAUDE.md` v repu (verzovaný, s odkazem na kartu) | hranice centrála × repo |
| 2026-12-19 | `TODO.md` se verzuje v gitu | přežije výměnu počítače |

## Otevřené otázky
> [!todo] Doplnit při práci
> Na začátku práce na projektu projdi tyto otázky a zeptej se na ty, které se práce týkají.
> Odpověď zapiš na místo `❓` v kartě a otázku odškrtni.

**Filip (víš sám):**
- [ ] ❓ `druh` (business / osobní) a `priorita`
- [ ] ❓ `start` projektu
- [ ] ❓ `oblast` — do jaké oblasti v `Oblasti/` patří (žádná zatím neexistuje, návrh: „Weby")
- [ ] ❓ Peníze: sazba / cena, jak a komu se fakturuje, správa po spuštění placená?
- [ ] ❓ Čas: termíny, kapacita
- [ ] ❓ Hodnota pro mě (peníze / portfolio / učení…)
- [ ] ❓ Vercel: čí je to účet (Filipův?)
- [ ] ❓ Hosting: zůstat na Vercelu (Pro tarif) / Cloudflare Pages / Wedos? (Hobby nesmí komerčně)
- [ ] ❓ Podklady (`PODKLADY-*`, `REPORT-*`, `content.md`) jsou v repu gitignorované → přesunout do složky projektu v centrále?
- [ ] ❓ Byl 1. report klientce (`REPORT-KLIENT-2026-11-16.txt`) odeslán?

**Na klientku:**
- [ ] ❓ Cíl a „hotovo, když" — je cílem web + SEO, nebo i průběžná správa / marketing?
- [ ] ❓ Hodnota pro klienta (co od webu čeká — poptávky, důvěryhodnost…)
- [ ] ❓ Jaká je role Honzy ve firmě?
- [x] Skutečné reference — 4 recenze z Google, schválila klientka (2026-12-19)
- [ ] Ostatní otázky na klientku → `TODO.md` (sekce „Čeká na klientku")

## Úkoly
→ `TODO.md` v repu

## Specifické pro projekt
—

## Znalosti z projektu
- [[Google firemní profil – ověření videem]] — kandidát na znalost (postup je v `TODO.md`)

## Log
- 2026-12-19: smyšlené reference nahrazeny 4 skutečnými recenzemi z Googlu (Halák, Krahulikova, RTB, Krčmářová)
- 2026-12-19: kontrola karty — otevřené otázky doplněny, nalezeny smyšlené reference na ostrém webu
- 2026-12-19: v repu založen CLAUDE.md
- 2026-12-19: karta založena v centrále z repa; `TODO.md` přidán do gitu
