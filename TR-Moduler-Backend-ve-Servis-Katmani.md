# TR Modüler Backend ve Servis Katmanı

Me-Al projesinin backend mimarisi, **Java (Spring Boot)** kullanılarak yüksek derecede modüler ve bağımsız (decoupled) bir yapıda inşa edilmiştir. İş mantığının veritabanı modellerine veya sunum katmanlarına sıkı sıkıya bağlandığı geleneksel monolitik yapılar yerine, bu projede katı sınır hatları uygulanmıştır. 

Temel amaç, projenin ana iş mantığını harici bileşenlerden bağımsız bir motor olarak konumlandırarak sistemi sürdürülebilir, test edilebilir ve dış değişikliklere karşı esnek kılmaktır.

## 🏗️ Mimari Yapı ve Katman Sınırları

Proje mimarisi, sorumlulukları üç ana mantıksal katmanda izole eder:

### 1. Çekirdek Servis Katmanı (İzole İş Mantığı)
* Bu katman Me-Al'ın "beyni" konumundadır. Tamamen saf iş kurallarını, doğrulama akışlarını ve yapay zeka destekli yemek önerileri ile malzeme-tarif eşleştirme algoritmalarını içerir.
* Dış katmanlardan **kesinlikle bağımsızdır**. Verinin nereden geldiğiyle (MySQL, PostgreSQL veya harici bir API) ya da istemciye nasıl sunulduğuyla (REST API, mobil istemci vb.) ilgilenmez.

### 2. Uygulama Katmanı (Dış Dünya İletişimi)
* Çekirdek iş mantığını sarmalayan bu katman, dış dünya ile olan tüm etkileşimi yönetir.
* Gelen DTO (Veri Transfer Nesnesi) yapılarını ayrıştırır, istekleri yönlendirir, güvenlik token'larından gelen aktif kullanıcı bağlamını yönetir ve harici controller'lar ile dahili servis modelleri arasındaki veri dönüşümlerini gerçekleştirir.

### 3. Altyapı ve Veri Kalıcılığı Katmanı (Infrastructure)
* Veritabanı repository'lerinin somut uygulamalarını, nesne depolama (MinIO) bağlayıcılarını ve güvenlik filtrelerini içerir.
* Veri erişim modellerini bu katmanda izole ederek, veritabanı şemalarındaki değişikliklerin veya bir depolama sisteminden diğerine geçişin çekirdek iş kurallarımıza etki etmesini tamamen engellemiş oluruz.

---

## 🔧 Ana Modüller ve Kodlama Süreci

```text
              [İstemci / React Kullanıcı Arayüzü]
                               │
                               ▼
┌──────────────────────────────────────────────┐
│               Uygulama Katmanı               │ ◄── (Keycloak Kimlik Doğrulama / REST)
└──────────────────────┬───────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────┐
│           Çekirdek Servis Katmanı            │ ◄── (Saf İş Kuralları & Öneri Motoru)
└──────────────────────┬───────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────┐
│             Altyapı ve Kalıcılık             │ ◄── (PostgreSQL / MySQL / MinIO)
└──────────────────────────────────────────────┘

```

CENG 408 dönemi boyunca backend kod tabanı şu ana fonksiyonel modüller etrafında şekillendirilmiştir:

* **Envanter Takip Motoru:** Kullanıcının elindeki malzemelerin gerçek zamanlı yönetimini yapar, son kullanma tarihlerini ve stok seviyelerini değerlendirir.

* **Yemek Öneri Motoru:** Mevcut envanter verilerini kullanıcıların beslenme profilleriyle eşleştirerek en uygun tarif çıktılarını üreten ana karar destek servisidir.

* **Kimlik Doğrulama Köprüsü:** İstekleri yakalayan, Keycloak tarafından üretilen JWT token'larını doğrulayan ve güvenli kullanıcı bağlamını uygulama sınırlarına aktaran özel konfigürasyon modülüdür.