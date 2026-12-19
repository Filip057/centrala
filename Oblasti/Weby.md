---
typ: oblast
aktualizovano: 2026-12-19
---

# Weby

Tvorba, přepis a správa webů pro klienty: Astro, hosting (Vercel, Cloudflare Pages, Wedos),
SEO, Google firemní profil, migrace starých webů bez ztráty pozic.

## Znalosti
- [[Migrace webu se zachováním SEO]] — postup přepisu webu, aby ho Google bral jako ten samý (k sepsání)
- [[Astro na Wedos přes GitHub Actions a FTPS]] — automatický deploy na sdílený hosting (k sepsání)
- [[Google firemní profil – ověření videem]] — jak natočit ověřovací video (k sepsání)

## Projekty
```base
filters:
  and:
    - 'typ == "projekt"'
    - file.hasLink(this.file)
views:
  - type: table
    name: Projekty v oblasti
    order:
      - file.name
      - klient
      - status
      - priorita
```
