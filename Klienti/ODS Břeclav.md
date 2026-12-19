---
typ: klient
druh: organizace
aktualizovano: 2026-12-19
---

# ODS Břeclav

Místní organizace ODS v Břeclavi. Spolupráce zdarma.

## Kontakt a lidé
| Kdo | Role | Jak se domlouváme |
|---|---|---|
| ❓ | rozhoduje / dodává obsah | ❓ |

## Firmy / entity
- místní organizace ODS Břeclav → [[Web ODS Břeclav]]

## Spolupráce
- Zdarma.

## Otevřené otázky
- [ ] ❓ Kontaktní osoba: kdo rozhoduje a kdo dodává obsah, jak se domlouváme


## Projekty
```base
filters:
  and:
    - 'typ == "projekt"'
    - file.hasLink(this.file)
views:
  - type: table
    name: Projekty klienta
    order:
      - file.name
      - status
      - priorita
      - oblast
      - aktualizovano
```

## Nápady na další spolupráci
Status `nápad` — karta projektu vznikne, až se na něm začne pracovat.

| Nápad | Výsledek | Status |
|---|---|---|
| Datové analýzy | ❓ | nápad |
| Strategie (k dalším volbám) | ❓ | nápad |
| Nástroje | ❓ | nápad |

## Log
- 2026-12-19: založeno
