# SEVA — La Enciklopedio de Bonfarto

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.3.3 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** eksperimenta (sanaj enhavoj ne reviziitaj de fakulo) · **Senrete:** plene (neniuj retaj petoj; fontoj estas ligiloj malfermataj per klako)

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Kompleta gvidilo pri bonfarto, en unu HTML-dosiero, sen konto kaj sen spurado.

**Viva apliko:** https://chiuta.github.io/SEVA/

![Ekrankopio](screenshot.en.png)

## Kio ĝi estas

SEVA estas interaga enciklopedio (en 8 lingvoj) pri dormo, cirkada ritmo, spirado, nutrado, movado, restariĝo, korpostato, atentemo, streso, taglibro kaj kutimoj, kun praktikaj iloj. La apliko deklaras, ke ĝi ne anstataŭas medicinan aŭ psikologian prizorgon kaj ke ĝi proponas referencan materialon kaj ilojn por mem-observado, ne diagnozon aŭ traktadon.

**Lingvoj:** ĉiuj longaj tekstoj (sekcioj, enkonduko, notoj, historio: ĉirkaŭ 43 000 signoj), la glosaro kaj la demandaro de la kvizo (226 ĉenoj) disponeblas en la 8 lingvoj; propraj nomoj, nomoj de lingvoj kaj citaĵoj/nomoj de normoj restas senŝanĝaj. La tradukoj estas aŭtomataj kaj ne kontrolitaj de denaskaj parolantoj; **la tuta sana enhavo (spirado, dormo, nutrado, movado, streso, rimedoj en krizo, kvizo, glosaro) bezonas revizion de fakulo**; la apliko ne anstataŭas medicinan aŭ psikologian prizorgon.

## Funkcioj

La enhavo estas organizita en numeritaj sekcioj (flanka menuo, ☰ en poŝtelefono):

- Orientiĝo: Hejmo, Historio kaj scienco.
- Korpaj ritmoj: Cirkada ritmo (interaga horloĝo desegnita en SVG), Dormo, Spirado.
- La korpo: Nutrado kaj hidratiĝo, Movado kaj trejnado, Restariĝo, Korpostato kaj ergonomio.
- La menso: Atentemo kaj meditado, Streso kaj reguligo, Taglibro kaj kutimoj.
- Ĉiutaga praktiko: Ekvilibra tago, La bonfarta ilaro, Kalkuliloj kaj iloj, Defioj kaj celoj.
- Rimedoj: Kiam vi bezonas helpon, Kvizo pri scioj (kun atestilo pri plenumo), Glosaro A–Z.
- Perspektivo: Panelo kaj ŝablonoj.
- Legokomforto en la flanka kolumno: teksta grandeco (A−/A+, 100–150%), „Legebla teksto" (senserifa tiparo kun pligrandigitaj interspacoj) kaj alta „Kontrasto"; alta kontrasto aktiviĝas aŭtomate, se la sistemo tion petas (`prefers-contrast: more`). La agordoj ekzistas nur dum la seanco (nenio estas konservata en la retumilo).
- La komenca etoso sekvas la preferon de la sistemo (`prefers-color-scheme`); la ŝparvojo `/` movas la fokuson al la ĝenerala serĉo.
- Ĝenerala serĉo, Taga/Nokta etoso, indikilo de „la tagoparto", presado de la nuna sekcio, „Kontroli la integrecon de la dosiero" (SHA-256 de la DOM dum la ŝargo), „El kio konsistas la dosiero" kaj „Raporti eraron" (ligilo al GitHub).
- „🔊 Aŭskulti la nunan sekcion" (flanka kolumno): voĉlegas la malfermitan sekcion per la parolsintezo de la retumilo (`speechSynthesis`, lingvo `ro-RO`; la kvalito dependas de la voĉoj instalitaj en la sistemo; la butono estas kaŝita, se la retumilo ne provizas ĝin); ĝi haltas per dua premo aŭ kiam la sekcio ŝanĝiĝas. Neniuj retaj petoj de la apliko.
- La taglibro, la personaj notoj, la progreso de la spaca ripetado kaj la atestilo povas esti eksportitaj/importitaj kiel JSON-dosieroj.

## Taglibro pri dormo kaj ritmo (v2.0.0)

En §11 la taglibro ricevas enlitiĝan horon, vekiĝan horon kaj tagan energion (1–5). El la enskriboj kun horoj SEVA loke kalkulas la averaĝan daŭron, la regulecon de enlitiĝo, la diferencon inter semajnfino kaj la ceteraj tagoj kaj (kun 6+ enskriboj) la energion post pli longaj kontraŭ pli mallongaj noktoj, poste montras al la respondaj sekcioj de la gvidilo. Temas pri priskribaj ŝablonoj el viaj propraj datumoj kun proksimumaj sojloj: ne diagnozo. La datumoj restas nur en la memoro (kiel la tuta taglibro) kaj estas eksportataj/importataj kiel `seva-jurnal.json`.

## Novaj funkcioj (v1.4.0, 14 oktobro 2026)

Neniuj novaj lernofunkcioj en ĉi tiu versio: **spaca ripetado jam ekzistas** (§17 Kvizo pri scioj, „Reĝimo: Spaca ripetado", simpligita SM-2, kun eksporto/importo de progreso) kaj ne estis duobligita. La sola aldono estas la suba ilaro.

### Travidebleco kaj sekurkopio (fff-kit)

Klako (aŭ Enter) sur la montrata versio (`v 1.4.0 · 2026-10-14`) malfermas la fenestron „Travidebleco": la deklaritaj retaj gastigantoj (0 eksteraj petoj), la ŝlosiloj de la loka konservejo kun grandecoj, la uzataj API-oj, la grandeco kaj SHA-256 de la dosiero (kun kontrolilo por elŝutita dosiero) kaj la **sekurkopio** de la datumoj de la apliko en `.fff.json`-dosieron (laŭvole ĉifritan per pasvorto, AES-GCM 256 / PBKDF2; la pasvorto ne povas esti rekuperita), importo kun konfirmo kaj forigo de la datumoj de la apliko. La ilaro (`fff-kit`, moduloj: core, label, bundle) estas algluita en `index.html`, ne faras retajn petojn kaj ne ŝanĝas ekzistantajn datumojn; sen ĝi la apliko funkcias same. SEVA ne uzas `localStorage`, tial la sekurkopio de la ilaro estos (preskaŭ) malplena; la progreso de la kvizo restas eksportebla per „Exportă progresul" (Eksporti la progreson). La tekstoj de la ilaro estas en 8 lingvoj (ro, en, fr, it, es, pt, hu, de); **la tradukoj fr/it/es/pt/hu/de estas aŭtomataj kaj ne kontrolitaj de denaskaj parolantoj**. Ankaŭ la propra interfaco kaj enhavo de la apliko disponeblas en la 8 lingvoj (vidu la lingvan noton proksime de la komenco); la tradukoj de la enhavo estas aŭtomataj kaj ne kontrolitaj de denaskaj parolantoj.

## Uzogvidilo

1. Navigu per la flanka menuo (☰ en telefono) aŭ per la ĝenerala serĉo (⌕).
2. Ŝanĝu la etoson per „☾ Noapte" (Nokto) / „☀ Zi" (Tago).
3. Uzu la interagajn sekciojn (la cirkada horloĝo, la spiradaj ekzercoj, la kalkuliloj, la testo BOLT ktp.) rekte en la paĝo.
4. En §11 Taglibro kaj kutimoj: la taglibro vivas nur en la memoro dum la paĝo estas malfermita kaj malaperas post reŝargo. Premu „💾 Exportă jurnalul (.json)" (Eksporti la taglibron (.json)) por konservi ĝin kiel `seva-jurnal.json` kaj „📂 Importă" (Importi) por reŝargi ĝin en estonta vizito (ekzistas ankaŭ „Distribuie fișierul" (Kunhavigi la dosieron)).
5. La notoj (`seva-notite.json`) kaj la progreso de la spaca ripetado (`seva-repetitie-spatiata.json`) estas konservataj ankaŭ per „💾 Exportă (.json)" kaj „💾 Exportă progresul", kaj reŝargataj per „📂 Importă" / „📂 Importă progresul".
6. En §17 Kvizo pri scioj, skribu la nomon por la atestilo kaj premu „Generează certificat" (Generi atestilon); la atestilo elŝutiĝas kiel `seva-certificat.json`.
7. „Printează secțiunea curentă" (Presi la nunan sekcion) presas la malfermitan sekcion.

## Privateco kaj reto

- La apliko eksplicite deklaras, ke ĝi ne uzas localStorage, sessionStorage nek kuketojn; en la kodo ne ekzistas vokoj al ili. La stato ekzistas nur en la memoro ĝis reŝargo, krom la dosieroj, kiujn vi mem eksportas.
- Ĝi faras neniujn retajn petojn (neniu `fetch`, CDN aŭ eksteraj skriptoj). Ĝi enhavas nur ligilojn, malfermatajn per klako: mentalhealthforromania.org, findahelpline.com, antisuicid.ro, who.int, sleepfoundation.org, github.com (raportado de eraroj), trom.tf kaj chiuta.github.io.

## Loka uzado / senrete

Elŝutu `index.html` kaj malfermu ĝin en retumilo; ĝi ne bezonas interreton (eksteraj ligiloj malfermiĝas nur per klako).

## Fontoj laŭ sekcio kaj dato de revizio (2.0.1, 2026-10-27)

- Ĉiu el la 20 sekcioj nun finiĝas per bloko **„Fontoj kaj revizio"** (8 lingvoj). La fontoj estas nur tiuj **kontrolitaj en la reto la 2026-10-27**: OMS (Konstitucio de OMS; informfolio „Healthy diet"; gvidlinioj de OMS pri fizika aktiveco kaj sidema konduto; „Doing What Matters in Times of Stress"), AASM/SRS (Watson et al., 2015, daŭro de dormo de plenkreskuloj), la Nobel-premio 2017 (cirkada ritmo), Selye (1936, *Nature*), Kabat-Zinn (1982) kaj Lally et al. (2010, formiĝo de kutimoj). La fontoj donas **ĝeneralan kuntekston kaj ne kovras ĉiun aserton** de la sekcio.
- Sekcioj sen kontrolita fonto (spirado, restariĝo, korpostato, ekvilibra tago, la bonfarta ilaro, kalkuliloj, defioj, kvizo, glosaro) montras eksplicitan **„Fontoj: kompletigotaj"**; la panelo estas markita kiel derivita el viaj propraj datumoj. **Neniu fonto estis inventita.**
- **Dato:** „Lasta ĝisdatigo de la fontolisto: 2026-10-27" datas **nur la aldonon de ĉi tiuj listoj**. **Ne ekzistas revizio de la enhavo far fakulo**, kaj la apliko diras tion en ĉiu bloko.
- **Kontrolotaj (markitaj en la apliko):** la sekcio Dormo donas „7–9 horoj", sed la citita fonto (Watson et al., 2015) rekomendas „7 horoj aŭ pli". La nombroj kaj horaroj en „Kiam vi bezonas helpon" ne estis rekontrolitaj en ĉi tiu ĝisdatigo.
- La teksto de la sana enhavo ne estis modifita. La fontoj estas ligiloj malfermataj nur per klako; la apliko ankoraŭ faras neniujn retajn petojn.

## Fontoj kompletigitaj por kvar sekcioj (2.1.0, 2026-10-27)

- **Spirado:** NHS, „Breathing exercises for stress" (nhs.uk; paĝo laste reviziita la 12-an de junio 2026 laŭ la paĝo). **Restariĝo:** NHS inform (Skotlando), „Pain and injuries after exercise" (paĝo laste ĝisdatigita la 29-an de aprilo 2024). **Korpostato** kaj **Ekvilibra tago:** Bull F.C. et al. (2020), gvidlinioj de OMS 2020 pri fizika aktiveco kaj sidema konduto, *Br J Sports Med* 54(24):1451–1462 (doi:10.1136/bjsports-2020-102955), kaj la paĝo de la Usona Akademio pri Oftalmologio „Eye Strain and Sleepy Eyes: How to Prevent Eye Discomfort" (publikigita la 5-an de majo 2023; la regulo 20-20-20). Ĉiuj estis malfermitaj en la reto la 2026-10-27.
- Ĉiu bloko deklaras **kion la fonto ne kovras**, tradukite en 8 lingvojn (fr/it/es/pt/de/hu: maŝintradukado). Ekzemploj: la fonto pri spirado nur priskribas malrapidan ventran spiradon (ne la ŝablonojn en la ilo, la vagan nervon, CO2 aŭ HRV); la fonto pri restariĝo diras, ke dolorado kutime ĉesas post 2–5 tagoj kaj sugestas atendi kelkajn tagojn, kio **ne konfirmas** la aserton de la sekcio „malpeza movado helpas pli ol plena ripozo" (markita „kontrolota"); la fonto de OMS rekomendas redukti sidan tempon, sed diras, ke la pruvoj ne sufiĉis por fiksi sojlon, tial la paŭzoj „ĉiujn 30–60 minutojn" ne havas fonton.
- **Ankoraŭ „Fontoj: kompletigotaj":** bonfarta ilaro, kalkuliloj, defioj, kvizo, glosaro (neniu aŭtoritata fonto trovita, kiu kongruas kun ilia enhavo). **Neniu revizio de la enhavo far fakulo** — ankoraŭ „ne farita" en ĉiu bloko. La enhavo de la sana teksto ne estis modifita.
- Testoj: `tests/sources.test.mjs` (68 kontroloj: nur URL-oj el la kontrolita listo, markoj tradukitaj en 8 lingvoj, ceteraj sekcioj ankoraŭ markitaj).

## Historio / Ŝanĝprotokolo

### 2.1.0 — 2026-10-27 (antaŭa: 2.0.1)

Fontoj aldonitaj por spirado, restariĝo, korpostato kaj ekvilibra tago (NHS, NHS inform, OMS 2020, AAO) kun eksplicitaj markoj de kovrado; kvin sekcioj restas „kompletigotaj"; enhavo senŝanĝa.

### 2.0.1 — 2026-10-27 (antaŭa: 2.0.0)

Bloko „Fontoj kaj revizio" en ĉiu sekcio (nur kontrolitaj fontoj; alie „kompletigota"); enhavo senŝanĝa.

### 2.0.0 — 2026-10-26

- Taglibro pri dormo kaj ritmo: enlitiĝo, vekiĝo, energio; lokaj ŝablonoj kaj ligiloj al la gvidilo; testoj en `tests/sleep.test.mjs`.

### 1.6.9 — 2026-10-23

- Tuŝceloj de almenaŭ 44 px en tuŝaj aparatoj (`pointer:coarse`); labortablo senŝanĝa.

### 1.6.7 — 2026-10-22

fff-kit 1.1.4: tuŝceloj kaj minimuma teksta grandeco; tuŝceloj kaj teksta grandeco korektitaj.

### 1.6.6 — 2026-10-22
- Alirebleco: la serĉokampo nun montras klaran fokusan ringon (kontrasto de almenaŭ 3:1) en la noktaj kaj tagaj etosoj.

### 1.6.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iteracioj, protekto kontraŭ clickjacking

### 1.6.4 — 2026-10-22
- Alirebleco: ĝuste unu H1 en la paĝo (la hejma titolo nun estas elemento de nivelo 2 anoncata kiel nivelo 1; la aspekto ne ŝanĝiĝas).
- Poŝtelefono: ĉiu teksto altigita al almenaŭ 12 px; piedaj ligiloj kaj fontoligiloj havas pli grandan tuŝareon.

### 1.6.3 — 2026-10-22
- Korekto de traduko: la priskribo (kaj nomo) en la travidebla panelo nun sekvas la lingvon de la interfaco.

### 1.6.2 — 2026-10-22
- Korektoj de tradukoj: la titolo de la paĝo kaj la metaetikedoj sekvas la lingvon de la interfaco; lokokupiloj kaj etikedoj de tekstareoj estas tradukitaj; izolita rumana vorto forigita.

### 2026-10-19 (v1.6.1)
- Ĉiuj longaj tekstoj, la glosaro kaj la demandaro de la kvizo estas tradukitaj en en, fr, it, es, pt, de, hu (683 novaj vortarlinioj); la linio „la longaj tekstoj restas en la rumana" estis forigita. La sana enhavo bezonas revizion de fakulo.

### 19 oktobro 2026 (v1.5.0)
- La adreso `#sec=<id>[&from=<slug>]` rekte malfermas ekzistantan sekcion (nekonata id estas ignorata). La enhavo ne ŝanĝiĝis.

### 14 oktobro 2026 (v1.4.0)
- fff-kit: la fenestro „Travidebleco" kaj unuigita sekurkopio. La enhavo kaj la spaca ripetado ne ŝanĝiĝis.

### 12 oktobro 2026 (v1.3.4)
- 1.3.4 — 2026-10-12: la versio kaj la dato de la lasta ĝisdatigo estas montrataj en la apliko

### 11 oktobro 2026 (v1.3.3)
- Nova funkcio: „Aŭskulti la nunan sekcion" (voĉlegado, testita per simulita sintezo: starto, halto, sekcioŝanĝo, fino).
- Pli grandaj tuŝceloj por la ligiloj kaj butonoj en la piedo de la flanka kolumno.

### 11 oktobro 2026 (v1.3.2)
- Legokomforto (teksta grandeco, legebla teksto, alta kontrasto), komenca etoso sekvanta la preferon de la sistemo, la ŝparvojo `/`, subteno de `forced-colors`.
- Korektita la aranĝo de la pieda ilobreto (la ligiloj por raporti/presi/integreco estis kunpremitaj en unu vicon); la cirkadaj horloĝoj ŝrumpas en mallarĝaj ekranoj.
- CSP: `script-src` kun haketo anstataŭ `'unsafe-inline'`.
- Ĝisdatigita ekrankopio.

### 11 oktobro 2026 (v1.3.1)
- La ĝenerala serĉo kaj la glosaro nun ignoras diakritaĵojn („meditatie" trovas „meditație").
- Alirebleco: poŝtelefona supra breto kiel <header>, korektita ordo de titoloj (axe: 0 malobservoj).
- Aldonita strikta CSP (neniuj retaj konektoj); versio 1.3.1 en la apliko.

## Licenco

MIT — vidu la dosieron `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Ĉiuj triaj bibliotekoj inkluzivitaj en la dosiero konservas siajn proprajn licencojn.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf

## Resumo en la angla

SEVA estas unudosiera 8-lingva enciklopedio de bonfarto: cirkada ritmo, dormo, spirado, nutrado, movado, restariĝo, korpostato, atentemo, streso, kutimoj, kun kalkuliloj, taglibro, kvizo pri scioj kun atestilo pri plenumo kaj glosaro. Ĝi ne estas medicina konsilo. Ĝi havas opciojn de legokomforto (teksta grandeco, legebla tiparo, alta kontrasto; nur por la seanco). Ĝi konservas nenion en la retumilo (taglibro, notoj kaj progreso estas eksportataj/importataj kiel JSON) kaj faras neniujn retajn petojn.

## Revizio

Revizio: 2026-10-10 — kontrolite: 0 JS-eraroj, 0 retaj petoj, 0 uzoj de localStorage/sessionStorage/kuketoj; axe (WCAG 2.1 AA) ruliĝis sur ĉiuj sekcioj, en la nokta etoso, la taga etoso kaj en poŝtelefono, sen gravaj/kritikaj malobservoj post la korektoj de kontrasto. La sana enhavo estas informa kaj ne estis medicine validigita; la numero de la linio Antisuicid TelVerde (0800 801 200) kaj ĝia horaro povas esti ŝanĝitaj de la operatoro.
