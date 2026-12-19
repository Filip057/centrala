---
typ: projekt
nadrazeny:
druh: business
status: aktivní
priorita: střední
oblast: "[[Weby]]"
klient: "[[Eliška (E&H)]]"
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
| Hosting, doména, účty | Doména a DNS: Wedos. Hosting: Vercel, Filipův osobní účet `Filip057` (Hobby). Formulář: Formspree (klientčin). Search Console: Filip. |
| Podklady | `Podklady/` v této složce (viz Specifické pro projekt); velké zdrojové fotky a `zasilka-*.zip` jen lokálně v repu |

## Rozhodnutí
| Datum | Rozhodnutí | Proč |
|---|---|---|
| 2026-11-15 | Hlavní adresa s `www` (varianta B) | jedna adresa = žádná duplicita pro Google (podrobně v `TODO.md`) |
| 2026-12-19 | Podklady od klientky žijí v centrále, do repa se kopíruje jen to, co web potřebuje | přežijí výměnu počítače, repo zůstane čisté |
| 2026-12-19 | Reference = jen skutečné recenze z Google profilu, doslovně, bez strukturovaných dat Review | schválila klientka; smyšlené reference jsou klamavé, Google nepovoluje Review schema pro vlastní firmu |
| 2026-12-19 | Založen technický `CLAUDE.md` v repu (verzovaný, s odkazem na kartu) | hranice centrála × repo |
| 2026-12-19 | `TODO.md` se verzuje v gitu | přežije výměnu počítače |

## Otevřené otázky
> [!todo] Doplnit při práci
> Na začátku práce na projektu projdi tyto otázky a zeptej se na ty, které se práce týkají.
> Odpověď zapiš na místo `❓` v kartě a otázku odškrtni.

**Filip (víš sám):**
- [x] `druh` business (placené), `priorita` střední (2026-12-19)
- [ ] ❓ `start` projektu
- [x] `oblast` [[Weby]] (2026-12-19)
- [ ] ❓ Peníze: sazba / cena, jak a komu se fakturuje, správa po spuštění placená?
- [ ] ❓ Čas: termíny, kapacita
- [ ] ❓ Hodnota pro mě (peníze / portfolio / učení…)
- [x] Vercel: Filipův osobní účet Filip057 (2026-12-19)
- [ ] ❓ Přesun z Vercel Hobby na Cloudflare Pages „až bude čas" (2026-12-19: zatím zůstává na Vercelu; Hobby nesmí komerčně)
- [x] Podklady přesunuty do `Podklady/` v centrále (2026-12-19)
- [ ] ❓ Velké zdrojové fotky (`honza-bgoff.png`, `spolu-bgoff.png`, 52 MB) a `zasilka-*.zip` (11 MB) jsou jen lokálně — zálohovat jinam?
- [x] 1. report klientce odeslán

**Na klientku:**
- [ ] ❓ Cíl a „hotovo, když" — je cílem web + SEO, nebo i průběžná správa / marketing?
- [ ] ❓ Hodnota pro klienta (co od webu čeká — poptávky, důvěryhodnost…)
- [ ] ❓ Jaká je role Honzy ve firmě?
- [x] Skutečné reference — 4 recenze z Google, schválila klientka (2026-12-19)
- [ ] Ostatní otázky na klientku → `TODO.md` (sekce „Čeká na klientku")

## Úkoly
→ `TODO.md` v repu

## Specifické pro projekt
Podklady od klientky (původní názvy, odkazuje na ně kód v repu):
- [[Podklady/content|content.md]] — původní texty webu od klientky
- [[Podklady/PODKLADY-EH|PODKLADY-EH.md]] — seznam podkladů, které jsme po klientech chtěli
- [[Podklady/PODKLADY-FIRMY-CZ|PODKLADY-FIRMY-CZ.md]] — podklady pro založení firmy.cz
- [[Podklady/REPORT-KLIENT-2026-11-16|Report klientce 2026-11-16]] — 1. report (odeslán)
- `Podklady/new_design/`, `Podklady/eliska_sama.JPG` — vizuál a fotka od klientky

## Znalosti z projektu
- [[Google firemní profil – ověření videem]] — kandidát na znalost (postup je v `TODO.md`)

## Log
- 2026-12-19: podklady přesunuty do centrály; Vercel = účet Filip057; report odeslán
- 2026-12-19: smyšlené reference nahrazeny 4 skutečnými recenzemi z Googlu (Halák, Krahulikova, RTB, Krčmářová)
- 2026-12-19: kontrola karty — otevřené otázky doplněny, nalezeny smyšlené reference na ostrém webu
- 2026-12-19: v repu založen CLAUDE.md
- 2026-12-19: karta založena v centrále z repa; `TODO.md` přidán do gitu
