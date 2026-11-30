# SEVA — Enciklopedia e Sasteripnaski

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versia:** 2.3.3 · **Palutni nevo-kerdipen:** 2026-11-22

**Statuso:** experimentalo (o gindura vash i sasteripen na si dikhli le specialistosa) · **Offline:** sa (bi khanci rjetako manglipena; o izvora si linkuri so putren pe klik)

Ćhiba e interfaćaki: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Jekh sa-o vodilo vash i sasteripen, ande jekh HTML-fajlo, bi konto thaj bi kharipen pala tute.

**Aplikacia dzivdi:** https://chiuta.github.io/SEVA/

![Fotografia e ekranosi](screenshot.en.png)

## So si

SEVA si jekh interaktivo enciklopedia (pe 8 ćhiba) vash o sovipen, o cirkadiano ritmo, o dijipen, o xaben, i miśkaripen, o aćhipen, o thaipen e trupesko, i gindosqi prezenca, o stresso, o diaro thaj o sikavipena, thaj praktikalo instrumentija. I aplikacia phenel ke na zumavel i doktoreski vaj psihologikano rodipen thaj ke del referencialo materialo thaj instrumentija vash korkoro dikhipen, na diagnoza vaj sastyaripen.

**Ćhiba:** sa e bare teksturi (sekciji, introdukcia, notiti, istoria: kolaj 43.000 karaktera), o glosaro thaj o banka e pućhipnasqi vash o quiz (226 stringuri) si pe 8 ćhiba; o ćhinde nava, o nava e ćhibengo thaj e citacie/nava e standardongo ačhen sar si. E prevodurja si automatike thaj na si dikhle katar nativo vorbitorja; **sa o gindura vash i sasteripen (dijipen, sovipen, xaben, miśkaripen, stresso, resursi vash e krizi, quiz, glosaro) trubul te dikhel le specialistosa**; i aplikacia na zumavel i doktoreski vaj psihologikano rodipen.

## Funkcie

O gindura si ramome ande numerime sekciji (meniu ando kolaj, ☰ ando mobilo):

- Orientaćia: Kher, Istoria thaj sjenca.
- Ritmurja e trupesko: Cirkadiano ritmo (interaktivo cifernikos ćidino ando SVG), Sovipen, Dijipen.
- O trup: Xaben thaj hidratacia, Miśkaripen thaj trenos, Aćhipen, Postura thaj ergonomia.
- O gindo: Gindosqi prezenca thaj meditacia, Stresso thaj regulacia, Diaro thaj sikavipena.
- Praktika e sako dive: Jekh ekvilibrime dive, O kit e sasteripnasko, Kalkulatorja thaj instrumentija, Provokaćie thaj skopurja.
- Resursi: Kana trubul ek zor, Quiz e džanipnasko (e certifikatosa kana ciklineja), Glosaro A–Z.
- Perspektiva: Panelo thaj modelurja.
- Lačhipen vash o genipen ando kolaj: bariipen e tekstosko (A−/A+, 100–150%), „Genible tekst“ (font bi serifi, bareder maškar) thaj baro „Kontrasto“; o baro kontrasto phabol korkoro te manglol les o sistemo (`prefers-contrast: more`). O setingurja si numa vash i sesia (khanci na ćhidol ando brauzeri).
- I sigi tema džal pala so manglol o sistemo (`prefers-color-scheme`); i shortcut `/` anel o fokuso ando globalo rodipen.
- Globalo rodipen, Tema Dive/Rat, indikatoro vash i „faza e diveski“, printipen e sekciako so si putardi, „Verifikin i integriteta e fajloski“ (SHA-256 e DOM-esko ando momento e ćhidipnasko), „Sosa si kerdo o fajlo“ thaj „Phen jekh greśka“ (link GitHub).
- „🔊 Śun i sekcia akana“ (ando kolaj): genel mari ando glaso i sekcia putardi, prekal i sinteza e vorbako e brauzereski (`speechSynthesis`, ćhib `ro-RO`; i kalitate zavisil katar e glasurja instalime ando sistemo; o buton garuvel pe te na del les o brauzeri); ačhel kana mek jekh data pesas thaj kana ruljol i sekcia. Khanci rjetako manglipena katar i aplikacia.
- O diaro, e personale notiti, o progreso e sikavipnasko pe intervalurja thaj o certifikato šaj ekspordin/importin sar fajluri JSON.

## Diaro e sovipnasko thaj e ritmosko (v2.0.0)

Ande §11 o diaro lel o ćaso e sovipnaske, o ćaso e ušćipnaske thaj i energia e diveski (1–5). Katar e zapisurja e ćasonca, SEVA kalkulil lokal o maškarutno baripen, i regularitate e sovipnaski, o ćhudipen vikendo maškar o aver kurko thaj (katar 6+ zapisurja) i energia pala maj lunge vaj maj ćhine rjatja, pala kova sikavel e sekciji e vodilosko so si pe lende. Kadala si deskriptive modelurja katar i tiri data, e aproksimativne limitenca: na diagnoza. O datanci ačhen numa ando memoria (sar sa o diaro) thaj ekspordin/importin sar `seva-jurnal.json`.

## Neve funkcie (v1.4.0, 14 oktombri 2026)

Ande kadi versia nane neve funkcie vash o siklipen: **o sikavipen pe intervalurja si dži akana** (§17 Quiz e džanipnasko, „Modo: Sikavipen pe intervalurja“, simplificime SM-2, e eksporto/importo e progresoski) thaj na ćhidilas duplo. I jekhto ćhidi si o kit tele.

### Transparenca thaj rezerva (fff-kit)

Jekh klik (vaj Enter) pe i versia so dikhlol (`v 1.4.0 · 2026-10-14`) putrel o ekrano „Transparenca“: e deklarime hostura e rjetako (0 exterme manglipena), e ćhavja e lokalone memoriako e baripnenca, e API-ja so si xasnime, o baripen thaj o SHA-256 e fajloski (e verifikatoreja vash jekh fajlo ćhindo tele) thaj i **rezerva** e datanengi e aplikaciaki ande jekh fajlo `.fff.json` (po cuno ćhindo le parolaja, AES-GCM 256 / PBKDF2; i parola na šaj te sas pale lini), importo e konfirmaciaja thaj čhinipen e datanengo e aplikaciako. O kit (`fff-kit`, moduli: core, label, bundle) si ćhido ando `index.html`, na kerel rjetako manglipena thaj na ruljarel e datanen so si; bi leste i aplikacia kerel buti sar sas. SEVA na xasnil `localStorage`, vaj i rezerva e kitosqi avela (kolaj) čuči; o progreso e quizosko ačhel eksportime prekal „Exportă progresul“ (Eksportin o progreso). E tekstura e kitosqe si pe 8 ćhiba (ro, en, fr, it, es, pt, hu, de); **e prevodurja fr/it/es/pt/hu/de si automatike thaj na si dikhle katar nativo vorbitorja**. I interfaća thaj o gindo e aplikaciako si ando 8 ćhiba (dikh i nota vash e ćhiba pašo kashta); e prevodurja e gindoske si automatike thaj na si dikhle katar nativo vorbitorja.

## Vodilo e xasnitoresko

1. Dža pe o meniu ando kolaj (☰ pe telefono) vaj prekal o globalo rodipen (⌕).
2. Ruljar i tema e „☾ Noapte“ (Rat) / „☀ Zi“ (Dive) butoneja.
3. Xasnin e interaktivne sekciji (o cirkadiano cifernikos, e eksercisurja vash o dijipen, e kalkulatorja, o test BOLT thaj aver) direkto pe i pagina.
4. Ande §11 Diaro thaj sikavipena: o diaro dživel numa ando memoria sar i pagina si putardi thaj našel kana ćhidol pale. Dab „💾 Exportă jurnalul (.json)“ (Eksportin o diaro (.json)) te ćhives les sar `seva-jurnal.json` thaj „📂 Importă“ (Importin) te ćhives les pale ando aver avipen (si vi „Distribuie fișierul“ (Pherav o fajlo)).
5. E notiti (`seva-notite.json`) thaj o progreso e sikavipnasko pe intervalurja (`seva-repetitie-spatiata.json`) ćhivde si vi prekal „💾 Exportă (.json)“ thaj „💾 Exportă progresul“, thaj ćhidine pale prekal „📂 Importă“ / „📂 Importă progresul“.
6. Ande §17 Quiz e džanipnasko, ramo o nav vash o certifikato thaj dab „Generează certificat“ (Kerav certifikato); o certifikato ćhidol tele sar `seva-certificat.json`.
7. „Printează secțiunea curentă“ (Printin i sekcia akanutni) printil i sekcia putardi.

## Privatipen thaj rjeta

- I aplikacia phenel putardes ke na xasnil localStorage, sessionStorage vaj cookies; ando kodo nane vokinde pe lende. O stato si numa ando memoria dži kana ćhidol pale, ćhoro e fajlurja so korkoro ekspordines.
- Na kerel rjetako manglipena (nane `fetch`, CDN vaj externe skriptura). Si ande late numa linkuri, putrde pe klik: mentalhealthforromania.org, findahelpline.com, antisuicid.ro, who.int, sleepfoundation.org, github.com (vash e greśke), trom.tf thaj chiuta.github.io.

## Maladipen lokal / offline

Ćhid tele `index.html` thaj putar les ando brauzeri; na trubul internetos (e externe linkuri putren pe numa kana kliknin).

## Izvora pe sekcie thaj data e dikhlipnaski (2.0.1, 2026-10-27)

- Sakoj sekcia e 20 agorisarel akana e blokosa **„Izvora thaj dikhlipen“** (8 ćhiba). E izvora si numa kodola so sas **verifikime ando internetos 2026-10-27**: OMS (Konstitucia e OMS; fakt-lista „Healthy diet“; e vodilo e OMS vash i fizikano aktivitate thaj o beśipen; „Doing What Matters in Times of Stress“), AASM/SRS (Watson et al., 2015, o baripen e sovipnasko e bare manušengo), o Nobel e bersheskoro 2017 (cirkadiano ritmo), Selye (1936, *Nature*), Kabat-Zinn (1982) thaj Lally et al. (2010, kerdipen e dikhlimaske). E izvora den **generalo kontekstos thaj na ćhiven sa e phenipena** e sekciako.
- E sekcie bi verifikime izvori (dijipen, aćhipen, postura, jekh ekvilibrime dive, o kit e sasteripnasko, kalkulatorja, provokaćie, quiz, glosaro) sikavel jekh putardo **„Izvora: te ćhivel pe“**; o panelo si markime sar kerdo katar i tiri korkori data. **Nisavi izvora na sas kerde.**
- **Data:** „Palutni nevo-kerdipen e lista e izvorengi: 2026-10-27“ datil **numa o ćhidipen kale listengo**. **Nane dikhlipen e gindoske katar specialisto**, thaj i aplikacia phenel kodova ando sako bloko.
- **Te verifikinel pe (markime ando aplikacia):** i sekcia Sovipen del „7–9 ćasi“, ali o izvor so si citime (Watson et al., 2015) rekomandil „7 ćasi vaj maj but“. E numera thaj e programi ande „Kana trubul ek zor“ na sas pale verifikime ande kadi nevo-kerdipen.
- O tekst e gindoske vash i sasteripen na ruljardilas. E izvora si linkuri putrde numa pe klik; i aplikacia sar sas ni kerel rjetako manglipena.

## Izvora kompletime vash shtar sekcie (2.1.0, 2026-10-27)

- **Dijipen:** NHS, „Breathing exercises for stress“ (nhs.uk; i pagina dikhli palutni data 12 jun 2026 pala i pagina). **Aćhipen:** NHS inform (Skotia), „Pain and injuries after exercise“ (i pagina nevo-kerdi palutni data 29 aprilo 2024). **Postura** thaj **Jekh ekvilibrime dive:** Bull F.C. et al. (2020), e vodilo e OMS 2020 vash i fizikano aktivitate thaj o beśipen, *Br J Sports Med* 54(24):1451–1462 (doi:10.1136/bjsports-2020-102955), thaj i pagina e American Academy of Ophthalmology „Eye Strain and Sleepy Eyes: How to Prevent Eye Discomfort“ (kerdi public 5 majo 2023; o koro 20-20-20). Sa sas putarde ando internetos 2026-10-27.
- Sakoj bloko phenel **so na ćhivel o izvor**, prevodime pe 8 ćhiba (fr/it/es/pt/de/hu: mašinako prevodo). Misala: o izvor vash o dijipen describil numa o lašo dijipen e pontosko (na e modelurja ando instrumento, o vagus nervo, CO2 vaj HRV); o izvor vash o aćhipen phenel ke o dukhaipen e muskulengo kerel pe dži 2–5 dives thaj sugerisarel te ažukares nesave dive, so **na konfirmil** o phenipen e sekciako „lašo miśkaripen zurarel maj but sar o kompleto aćhipen“ (markime „te verifikinel pe“); o izvor e OMS rekomandil te kamol o beśipen, ali phenel ke o dokazi na sas dosta te ćhivel pe limita, vaj e pauzi „sako 30–60 minutur“ si bi izvora.
- **Dži akana „Izvora: te ćhivel pe“:** o kit e sasteripnasko, e kalkulatorja, e provokaćie, o quiz, o glosaro (na arakhlas autoritativo izvor so te si pe lengo gindo). **Nane dikhlipen e gindoske katar specialisto** — dži akana „na kerdo“ ando sako bloko. O gindo e tekstosko vash i sasteripen na ruljardilas.
- Testurja: `tests/sources.test.mjs` (68 verifikaciji: numa URL-ja katar i verifikime lista, markipena prevodime ande 8 ćhiba, e aver sekcie dži akana markime).

## Istoria / Lista e ruljaripnengi

### 2.1.0 — 2026-10-27 (angluni: 2.0.1)

Izvora ćhidine vash o dijipen, o aćhipen, i postura thaj jekh ekvilibrime dive (NHS, NHS inform, WHO 2020, AAO) e putarde markipnenca e kuvertosko; pandž sekcie ačhen „te ćhivel pe“; o gindo bi ruljaripen.

### 2.0.1 — 2026-10-27 (angluni: 2.0.0)

Bloko „Izvora thaj dikhlipen“ ande sakoj sekcia (numa verifikime izvora; avereste „te ćhivel pe“); o gindo bi ruljaripen.

### 2.0.0 — 2026-10-26

- Diaro e sovipnasko thaj e ritmosko: o ćaso e sovipnaske, e ušćipnaske, i energia; lokale modelurja thaj linkuri ando vodilo; testurja ande `tests/sleep.test.mjs`.

### 1.6.9 — 2026-10-23

- Skopurja e tućipnaske maj nisave sar 44 px pe e aparatura e tućipnaski (`pointer:coarse`); o desktop si sar sas.

### 1.6.7 — 2026-10-22

fff-kit 1.1.4: skopurja e tućipnaske thaj minimalo baripen e tekstosko; skopurja e tućipnaske thaj baripen e tekstosko ćhindine.

### 1.6.6 — 2026-10-22
- Dostupnost: o kotor vash o rodipen sikavel akana jekh putardo kruguli e fokusosko (kontrasto maj nisave sar 3:1) ande tema e ratjako thaj ande tema e diveski.

### 1.6.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 iteraciji, aparipen pala clickjacking

### 1.6.4 — 2026-10-22
- Dostupnost: tamam jekh H1 ande pagina (o ćhim e kherosko si akana elemento e dujto nivelosko phendo sar nivelo jekh; o dikhipen na ruljardilas).
- Mobilo: sa o tekst bareder dži ko 12 px minimum; e linkuri e ćoxakere thaj e linkuri e izvorengere si pe maj bari zona vash klik.

### 1.6.3 — 2026-10-22
- Ćhindo prevodo: o describipen (thaj o nav) ando panelo e transparencaki džan akana pala i ćhib e interfaćaki.

### 1.6.2 — 2026-10-22
- Ćhinde prevodurja: o titlo e paginako thaj e meta-tagurja džan pala i ćhib e interfaćaki; e placeholderurja thaj e etiketi e tekst-kotorengere si prevodime; jekh izolime romanikano lav ćhido avri.

### 2026-10-19 (v1.6.1)
- Sa e bare teksturi, o glosaro thaj e banka e quizosqi si prevodime ande en, fr, it, es, pt, de, hu (683 neve rjendurja e lavengo); i linija „e bare teksturi ačhen ando romanikano“ sas ćhido avri. O gindo vash i sasteripen trubul te dikhel le specialistosa.

### 19 oktombri 2026 (v1.5.0)
- I adresa `#sec=<id>[&from=<slug>]` putrel direkto jekh sekcia so si (jekh id na džanlo na dikhlol). O gindo na ruljardilas.

### 14 oktombri 2026 (v1.4.0)
- fff-kit: o ekrano „Transparenca“ thaj jekhto rezerva. O gindo thaj o sikavipen pe intervalurja na ruljardile.

### 12 oktombri 2026 (v1.3.4)
- 1.3.4 — 2026-10-12: i versia thaj i data e palutne nevo-kerdipnaski sikavel pe ando aplikacia

### 11 oktombri 2026 (v1.3.3)
- Nevi funkcia: „Śun i sekcia akana“ (genipen ando glaso, probime e simulime sintezosa: start, stop, ruljaripen e sekciako, agor).
- Maj bare skopurja e tućipnaske vash e linkuri thaj e butonurja ando telalo e kolaj.

### 11 oktombri 2026 (v1.3.2)
- Lačhipen vash o genipen (baripen e tekstosko, genibli tekst, baro kontrasto), sigi tema pala o sistemo, i shortcut `/`, suporto vash `forced-colors`.
- Ćhindo o layout e telalo instrumentosko (e linkuri vash e greśka/printipen/integritate sas ćhide ando jekh rjendo); e cirkadiane cifernikurja ćhinen pe pe e tuće ekrani.
- CSP: `script-src` e hashosa ando than e `'unsafe-inline'`.
- Nevo screenshot.

### 11 oktombri 2026 (v1.3.1)
- O globalo rodipen thaj o glosaro akana na dikhen e diakritike („meditatie“ arakhel „meditație“).
- Dostupnost: mobilo upri bara sar <header>, o rjendo e ćhimengo ćhindo (axe: 0 violaciji).
- Ćhido jekh zuralo CSP (bi rjetake konekciji); versia ando aplikacia 1.3.1.

## Licenca

MIT — dikh o fajlo `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Sa e bibliotekurja e trito so si ande o fajlo ačhaven pengi licenca.

## Autoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf

## Rezumato ando anglikano

SEVA si jekh enciklopedia e sasteripnaski ande jekh fajlo, pe 8 ćhiba: cirkadiano ritmo, sovipen, dijipen, xaben, miśkaripen, aćhipen, postura, gindosqi prezenca, stresso, dikhlimata, kalkulatorjenca, diaroja, quizosa e džanipnasko e certifikatosa kana ciklineja thaj glosaroja. Na si doktoreski sfat. Si les optsii vash o lačhipen e genipnasko (baripen e tekstosko, genibli font, baro kontrasto; numa vash i sesia). Khanci na ćhidol ando brauzeri (o diaro, e notiti thaj o progreso ekspordin/importin sar JSON) thaj na kerel rjetako manglipena.

## Audito

Audito: 2026-10-10 — verifikime: 0 greśke JS, 0 rjetake manglipena, 0 xasnipena e localStorage/sessionStorage/cookies; axe (WCAG 2.1 AA) kerdo pe sa e sekcie, ande tema e ratjako, ande tema e diveski thaj pe mobilo, bi zurale/kritike violaciji palal e kontrasto ćhinde. O gindo vash i sasteripen si informativo thaj na sas medicinikano validime; o numero e linijako Antisuicid TelVerde (0800 801 200) thaj o programo la šaj ruljarel o operatoro.
