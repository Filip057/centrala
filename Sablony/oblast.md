---
typ: oblast
aktualizovano: YYYY-MM-DD
---

# Název oblasti

Co sem patří a proč mě to zajímá.

## Znalosti
- [[]] — k čemu je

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
