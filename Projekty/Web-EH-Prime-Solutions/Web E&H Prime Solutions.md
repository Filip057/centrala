---
typ: projekt
nadrazeny:
druh: business
status: čeká
priorita: nízká
oblast: "[[Weby]]"
klient: "[[Eliška (E&H)]]"
repo: /home/filip.prudek/Dokumenty/web_ehprimesolutions
todo: /home/filip.prudek/Dokumenty/web_ehprimesolutions/TODO.md
start: 2026-11-17
termin:
notion:
aktualizovano: 2026-12-19
---

# Web E&H Prime Solutions

## Shrnutí
Přepis webu https://ehprimesolutions.cz (marketing pro developery a firmy, klientka Eliška)
z WordPressu do Astra ve stejném vzhledu jako web účetní kanceláře.

## Kde navázat
**Stav:** Astro verze hotová v repu (poslední commit 2026-11-27). Na produkci od 2026-11-27 dočasná stránka „Nový web brzy" (vlastní WP plugin, HTTP 503). Klientka volí mezi upraveným WordPressem a Astrem.
**Další krok:** odpovědi klientky (nadpis úvodu, podklady k novému projektu, logo) → rozhodnutí WP vs. Astro → záloha WP a první deploy (viz `TODO.md`).
**Blokuje:** Eliška (rozhodnutí a podklady); FTP přístup k Wedosu (od předchozího správce).
**Pozn.:** repo na GitHubu existuje a je pushnuté (2026-11-27); jestli jsou vložené FTP secrets, nevíme.

## Cíl a „hotovo, když"
- Cíl: web ve stejném vzhledu jako ehucetnikancelar.cz, s novou strukturou (úvod → developeři / firmy a značky)
- Hotovo, když: ❓

## Proč
- Hodnota pro klienta / pro koho: sladěné weby obou firem
- Hodnota pro mě: ❓

## Rozsah
**Součástí je:**
- Web (Astro nebo upravený WP), nasazení na Wedos přes GitHub Actions → FTPS
- Sekce pro další projekt klientky (podklady chybí: název, popis, odkaz, obrázky)

**Součástí NENÍ:**
- Změna DNS a MX (e-maily běží na Wedosu)

## Podprojekty
—

## Lidé a role
| Kdo | Role | Co od něj potřebuju / co dodává |
|---|---|---|
| Eliška | klientka, rozhoduje | volba varianty, texty, podklady, logo |
| předchozí správce | — | přihlášení k Wedosu (klientka mu napíše) |

## Podmínky
- Peníze: ❓
- Čas: ❓
- Omezení: účet u Wedosu je klientčin (faktury chodí jí), držitelkou domény zůstává ona, Filip jen spravuje; před nasazením zálohovat WP
- Omezení: Eliška měla problém u finančního úřadu s výčtem „reality, financování, marketing a účetnictví" → z dočasné stránky odstraněno, v Astro webu ještě je, před spuštěním vyjasnit
- Omezení: prodej (Handel Reality), financování a účetnictví jen přes partnery, formulace ve 3. osobě; bez cen, bez maklerkazmoravy, bez jména účetní kanceláře

## Kde co je
| Co | Kde |
|---|---|
| Repo | `~/Dokumenty/web_ehprimesolutions`, GitHub `Filip057/web_ehprimesolutions` (soukromé) |
| Web / prostředí | https://ehprimesolutions.cz (WordPress + dočasná stránka) |
| Hosting, doména, účty | Wedos (klientčin účet): doména, DNS, hosting, CDN, e-maily |
| Podklady | `Podklady/` v této složce (viz Specifické pro projekt) |

## Rozhodnutí
| Datum | Rozhodnutí | Proč |
|---|---|---|
| 2026-11-17 | Astro statický build, nasazení na Wedos (ne Vercel) | hosting zaplacený, e-maily na něm (podrobně v `CLAUDE.md` repa) |
| 2026-11-21 | Klientce nabídnuty 2 varianty: upravený WordPress (Filip upravuje sám, přes staging) / Astro | volba na klientce |
| 2026-11-27 | Struktura podle `zadani.md`: úvod + rozcestník → developeři / firmy a značky; „Bydlení a investice" smazáno | makléřská činnost není předmětem s.r.o. |
| 2026-11-27 | Produkce „shozena" na dočasnou stránku „Nový web brzy" (rozhodla Eliška) | — |
| 2026-12-19 | Klientský kontext přesunut z `CLAUDE.md` repa do karty; `CLAUDE.md` se verzuje | hranice centrála × repo |
| 2026-12-19 | Úkoly přesunuty z `CLAUDE.md` do verzovaného `TODO.md` | `CLAUDE.md` je gitignorovaný → úkoly by se ztratily |

## Otevřené otázky
> [!todo] Doplnit při práci
> Na začátku práce na projektu projdi tyto otázky a zeptej se na ty, které se práce týkají.
> Odpověď zapiš na místo `❓` v kartě a otázku odškrtni.

**Filip (víš sám):**
- [x] `druh` business (placené), `priorita` nízká — čeká na klientku (2026-12-19)
- [x] `oblast` [[Weby]] (2026-12-19)
- [ ] ❓ Peníze: cena / sazba, fakturace
- [ ] ❓ Čas: termín spuštění, kapacita
- [ ] ❓ Hodnota pro mě
- [ ] ❓ Máš už FTP přístup k Wedosu? Jsou v GitHubu vložené secrets `FTP_*`?
- [ ] ❓ Probíhá ještě varianta „upravený WordPress" (staging), nebo se čeká jen na volbu klientky?
- [x] Podklady přesunuty do `Podklady/` v centrále (2026-12-19)

**Na klientku:**
- [ ] ❓ „Hotovo, když" — co musí web splnit, aby byl předaný?
- [ ] ❓ Volba varianty: upravený WordPress, nebo Astro?
- [ ] Ostatní otázky na klientku (nadpis, nový projekt, logo, lokalita…) → `TODO.md`

## Úkoly
→ `TODO.md` v repu

## Specifické pro projekt
Podklady od klientky (původní názvy, odkazuje na ně kód v repu):
- [[Podklady/zadani|zadani.md]] — zadání od Elišky z 2026-11-26 (pozice firmy, struktura)
- [[Podklady/STRATEGIE|STRATEGIE.md]] — strategie a varianty struktury webu
- `Podklady/Zadání pro webaře.docx` — původní zadání
- `Podklady/graphics/` — karusely ze sociálních sítí, nabídka „E&H – sociální sítě.pdf"

## Znalosti z projektu
- [[Astro na Wedos přes GitHub Actions a FTPS]] — kandidát na znalost

## Log
- 2026-12-19: podklady přesunuty do centrály
- 2026-12-19: kontrola karty — otevřené otázky doplněny
- 2026-12-19: CLAUDE.md repa jen technický + odkaz na kartu, verzovaný
- 2026-12-19: karta založena v centrále z repa; úkoly do `TODO.md`
