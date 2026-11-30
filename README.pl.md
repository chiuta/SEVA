# SEVA — Encyklopedia dobrostanu

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.3.3 · **Ostatnia aktualizacja:** 2026-11-22

**Status:** eksperymentalny (treści dotyczące zdrowia nie zostały sprawdzone przez specjalistę) · **Offline:** pełny (brak żądań sieciowych; źródła są odnośnikami otwieranymi po kliknięciu)

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Kompletny przewodnik po dobrostanie w jednym pliku HTML, bez konta i bez śledzenia.

**Aplikacja online:** https://chiuta.github.io/SEVA/

![Zrzut ekranu](screenshot.en.png)

## Czym jest

SEVA to interaktywna encyklopedia (w 8 językach) o śnie, rytmie dobowym, oddychaniu, odżywianiu, ruchu, regeneracji, postawie ciała, uważności, stresie, prowadzeniu dziennika i nawykach, z praktycznymi narzędziami. Aplikacja oświadcza, że nie zastępuje opieki medycznej ani psychologicznej oraz że oferuje materiały referencyjne i narzędzia do samoobserwacji, a nie diagnozę ani leczenie.

**Języki:** wszystkie długie teksty (sekcje, wstęp, uwagi, historia: około 43 000 znaków), słownik i bank pytań quizu (226 ciągów) są dostępne w 8 językach; nazwy własne, nazwy języków oraz cytaty/nazwy norm pozostają bez zmian. Tłumaczenia są automatyczne i nie zostały zweryfikowane przez native speakerów; **wszystkie treści dotyczące zdrowia (oddychanie, sen, odżywianie, ruch, stres, zasoby kryzysowe, quiz, słownik) wymagają przeglądu przez specjalistę**; aplikacja nie zastępuje opieki medycznej ani psychologicznej.

## Funkcje

Treść jest uporządkowana w ponumerowane sekcje (menu boczne, ☰ na urządzeniach mobilnych):

- Orientacja: Strona główna, Historia i nauka.
- Rytmy ciała: Rytm dobowy (interaktywna tarcza rysowana w SVG), Sen, Oddychanie.
- Ciało: Odżywianie i nawodnienie, Ruch i trening, Regeneracja, Postawa i ergonomia.
- Umysł: Uważność i medytacja, Stres i regulacja, Dziennik i nawyki.
- Codzienna praktyka: Zrównoważony dzień, Zestaw dobrostanu, Kalkulatory i narzędzia, Wyzwania i cele.
- Zasoby: Gdy potrzebujesz pomocy, Quiz wiedzy (z certyfikatem ukończenia), Glosariusz A–Z.
- Perspektywa: Panel i wzorce.
- Komfort czytania w panelu bocznym: rozmiar tekstu (A−/A+, 100–150%), „Czytelny tekst” (czcionka bezszeryfowa ze zwiększonymi odstępami) i wysoki „Kontrast”; wysoki kontrast włącza się automatycznie, jeśli system tego zażąda (`prefers-contrast: more`). Ustawienia istnieją tylko na czas sesji (nic nie jest zapisywane w przeglądarce).
- Motyw początkowy podąża za preferencją systemu (`prefers-color-scheme`); skrót `/` przenosi fokus do wyszukiwarki globalnej.
- Wyszukiwanie globalne, motyw Dzień/Noc, wskaźnik „pory dnia”, drukowanie bieżącej sekcji, „Zweryfikuj integralność pliku” (SHA-256 modelu DOM w chwili załadowania), „Z czego składa się plik” i „Zgłoś błąd” (odnośnik do GitHuba).
- „🔊 Posłuchaj bieżącej sekcji” (panel boczny): czyta na głos otwartą sekcję za pomocą syntezy mowy przeglądarki (`speechSynthesis`, język `ro-RO`; jakość zależy od głosów zainstalowanych w systemie; przycisk jest ukryty, jeśli przeglądarka go nie udostępnia); zatrzymuje się po drugim naciśnięciu lub po zmianie sekcji. Aplikacja nie wykonuje żadnych żądań sieciowych.
- Dziennik, notatki osobiste, postępy w powtórkach rozłożonych w czasie oraz certyfikat można eksportować/importować jako pliki JSON.

## Dziennik snu i rytmu (v2.0.0)

W §11 dziennik zyskuje godzinę pójścia spać, godzinę przebudzenia i energię w ciągu dnia (1–5). Na podstawie wpisów z godzinami SEVA oblicza lokalnie średni czas trwania, regularność pory zasypiania, przesunięcie weekend a reszta tygodnia oraz (przy 6 lub więcej wpisach) energię po dłuższych i krótszych nocach, a następnie wskazuje odpowiednie sekcje przewodnika. Są to opisowe wzorce wynikające z Twoich własnych danych, z przybliżonymi progami: nie diagnoza. Dane pozostają wyłącznie w pamięci (jak cały dziennik) i są eksportowane/importowane jako `seva-jurnal.json`.

## Nowe funkcje (v1.4.0, 14 października 2026)

W tej wersji nie ma nowych funkcji nauki: **powtórki rozłożone w czasie już istnieją** (§17 Quiz wiedzy, „Tryb: Powtórki rozłożone w czasie”, uproszczony SM-2, z eksportem/importem postępów) i nie zostały zduplikowane. Jedynym dodatkiem jest poniższy zestaw.

### Przejrzystość i kopia zapasowa (fff-kit)

Kliknięcie (lub Enter) na wyświetlanej wersji (`v 1.4.0 · 2026-10-14`) otwiera okno „Przejrzystość”: zadeklarowane hosty sieciowe (0 żądań zewnętrznych), klucze pamięci lokalnej wraz z rozmiarami, używane API, rozmiar i SHA-256 pliku (z weryfikatorem dla pobranego pliku) oraz **kopię zapasową** danych aplikacji do pliku `.fff.json` (opcjonalnie zaszyfrowaną hasłem, AES-GCM 256 / PBKDF2; hasła nie można odzyskać), import z potwierdzeniem i usunięcie danych aplikacji. Zestaw (`fff-kit`, moduły: core, label, bundle) jest wklejony do `index.html`, nie wykonuje żądań sieciowych i nie zmienia istniejących danych; bez niego aplikacja działa tak samo. SEVA nie używa `localStorage`, więc kopia zapasowa zestawu będzie (prawie) pusta; postępy w quizie pozostają możliwe do wyeksportowania przez „Exportă progresul” (Eksportuj postępy). Teksty zestawu są w 8 językach (ro, en, fr, it, es, pt, hu, de); **tłumaczenia fr/it/es/pt/hu/de są automatyczne i nie zostały sprawdzone przez native speakerów**. Własny interfejs i treść aplikacji są również dostępne w 8 językach (zob. uwaga o językach na początku); tłumaczenia treści są automatyczne i nie zostały zweryfikowane przez native speakerów.

## Przewodnik użytkownika

1. Nawiguj z menu bocznego (☰ na telefonie) lub z wyszukiwarki globalnej (⌕).
2. Przełączaj motyw przyciskiem „☾ Noapte” (Noc) / „☀ Zi” (Dzień).
3. Korzystaj z sekcji interaktywnych (tarcza rytmu dobowego, ćwiczenia oddechowe, kalkulatory, test BOLT itd.) bezpośrednio na stronie.
4. W §11 Dziennik i nawyki: dziennik istnieje tylko w pamięci, gdy strona jest otwarta, i znika po ponownym załadowaniu. Naciśnij „💾 Exportă jurnalul (.json)” (Eksportuj dziennik (.json)), aby zapisać go jako `seva-jurnal.json`, oraz „📂 Importă” (Importuj), aby wczytać go ponownie podczas przyszłej wizyty (jest też „Distribuie fișierul” (Udostępnij plik)).
5. Notatki (`seva-notite.json`) i postępy w powtórkach rozłożonych w czasie (`seva-repetitie-spatiata.json`) są również zapisywane przez „💾 Exportă (.json)” i „💾 Exportă progresul”, a wczytywane ponownie przez „📂 Importă” / „📂 Importă progresul”.
6. W §17 Quiz wiedzy wpisz imię i nazwisko do certyfikatu i naciśnij „Generează certificat” (Generuj certyfikat); certyfikat pobiera się jako `seva-certificat.json`.
7. „Printează secțiunea curentă” (Drukuj bieżącą sekcję) drukuje otwartą sekcję.

## Prywatność i sieć

- Aplikacja wyraźnie oświadcza, że nie używa localStorage, sessionStorage ani plików cookie; w kodzie nie ma żadnych odwołań do nich. Stan istnieje tylko w pamięci do ponownego załadowania, poza plikami, które sam eksportujesz.
- Nie wykonuje żadnych żądań sieciowych (brak `fetch`, CDN ani zewnętrznych skryptów). Zawiera jedynie odnośniki otwierane po kliknięciu: mentalhealthforromania.org, findahelpline.com, antisuicid.ro, who.int, sleepfoundation.org, github.com (zgłaszanie błędów), trom.tf i chiuta.github.io.

## Uruchamianie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce; nie potrzebuje internetu (odnośniki zewnętrzne otwierają się tylko po kliknięciu).

## Źródła według sekcji i data przeglądu (2.0.1, 2026-10-27)

- Każda z 20 sekcji kończy się teraz blokiem **„Źródła i przegląd”** (8 języków). Źródła to wyłącznie te **zweryfikowane w sieci w dniu 2026-10-27**: WHO (Konstytucja WHO; karta informacyjna „Healthy diet”; wytyczne WHO dotyczące aktywności fizycznej i zachowań siedzących; „Doing What Matters in Times of Stress”), AASM/SRS (Watson i in., 2015, czas trwania snu u dorosłych), Nagroda Nobla 2017 (rytm dobowy), Selye (1936, *Nature*), Kabat-Zinn (1982) oraz Lally i in. (2010, kształtowanie nawyków). Źródła dają **ogólny kontekst i nie obejmują każdego twierdzenia** w sekcji.
- Sekcje bez zweryfikowanego źródła (oddychanie, regeneracja, postawa, zrównoważony dzień, zestaw dobrostanu, kalkulatory, wyzwania, quiz, glosariusz) pokazują wyraźne **„Źródła: do uzupełnienia”**; panel jest oznaczony jako wywodzący się z Twoich własnych danych. **Żadne źródła nie zostały zmyślone.**
- **Data:** „Ostatnia aktualizacja listy źródeł: 2026-10-27” datuje **wyłącznie dodanie tych list**. **Nie przeprowadzono przeglądu treści przez specjalistę**, a aplikacja mówi o tym w każdym bloku.
- **Do weryfikacji (oznaczone w aplikacji):** sekcja Sen podaje „7–9 godzin”, ale cytowane źródło (Watson i in., 2015) zaleca „7 godzin lub więcej”. Numery i godziny w „Gdy potrzebujesz pomocy” nie zostały ponownie sprawdzone w tej aktualizacji.
- Tekst treści dotyczących zdrowia nie został zmieniony. Źródła są odnośnikami otwieranymi tylko po kliknięciu; aplikacja nadal nie wykonuje żądań sieciowych.

## Źródła uzupełnione dla czterech sekcji (2.1.0, 2026-10-27)

- **Oddychanie:** NHS, „Breathing exercises for stress” (nhs.uk; strona ostatnio przejrzana 12 czerwca 2026 według strony). **Regeneracja:** NHS inform (Szkocja), „Pain and injuries after exercise” (strona ostatnio zaktualizowana 29 kwietnia 2024). **Postawa** i **Zrównoważony dzień:** Bull F.C. i in. (2020), wytyczne WHO 2020 dotyczące aktywności fizycznej i zachowań siedzących, *Br J Sports Med* 54(24):1451–1462 (doi:10.1136/bjsports-2020-102955), oraz strona American Academy of Ophthalmology „Eye Strain and Sleepy Eyes: How to Prevent Eye Discomfort” (opublikowana 5 maja 2023; zasada 20-20-20). Wszystkie zostały otwarte w sieci w dniu 2026-10-27.
- Każdy blok podaje **czego źródło nie obejmuje**, w tłumaczeniu na 8 języków (fr/it/es/pt/de/hu: tłumaczenie maszynowe). Przykłady: źródło o oddychaniu opisuje tylko powolne oddychanie przeponowe (nie wzorce z narzędzia, nerwu błędnego, CO2 ani HRV); źródło o regeneracji mówi, że bolesność zwykle ustępuje w ciągu 2–5 dni i sugeruje odczekanie kilku dni, co **nie potwierdza** twierdzenia sekcji, że „lekki ruch pomaga bardziej niż całkowity odpoczynek” (oznaczone „do zweryfikowania”); źródło WHO zaleca ograniczanie czasu siedzenia, ale mówi, że dowody były niewystarczające do ustalenia progu, więc przerwy „co 30–60 minut” nie mają źródła.
- **Nadal „Źródła: do uzupełnienia”:** zestaw dobrostanu, kalkulatory, wyzwania, quiz, glosariusz (nie znaleziono wiarygodnego źródła odpowiadającego ich treści). **Brak przeglądu treści przez specjalistę** — nadal „niewykonany” w każdym bloku. Treść tekstu o zdrowiu nie została zmieniona.
- Testy: `tests/sources.test.mjs` (68 kontroli: tylko adresy URL ze zweryfikowanej listy, flagi przetłumaczone na 8 języków, pozostałe sekcje nadal oznaczone).

## Historia / Dziennik zmian

### 2.1.0 — 2026-10-27 (poprzednia: 2.0.1)

Dodano źródła dla oddychania, regeneracji, postawy i zrównoważonego dnia (NHS, NHS inform, WHO 2020, AAO) z wyraźnymi flagami zakresu; pięć sekcji pozostaje „do uzupełnienia”; treść bez zmian.

### 2.0.1 — 2026-10-27 (poprzednia: 2.0.0)

Blok „Źródła i przegląd” w każdej sekcji (tylko zweryfikowane źródła; w przeciwnym razie „do uzupełnienia”); treść bez zmian.

### 2.0.0 — 2026-10-26

- Dziennik snu i rytmu: godzina pójścia spać, przebudzenia, energia; lokalne wzorce i odnośniki do przewodnika; testy w `tests/sleep.test.mjs`.

### 1.6.9 — 2026-10-23

- Obszary dotykowe o wielkości co najmniej 44 px na urządzeniach dotykowych (`pointer:coarse`); wersja na komputer bez zmian.

### 1.6.7 — 2026-10-22

fff-kit 1.1.4: obszary dotykowe i minimalny rozmiar tekstu; poprawiono obszary dotykowe i rozmiar tekstu.

### 1.6.6 — 2026-10-22
- Dostępność: pole wyszukiwania pokazuje teraz wyraźną obwódkę fokusu (kontrast co najmniej 3:1) zarówno w motywie nocnym, jak i dziennym.

### 1.6.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iteracji, ochrona przed clickjackingiem

### 1.6.4 — 2026-10-22
- Dostępność: dokładnie jeden H1 na stronie (tytuł strony głównej jest teraz elementem poziomu 2 zapowiadanym jako poziom 1; wygląd bez zmian).
- Urządzenia mobilne: cały tekst podniesiony do co najmniej 12 px; odnośniki w stopce i odnośniki do źródeł mają większy obszar dotyku.

### 1.6.3 — 2026-10-22
- Poprawka tłumaczenia: opis (i nazwa) w panelu przejrzystości podążają teraz za językiem interfejsu.

### 1.6.2 — 2026-10-22
- Poprawki tłumaczeń: tytuł strony i metatagi podążają za językiem interfejsu; przetłumaczono teksty zastępcze i etykiety pól tekstowych; usunięto odosobnione słowo rumuńskie.

### 2026-10-19 (v1.6.1)
- Wszystkie długie teksty, glosariusz i bank pytań quizu przetłumaczono na en, fr, it, es, pt, de, hu (683 nowe wiersze słownika); usunięto wiersz „długie teksty pozostają po rumuńsku”. Treści dotyczące zdrowia wymagają przeglądu przez specjalistę.

### 19 października 2026 (v1.5.0)
- Adres `#sec=<id>[&from=<slug>]` bezpośrednio otwiera istniejącą sekcję (nieznany identyfikator jest ignorowany). Treść nie uległa zmianie.

### 14 października 2026 (v1.4.0)
- fff-kit: okno „Przejrzystość” i ujednolicona kopia zapasowa. Treść i powtórki rozłożone w czasie nie uległy zmianie.

### 12 października 2026 (v1.3.4)
- 1.3.4 — 2026-10-12: wersja i data ostatniej aktualizacji są wyświetlane w aplikacji

### 11 października 2026 (v1.3.3)
- Nowa funkcja: „Posłuchaj bieżącej sekcji” (czytanie na głos, przetestowane na symulowanej syntezie: start, stop, zmiana sekcji, koniec).
- Większe obszary dotykowe dla odnośników i przycisków w stopce panelu bocznego.

### 11 października 2026 (v1.3.2)
- Komfort czytania (rozmiar tekstu, czytelny tekst, wysoki kontrast), motyw początkowy podążający za preferencją systemu, skrót `/`, obsługa `forced-colors`.
- Naprawiono układ paska narzędzi w stopce (odnośniki zgłaszania/drukowania/integralności były ściśnięte w jednym rzędzie); tarcze rytmu dobowego zmniejszają się na wąskich ekranach.
- CSP: `script-src` z hashem zamiast `'unsafe-inline'`.
- Zaktualizowany zrzut ekranu.

### 11 października 2026 (v1.3.1)
- Wyszukiwanie globalne i glosariusz ignorują teraz znaki diakrytyczne („meditatie” znajduje „meditație”).
- Dostępność: górny pasek na urządzeniach mobilnych jako <header>, naprawiona kolejność nagłówków (axe: 0 naruszeń).
- Dodano ścisłą CSP (brak połączeń sieciowych); wersja w aplikacji 1.3.1.

## Licencja

MIT — zob. plik `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Wszelkie biblioteki zewnętrzne dołączone do pliku zachowują własne licencje.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Streszczenie angielskie

SEVA to jednoplikowa, 8-języczna encyklopedia dobrostanu: rytm dobowy, sen, oddychanie, odżywianie, ruch, regeneracja, postawa, uważność, stres, nawyki, z kalkulatorami, dziennikiem, quizem wiedzy z certyfikatem ukończenia i glosariuszem. Nie jest poradą medyczną. Ma opcje komfortu czytania (rozmiar tekstu, czytelna czcionka, wysoki kontrast; tylko na czas sesji). Nie zapisuje niczego w przeglądarce (dziennik, notatki i postępy są eksportowane/importowane jako JSON) i nie wykonuje żądań sieciowych.

## Audyt

Audyt: 2026-10-10 — zweryfikowano: 0 błędów JS, 0 żądań sieciowych, 0 użyć localStorage/sessionStorage/cookies; axe (WCAG 2.1 AA) uruchomiony na wszystkich sekcjach, w motywie nocnym, dziennym i na urządzeniach mobilnych, bez poważnych/krytycznych naruszeń po poprawkach kontrastu. Treści dotyczące zdrowia mają charakter informacyjny i nie zostały zwalidowane medycznie; numer linii Antisuicid TelVerde (0800 801 200) i jej godziny mogą zostać zmienione przez operatora.
