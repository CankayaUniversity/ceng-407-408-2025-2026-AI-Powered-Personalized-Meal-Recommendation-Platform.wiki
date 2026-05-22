
# Database & Environment Setup

To maintain clean developmental environments and ensure zero conflicts between academic environments or local system global variables, Me-Al utilizes an isolated container infrastructure. The setup is powered by **Docker**, hosting the identity provider, object storage endpoint, relational database, and application services under a unified network.

## 🐳 Container Architecture Overview

The system isolates stateful resources and core application runtimes inside independent Docker containers managed under the meal-app project domain. This structure guarantees that data persistence, object storage, identity management, and application layers maintain consistent network configurations across different local systems.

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
│   (PostgreSQL - Core DB)     │          │    (Keycloak IAM Bridge)     │          │    (MinIO Object Storage)    │
└──────────────────────────────┘          └──────────────────────────────┘          └──────────────────────────────┘

```

## ⚙️ Docker Compose Configuration

The structural deployment layout manages container lifecycles, configuration boundaries, profile-based control flags (infra / full), volume mappings, and secure inner-network resolutions:

```yaml
name: meal-app

services:
  # PostgreSQL Database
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

  # MinIO Object Storage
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

  # Keycloak Authentication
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

  # Meal App Application (Backend)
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

  # Meal App Application (Frontend - Nginx)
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

## 🛠️ Infrastructure Component Breakdown

### 1. Unified Relational Storage (postgres-db)

* **Core Application Database:** Powered by PostgreSQL 15, storing core domain schemas including user nutritional targets, meal planners, smart inventories, and tracking logs.
* **Initialization Scripts:** The volume mapping links local init-db.sql scripts to establish necessary relational entities automatically upon container bootstrap.
* **Keycloak Integration:** Shares the robust PostgreSQL environment by managing its distinct security state within the decoupled keycloak_db database instance.

### 2. Automated Identity Infrastructure (keycloak-auth)

* **Realm Bootstrapping:** Imports predefined operational contexts from meal-app-realm.json while isolating structural client parameters.
* **Custom Security Configurations:** Overrides the standard startup routines to dynamically disable strict SSL constraints (NONE), override default Content Security Policies (frameAncestors set for frontend integrations), and apply the customized loginTheme styling asset.
* **Universal Network Binding:** Binds explicitly via 0.0.0.0:8080:8080 to safely bridge external network gateways or multi-client execution scopes without localized interface restrictions.

### 3. Object Mock Engine (minio-server)

* **Local S3 Endpoint:** Simulates standard distributed asset storage workflows locally via standard S3 API configurations on port 9000.
* **Asset Tracking Consolidation:** Utilized to stream structural binary objects, ingredient thumbnails, and dish presentation blueprints safely across decoupled application runtimes.

---
