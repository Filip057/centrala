---
typ: projekt
nadrazeny:
druh: ❓
status: čeká
priorita: ❓
oblast: "[[]]"
klient: Eliška (E&H Prime Solutions)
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

## Cíl a „hotovo, když"
- Cíl: web ve stejném vzhledu jako ehucetnikancelar.cz, s novou strukturou (úvod → developeři / firmy a značky)
- Hotovo, když: ❓

## Proč
- Hodnota pro klienta / pro koho: sladěné weby obou firem
- Hodnota pro mě: ❓

## Rozsah
**Součástí je:**
- Web (Astro nebo upravený WP), nasazení na Wedos přes GitHub Actions → FTPS

**Součástí NENÍ:**
- Změna DNS a MX (e-maily běží na Wedosu)

## Podprojekty
—

## Lidé a role
| Kdo | Role | Co od něj potřebuju / co dodává |
|---|---|---|
| Eliška | klientka, rozhoduje | volba varianty, texty, podklady, logo |
| předchozí správce | — | přihlášení k Wedosu |

## Podmínky
- Peníze: ❓
- Čas: ❓
- Omezení: držitelkou domény zůstává klientka; před nasazením zálohovat WP; výčet „reality, financování, marketing, účetnictví" vyjasnit (problém u FÚ)

## Kde co je
| Co | Kde |
|---|---|
| Repo | `~/Dokumenty/web_ehprimesolutions`, GitHub `Filip057/web_ehprimesolutions` (soukromé) |
| Web / prostředí | https://ehprimesolutions.cz (WordPress + dočasná stránka) |
| Hosting, doména, účty | Wedos (klientčin účet): doména, DNS, hosting, CDN, e-maily |
| Podklady | v repu (gitignorované): `CLAUDE.md`, `STRATEGIE.md`, `zadani.md`, `graphics/` |

## Rozhodnutí
| Datum | Rozhodnutí | Proč |
|---|---|---|
| 2026-11-17 | Astro statický build, nasazení na Wedos (ne Vercel) | hosting zaplacený, e-maily na něm (podrobně v `CLAUDE.md` repa) |
| 2026-12-19 | Úkoly přesunuty z `CLAUDE.md` do verzovaného `TODO.md` | `CLAUDE.md` je gitignorovaný → úkoly by se ztratily |

## Otevřené otázky
- [ ] ❓ Druh, priorita, peníze
- [ ] ❓ `CLAUDE.md`, `STRATEGIE.md`, `zadani.md` jsou gitignorované → zálohovat jinak?
- [ ] Otázky na klientku → `TODO.md`

## Úkoly
→ `TODO.md` v repu

## Specifické pro projekt
—

## Znalosti z projektu
- [[Astro na Wedos přes GitHub Actions a FTPS]] — kandidát na znalost

## Log
- 2026-12-19: karta založena v centrále z repa; úkoly do `TODO.md`
