
# TR Veritabanı ve Ortam Kurulumu

Geliştirme süreçlerinin temiz kalmasını sağlamak, akademik çalışmalar ve yerel işletim sistemi değişkenleri arasında çakışmaları önlemek adına Me-Al projesinde izole bir konteyner altyapısı kullanılmıştır. Kurulum; kimlik sağlayıcı, nesne depolama alanı, ilişkisel veritabanı ve uygulama servislerini ortak bir sanal ağda birleştiren **Docker** yapısı üzerine kurulmuştur.

## 🐳 Konteyner Mimarisi Genel Bakış

Sistem, durum bilgisi barındıran (stateful) kaynakları ve ana uygulama katmanlarını meal-app proje çatısı altında bağımsız Docker konteynerları olarak izole eder. Bu yapı; veri kalıcılığı, nesne depolama, kimlik yönetimi ve uygulama katmanlarının tüm yerel geliştirme ortamlarında tutarlı ağ konfigürasyonlarıyla çalışmasını garanti eder.

```text
                                   ┌─────────────────────────┐
                                   │      meal-frontend      │
                                   │    (Nginx - Port 3030)  │
                                   └────────────┬────────────┘
                                                │
                                                ▼
                                   ┌─────────────────────────┐
                                   │      meal-backend       │
                                   │  (Spring Boot - 8081)   │
                                   └──────┬──────┬──────┬────┘
                                          │      │      │
       ┌──────────────────────────────────┘      │      └──────────────────────────────────┐
       ▼ (Port 5432)                             ▼ (Port 8080)                             ▼ (Port 9000/9001)
┌──────────────────────────────┐          ┌──────────────────────────────┐          ┌──────────────────────────────┐
│         postgres-db          │          │        keycloak-auth         │          │         minio-server         │
│   (PostgreSQL - Ana Verit.)  │          │    (Keycloak IAM Köprüsü)    │          │    (MinIO Nesne Depolama)    │
└──────────────────────────────┘          └──────────────────────────────┘          └──────────────────────────────┘

```

## ⚙️ Docker Compose Konfigürasyonu

Gerekli tüm altyapının yaşam döngüsünü, profil tabanlı çalışma modlarını (infra / full), birim (volume) eşlemelerini ve iç ağ çözümlemelerini yöneten çoklu konteyner yapısı şu şekildedir:

```yaml
name: meal-app

services:
  # PostgreSQL Veritabanı
  postgres-db:
    image: postgres:15-alpine
    container_name: meal-app-db
    profiles: ["infra", "full"]
    environment:
      POSTGRES_DB: meal_app_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init-db.sql:/docker-entrypoint-initdb.d/init-db.sql
    networks:
      - meal-network

  # MinIO Nesne Depolama
  minio-server:
    image: minio/minio
    container_name: minio-server
    profiles: ["infra", "full"]
    command: server /data --console-address ":9001"
    ports:
      - "9000:9000"
      - "9001:9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    volumes:
      - minio-data:/data
    networks:
      - meal-network

  # Keycloak Kimlik Doğrulama
  keycloak-auth:
    image: quay.io/keycloak/keycloak:26.1
    container_name: keycloak-auth
    profiles: ["infra", "full"]
    entrypoint: ["/bin/bash", "-c"]
    command: 
      - |
        /opt/keycloak/bin/kc.sh start-dev --import-realm &
        PID=$$!;
        echo "Waiting for Keycloak to start..."
        while ! (echo > /dev/tcp/localhost/8080) >/dev/null 2>&1; do
          sleep 2
        done
        echo "Keycloak is up. Configuring master and meal-app realms..."
        /opt/keycloak/bin/kcadm.sh config credentials --server http://localhost:8080 --realm master --user admin --password admin
        /opt/keycloak/bin/kcadm.sh update realms/master -s sslRequired=NONE
        /opt/keycloak/bin/kcadm.sh update realms/meal-app-realm -s 'browserSecurityHeaders={"frameAncestors": "''self'' http://localhost:3030 http://localhost:3000"}' -s loginTheme=meal-app
        echo "Realm configurations updated (SSL disabled, CSP frame-ancestors and loginTheme set)."
        wait $$PID
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: admin
      KC_HEALTH_ENABLED: "true"
      KC_HTTP_PORT: 8080
      KC_HOSTNAME: localhost
      KC_HOSTNAME_STRICT: "false"
      KC_HOSTNAME_STRICT_HTTPS: "false"
      KC_HTTP_ENABLED: "true"
      KC_HOSTNAME_URL: http://localhost:8080
      KC_HOSTNAME_ADMIN_URL: http://localhost:8080
      KC_PROXY: "none"
      KC_SPI_REALM_REST_SSL_REQUIRED: "none"
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://postgres-db:5432/keycloak_db
      KC_DB_USERNAME: postgres
      KC_DB_PASSWORD: postgres
    ports:
      - "0.0.0.0:8080:8080"
    volumes:
      - ./keycloak/meal-app-realm.json:/opt/keycloak/data/import/meal-app-realm.json
      - ./keycloak/themes:/opt/keycloak/themes
    depends_on:
      - postgres-db
    networks:
      - meal-network

  # Meal App Uygulaması (Backend)
  meal-backend:
    build: 
      context: ./backend
      dockerfile: Dockerfile
    container_name: meal-backend
    profiles: ["full"]
    ports:
      - "8081:8081"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres-db:5432/meal_app_db
      SPRING_DATASOURCE_USERNAME: postgres
      SPRING_DATASOURCE_PASSWORD: postgres
      SPRING_FLYWAY_REPAIR_ON_MIGRATE: "true"
      DB_HOST: postgres-db
      DB_PORT: 5432
      KEYCLOAK_ISSUER_URI: http://localhost:8080/realms/meal-app-realm
      KEYCLOAK_JWK_SET_URI: http://keycloak-auth:8080/realms/meal-app-realm/protocol/openid-connect/certs
      SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI: http://localhost:8080/realms/meal-app-realm
      SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_JWK_SET_URI: http://keycloak-auth:8080/realms/meal-app-realm/protocol/openid-connect/certs
      MINIO_ENDPOINT: http://minio-server:9000
    extra_hosts:
      - "localhost:host-gateway"
      - "keycloak-auth:host-gateway"
    depends_on:
      - postgres-db
      - minio-server
      - keycloak-auth
    networks:
      - meal-network

  # Meal App Uygulaması (Frontend - Nginx)
  meal-frontend:
    build: 
      context: ./frontend
      dockerfile: Dockerfile
    container_name: meal-frontend
    profiles: ["full"]
    ports:
      - "3030:80"
    depends_on:
      - meal-backend
      - keycloak-auth
    networks:
      - meal-network

networks:
  meal-network:
    driver: bridge

volumes:
  postgres-data:
  minio-data:

```

---

## 🛠️ Altyapı Bileşenlerinin Dağılımı

### 1. Birleştirilmiş İlişkisel Veri Deposu (postgres-db)

* **Ana Uygulama Veritabanı:** PostgreSQL 15 sürümü ile beslenme hedefleri, menü planlayıcıları, akıllı envanter ve takip kayıtları gibi ana uygulama şemalarını meal_app_db üzerinde yönetir.
* **Otomatik Başlatma Betikleri:** Konteyner ilk ayağa kalktığında, bağlanan init-db.sql şeması sayesinde gerekli tablolar ve yapılandırmalar otomatik olarak oluşturulur.
* **Keycloak Entegrasyonu:** Keycloak'ın güvenlik durumunu yöneten veriler de izole bir veritabanı örneği olan keycloak_db çatısı altında yine bu güçlü PostgreSQL konteynerında barındırılır.

### 2. Otomatize Edilmiş Kimlik Doğrulama Altyapısı (keycloak-auth)

* **Hazır Şema Aktarımı:** meal-app-realm.json dosyası aracılığıyla projenin ihtiyaç duyduğu istemci ve kullanıcı rolleri ayağa kalkış esnasında otomatik olarak içe aktarılır.
* **Özel Güvenlik Yapılandırmaları:** Standart başlangıç rutinleri ezilerek SSL zorunluluğu kaldırılmış (NONE), arayüz entegrasyonu için İçerik Güvenlik Politikaları (frameAncestors ayarı ile localhost portları) yapılandırılmış ve projeye özel loginTheme teması aktif edilmiştir.
* **Evrensel IP Dinleme:** Dış ağ geçitleri veya Tailscale tünelleri üzerinden mobil istemci erişimlerini kısıtlamamak adına 0.0.0.0:8080:8080 arayüzü üzerinden tüm gelen bağlantıları kabul eder.

### 3. Yerel Nesne Depolama Motoru (minio-server)

* **Yerel S3 Uç Noktası:** Bulut tabanlı dağıtık dosya depolama süreçlerini 9000 portu üzerinden S3 API standartlarıyla yerel ortamda simüle eder.
* **Görsel Varlık Takibi:** Malzeme ikonları, kullanıcı fotoğrafları ve yemek tarifi görselleri gibi ikili nesne (binary object) verilerinin servisler arası güvenli akışını sağlar.

---
