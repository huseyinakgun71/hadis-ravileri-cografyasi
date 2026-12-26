# Hadis Râvileri Coğrafyası Veri Tabanı

**T.C. Ondokuz Mayıs Üniversitesi — Bilimsel Araştırma Projeleri Koordinasyon Birimi**

**Proje No:** `PYO.ILH.1908.22.004`

Zehebî'nin *Tezkiretü'l-huffâz* adlı eserindeki ilk 10 tabakada yer alan 702 hadis hâfızının (Nesâî dâhil) yaşadıkları şehirleri, *er-rihle fî talebi'l-hadîs* yolculuklarını ve bölgelerarası hoca-talebe rivayet ağını inceleyen açık erişimli dijital beşerî bilimler (Digital Humanities) web uygulaması ve veri tabanıdır.

## Proje Özeti

Hadis ilmi açısından râvilerin yaşadıkları ve yolculuk yaptıkları şehir ve yerleşimleri bilmek büyük önem taşır. Bu veriler, râvilerin naklettikleri hadislerin tedavül ettiği coğrafyayı, rivayet farklılıklarını ve hadislere etki edebilecek kültürel/sosyal bağlamı tespit etmeye yardımcı olur.

Bu çalışma kapsamında klasik biyografi eserleri, tarih kitapları, *el-Mektebetü'ş-Şâmile* ve *Cevâmiu'l-kelim* dijital kaynakları taranarak elde edilen veriler yapılandırılmış MS Excel ortamına aktarılmış ve etkileşimli web arayüzüne dönüştürülmüştür.

### Abstract

For the science of hadith, it is important to know the cities and settlements where the narrators lived and travelled. Determining these locations provides insight into the geography where hadiths circulated, as well as narration differences and cultural or social influences. This project extracts and structures geographical, biographical, and teacher–student transmission data for 702 hadith narrators across the first 10 generations (*tabaqât*, up to al-Nasâ'î) of al-Dhahabî's *Tazkirat al-Huffâz* into an accessible web database for researchers and students. Teacher–student transmission records are scoped to at most the top 10 most-transmitted teachers per narrator, and initially incomplete teacher counts, along with certain errors and omissions, were subsequently corrected and completed after the project and integrated into the database.

## Veri Seti Özeti

| Gösterge | Değer | 
| ----- | ----- | 
| **Kapsam** | *Tezkiretü'l-huffâz* 1–10. Tabaka (Nesâî'ye kadar) | 
| **İşlenen Râvi Sayısı** | 702 râvi | 
| **Farklı Belde / Şehir** | 152 yerleşim ve bölge | 
| **Hoca–Talebe Bağlantısı** | 6.922 kayıt (râvi başına en fazla ilk 10 hoca; proje sonrası tamamlanmış güncel veri) | 
| **İlk 10 Hocadan Rivayet** | 313.647 (*Cevâmiu'l-kelim*, tekrarsız; 6.922 hoca–talebe bağlantısının toplamı) |
| **Sahâbenin Toplam Rivayeti** | 21.493 (1. tabaka, 23 sahâbî; Bakî b. Mahled, tekrarlarıyla / *Hadis Rivayet Coğrafyası*) | 

### Tabakalara Göre Râvi Dağılımı

| Tabaka | Dönem / Tanım | Râvi Sayısı | 
| ----- | ----- | ----- | 
| 1 | Sahâbe Kuşağı | 23 | 
| 2 | Büyük Tâbiîn | 42 | 
| 3 | Orta Tâbiîn | 30 | 
| 4 | Küçük Tâbiîn | 58 | 
| 5 | Etbâu't-Tâbiîn I | 78 | 
| 6 | Etbâu't-Tâbiîn II | 81 | 
| 7 | H. 2. Asır Sonu (Bağdat'ın yükselişi) | 106 | 
| 8 | Büyük Hâfızlar (en yoğun tabaka) | 128 | 
| 9 | H. 3. Asır Ortası (Horasan'ın öne çıkışı) | 98 | 
| 10 | Nesâî'ye Kadar (Horasan/Mâverâünnehir ve Kurtuba) | 58 | 

### Metodoloji Notu: İlk 10 Hoca Sınırı ve Sahâbe Verileri

* **Neden En Fazla 10 Hoca?** Râvilerin bütün hocalarını tek tek işlemek yerine *Cevâmiu'l-kelim* verilerine göre en çok rivayet aldıkları **ilk 10 hoca** esas alınmıştır. Bu sınırlandırma, modüler Excel ve veri tabanı yapısını koruyarak her râvinin ana rivayet omurgasını ve bölgelerarası bilgi akış yönünü standart ve karşılaştırılabilir biçimde ortaya koymak amacıyla uygulanmıştır. Projenin ilk aşamasında eksik kalan râvi hoca sayıları ile birlikte tespit edilen bazı hata ve eksikler **proje sonrasında düzeltilip tamamlanarak** güncel veri tabanına işlenmiştir (toplam bağlantı sayısı 4.655'ten 6.922'ye yükselmiştir).

* **Rivayet Sayıları Neyi Gösterir?** 2–10. tabakalarda gösterilen sayı, râvinin bütün rivayetlerinin toplamı değil, listelenen en fazla 10 hocasından tekrarsız rivayetlerinin toplamıdır. Aynı hadis birden çok hocadan alınmışsa her hoca için ayrı sayılır. 1. tabakada ise sahâbînin tekrarlarıyla toplam rivayet sayısı verilir. Bu iki ölçü birbiriyle karşılaştırılamaz.

* **Sahâbe Kuşağı (1. Tabaka):** 23 sahâbînin tekrarlarıyla toplam rivayet sayıları Hüseyin Akgün'ün *Hadis Rivayet Coğrafyası* (2. Baskı, EK-1) çalışmasındaki Bakî b. Mahled ve Ahmed b. Hanbel verilerinden aktarılmış, sahâbenin birbirinden yaptığı rivayetlere dair hoca kayıtları da proje sonrası güncellemeyle tabloya eklenmiştir.

## Web Uygulaması Özellikleri

Tek dosyalı (`index.html`) ve sunucu gerektirmeyen uygulama, Türkçe/İngilizce arayüz seçeneğiyle şu beş ana modülden oluşur:

1. **Veri Tabanı (702 Râvi):** Türkçe ve Arapça isim, tabaka (1–10), nisbet şehri, gidilen belde ve hoca adına göre anlık arama/filtreleme (arama kapsamı: tümü, yalnızca râvi veya yalnızca hocalar); tabaka sırası, rivayet kaydı, belde ziyareti veya alfabeye göre sıralama; doğum/vefat tarihi, hocaları ve rivayet sayılarını gösteren detaylı râvi profil penceresi; bir râviden rivayet alan hâfızları gösteren ters talebe araması; künye kopyalama ve filtrelenmiş sonuçları, rivayet sayısının hangi ölçüye dayandığını belirten sütunla birlikte CSV olarak dışa aktarma.

2. **Coğrafi Atlas:** Endülüs'ten (Kurtuba) Mâverâünnehir'e (Buhârâ, Belh, Merv) uzanan etkileşimli vektör harita üzerinde 21 temel ilim merkezi, nisbet edilen râvi veya ziyaret/rihle yoğunluğu göstergesi, tabaka süzgeci, şehirler arası rivayet/rihle yayları ve tabakalar arası tarihsel kayışı gösteren animasyonlu zaman çizelgesi ("Tabakaları Oynat").

3. **Analiz & Grafikler:** Tabaka dağılımı, bölgelerin tarihsel ağırlık merkezi kayması (Hicaz → Irak → Horasan/Mâverâünnehir), en çok nisbet edilen ve ziyaret edilen ilk 12 şehir grafikleri ile en çok rivayet alınan hocalar ve en geniş rihle ağına sahip râviler listesi.

4. **İleri Analiz:** Veriden otomatik çıkarılan temel bulgular ile üç başlıkta ayrıntılı analizler:
   * **Rihle ve hareketlilik:** tabakalara göre hareketlilik tipleri, ortalama belde sayısı ve rihle mesafesi (nisbet şehri ile en uzak belde arasındaki kuş uçuşu mesafe), bölgeden bölgeye rihle matrisi ve en uzun rihleler.
   * **Hoca-talebe rivayet ağı:** bölgelerarası rivayet akışı matrisi, yerel hocadan rivayet oranı, baş hocaya bağlılık (rivayet yoğunlaşması), en yoğun şehirlerarası rivayet hatları ve köprü âlimler.
   * **Zaman ve rivayet hacmi:** vefat tarihlerinin bölgelere göre dağılımı (Hicrî 20 yıllık dilimler), tabakaların zaman aralığı, rivayet hacminin bölgelere göre payı, rihle ile rivayet hacmi arasındaki ilişki, rivayet hacmi dağılımı ve tabaka özet tablosu.

5. **Proje & Bulgular:** Türkçe/İngilizce özet, proje künyesi, gereç ve yöntem notları (719 yerine 702 râvi bulgusu ve âmâ râvilerin rihle kısıtı dâhil), tabaka tabaka tarihsel değerlendirmeler ve kaynakça.

**Teknik not:** Veriler (`RAW_DATA`), Chart.js (v4.4.1) ve simgeler (Lucide) dosyanın içine gömülüdür. Yalnızca yazı tipleri Google Fonts'tan yüklenir; internet bağlantısı yoksa tarayıcının varsayılan yazı tipleri kullanılır. Râvi verisi, projenin Excel çalışma dosyasından (*TEZKİRE 1-10. TABAKA RİCÂLİ - 2.xlsx*) aktarılmıştır. Web arayüzü ve veri görselleştirme Google Gemini desteğiyle geliştirilmiştir.

## Proje Künyesi

| Alan | Bilgi |
| ----- | ----- |
| **Kurum ve birim** | T.C. Ondokuz Mayıs Üniversitesi — İlahiyat Fakültesi / Temel İslam Bilimleri Bölümü |
| **Proje türü** | 1908 – Çağrılı Projeler (disiplinler arası, BAP destekli) |
| **Başlama – tamamlanma** | 02.01.2023 – 30.11.2023 (9 ay) |
| **Durum** | Tamamlandı |

## GitHub Pages Üzerinde Yayınlama

Bu proje harici sunucu veya derleme adımı gerektirmez:

1. Uygulama dosyasının adını **`index.html`** olarak kaydedip bu deponun kök dizinine yükleyin.

2. GitHub'da **Settings → Pages** bölümüne gidin.

3. **Source** olarak **Deploy from a branch**, dal olarak **`main`** ve klasör olarak **`/ (root)`** seçip **Save** düğmesine tıklayın.

4. Birkaç dakika içinde siteniz `https://<kullanici-adiniz>.github.io/<depo-adi>/` adresinde yayına alınacaktır.

## Araştırma Ekibi

* **Prof. Dr. Hüseyin AKGÜN** — Proje Yürütücüsü (Ondokuz Mayıs Üniversitesi)

* **Arş. Gör. Reha ELÇİ** — Araştırmacı

* **Muhammet Fatih DEMİRTÜRK** — Araştırmacı (Doktora Öğrencisi)

## Kaynakça

* Akgün, Hüseyin, *Hadis Rivayet Coğrafyası*, İstanbul: İfav, 2. Baskı, 2023.

* Akgün, Hüseyin, *Sahâbe Coğrafyası*, Gece Kitaplığı, 2015.

* Belâzürî, Ahmed b. Yahya, *Fütûhu'l-büldân*, Beyrut: Dâru ve Mektebetü'l-Hilâl, 1988.

* Hatîb, Ebû Bekir Ahmed b. Ali el-Bağdâdî, *er-Rihle fî talebi'l-hadîs*, thk. Nureddin Itr, Beyrut: Dâru'l-Kütübi'l-İlmiyye, 1975.

* Hatîb, Ebû Bekir Ahmed b. Ali el-Bağdâdî, *Târihu Bağdâd*, thk. Beşşâr Avvâd Ma'rûf, Beyrut: Dâru'l-Garbi'l-İslâmî, 1422/2002.

* İbn Asâkir, Ali b. el-Hasen, *Târihu Medîneti Dımaşk*, thk. Ömer b. Garâme el-Amravî, Dımaşk: Dâru'l-Fikr, 1995.

* İbn Sa'd, Muhammed b. Sa'd, *et-Tabakâtü'l-kübrâ*, thk. Muhammed Abdülkâdir Atâ, Beyrut: Dâru'l-Kütübi'l-İlmiyye, 1990.

* İbnü'l-Cevzî, Ebu'l-Ferec Cemalüddîn Abdurrahman b. Ali, *el-Mevdûât*, thk. Abdurrahman Muhammed Osman, Medine: Mektebetü's-Selefiyye, 1966.

* Jabali, Fuad, *The Companions of the Prophet: A Study of Geographical Distribution and Political Alignments*, Leiden: Brill, 2003.

* Zehebî, Ebû Abdullah Şemseddîn, *Tezkiretü'l-huffâz*, Beyrut: Dâru'l-Kütübi'l-İlmiyye, 1998.

* **Elektronik Kaynaklar:** Cevâmiu'l-Kelim (`islamweb.net`), El-Mektebetü'ş-Şâmile (`shamela.ws`, ver. Shamela 4).

## Atıf (Citation)

> Akgün, H., Elçi, R., & Demirtürk, M. F. *Hadis Râvileri Coğrafyası Veri Tabanı (Tezkiretü'l-huffâz 1–10. Tabaka)*. T.C. Ondokuz Mayıs Üniversitesi Bilimsel Araştırma Projeleri Koordinasyon Birimi, Proje No: PYO.ILH.1908.22.004, Samsun.

## Lisans ve Kullanım Koşulları

© 2023–2026 Prof. Dr. Hüseyin Akgün, Arş. Gör. Reha Elçi, Muhammet Fatih Demirtürk (T.C. Ondokuz Mayıs Üniversitesi BAP Projesi `PYO.ILH.1908.22.004`).

Bu çalışma ve veri tabanı [**Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**](https://creativecommons.org/licenses/by-nc/4.0/) lisansı altında sunulmaktadır:

* **Serbest:** Verileri ve arayüzü **kaynak göstermek** şartıyla akademik, eğitim amaçlı ve ticari olmayan çalışmalarda paylaşabilir, inceleyebilir ve atıf yapabilirsiniz.

* **Kısıtlı:** Proje sahiplerinin ayrıca yazılı izni olmaksızın ticari amaçla kullanılamaz, satılamaz veya ticari platformlara aktarılamaz. *(Proje raporunda belirtilen `hadisveritabani.info` entegrasyonu özel anlaşma kapsamındadır.)*