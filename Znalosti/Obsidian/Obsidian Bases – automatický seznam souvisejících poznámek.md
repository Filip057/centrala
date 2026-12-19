---
typ: znalost
oblast: "[[Produktivita a nástroje]]"
zdroj: "[[Eliška (E&H)]]"
aliases: [Bases, Obsidian Bases, seznam projektů klienta]
vytvoreno: 2026-12-19
aktualizovano: 2026-12-19
---

# Obsidian Bases – automatický seznam souvisejících poznámek

Jak v Obsidianu dostat do poznámky (klient, oblast…) tabulku všech poznámek, které na ni
odkazují, bez ručního udržování. Hodí se všude, kde chceš „databázový“ pohled přes vazby.

## Postup / poznatek

1. **Vazbu ulož jako property s wikilinkem** v poznámce, která patří „pod“ něco:
   ```yaml
   typ: projekt
   klient: "[[Eliška (E&H)]]"
   oblast: "[[Weby]]"
   ```
   Hodnotu piš v uvozovkách (`"[[…]]"`), jinak ji YAML nepřečte jako odkaz.
2. **Do nadřazené poznámky vlož blok `base`:**
   ````markdown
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
   ```
   ````
   - `this.file` = poznámka, ve které je blok vložený → stejný blok funguje v každé kartě
     klienta i oblasti beze změny (proto patří do šablony).
   - `file.hasLink(...)` počítá odkazy v properties i v textu.
   - `'typ == "projekt"'` odfiltruje ostatní poznámky, které na kartu odkazují
     (znalosti, zápisy…).
   - `order` = sloupce tabulky (properties).
3. **Požadavky:** Obsidian 1.9+, zapnutý core plugin **Bases** (Nastavení → Core plugins).

## Proč (kontext, rozhodnutí)
- Vazba se zapisuje jen jednou (v projektu), seznam na druhé straně se počítá sám →
  nic se nerozjede, když přibude nebo se přejmenuje projekt.
- Jedna poznámka může mít víc vazeb (klient + oblast), takže vzniknou dva nezávislé
  pohledy na stejná data, jako tabulka s cizími klíči v databázi.
- Použito poprvé 2026-12-19 v centrále: `Klienti/` a `Oblasti/` vypisují své projekty.

## Související
- [[Produktivita a nástroje]] — rozcestník oblasti
- Šablony s tímto blokem: `Sablony/klient.md`, `Sablony/oblast.md`
