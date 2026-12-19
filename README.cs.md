# SEVA — Encyklopedie pohody

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.3.3 · **Poslední aktualizace:** 22. 11. 2026

**Stav:** experimentální (zdravotní obsah nebyl zkontrolován odborníkem) · **Offline:** úplné (žádné síťové požadavky; zdroje jsou odkazy otevírané kliknutím)

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Kompletní průvodce pohodou v jediném souboru HTML, bez účtu a bez sledování.

**Aplikace online:** https://chiuta.github.io/SEVA/

![Snímek obrazovky](screenshot.en.png)

## Co to je

SEVA je interaktivní encyklopedie (v 8 jazycích) o spánku, cirkadiánním rytmu, dýchání, výživě, pohybu, regeneraci, držení těla, všímavosti, stresu, vedení deníku a návycích, s praktickými nástroji. Aplikace uvádí, že nenahrazuje lékařskou ani psychologickou péči a že nabízí referenční materiál a nástroje k sebepozorování, nikoli diagnózu nebo léčbu.

**Jazyky:** všechny dlouhé texty (sekce, úvod, poznámky, historie: asi 43 000 znaků), slovníček a banka otázek kvízu (226 řetězců) jsou k dispozici v 8 jazycích; vlastní jména, názvy jazyků a citace/názvy norem zůstávají beze změny. Překlady jsou automatické a nebyly ověřeny rodilými mluvčími; **veškerý zdravotní obsah (dýchání, spánek, výživa, pohyb, stres, zdroje pomoci v krizi, kvíz, slovníček) vyžaduje odbornou kontrolu**; aplikace nenahrazuje lékařskou ani psychologickou péči.

## Funkce

Obsah je uspořádán do číslovaných sekcí (boční nabídka, ☰ na mobilu):

- Orientace: Domů, Historie a věda.
- Rytmy těla: Cirkadiánní rytmus (interaktivní ciferník kreslený v SVG), Spánek, Dýchání.
- Tělo: Výživa a hydratace, Pohyb a trénink, Regenerace, Držení těla a ergonomie.
- Mysl: Všímavost a meditace, Stres a regulace, Deník a návyky.
- Každodenní praxe: Vyvážený den, Sada pro pohodu, Kalkulačky a nástroje, Výzvy a cíle.
- Zdroje: Když potřebujete pomoc, Kvíz znalostí (s osvědčením o absolvování), Slovníček A–Ž.
- Perspektiva: Přehled a vzorce.
- Pohodlí při čtení v postranním panelu: velikost textu (A−/A+, 100–150 %), „Čitelný text“ (bezpatkové písmo se zvětšenými mezerami) a vysoký „Kontrast“; vysoký kontrast se zapne automaticky, pokud ho systém požaduje (`prefers-contrast: more`). Nastavení existují jen pro relaci (nic se neukládá v prohlížeči).
- Počáteční motiv se řídí předvolbou systému (`prefers-color-scheme`); zkratka `/` přesune fokus na globální vyhledávání.
- Globální vyhledávání, motiv Den/Noc, ukazatel „fáze dne“, tisk aktuální sekce, „Ověřit integritu souboru“ (SHA-256 DOM při načtení), „Z čeho se soubor skládá“ a „Nahlásit chybu“ (odkaz na GitHub).
- „🔊 Poslouchat aktuální sekci“ (postranní panel): čte otevřenou sekci nahlas pomocí řečové syntézy prohlížeče (`speechSynthesis`, jazyk `ro-RO`; kvalita závisí na hlasech nainstalovaných v systému; tlačítko je skryto, pokud ho prohlížeč neposkytuje); zastaví se druhým stisknutím nebo při změně sekce. Aplikace neprovádí žádné síťové požadavky.
- Deník, osobní poznámky, pokrok v rozloženém opakování a osvědčení lze exportovat/importovat jako soubory JSON.

## Deník spánku a rytmu (v2.0.0)

V §11 deník získává čas uložení ke spánku, čas probuzení a denní energii (1–5). Ze záznamů s časy SEVA lokálně vypočítá průměrnou délku, pravidelnost uléhání, posun víkendu oproti zbytku týdne a (od 6 záznamů) energii po delších a kratších nocích a poté odkáže na odpovídající sekce průvodce. Jde o popisné vzorce z vašich vlastních dat s přibližnými prahovými hodnotami: nejde o diagnózu. Data zůstávají pouze v paměti (jako celý deník) a exportují/importují se jako `seva-jurnal.json`.

## Nové funkce (v1.4.0, 14. října 2026)

V této verzi nejsou žádné nové výukové funkce: **rozložené opakování již existuje** (§17 Kvíz znalostí, „Režim: rozložené opakování“, zjednodušený SM-2, s exportem/importem pokroku) a nebylo duplikováno. Jediným přírůstkem je níže uvedená sada.

### Transparentnost a záloha (fff-kit)

Kliknutí (nebo Enter) na zobrazenou verzi (`v 1.4.0 · 2026-10-14`) otevře okno „Transparentnost“: deklarované síťové hostitele (0 externích požadavků), klíče místního úložiště s velikostmi, použitá rozhraní API, velikost a SHA-256 souboru (s ověřením staženého souboru) a **zálohu** dat aplikace do souboru `.fff.json` (volitelně šifrovanou heslem, AES-GCM 256 / PBKDF2; heslo nelze obnovit), import s potvrzením a smazání dat aplikace. Sada (`fff-kit`, moduly: core, label, bundle) je vložena do `index.html`, neprovádí síťové požadavky a nemění existující data; bez ní aplikace funguje stejně. SEVA nepoužívá `localStorage`, takže záloha sady bude (téměř) prázdná; pokrok v kvízu zůstává exportovatelný přes „Exportă progresul“ (Exportovat pokrok). Texty sady jsou v 8 jazycích (ro, en, fr, it, es, pt, hu, de); **překlady fr/it/es/pt/hu/de jsou automatické a nebyly ověřeny rodilými mluvčími**. Vlastní rozhraní a obsah aplikace jsou rovněž k dispozici v 8 jazycích (viz poznámka o jazycích nahoře); překlady obsahu jsou automatické a nebyly ověřeny rodilými mluvčími.

## Uživatelská příručka

1. Procházejte z postranní nabídky (☰ v telefonu) nebo z globálního vyhledávání (⌕).
2. Přepněte motiv pomocí „☾ Noapte“ (Noc) / „☀ Zi“ (Den).
3. Interaktivní sekce (cirkadiánní ciferník, dechová cvičení, kalkulačky, test BOLT atd.) používejte přímo na stránce.
4. V §11 Deník a návyky: deník žije pouze v paměti, dokud je stránka otevřená, a při opětovném načtení zmizí. Stiskněte „💾 Exportă jurnalul (.json)“ (Exportovat deník (.json)), abyste jej uložili jako `seva-jurnal.json`, a „📂 Importă“ (Importovat), abyste jej znovu načetli při příští návštěvě (existuje také „Distribuie fișierul“ (Sdílet soubor)).
5. Poznámky (`seva-notite.json`) a pokrok v rozloženém opakování (`seva-repetitie-spatiata.json`) se rovněž ukládají přes „💾 Exportă (.json)“ a „💾 Exportă progresul“ a znovu načítají přes „📂 Importă“ / „📂 Importă progresul“.
6. V §17 Kvíz znalostí vyplňte jméno pro osvědčení a stiskněte „Generează certificat“ (Vygenerovat osvědčení); osvědčení se stáhne jako `seva-certificat.json`.
7. „Printează secțiunea curentă“ (Vytisknout aktuální sekci) vytiskne otevřenou sekci.

## Soukromí a síť

- Aplikace výslovně uvádí, že nepoužívá localStorage, sessionStorage ani cookies; v kódu na ně nejsou žádná volání. Stav existuje pouze v paměti do opětovného načtení, kromě souborů, které sami exportujete.
- Neprovádí žádné síťové požadavky (žádný `fetch`, CDN ani externí skripty). Obsahuje pouze odkazy otevírané kliknutím: mentalhealthforromania.org, findahelpline.com, antisuicid.ro, who.int, sleepfoundation.org, github.com (hlášení chyb), trom.tf a chiuta.github.io.

## Lokální spuštění / offline

Stáhněte `index.html` a otevřete jej v prohlížeči; nepotřebuje internet (externí odkazy se otevírají pouze kliknutím).

## Zdroje podle sekcí a datum kontroly (2.0.1, 27. 10. 2026)

- Každá z 20 sekcí nyní končí blokem **„Zdroje a kontrola“** (8 jazyků). Zdroje jsou pouze ty **ověřené na webu dne 27. 10. 2026**: WHO (Ústava WHO; informační přehled „Zdravá strava“; pokyny WHO k fyzické aktivitě a sedavému chování; „Doing What Matters in Times of Stress“), AASM/SRS (Watson et al., 2015, délka spánku dospělých), Nobelova cena 2017 (cirkadiánní rytmus), Selye (1936, *Nature*), Kabat-Zinn (1982) a Lally et al. (2010, vytváření návyků). Zdroje poskytují **obecný kontext a nepokrývají každé tvrzení** v sekci.
- Sekce bez ověřeného zdroje (dýchání, regenerace, držení těla, vyvážený den, sada pro pohodu, kalkulačky, výzvy, kvíz, slovníček) zobrazují výslovné **„Zdroje: bude doplněno“**; přehled je označen jako odvozený z vašich vlastních dat. **Žádné zdroje nebyly vymyšleny.**
- **Datum:** „Poslední aktualizace seznamu zdrojů: 27. 10. 2026“ datuje **pouze přidání těchto seznamů**. **Neproběhla odborná kontrola obsahu**, což aplikace uvádí v každém bloku.
- **K ověření (označeno v aplikaci):** sekce Spánek uvádí „7–9 hodin“, ale citovaný zdroj (Watson et al., 2015) doporučuje „7 hodin nebo více“. Čísla a provozní doba v sekci „Když potřebujete pomoc“ nebyly při této aktualizaci znovu ověřeny.
- Text zdravotního obsahu nebyl upraven. Zdroje jsou odkazy otevírané pouze kliknutím; aplikace stále neprovádí žádné síťové požadavky.

## Zdroje doplněné pro čtyři sekce (2.1.0, 27. 10. 2026)

- **Dýchání:** NHS, „Breathing exercises for stress“ (nhs.uk; stránka naposledy zkontrolována 12. června 2026 podle stránky). **Regenerace:** NHS inform (Skotsko), „Pain and injuries after exercise“ (stránka naposledy aktualizována 29. dubna 2024). **Držení těla** a **Vyvážený den:** Bull F.C. et al. (2020), pokyny WHO z roku 2020 k fyzické aktivitě a sedavému chování, *Br J Sports Med* 54(24):1451–1462 (doi:10.1136/bjsports-2020-102955), a stránka Americké akademie oftalmologie „Eye Strain and Sleepy Eyes: How to Prevent Eye Discomfort“ (zveřejněno 5. května 2023; pravidlo 20-20-20). Všechny byly otevřeny na webu dne 27. 10. 2026.
- Každý blok uvádí, **co zdroj nepokrývá**, přeloženo do 8 jazyků (fr/it/es/pt/de/hu: strojový překlad). Příklady: zdroj o dýchání popisuje pouze pomalé břišní dýchání (nikoli vzorce v nástroji, bloudivý nerv, CO2 ani HRV); zdroj o regeneraci uvádí, že bolestivost obvykle ustane do 2–5 dnů, a doporučuje několik dní počkat, což **nepotvrzuje** tvrzení sekce, že „lehký pohyb pomáhá víc než úplný klid“ (označeno „k ověření“); zdroj WHO doporučuje snížit sedavý čas, ale uvádí, že důkazy nebyly dostatečné ke stanovení prahu, takže přestávky „každých 30–60 minut“ nemají zdroj.
- **Stále „Zdroje: bude doplněno“:** sada pro pohodu, kalkulačky, výzvy, kvíz, slovníček (nebyl nalezen autoritativní zdroj odpovídající jejich obsahu). **Žádná odborná kontrola obsahu** — v každém bloku stále „neprovedena“. Obsah zdravotního textu nebyl upraven.
- Testy: `tests/sources.test.mjs` (68 kontrol: pouze URL z ověřeného seznamu, příznaky přeložené do 8 jazyků, zbývající sekce stále označeny).

## Historie / Seznam změn

### 2.1.0 — 27. 10. 2026 (předchozí: 2.0.1)

Přidány zdroje pro dýchání, regeneraci, držení těla a vyvážený den (NHS, NHS inform, WHO 2020, AAO) s výslovnými příznaky pokrytí; pět sekcí zůstává „bude doplněno“; obsah beze změny.

### 2.0.1 — 27. 10. 2026 (předchozí: 2.0.0)

Blok „Zdroje a kontrola“ v každé sekci (pouze ověřené zdroje; jinak „bude doplněno“); obsah beze změny.

### 2.0.0 — 26. 10. 2026

- Deník spánku a rytmu: uložení ke spánku, probuzení, energie; místní vzorce a odkazy na průvodce; testy v `tests/sleep.test.mjs`.

### 1.6.9 — 23. 10. 2026

- Dotykové cíle alespoň 44 px na dotykových zařízeních (`pointer:coarse`); stolní verze beze změny.

### 1.6.7 — 22. 10. 2026

fff-kit 1.1.4: dotykové cíle a minimální velikost textu; dotykové cíle a velikost textu opraveny.

### 1.6.6 — 22. 10. 2026
- Přístupnost: vyhledávací pole nyní zobrazuje zřetelný obrys fokusu (kontrast alespoň 3:1) v nočním i denním motivu.

### 1.6.5 — 22. 10. 2026
- fff-kit 1.1.2: PBKDF2 s 600 000 iteracemi, ochrana proti clickjackingu

### 1.6.4 — 22. 10. 2026
- Přístupnost: na stránce přesně jeden H1 (nadpis úvodní stránky je nyní prvek druhé úrovně ohlašovaný jako první úroveň; vzhled beze změny).
- Mobil: veškerý text zvětšen na alespoň 12 px; odkazy v zápatí a odkazy na zdroje mají větší dotykovou plochu.

### 1.6.3 — 22. 10. 2026
- Oprava překladu: popis (a název) v panelu transparentnosti nyní následují jazyk rozhraní.

### 1.6.2 — 22. 10. 2026
- Opravy překladu: název stránky a meta značky následují jazyk rozhraní; zástupné texty a popisky textových polí přeloženy; odstraněno osamocené rumunské slovo.

### 19. 10. 2026 (v1.6.1)
- Všechny dlouhé texty, slovníček a banka otázek kvízu jsou přeloženy do en, fr, it, es, pt, de, hu (683 nových řádků slovníku); řádek „dlouhé texty zůstávají v rumunštině“ byl odstraněn. Zdravotní obsah vyžaduje odbornou kontrolu.

### 19. října 2026 (v1.5.0)
- Adresa `#sec=<id>[&from=<slug>]` přímo otevře existující sekci (neznámé id se ignoruje). Obsah se nezměnil.

### 14. října 2026 (v1.4.0)
- fff-kit: okno „Transparentnost“ a jednotná záloha. Obsah a rozložené opakování se nezměnily.

### 12. října 2026 (v1.3.4)
- 1.3.4 — 12. 10. 2026: verze a datum poslední aktualizace se zobrazují v aplikaci

### 11. října 2026 (v1.3.3)
- Nová funkce: „Poslouchat aktuální sekci“ (čtení nahlas, otestováno simulovanou syntézou: start, stop, změna sekce, konec).
- Větší dotykové cíle pro odkazy a tlačítka v zápatí postranního panelu.

### 11. října 2026 (v1.3.2)
- Pohodlí při čtení (velikost textu, čitelný text, vysoký kontrast), počáteční motiv podle předvolby systému, zkratka `/`, podpora `forced-colors`.
- Opraveno rozložení lišty nástrojů v zápatí (odkazy pro hlášení/tisk/integritu byly stlačeny do jednoho řádku); cirkadiánní ciferníky se na úzkých obrazovkách zmenšují.
- CSP: `script-src` s hashem místo `'unsafe-inline'`.
- Aktualizovaný snímek obrazovky.

### 11. října 2026 (v1.3.1)
- Globální vyhledávání a slovníček nyní ignorují diakritiku („meditatie“ najde „meditație“).
- Přístupnost: mobilní horní lišta jako <header>, opraveno pořadí nadpisů (axe: 0 porušení).
- Přidáno přísné CSP (žádná síťová připojení); verze 1.3.1 v aplikaci.

## Licence

MIT — viz soubor `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Všechny knihovny třetích stran zahrnuté v souboru si ponechávají vlastní licence.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Shrnutí v angličtině

SEVA je encyklopedie pohody v 8 jazycích v jediném souboru: cirkadiánní rytmus, spánek, dýchání, výživa, pohyb, regenerace, držení těla, všímavost, stres, návyky, s kalkulačkami, deníkem, kvízem znalostí s osvědčením o absolvování a slovníčkem. Nejde o lékařskou radu. Má možnosti pohodlí při čtení (velikost textu, čitelné písmo, vysoký kontrast; jen pro relaci). Nic neukládá v prohlížeči (deník, poznámky a pokrok se exportují/importují jako JSON) a neprovádí žádné síťové požadavky.

## Audit

Audit: 10. 10. 2026 — ověřeno: 0 chyb JS, 0 síťových požadavků, 0 použití localStorage/sessionStorage/cookies; axe (WCAG 2.1 AA) spuštěn na všech sekcích, v nočním motivu, denním motivu a na mobilu, bez závažných/kritických porušení po opravách kontrastu. Zdravotní obsah je informativní a nebyl lékařsky ověřen; číslo linky Antisuicid TelVerde (0800 801 200) a její provozní doba mohou být změněny provozovatelem.
