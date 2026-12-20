---
typ: podklad
projekt: "[[Web Nová Kostelecká]]"
vytvoreno: 2026-12-20
aktualizovano: 2026-12-20
---

# Strategie přepisu webu Nová Kostelecká (2026-12-20)

> [!important] Změna strategie 2026-12-20: přestylovat stávající .NET web
> Místo přepisu do Astra měníme jen vizuál stávajícího webu. Kostra (administrace, formuláře,
> statistiky), URL, hosting AspOne, DNS a e-mail zůstávají. Níže původní analýza přepisu (pro případ,
> že by se .NET později opustil) — rizika DNS, formulářů a správy stavů tím odpadají.

## Aktuální postup: nový vizuál na stávajícím webu
**Proč to jde:** šablony `Views/*.cshtml` leží na serveru jako text a IIS je překládá při běhu;
vzhled je v `css/site.css`. Vzhled, rozložení i texty jdou změnit bez zdrojového kódu C#.

**Repo `web_novakostelecka`:**
- `www/` — upravitelná kopie ostrého webu: `Views/`, `css/`, `js/`, `images/`, `docs/`, `lib/`.
  Nikdy `App_Data/`, `Web.config`, `bin/` (hesla, ostrá data, kód).
- `preview/` — skript, který z HTML vygenerovaného dnešními šablonami (záloha `puvodni-web/html/`)
  sestaví statický náhled s novým CSS → Vercel (`*.vercel.app`), noindex, formuláře vypnuté.
- Pravidlo: každá změna HTML struktury v náhledu se zároveň udělá v `.cshtml`, aby náhled = ostrý web.

**Fáze:**
1. Příprava: `www/`, skript náhledu, GitHub repo + Vercel (Filip)
2. Nový vizuál: tokeny a písma z brand manuálu, layout, úvod, seznam bytů, detail, ostatní stránky
3. SEO v šablonách: titulek a popis pro každou stránku i byt (přes `ViewBag`), H1, canonical, `sitemap.xml`, `robots.txt`
4. Schválení Eliškou na náhledu
5. Noční nasazení: plná záloha FTP → nahrát jen `Views/`, `css/`, `js/`, písma, obrázky → kontrolní
   seznam (7 stránek, detaily bytů, `/Admin`, testovací e-mail, mobil) → při chybě nahrát soubory ze zálohy

**Rizika:**
- Šablony nejdou na Linuxu spustit — překlep v `.cshtml` se projeví až na ostrém webu (500 na dané
  stránce). Minimalizovat změny struktury, nasazovat po stránkách, mít zálohu po ruce.
- IIS nemusí posílat `.woff2` (MIME) — ověřit předem testovacím souborem (souhlas Filipa ❓).
- `Web.config` neměnit (restart aplikace, hesla). `App_Data` nepřepsat (stavy, které Eliška mezitím mění).
- Logika (odpověď na poptávku zájemci, soft 404, chyba HEAD) bez zdrojáků C# nejde změnit.
- Vercel Hobby je nekomerční — náhled pro klientku je na hraně (❓ Vercel Pro).

---

# Původní analýza: přepis do Astra (odloženo 2026-12-20)

Vychází z [[Inventura webu 2026-12-19]], [[Předávací protokol – shrnutí]], [[Brand manuál – shrnutí]]
a z rozboru zálohy hostingu (`web_novakostelecka/puvodni-kod/hosting-2026-12-20/`: šablony
`Views/`, `js/`, `css/`, struktura `App_Data`; hesla se nečtou).

## Co starý web ve skutečnosti umí
Není to landing page, ale malá aplikace. Kromě 7 obsahových stránek:

| Funkce | Jak to funguje dnes | Náročnost na statickém hostingu |
|---|---|---|
| Seznam 27 bytů | filtry dispozice / budova / podlaží / stav, přepínač mřížka ↔ tabulka, počítadlo | nízká (JS v prohlížeči) |
| Detail bytu | specifikace, interiéry s lightboxem, karta bytu v modalu se zoomem (tlačítka, dvojklik, Ctrl+kolečko, posun tažením), 2 PDF katalogy, kontakt prodejce | střední (zoom komponenta) |
| Poptávka u každého bytu | formulář s ID bytu, u rezervovaného jiná hláška, u prodaného formulář skrytý | **vyžaduje server** (odeslání e-mailu) |
| Kontaktní formulář | SMTP přes schránku info@novakostelecka.cz | **vyžaduje server** |
| Administrace `/Admin` | stavy a ceny 27 bytů, validace ceny, neuložené změny, filtr budovy, log změn, historie verzí (27 snímků od 2026-10-20) | **vyžaduje server + přihlášení** |
| Admin – e-mail | nastavení hesla SMTP, testovací e-mail, log chyb | nahradí nastavení služby |
| Admin – statistiky | vlastní měření: návštěvy po dnech, stránky, zdroje, zařízení, zobrazení bytů, poptávky, filtr botů | nahradí analytika |
| Lokalita | iframe mapy.com | nízká |

**Pozor:** v záloze není zdrojový kód C# (jen zkompilovaná `Kostelecka.dll`). Data bytů
(plochy, balkony, interiéry) jsou zakompilovaná v DLL, ale máme je z crawlu (`puvodni-web/units.json`)
a stavy/ceny z `App_Data/stavy.json`. ZIP se zdroji je proto „hezké mít“, neblokuje.

## Klíčové rozhodnutí: kde web potřebuje server
Cloudflare Pages je statický hosting + **Pages Functions** (malé serverové funkce, free tier stačí).
Tři věci potřebují server:

1. **Formuláře** → doporučení: Pages Function + transakční e-mailová služba (např. Resend) +
   Cloudflare Turnstile proti spamu. `Reply-To` = zájemce (dnes chybí). Alternativa bez kódu:
   Formspree / Web3Forms (rychlejší, ale data jdou přes třetí stranu v USA → zmínit v zásadách OÚ).
2. **Správa stavů a cen** → rozhoduje Eliška (otázka v kartě). Varianty:

   | Varianta | Pro klienta | Práce | Riziko |
   |---|---|---|---|
   | A) Přes Filipa: `src/data/byty.json` v repu, změna = commit → build ~1 min | pošle zprávu, čeká na Filipa | nejmenší | závislost na Filipovi, krok zpět oproti dnešku |
   | B) Git CMS (Sveltia / Decap / Pages CMS) nad stejným JSON | webový formulář, potřebuje GitHub účet | malá–střední | přihlášení přes GitHub je pro laika neobvyklé |
   | C) Vlastní mini-admin: Pages Function + Cloudflare KV/D1 + Cloudflare Access (přihlášení e-mailem) | stejné jako dnes | střední–vyšší | víc kódu k údržbě |

   **Doporučení:** postavit data tak, aby jedním zdrojem byl jeden JSON (stavy + ceny). Spustit s A,
   pokud Eliška nechce hned self-service; B nebo C jde doplnit bez přestavby webu.
3. **Statistiky** → Cloudflare Web Analytics (zdarma, bez cookies → bez cookie lišty). Ztratí se
   statistiky „poptávky / zobrazení bytu“ v adminu; pokud je klientka chce, GA4 s událostmi + cookie lišta.
   Historická data ze `App_Data/statistiky` (34 dní) jsou v záloze pro srovnání před/po.

## Na co si dát pozor (rizika)

### SEO a URL
- Všechny staré URL `/Home/...` musí 301 vést na nové (`/Home/UnitDetail/1H1` → `/byty/1h1/`).
  Starý web bere i malá písmena (`/home/units`) → `_redirects` na Cloudflare rozlišuje velikost
  písmen, proto přidat obě varianty, nebo malou Function, která cestu převede na malá písmena.
- Dnešní SEO je slabé (stejný description všude, bez H1, bez sitemap/canonical) → přepis ho
  zlepší, ale **neměnit obsah a URL zároveň s výpadkem**: nejdřív Search Console (přístup ❓)
  a výchozí stav (indexace, dotazy), po přepnutí sledovat 2–4 týdny.
- Unikátní title/description pro každý byt („Byt 2+kk 1H1, 65 m² – Nová Kostelecká, Prostějov“),
  strukturovaná data (`ApartmentComplex`, `Apartment` / `Offer` jen se skutečnou cenou),
  sitemap, robots, 404 stránka (dnes soft 404 → 302 → 500).

### DNS a e-mail (nejvyšší riziko výpadku)
- DNS je u AspOne, e-mail u Forpsi. Apex `novakostelecka.cz` na Cloudflare Pages = převést zónu
  na Cloudflare a **přepsat MX, SPF a TXT 1:1**, jinak přestane chodit pošta na info@novakostelecka.cz.
- Den předem snížit TTL, přepínat mimo špičku, po přepnutí otestovat příjem i odeslání pošty.
- Zjistit registrátora a kdo má přístup (❓ v kartě) — bez toho nejde změnit NS.
- **Rollback:** AspOne nechat běžet aspoň měsíc, návrat = vrátit DNS záznamy.

### Formuláře a osobní údaje
- Nová cesta poptávek = nový zpracovatel osobních údajů → upravit stránku Ochrana osobních
  údajů. Komu chodí poptávky (To/Bcc) ❓. DPA s Nová Kostelecká s.r.o. ❓.
- Otestovat doručitelnost (SPF/DKIM odesílací služby na doméně), aby poptávky nepadaly do spamu.

### Obsah a podklady
- Nová grafika (brand manuál: Instrument Serif + Manrope, krém/mokka/olivová) se **liší** od
  dnešního webu (Playfair Display + Work Sans z Google Fonts). Nový web = nový vizuál, texty 1:1,
  pokud Eliška neřekne jinak (❓ obsah 1:1 a kdo schvaluje design).
- Fonty hostovat lokálně (dnešní Google Fonts = přenos IP do Googlu).
- 26 vs. 27 bytů ❓ (dnes `OfferedCount` vs. seznam).
- Telefon je napsaný v obrázcích karet bytů (27 PNG) — při změně kontaktu nutno přegenerovat.
- Chybí PDF dispozic pro 4. NP (4H1–4H5) — je to záměr?
- Brand manuál v1.0 finální? „Lamela v praxi“ je prvotní návrh ❓.

### Výkon
- Obrázky 108 MB: karty PNG 48 MB (~1,8 MB/ks), dispozice PDF 18 MB, interiéry 12 MB.
  Astro `<Image>` → WebP/AVIF + responzivní velikosti; karty nechat v plném rozlišení jen pro zoom.
  Limit Cloudflare Pages 25 MB na soubor — splněno.
- Bez jQuery a Bootstrapu (dnes 2 knihovny kvůli modalu a menu).

### Organizačně
- Potvrdit, že vlastník i předávající vědí o nahrazení webu (❓ na Elišku).
- Po spuštění `/Admin` zanikne — klientka musí vědět, jak budou stavy měnit dál, **dřív než přepneme**.

## Plán po fázích (Astro, odloženo)

| Fáze | Obsah | Výstup | Závisí na |
|---|---|---|---|
| 0. Rozhodnutí | správa stavů (A/B/C), příjemci formulářů, analytika, obsah 1:1, kdo schvaluje design | odpovědi v kartě | Eliška |
| 1. Data a obsah | `byty.json` (units.json + stavy.json), texty ze šablon `Views/`, optimalizace obrázků | data v repu | — |
| 2. Design | kostra Astro + Tailwind, tokeny z brand manuálu, návrh úvodu, seznamu bytů a detailu → **schválení Eliškou** | náhled na `*.pages.dev` | 1 |
| 3. Stránky | všech 7 stránek + 27 detailů, filtry, lightbox, zoom karty, mapa, 404 | kompletní web na náhledu | 2 schváleno |
| 4. Formuláře | Pages Function + e-mail + Turnstile, poptávka s ID bytu | funkční poptávky | 0 |
| 5. Správa stavů | podle varianty A/B/C | návod pro klientku | 0 |
| 6. SEO | meta, strukturovaná data, sitemap, robots, `_redirects`, test všech starých URL skriptem | report 301 → 200 | 3 |
| 7. Test | Lighthouse, mobil, formuláře, přístupnost, kontrola klientkou | schválení ke spuštění | 3–6 |
| 8. Přepnutí | TTL, zóna na Cloudflare (MX 1:1), vlastní doména, test pošty, Search Console, sledování 404 | web v provozu | 7 + přístupy k DNS |

Fáze 1–3 jdou dělat hned, souběžně s čekáním na odpovědi z fáze 0.
