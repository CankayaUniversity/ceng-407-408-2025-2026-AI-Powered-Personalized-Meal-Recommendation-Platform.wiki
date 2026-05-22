
# TR Final Kurulum Ayarları

Bu kılavuz; entegre uygulama ekosistemini çalıştırmak için gereken dağıtım süreçlerini, konteyner profil topolojilerini, yerel ortam doğrulamalarını ve üretime hazır (production-ready) başlatma hatlarını detaylandırmaktadır.

## 🐳 Konteyner Mimarisi ve Profilleri

Çalışma katmanlarını izole etmek ve uygulamanın farklı ana bilgisayarlarda taşınabilirliğini garanti altına almak için altyapı tamamen konteynerleştirilmiştir. Ekosistem, geliştirme ve canlı dağıtım senaryolarına uyum sağlamak amacıyla iki farklı Docker Compose profili kullanır.

```text
 ┌───────────────────────────────────────────────────────────────────────────┐
 │                               Docker Engine                               │
 ├───────────────────────────────────────────────────────────────────────────┤
 │  [Profile: infra]                                   [Profile: full]       │
 │  ┌────────────────   ┌──────────────┐   ┌──────────────┐   ┌───────────┐  │
 │  │ meal-db       │   │  meal-auth   │   │  meal-store  │   │ meal-api  │  │
 │  │ (PostgreSQL)  │   │  (Keycloak)  │   │   (MinIO)    │   │ (Backend) │  │
 │  └───────────────┘   └──────────────┘   └──────────────┘   └───────────┘  │
 └───────────────────────────────────────────────────────────────────────────┘

```

### Profil Topolojisi

1. **Altyapı Profili (--profile infra):** Yalnızca temel depolama motorlarını ve kimlik doğrulama katmanını (PostgreSQL, Keycloak ve MinIO) başlatır. Geliştirme ortamlarında aktif kod yazımı ve hızlı iterasyon için en uygun konfigürasyondur.
2. **Tam Dağıtım Profili (--profile full):** Tüm uygulama ağını aynı anda ayağa kaldırır. Üretim aşamasına hazır konteynerleri (Frontend, Backend API, DB, Keycloak, MinIO) derler, paketler ve uçtan uca entegre bir ekosistem olarak dağıtır.

---

## 🏃‍♂️ Doğrulama ve Başlatma Adımları

Uygulamanın çalışma zamanı sınırlarını başlatmak ve doğrulamak için kök dizin altında aşağıdaki kurulum komutlarını sırasıyla çalıştırın:

### Seçenek A: Tam Entegre Dağıtım (Full Stack Modu)

Kullanıma hazır frontend ve backend derlemeleri dahil olmak üzere her şeyi tek bir komut dizisiyle çalıştırın:

```bash
# Adım 1: Tüm entegre platform ağını arka planda başlatın
docker compose --profile full up --build -d

# Adım 2: Konteynerlerin çalışma durumlarını ve sağlık sınırlarını doğrulayın
docker compose ps

```

#### Canlı Ortam Erişim Dizini

Konteyner kümesi başarıyla başlatıldığında, dahili altyapı servisleri aşağıdaki genel ağ sınırları üzerinden yayına geçer:

* **Frontend Arayüzü:** [[http://localhost:3030](https://www.google.com/search?q=http://localhost:3030)](https://www.google.com/search?q=http://localhost:3030) adresinde erişilebilir.
* **Backend REST API:** [[http://localhost:8081](https://www.google.com/search?q=http://localhost:8081)](https://www.google.com/search?q=http://localhost:8081) portundan hizmet verir.
* **Keycloak Kimlik Sunucusu:** [[http://localhost:8080](https://www.google.com/search?q=http://localhost:8080)](https://www.google.com/search?q=http://localhost:8080) adresinde dinlemededir.
* **PostgreSQL Veritabanı:** localhost:5432 portu üzerinden bağlanır.

> **Varsayılan Test Kullanıcı Bilgileri:**
> * **Uygulama Girişi:** user / password
> * **Keycloak Yönetim Paneli:** admin / admin
> 
> 

### Seçenek B: İzole Geliştirme Modu (IDE + Vite Motoru)

Altyapı bileşenlerini Docker içerisinde tutarken, kod segmentlerini yerel olarak satır satır debug etmek isterseniz:

```bash
# Adım 1: Sadece depolama ve güvenlik katmanlarını başlatın
docker compose --profile infra up -d

# Adım 2: Backend servisini ('MealRecommendationApplication') IDE üzerinden çalıştırın

# Adım 3: Frontend dizinine geçin, paketleri yükleyin ve Vite'ı başlatın
cd frontend
npm install
npm run dev

```

* Geliştirme modu çalışma hatlarında, yerel istemci arayüzü [[http://localhost:3000](https://www.google.com/search?q=http://localhost:3000)](https://www.google.com/search?q=http://localhost:3000) adresinden yayına başlar.

---

## 🏗️ Monolitik Backend Manuel Derleme ve Çalıştırma

Eğer hedef sistem, entegre uygulama konteyner profilini çalıştırmadan Gradle çok modüllü katmanının manuel olarak derlenmesini gerektiriyorsa:

```bash
# Backend çalışma alanı kök dizinine geçin
cd backend

# Derleyin, kontrolleri çalıştırın ve bağımsız çalıştırılabilir JAR dosyasını üretin
./gradlew clean bootJar -x test

# Derlenen bağımlılık paketini manuel olarak başlatın
java -jar modules/03-application/build/libs/03-application-1.0-SNAPSHOT.jar

```

* **Not:** Bu iş akışı, başlatma işleminden önce backend/modules/03-application/src/main/resources/application.yml dizinine eşlenmiş geçerli bir yerel yapılandırma kopyasının bulunmasını zorunlu kılar.

---
