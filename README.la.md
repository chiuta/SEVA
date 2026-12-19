# SEVA — Encyclopaedia Salubritatis et Bene Vivendi

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.3.3 · **Ultimum renovatum:** 2026-11-22

**Status:** experimentalis (materia ad valetudinem pertinens a perito non recognita) · **Sine rete:** plene (nullae petitiones ad rete; fontes sunt nexus qui pulsu aperiuntur)

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Perfectum bene vivendi manuale, in uno HTML file, sine ratione et sine vestigiis.

**Applicatio viva:** https://chiuta.github.io/SEVA/

![Imago tegumenti](screenshot.en.png)

## Quid sit

SEVA est encyclopaedia interactiva (octo linguis) de somno, rhythmo circadiano, respiratione, nutritione, motu, recuperatione, habitu corporis, attentione mentis, tensione animi, diario et consuetudinibus, cum instrumentis practicis. Applicatio declarat se curam medicam aut psychologicam non substituere et materiam referentiae et instrumenta sui observandi praebere, non diagnosim neque curationem.

**Linguae:** omnes textus longi (sectiones, introductio, notae, historia: circiter 43 000 signa), glossarium et copia quaestionum quiz (226 catenae) octo linguis praesto sunt; nomina propria, nomina linguarum et citationes/nomina normarum immutata manent. Translationes automaticae sunt nec a loquentibus nativis comprobatae; **omnis materia ad valetudinem pertinens (respiratio, somnus, nutritio, motus, tensio animi, subsidia in discrimine, quiz, glossarium) recognitione periti eget**; applicatio curam medicam aut psychologicam non substituit.

## Facultates

Materia in sectiones numeratas ordinatur (menu laterale, ☰ in telephono mobili):

- Orientatio: Domus, Historia et scientia.
- Rhythmi corporis: Rhythmus circadianus (horologium interactivum in SVG delineatum), Somnus, Respiratio.
- Corpus: Nutritio et hydratio, Motus et exercitatio, Recuperatio, Habitus corporis et ergonomia.
- Mens: Attentio mentis et meditatio, Tensio animi et moderatio, Diarium et consuetudines.
- Usus cotidianus: Dies aequilibratus, Instrumentarium salubritatis, Calculatores et instrumenta, Provocationes et proposita.
- Subsidia: Cum auxilio eges, Quiz scientiae (cum testimonio perfectionis), Glossarium A–Z.
- Prospectus: Tabula et exempla.
- Commoditas legendi in columna laterali: magnitudo textus (A−/A+, 100–150%), „Textus legibilis" (littera sine serifis cum spatiis auctis) et „Contrastus" altus; contrastus altus sponte activatur, si systema id postulat (`prefers-contrast: more`). Optiones tantum per sessionem exstant (nihil in navigatro servatur).
- Thema initiale praelationem systematis sequitur (`prefers-color-scheme`); compendium `/` focum ad quaesitionem universalem movet.
- Quaesitio universalis, thema Diei/Noctis, index „partis diei", impressio sectionis praesentis, „Integritatem fasciculi verificare" (SHA-256 ipsius DOM tempore oneris), „Ex quibus constet fasciculus" et „Errorem nuntiare" (nexus ad GitHub).
- „🔊 Sectionem praesentem audire" (columna lateralis): sectionem apertam alta voce legit per synthesim vocis navigatri (`speechSynthesis`, lingua `ro-RO`; qualitas a vocibus in systemate institutis pendet; bottonus celatur, si navigatrum eum non praebet); secundo pulsu aut sectione mutata desinit. Nullae petitiones applicationis ad rete.
- Diarium, notae personales, progressus repetitionis intervallatae et testimonium exportari/importari possunt ut fasciculi JSON.

## Diarium somni et rhythmi (v2.0.0)

In §11 diarium accipit horam cubitus, horam expergiscendi et vim diurnam (1–5). Ex inscriptionibus cum horis SEVA localiter computat durationem mediam, constantiam horae cubitus, differentiam inter finem hebdomadis et reliquos dies et (cum 6+ inscriptionibus) vim post noctes longiores comparatam cum brevioribus, deinde ad sectiones congruentes manualis dirigit. Haec sunt exempla descriptiva ex tuis ipsius datis cum limitibus approximatis: non diagnosis. Data in memoria sola manent (sicut totum diarium) et exportantur/importantur ut `seva-jurnal.json`.

## Facultates novae (v1.4.0, 14 Octobris 2026)

Nullae facultates discendi novae in hac versione: **repetitio intervallata iam exstat** (§17 Quiz scientiae, „Modus: Repetitio intervallata", SM-2 simplificatum, cum exportatione/importatione progressus) nec duplicata est. Sola additio est instrumentarium infra descriptum.

### Perspicuitas et copia subsidiaria (fff-kit)

Pulsus (aut Enter) in versione ostensa (`v 1.4.0 · 2026-10-14`) fenestram „Perspicuitas" aperit: hospites retis declarati (0 petitiones externae), claves repositorii localis cum magnitudinibus, API adhibitae, magnitudo et SHA-256 fasciculi (cum verificatore pro fasciculo deposito) et **copia subsidiaria** datorum applicationis in fasciculum `.fff.json` (optione cum tessera cryptata, AES-GCM 256 / PBKDF2; tessera recuperari non potest), importatio cum confirmatione et deletio datorum applicationis. Instrumentarium (`fff-kit`, moduli: core, label, bundle) in `index.html` insertum est, nullas petitiones ad rete facit nec data exstantia mutat; sine eo applicatio eodem modo operatur. SEVA `localStorage` non adhibet, itaque copia subsidiaria instrumentarii (fere) vacua erit; progressus quiz per „Exportă progresul" (Progressum exportare) exportabilis manet. Textus instrumentarii octo linguis sunt (ro, en, fr, it, es, pt, hu, de); **translationes fr/it/es/pt/hu/de automaticae sunt nec a loquentibus nativis comprobatae**. Etiam interfacies et materia propria applicationis octo linguis praesto sunt (vide notam de linguis prope initium); translationes materiae automaticae sunt nec a loquentibus nativis comprobatae.

## Manuale usus

1. Navigare per menu laterale (☰ in telephono) aut per quaesitionem universalem (⌕).
2. Thema muta per „☾ Noapte" (Nox) / „☀ Zi" (Dies).
3. Sectionibus interactivis (horologium circadianum, exercitationes respirationis, calculatores, probatio BOLT etc.) directe in pagina utere.
4. In §11 Diarium et consuetudines: diarium in memoria sola vivit, dum pagina aperta est, et recarcatione evanescit. Preme „💾 Exportă jurnalul (.json)" (Diarium exportare (.json)), ut id ut `seva-jurnal.json` serves, et „📂 Importă" (Importare), ut id in visitatione futura recarces (exstat etiam „Distribuie fișierul" (Fasciculum communicare)).
5. Notae (`seva-notite.json`) et progressus repetitionis intervallatae (`seva-repetitie-spatiata.json`) etiam per „💾 Exportă (.json)" et „💾 Exportă progresul" servantur, et per „📂 Importă" / „📂 Importă progresul" recarcantur.
6. In §17 Quiz scientiae, nomen pro testimonio imple et preme „Generează certificat" (Testimonium generare); testimonium ut `seva-certificat.json` deponitur.
7. „Printează secțiunea curentă" (Sectionem praesentem imprimere) sectionem apertam imprimit.

## Secretum et rete

- Applicatio expresse declarat se localStorage, sessionStorage neque crustula non adhibere; in codice nullae vocationes ad ea sunt. Status in memoria sola exstat usque ad recarcationem, praeter fasciculos quos ipse exportas.
- Nullas petitiones ad rete facit (nullum `fetch`, CDN aut scripta externa). Nexus tantum continet, pulsu apertos: mentalhealthforromania.org, findahelpline.com, antisuicid.ro, who.int, sleepfoundation.org, github.com (nuntiatio errorum), trom.tf et chiuta.github.io.

## Usus localis / sine rete

`index.html` depone et in navigatro aperi; interrete non eget (nexus externi tantum pulsu aperiuntur).

## Fontes per sectiones et dies recognitionis (2.0.1, 2026-10-27)

- Quaeque ex 20 sectionibus nunc clauditur sectione **„Fontes et recognitio"** (octo linguae). Fontes sunt tantum illi **in rete verificati die 2026-10-27**: OMS (Constitutio OMS; pagina informationis „Healthy diet"; normae OMS de activitate physica et conversatione sedentaria; „Doing What Matters in Times of Stress"), AASM/SRS (Watson et al., 2015, duratio somni adultorum), Praemium Nobel 2017 (rhythmus circadianus), Selye (1936, *Nature*), Kabat-Zinn (1982) et Lally et al. (2010, formatio consuetudinum). Fontes **contextum generalem praebent nec omnes adfirmationes** sectionis complectuntur.
- Sectiones sine fonte verificato (respiratio, recuperatio, habitus corporis, dies aequilibratus, instrumentarium salubritatis, calculatores, provocationes, quiz, glossarium) ostendunt expressum **„Fontes: complendi"**; tabula notatur ut ex tuis ipsius datis derivata. **Nulli fontes inventi sunt.**
- **Dies:** „Ultimum renovatum indicis fontium: 2026-10-27" **solam additionem horum indicum** notat. **Nulla est recognitio materiae a perito**, et applicatio hoc in quoque cuneo dicit.
- **Verificanda (in applicatione notata):** sectio Somnus „7–9 horas" dat, sed fons citatus (Watson et al., 2015) „7 horas aut plus" commendat. Numeri et horaria in „Cum auxilio eges" in hac renovatione non iterum inspecti sunt.
- Textus materiae ad valetudinem pertinentis mutatus non est. Fontes sunt nexus pulsu tantum aperti; applicatio adhuc nullas petitiones ad rete facit.

## Fontes pro quattuor sectionibus completi (2.1.0, 2026-10-27)

- **Respiratio:** NHS, „Breathing exercises for stress" (nhs.uk; pagina ultimum recognita die 12 Iunii 2026 secundum paginam). **Recuperatio:** NHS inform (Scotia), „Pain and injuries after exercise" (pagina ultimum renovata die 29 Aprilis 2024). **Habitus corporis** et **Dies aequilibratus:** Bull F.C. et al. (2020), normae OMS 2020 de activitate physica et conversatione sedentaria, *Br J Sports Med* 54(24):1451–1462 (doi:10.1136/bjsports-2020-102955), et pagina Academiae Americanae Ophthalmologiae „Eye Strain and Sleepy Eyes: How to Prevent Eye Discomfort" (edita die 5 Maii 2023; regula 20-20-20). Omnes in rete aperti sunt die 2026-10-27.
- Quisque cuneus declarat **quid fons non complectatur**, in octo linguas translatum (fr/it/es/pt/de/hu: translatio machinalis). Exempla: fons de respiratione solum respirationem lentam ventris describit (non exempla in instrumento, nervum vagum, CO2 aut HRV); fons de recuperatione dicit dolorem musculorum plerumque intra 2–5 dies cessare et suadet paucos dies exspectare, quod adfirmationem sectionis „motus levis plus iuvat quam quies completa" **non confirmat** (notatum „verificandum"); fons OMS minuere tempus sedentarium commendat, sed dicit indicia non sufficere ad limitem statuendum, itaque intermissiones „quaque 30–60 minutis" fonte carent.
- **Adhuc „Fontes: complendi":** instrumentarium salubritatis, calculatores, provocationes, quiz, glossarium (nullus fons auctoritativus inventus est qui eorum materiae congruat). **Nulla recognitio materiae a perito** — adhuc „non facta" in quoque cuneo. Materia textus ad valetudinem pertinentis mutata non est.
- Probationes: `tests/sources.test.mjs` (68 verificationes: tantum URL ex indice verificato, notae in octo linguas translatae, sectiones reliquae adhuc notatae).

## Historia / Index mutationum

### 2.1.0 — 2026-10-27 (prior: 2.0.1)

Fontes additi pro respiratione, recuperatione, habitu corporis et die aequilibrato (NHS, NHS inform, OMS 2020, AAO) cum notis expressis comprehensionis; quinque sectiones „complendae" manent; materia immutata.

### 2.0.1 — 2026-10-27 (prior: 2.0.0)

Cuneus „Fontes et recognitio" in qualibet sectione (fontes tantum verificati; alioquin „complendum"); materia immutata.

### 2.0.0 — 2026-10-26

- Diarium somni et rhythmi: hora cubitus, hora expergiscendi, vis; exempla localia et nexus ad manuale; probationes in `tests/sleep.test.mjs`.

### 1.6.9 — 2026-10-23

- Fines tactus saltem 44 px in machinis tactilibus (`pointer:coarse`); mensa immutata.

### 1.6.7 — 2026-10-22

fff-kit 1.1.4: fines tactus et magnitudo textus minima; fines tactus et magnitudo textus correcti.

### 1.6.6 — 2026-10-22
- Accessibilitas: campus quaesitionis nunc anulum foci clarum ostendit (contrastus saltem 3:1) in thematibus noctis et diei.

### 1.6.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterationes, defensio contra clickjacking

### 1.6.4 — 2026-10-22
- Accessibilitas: exacte unus H1 in pagina (titulus domus nunc est elementum gradus secundi ut gradus primus pronuntiatum; species immutata).
- Telephonum mobile: omnis textus ad saltem 12 px auctus; nexus in pede paginae et nexus fontium maiorem aream tactus habent.

### 1.6.3 — 2026-10-22
- Correctio translationis: descriptio (et nomen) in tabula perspicuitatis nunc linguam interfaciei sequuntur.

### 1.6.2 — 2026-10-22
- Correctiones translationum: titulus paginae et meta tags linguam interfaciei sequuntur; indicia loci et tituli camporum textus translati sunt; unum verbum Romanicum seiunctum remotum est.

### 2026-10-19 (v1.6.1)
- Omnes textus longi, glossarium et copia quaestionum quiz translati sunt in en, fr, it, es, pt, de, hu (683 novi versus lexici); linea „textus longi Romanice manent" remota est. Materia ad valetudinem pertinens recognitione periti eget.

### 19 Octobris 2026 (v1.5.0)
- Inscriptio `#sec=<id>[&from=<slug>]` sectionem exstantem directe aperit (id ignotum neglegitur). Materia non mutata est.

### 14 Octobris 2026 (v1.4.0)
- fff-kit: fenestra „Perspicuitas" et copia subsidiaria unificata. Materia et repetitio intervallata non mutatae sunt.

### 12 Octobris 2026 (v1.3.4)
- 1.3.4 — 2026-10-12: versio et dies ultimae renovationis in applicatione ostenduntur

### 11 Octobris 2026 (v1.3.3)
- Facultas nova: „Sectionem praesentem audire" (lectio alta voce, probata cum synthesi simulata: initium, cessatio, mutatio sectionis, finis).
- Fines tactus maiores pro nexibus et bottonibus in pede columnae lateralis.

### 11 Octobris 2026 (v1.3.2)
- Commoditas legendi (magnitudo textus, textus legibilis, contrastus altus), thema initiale praelationem systematis sequens, compendium `/`, subsidium `forced-colors`.
- Correcta dispositio tabulae instrumentorum in pede (nexus nuntiandi/imprimendi/integritatis in unam seriem compressi erant); horologia circadiana in ostiis angustis minuuntur.
- CSP: `script-src` cum hash pro `'unsafe-inline'`.
- Imago tegumenti renovata.

### 11 Octobris 2026 (v1.3.1)
- Quaesitio universalis et glossarium nunc signa diacritica neglegunt („meditatie" invenit „meditație").
- Accessibilitas: vitta superior telephoni mobilis ut <header>, ordo titulorum correctus (axe: 0 violationes).
- CSP stricta addita (nullae coniunctiones ad rete); versio 1.3.1 in applicatione.

## Licentia

MIT — vide fasciculum `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Omnes bibliothecae tertiarum partium in fasciculo inclusae suas licentias proprias servant.

## Auctor

Alexio — Alexandru-Ionuț Chiuță, contactus: alexio@trom.tf

## Summarium Anglicum

SEVA est encyclopaedia salubritatis et bene vivendi in uno fasciculo, octo linguis: rhythmus circadianus, somnus, respiratio, nutritio, motus, recuperatio, habitus corporis, attentio mentis, tensio animi, consuetudines, cum calculatoribus, diario, quiz scientiae cum testimonio perfectionis et glossario. Consilium medicum non est. Optiones commoditatis legendi habet (magnitudo textus, littera legibilis, contrastus altus; per sessionem tantum). Nihil in navigatro servat (diarium, notae et progressus ut JSON exportantur/importantur) et nullas petitiones ad rete facit.

## Auditio

Auditio: 2026-10-10 — verificatum: 0 errores JS, 0 petitiones ad rete, 0 usus localStorage/sessionStorage/crustulorum; axe (WCAG 2.1 AA) in omnibus sectionibus, in themate noctis, in themate diei et in telephono mobili peractum, sine violationibus gravibus/criticis post correctiones contrastus. Materia ad valetudinem pertinens informativa est nec medice comprobata; numerus lineae Antisuicid TelVerde (0800 801 200) et eius horarium ab operatore mutari possunt.
