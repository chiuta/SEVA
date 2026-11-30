# SEVA — Enciklopedia e mirëqenies

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.3.3 · **Përditësimi i fundit:** 2026-11-22

**Statusi:** eksperimental (përmbajtja shëndetësore nuk është shqyrtuar nga një specialist) · **Offline:** i plotë (pa kërkesa rrjeti; burimet janë lidhje që hapen me klikim)

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Një udhëzues i plotë për mirëqenien, në një skedar të vetëm HTML, pa llogari dhe pa gjurmim.

**Aplikacioni në internet:** https://chiuta.github.io/SEVA/

![Pamje ekrani](screenshot.en.png)

## Çfarë është

SEVA është një enciklopedi interaktive (në 8 gjuhë) për gjumin, ritmin cirkadian, frymëmarrjen, ushqyerjen, lëvizjen, rimëkëmbjen, qëndrimin e trupit, vëmendjen e plotë (mindfulness), stresin, mbajtjen e ditarit dhe zakonet, me mjete praktike. Aplikacioni deklaron se nuk zëvendëson kujdesin mjekësor ose psikologjik dhe se ofron material referimi dhe mjete vetëvëzhgimi, jo diagnozë apo trajtim.

**Gjuhët:** të gjitha tekstet e gjata (seksionet, hyrja, shënimet, historia: rreth 43 000 karaktere), fjalori dhe banka e pyetjeve të kuizit (226 vargje) ofrohen në 8 gjuhë; emrat e përveçëm, emrat e gjuhëve dhe citatet/emrat e standardeve mbeten siç janë. Përkthimet janë automatike dhe nuk janë verifikuar nga folës amtarë; **e gjithë përmbajtja shëndetësore (frymëmarrja, gjumi, ushqyerja, lëvizja, stresi, burimet për krizë, kuizi, fjalori) ka nevojë për shqyrtim nga një specialist**; aplikacioni nuk zëvendëson kujdesin mjekësor ose psikologjik.

## Veçoritë

Përmbajtja është e organizuar në seksione të numëruara (menyja anësore, ☰ në celular):

- Orientimi: Ballina, Historia dhe shkenca.
- Ritmet e trupit: Ritmi cirkadian (kadran interaktiv i vizatuar në SVG), Gjumi, Frymëmarrja.
- Trupi: Ushqyerja dhe hidratimi, Lëvizja dhe stërvitja, Rimëkëmbja, Qëndrimi i trupit dhe ergonomia.
- Mendja: Vëmendja e plotë (mindfulness) dhe meditimi, Stresi dhe rregullimi, Ditari dhe zakonet.
- Praktika e përditshme: Një ditë e ekuilibruar, Kompleti i mirëqenies, Llogaritësit dhe mjetet, Sfidat dhe objektivat.
- Burimet: Kur ke nevojë për ndihmë, Kuizi i njohurive (me certifikatë përfundimi), Fjalori A–Z.
- Perspektiva: Paneli dhe modelet.
- Rehatia e leximit në shiritin anësor: madhësia e tekstit (A−/A+, 100–150%), „Tekst i lexueshëm” (shkronja pa serifë me hapësira të shtuara) dhe „Kontrast” i lartë; kontrasti i lartë aktivizohet automatikisht nëse e kërkon sistemi (`prefers-contrast: more`). Cilësimet ekzistojnë vetëm për sesionin (asgjë nuk ruhet në shfletues).
- Tema fillestare ndjek preferencën e sistemit (`prefers-color-scheme`); shkurtorja `/` e zhvendos fokusin te kërkimi global.
- Kërkimi global, tema Ditë/Natë, një tregues i „fazës së ditës”, printimi i seksionit aktual, „Verifiko integritetin e skedarit” (SHA-256 i DOM-it në çastin e ngarkimit), „Nga përbëhet skedari” dhe „Raporto një gabim” (lidhje GitHub).
- „🔊 Dëgjo seksionin aktual” (shiriti anësor): lexon me zë seksionin e hapur përmes sintezës së të folurit të shfletuesit (`speechSynthesis`, gjuha `ro-RO`; cilësia varet nga zërat e instaluar në sistem; butoni fshihet nëse shfletuesi nuk e ofron); ndalon me shtypjen e dytë ose kur ndryshon seksioni. Aplikacioni nuk bën kërkesa rrjeti.
- Ditari, shënimet personale, përparimi i përsëritjes me hapësira kohore dhe certifikata mund të eksportohen/importohen si skedarë JSON.

## Ditari i gjumit dhe i ritmit (v2.0.0)

Në §11 ditari merr orën e shtrirjes, orën e zgjimit dhe energjinë gjatë ditës (1–5). Nga shënimet me orë, SEVA llogarit lokalisht kohëzgjatjen mesatare, rregullsinë e orës së shtrirjes, zhvendosjen e fundjavës kundrejt pjesës tjetër të javës dhe (me 6+ shënime) energjinë pas netëve më të gjata kundrejt atyre më të shkurtra, pastaj të drejton te seksionet përkatëse të udhëzuesit. Këto janë modele përshkruese nga të dhënat e tua, me pragje të përafërta: jo diagnozë. Të dhënat mbeten vetëm në memorie (si i gjithë ditari) dhe eksportohen/importohen si `seva-jurnal.json`.

## Veçori të reja (v1.4.0, 14 tetor 2026)

Në këtë version nuk ka veçori të reja mësimi: **përsëritja me hapësira kohore ekziston tashmë** (§17 Kuizi i njohurive, „Mënyra: Përsëritje me hapësira kohore”, SM-2 i thjeshtuar, me eksport/import të përparimit) dhe nuk u dyfishua. Shtesa e vetme është kompleti më poshtë.

### Transparenca dhe kopja rezervë (fff-kit)

Një klikim (ose Enter) mbi versionin e shfaqur (`v 1.4.0 · 2026-10-14`) hap dritaren „Transparenca”: hostet e deklaruara të rrjetit (0 kërkesa të jashtme), çelësat e ruajtjes lokale me madhësi, API-t e përdorura, madhësia dhe SHA-256 e skedarit (me një verifikues për një skedar të shkarkuar) dhe **kopja rezervë** e të dhënave të aplikacionit në një skedar `.fff.json` (opsionalisht e enkriptuar me fjalëkalim, AES-GCM 256 / PBKDF2; fjalëkalimi nuk mund të rikthehet), importi me konfirmim dhe fshirja e të dhënave të aplikacionit. Kompleti (`fff-kit`, modulet: core, label, bundle) është ngjitur në `index.html`, nuk bën kërkesa rrjeti dhe nuk i ndryshon të dhënat ekzistuese; pa të aplikacioni punon njësoj. SEVA nuk përdor `localStorage`, ndaj kopja rezervë e kompletit do të jetë (pothuajse) bosh; përparimi i kuizit mbetet i eksportueshëm përmes „Exportă progresul” (Eksporto përparimin). Tekstet e kompletit janë në 8 gjuhë (ro, en, fr, it, es, pt, hu, de); **përkthimet fr/it/es/pt/hu/de janë automatike dhe nuk janë kontrolluar nga folës amtarë**. Ndërfaqja dhe përmbajtja e vetë aplikacionit ofrohen gjithashtu në 8 gjuhë (shih shënimin për gjuhët pranë fillimit); përkthimet e përmbajtjes janë automatike dhe nuk janë verifikuar nga folës amtarë.

## Udhëzuesi i përdoruesit

1. Lundro nga menyja anësore (☰ në telefon) ose nga kërkimi global (⌕).
2. Ndrysho temën me „☾ Noapte” (Natë) / „☀ Zi” (Ditë).
3. Përdor seksionet interaktive (kadrani cirkadian, ushtrimet e frymëmarrjes, llogaritësit, testi BOLT etj.) drejtpërdrejt në faqe.
4. Në §11 Ditari dhe zakonet: ditari jeton vetëm në memorie ndërsa faqja është e hapur dhe zhduket pas rifreskimit. Shtyp „💾 Exportă jurnalul (.json)” (Eksporto ditarin (.json)) për ta ruajtur si `seva-jurnal.json` dhe „📂 Importă” (Importo) për ta ngarkuar sërish në një vizitë të ardhshme (ekziston edhe „Distribuie fișierul” (Ndaj skedarin)).
5. Shënimet (`seva-notite.json`) dhe përparimi i përsëritjes me hapësira kohore (`seva-repetitie-spatiata.json`) ruhen gjithashtu përmes „💾 Exportă (.json)” dhe „💾 Exportă progresul”, dhe ngarkohen sërish përmes „📂 Importă” / „📂 Importă progresul”.
6. Në §17 Kuizi i njohurive, plotëso emrin për certifikatën dhe shtyp „Generează certificat” (Gjenero certifikatën); certifikata shkarkohet si `seva-certificat.json`.
7. „Printează secțiunea curentă” (Printo seksionin aktual) printon seksionin e hapur.

## Privatësia dhe rrjeti

- Aplikacioni deklaron shprehimisht se nuk përdor localStorage, sessionStorage ose cookies; nuk ka asnjë thirrje ndaj tyre në kod. Gjendja ekziston vetëm në memorie deri në rifreskim, përveç skedarëve që eksporton vetë.
- Nuk bën kërkesa rrjeti (pa `fetch`, CDN ose skripte të jashtme). Përmban vetëm lidhje, që hapen me klikim: mentalhealthforromania.org, findahelpline.com, antisuicid.ro, who.int, sleepfoundation.org, github.com (raportimi i gabimeve), trom.tf dhe chiuta.github.io.

## Ekzekutimi lokal / offline

Shkarko `index.html` dhe hape në një shfletues; nuk ka nevojë për internet (lidhjet e jashtme hapen vetëm me klikim).

## Burimet sipas seksionit dhe data e shqyrtimit (2.0.1, 2026-10-27)

- Secili nga 20 seksionet tani mbyllet me një bllok **„Burimet dhe shqyrtimi”** (8 gjuhë). Burimet janë vetëm ato **të verifikuara në internet më 2026-10-27**: OBSH (Kushtetuta e OBSH-së; fleta informative „Healthy diet”; udhëzimet e OBSH-së për aktivitetin fizik dhe sjelljen sedentare; „Doing What Matters in Times of Stress”), AASM/SRS (Watson et al., 2015, kohëzgjatja e gjumit te të rriturit), Çmimi Nobel 2017 (ritmi cirkadian), Selye (1936, *Nature*), Kabat-Zinn (1982) dhe Lally et al. (2010, formimi i zakoneve). Burimet japin **kontekst të përgjithshëm dhe nuk mbulojnë çdo pohim** në seksion.
- Seksionet pa burim të verifikuar (frymëmarrja, rimëkëmbja, qëndrimi i trupit, një ditë e ekuilibruar, kompleti i mirëqenies, llogaritësit, sfidat, kuizi, fjalori) tregojnë një **„Burimet: për t’u plotësuar”** të qartë; paneli është shënuar si i nxjerrë nga të dhënat e tua. **Asnjë burim nuk është shpikur.**
- **Data:** „Përditësimi i fundit i listës së burimeve: 2026-10-27” e datëson **vetëm shtimin e këtyre listave**. **Nuk ka shqyrtim të përmbajtjes nga një specialist**, dhe aplikacioni e thotë këtë në çdo bllok.
- **Për t’u verifikuar (shënuar në aplikacion):** seksioni Gjumi jep „7–9 orë”, por burimi i cituar (Watson et al., 2015) rekomandon „7 orë ose më shumë”. Numrat dhe orarët te „Kur ke nevojë për ndihmë” nuk u rikontrolluan në këtë përditësim.
- Teksti i përmbajtjes shëndetësore nuk u ndryshua. Burimet janë lidhje që hapen vetëm me klikim; aplikacioni prapë nuk bën kërkesa rrjeti.

## Burime të plotësuara për katër seksione (2.1.0, 2026-10-27)

- **Frymëmarrja:** NHS, „Breathing exercises for stress” (nhs.uk; faqja e shqyrtuar së fundi më 12 qershor 2026 sipas faqes). **Rimëkëmbja:** NHS inform (Skoci), „Pain and injuries after exercise” (faqja e përditësuar së fundi më 29 prill 2024). **Qëndrimi i trupit** dhe **Një ditë e ekuilibruar:** Bull F.C. et al. (2020), udhëzimet e OBSH-së 2020 për aktivitetin fizik dhe sjelljen sedentare, *Br J Sports Med* 54(24):1451–1462 (doi:10.1136/bjsports-2020-102955), dhe faqja e American Academy of Ophthalmology „Eye Strain and Sleepy Eyes: How to Prevent Eye Discomfort” (publikuar më 5 maj 2023; rregulli 20-20-20). Të gjitha u hapën në internet më 2026-10-27.
- Çdo bllok tregon **çfarë nuk mbulon burimi**, i përkthyer në 8 gjuhë (fr/it/es/pt/de/hu: përkthim makinerik). Shembuj: burimi për frymëmarrjen përshkruan vetëm frymëmarrjen e ngadaltë barkore (jo modelet e mjetit, nervin vag, CO2 apo HRV); burimi për rimëkëmbjen thotë se dhimbja zakonisht kalon brenda 2–5 ditëve dhe sugjeron të pritet disa ditë, gjë që **nuk e konfirmon** pohimin e seksionit se „lëvizja e lehtë ndihmon më shumë se pushimi i plotë” (shënuar „për t’u verifikuar”); burimi i OBSH-së rekomandon uljen e kohës së ndenjur, por thotë se dëshmitë ishin të pamjaftueshme për të vendosur një prag, ndaj pauzat „çdo 30–60 minuta” nuk kanë burim.
- **Ende „Burimet: për t’u plotësuar”:** kompleti i mirëqenies, llogaritësit, sfidat, kuizi, fjalori (nuk u gjet burim autoritar që përputhet me përmbajtjen e tyre). **Pa shqyrtim të përmbajtjes nga një specialist** — ende „i pakryer” në çdo bllok. Përmbajtja e tekstit shëndetësor nuk u ndryshua.
- Teste: `tests/sources.test.mjs` (68 kontrolle: vetëm URL nga lista e verifikuar, shenjat e përkthyera në 8 gjuhë, seksionet e mbetura ende të shënuara).

## Historia / Regjistri i ndryshimeve

### 2.1.0 — 2026-10-27 (e mëparshme: 2.0.1)

U shtuan burime për frymëmarrjen, rimëkëmbjen, qëndrimin e trupit dhe një ditë të ekuilibruar (NHS, NHS inform, OBSH 2020, AAO) me shenja të qarta mbulimi; pesë seksione mbeten „për t’u plotësuar”; përmbajtja e pandryshuar.

### 2.0.1 — 2026-10-27 (e mëparshme: 2.0.0)

Blloku „Burimet dhe shqyrtimi” në çdo seksion (vetëm burime të verifikuara; përndryshe „për t’u plotësuar”); përmbajtja e pandryshuar.

### 2.0.0 — 2026-10-26

- Ditari i gjumit dhe i ritmit: ora e shtrirjes, e zgjimit, energjia; modele lokale dhe lidhje me udhëzuesin; teste te `tests/sleep.test.mjs`.

### 1.6.9 — 2026-10-23

- Objektiva prekëse prej të paktën 44 px në pajisjet me prekje (`pointer:coarse`); desktopi i pandryshuar.

### 1.6.7 — 2026-10-22

fff-kit 1.1.4: objektiva prekëse dhe madhësi minimale e tekstit; objektivat prekëse dhe madhësia e tekstit u korrigjuan.

### 1.6.6 — 2026-10-22
- Aksesueshmëria: fusha e kërkimit tani shfaq një unazë të qartë fokusi (kontrast të paktën 3:1) si në temën e natës, ashtu edhe në atë të ditës.

### 1.6.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 me 600 000 përsëritje, mbrojtje kundër clickjacking

### 1.6.4 — 2026-10-22
- Aksesueshmëria: saktësisht një H1 në faqe (titulli i ballinës tani është element i nivelit 2 i njoftuar si nivel 1; pamja e pandryshuar).
- Celulari: i gjithë teksti u ngrit në të paktën 12 px; lidhjet e fundit dhe lidhjet e burimeve kanë zonë prekjeje më të madhe.

### 1.6.3 — 2026-10-22
- Korrigjim përkthimi: përshkrimi (dhe emri) në panelin e transparencës tani ndjekin gjuhën e ndërfaqes.

### 1.6.2 — 2026-10-22
- Korrigjime përkthimi: titulli i faqes dhe etiketat meta ndjekin gjuhën e ndërfaqes; vendmbajtësit dhe etiketat e fushave të tekstit janë përkthyer; u hoq një fjalë rumune e izoluar.

### 2026-10-19 (v1.6.1)
- Të gjitha tekstet e gjata, fjalori dhe banka e pyetjeve të kuizit u përkthyen në en, fr, it, es, pt, de, hu (683 rreshta të rinj fjalori); rreshti „tekstet e gjata mbeten në rumanisht” u hoq. Përmbajtja shëndetësore ka nevojë për shqyrtim nga një specialist.

### 19 tetor 2026 (v1.5.0)
- Adresa `#sec=<id>[&from=<slug>]` hap drejtpërdrejt një seksion ekzistues (një id e panjohur shpërfillet). Përmbajtja nuk ndryshoi.

### 14 tetor 2026 (v1.4.0)
- fff-kit: dritarja „Transparenca” dhe kopja rezervë e unifikuar. Përmbajtja dhe përsëritja me hapësira kohore nuk ndryshuan.

### 12 tetor 2026 (v1.3.4)
- 1.3.4 — 2026-10-12: versioni dhe data e përditësimit të fundit shfaqen në aplikacion

### 11 tetor 2026 (v1.3.3)
- Veçori e re: „Dëgjo seksionin aktual” (lexim me zë, testuar me sintezë të simuluar: nisje, ndalim, ndryshim seksioni, fund).
- Objektiva prekëse më të mëdha për lidhjet dhe butonat në fundin e shiritit anësor.

### 11 tetor 2026 (v1.3.2)
- Rehatia e leximit (madhësia e tekstit, tekst i lexueshëm, kontrast i lartë), tema fillestare që ndjek preferencën e sistemit, shkurtorja `/`, mbështetje për `forced-colors`.
- U rregullua paraqitja e shiritit të veglave në fund (lidhjet e raportimit/printimit/integritetit ishin ngjeshur në një rresht të vetëm); kadranet cirkadiane zvogëlohen në ekrane të ngushta.
- CSP: `script-src` me hash në vend të `'unsafe-inline'`.
- Pamje ekrani e përditësuar.

### 11 tetor 2026 (v1.3.1)
- Kërkimi global dhe fjalori tani shpërfillin shenjat diakritike („meditatie” gjen „meditație”).
- Aksesueshmëria: shiriti i sipërm në celular si <header>, rendi i titujve u rregullua (axe: 0 shkelje).
- U shtua një CSP e rreptë (pa lidhje rrjeti); versioni në aplikacion 1.3.1.

## Licenca

MIT — shih skedarin `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Çdo bibliotekë e palëve të treta e përfshirë në skedar ruan licencat e veta.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakti: alexio@trom.tf

## Përmbledhje në anglisht

SEVA është një enciklopedi mirëqenieje me një skedar të vetëm dhe 8 gjuhë: ritmi cirkadian, gjumi, frymëmarrja, ushqyerja, lëvizja, rimëkëmbja, qëndrimi i trupit, vëmendja e plotë (mindfulness), stresi, zakonet, me llogaritës, një ditar, një kuiz njohurish me certifikatë përfundimi dhe një fjalor. Nuk është këshillë mjekësore. Ka opsione rehatie leximi (madhësia e tekstit, shkronja e lexueshme, kontrast i lartë; vetëm për sesionin). Nuk ruan asgjë në shfletues (ditari, shënimet dhe përparimi eksportohen/importohen si JSON) dhe nuk bën kërkesa rrjeti.

## Auditimi

Auditimi: 2026-10-10 — verifikuar: 0 gabime JS, 0 kërkesa rrjeti, 0 përdorime të localStorage/sessionStorage/cookies; axe (WCAG 2.1 AA) i ekzekutuar në të gjitha seksionet, në temën e natës, në temën e ditës dhe në celular, pa shkelje serioze/kritike pas korrigjimeve të kontrastit. Përmbajtja shëndetësore është informuese dhe nuk është vlerësuar mjekësisht; numri i linjës Antisuicid TelVerde (0800 801 200) dhe orari i saj mund të ndryshohen nga operatori.
