---
typ: projekt
nadrazeny:
druh: business
status: aktivní
priorita: vysoká
oblast: "[[Weby]]"
klient: "[[Eliška (E&H)]]"
repo: /home/filip.prudek/Dokumenty/web_novakostelecka
todo: /home/filip.prudek/Dokumenty/web_novakostelecka/TODO.md
start: 2026-12-19
termin:                    # co nejdřív (2026-12-19)
notion:
aktualizovano: 2026-12-20
---

# Web Nová Kostelecká

## Shrnutí
Převzetí a přepis webu https://novakostelecka.cz (prodej bytů v projektu Kostelecká) z .NET do Astra,
stejný stack jako weby pro E&H. Obsah a adresa zůstávají, mění se technologie, správa a trochu design.
Klíčové: **zachovat (a zlepšit) SEO** — Google musí nový web brát jako ten samý.

## Kde navázat
**Stav:** Web zmapován, záloha hostingu hotová (2026-12-20), sepsaná [[Strategie přepisu]] s riziky a plánem po fázích.
**Další krok:** fáze 0 (otázky na Elišku: správa stavů, příjemci formulářů, obsah 1:1, schvalování designu) a souběžně fáze 1–2 podle [[Strategie přepisu]]: data bytů, kostra Astra, návrh designu ke schválení.
**Blokuje:** spuštění blokují přístupy k DNS/registrátorovi a rozhodnutí o správě stavů; samotný vývoj nic neblokuje.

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
| Handel Reality | prodej bytů — na webu jako prodejce uvedena Ing. Eliška Hřebíková | — |
| Nová Kostelecká s.r.o. (IČO 23722550) | provozovatel webu a správce OÚ podle zásad na webu | ❓ kontaktní osoba |
| projektydolezel.cz | ❓ (odkaz na webu) | ❓ |
| předchozí správce / autor .NET webu | předává | předávací protokol, FTP |

## Podmínky
- Peníze: ❓
- Čas: ❓
- Omezení: doména zůstává stejná; přístupové údaje (FTP, hesla) **nikdy do gitu ani do centrály** — jen do správce hesel

## Kde co je
| Co | Kde |
|---|---|
| Repo | `~/Dokumenty/web_novakostelecka` (lokálně od 2026-12-19), GitHub `Filip057/web_novakostelecka` ❓ založit |
| Web / prostředí | https://novakostelecka.cz — ASP.NET MVC na IIS |
| Hosting, doména, účty | Nově: Cloudflare Pages (Filipův účet). Dnes: hosting a DNS **AspOne**, e-mail **Forpsi** (`info@novakostelecka.cz`), registrátor ❓, Search Console ❓ |
| Podklady | `Podklady/` v této složce: předávací protokol, brand manuál, Lamela v praxi (PDF) — shrnutí viz Specifické pro projekt |

## Rozhodnutí
| Datum | Rozhodnutí | Proč |
|---|---|---|
| 2026-12-19 | Nové URL česky a malými písmeny (`/byty/1h1/`), staré `/Home/...` 301 přesměrovat | čitelné URL; přesměrování drží SEO |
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
- [x] Cloudflare účet: Filipův (2026-12-19)
- [ ] ❓ Kdo je předchozí správce / autor .NET webu a je s ním kontakt? (v protokolu nevyplněno)
- [ ] ❓ Smlouva o zpracování OÚ a mlčenlivosti s Nová Kostelecká s.r.o. (doporučuje protokol) — uzavřít?
- [ ] ❓ ZIP se zdrojovým kódem a přístupy z bodu 9 (FTP, /Admin, schránka, hosting, doména) — kdy a jak je dostaneme?
- [ ] ❓ Statistiky návštěvnosti z `/Admin` — chceme je převzít (srovnání před/po)?
- [x] Repo `web_novakostelecka` (lokálně založeno 2026-12-19)
- [ ] ❓ GitHub repo `Filip057/web_novakostelecka` — založíš?
- [x] Brand manuál dodán (2026-12-19) → [[Brand manuál – shrnutí]]
- [ ] ❓ Platí brand manuál (v1.0) pro nový web jako finální, nebo je to ještě návrh? („Lamela v praxi" je označená jako prvotní návrh)

**Na klientku (Eliška) / z předávacího protokolu:**
- [x] Dnes: ceny a stavy mění klient v administraci `/Admin`, data v `App_Data/stavy.json` (protokol)
- [x] Formuláře: e-mail přes SMTP schránky info@novakostelecka.cz, příjemci ve `Web.config` (protokol)
- [ ] ❓ Komu mají chodit poptávky z nového webu (To / Bcc)? Odpověď má jít na odesílatele (dnes nejde).
- [ ] ❓ Je web v Search Console? Kdo má přístup?
- [x] DNS a hosting AspOne, e-mail Forpsi (2026-12-19, z DNS)
- [ ] ❓ U koho je doména registrovaná a kdo má přístup do DNS u AspOne?
- [ ] ❓ Hosting AspOne: do kdy zaplacený, kdo platí, kdo ho zruší po přepnutí?
- [x] Analytika: žádná na celém webu (2026-12-19)
- [ ] ❓ Chce klientka v novém webu měření (GA4 / Seznam) a cookie lištu?
- [ ] ❓ Obsah zůstává 1:1, nebo se smí upravovat? Kdo schvaluje nový design?
- [ ] ❓ Role projektydolezel.cz („Projekty Doležel“ v patičce) — developer/architekt?
- [ ] ❓ Chybí PDF dispozic pro 4. NP (4H1–4H5) — záměr, nebo dodat?
- [ ] ❓ Formuláře: stačí služba třetí strany (Formspree, data přes USA), nebo vlastní odesílání (Pages Function + e-mailová služba)? (Filip)
- [ ] ❓ 26, nebo 27 bytů? (úvod, patička i brand manuál uvádí 26, seznam 27 — potvrzuje i protokol)
- [ ] ❓ **Eliška:** Stavy a ceny bytů dnes mění klient sám v `/Admin`. Po přepisu: nechat jednoduše přes Filipa (pošle změnu, Filip upraví), nebo udělat CMS, kde to změní sami? (Kdo to dnes v `/Admin` dělá a jak často?)
- [ ] ❓ **Eliška – potvrdit:** Ví vlastník (Nová Kostelecká s.r.o.) i předávající, že .NET web nahrazujeme novým, ne jen upravujeme? (Filip to psal Elišce, ta to předala dál; protokol ale mluví o „spolupráci na úpravách". Potvrdit ještě jednou, ideálně písemně.)

## Úkoly
→ `TODO.md` v repu

## Specifické pro projekt

- [[Strategie přepisu]] — co starý web umí, kde potřebuje server, rizika, plán po fázích
- [[Předávací protokol – shrnutí]] — co se předává, technika, otevřené body, dopady na náš postup
- [[Brand manuál – shrnutí]] — barvy, písma, logo, lamela (zadání pro design)
- [[Inventura webu 2026-12-19]] — kompletní inventura: URL a návrh přesměrování, byty, formuláře, SEO, DNS/e-mail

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
- 2026-12-20: rozbor zálohy (admin, statistiky, formuláře, zoom karet) a [[Strategie přepisu]] — plán v 9 fázích
- 2026-12-20: plná záloha hostingu přes FTP (vč. App_Data) v `web_novakostelecka/puvodni-kod/hosting-2026-12-20/`; osobní údaje návštěvníků v ní nejsou, jen hesla (smtp, admin)
- 2026-12-20: správa stavů bytů (přes Filipa vs CMS) a potvrzení nahrazení webu přesunuty jako otázky na Elišku
- 2026-12-19: zpracován předávací protokol a brand manuál, PDF v `Podklady/`
- 2026-12-19: zmapován a zazálohován veřejný web (34 stránek, 27 bytů, 67 MB) → [[Inventura webu 2026-12-19]]
- 2026-12-19: založeno lokální repo `web_novakostelecka`, úkoly přesunuty do `TODO.md`
- 2026-12-19: zadavatel E&H Prime, termín co nejdřív, hosting Cloudflare Pages
- 2026-12-19: kontrola karty — otevřené otázky doplněny
- 2026-12-19: založeno, první průzkum webu, plán migrace
