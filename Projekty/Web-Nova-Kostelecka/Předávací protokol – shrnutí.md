---
typ: podklad
projekt: "[[Web Nová Kostelecká]]"
vytvoreno: 2026-12-19
---

# Předávací protokol – shrnutí

Zdroj: [[Podklady/Predavaci_protokol_novakostelecka.pdf]] (předán 2026-12-19, nepodepsaný,
strany a přístupy nevyplněné). Neobsahuje osobní údaje ani hesla — přístupy se předávají odděleně.

## Co se předává
- **Zdrojový kód:** `zdrojovy_kod_novakostelecka_2026-12-11_ea3af85.zip` (97,3 MB, 295 souborů),
  commit `ea3af85` z 2026-12-07, větev `feature/net48-mvc5`, bez historie verzí.
  SHA-256 `213c80181d5caafb5b6b5bffd4c5263b71601b673b3828c64397339ab921f07e` → po převzetí ověřit.
- Kód odpovídá živému webu (ověřeno předávajícím 2026-12-11), liší se jen `Views/Shared/Error.cshtml`.
- Přístupy (bod 9, zatím nevyplněno): FTP, administrace `/Admin`, schránka `info@novakostelecka.cz`,
  panel hostingu, správa domény, úložiště kódu.

## Technika (doplňuje [[Inventura webu 2026-12-19]])
- ASP.NET MVC 5.2.9, .NET Framework 4.8, C#; **bez databáze** — provozní data v `App_Data`.
- Hosting: FTP 193.105.158.197, kořen `/www`, doporučeno FTP s explicitním TLS (WinSCP / FileZilla).
- Statická data bytů (plochy, dispozice, terasy, přiřazení interiérů, uváděný počet bytů) jsou v kódu `Models/Unit.cs`.
- **Ceny a stavy bytů mění klient v administraci `/Admin`** (bez programátora) → `App_Data/stavy.json`,
  `historie`, `zmeny.log`.
- Formuláře odesílají e-mail přes SMTP schránky `info@novakostelecka.cz`; příjemci (`Smtp.To`, `Smtp.Bcc`)
  ve `Web.config`, heslo schránky v `App_Data/smtp.json`.
- Vlastní počítadlo návštěv (`Models/Stats.cs`, `/Admin` → Statistiky) — proto web nemá GA.
- Telefon je i **v obrázcích karet bytů** (`images/karty/*.png`) — při změně kontaktu nutné upravit obrázky.

## Známé otevřené body (podle protokolu)
- 27 bytů v seznamu, ve veřejných textech 26 (potvrzuje i brand manuál: „26 bytů").
- Odpověď na zprávu z formuláře jde na `info@novakostelecka.cz`, ne na odesílatele.
- Zásady ochrany OÚ (včetně statistiky návštěvnosti) doporučeno ověřit.
- Ceny všech bytů „Na vyžádání" (stav 2026-12-11).

## Důležité pro náš postup
- **Účel předání v protokolu je „spolupráce na úpravách"** a pravidla (bod 6) počítají s dalším vývojem
  .NET webu. My web nahrazujeme → ❓ dohodnout s vlastníkem a předávajícím, že přechází správa celého webu.
- Protokol doporučuje **smlouvu o zpracování osobních údajů a mlčenlivosti** (přístup k poptávkám
  a datům z provozu) → ❓ uzavřít s Nová Kostelecká s.r.o.
- **Před přepnutím zazálohovat hosting včetně `App_Data`** (stavy, historie, statistiky) — data
  se z veřejného webu nedají stáhnout.
- Klient je zvyklý měnit stavy bytů sám → nový web potřebuje **jednoduchou správu stavů bez programátora**.
- Dočasné odstavení starého webu: soubor `app_offline.htm` v `/www`.
