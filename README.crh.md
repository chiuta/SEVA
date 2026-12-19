# SEVA — Sağlam Yaşayış Ansiklopediyası

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.3.3 · **Soñki yañartuv:** 2026 senesi noyabrniñ 22-si

**Vaziyet:** tecribe (sağlıq mevzusındaki malümat mutehassıs tarafından közden keçirilmegen) · **Oflayn:** tam (ağ soravları yoq; menbalar basılğanda açılğan bağlantılardır)

Arayüz tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Sağlam yaşayış içün tam bir rehber; yalıñız bir HTML dosyasında, hesapsız ve közetüvsiz.

**Canlı ilova:** https://chiuta.github.io/SEVA/

![Ekran körüntisi](screenshot.en.png)

## Bu nedir

SEVA — uyqu, sirkadiyan ritm, nefes, beslenüv, areket, toparlanuv, duruş, farkındalıq, stres, gündelik tutuv ve adetler aqqında, amelî aletlerle bir arada interaktiv ansiklopediyadır (8 tilde). İlova özünüñ tibbiy yaki psihologik ayırlanıñ yerini tutmağanını, teşhis yaki tedavi degil, kırma materialı ve özünü közetüv aletlerini teklif etkenini bildirir.

**Tiller:** barlıq uzun metinler (bölümler, kirişüv, notlar, tarih: taqriben 43 000 işaret), luğat ve imtihan bankası (226 satır) 8 tilde mevcuttır; hususiy adlar, til adları ve sitatalar/standart adları ne ise öyle qalır. Tercimeler avtomatiktir ve ana tilini bilgenler tarafından tasdıqlanmağan; **barlıq sağlıq malümatı (nefes, uyqu, beslenüv, areket, stres, buhran menbaları, imtihan, luğat) mutehassıs közden keçirüvine muhtacdır**; ilova tibbiy yaki psihologik ayırlanıñ yerini tutmay.

## İmkânlar

Malümat nomeralı bölümlerge ayrılğandır (yan menü, mobilde ☰):

- Yönelüv: Ana saife, Tarih ve ilim.
- Beden ritmleri: Sirkadiyan ritm (SVG ile çizilgen interaktiv ciftet), Uyqu, Nefes.
- Beden: Beslenüv ve suvlanuv, Areket ve talim, Toparlanuv, Duruş ve ergonomika.
- Aqıl: Farkındalıq ve meditatsiya, Stres ve tenzimlenüv, Gündelik ve adetler.
- Kündelik amel: Muvazeneli bir kün, Sağlıq çantası, Esaplayıcılar ve aletler, Meydan oqumalar ve maqsatlar.
- Menbalar: Yardımğa muhtac olğanıñızda, Bilgi imtihanı (tamamlama şehadetnamesi ile), A–Z luğat.
- Bakış: Panel ve nümuneler.
- Yan çubuqta oqumağa raatlıq: metin ölçüsi (A−/A+, 100–150%), "Oqulışlı metin" (arttırılğan aralıqlı, serifsiz yazı şekli) ve yüksek "Zıtlıq"; sistema talap etse, yüksek zıtlıq özünden-özü işleyt (`prefers-contrast: more`). Sazlamalar yalıñız seans devamında bardır (brauzerde bir şey saqlanmay).
- Başlanğıç tema sistema tercihine uyğundır (`prefers-color-scheme`); `/` qısqa yolu odağını umumiy qıdıruvğa köçirir.
- Umumiy qıdıruv, Kündüz/Gece teması, "künniñ devri" köstergisi, cari bölümniñ basması, "Dosyanıñ bütünligini tekşer" (yüklengen vaqıttaki DOM'nıñ SHA-256 ozeti), "Dosya neden terkip etilgen" ve "Hata bildir" (GitHub bağlantısı).
- "🔊 Cari bölümni tıñla" (yan çubuq): açıq bölümni brauzerniñ söz sintezi (`speechSynthesis`, til `ro-RO`) vastasınen yuqarı sesle oqur; sıfat sistemada qurulğan seslerge bağlıdır; brauzer bunı bermese, töymecik gizlenir; ekinci basuvda yaki bölüm deñişkende toqtar. İlovadan ağ soravı yapılmay.
- Gündelik, şahsiy notlar, aralıqlı tekrarlama ilerleyişi ve şehadetname JSON dosyaları olaraq çıqarılıp/alınıp olur.

## Uyqu ve ritm gündeligi (v2.0.0)

§11'de gündelik yatma vaqtı, uyanma vaqtı ve kündüzgi quvet (1–5) ile tolulanır. Vaqıtlı yazılardan SEVA yerinde ortaça devamlılıqnı, yatma vaqtınıñ muntazamlığını, afta soñu ile afta qalğanı arasındaki sürüşüvni ve (6+ yazı ile) uzunraq ve qısqaraq gecelerden soñ quvetni esaplay, soñra ögünden tüşken rehber bölümlerine yollay. Bunlar öz malümatıñızdan alınğan, qaba eşikli tasvirleyici nümunelerdir: teşhis degildir. Malümat yalıñız hafızada qala (bütün gündelik kibi) ve `seva-jurnal.json` olaraq çıqarıla/alına.

## Yañı imkânlar (v1.4.0, 2026 senesi oktâbirniñ 14-i)

Bu versiyada yañı oquv imkânları yoq: **aralıqlı tekrarlama evelden bardır** (§17 Bilgi imtihanı, "Rejim: Aralıqlı tekrarlama", sadeleştirilgen SM-2, ilerleyişni çıqaruv/alıv ile) ve eki ketirilmedi. Yalıñız qoşulğan şey — aşağıdaki aletler tomudır.

### Şeffaflıq ve yedekleme (fff-kit)

Köstergen versiyağa (`v 1.4.0 · 2026-10-14`) bir basuv (yaki Enter) "Şeffaflıq" penceresini açar: beyan etilgen ağ sunucıları (0 haricî soravı), ölçülerinen yerel saqlav açqıçları, qullanılğan API'ler, dosyanıñ ölçüsi ve SHA-256 ozeti (indirilgen dosya içün tekşergici ile) ve ilova malümatınıñ bir `.fff.json` dosyasına **yedegi** (isteğe köre parol ile şifrelengen, AES-GCM 256 / PBKDF2; parolni tiklep olmaz), tasdıqnen alıv ve ilova malümatınıñ silinüvi. Tom (`fff-kit`, modüller: core, label, bundle) `index.html` içine yapıştırılğandır, ağ soravı yapmay ve mevcut malümatnı deñiştirmey; onsız da ilova eyni türlü işley. SEVA `localStorage` qullanmay, onıñ içün tomnıñ yedegi (deyerli) boş olır; imtihan ilerleyişi "Exportă progresul" (İlerleyişni çıqar) vastasınen çıqarılabilir qala. Tomnıñ metinleri 8 tildedir (ro, en, fr, it, es, pt, hu, de); **fr/it/es/pt/hu/de tercimeleri avtomatiktir ve ana tilini bilgenler tarafından tekşerilmegen**. İlovanıñ öz arayüzü ve malümatı da 8 tilde mevcuttır (yuqarıdaki til notuna baqıñız); malümat tercimeleri avtomatiktir ve ana tilini bilgenler tarafından tasdıqlanmağan.

## Qullanıcı rehberi

1. Yan menüden (telefonda ☰) yaki umumiy qıdıruvdan (⌕) gezinñiz.
2. Temanı "☾ Noapte" (Gece) / "☀ Zi" (Kündüz) ile deñiştiriñiz.
3. İnteraktiv bölümlerni (sirkadiyan ciftet, nefes talimleri, esaplayıcılar, BOLT sınavı ve ilh.) toğrudan saifede qullanıñız.
4. §11 Gündelik ve adetler'de: gündelik saife açıq olğan müddette yalıñız hafızada yaşay ve yañıdan yüklegende yoq ola. Onı `seva-jurnal.json` olaraq saqlamaq içün "💾 Exportă jurnalul (.json)" (Gündeligni çıqar (.json)), keleçek ziyarette yañıdan yüklemek içün "📂 Importă" (Al) töymecigine basıñız ("Distribuie fișierul" (Dosyanı paylaş) da bar).
5. Notlar (`seva-notite.json`) ve aralıqlı tekrarlama ilerleyişi (`seva-repetitie-spatiata.json`) da "💾 Exportă (.json)" ve "💾 Exportă progresul" vastasınen saqlana, "📂 Importă" / "📂 Importă progresul" vastasınen yañıdan yüklene.
6. §17 Bilgi imtihanında şehadetname içün adnı yazıñız ve "Generează certificat" (Şehadetname yarat) töymecigine basıñız; şehadetname `seva-certificat.json` olaraq ine.
7. "Printează secțiunea curentă" (Cari bölümni bas) açıq bölümni basa.

## Mahremlik ve ağ

- İlova localStorage, sessionStorage yaki cookie'lerni qullanmağanını açıq bildire; kodda olarğa hiç bir çağırım yoq. Hal, özüñiz çıqarğan dosyalardan ğayrı, yañıdan yüklegenge qadar yalıñız hafızada bar.
- Hiç bir ağ soravı yapmay (`fetch`, CDN yaki haricî skriptler yoq). Yalıñız basılğanda açılğan bağlantılar bar: mentalhealthforromania.org, findahelpline.com, antisuicid.ro, who.int, sleepfoundation.org, github.com (hata bildirüvi), trom.tf ve chiuta.github.io.

## Yerinde / oflayn çalıştıruv

`index.html` dosyasını indiriñiz ve brauzerde açıñız; internet kerekmey (haricî bağlantılar yalıñız basılğanda açıla).

## Bölüm başına menbalar ve közden keçirüv tarihi (2.0.1, 2026-10-27)

- 20 bölümniñ er biri endi bir **"Menbalar ve közden keçirüv"** bloku ile bite (8 til). Menbalar yalıñız **2026-10-27 künü webde tekşerilgenler**dir: DST (DST Nizamnamesi; "Sağlam beslenüv" malümat varaqası; cismaniy faaliyet ve areketsiz yaşayış aqqında DST rehberleri; "Doing What Matters in Times of Stress"), AASM/SRS (Watson ve ben., 2015, büyüklerniñ uyqu devamlılığı), 2017 Nobel mükâfatı (sirkadiyan ritm), Selye (1936, *Nature*), Kabat-Zinn (1982) ve Lally ve ben. (2010, adet teşekkülü). Menbalar **umumiy zemin bere ve bölümdeki er bir cümleni qaplamay**.
- Tekşerilgen menbası olmağan bölümler (nefes, toparlanuv, duruş, muvazeneli bir kün, sağlıq çantası, esaplayıcılar, meydan oqumalar, imtihan, luğat) açıq bir **"Menbalar: tamamlanır"** yazısını köstere; panel öz malümatıñızdan alınğan olaraq işaretlengendir. **Hiç bir menba uydurılmağan.**
- **Tarih:** "Menba cetveliniñ soñki yañartuvı: 2026-10-27" **yalıñız bu cetvellerniñ qoşulğanını** tarihleyt. **Mutehassıs tarafından malümat közden keçirüvi yoq** ve ilova bunı er blokta ayta.
- **Tekşerilmeli (ilovada işaretlengen):** Uyqu bölümi "7–9 saat" bere, amma kösterilgen menba (Watson ve ben., 2015) "7 saat yaki daha çoq" tevsiye ete. "Yardımğa muhtac olğanıñızda" bölümindeki nomeralar ve cedveller bu yañartuvda yañıdan tekşerilmedi.
- Sağlıq malümatınıñ metni deñiştirilmedi. Menbalar yalıñız basılğanda açılğan bağlantılardır; ilova hâlâ ağ soravı yapmay.

## Dört bölüm içün tamamlanğan menbalar (2.1.0, 2026-10-27)

- **Nefes:** NHS, "Breathing exercises for stress" (nhs.uk; saifeniñ özüne köre soñki közden keçirüv 2026 senesi iyunniñ 12-si). **Toparlanuv:** NHS inform (İskoçiya), "Pain and injuries after exercise" (saifeniñ soñki yañartuvı 2024 senesi aprelniñ 29-ı). **Duruş** ve **Muvazeneli bir kün:** Bull F.C. ve ben. (2020), cismaniy faaliyet ve areketsiz yaşayış aqqında DST 2020 rehberleri, *Br J Sports Med* 54(24):1451–1462 (doi:10.1136/bjsports-2020-102955), ve Amerikan Oftalmologiya Akademiyasınıñ "Eye Strain and Sleepy Eyes: How to Prevent Eye Discomfort" saifesi (2023 senesi mayısnıñ 5-inde neşir etilgen; 20-20-20 qaidesi). Hepsi 2026-10-27 künü webde açılğan.
- Er blok **menbanıñ neni qaplamağanını** 8 tilge tercime etilgen olaraq bildire (fr/it/es/pt/de/hu: maşina tercimesi). Misaller: nefes menbası yalıñız yavaş qarın nefesini tasvirley (aletteki nümuneleri, vagus sinirini, CO2 yaki HRV'ni degil); toparlanuv menbası adet üzre adalenıñ ağrısı 2–5 künde toqtağanını ayta ve birqaç kün beklemegi tevsiye ete, bu ise bölümniñ "yeñil areket tam raatlıqtan daha çoq yardım ete" cümlesini **tasdıqlamay** ("tekşerilmeli" olaraq işaretlengen); DST menbası areketsiz vaqıtnı azaltmanı tevsiye ete, amma eşik tayin etmek içün delilleriñ kâfi olmağanını ayta, onıñ içün "er 30–60 daqiqada bir" aralar menbasızdır.
- **Hâlâ "Menbalar: tamamlanır":** sağlıq çantası, esaplayıcılar, meydan oqumalar, imtihan, luğat (malümatlarına uyğun salâhiyetli menba tapılmadı). **Mutehassıs malümat közden keçirüvi yoq** — er blokta hâlâ "yapılmağan". Sağlıq metniniñ malümatı deñiştirilmedi.
- Sınavlar: `tests/sources.test.mjs` (68 tekşerüv: yalıñız tekşerilgen cetveldeki URL'ler, 8 tilde tercime etilgen işaretler, qalğan bölümlerniñ hâlâ işaretli olması).

## Tarih / Deñişiklikler jurnalı

### 2.1.0 — 2026-10-27 (evelki: 2.0.1)

Nefes, toparlanuv, duruş ve muvazeneli bir kün içün açıq qaplav işaretleri ile menbalar qoşuldı (NHS, NHS inform, DST 2020, AAO); beş bölüm "tamamlanır" olaraq qala; malümat deñişmedi.

### 2.0.1 — 2026-10-27 (evelki: 2.0.0)

Er bölümde "Menbalar ve közden keçirüv" bloku (yalıñız tekşerilgen menbalar; aksi alda "tamamlanır"); malümat deñişmedi.

### 2.0.0 — 2026-10-26

- Uyqu ve ritm gündeligi: yatma, uyanma, quvet; yerel nümuneler ve rehberge bağlantılar; sınavlar `tests/sleep.test.mjs` içinde.

### 1.6.9 — 2026-10-23

- Sensorlı cihazlarda eñ az 44 px tutuv maqsatları (`pointer:coarse`); masaüstü deñişmedi.

### 1.6.7 — 2026-10-22

fff-kit 1.1.4: tutuv maqsatları ve eñ az metin ölçüsi; tutuv maqsatları ve metin ölçüsi düzeltildi.

### 1.6.6 — 2026-10-22
- Erişilebilirlik: qıdıruv sahası endi gece ve kündüz temalarında açıq bir odaq çemberini köstere (eñ az 3:1 zıtlıq).

### 1.6.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 tekrarlama, clickjacking'ge qarşı qorçalav

### 1.6.4 — 2026-10-22
- Erişilebilirlik: saifede tam bir H1 (ana saife serlevası endi 1-nci daraca olaraq bildirilgen 2-nci daraca ögedir; körünüş deñişmedi).
- Mobil: bütün metin eñ az 12 px'ke köterildi; ayaq bağlantıları ve menba bağlantıları daha büyük basuv sahasına saip.

### 1.6.3 — 2026-10-22
- Tercime düzeltmesi: şeffaflıq panelindeki tasvir (ve ad) endi arayüz tilini taqip ete.

### 1.6.2 — 2026-10-22
- Tercime düzeltmeleri: saife serlevası ve meta etiketleri arayüz tilini taqip ete; metin sahalarınıñ yer tutuvcıları ve etiketleri tercime etildi; ayrı turğan bir romence söz çıqarıldı.

### 2026-10-19 (v1.6.1)
- Barlıq uzun metinler, luğat ve imtihan bankası en, fr, it, es, pt, de, hu tillerine tercime etildi (683 yañı luğat satırı); "uzun metinler romence qala" satırı çıqarıldı. Sağlıq malümatı mutehassıs közden keçirüvine muhtacdır.

### 2026 senesi oktâbirniñ 19-ı (v1.5.0)
- `#sec=<id>[&from=<slug>]` adresi mevcut bir bölümni toğrudan açar (bilinmegen kimlik közge alınmay). Malümat deñişmedi.

### 2026 senesi oktâbirniñ 14-i (v1.4.0)
- fff-kit: "Şeffaflıq" penceresi ve birleşken yedekleme. Malümat ve aralıqlı tekrarlama deñişmedi.

### 2026 senesi oktâbirniñ 12-si (v1.3.4)
- 1.3.4 — 2026-10-12: versiya ve soñki yañartuv tarihı ilovada kösterile

### 2026 senesi oktâbirniñ 11-i (v1.3.3)
- Yañı imkân: "Cari bölümni tıñla" (yuqarı sesle oquv, taqlit etilgen sintez ile tekşerildi: başlav, toqtatuv, bölüm deñişüvi, bitiş).
- Yan çubuq ayağındaki bağlantılar ve töymecikler içün daha büyük tutuv maqsatları.

### 2026 senesi oktâbirniñ 11-i (v1.3.2)
- Oqumağa raatlıq (metin ölçüsi, oqulışlı metin, yüksek zıtlıq), sistema tercihine uyğun başlanğıç tema, `/` qısqa yolu, `forced-colors` destegi.
- Ayaq aletler çubuğınıñ yerleşimi düzeltildi (bildir/bas/bütünlik bağlantıları bir sırağa sıqışa edi); sirkadiyan ciftetler dar ekranlarda kiçilir.
- CSP: `'unsafe-inline'` yerine ozet (hash) ile `script-src`.
- Ekran körüntisi yañartıldı.

### 2026 senesi oktâbirniñ 11-i (v1.3.1)
- Umumiy qıdıruv ve luğat endi diakritik işaretlerni közge almay ("meditatie" "meditație" tapa).
- Erişilebilirlik: <header> olaraq mobil üst çubuq, serlevalar sırası düzeltildi (axe: 0 ihlâl).
- Qatıy bir CSP qoşuldı (ağ bağlantısı yoq); ilova içi versiya 1.3.1.

## Lisenziya

MIT — `LICENSE` dosyasına baqıñız. © 2026 Alexandru-Ionuț Chiuță (Alexio). Dosyağa qoşulğan üçünci taraf kütüphaneleri öz lisenziyalarını saqlay.

## Müellif

Alexio — Alexandru-Ionuț Chiuță, bağlantı: alexio@trom.tf

## İngilizce hulâsa

SEVA — sağlam yaşayış aqqında yalıñız bir dosyalı, 8 tilli ansiklopediyadır: sirkadiyan ritm, uyqu, nefes, beslenüv, areket, toparlanuv, duruş, farkındalıq, stres, adetler; esaplayıcılar, bir gündelik, tamamlama şehadetnamesi ile bilgi imtihanı ve bir luğat ile. Tibbiy tevsiye degildir. Oqumağa raatlıq tercihleri bar (metin ölçüsi, oqulışlı yazı şekli, yüksek zıtlıq; yalıñız seans). Brauzerde bir şey saqlamay (gündelik, notlar ve ilerleyiş JSON olaraq çıqarıla/alına) ve ağ soravı yapmay.

## Teftiş

Teftiş: 2026-10-10 — tekşerildi: 0 JS hatası, 0 ağ soravı, 0 localStorage/sessionStorage/cookie qullanuvı; axe (WCAG 2.1 AA) bütün bölümlerde, gece temasında, kündüz temasında ve mobilde işletildi, zıtlıq düzeltmelerinden soñ cidiy/kritik ihlâl yoq. Sağlıq malümatı bilgilendirici olıp tibbiy cehetten tasdıqlanmağandır; Antisuicid TelVerde hattınıñ nomerası (0800 801 200) ve cedveli operator tarafından deñiştirilip olur.
