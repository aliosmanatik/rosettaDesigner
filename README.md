# 🌸 Rosetta Designer

Gitar **rozeta (rosette) halkası** tasarımı için tarayıcıda çalışan, tek dosyalık, bağımlılıksız bir araç.
Düz bir karo (ahşap çıta) matrisi çizersiniz; uygulama bu deseni halka üzerinde tekrar ettirip dairesel koordinatlara sarar ve baskıya hazır, şeffaf zeminli **PNG** olarak dışa aktarır.

> **English (short):** Rosetta Designer is a single-file, dependency-free web app for designing guitar rosette rings. You paint a flat grid of wood-strip tiles for the outer strip, the pattern and the inner strip; the app repeats it around a ring (with a neck gap), previews it with zoom/overlays, and exports a transparent, DPI-tagged PNG. Projects are saved/loaded as `.rosetta.json`. The UI is available in Turkish (default) and English, selectable from the *Language* button.

![Rosetta Designer ekran görüntüsü](rosetta%20designer.jpg)

---

## İçindekiler

1. [Nasıl çalışır?](#nasıl-çalışır)
2. [Çalıştırma](#çalıştırma)
3. [Arayüz ve özellikler](#arayüz-ve-özellikler)
4. [Ölçü hesapları](#ölçü-hesapları)
5. [Renk ve ahşap paleti](#renk-ve-ahşap-paleti)
6. [Resimden desen oluşturma](#resimden-desen-oluşturma)
7. [Geri al / ileri al](#geri-al--ileri-al)
8. [Önizleme](#önizleme)
9. [Dışa aktarma](#dışa-aktarma)
10. [Proje dosyası](#proje-dosyası)
11. [Dil seçimi (Türkçe / English)](#dil-seçimi-türkçe--english)
12. [Klavye ve fare kısayolları](#klavye-ve-fare-kısayolları)
13. [Varsayılan değerler](#varsayılan-değerler)
14. [Bilinen sınırlamalar](#bilinen-sınırlamalar)
15. [Teknik notlar](#teknik-notlar)

---

## Nasıl çalışır?

Gerçek rozetalar, ince ahşap çıtaların bir **a × b matris** halinde birleştirilmesiyle yapılır; bu blok ince dilimler halinde kesilip yan yana dizilince kendini tekrar eden bir desen oluşur. Rosetta Designer bu üretim mantığını taklit eder:

- Üç bölüm vardır: **Dış şerit** (üstte), **Desen** (ortada), **İç şerit** (altta).
- Her bölümün kendi karo matrisi, karo kalınlığı ve yüksekliği vardır.
- Matrisin **satırları** halkanın yarıçap yönüne (üst satır dış kenara bakar), **sütunları** halkanın çevresine karşılık gelir.
- Matris halka boyunca tekrar eder; gitar sapının olduğu yerde ayarlanabilir bir **sap boşluğu** halkayı keser.

## Çalıştırma

Uygulama tek bir HTML dosyasıdır (`index.html`); derleme, sunucu ya da paket yüklemesi gerekmez.

| Yöntem | Adımlar |
|---|---|
| Yerel | `index.html` dosyasını tarayıcıda açın |
| GitHub Pages | https://aliosmanatik.github.io/rosettaDesigner/ |
| Herhangi bir statik sunucu | `index.html` ile birlikte `rosetta designer.png` dosyasını aynı klasöre koyun |

> README'deki ekran görüntüsünün görünmesi için `rosetta designer.png` dosyası `README.md` ile aynı klasörde olmalıdır. Dosya adında boşluk olduğundan, isterseniz `rosetta-designer.png` olarak yeniden adlandırıp README'deki bağlantıyı da güncelleyebilirsiniz.

Modern bir tarayıcı (Chrome, Edge, Firefox, Safari güncel sürümleri) yeterlidir.

## Arayüz ve özellikler

Ekran üç sütundan oluşur: **solda palet**, **ortada tasarım (matrisler)**, **sağda önizleme**. Üstteki çubukta ayar sekmeleri bulunur.

### Üst menü

| Konum | Öğe | Açıklama |
|---|---|---|
| Sol | **Tasarım adı** kutusu | Proje ve dosya adlarında kullanılır |
| Sol | **Halka** | İç çap, dış çap, sap boşluğu, dairesel kaydırma |
| Sol | **Yükseklikler** | Şerit/desen yükseklikleri ve taşma payları |
| Sol | **Dış şerit / İç şerit / Desen** | Her bölümün matris ayarları |
| Orta | **↶ Geri al · n/30 · İleri al ↷** | Son 30 hamle |
| Sağ | **Dil ayarı** | Arayüz dili: Türkçe (varsayılan) / English |
| Sağ | **Önizleme Ayarları** | Izgara, dilim ve kesim çizgileri |
| Sağ | **Dışa aktar** | PNG çıktısı ayarları |
| Sağ | **Proje yükle / Projeyi kaydet** | `.rosetta.json` proje dosyası |

Sekme düğmesine tekrar tıklamak paneli kapatır. Tüm sekme panelleri en yüksek panelin yüksekliğindedir; sekme değiştirince sayfa kaymaz.

### Halka sekmesi

| Alan | Birim | Açıklama |
|---|---|---|
| İç çap | mm | Rozeta halkasının iç çapı (kesim hattı) |
| Dış çap | mm | Rozeta halkasının dış çapı (kesim hattı) |
| Sap boşluğu | ° | Halkanın tepe noktasında (sap yönü) kalan açıklık; halka bu aralıkta birleşmez |
| Dairesel kaydırma | ° | Deseni halka üzerinde döndürür (sap boşluğuna göre) |

### Yükseklikler sekmesi

| Alan | Açıklama |
|---|---|
| Dış şerit / Desen / İç şerit (mm) | Her bölümün halkanın yarıçap yönündeki yüksekliği |
| Dış taşma payı / İç taşma payı (mm) | Kesim çizgisinin dışına taşan pay (kesim payı); **yükseklik hesabına dahil değildir** |

### Şerit ve desen sekmeleri

| Alan | Tür | Açıklama |
|---|---|---|
| Sütun (a) | Giriş | Matris sütun sayısı |
| Satır (b) | Giriş | Matris satır sayısı |
| Yükseklik | Hesaplanan | Yükseklikler sekmesinden gelir |
| Karo ebadı | Hesaplanan | Yükseklik ÷ satır sayısı (karolar karedir) |
| Genişlik | Hesaplanan | Sütun sayısı × karo ebadı (desen tekrar genişliği) |

Her bölümün matris düzenleyicisinde **Doldur**, **Yükle** (resimden desen) ve **Kaydet** (deseni PNG olarak kaydet) düğmeleri vardır. Düğmelerin üzerinde fare 2 saniye durunca açıklamaları görünür.

### Matris boyutu değişince

Satır/sütun sayısı değiştiğinde mevcut desen **yerinde kalır**, germe yapılmaz:

| İşlem | Davranış |
|---|---|
| Satır ekleme/çıkarma | Sırayla alt → üst → alt … (her adımda taraf değişir). Yeni satırlar komşu kenar satırının kopyasıdır |
| Sütun ekleme/çıkarma | Sırayla sağ → sol → sağ … Yeni sütunlar, desen halkada tekrar ettiği için karşı uçtan sarılarak gelir |

## Ölçü hesapları

Yükseklikler halkanın **yarıçap yönündeki** ölçülerdir:

```
Halka genişliği = (Dış çap − İç çap) / 2
Dış şerit + Desen + İç şerit = Halka genişliği
```

Örnek: iç 100 mm, dış 150 mm → halka genişliği 25 mm; şeritler 5 + 5 mm ise desen 15 mm olur.

- Üç yükseklikten **ikisi** girildiğinde üçüncüsü otomatik hesaplanır. Otomatik olan alanın yanında *(otomatik)* yazar.
- Hesaplanan değer, **en son düzenlenen iki değer** korunacak şekilde, en eski düzenlenen alana yazılır.
- İç/dış çap değişince de aynı kural uygulanır.
- Taşma payları bu toplamın dışındadır; şeridin kenar satırı dışa doğru uzatılır.

Karo boyutu şu ilişkilerle hesaplanır:

```
Karo ebadı = Bölüm yüksekliği / Satır sayısı
Desen genişliği = Sütun sayısı × Karo ebadı
```

Örnek (varsayılan desen): yükseklik 12 mm, 20 satır → karo 0,6 mm; 24 sütun → genişlik 14,4 mm.

## Renk ve ahşap paleti

Sol sütunda üstten alta:

| Bölüm | İçerik | Düzenlenebilir mi? |
|---|---|---|
| **Seçili renk** | Seçili rengin, uygulanan ahşap deseniyle büyük önizlemesi | Boyalı renk seçiliyse tıklayınca renk seçici açılır |
| **Sabit** | Şeffaf, Beyaz, Siyah | Hayır |
| **Boyalı** (6) | Pembe, Kırmızı, Sarı, Yeşil, Mavi, Mor | Evet |
| **Ahşap** (12) | Abanoz, Gül ağacı, Ceviz, Maun, Padauk, Kiraz, Meşe, Zeytin, Şimşir, Akçaağaç, Ladin, Holly | Hayır (renk sabit); seçilince ilgili ahşap deseni otomatik uygulanır |
| **Ahşap deseni** | Desensiz, Ceviz, Maun, Kiraz, Meşe, Akçaağaç, Abanoz, Gül ağacı, Ladin, Zebrano | Seçili renk için damar değişir ya da *Desensiz* ile kaldırılır |

Ahşap damarları matematiksel olarak üretilen yaklaşık dokulardır; önizlemede ve PNG çıktısında görünür, matris düzenleyicide karolar düz renk olarak gösterilir.

## Resimden desen oluşturma

Bir bölümde **Yükle**'ye basıp resim seçince bir ara pencere açılır:

| Kontrol | Açıklama |
|---|---|
| Çerçeve | Matrisin tamamıdır; çerçevenin içi desen olur |
| Sürükleme | Resmi çerçeve içinde kaydırır |
| **Yakınlaştır** | %10 – %500; fare tekerleği ile de yapılır |
| **Yatay / Dikey germe** | %25 – %300; resmi uzatıp kısaltır |
| **Döndür** | −180° … 180° ve ↺ 90° / ↻ 90° düğmeleri |
| **Sıfırla** | Ayarları başlangıca döndürür |
| **Palete çevrilmiş önizleme** | Sonucu gerçek palet renkleriyle gösterir |
| **Uygula / İptal** | Onayda resmin son hâli matrise yazılır (geri alınabilir) |

Resim, hücre sayısına göre küçültülür ve her hücre paletteki **en yakın renge** (şeffaf pikseller boş hücreye) çevrilir. **Kaydet** düğmesiyle kaydedilen desen PNG'sini aynı pencerede tekrar açabilirsiniz. Onayladığınız resim, önizleme penceresindeki **Desen / Dış şerit / İç şerit** sekmelerinde palete çevrilmemiş hâliyle de görüntülenir.

## Geri al / ileri al

- Son **30 hamle** geri alınabilir; düğme yanındaki sayaç geri alınabilir adım sayısını gösterir.
- Bir boyama darbesi (fareyi basılı tutarak çizmek), Doldur, boyut değişikliği ve resimden desen **tek hamle** sayılır.
- Geri alma sonrasında yeni bir işlem yapılınca ileri alma geçmişi silinir.

## Önizleme

Sağda sabit boyutlu bir pencere vardır; üstündeki sekmelerle iki görünüm arasında geçilir:

| Sekme | Konum | İçerik |
|---|---|---|
| **Tasarım önizleme** | Solda (varsayılan) | Halkanın tamamı; ortadaki **sap yönü ▲** işareti sapın yukarıda olduğunu gösterir |
| **Desen / Dış şerit / İç şerit** | Sağda | O bölüme **Yükle** ile eklenen resmin, resim penceresinde ayarlandıktan (ölçeklenip döndürüldükten ve kırpıldıktan) sonraki, **palet renklerine çevrilmemiş** hâli. Böylece tasarım yaparken özgün resmi de görebilirsiniz. Resim yüklenmemişse bir bilgi yazısı çıkar |

Resim sekmelerinde yenileme, ızgara, yakınlaştırma gibi alt çubuk seçenekleri gizlenir; yalnızca **Tasarım önizleme** sekmesinde görünür. Gösterilen resim proje dosyasına da kaydedilir.

**Tasarım önizleme** sekmesinin kontrolleri:

| Kontrol | Açıklama |
|---|---|
| **Yenile** | Önizlemeyi elle günceller |
| **Otomatik yenile** | Her değişiklikte otomatik günceller |
| **Fit / %100 / %200 / %500 / %1000 / %2000 / %5000** | Yakınlaştırma. **%100 = ekranda gerçek boyut.** Fit'te halka pencereye sığar; yakınlaştırınca pencere sabit kalır, görsel ölçeklenir ve fareyle sürüklenerek gezilir |
| **Izgara** | Gitar sapı yönünden başlayıp saat yönünde, merkezden ışınlar (varsayılan 30°) |
| **Dilimler** | Her bölümün tekrar sınırları (iç şerit, dış şerit ve desen kendi renginde) |
| **Kesim** | İç ve dış çap (kesim) halkaları; taşma payı bu çizgilerin dışında kalır |

Izgara, Dilimler ve Kesim yalnızca önizleme içindir, PNG'ye eklenmez. Çizgi kalınlıkları yakınlaştırmadan etkilenmez.

### Önizleme Ayarları (varsayılanlar)

| Grup | Alan | Varsayılan |
|---|---|---|
| Izgara | Açı | 30° |
| Izgara | Kalınlık | 1 px |
| Izgara | Renk | rgb(60, 120, 180) mavi |
| Dilimler | Kalınlık | 1 px |
| Dilimler | İç şerit rengi | Turuncu (#ff8c00) |
| Dilimler | Dış şerit rengi | Turuncu (#ff8c00) |
| Dilimler | Desen rengi | Kırmızı (#e02020) |
| Kesim | Kalınlık | 1 px |
| Kesim | Renk | rgb(255, 0, 255) mor |

## Dışa aktarma

**Dışa aktar** sekmesi:

| Alan | Varsayılan | Açıklama |
|---|---|---|
| Çözünürlük | 300 dpi | PNG dosyasına dpi bilgisi (pHYs) olarak işlenir |
| Kenar boşluğu | 3 mm | Taşma payı dahil halkanın çevresine eklenen boş alan |
| Dosya adı | `tasarimadi_icCap_disCap.png` | Örn. `cicekler_95_135.png`; tasarım adı boşsa `rosetta_95_135.png`. Elle değiştirilebilir |
| Alfa kanalı | Açık | Kapalıysa beyaz zeminli PNG üretilir |

- Tuval boyutu: `2 × (dış çap/2 + dış taşma + kenar boşluğu)`; pikseli `çözünürlük / 25,4` ile hesaplanır. Altındaki bilgi satırında px × px ve mm olarak görünür.
- Çıktı, 2× süper-örnekleme ile kenarları yumuşatılmış olarak çizilir.
- İç taşma payı, deliğe doğru uzayan kesim payıdır; PNG'de de görünür.

## Proje dosyası

**Projeyi kaydet** ile tüm tasarım `tasarimadi.rosetta.json` olarak indirilir; **Proje yükle** ile ad, çaplar, yükseklikler, palet, ahşap desenleri, matrisler ve önizleme ayarları birlikte geri yüklenir.

Dosya düz JSON'dur; kabaca şu alanları içerir:

| Alan | İçerik |
|---|---|
| `name`, `Di`, `Do`, `gap`, `rot`, `bo`, `bi`, `mg`, `dpi`, `alpha` | Ad, iç/dış çap, sap boşluğu, kaydırma, taşma payları, kenar boşluğu, dpi, alfa |
| `h`, `rec` | Bölüm yükseklikleri ve hangi yüksekliğin otomatik olduğu bilgisi |
| `pal`, `tex`, `cur` | 21 renk, her rengin ahşap deseni, seçili renk |
| `s.o`, `s.p`, `s.i` | Dış şerit, desen, iç şerit: `t`, `cols`, `rows`, `W`, `c` (hücre dizisi) |
| `ov` | Izgara / Dilimler / Kesim açık-kapalı durumu ve ayarları |
| `img` | Bölümlere yüklenen resimlerin ölçeklenmiş hâli (önizleme sekmeleri için, sıkıştırılmış görüntü verisi) |

Eski sürümlerin 16 renkli projeleri açılırken yeni 21'li palete eşlenir.

## Dil seçimi (Türkçe / English)

Üst menüde **Dil ayarı** düğmesi (Önizleme Ayarları'nın solunda) iki seçenekli bir panel açar: **Türkçe** ve **English**.

| Konu | Davranış |
|---|---|
| Varsayılan | Uygulama **Türkçe** açılır; panelde Türkçe seçili görünür |
| Değiştirme | **English**'e basınca tüm arayüz anında İngilizceye geçer; Türkçe'ye basınca geri döner. Sayfa yenilenmez, çalışmanız korunur |
| Kapsam | Menü ve sekme adları, alan etiketleri, düğmeler, palet ve ahşap adları, ahşap desen adları, resim penceresi, önizleme sekmeleri, 2 saniyelik açıklamalar (tooltip), durum mesajları ve önizlemedeki bilgi yazıları |
| Sığma | İngilizce metinler mevcut düğme ve alan genişliklerine sığacak şekilde kısa tutulmuştur (örn. *Preview Settings*, *Open project*, *Outer bleed (mm)*) |
| Hatırlama | Seçilen dil tarayıcıda saklanır (`localStorage`); proje dosyasına yazılmaz. Seçim saklanamıyorsa uygulama Türkçe açılır |
| Çevrilmeyenler | Sizin girdiğiniz tasarım adı ve dosya adları |

## Klavye ve fare kısayolları

| Eylem | Kısayol |
|---|---|
| Geri al | `Ctrl + Z` |
| İleri al | `Ctrl + Y` veya `Ctrl + Shift + Z` |
| Resim penceresini kapat | `Esc` |
| Matriste boyama | Fareyle tıkla / sürükle (seçili renk) |
| Resim penceresinde zoom | Fare tekerleği |
| Önizlemede gezinme | Yakınlaştırılmışken sürükle |

## Varsayılan değerler

| Ayar | Değer |
|---|---|
| İç çap / Dış çap | 95 mm / 135 mm |
| Sap boşluğu | 20° |
| Dairesel kaydırma | 0° |
| Yükseklikler | Dış şerit 4 mm · Desen 12 mm · İç şerit 4 mm |
| Taşma payı | 2 mm (dış) · 2 mm (iç) |
| Karo ebadı | Şeritler 0,2 mm · Desen 0,6 mm (yükseklik ÷ satır) |
| Matrisler (sütun × satır) | Dış şerit, desen ve iç şerit: 24 × 20 |
| Başlangıç tasarımı | **Boş**: tüm hücreler şeffaf, önizleme boş (şeffaf); tasarım adı boş |
| Dil | Türkçe |
| Dışa aktarma | 300 dpi, kenar boşluğu 3 mm, alfa kanalı açık |

## Bilinen sınırlamalar

- Ahşap damarları gerçek fotoğraf değil, hesapla üretilmiş yaklaşık dokulardır.
- Karolar kare kabul edilir; dikdörtgen karo desteklenmez.
- Dairesel sarma sırasında karolar halka yarıçapına göre hafif kama biçimine gelir (iç kenarda dar, dış kenarda geniş).
- Desen genişliği halkaya tam sığmıyorsa son tekrar sap boşluğunda kesilir.
- Çok büyük çözünürlüklerde (örneğin yüksek dpi ve büyük çaplar) PNG üretimi birkaç saniye sürebilir ve tarayıcı bellek sınırlarına takılabilir.
- Arayüz Türkçe ve İngilizce olarak sunulur; başka diller için `index.html` içindeki çeviri sözlüğüne (`EN`) yeni bir dil eklenmesi gerekir.

## Teknik notlar

- Tek dosya: HTML + CSS + JavaScript, harici kütüphane ve ağ isteği yok.
- Çizim, her piksel için ters dönüşümle (kartezyen → kutupsal → matris hücresi) yapılır; önizleme yalnızca görünen pencereyi çizer.
- PNG'ye dpi bilgisi, tarayıcıda üretilen PNG'ye `pHYs` parçası eklenerek yazılır.
- Dosya kaydetme, standart tarayıcı indirmesiyle yapılır.
- Çok dilli arayüz: metinler Türkçe yazılmıştır; İngilizce, `index.html` içindeki `EN` sözlüğünden gösterim sırasında uygulanır (sözlükte olmayan metin olduğu gibi kalır).

## Lisans

Bu depo için bir lisans seçip buraya ekleyin (örn. MIT).
