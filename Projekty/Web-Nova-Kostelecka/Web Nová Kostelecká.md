---
typ: projekt
nadrazeny:
druh: business
status: aktivní
priorita: vysoká
oblast: "[[Weby]]"
klient: "[[Eliška (E&H)]]"
repo:
todo: v této poznámce
start: 2026-12-19
termin:                    # co nejdřív (2026-12-19)
notion:
aktualizovano: 2026-12-19
---

# Web Nová Kostelecká

## Shrnutí
Převzetí a přepis webu https://novakostelecka.cz (prodej bytů v projektu Kostelecká) z .NET do Astra,
stejný stack jako weby pro E&H. Obsah a adresa zůstávají, mění se technologie, správa a trochu design.
Klíčové: **zachovat (a zlepšit) SEO** — Google musí nový web brát jako ten samý.

## Kde navázat
**Stav:** Založeno 2026-12-19. Proveden první rychlý průzkum ostrého webu (viz Specifické pro projekt).
**Další krok:** Filip dodá předávací protokol (bez osobních údajů) a přístup do Google Search Console → inventura URL a obsahu.
**Blokuje:** podklady od Filipa (protokol, přístupy).

## Cíl a „hotovo, když"
- Cíl: stejný web na Astru, hostovaný u nás, stejná doména, SEO zachované nebo lepší
- Hotovo, když:
  - všechny dnešní URL buď fungují stejně, nebo vedou 301 na odpovídající novou stránku
  - Search Console po přepnutí neukazuje nárůst chyb 404 / pokles indexovaných stránek
  - ❓ další podmínky (formulář, správa ceníku/dostupnosti bytů…)

## Proč
- Hodnota pro klienta / pro koho: ❓
- Hodnota pro mě: ❓

## Rozsah
**Součástí je:**
- Přepis do Astra, mírná úprava designu, nasazení, přepnutí DNS, 301 přesměrování, SEO

**Součástí NENÍ:**
- Změna obsahu (zůstává stejný) — ❓ potvrdit
- Pošta na doméně — ❓ zjistit, kde běží (MX), a nesahat na ni

## Podprojekty
—

## Lidé a role
| Kdo | Role | Co od něj potřebuju / co dodává |
|---|---|---|
| Eliška (E&H Prime Solutions) | zadává a platí | podklady, přístupy, schválení |
| Handel Reality | ❓ prodej (kontakt na webu info@handelreality.cz) | ❓ |
| projektydolezel.cz | ❓ (odkaz na webu) | ❓ |
| předchozí správce / autor .NET webu | předává | předávací protokol, FTP |

## Podmínky
- Peníze: ❓
- Čas: ❓
- Omezení: doména zůstává stejná; přístupové údaje (FTP, hesla) **nikdy do gitu ani do centrály** — jen do správce hesel

## Kde co je
| Co | Kde |
|---|---|
| Repo | ❓ zatím není (návrh: `~/Dokumenty/web_novakostelecka` + soukromý GitHub) |
| Web / prostředí | https://novakostelecka.cz — ASP.NET MVC na IIS |
| Hosting, doména, účty | hosting ❓ (FTP přístup máme), registrátor/DNS ❓, Search Console ❓ |
| Podklady | předávací protokol (PDF) — do `_privatni/` v této složce (gitignorované), nebo jen výtah bez osobních údajů |

## Rozhodnutí
| Datum | Rozhodnutí | Proč |
|---|---|---|
| 2026-12-19 | Hosting Cloudflare Pages | zdarma i komerčně; nové weby jdou na Cloudflare Pages |
| 2026-12-19 | Termín: co nejdřív, nejvyšší priorita | pálí nejvíc |
| 2026-12-19 | Stack Astro (jako web_ucetni a web_ehprimesolutions) | jednotná technologie a správa |
| 2026-12-19 | Doména a obsah zůstávají, mění se technologie a design | zachovat SEO a historii v Googlu |

## Otevřené otázky
> [!todo] Doplnit při práci
> Na začátku práce na projektu projdi tyto otázky a zeptej se na ty, které se práce týkají.
> Odpověď zapiš na místo `❓` v kartě a otázku odškrtni.

**Filip (víš sám):**
- [x] `druh` business (placené), `priorita` vysoká (2026-12-19)
- [x] Termín: co nejdřív, nejvíc pálí ze všech projektů (2026-12-19)
- [x] `oblast` [[Weby]] (2026-12-19)
- [x] Zadavatel a plátce: Eliška přes E&H Prime Solutions (2026-12-19)
- [ ] ❓ Peníze: cena přepisu, správa po spuštění
- [ ] ❓ Čas: kapacita
- [ ] ❓ Hodnota pro klienta a pro mě
- [x] Hosting: Cloudflare Pages (2026-12-19)
- [ ] ❓ Cloudflare účet: tvůj, nebo klientčin?
- [ ] ❓ Kdo je předchozí správce / autor .NET webu a je s ním kontakt?
- [ ] ❓ Název repa (návrh `web_novakostelecka`) — založíš na GitHubu?

**Z předávacího protokolu / od klienta:**
- [ ] ❓ Jak se dnes aktualizují byty (ceny, dostupnost) — má .NET web administraci / databázi? Kdo to bude dělat po přepisu?
- [ ] ❓ Kam vede kontaktní formulář a co s ním po přepisu?
- [ ] ❓ Je web v Search Console? Kdo má přístup?
- [ ] ❓ Kde je doména registrovaná, kdo spravuje DNS, kde běží e-mail (MX)?
- [ ] ❓ Kde je hosting (u koho, do kdy zaplacený, kdo ho zruší po přepnutí)?
- [ ] ❓ Měří se něco (analytika)? Na úvodní stránce žádný měřicí kód není.
- [ ] ❓ Obsah zůstává 1:1, nebo se smí upravovat? Kdo schvaluje nový design?
- [ ] ❓ Role Handel Reality a projektydolezel.cz (odkazy na webu)

## Úkoly
Postup migrace se zachováním SEO (repo zatím není; po založení přesunout do `TODO.md` v repu):

**1. Inventura (před psaním kódu)**
- [ ] Filip: předávací protokol (výtah bez osobních údajů) + přístupy do správce hesel
- [ ] Získat přístup do Search Console (nebo ověřit doménu přes DNS) a stáhnout: indexované stránky, dotazy, odkazy
- [ ] Zjistit, jak web vypadá v Googlu (`site:novakostelecka.cz`), co je zaindexované
- [ ] Projít celý web crawlerem → seznam všech URL (včetně detailů bytů pod `/Home/Units`), titulky, popisy, nadpisy, obrázky
- [ ] Stáhnout obsah a obrázky (FTP + crawl), zálohovat celý současný web

**2. Přepis**
- [ ] Založit repo (Astro + Tailwind), převzít strukturu z web_ucetni
- [ ] Mapa URL: stará → nová (ideálně nové hezké URL + 301 ze starých `/Home/...`)
- [ ] Zachovat titulky, meta description, texty; doplnit canonical, sitemap.xml, robots.txt, strukturovaná data (dnes chybí)
- [ ] Řešení ceníku/dostupnosti bytů a formuláře
- [x] Rozhodnout hosting — Cloudflare Pages
- [ ] DNS: zjistit registrátora/DNS; apex doména na Cloudflare Pages vyžaduje zónu na Cloudflare (MX přepsat 1:1)

**3. Přepnutí**
- [ ] Nasadit na náhledovou adresu, zkontrolovat všechny staré URL (301 → 200)
- [ ] Přepnout DNS (MX beze změny), ověřit HTTPS a www/bez www
- [ ] Search Console: odeslat sitemapu, sledovat chyby 2–4 týdny

## Specifické pro projekt

### Průzkum ostrého webu (2026-12-19, curl)
- ASP.NET MVC 5.2 na IIS 10 (`X-AspNetMvc-Version: 5.2`).
- Stránky: `/`, `/Home/About`, `/Home/Units`, `/Home/Gallery`, `/Home/Location`, `/Home/Contact`, `/Home/Privacy`.
- `<title>`: „Nová Kostelecká - Nová Kostelecká"; description: „Vyberte si nový byt v projektu Kostelecká. Dispozice 2+kk až 3+kk, moderní standardy, dostupnost a přehled cen."
- **Chybí** `sitemap.xml` i `robots.txt` (404), chybí canonical, žádná analytika na úvodní stránce.
- Požadavek `HEAD` na úvodní stránku končí 302 → `/Home/Error` → 500 (GET funguje). Nový web to vyřeší.
- Odkazy ven: Instagram `nova_kostelecka`, projektydolezel.cz, e-mail info@handelreality.cz.

## Znalosti z projektu
- [[Migrace webu se zachováním SEO]] — kandidát na znalost (vznikne z tohoto projektu)

## Log
- 2026-12-19: zadavatel E&H Prime, termín co nejdřív, hosting Cloudflare Pages
- 2026-12-19: kontrola karty — otevřené otázky doplněny
- 2026-12-19: založeno, první průzkum webu, plán migrace
