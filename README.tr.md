# SEVA — Esenlik Ansiklopedisi

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.3.3 · **Son güncelleme:** 22 Kasım 2026

**Durum:** deneysel (sağlık içeriği bir uzman tarafından gözden geçirilmemiştir) · **Çevrimdışı:** tam (ağ isteği yok; kaynaklar tıklandığında açılan bağlantılardır)

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Esenlik için eksiksiz bir rehber; tek bir HTML dosyasında, hesap ve izleme olmadan.

**Canlı uygulama:** https://chiuta.github.io/SEVA/

![Ekran görüntüsü](screenshot.en.png)

## Nedir

SEVA; uyku, sirkadiyen ritim, nefes, beslenme, hareket, toparlanma, duruş, farkındalık, stres, günlük tutma ve alışkanlıklar hakkında, pratik araçlarla birlikte etkileşimli bir ansiklopedidir (8 dilde). Uygulama, tıbbi veya psikolojik bakımın yerini tutmadığını, tanı veya tedavi değil, başvuru materyali ve kendini gözlemleme araçları sunduğunu belirtir.

**Diller:** tüm uzun metinler (bölümler, giriş, notlar, tarihçe: yaklaşık 43.000 karakter), sözlük ve sınav bankası (226 dizge) 8 dilde mevcuttur; özel adlar, dil adları ve alıntılar/standart adları olduğu gibi kalır. Çeviriler otomatiktir ve anadili konuşanlarca doğrulanmamıştır; **tüm sağlık içeriği (nefes, uyku, beslenme, hareket, stres, kriz kaynakları, sınav, sözlük) uzman incelemesine muhtaçtır**; uygulama tıbbi veya psikolojik bakımın yerini tutmaz.

## Özellikler

İçerik numaralı bölümler halinde düzenlenmiştir (yan menü, mobilde ☰):

- Yönlendirme: Ana sayfa, Tarih ve bilim.
- Beden ritimleri: Sirkadiyen ritim (SVG ile çizilmiş etkileşimli kadran), Uyku, Nefes.
- Beden: Beslenme ve hidrasyon, Hareket ve antrenman, Toparlanma, Duruş ve ergonomi.
- Zihin: Farkındalık ve meditasyon, Stres ve düzenleme, Günlük ve alışkanlıklar.
- Günlük pratik: Dengeli bir gün, Esenlik çantası, Hesaplayıcılar ve araçlar, Meydan okumalar ve hedefler.
- Kaynaklar: Yardıma ihtiyaç duyduğunuzda, Bilgi sınavı (tamamlama sertifikalı), A–Z sözlük.
- Bakış açısı: Gösterge paneli ve örüntüler.
- Kenar çubuğunda okuma konforu: metin boyutu (A−/A+, %100–150), "Okunabilir metin" (artırılmış aralıklı, tırnaksız yazı tipi) ve yüksek "Karşıtlık"; sistem isterse yüksek karşıtlık otomatik olarak etkinleşir (`prefers-contrast: more`). Ayarlar yalnızca oturum boyunca vardır (tarayıcıda hiçbir şey kaydedilmez).
- Başlangıç teması sistem tercihini izler (`prefers-color-scheme`); `/` kısayolu odağı genel aramaya taşır.
- Genel arama, Gündüz/Gece teması, bir "günün evresi" göstergesi, geçerli bölümün yazdırılması, "Dosya bütünlüğünü doğrula" (yükleme anındaki DOM'un SHA-256 özeti), "Dosya neden oluşur" ve "Hata bildir" (GitHub bağlantısı).
- "🔊 Geçerli bölümü dinle" (kenar çubuğu): açık bölümü tarayıcının konuşma sentezi (`speechSynthesis`, dil `ro-RO`) aracılığıyla sesli okur; kalite sistemde yüklü seslere bağlıdır; tarayıcı bunu sağlamıyorsa düğme gizlenir; ikinci basışta veya bölüm değiştiğinde durur. Uygulamadan ağ isteği yapılmaz.
- Günlük, kişisel notlar, aralıklı tekrar ilerlemesi ve sertifika JSON dosyaları olarak dışa/içe aktarılabilir.

## Uyku ve ritim günlüğü (v2.0.0)

§11'de günlük; yatma saati, uyanma saati ve gün içi enerji (1–5) alanlarını kazanır. Saatli kayıtlardan SEVA yerel olarak ortalama süreyi, yatma saati düzenliliğini, hafta sonu ile haftanın geri kalanı arasındaki kaymayı ve (6+ kayıtla) daha uzun ve daha kısa gecelerin ardından enerjiyi hesaplar, ardından ilgili rehber bölümlerine yönlendirir. Bunlar, kaba eşiklerle kendi verilerinizden çıkan betimleyici örüntülerdir: tanı değildir. Veriler yalnızca bellekte kalır (tüm günlük gibi) ve `seva-jurnal.json` olarak dışa/içe aktarılır.

## Yeni özellikler (v1.4.0, 14 Ekim 2026)

Bu sürümde yeni öğrenme özelliği yok: **aralıklı tekrar zaten vardır** (§17 Bilgi sınavı, "Mod: Aralıklı tekrar", basitleştirilmiş SM-2, ilerleme dışa/içe aktarımıyla) ve çoğaltılmamıştır. Tek ekleme aşağıdaki araç takımıdır.

### Şeffaflık ve yedekleme (fff-kit)

Görüntülenen sürüme (`v 1.4.0 · 2026-10-14`) bir tıklama (veya Enter), "Şeffaflık" penceresini açar: bildirilen ağ sunucuları (0 harici istek), boyutlarıyla yerel depolama anahtarları, kullanılan API'ler, dosyanın boyutu ve SHA-256 özeti (indirilmiş bir dosya için doğrulayıcıyla) ve uygulama verilerinin bir `.fff.json` dosyasına **yedeği** (isteğe bağlı olarak bir parolayla şifrelenir, AES-GCM 256 / PBKDF2; parola kurtarılamaz), onaylı içe aktarma ve uygulama verilerinin silinmesi. Takım (`fff-kit`, modüller: core, label, bundle) `index.html` içine yapıştırılmıştır, ağ isteği yapmaz ve mevcut verileri değiştirmez; o olmadan da uygulama aynı şekilde çalışır. SEVA `localStorage` kullanmaz, bu nedenle takımın yedeği (neredeyse) boş olacaktır; sınav ilerlemesi "Exportă progresul" (İlerlemeyi dışa aktar) ile dışa aktarılabilir kalır. Takımın metinleri 8 dildedir (ro, en, fr, it, es, pt, hu, de); **fr/it/es/pt/hu/de çevirileri otomatiktir ve anadili konuşanlarca denetlenmemiştir**. Uygulamanın kendi arayüzü ve içeriği de 8 dilde mevcuttur (üst kısımdaki dil notuna bakın); içerik çevirileri otomatiktir ve anadili konuşanlarca doğrulanmamıştır.

## Kullanım kılavuzu

1. Yan menüden (telefonda ☰) veya genel aramadan (⌕) gezinin.
2. Temayı "☾ Noapte" (Gece) / "☀ Zi" (Gündüz) ile değiştirin.
3. Etkileşimli bölümleri (sirkadiyen kadran, nefes egzersizleri, hesaplayıcılar, BOLT testi vb.) doğrudan sayfada kullanın.
4. §11 Günlük ve alışkanlıklar'da: günlük, sayfa açık olduğu sürece yalnızca bellekte yaşar ve yeniden yüklemede kaybolur. Onu `seva-jurnal.json` olarak kaydetmek için "💾 Exportă jurnalul (.json)" (Günlüğü dışa aktar (.json)), sonraki bir ziyarette yeniden yüklemek için "📂 Importă" (İçe aktar) düğmesine basın ("Distribuie fișierul" (Dosyayı paylaş) de vardır).
5. Notlar (`seva-notite.json`) ve aralıklı tekrar ilerlemesi (`seva-repetitie-spatiata.json`) de "💾 Exportă (.json)" ve "💾 Exportă progresul" ile kaydedilir, "📂 Importă" / "📂 Importă progresul" ile yeniden yüklenir.
6. §17 Bilgi sınavı'nda, sertifika için adı girin ve "Generează certificat" (Sertifika oluştur) düğmesine basın; sertifika `seva-certificat.json` olarak iner.
7. "Printează secțiunea curentă" (Geçerli bölümü yazdır) açık bölümü yazdırır.

## Gizlilik ve ağ

- Uygulama localStorage, sessionStorage veya çerez kullanmadığını açıkça belirtir; kodda bunlara hiçbir çağrı yoktur. Durum, kendi dışa aktardığınız dosyalar dışında, yeniden yüklemeye kadar yalnızca bellekte bulunur.
- Hiçbir ağ isteği yapmaz (`fetch`, CDN veya harici betik yok). Yalnızca tıklandığında açılan bağlantılar içerir: mentalhealthforromania.org, findahelpline.com, antisuicid.ro, who.int, sleepfoundation.org, github.com (hata bildirimi), trom.tf ve chiuta.github.io.

## Yerel olarak / çevrimdışı çalıştırma

`index.html` dosyasını indirin ve bir tarayıcıda açın; internet gerektirmez (harici bağlantılar yalnızca tıklandığında açılır).

## Bölüm başına kaynaklar ve gözden geçirme tarihi (2.0.1, 2026-10-27)

- 20 bölümün her biri artık bir **"Kaynaklar ve gözden geçirme"** bloğuyla sona erer (8 dil). Kaynaklar yalnızca **2026-10-27 tarihinde web'de doğrulanmış** olanlardır: DSÖ (DSÖ Anayasası; "Sağlıklı beslenme" bilgi notu; fiziksel aktivite ve hareketsiz davranışa ilişkin DSÖ kılavuzları; "Doing What Matters in Times of Stress"), AASM/SRS (Watson ve ark., 2015, yetişkin uyku süresi), 2017 Nobel Ödülü (sirkadiyen ritim), Selye (1936, *Nature*), Kabat-Zinn (1982) ve Lally ve ark. (2010, alışkanlık oluşumu). Kaynaklar **genel bağlam sunar ve bölümdeki her ifadeyi kapsamaz**.
- Doğrulanmış kaynağı olmayan bölümler (nefes, toparlanma, duruş, dengeli bir gün, esenlik çantası, hesaplayıcılar, meydan okumalar, sınav, sözlük) açık bir **"Kaynaklar: tamamlanacak"** ibaresi gösterir; gösterge paneli, kendi verilerinizden türetilmiş olarak işaretlenmiştir. **Hiçbir kaynak uydurulmamıştır.**
- **Tarih:** "Kaynak listesinin son güncellemesi: 2026-10-27" **yalnızca bu listelerin eklenmesini** tarihlendirir. **Bir uzman tarafından içerik incelemesi yoktur** ve uygulama bunu her blokta belirtir.
- **Doğrulanacak (uygulamada işaretlenmiştir):** Uyku bölümü "7–9 saat" verir, ancak alıntılanan kaynak (Watson ve ark., 2015) "7 saat veya daha fazla" önerir. "Yardıma ihtiyaç duyduğunuzda" bölümündeki numaralar ve saatler bu güncellemede yeniden denetlenmemiştir.
- Sağlık içeriğinin metni değiştirilmemiştir. Kaynaklar yalnızca tıklandığında açılan bağlantılardır; uygulama hâlâ ağ isteği yapmaz.

## Dört bölüm için tamamlanan kaynaklar (2.1.0, 2026-10-27)

- **Nefes:** NHS, "Breathing exercises for stress" (nhs.uk; sayfanın kendisine göre son inceleme 12 Haziran 2026). **Toparlanma:** NHS inform (İskoçya), "Pain and injuries after exercise" (sayfa son güncelleme 29 Nisan 2024). **Duruş** ve **Dengeli bir gün:** Bull F.C. ve ark. (2020), fiziksel aktivite ve hareketsiz davranışa ilişkin DSÖ 2020 kılavuzları, *Br J Sports Med* 54(24):1451–1462 (doi:10.1136/bjsports-2020-102955) ve Amerikan Oftalmoloji Akademisi'nin "Eye Strain and Sleepy Eyes: How to Prevent Eye Discomfort" sayfası (5 Mayıs 2023'te yayımlandı; 20-20-20 kuralı). Hepsi 2026-10-27 tarihinde web'de açılmıştır.
- Her blok, 8 dile çevrilmiş olarak **kaynağın neyi kapsamadığını** belirtir (fr/it/es/pt/de/hu: makine çevirisi). Örnekler: nefes kaynağı yalnızca yavaş karın nefesini anlatır (araçtaki örüntüleri, vagus sinirini, CO2'yi veya HRV'yi değil); toparlanma kaynağı kas ağrısının genellikle 2–5 gün içinde geçtiğini söyler ve birkaç gün beklemeyi önerir, bu da bölümün "hafif hareket tam dinlenmeden daha çok yardımcı olur" ifadesini **doğrulamaz** ("doğrulanacak" olarak işaretlenmiştir); DSÖ kaynağı hareketsiz süreyi azaltmayı önerir ancak bir eşik belirlemek için kanıtın yetersiz olduğunu söyler, dolayısıyla "her 30–60 dakikada bir" molaların kaynağı yoktur.
- **Hâlâ "Kaynaklar: tamamlanacak":** esenlik çantası, hesaplayıcılar, meydan okumalar, sınav, sözlük (içeriklerine uyan yetkili bir kaynak bulunamadı). **Uzman içerik incelemesi yok** — her blokta hâlâ "yapılmadı". Sağlık metninin içeriği değiştirilmemiştir.
- Testler: `tests/sources.test.mjs` (68 denetim: yalnızca doğrulanmış listedeki URL'ler, 8 dilde çevrilmiş işaretler, kalan bölümlerin hâlâ işaretli olması).

## Tarihçe / Değişiklik günlüğü

### 2.1.0 — 2026-10-27 (önceki: 2.0.1)

Nefes, toparlanma, duruş ve dengeli bir gün için açık kapsam işaretleriyle kaynaklar eklendi (NHS, NHS inform, DSÖ 2020, AAO); beş bölüm "tamamlanacak" olarak kalıyor; içerik değişmedi.

### 2.0.1 — 2026-10-27 (önceki: 2.0.0)

Her bölümde "Kaynaklar ve gözden geçirme" bloğu (yalnızca doğrulanmış kaynaklar; aksi halde "tamamlanacak"); içerik değişmedi.

### 2.0.0 — 2026-10-26

- Uyku ve ritim günlüğü: yatma, uyanma, enerji; yerel örüntüler ve rehbere bağlantılar; testler `tests/sleep.test.mjs` içinde.

### 1.6.9 — 2026-10-23

- Dokunmatik cihazlarda en az 44 px dokunma hedefleri (`pointer:coarse`); masaüstü değişmedi.

### 1.6.7 — 2026-10-22

fff-kit 1.1.4: dokunma hedefleri ve asgari metin boyutu; dokunma hedefleri ve metin boyutu düzeltildi.

### 1.6.6 — 2026-10-22
- Erişilebilirlik: arama alanı artık hem gece hem gündüz temasında net bir odak halkası gösterir (en az 3:1 karşıtlık).

### 1.6.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 yineleme, tıklama hırsızlığına (clickjacking) karşı koruma

### 1.6.4 — 2026-10-22
- Erişilebilirlik: sayfada tam olarak bir H1 (ana sayfa başlığı artık 1. düzey olarak duyurulan 2. düzey bir öğedir; görünüm değişmedi).
- Mobil: tüm metin en az 12 px'e yükseltildi; alt bilgi bağlantıları ve kaynak bağlantıları daha geniş bir dokunma alanına sahip.

### 1.6.3 — 2026-10-22
- Çeviri düzeltmesi: şeffaflık panelindeki açıklama (ve ad) artık arayüz dilini izliyor.

### 1.6.2 — 2026-10-22
- Çeviri düzeltmeleri: sayfa başlığı ve meta etiketleri arayüz dilini izliyor; metin alanlarının yer tutucuları ve etiketleri çevrildi; yalıtılmış bir Romence sözcük kaldırıldı.

### 2026-10-19 (v1.6.1)
- Tüm uzun metinler, sözlük ve sınav bankası en, fr, it, es, pt, de, hu dillerine çevrildi (683 yeni sözlük satırı); "uzun metinler Romence kalır" satırı kaldırıldı. Sağlık içeriği uzman incelemesine muhtaçtır.

### 19 Ekim 2026 (v1.5.0)
- `#sec=<id>[&from=<slug>]` adresi mevcut bir bölümü doğrudan açar (bilinmeyen bir kimlik yok sayılır). İçerik değişmedi.

### 14 Ekim 2026 (v1.4.0)
- fff-kit: "Şeffaflık" penceresi ve birleşik yedekleme. İçerik ve aralıklı tekrar değişmedi.

### 12 Ekim 2026 (v1.3.4)
- 1.3.4 — 2026-10-12: sürüm ve son güncelleme tarihi uygulamada gösteriliyor

### 11 Ekim 2026 (v1.3.3)
- Yeni özellik: "Geçerli bölümü dinle" (sesli okuma, simüle edilmiş sentezle test edildi: başlatma, durdurma, bölüm değişimi, bitiş).
- Kenar çubuğu alt bilgisindeki bağlantılar ve düğmeler için daha büyük dokunma hedefleri.

### 11 Ekim 2026 (v1.3.2)
- Okuma konforu (metin boyutu, okunabilir metin, yüksek karşıtlık), sistem tercihini izleyen başlangıç teması, `/` kısayolu, `forced-colors` desteği.
- Alt bilgi araç çubuğunun yerleşimi düzeltildi (bildir/yazdır/bütünlük bağlantıları tek satıra sıkışıyordu); sirkadiyen kadranlar dar ekranlarda küçülür.
- CSP: `'unsafe-inline'` yerine özet (hash) ile `script-src`.
- Ekran görüntüsü güncellendi.

### 11 Ekim 2026 (v1.3.1)
- Genel arama ve sözlük artık aksan işaretlerini yok sayar ("meditatie" ifadesi "meditație" bulur).
- Erişilebilirlik: <header> olarak mobil üst çubuk, başlık sırası düzeltildi (axe: 0 ihlal).
- Katı bir CSP eklendi (ağ bağlantısı yok); uygulama içi sürüm 1.3.1.

## Lisans

MIT — `LICENSE` dosyasına bakın. © 2026 Alexandru-Ionuț Chiuță (Alexio). Dosyaya dahil edilen üçüncü taraf kütüphaneler kendi lisanslarını korur.

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf

## İngilizce özet

SEVA, esenlik üzerine tek dosyalı, 8 dilli bir ansiklopedidir: sirkadiyen ritim, uyku, nefes, beslenme, hareket, toparlanma, duruş, farkındalık, stres, alışkanlıklar; hesaplayıcılar, bir günlük, tamamlama sertifikalı bir bilgi sınavı ve bir sözlükle birlikte. Tıbbi tavsiye değildir. Okuma konforu seçenekleri vardır (metin boyutu, okunabilir yazı tipi, yüksek karşıtlık; yalnızca oturum). Tarayıcıda hiçbir şey saklamaz (günlük, notlar ve ilerleme JSON olarak dışa/içe aktarılır) ve ağ isteği yapmaz.

## Denetim

Denetim: 2026-10-10 — doğrulandı: 0 JS hatası, 0 ağ isteği, 0 localStorage/sessionStorage/çerez kullanımı; axe (WCAG 2.1 AA) tüm bölümlerde, gece temasında, gündüz temasında ve mobilde çalıştırıldı, karşıtlık düzeltmelerinden sonra ciddi/kritik ihlal yok. Sağlık içeriği bilgilendiricidir ve tıbbi olarak doğrulanmamıştır; Antisuicid TelVerde hattının numarası (0800 801 200) ve çalışma saatleri operatör tarafından değiştirilebilir.
