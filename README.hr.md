# SEVA — Enciklopedija dobrobiti

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.3.3 · **Posljednje ažuriranje:** 22. studenoga 2026.

**Status:** eksperimentalno (zdravstveni sadržaj nije pregledao stručnjak) · **Izvanmrežno:** potpuno (bez mrežnih zahtjeva; izvori su poveznice koje se otvaraju klikom)

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Potpuni vodič kroz dobrobit u jednoj HTML datoteci, bez računa i bez praćenja.

**Aplikacija uživo:** https://chiuta.github.io/SEVA/

![Snimka zaslona](screenshot.en.png)

## Što je to

SEVA je interaktivna enciklopedija (na 8 jezika) o snu, cirkadijalnom ritmu, disanju, prehrani, kretanju, oporavku, držanju tijela, svjesnosti, stresu, vođenju dnevnika i navikama, s praktičnim alatima. Aplikacija navodi da ne zamjenjuje medicinsku ni psihološku skrb te da nudi referentni materijal i alate za samopromatranje, a ne dijagnozu ili liječenje.

**Jezici:** svi dugi tekstovi (odjeljci, uvod, bilješke, povijest: oko 43 000 znakova), pojmovnik i banka pitanja za kviz (226 nizova) dostupni su na 8 jezika; vlastita imena, nazivi jezika i citati/nazivi standarda ostaju kakvi jesu. Prijevodi su automatski i nisu provjereni od izvornih govornika; **sav zdravstveni sadržaj (disanje, san, prehrana, kretanje, stres, resursi za krizne situacije, kviz, pojmovnik) treba stručni pregled**; aplikacija ne zamjenjuje medicinsku ni psihološku skrb.

## Značajke

Sadržaj je organiziran u numerirane odjeljke (bočni izbornik, ☰ na mobilnim uređajima):

- Orijentacija: Početna, Povijest i znanost.
- Ritmovi tijela: Cirkadijalni ritam (interaktivni brojčanik nacrtan u SVG-u), San, Disanje.
- Tijelo: Prehrana i hidratacija, Kretanje i trening, Oporavak, Držanje tijela i ergonomija.
- Um: Svjesnost i meditacija, Stres i regulacija, Dnevnik i navike.
- Svakodnevna praksa: Uravnotežen dan, Komplet za dobrobit, Kalkulatori i alati, Izazovi i ciljevi.
- Resursi: Kada vam je potrebna pomoć, Kviz znanja (s potvrdom o završetku), Pojmovnik A–Ž.
- Perspektiva: Nadzorna ploča i obrasci.
- Udobnost čitanja u bočnoj traci: veličina teksta (A−/A+, 100–150 %), „Čitljiv tekst“ (font bez serifa s povećanim razmacima) i visok „Kontrast“; visoki kontrast aktivira se automatski ako ga sustav zatraži (`prefers-contrast: more`). Postavke postoje samo za sesiju (ništa se ne sprema u pregledniku).
- Početna tema prati postavku sustava (`prefers-color-scheme`); prečac `/` premješta fokus na globalno pretraživanje.
- Globalno pretraživanje, tema Dan/Noć, pokazatelj „doba dana“, ispis trenutačnog odjeljka, „Provjera cjelovitosti datoteke“ (SHA-256 DOM-a pri učitavanju), „Od čega se datoteka sastoji“ i „Prijavi pogrešku“ (poveznica na GitHub).
- „🔊 Slušaj trenutačni odjeljak“ (bočna traka): čita naglas otvoreni odjeljak putem govorne sinteze preglednika (`speechSynthesis`, jezik `ro-RO`; kvaliteta ovisi o glasovima instaliranima u sustavu; gumb je skriven ako ga preglednik ne pruža); zaustavlja se drugim pritiskom ili promjenom odjeljka. Aplikacija ne šalje mrežne zahtjeve.
- Dnevnik, osobne bilješke, napredak u raspoređenom ponavljanju i potvrda mogu se izvoziti/uvoziti kao JSON datoteke.

## Dnevnik sna i ritma (v2.0.0)

U §11 dnevnik dobiva vrijeme odlaska na spavanje, vrijeme buđenja i dnevnu energiju (1–5). Iz unosa s vremenima SEVA lokalno izračunava prosječno trajanje, redovitost odlaska na spavanje, pomak vikenda u odnosu na ostatak tjedna i (uz 6+ unosa) energiju nakon dužih u odnosu na kraće noći, a zatim upućuje na odgovarajuće odjeljke vodiča. To su opisni obrasci iz vaših vlastitih podataka s približnim pragovima: nisu dijagnoza. Podaci ostaju samo u memoriji (kao i cijeli dnevnik) i izvoze se/uvoze kao `seva-jurnal.json`.

## Nove značajke (v1.4.0, 14. listopada 2026.)

U ovoj verziji nema novih značajki za učenje: **raspoređeno ponavljanje već postoji** (§17 Kviz znanja, „Način: raspoređeno ponavljanje“, pojednostavljeni SM-2, s izvozom/uvozom napretka) i nije dupliciran. Jedini dodatak je komplet u nastavku.

### Transparentnost i sigurnosna kopija (fff-kit)

Klik (ili Enter) na prikazanu verziju (`v 1.4.0 · 2026-10-14`) otvara prozor „Transparentnost“: deklarirani mrežni poslužitelji (0 vanjskih zahtjeva), ključevi lokalne pohrane s veličinama, korištena sučelja API, veličina i SHA-256 datoteke (s provjerom preuzete datoteke) te **sigurnosna kopija** podataka aplikacije u datoteku `.fff.json` (po želji šifrirana lozinkom, AES-GCM 256 / PBKDF2; lozinka se ne može povratiti), uvoz uz potvrdu i brisanje podataka aplikacije. Komplet (`fff-kit`, moduli: core, label, bundle) ugrađen je u `index.html`, ne šalje mrežne zahtjeve i ne mijenja postojeće podatke; bez njega aplikacija radi jednako. SEVA ne koristi `localStorage`, pa će sigurnosna kopija kompleta biti (gotovo) prazna; napredak u kvizu ostaje izvoziv putem „Exportă progresul“ (Izvezi napredak). Tekstovi kompleta dostupni su na 8 jezika (ro, en, fr, it, es, pt, hu, de); **prijevodi fr/it/es/pt/hu/de automatski su i nisu provjereni od izvornih govornika**. Vlastito sučelje i sadržaj aplikacije također su dostupni na 8 jezika (vidi napomenu o jezicima pri vrhu); prijevodi sadržaja automatski su i nisu provjereni od izvornih govornika.

## Korisnički vodič

1. Krećite se putem bočnog izbornika (☰ na telefonu) ili globalnog pretraživanja (⌕).
2. Promijenite temu pomoću „☾ Noapte“ (Noć) / „☀ Zi“ (Dan).
3. Interaktivne odjeljke (cirkadijalni brojčanik, vježbe disanja, kalkulatori, BOLT test itd.) koristite izravno na stranici.
4. U §11 Dnevnik i navike: dnevnik živi samo u memoriji dok je stranica otvorena i nestaje pri ponovnom učitavanju. Pritisnite „💾 Exportă jurnalul (.json)“ (Izvezi dnevnik (.json)) da ga spremite kao `seva-jurnal.json` i „📂 Importă“ (Uvezi) da ga ponovno učitate pri sljedećem posjetu (postoji i „Distribuie fișierul“ (Podijeli datoteku)).
5. Bilješke (`seva-notite.json`) i napredak u raspoređenom ponavljanju (`seva-repetitie-spatiata.json`) također se spremaju putem „💾 Exportă (.json)“ i „💾 Exportă progresul“, a ponovno učitavaju putem „📂 Importă“ / „📂 Importă progresul“.
6. U §17 Kviz znanja unesite ime za potvrdu i pritisnite „Generează certificat“ (Generiraj potvrdu); potvrda se preuzima kao `seva-certificat.json`.
7. „Printează secțiunea curentă“ (Ispiši trenutačni odjeljak) ispisuje otvoreni odjeljak.

## Privatnost i mreža

- Aplikacija izričito navodi da ne koristi localStorage, sessionStorage ni kolačiće; u kodu nema poziva prema njima. Stanje postoji samo u memoriji do ponovnog učitavanja, osim datoteka koje sami izvezete.
- Ne šalje mrežne zahtjeve (nema `fetch`, CDN-a ni vanjskih skripti). Sadrži samo poveznice koje se otvaraju klikom: mentalhealthforromania.org, findahelpline.com, antisuicid.ro, who.int, sleepfoundation.org, github.com (prijava pogrešaka), trom.tf i chiuta.github.io.

## Lokalno pokretanje / izvanmrežno

Preuzmite `index.html` i otvorite ga u pregledniku; ne treba internet (vanjske poveznice otvaraju se samo klikom).

## Izvori po odjeljku i datum pregleda (2.0.1, 27. 10. 2026.)

- Svaki od 20 odjeljaka sada završava blokom **„Izvori i pregled“** (8 jezika). Izvori su samo oni **provjereni na webu 27. 10. 2026.**: SZO (Ustav SZO-a; informativni članak „Zdrava prehrana“; smjernice SZO-a o tjelesnoj aktivnosti i sjedilačkom ponašanju; „Doing What Matters in Times of Stress“), AASM/SRS (Watson et al., 2015., trajanje sna odraslih), Nobelova nagrada 2017. (cirkadijalni ritam), Selye (1936., *Nature*), Kabat-Zinn (1982.) i Lally et al. (2010., oblikovanje navika). Izvori daju **opći kontekst i ne pokrivaju svaku tvrdnju** u odjeljku.
- Odjeljci bez provjerenog izvora (disanje, oporavak, držanje tijela, uravnotežen dan, komplet za dobrobit, kalkulatori, izazovi, kviz, pojmovnik) prikazuju izričito **„Izvori: treba nadopuniti“**; nadzorna ploča označena je kao izvedena iz vaših vlastitih podataka. **Nijedan izvor nije izmišljen.**
- **Datum:** „Posljednje ažuriranje popisa izvora: 27. 10. 2026.“ datira **samo dodavanje tih popisa**. **Nema pregleda sadržaja od strane stručnjaka**, a aplikacija to navodi u svakom bloku.
- **Za provjeru (označeno u aplikaciji):** odjeljak o snu navodi „7–9 sati“, ali citirani izvor (Watson et al., 2015.) preporučuje „7 sati ili više“. Brojevi i radno vrijeme u odjeljku „Kada vam je potrebna pomoć“ nisu ponovno provjereni u ovom ažuriranju.
- Tekst zdravstvenog sadržaja nije mijenjan. Izvori su poveznice koje se otvaraju samo klikom; aplikacija i dalje ne šalje mrežne zahtjeve.

## Izvori dopunjeni za četiri odjeljka (2.1.0, 27. 10. 2026.)

- **Disanje:** NHS, „Breathing exercises for stress“ (nhs.uk; stranica posljednji put pregledana 12. lipnja 2026. prema stranici). **Oporavak:** NHS inform (Škotska), „Pain and injuries after exercise“ (stranica posljednji put ažurirana 29. travnja 2024.). **Držanje tijela** i **Uravnotežen dan:** Bull F.C. et al. (2020.), smjernice SZO-a iz 2020. o tjelesnoj aktivnosti i sjedilačkom ponašanju, *Br J Sports Med* 54(24):1451–1462 (doi:10.1136/bjsports-2020-102955), te stranica Američke akademije za oftalmologiju „Eye Strain and Sleepy Eyes: How to Prevent Eye Discomfort“ (objavljena 5. svibnja 2023.; pravilo 20-20-20). Svi su otvoreni na webu 27. 10. 2026.
- Svaki blok navodi **što izvor ne pokriva**, preveden na 8 jezika (fr/it/es/pt/de/hu: strojni prijevod). Primjeri: izvor o disanju opisuje samo sporo trbušno disanje (ne obrasce u alatu, živac vagus, CO2 ni HRV); izvor o oporavku kaže da bolnost obično prestaje u roku od 2–5 dana i savjetuje čekanje nekoliko dana, što **ne potvrđuje** tvrdnju odjeljka da „lagano kretanje pomaže više od potpunog mirovanja“ (označeno „za provjeru“); izvor SZO-a preporučuje smanjenje sjedenja, ali kaže da dokazi nisu bili dovoljni za određivanje praga, pa stanke „svakih 30–60 minuta“ nemaju izvor.
- **Još uvijek „Izvori: treba nadopuniti“:** komplet za dobrobit, kalkulatori, izazovi, kviz, pojmovnik (nije pronađen mjerodavan izvor koji odgovara njihovu sadržaju). **Nema pregleda sadržaja od strane stručnjaka** — još uvijek „nije učinjen“ u svakom bloku. Sadržaj zdravstvenog teksta nije mijenjan.
- Testovi: `tests/sources.test.mjs` (68 provjera: samo URL-ovi s provjerenog popisa, oznake prevedene na 8 jezika, preostali odjeljci i dalje označeni).

## Povijest / Dnevnik promjena

### 2.1.0 — 27. 10. 2026. (prethodna: 2.0.1)

Dodani izvori za disanje, oporavak, držanje tijela i uravnotežen dan (NHS, NHS inform, SZO 2020, AAO) s izričitim oznakama pokrivenosti; pet odjeljaka ostaje „treba nadopuniti“; sadržaj nepromijenjen.

### 2.0.1 — 27. 10. 2026. (prethodna: 2.0.0)

Blok „Izvori i pregled“ u svakom odjeljku (samo provjereni izvori; inače „treba nadopuniti“); sadržaj nepromijenjen.

### 2.0.0 — 26. 10. 2026.

- Dnevnik sna i ritma: odlazak na spavanje, buđenje, energija; lokalni obrasci i poveznice na vodič; testovi u `tests/sleep.test.mjs`.

### 1.6.9 — 23. 10. 2026.

- Dodirne površine od najmanje 44 px na dodirnim uređajima (`pointer:coarse`); radna površina nepromijenjena.

### 1.6.7 — 22. 10. 2026.

fff-kit 1.1.4: dodirne površine i minimalna veličina teksta; dodirne površine i veličina teksta ispravljene.

### 1.6.6 — 22. 10. 2026.
- Pristupačnost: polje za pretraživanje sada prikazuje jasan okvir fokusa (kontrast od najmanje 3:1) u noćnoj i dnevnoj temi.

### 1.6.5 — 22. 10. 2026.
- fff-kit 1.1.2: PBKDF2 sa 600 000 iteracija, zaštita od clickjackinga

### 1.6.4 — 22. 10. 2026.
- Pristupačnost: točno jedan H1 na stranici (naslov početne stranice sada je element druge razine koji se najavljuje kao prva razina; izgled nepromijenjen).
- Mobilni uređaji: sav tekst povećan na najmanje 12 px; poveznice u podnožju i poveznice na izvore imaju veću površinu dodira.

### 1.6.3 — 22. 10. 2026.
- Ispravak prijevoda: opis (i naziv) u ploči transparentnosti sada prate jezik sučelja.

### 1.6.2 — 22. 10. 2026.
- Ispravci prijevoda: naslov stranice i meta oznake prate jezik sučelja; rezervirani tekstovi i oznake tekstualnih polja prevedeni; uklonjena izolirana rumunjska riječ.

### 19. 10. 2026. (v1.6.1)
- Svi dugi tekstovi, pojmovnik i banka pitanja za kviz prevedeni su na en, fr, it, es, pt, de, hu (683 nova retka rječnika); redak „dugi tekstovi ostaju na rumunjskom“ uklonjen je. Zdravstveni sadržaj treba stručni pregled.

### 19. listopada 2026. (v1.5.0)
- Adresa `#sec=<id>[&from=<slug>]` izravno otvara postojeći odjeljak (nepoznati id se zanemaruje). Sadržaj se nije promijenio.

### 14. listopada 2026. (v1.4.0)
- fff-kit: prozor „Transparentnost“ i objedinjena sigurnosna kopija. Sadržaj i raspoređeno ponavljanje nisu se promijenili.

### 12. listopada 2026. (v1.3.4)
- 1.3.4 — 12. 10. 2026.: verzija i datum posljednjeg ažuriranja prikazuju se u aplikaciji

### 11. listopada 2026. (v1.3.3)
- Nova značajka: „Slušaj trenutačni odjeljak“ (čitanje naglas, testirano simuliranom sintezom: početak, zaustavljanje, promjena odjeljka, kraj).
- Veće dodirne površine za poveznice i gumbe u podnožju bočne trake.

### 11. listopada 2026. (v1.3.2)
- Udobnost čitanja (veličina teksta, čitljiv tekst, visok kontrast), početna tema prema postavci sustava, prečac `/`, podrška za `forced-colors`.
- Ispravljen raspored alatne trake u podnožju (poveznice za prijavu/ispis/cjelovitost bile su stisnute u jedan red); cirkadijalni brojčanici smanjuju se na uskim zaslonima.
- CSP: `script-src` s hashom umjesto `'unsafe-inline'`.
- Ažurirana snimka zaslona.

### 11. listopada 2026. (v1.3.1)
- Globalno pretraživanje i pojmovnik sada zanemaruju dijakritike („meditatie“ pronalazi „meditație“).
- Pristupačnost: mobilna gornja traka kao <header>, ispravljen redoslijed naslova (axe: 0 povreda).
- Dodan strogi CSP (bez mrežnih veza); verzija 1.3.1 u aplikaciji.

## Licenca

MIT — vidi datoteku `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Sve biblioteke trećih strana uključene u datoteku zadržavaju vlastite licence.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Sažetak na engleskom

SEVA je enciklopedija dobrobiti na 8 jezika u jednoj datoteci: cirkadijalni ritam, san, disanje, prehrana, kretanje, oporavak, držanje tijela, svjesnost, stres, navike, s kalkulatorima, dnevnikom, kvizom znanja s potvrdom o završetku i pojmovnikom. Nije liječnički savjet. Ima mogućnosti za udobnost čitanja (veličina teksta, čitljiv font, visok kontrast; samo za sesiju). Ništa ne sprema u pregledniku (dnevnik, bilješke i napredak izvoze se/uvoze kao JSON) i ne šalje mrežne zahtjeve.

## Revizija

Revizija: 10. 10. 2026. — provjereno: 0 JS pogrešaka, 0 mrežnih zahtjeva, 0 korištenja localStorage/sessionStorage/kolačića; axe (WCAG 2.1 AA) pokrenut na svim odjeljcima, u noćnoj temi, dnevnoj temi i na mobilnom uređaju, bez ozbiljnih/kritičnih povreda nakon ispravaka kontrasta. Zdravstveni sadržaj je informativan i nije medicinski potvrđen; broj linije Antisuicid TelVerde (0800 801 200) i njezino radno vrijeme operator može promijeniti.
