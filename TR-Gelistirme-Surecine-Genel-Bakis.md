# TR Geliştirme Sürecine Genel Bakış

CENG 407 döneminde projenin yapısal tasarımı, gereksinim analizleri ve teorik temelleri başarıyla tamamlanmıştı. CENG 408 dönemine geçişle birlikte odak noktamız tamamen sistemin hayata geçirilmesi, somut kodlama pratikleri ve lokal ortamda kararlı çalışan bir ekosistemin orkestrasyonuna kaymıştır.

Bu dönemin temel amacı, kavramsal tasarımları lokal bir çalışma istasyonunda eksiksiz, güvenli ve container tabanlı çalışan bir yazılım ürünü haline getirmek olmuştur.

## 🛠️ Temel Geliştirme Sütunları

CENG 408 boyunca yürütülen geliştirme süreci dört temel mühendislik adımı üzerine inşa edilmiştir:

1. **Mimari Yapı ve Kodlama:** 
   Modüler sistem tasarımımızın gerçek kod tabanına dönüştürülmesi. Backend mimarisi, dış dünya ile iletişim kuran uygulama katmanları ile temel iş mantığının (business logic) birbirinden tamamen izole edildiği bir yapıda kurulmuştur.
2. **Güvenlik ve Kimlik Yönetimi:** 
   Merkezi kimlik yönetim sistemi (Keycloak) entegrasyonu tamamlanarak; lokal ortamda frontend ve backend servisleri arasında güvenli kullanıcı oturumu, token doğrulama ve yetkilendirme mekanizmaları kurulmuştur.
3. **Altyapı ve Konteynerizasyon:** 
   Geliştirme ortamının standartlaştırılması adına lokal bilgisayarlardaki dağınık kurulumlar yerine, projenin ihtiyaç duyduğu tüm ilişkisel veritabanları, kimlik doğrulama sunucuları ve nesne depolama servisleri Docker container'ları üzerinde ayağa kaldırılmıştır.
4. **Doğrulama ve Lokal Demo Hazırlığı:** 
   Tüm bileşenlerin ortak bir container ağında toplandığı, izole bir çalışma ortamının yapılandırılması. Bu merkezi lokal kurulum, dış ağ bağımlılıklarını ortadan kaldırarak jüri önündeki canlı sunumun maksimum kararlılıkla gerçekleştirilmesini sağlar.

---

## 📈 CENG 408 Geliştirme Takvimi

[1-3. Hafta: İskelet] ──► [4-6. Hafta: DB & Auth] ──► [7-9. Hafta: Mantık & UI] ──► [10-12. Hafta: Entegrasyon & Lokal Demo]

* **1-3. Haftalar (Proje İskeleti ve Mimari Kurulum):** Proje reposunun ve çalışma ortamının hazırlanması, temel paket hiyerarşisinin kurulması ve katmanlar arası bağımsız modellerin kodlanmaya başlanması.
* **4-6. Haftalar (Altyapı ve Güvenlik Entegrasyonu):** Veritabanları (MySQL/PostgreSQL), MinIO ve Keycloak servislerinin Docker üzerinde yapılandırılması. Şema tasarımlarının yapılması ve kimlik doğrulama akışlarının kurulması.
* **7-9. Haftalar (İş Mantığı ve Frontend Geliştirme):** Sistemin ana fonksiyonlarına ait algoritmik iş mantıklarının backend üzerinde kodlanması, React ile kullanıcı arayüzü bileşenlerinin hazırlanması ve REST API uç noktalarının oluşturulması.
* **10-12. Haftalar (Uçtan Uca Entegrasyon ve Lokal Demo Hazırlığı):** Frontend katmanının Docker ağı üzerinden backend servisleriyle bağlanması, lokal sistem kararlılık testleri, canlı sunum için ortamın optimize edilmesi ve takip formlarının nihai hale getirilmesi.