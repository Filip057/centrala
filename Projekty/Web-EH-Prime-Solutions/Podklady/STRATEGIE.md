# STRATEGIE — ehprimesolutions.cz

Pracovní dokument: business a marketingové otázky, analýza současného webu a dotazník pro Elišku.
Z odpovědí pak vzniknou texty webu, struktura stránek a SEO.
Stav k 2026-11-17: **hypotézy, čekají na ověření od klientky.**

---

## 1. Otázky, na které má web odpovědět

Web má odpovědět jasně člověku i vyhledávačům (Google, AI vyhledávače).

### Kdo jsme a čím jsme jiní
1. Co firma dělá? Jednou větou, kterou pochopí i laik.
2. Pro koho přesně je? A pro koho ne?
3. Jaký problém zákazníkovi řeší? Co ho trápí, dokud nás nezná?
4. Čím se liší od agentury, realitky nebo hypotečního makléře, když si je zákazník najme každého zvlášť?
5. Jaká je mise? Proč to Eliška dělá?

### Nabídka
6. Jaké služby konkrétně nabízí a co obsahují?
7. Co zákazník dostane: výstupy a výsledky, ne jen činnosti?
8. Jak spolupráce probíhá krok za krokem?
9. Kolik to zhruba stojí, nebo podle čeho se cena určuje?
10. Kde působí (Praha a okolí, celá ČR)?

### Důvěra
11. Kdo za tím stojí? Jaké má zkušenosti a čísla?
12. Co už dokázala? Reference s konkrétními výsledky.
13. Kdo o ní mluví? Citace klientů, partneři.
14. Je to legální a bezpečné? Hlavně u financí a realit: oprávnění, registrace.

### Akce
15. Co má návštěvník udělat jako další krok (konzultace, telefonát, formulář)?
16. Jak snadné je ozvat se (formulář, telefon, e-mail, kalendář)?
17. Co se stane po kontaktu a jak rychle se ozveme?

### Vyhledávače a měření
18. Co lidé hledají a na jaké fráze má web vyjíždět?
19. Je z kódu strojově jasné, kdo firma je? Schema.org: organizace, osoba, IČO, adresa, služby.
20. Má každá služba a reference vlastní stránku, aby se mohla zobrazovat ve výsledcích hledání?
21. Jak poznáme, že web funguje? Měřitelný cíl (např. počet poptávek za měsíc) a analytika.

---

## 2. Současný web (stav 2026-11-17)

Jedna stránka: hero, „o nás", citát Elišky, tři služby, jedna reference, kontakt.

**Co funguje**
- Silný osobní citát Elišky („Každý projekt beru jako vlastní…").
- Reference **Rezidence Za Bankou** ukazuje skutečnou šíři služby: web, sociální sítě, kampaně, právní koordinace s advokátní kanceláří, smlouvy, podpisy rezervací a kupních smluv, financování pro kupce, výběr standardů. Výsledek: **polovina vyprodána před kolaudací**.

**Hlavní problém: nejasné zaměření**
Web chce oslovit všechny zároveň (developery, firmy, podnikatele, jednotlivce) a vyjmenovává marketing, reality, finance, účetnictví, investice i business consulting. Návštěvník tak nepozná, v čem je firma nejlepší, a Google také ne.
Problém není počet cílových skupin, ale to, že **web neříká, co je pro koho**. Víc skupin je v pořádku, když má každá vlastní cestu (viz kapitola 3, varianta B).

**Konkrétní nedostatky**
- Titulek v HTML: „EH Prime Solutions – Komplexní řešení pro developery i firmy“ (bez „&“). Chybí meta description, Open Graph (náhled při sdílení) i strukturovaná data (Schema.org).
- Text hero sekce včetně nadpisu je v HTML dvakrát (zvlášť pro mobil a desktop), pro SEO je to duplicita.
- Položka menu **Kontakt vede na /kontakt, která vrací 404**. Ostatní položky (O nás, Služby, Reference) jsou kotvy na stejné stránce.
- Ani jeden obrázek nemá alt text. V médiích je 6 verzí loga a nepoužité fotky.
- Žádná analytika ani měření konverzí (není GA, GTM, nic).
- Web střídá „jsme tým" a „beru" v první osobě. Je potřeba rozhodnout, jestli mluví firma, nebo osobně Eliška.
- E-mail je na `.com` (hrebikova@ehprimesolutions.com), web na `.cz`. Ověřit, jestli je to záměr.
- Úvod služeb slibuje investice a business consulting, ale žádná služba se jim nevěnuje.
- Účetnictví má vlastní web (ehucetnikancelar.cz). Tady se překrývá a oba weby si konkurují ve vyhledávání.
- U reference chybí čísla (počet bytů, doba prodeje, lokalita), fotky a citace developera.
- „Spolupracujeme Handel Reality" je jen holé jméno bez vysvětlení.
- **Právní riziko:** zprostředkování úvěrů vyžaduje registraci u ČNB (zákon o spotřebitelském úvěru), realitní zprostředkování má vlastní zákon (č. 39/2020 Sb.). Web by měl uvést, pod čí registrací se finance a reality dělají.
- Jediná výzva k akci je tlačítko „kontaktovat". Chybí formulář, popis dalšího postupu a jakékoli měření.
- Jednostránkový web má ve vyhledávání omezené šance.

### Co je o firmě veřejně známo (mimo web)
- **ARES:** E&H Prime Solutions s.r.o., IČO 22556893, plátce DPH, **vznik 5. 2. 2025**, **sídlo Za Bankou 3394, 690 02 Břeclav** (stejná ulice jako referenční projekt). Obory (CZ-NACE): realitní zprostředkování (68310), reklama (731), účetnictví a daně (69200), zprostředkování obchodu (46190).
- **www.rezidencezabankou.cz:** dvě budovy v centru Břeclavi, 16 bytů 1+kk až 3+kk (31–91 m², 4,7–8,35 mil. Kč), **zkolaudováno**. Stav k 2026-11-17: **9 prodáno, 2 rezervováno, 5 volných** (56 % prodáno, 69 % včetně rezervací). Kontakt na webu projektu: **HANDEL REALITY** (Eliška Hřebíková a Petr Charvát), systém Realman.

### Odpovídá současný web na otázky z kapitoly 1?

✅ = ano · ⚠️ = částečně nebo nejasně · ❌ = ne

| # | Otázka | Stav | Co web říká |
|---|---|---|---|
| 1 | Co firma dělá jednou větou | ⚠️ | „Komplexní řešení pro developery i firmy. Spojujeme marketing, reality, finance a účetnictví.“ Výčet oborů, ne jasná věta o výsledku. |
| 2 | Pro koho je (a pro koho ne) | ⚠️ | Developeři, firmy, podnikatelé, jednotlivci. Všichni, nikdo vyloučen, nic se nepřiřazuje. |
| 3 | Jaký problém řeší | ⚠️ | Jen obecně: „šetří čas, starosti i peníze“, „aby všechno dávalo smysl“. Konkrétní bolest zákazníka chybí. |
| 4 | Čím se liší od konkurence | ⚠️ | Náznak: „propojuje prodej, finance a marketing“, „jeden funkční celek“. Není vysvětleno, proč je to lepší než najmout si každého zvlášť. |
| 5 | Mise, proč to Eliška dělá | ✅ | Citát „Každý projekt beru jako vlastní… Když vidím, že klient roste, vím, že moje práce má smysl.“ Silné, dá se použít. |
| 6 | Konkrétní služby a co obsahují | ⚠️ | Tři služby (Reality & marketing, Účetnictví & daně, Finanční služby), obsah jen obecně. Úvod slibuje i investice a consulting, které nejsou rozepsané. |
| 7 | Výstupy a výsledky | ⚠️ | Jen v referenci (web, sítě, kampaně, smlouvy, financování, standardy). U služeb nic. |
| 8 | Jak spolupráce probíhá | ⚠️ | Jen u financování: „od návrhu až po realizaci“. Jinak nic. |
| 9 | Cena / cenový model | ❌ | Nic. |
| 10 | Kde působí | ⚠️ | Uvádí „Praha“, podle ARES je sídlo v **Břeclavi** a jediná reference je také z Břeclavi. Rozpor. |
| 11 | Kdo za tím stojí, zkušenosti | ⚠️ | Jméno, titul a fotka Elišky, „tým profesionálů“, „zkušenosti z realit, účetnictví a tvorby značek“. Žádná konkrétní čísla (roky praxe, počet obchodů). Tým není představen. |
| 12 | Co už dokázala (reference) | ✅ | Rezidence Za Bankou, výsledek „polovina vyprodána před kolaudací“. Chybí čísla a další reference. |
| 13 | Citace klientů, partneři | ⚠️ | Žádná citace. Partner: Handel Reality, jen jméno a odkaz. |
| 14 | Legalita, oprávnění | ❌ | Nic o registraci pro úvěry ani o realitním zprostředkování. IČO ano. |
| 15 | Co má návštěvník udělat | ⚠️ | Tlačítko „kontaktovat“. Další krok není popsaný. |
| 16 | Jak snadno se ozvat | ⚠️ | Telefon a e-mail ano, formulář ne. Odkaz Kontakt v menu nefunguje (404). |
| 17 | Co se stane po kontaktu | ❌ | Nic. |
| 18 | Fráze pro vyhledávače | ❌ | Bez meta description, jedna stránka, obecné texty, žádná lokalita v textech. |
| 19 | Strojově čitelná identita | ❌ | Žádná strukturovaná data JSON-LD (Organization, Person, IČO, adresa). |
| 20 | Vlastní stránky služeb a referencí | ❌ | Jedna stránka. |
| 21 | Měření výsledků | ❌ | Žádná analytika. |

**Souhrn:** web plně odpovídá jen na misi (5) a částečně na reference (12). Hlavně chybí konkrétnost (3, 4, 7, 8), důvěra a legalita (13, 14) a celá technická část (18–21).

### Nejasnosti a rozpory (doptat se Elišky)
1. **Praha, nebo Břeclav?** Web uvádí Prahu, firma sídlí v Břeclavi. Kde skutečně působí a kde hledá klienty? Pro vyhledávače je lokalita zásadní („prodej novostaveb Břeclav“ a „developer Praha“ jsou různé trhy).
2. **Vztah k Rezidenci Za Bankou.** Sídlo firmy je na stejné ulici jako projekt (Za Bankou 3394). Je E&H dodavatel developera, nebo je s developerem propojená? Případová studie to musí popsat poctivě.
3. **E&H × Handel Reality.** Na webu projektu prodává Handel Reality (Eliška a Petr Charvát). Dělá Eliška reality pod Handel Reality? Kdo je Petr Charvát a patří do „týmu“ E&H? Čí výsledek je prodej Rezidence?
4. **„Tým profesionálů“:** kdo do něj patří? Bude ho web představovat?
5. **Účetnictví:** E&H má účetnictví v oborech činnosti a zároveň existuje E&H účetní kancelář (ehucetnikancelar.cz). Jsou to dvě firmy? Kdo účetnictví skutečně dělá?
6. **Finanční služby:** pod jakou registrací u ČNB, případně přes jakou společnost?
7. **Investice a business consulting:** web je slibuje v úvodu služeb. Nabízí je skutečně?
8. **Mladá firma (od 2/2025)** a zároveň „zkušenosti z realit, účetnictví a tvorby značek“. Zkušenosti jsou Eliščiny osobní? Kolik let a jaké? (Důležité pro důvěryhodnost.)
9. **E-mail na .com** u webu na .cz je záměr?
10. **Logo:** v médiích je 6 verzí (EH-LOGO, LOGO-EH, ehprime-logo 1–3). Která je platná?
11. **Data k Rezidenci:** sedí 9 prodaných, 2 rezervované a 5 volných z 16? Kolik se prodalo před kolaudací a kdy byla kolaudace? Smíme uvést jméno developera?

---

## 3. Hypotéza positioningu (ověřit s Eliškou)

Dvě varianty, rozhodne Eliška podle toho, odkud jdou zakázky a peníze.

### Varianta A: jedna hlavní skupina (developeři)

- **Zákazník:** malý a střední developer, Praha a okolí, projekty v řádu desítek bytů. Druhotně majitelé nemovitostí, kteří prodávají.
- **Problém:** developer musí jinak sám koordinovat 5 až 7 dodavatelů (web, marketing, realitka, advokát, hypoteční poradce pro kupce, účetní). Nikdo z nich neodpovídá za celkový výsledek. Důsledkem je pomalý prodej, chaos ve smlouvách a financování a ztracený čas.
- **Přidaná hodnota:** jeden partner, který propojí marketing, prodej, financování kupců a právní koordinaci a nese odpovědnost za výsledek, tedy za prodané byty.
- **Výsledek pro klienta:** rychlejší vyprodání projektu s menší starostí.
- **Návrh mise:** „Aby developer mohl stavět a o prodej, financování a papíry se nemusel starat."
- **Účetnictví:** zmínit stručně jako součást ekosystému E&H a odkázat na ehucetnikancelar.cz.

### Varianta B: víc skupin, každá s vlastní cestou

Skupiny a nabídka jsou zatím jen tipy (Filip) a musí je potvrdit Eliška:

| Skupina | Problém | Co E&H nabízí (tip) |
|---|---|---|
| Developer | potřebuje rychle prodat byty a nechce koordinovat 7 dodavatelů | prodej a marketing projektu od A do Z, financování kupců, právní koordinace |
| Jednotlivec | hledá bydlení nebo investici do nemovitosti a neví, jak na financování | vyhledání nebo prodej nemovitosti, zajištění financování |
| Firma / podnikatel | financování projektů, čísla v pořádku | financování; účetnictví stručně s odkazem na ehucetnikancelar.cz |

Pravidla, aby to fungovalo:
1. **Společná úvodní věta** pojmenuje společného jmenovatele (nemovitosti, prodej, financování, právo propojené v jednom), ne výčet oborů.
2. **Rozcestník pod úvodem:** „Jsem developer / Hledám bydlení nebo investici / Mám firmu“.
3. **Vlastní stránka pro každou skupinu:** její problém, řešení, případová studie, výzva k akci. Pro SEO je to výhoda, protože každá stránka cílí na své fráze.
4. **Pořadí podle byznysu:** skupina, která nosí nejvíc peněz, je první a nejvýraznější.
5. **Důkaz pro každou skupinu:** skupina bez případové studie nebo reference působí jako „taky to umíme“.
6. **Regulace:** u jednotlivců (hypotéky, spotřebitelské úvěry) je registrace u ČNB nutnost a web ji musí uvést.

### Návrh struktury webu (po ověření)
- Úvod: jedna jasná věta, pro koho a jaký výsledek, výzva k akci.
- Stránka pro každou službu (prodej a marketing projektů, financování, právní a smluvní koordinace).
- **Případové studie**: přehled a vlastní stránka pro každou (Rezidence Za Bankou, nový projekt). Viz kapitola 4.
- O nás / Eliška, jak spolupráce probíhá, kontakt s formulářem.
- Technicky: title a meta description na každé stránce, Schema.org (Organization, Person, Service), sitemap, analytika s měřením odeslaných poptávek.

---

## 4. Případové studie

Hlavní důkaz, že služba funguje. Místo „děláme marketing, prodej a financování“ ukazují: **tohle jsme řešili, takhle jsme to udělali, takový je výsledek a tolik z toho měl klient.**
Na úvodní stránce bude výběr s jedním hlavním číslem u každé studie. Každá studie dostane vlastní stránku (vyhledávání podle lokality a názvu projektu).

### Šablona jedné studie
1. **Název a jednovětý výsledek** v titulku, např. „Rezidence Za Bankou: polovina bytů prodaná před kolaudací“.
2. **Klíčová čísla** (3–4 dlaždice): počet jednotek, doba prodeje, podíl prodaný před kolaudací, počet poptávek nebo rezervací.
3. **Výchozí situace:** kdo je klient, co měl, co ho trápilo, jaký byl cíl.
4. **Co jsme udělali:** konkrétní kroky po oblastech (marketing, prodej, právo, financování kupců, standardy).
5. **Výsledek:** čísla před a po, termíny, odezva kupců.
6. **Přínos pro klienta:** co z toho měl developer, tedy peníze, čas a míň starostí (např. dřívější příjmy z prodeje, nižší náklady na financování, jeden kontakt místo sedmi).
7. **Citace klienta** se jménem a fotkou (pokud souhlasí).
8. **Fotky a vizualizace**, případně ukázka webu a kampaní.
9. **Výzva k akci:** „Chystáte podobný projekt? Promluvme si.“

Technicky: Schema.org (`Article` nebo `CreativeWork` s odkazem na `Organization`), vlastní title a description, interní odkazy na příslušné služby.

### Rezidence Za Bankou (rozpracováno)
- **Výsledek:** polovina projektu vyprodaná před kolaudací. *(Ověřit přesné číslo.)*
- **Známá fakta:** centrum Břeclavi, 2 budovy, 16 bytů (1+kk až 3+kk), zkolaudováno, k 2026-11-17 prodáno 9 a rezervováno 2 (zdroj: rezidencezabankou.cz). Vlastní web projektu je ukázka práce (odkaz ze studie).
- **Co jsme udělali (z webu):** marketingová a prodejní strategie, web projektu, sociální sítě, cílené kampaně, právní koordinace s advokátní kanceláří, smluvní dokumentace, organizace podpisů rezervací a kupních smluv, financování pro kupce, výběr standardů.
- **Chybí:** lokalita, počet bytů, časová osa (start prodeje, kolaudace, vyprodání), čísla z kampaní, přínos pro developera, citace, fotky, souhlas se zveřejněním jména developera.

### Nový projekt
- Podklady chybí (viz dotazník).

---

## 5. Dotazník pro Elišku (podle priority)

1. **Kdo je hlavní zákazník** a odkud přichází většina zakázek (doporučení, síť, internet)?
2. **Co pro koho?** Pro každou skupinu (developer, jednotlivec, firma, případně další): co jí nabízíš, jaký její problém řešíš a kolik zhruba zakázek a tržeb ti nosí. Která skupina je hlavní? Je nějaká, kterou na webu oslovovat nechceš?
3. **Pod jakou registrací** děláš finanční služby a reality? Jaká je role Handel Reality?
4. **Případové studie.** Ke každému projektu (Rezidence Za Bankou, nový projekt a případně další):
   - S čím za tebou klient přišel? Co ho trápilo a jaký měl cíl?
   - Co konkrétně jsi zajistila?
   - Výsledek v číslech: počet jednotek, lokalita, za jak dlouho se prodalo, kolik před kolaudací, počet poptávek a rezervací, výsledky kampaní.
   - Co z toho měl klient: dřívější příjmy, ušetřený čas a náklady, vyšší ceny?
   - Citace klienta, fotky a vizualizace, souhlas se zveřejněním jména.
   - Máš i menší zakázky (např. prodej jednoho bytu, financování), které by šly ukázat?
5. Jak spolupráce probíhá od prvního kontaktu? Jaký je cenový model (paušál, provize, kombinace)? Smí být na webu orientační cena?
6. **Nový projekt:** název, popis, role E&H, odkaz, obrázky.
7. Má web mluvit za firmu („my"), nebo osobně za tebe („já")?
8. E-mail na `.com` u webu na `.cz` je záměr?
9. Logo a barvy: stejné jako účetní kancelář, nebo vlastní?
10. Co by mělo být výsledkem webu? Kolik poptávek měsíčně by byl úspěch?
