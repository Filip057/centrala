---
typ: oblast
aktualizovano: 2026-12-19
---

# Produktivita a nástroje

Jak si organizuju práci: centrála (Obsidian + git), Claude, automatizace, nástroje.

## Znalosti
- [[Obsidian Bases – automatický seznam souvisejících poznámek]] — tabulka projektů klienta/oblasti bez ručního udržování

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
