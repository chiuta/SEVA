# Jurnal de modificări — SEVA

## 2.4.0 — 2026-12-26

- Actualizare automată v2: bara „Este disponibilă o versiune nouă” apare în cele 8 limbi ale interfeței, versiunea nouă se caută la deschidere și la revenirea în filă, iar orice republicare a paginii (nu doar schimbarea numărului de versiune) e detectată; pagina se reîncarcă doar după „Actualizează”.

## Neversionat — 2026-12-13 (remedieri P0)

- Linii de criză: adăugată mențiunea că numerele sunt românești, că 112 funcționează în toate țările UE și, în alt loc, «serviciile de urgență locale» (8 limbi). Nu s-au inventat numere naționale; restul neschimbat.

## 2.3.5 — 2026-12-13

Audit adversarial (13 decembrie 2026):

- **SEO:** `rel=canonical` către domeniul propriu, Open Graph și Twitter complete (cu `og:image` din depozit), date structurate JSON-LD `WebApplication`, `meta referrer`, `robots.txt` și `sitemap.xml`.
- fff-info / `app.json` regenerate (suma SHA-256 declarată rămăsese în urma relicențierii).

## 2.3.4 — 2026-11-30

fff-kit 1.8.2 + fff-texturi 1.2.0: bara de distribuire strânsă implicit pe orice ecran; «Buy Me a Coffee» apare după câteva minute de utilizare activă, fără să acopere alte elemente; contrast garantat (WCAG) pentru textul de pe texturile fractale.

## 2.3.3 — 2026-11-20

- fff-kit 1.8.1: când `localStorage`/`sessionStorage` aruncă sau lipsesc (cookie-uri și date de site blocate, WebView fără stocare, `<iframe sandbox>`), kitul pune în loc o stocare în memorie, iar pagina pornește în loc să se oprească; datele nu se păstrează după închiderea paginii
- fff-kit 1.8.1: ghidajul care mărește controalele mici la 44 px măsoară acum și lățimea corpului paginii și a părintelui, deci un rând de butoane nu mai poate ieși din ecran (grupul rămâne neatins când mărirea l-ar depăși)

## 2.3.2 — 2026-11-17

- Compatibilitate cu browsere mai vechi (Chrome/Edge 55+, Firefox 52+, Safari 10.1+/iOS 10.3+): kitul 1.8.0 aduce stratul de compatibilitate (rezerve pentru API-urile care lipsesc în motoarele vechi), iar sintaxa JavaScript mai nouă decât ES2017 a fost înlocuită cu forme echivalente acolo unde exista; expresiile regulate noi și `import()` trec prin rezerve. Fără modificări de funcționalitate intenționate. Verificat cu parser ES2017 și într-un motor vechi simulat, nu pe dispozitive reale.

## 2.3.1 — 2026-11-15

- Nou: butoane de distribuire pe rețele sociale (vertical, pe marginea din stânga; fără scripturi externe, doar linkuri deschise la clic); bara de zoom cu lupă și „potrivire ecran” revine pe marginea din dreapta, centrată pe verticală; corectat afișarea suprapusă la zoom mare (panourile cu înălțimi în vh/vw nu mai ies din ecran).

## 2.3.0 — 2026-11-15

- Nou: accesibilitate pe toate ecranele — butonul „Aa” (mărimea textului, contrast ridicat, fără animații, text lizibil, linkuri subliniate, citire cu voce), săgeata „Înapoi sus” și „Sari la conținut”; fereastra se potrivește mereu ecranului; zoom-ul cu lupă și „potrivire ecran” stau acum pe marginea din stânga (fff-kit 1.6.0).

## 2.2.10 — 2026-11-15

- Nou: texturi fractale hiper-detaliate (fff-texturi 1.1.2) — fundalul și suprafețele mari (carduri, panouri, antete, butoane; filele și dialogurile ascunse la încărcare, când se deschid) primesc un material generat local (WebGL2, fără rețea și fără imagini), care se repetă fără cusătură; culorile aplicației rămân ale ei. Se oprește din dialogul „Transparență” sau cu `?notex=1`.

## 2.2.5 — 2026-11-08
În fiecare casetă «Surse și revizuire» (20) s-a adăugat linia «Informații cu caracter general; nu înlocuiesc evaluarea medicală individuală.», tradusă în 8 limbi (rând nou în pachetul i18n).

## 2.2.2 — 2026-11-03

Destinații «Trimite către…» pentru pașaportul de învățare: adăugate FENARIUM și MENSURA (registrul de aplicații-țintă reinjectat din hub).

## 2.2.1 — 2026-11-03

Pașaport de învățare comun (FFF): „Notează în pașaport”, repetări eșalonate, export/import passport/fff și certificat tipărabil auto-declarat; local, fără server.

## 2.2.0 — 2026-11-02 (reîmprospătare kit)

- Nou (kit): **Sincronizare între dispozitive** (`FFF.sync`) — în dialogul «Transparență» (clic pe versiune → Copie de siguranță): conectezi două dispozitive direct (WebRTC, cod/QR, fără server și fără cont) și își schimbă datele aplicației; cea mai recentă valoare câștigă, secretele (chei API, parole) nu se trimit, ștergerile nu se propagă. Aplicarea trece prin importul kitului (confirmare, chei permise, rollback).
- Nou (kit): **Istoric local — «mașina timpului»** (`FFF.history`) — instantanee automate ale datelor (IndexedDB, fără secrete), diferență față de starea curentă și restaurare reversibilă; «Șterge datele aplicației» șterge și istoricul.
- Module adăugate: `qr`, `p2p`, `sync`, `history` (+~140 KB). Versiunea aplicației nu se schimbă.

## 2.2.0 — 2026-11-01

- Corectat: adaptorul «Trimite la…» nu mai aruncă eroare când kitul FFF lipsește (gardian pe fiecare bloc; găsit de testul «fără kit» din CI).

Nou: «Trimite la…» (fff-kit, modulul FFF.bridge) — după orice export de fișier (GPX, ICS, CSV, Markdown) apare butonul «Trimite la…» către aplicațiile compatibile, iar importul de fișiere al aplicației primește plicuri .fff.json trimise de ele, cu confirmare înainte de import. Fără rețea, fără telemetrie.

## 2.1.0 — 2026-10-27 (anterior: 2.0.1)

Doar surse; conținutul de sănătate nu a fost modificat.

- Surse verificate pe web la 2026-10-27 pentru: Respirație (NHS), Recuperare (NHS inform), Postură și O zi echilibrată (OMS 2020, Bull et al., BJSM; AAO pentru regula 20-20-20). Fiecare bloc are marcaj despre ce NU acoperă sursa (8 limbi; fr/it/es/pt/de/hu: traducere automată) și „restul afirmațiilor: sursă de completat”.
- Semnalat în aplicație: sursa de recuperare nu confirmă „mișcarea ușoară ajută mai mult decât repausul complet” (de verificat).
- Test nou: `tests/sources.test.mjs` (68 de verificări).
- Rămân „Surse: de completat”: trusa de wellness, calculatoare, provocări, quiz, glosar. Revizuire de specialist: neefectuată.

## 2.0.1 — 2026-10-27 (anterior: 2.0.0)

Doar texte/structură; conținutul de sănătate nu a fost modificat.

- Bloc „Surse și revizuire” la finalul fiecărei secțiuni (20), în 8 limbi, doar cu surse verificate pe web la 2026-10-27 (OMS, AASM/SRS, Nobel 2017, Selye 1936, Kabat-Zinn 1982, Lally 2010); acolo unde nu există: „Surse: de completat”.
- Data „ultima actualizare a listei de surse: 2026-10-27” este explicit limitată la adăugarea listelor; revizuirea de către un specialist este marcată „neefectuată”.
- Semnalat în aplicație: „7–9 ore” (Somn) vs „7 ore sau mai mult” în sursa citată; numerele din „Când ai nevoie de ajutor” nereverificate.
- README: „Stare: experimental”, „Offline: complet”.
- Nu implementat: surse pentru secțiunile marcate „de completat”; revizuire a conținutului de către un specialist.
