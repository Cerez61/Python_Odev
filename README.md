# Akıllı Müşteri Yönetim ve Analiz Sistemi (Telco Senaryosu)

Bu proje, bir telekomünikasyon (Telco) şirketinin müşteri verilerini yönetmek, fatura hesaplamalarını otomatikleştirmek ve veri analitiği (Churn/Ayrılma riski) yapmak amacıyla Python programlama dili kullanılarak geliştirilmiş bir dönem ödevidir. 

Proje, Google Colab ortamında geliştirilmiş olup iki ana kısımdan oluşmaktadır.

---

## 🛠️ Proje İçeriği ve Yapılan İşlemler

### 1. KISIM: Veri Yapıları ve Temel Mantık
* **Değişkenler ve Tipler:** Müşteriye ait `ad_soyad`, `aylik_ucret`, `sadakat_ayi` ve `aktif_mi` temel bilgileri uygun veri tipleriyle tanımlanmıştır.
* **Sözlük (Dictionary) Kullanımı:** Müşteri verileri, düzenli ve anlamlı erişim sağlamak amacıyla "Anahtar-Değer" (Key-Value) ilişkisiyle bir sözlük yapısında saklanmıştır.
* **Koşullu İfadeler (If-Else):** Aylık ücreti 500 TL'den fazla olan veya sadakat ayı 24 aydan uzun olan kullanıcıları tespit eden ve "VIP Müşteri" olarak ayıran mantıksal koşullar kurulmuştur.
* **String & Random Operasyonları:** Müşteri isimleri dinamik olarak manipüle edilmiş ve `random` kütüphanesi kullanılarak her müşteriye özgün `customerID` (Örn: `IST-2026-485`) üretilmiştir.

### 2. KISIM: Fonksiyonlar, Döngüler ve Kütüphaneler
* **Döngüler ve Listeler:** Birden fazla müşteriyi simüle etmek amacıyla 5 farklı müşterinin sözlük verilerini barındıran bir `musteriler_listesi` (Ana Liste) oluşturulmuştur.
* **Fonksiyon Tanımlama:** Parametre olarak aldığı ücrete %20 KDV ekleyen ve sonucu geri döndüren (`return`) `tutar_hesapla` fonksiyonu yazılmıştır.
* **Kütüphane Kullanımı (Math & Datetime):** Hesaplanan fatura tutarları `math.ceil()` ile yukarıya yuvarlanmış ve faturanın altına `datetime` kütüphanesiyle dinamik olarak güncel tarih eklenmiştir.
* **Set (Küme) Kullanımı:** Şirketin sunduğu tekrarlı hizmet listesi `set()` fonksiyonuna gönderilerek şirketin sunduğu benzersiz (unique) hizmet listesi ayıklanmıştır.

---

## 🧠 Kritik Sorular ve Analiz Cevapları

### Soru 1: Müşteri bilgilerini neden bir 'Liste' yerine 'Sözlük' (Dictionary) içinde saklamayı tercih ettik? Avantajı nedir?
**Cevap:** Müşteri bilgilerini sözlük içinde saklamak, verilere indeks numaraları (0, 1, 2...) yerine **"Anahtar-Değer" (Key-Value)** ilişkisiyle (örneğin; `musteri['aylik_ucret']`) doğrudan ve anlamlı bir şekilde erişmemizi sağlar. Bu durum kodun **okunabilirliğini** maksimuma çıkarır. Ayrıca listelerdeki gibi elemanların sırasına bağımlı kalınmadığı için, veriye erişim daha güvenli, esnek ve performanslıdır.

### Soru 2: Yazdığınız döngü (for loop) müşteri listesini gezerken, hangi müşterilerin Churn (ayrılma) riskinde olduğunu nasıl tespit ettiniz? Mantığınızı açıklayın.
**Cevap:** Döngü içinde müşteri verileri taranırken Churn riski **3 temel parametre** üzerinden analiz edilmiştir:
1. **`aktif_mi == False` Durumu:** Müşterinin halihazırda pasif olması, hizmeti kullanmayı bıraktığını ve doğrudan Churn olduğunu gösterir.
2. **`sadakat_ayi` Kriteri:** Şirkette kalma süresi çok kısa olan (yeni) müşterilerde marka bağlılığı henüz oluşmadığı için risk grubundadırlar.
3. **`aylik_ucret` Kriteri (Fiyat Hassasiyeti):** Aylık fatura tutarı yüksek olan müşteriler yüksek fiyat hassasiyetine sahiptir. Bu müşteriler, rakiplerin daha uygun fiyatlı veya avantajlı kampanyalarına geçiş yapmaya (Churn olmaya) en eğilimli gruptur.

---

## 🚀 Teknolojiler ve Kütüphaneler
* **Python 3**
* **Google Colab**
* `math` (Matematiksel yuvarlama işlemleri için)
* `datetime` (Dinamik fatura tarihi üretimi için)
* `random` (Benzersiz müşteri ID üretimi için)
