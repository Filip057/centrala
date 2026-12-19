---
typ: klient
druh: firma | osoba | organizace
aktualizovano: YYYY-MM-DD
---

# Jméno klienta

Kdo to je, odkud ho znám, jak spolupracujeme (1–3 věty).

## Kontakt a lidé
| Kdo | Role | Jak se domlouváme |
|---|---|---|
| | | |

## Firmy / entity
- (název, IČO z ARES — jen veřejné údaje)

## Spolupráce
- Fakturace / podmínky platné pro všechny projekty klienta: ❓

## Otevřené otázky
- [ ] ❓ …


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
- 

## Log
- YYYY-MM-DD: založeno
