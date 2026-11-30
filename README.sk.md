# SEVA — Encyklopédia pohody

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.3.3 · **Posledná aktualizácia:** 22. novembra 2026

**Stav:** experimentálny (obsah o zdraví nebol skontrolovaný odborníkom) · **Offline:** úplne (žiadne sieťové požiadavky; zdroje sú odkazy otvárané kliknutím)

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Kompletný sprievodca pohodou v jedinom súbore HTML, bez účtu a bez sledovania.

**Živá aplikácia:** https://chiuta.github.io/SEVA/

![Snímka obrazovky](screenshot.en.png)

## Čo to je

SEVA je interaktívna encyklopédia (v 8 jazykoch) o spánku, cirkadiánnom rytme, dýchaní, výžive, pohybe, regenerácii, držaní tela, všímavosti, strese, vedení denníka a návykoch, s praktickými nástrojmi. Aplikácia uvádza, že nenahrádza lekársku ani psychologickú starostlivosť a že ponúka referenčný materiál a nástroje na sebapozorovanie, nie diagnostiku ani liečbu.

**Jazyky:** všetky dlhé texty (sekcie, úvod, poznámky, história: asi 43 000 znakov), slovník pojmov a banka otázok kvízu (226 reťazcov) sú k dispozícii v 8 jazykoch; vlastné mená, názvy jazykov a citáty/názvy noriem zostávajú nezmenené. Preklady sú automatické a nie sú overené rodenými hovorcami; **všetok obsah o zdraví (dýchanie, spánok, výživa, pohyb, stres, zdroje pomoci v kríze, kvíz, slovník) si vyžaduje odbornú kontrolu**; aplikácia nenahrádza lekársku ani psychologickú starostlivosť.

## Funkcie

Obsah je usporiadaný do očíslovaných sekcií (bočné menu, ☰ na mobile):

- Orientácia: Domov, História a veda.
- Telesné rytmy: Cirkadiánny rytmus (interaktívny ciferník nakreslený v SVG), Spánok, Dýchanie.
- Telo: Výživa a hydratácia, Pohyb a tréning, Regenerácia, Držanie tela a ergonómia.
- Myseľ: Všímavosť a meditácia, Stres a regulácia, Denník a návyky.
- Každodenná prax: Vyvážený deň, Súprava pohody, Kalkulačky a nástroje, Výzvy a ciele.
- Zdroje: Keď potrebujete pomoc, Vedomostný kvíz (s osvedčením o absolvovaní), Slovník A–Z.
- Perspektíva: Prehľad a vzorce.
- Pohodlie pri čítaní v bočnom paneli: veľkosť textu (A−/A+, 100–150 %), „Čitateľný text“ (písmo bez pätiek so zväčšeným rozstupom) a vysoký „Kontrast“; vysoký kontrast sa zapne automaticky, ak si to vyžiada systém (`prefers-contrast: more`). Nastavenia existujú len počas relácie (v prehliadači sa nič neukladá).
- Počiatočná téma sleduje systémové nastavenie (`prefers-color-scheme`); skratka `/` presunie fokus na globálne vyhľadávanie.
- Globálne vyhľadávanie, téma Deň/Noc, indikátor „fázy dňa“, tlač aktuálnej sekcie, „Overiť integritu súboru“ (SHA-256 DOM v čase načítania), „Z čoho sa súbor skladá“ a „Nahlásiť chybu“ (odkaz na GitHub).
- „🔊 Vypočuť aktuálnu sekciu“ (bočný panel): číta otvorenú sekciu nahlas pomocou syntézy reči prehliadača (`speechSynthesis`, jazyk `ro-RO`; kvalita závisí od hlasov nainštalovaných v systéme; tlačidlo je skryté, ak ho prehliadač neposkytuje); zastaví sa druhým stlačením alebo pri zmene sekcie. Aplikácia nevykonáva žiadne sieťové požiadavky.
- Denník, osobné poznámky, postup rozloženého opakovania a osvedčenie možno exportovať/importovať ako súbory JSON.

## Denník spánku a rytmu (v2.0.0)

V §11 denník získava čas ukladania do postele, čas prebudenia a dennú energiu (1–5). Zo záznamov s časmi SEVA lokálne vypočíta priemernú dĺžku, pravidelnosť času ukladania, posun víkendu oproti zvyšku týždňa a (pri 6+ záznamoch) energiu po dlhších a kratších nociach, potom odkáže na zodpovedajúce sekcie sprievodcu. Ide o opisné vzorce z vašich vlastných údajov s približnými prahmi: nie je to diagnóza. Údaje zostávajú len v pamäti (ako celý denník) a exportujú sa/importujú ako `seva-jurnal.json`.

## Nové funkcie (v1.4.0, 14. októbra 2026)

V tejto verzii nie sú žiadne nové vzdelávacie funkcie: **rozložené opakovanie už existuje** (§17 Vedomostný kvíz, „Režim: rozložené opakovanie“, zjednodušený SM-2, s exportom/importom postupu) a nebolo zdvojené. Jediným doplnkom je súprava nižšie.

### Transparentnosť a záloha (fff-kit)

Kliknutie (alebo Enter) na zobrazenú verziu (`v 1.4.0 · 2026-10-14`) otvorí okno „Transparentnosť“: deklarované sieťové hostiteľské servery (0 externých požiadaviek), kľúče lokálneho úložiska s veľkosťami, použité API, veľkosť a SHA-256 súboru (s overovačom pre stiahnutý súbor) a **záloha** údajov aplikácie do súboru `.fff.json` (voliteľne šifrovaná heslom, AES-GCM 256 / PBKDF2; heslo sa nedá obnoviť), import s potvrdením a odstránenie údajov aplikácie. Súprava (`fff-kit`, moduly: core, label, bundle) je vložená do `index.html`, nevykonáva sieťové požiadavky a nemení existujúce údaje; bez nej aplikácia funguje rovnako. SEVA nepoužíva `localStorage`, takže záloha súpravy bude (takmer) prázdna; postup kvízu zostáva exportovateľný cez „Exportă progresul“ (Exportovať postup). Texty súpravy sú v 8 jazykoch (ro, en, fr, it, es, pt, hu, de); **preklady fr/it/es/pt/hu/de sú automatické a nie sú skontrolované rodenými hovorcami**. Vlastné rozhranie a obsah aplikácie sú tiež k dispozícii v 8 jazykoch (pozri poznámku o jazykoch v hornej časti); preklady obsahu sú automatické a nie sú overené rodenými hovorcami.

## Používateľská príručka

1. Pohybujte sa v bočnom menu (☰ na telefóne) alebo cez globálne vyhľadávanie (⌕).
2. Tému prepnete tlačidlom „☾ Noapte“ (Noc) / „☀ Zi“ (Deň).
3. Interaktívne sekcie (cirkadiánny ciferník, dychové cvičenia, kalkulačky, test BOLT atď.) používajte priamo na stránke.
4. V §11 Denník a návyky: denník žije len v pamäti, kým je stránka otvorená, a po opätovnom načítaní zmizne. Stlačte „💾 Exportă jurnalul (.json)“ (Exportovať denník (.json)), aby ste ho uložili ako `seva-jurnal.json`, a „📂 Importă“ (Importovať), aby ste ho pri budúcej návšteve znova načítali (existuje aj „Distribuie fișierul“ (Zdieľať súbor)).
5. Poznámky (`seva-notite.json`) a postup rozloženého opakovania (`seva-repetitie-spatiata.json`) sa tiež ukladajú cez „💾 Exportă (.json)“ a „💾 Exportă progresul“ a znova načítavajú cez „📂 Importă“ / „📂 Importă progresul“.
6. V §17 Vedomostný kvíz vyplňte meno na osvedčenie a stlačte „Generează certificat“ (Vytvoriť osvedčenie); osvedčenie sa stiahne ako `seva-certificat.json`.
7. „Printează secțiunea curentă“ (Vytlačiť aktuálnu sekciu) vytlačí otvorenú sekciu.

## Súkromie a sieť

- Aplikácia výslovne uvádza, že nepoužíva localStorage, sessionStorage ani cookies; v kóde nie sú žiadne volania na ne. Stav existuje len v pamäti do opätovného načítania, okrem súborov, ktoré si sami exportujete.
- Nevykonáva žiadne sieťové požiadavky (žiadny `fetch`, CDN ani externé skripty). Obsahuje iba odkazy otvárané kliknutím: mentalhealthforromania.org, findahelpline.com, antisuicid.ro, who.int, sleepfoundation.org, github.com (hlásenie chýb), trom.tf a chiuta.github.io.

## Lokálne spustenie / offline

Stiahnite si `index.html` a otvorte ho v prehliadači; internet nie je potrebný (externé odkazy sa otvárajú len kliknutím).

## Zdroje podľa sekcií a dátum kontroly (2.0.1, 2026-10-27)

- Každá z 20 sekcií teraz končí blokom **„Zdroje a kontrola“** (8 jazykov). Zdroje sú iba tie, ktoré boli **overené na webe 2026-10-27**: WHO (Ústava WHO; informačný list „Healthy diet“; usmernenia WHO o fyzickej aktivite a sedavom správaní; „Doing What Matters in Times of Stress“), AASM/SRS (Watson a kol., 2015, dĺžka spánku dospelých), Nobelova cena 2017 (cirkadiánny rytmus), Selye (1936, *Nature*), Kabat-Zinn (1982) a Lally a kol. (2010, tvorba návykov). Zdroje poskytujú **všeobecný kontext a nepokrývajú každé tvrdenie** v sekcii.
- Sekcie bez overeného zdroja (dýchanie, regenerácia, držanie tela, vyvážený deň, súprava pohody, kalkulačky, výzvy, kvíz, slovník) zobrazujú výslovné **„Zdroje: doplniť“**; prehľad je označený ako odvodený z vašich vlastných údajov. **Žiadne zdroje neboli vymyslené.**
- **Dátum:** „Posledná aktualizácia zoznamu zdrojov: 2026-10-27“ datuje **iba pridanie týchto zoznamov**. **Neexistuje odborná kontrola obsahu** a aplikácia to uvádza v každom bloku.
- **Na overenie (označené v aplikácii):** sekcia Spánok uvádza „7–9 hodín“, ale citovaný zdroj (Watson a kol., 2015) odporúča „7 hodín alebo viac“. Čísla a rozvrhy v sekcii „Keď potrebujete pomoc“ sa pri tejto aktualizácii znova nekontrolovali.
- Text obsahu o zdraví nebol zmenený. Zdroje sú odkazy otvárané iba kliknutím; aplikácia stále nevykonáva sieťové požiadavky.

## Doplnené zdroje pre štyri sekcie (2.1.0, 2026-10-27)

- **Dýchanie:** NHS, „Breathing exercises for stress“ (nhs.uk; stránka naposledy skontrolovaná 12. júna 2026 podľa samotnej stránky). **Regenerácia:** NHS inform (Škótsko), „Pain and injuries after exercise“ (stránka naposledy aktualizovaná 29. apríla 2024). **Držanie tela** a **Vyvážený deň:** Bull F.C. a kol. (2020), usmernenia WHO 2020 o fyzickej aktivite a sedavom správaní, *Br J Sports Med* 54(24):1451–1462 (doi:10.1136/bjsports-2020-102955), a stránka Americkej akadémie oftalmológie „Eye Strain and Sleepy Eyes: How to Prevent Eye Discomfort“ (zverejnená 5. mája 2023; pravidlo 20-20-20). Všetky boli otvorené na webe 2026-10-27.
- Každý blok uvádza, **čo zdroj nepokrýva**, preložené do 8 jazykov (fr/it/es/pt/de/hu: strojový preklad). Príklady: zdroj o dýchaní opisuje iba pomalé brušné dýchanie (nie vzorce z nástroja, blúdivý nerv, CO2 ani HRV); zdroj o regenerácii hovorí, že svalová bolesť zvyčajne ustúpi do 2–5 dní, a navrhuje niekoľko dní počkať, čo **nepotvrdzuje** tvrdenie sekcie „ľahký pohyb pomáha viac než úplný odpočinok“ (označené „na overenie“); zdroj WHO odporúča skrátiť sedavý čas, ale uvádza, že dôkazy boli nedostatočné na stanovenie prahu, takže prestávky „každých 30–60 minút“ nemajú zdroj.
- **Stále „Zdroje: doplniť“:** súprava pohody, kalkulačky, výzvy, kvíz, slovník (nenašiel sa žiadny autoritatívny zdroj zodpovedajúci ich obsahu). **Žiadna odborná kontrola obsahu** — v každom bloku stále „nevykonaná“. Obsah textu o zdraví nebol zmenený.
- Testy: `tests/sources.test.mjs` (68 kontrol: iba URL zo zoznamu overených, príznaky preložené do 8 jazykov, zvyšné sekcie stále označené).

## História / Zoznam zmien

### 2.1.0 — 2026-10-27 (predchádzajúca: 2.0.1)

Pridané zdroje pre dýchanie, regeneráciu, držanie tela a vyvážený deň (NHS, NHS inform, WHO 2020, AAO) s výslovnými príznakmi pokrytia; päť sekcií zostáva „doplniť“; obsah nezmenený.

### 2.0.1 — 2026-10-27 (predchádzajúca: 2.0.0)

Blok „Zdroje a kontrola“ v každej sekcii (iba overené zdroje; inak „doplniť“); obsah nezmenený.

### 2.0.0 — 2026-10-26

- Denník spánku a rytmu: ukladanie do postele, prebudenie, energia; lokálne vzorce a odkazy na sprievodcu; testy v `tests/sleep.test.mjs`.

### 1.6.9 — 2026-10-23

- Dotykové plochy aspoň 44 px na dotykových zariadeniach (`pointer:coarse`); desktop je nezmenený.

### 1.6.7 — 2026-10-22

fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu; dotykové plochy a veľkosť textu opravené.

### 1.6.6 — 2026-10-22
- Prístupnosť: pole vyhľadávania teraz zobrazuje jasný rámik fokusu (kontrast aspoň 3:1) v nočnej aj dennej téme.

### 1.6.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterácií, ochrana proti clickjackingu

### 1.6.4 — 2026-10-22
- Prístupnosť: presne jeden H1 na stránke (nadpis domovskej stránky je teraz prvok druhej úrovne oznamovaný ako prvá; vzhľad je nezmenený).
- Mobil: všetok text zväčšený na aspoň 12 px; odkazy v pätičke a odkazy na zdroje majú väčšiu plochu na ťuknutie.

### 1.6.3 — 2026-10-22
- Oprava prekladu: popis (a názov) v paneli transparentnosti teraz sledujú jazyk rozhrania.

### 1.6.2 — 2026-10-22
- Opravy prekladu: titulok stránky a meta značky sledujú jazyk rozhrania; zástupné texty a popisky textových polí sú preložené; odstránené jedno izolované rumunské slovo.

### 2026-10-19 (v1.6.1)
- Všetky dlhé texty, slovník a banka otázok kvízu sú preložené do en, fr, it, es, pt, de, hu (683 nových riadkov slovníka); riadok „dlhé texty zostávajú v rumunčine“ bol odstránený. Obsah o zdraví si vyžaduje odbornú kontrolu.

### 19. októbra 2026 (v1.5.0)
- Adresa `#sec=<id>[&from=<slug>]` priamo otvorí existujúcu sekciu (neznáme id sa ignoruje). Obsah sa nezmenil.

### 14. októbra 2026 (v1.4.0)
- fff-kit: okno „Transparentnosť“ a jednotná záloha. Obsah a rozložené opakovanie sa nezmenili.

### 12. októbra 2026 (v1.3.4)
- 1.3.4 — 2026-10-12: verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii

### 11. októbra 2026 (v1.3.3)
- Nová funkcia: „Vypočuť aktuálnu sekciu“ (čítanie nahlas, testované so simulovanou syntézou: štart, zastavenie, zmena sekcie, koniec).
- Väčšie dotykové plochy pre odkazy a tlačidlá v pätičke bočného panela.

### 11. októbra 2026 (v1.3.2)
- Pohodlie pri čítaní (veľkosť textu, čitateľný text, vysoký kontrast), počiatočná téma podľa systémového nastavenia, skratka `/`, podpora `forced-colors`.
- Opravené rozloženie lišty nástrojov v pätičke (odkazy nahlásiť/tlačiť/integrita boli stlačené do jedného riadka); cirkadiánne ciferníky sa na úzkych obrazovkách zmenšujú.
- CSP: `script-src` s hashom namiesto `'unsafe-inline'`.
- Aktualizovaná snímka obrazovky.

### 11. októbra 2026 (v1.3.1)
- Globálne vyhľadávanie a slovník teraz ignorujú diakritiku („meditatie“ nájde „meditație“).
- Prístupnosť: mobilná horná lišta ako <header>, opravené poradie nadpisov (axe: 0 porušení).
- Pridaná prísna CSP (žiadne sieťové pripojenia); verzia v aplikácii 1.3.1.

## Licencia

MIT — pozri súbor `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Všetky knižnice tretích strán zahrnuté v súbore si zachovávajú vlastné licencie.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Zhrnutie v angličtine

SEVA je jednosúborová encyklopédia pohody v 8 jazykoch: cirkadiánny rytmus, spánok, dýchanie, výživa, pohyb, regenerácia, držanie tela, všímavosť, stres, návyky, s kalkulačkami, denníkom, vedomostným kvízom s osvedčením o absolvovaní a slovníkom. Nie je to lekárska rada. Má možnosti pohodlia pri čítaní (veľkosť textu, čitateľné písmo, vysoký kontrast; iba počas relácie). Nič neukladá v prehliadači (denník, poznámky a postup sa exportujú/importujú ako JSON) a nevykonáva žiadne sieťové požiadavky.

## Audit

Audit: 2026-10-10 — overené: 0 chýb JS, 0 sieťových požiadaviek, 0 použití localStorage/sessionStorage/cookies; axe (WCAG 2.1 AA) spustený na všetkých sekciách, v nočnej téme, dennej téme a na mobile, bez závažných/kritických porušení po opravách kontrastu. Obsah o zdraví je informatívny a nebol lekársky overený; číslo linky Antisuicid TelVerde (0800 801 200) a jej harmonogram môže operátor zmeniť.
