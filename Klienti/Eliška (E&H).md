---
typ: klient
druh: osoba
aktualizovano: 2026-12-19
---

# Eliška (E&H)

Klientka, pro kterou dělám weby jejích firem a projektů. Spolupráce je placená (2026-12-19).

## Kontakt a lidé
| Kdo | Role | Jak se domlouváme |
|---|---|---|
| Eliška | rozhoduje, schvaluje | WhatsApp (❓ ověřit hlavní kanál) |
| Honza (Jan) | ❓ role | dodává podklady (Google profil, reference) |

## Firmy / entity
- E&H účetní kancelář s.r.o. — IČO 09062084 (ARES) → [[Web E&H účetní kancelář]]
- E&H Prime Solutions → [[Web E&H Prime Solutions]]
- Nová Kostelecká (developerský projekt, ❓ vztah Elišky) → [[Web Nová Kostelecká]]

## Spolupráce
- Fakturace / podmínky platné pro všechny projekty: ❓ (sazba, jak a komu se fakturuje)
- Priorita projektů (2026-12-19): Nová Kostelecká > web účetní > EH Prime Solutions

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
- 2026-12-19: založeno
