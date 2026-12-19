---
typ: podklad
projekt: "[[Web Nová Kostelecká]]"
vytvoreno: 2026-12-19
---

# Inventura webu novakostelecka.cz (2026-12-19)

Zmapován veřejný web (crawl všech interních odkazů, bez přihlášení). Záloha HTML, obrázků,
PDF a data bytů: `~/Dokumenty/web_novakostelecka/puvodni-web/` (67 MB, 147 souborů, mimo git).
Plná záloha přes FTP (včetně kódu a případné databáze) teprve čeká.

## Technika a infrastruktura
| Co | Zjištěno |
|---|---|
| Aplikace | ASP.NET MVC 5.2 na IIS 10, Bootstrap + jQuery |
| Hosting | **AspOne** (Windows hosting, `windows12.aspone.cz`, IP 193.105.158.197) |
| DNS | **AspOne** (`ns1.aspone.cz`, `ns2.aspone.eu`, `ns3.aspone.us`) |
| E-mail | **Forpsi** (`MX 10 mxavas.forpsi.com`, SPF `include:_spf.forpsi.com`) — používá se `info@novakostelecka.cz` → **MX a SPF musí zůstat** |
| Další DNS | TXT `actalis-dcv=…` (ověření SSL certifikátu Actalis) |
| Registrátor domény | ❓ (whois .cz odsud nejde zjistit) |
| Provozovatel webu | Nová Kostelecká s.r.o., IČO 23722550, Brodecká 398/5, Prostějov (podle zásad ochrany OÚ) |
| Prodejce na webu | Ing. Eliška Hřebíková, Handel Reality (info@handelreality.cz, +420 777 072 107) |
| Analytika | **žádná** (GA, GTM, Meta Pixel ani Seznam nejsou na žádné stránce) |

## Stránky a návrh nových URL (34 stránek)
| Stará URL | Title | Návrh nové URL |
|---|---|---|
| `/` | Nová Kostelecká - Nová Kostelecká | `/` |
| `/Home/About` | O projektu - Nová Kostelecká | `/o-projektu/` |
| `/Home/Units` | Byty - Nová Kostelecká | `/byty/` |
| `/Home/UnitDetail/{ID}` (27×) | Byt č. {ID} - Nová Kostelecká | `/byty/{id}/` (např. `/byty/1h1/`) |
| `/Home/Gallery` | Galerie - Nová Kostelecká | `/galerie/` |
| `/Home/Location` | Lokalita - Nová Kostelecká | `/lokalita/` |
| `/Home/Contact` | Kontakt - Nová Kostelecká | `/kontakt/` |
| `/Home/Privacy` | Zásady ochrany osobních údajů - Nová Kostelecká | `/ochrana-osobnich-udaju/` |

- Staré URL fungují i malými písmeny (`/home/units` → 200) → 301 přesměrování musí pokrýt obě varianty (❓ ověřit, jestli `_redirects` na Cloudflare Pages rozlišuje velikost písmen).
- Volitelně: `/Home/Error` a `/Home/Index` → `/`.

## Byty (27 jednotek)
- Budovy **Hlavní** (1H1–4H5, 18 bytů) a **Rezidence** (1R1–3R3, 9 bytů), podlaží 1.–4. NP, 2+kk a 3+kk, 53–84 m².
- Stav k 2026-12-19: **15 volných, 12 rezervovaných**, 0 prodaných. Cena všude „Na vyžádání".
- Data každého bytu: dispozice, plocha, podlaží, budova, terasa/balkón, sklep, stav, cena, popis,
  karta bytu (`/images/karty/{ID}.png`), fotky interiéru, 2 PDF se standardy.
- Strojová data: `puvodni-web/units.json` → v novém webu jako `src/data/byty.json`.
- ⚠️ **Nesoulad počtů:** úvod a patička uvádí „26 bytů", seznam ukazuje 27 → ❓ ověřit s Eliškou.

## Formuláře
- **Kontakt** (`POST /Home/Contact`) a **poptávka u každého bytu** (`POST /Home/UnitDetail/{ID}`):
  jméno, e-mail, telefon, zpráva, ochrana CSRF. Zpracovává je server → **na statickém webu
  potřeba náhrada** (Formspree jako u webu účetní, nebo Cloudflare Pages Functions).
- ❓ Kam dnes chodí odeslané poptávky (e-mail? databáze?) — z předávacího protokolu / FTP.

## SEO stav (výchozí bod)
| Prvek | Stav | V novém webu |
|---|---|---|
| `<title>` | unikátní, ale slabé („Nová Kostelecká - Nová Kostelecká", „Byt č. 1H1 - …") | klíčová slova: byty Prostějov, dispozice, plocha |
| meta description | **stejná na všech 34 stránkách** | unikátní pro každou stránku |
| H1 / H2 | **chybí** (kromě stránky GDPR), nadpisy jsou `div` | správná hierarchie nadpisů |
| canonical | chybí | doplnit |
| sitemap.xml, robots.txt | chybí (404) | doplnit |
| Open Graph (sdílení) | chybí | doplnit |
| Strukturovaná data | chybí | `Residence` / `Offer` pro byty, `Organization` |
| Neexistující URL | 302 → `/Home/Error` (soft 404) | skutečná 404 |
| `HEAD` požadavek | 500 | vyřeší statický hosting |
| alt u obrázků | většinou vyplněné | zachovat |

Klíčové slovo, které na webu chybí v titulcích: **Prostějov** (web je o bytech v centru Prostějova).

## Obsah
- Texty stránek jsou v záloze (`puvodni-web/html/`). Úvod ~140 slov, O projektu ~250, Lokalita ~130,
  detail bytu ~160 (většinou šablonovitý popis, liší se jen čísly).
- Obrázky: hero (2), areál (4), interiéry (33 + náhledy), karty bytů (27), standardy (4), galerie.
- PDF: `Katalog-standardu-vybaveni.pdf` (2,5 MB), `Katalog-standardu-bytoveho-domu.pdf` (1,8 MB).
- Instagram `nova_kostelecka`, odkaz na projektydolezel.cz („Projekty Doležel").

## Co to znamená pro migraci
1. **E-mail přežije jen se zachováním MX/SPF.** Přepnutí webu = změna A/CNAME (případně převod DNS na Cloudflare s přepsáním MX, SPF a TXT 1:1).
2. **Správa bytů** (stav volný/rezervovaný/prodaný) musí jít měnit bez programátora → rozhodnout: JSON v repu (mění Filip/Claude), nebo jednoduchý CMS.
3. **Formuláře** potřebují službu (Formspree / Pages Functions) a nový text souhlasu podle GDPR.
4. Hosting u AspOne zrušit až po přepnutí a ověření (❓ do kdy je zaplacený, kdo ho platí).
