# B2B Endüstriyel Ekipman Satış, Müşteri Segmentasyonu ve Anomali Analizi

Hidrolik ekipman ve kaldırma makineleri alanında faaliyet gösteren bir B2B işletmenin **20 aylık (Ocak 2025 – Ağustos 2026)** satış fatura kayıtları (1.472 satır, 828 sipariş, 450 kurumsal müşteri) üzerinde gerçekleştirilen uçtan uca veri temizleme, keşifsel analiz, müşteri segmentasyonu, çapraz satış ve istatistiksel anomali tespiti çalışmasıdır.

> **Gizlilik Notu:** Ticari gizlilik gereği ham şirket dosyası paylaşılmamıştır. Ön işleme aşamasında müşteri isimleri sektör bazlı kimliklerle maskelenmiş ve finansal tutarlar sabit bir katsayı ile ölçeklenmiştir. Tüm oransal paylar, büyüme eğilimleri ve istatistiksel dağılımlar birebir korunmuştur.

## Kullanılan Araçlar ve Yöntemler
- **Python:** Pandas, NumPy, Matplotlib, Seaborn, Regex
- **SQL:** DuckDB & PostgreSQL uyumlu CTE ve Pencere Fonksiyonları (`LAG`, `SUM() OVER`, `PERCENTILE_CONT`)
- **Analitik Teknikler:** ETL & Metin Madenciliği, Pareto (80/20), RFM Segmentasyonu, Market Basket (Support / Confidence / Lift), İstatistiksel Anomali Tespiti (IQR & Robust MAD)

## Öne Çıkan Bulgular

### 1. Aylık Büyüme ve Dönemsel Trend
![Aylık Ciro ve Sipariş Trendi](images/01_aylik_trend.png)
- Şirket 2025 ilk yarısındaki 10–25 sipariş bandından, Haziran–Ağustos 2026 döneminde aylık 69–79 sipariş bandına çıkarak güçlü bir ölçek büyümesi yakalamıştır.
- Eylül 2025'te sipariş adedi bir önceki aya göre hafifçe düşmesine rağmen cironun **%120,36** artması, yüksek biletli toplu ekipman satışlarının ciro üzerindeki kaldıraç etkisini göstermektedir.

### 2. Kategori Performansı ve Pareto (80/20)
![Pareto Analizi](images/03_pareto_analizi.png)
- **Hidrolik Silindir (%27,71)** ve **Hidrolik Pompa (%21,94)** birlikte toplam ürün cirosunun yaklaşık yarısını (**%49,65**) oluşturmaktadır.
- **Vinç** ve **İstif / Transpalet** kategorileri işlem satırlarının yalnızca **%10,8**'ini oluşturmasına karşın toplam cironun **%26,07**'sini üretmektedir.
- Toplam cironun **%80**'i 450 müşterinin **144'ünden (%32,0)** gelmekte olup en büyük tek müşterinin payı **%9,34**'tür (sağlıklı B2B müşteri dağılımı).

### 3. RFM Müşteri Segmentasyonu
![RFM Segmentasyonu](images/04_rfm_segmentasyon.png)
- **Müdavimler (43 müşteri / %9,6):** Ortalama 7,1 siparişle toplam cironun **%42,1**'ini taşımaktadır.
- **Kayıp Riski Yüksek Büyük Müşteriler (92 müşteri):** Toplam cironun **%26,7**'sini üretmiş ancak ortalama **334 gündür** sipariş vermemiştir; acil geri kazanım hedefidir.
- **Yeni Müşteriler (150 müşteri / %16,4 ciro):** İkinci siparişe taşınarak sadık segmente dönüştürülme potansiyeli yüksektir.

### 4. Sepet (Birliktelik) ve Çapraz Satış Analizi
- **Hidrolik Pompa + Hidrolik Silindir** çifti 276 siparişte birlikte satılmıştır (**%33,70 Support**, **1,66 Lift**); pompa içeren siparişlerin **%80,5**'inde aynı gün silindir de alınmıştır.
- Hidrolik Silindir satın alan 239 müşteriden **54'ü (%22,6)** şirketten hiç Hidrolik Pompa almamıştır; satış ekibi için doğrudan çapraz satış hedef listesidir.

### 5. İstatistiksel Anomali Tespiti (IQR & Robust MAD) ve Şema Dedektifliği
![Anomali Dağılımı](images/05_anomali_dagilimi.png)
- IQR ve Robust MAD yöntemleriyle **139 ortak aykırı işlem** (ürün satırlarının %9,7'si) işaretlenmiştir.
- Aynı üründe gözlenen **180x, 94x, 39x ve 16x** gibi tam sayı tutar katları, ERP satış raporunda **`Adet` sütunu bulunmaması** nedeniyle toptan siparişlerin tek tutarda birleştiğini kanıtlamaktadır. Doğru birim fiyat ve iskonto takibi için raporlama şemasına `Adet` ve `Birim_Fiyat` alanlarının eklenmesi önerilmiştir.

## Dosya Yapısı
- `b2b_endustriyel_satis_analizi.ipynb`: Tüm görselleştirme, Python analizleri ve DuckDB SQL çıktıları
- `sql/business_queries.sql`: PostgreSQL / DuckDB uyumlu analitik SQL sorguları
- `data/anon_satislar.csv`: Anonimleştirilmiş ve temizlenmiş veri seti
- `images/`: Analiz grafikleri
