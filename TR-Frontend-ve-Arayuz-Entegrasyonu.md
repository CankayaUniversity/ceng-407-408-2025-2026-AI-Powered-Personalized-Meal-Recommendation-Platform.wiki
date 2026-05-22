
# TR Frontend ve Arayüz Entegrasyonu

Projenin frontend mimarisi; kurumsal standartlara uygun, yüksek derecede ölçeklenebilir ve gevşek bağlı (loosely coupled) bir tek sayfa uygulaması (SPA) olarak tasarlanmıştır. **React 18, TypeScript ve Vite** kullanılarak geliştirilen platform; katı tip güvenliği (type safety), modüler tasarım kalıpları ve çekirdek altyapı servislerini işlevsel iş modüllerinden (features) izole eden bir bağımlılık enjeksiyonu (DI) yapısı içerir.

## 🎨 Tasarım Felsefesi ve Arayüz Düzeni

Kullanıcı arayüzü, yapısal işlevselliği modern ve minimalist bir estetik anlayışla dengeler. **Tailwind CSS ve Lucide React** kütüphanelerinden yararlanan sistem; erişilebilirlik, yoğun veri sunumu ve ölçüm panelleri göz önünde bulundurularak kolay taranabilir bir düzen sunar.

* **MainLayout Şablonu:** Tamamen daraltılabilir bir sol menü (sidebar), duruma duyarlı dinamik yönlendirme göstergeleri ve bağlamsal bildirim rozetleri içeren merkezi ana şablon.
* **Çok Dilli Destek (i18n):** i18next aracılığıyla yönetilen tam Türkçe ve İngilizce dil desteği. Dil seçim mekanizması, sol menü (sidebar) bileşenlerine entegre edilmiştir.

## 📁 Proje Dizin Yapısı

Görünümler ile yan etkilerin birbirine doğrudan bağımlı hale gelmesini önlemek amacıyla, projedeki kod varlıkları src/ dizini altında sistemli bir şekilde işlevsel alanlara bölünmüştür:

```text
src/
├── assets/                 # Statik varlıklar, marka grafikleri ve genel stiller
├── components/             # Genel amaçlı düşük seviyeli UI bileşenleri (Örn: PrivateRoute)
├── features/               # Kendi kendine yeten işlevsel iş alanları (Modüller)
│   ├── about/              # Proje hakkındaki bilgilendirme ekranları (AboutPage.tsx)
│   ├── admin/              # Kullanıcı/rol yönetim matrisi arayüzü (AdminPanel.tsx)
│   ├── consumption/        # Beslenme tüketim geçmişi panelleri
│   ├── dashboard/          # Telemetri metrikleri ve özet istatistikler (Dashboard.tsx)
│   ├── inventory/          # Akıllı stok ve kiler yönetim ekranları (InventoryPage.tsx)
│   ├── landing-page/       # Karşılama ve açılış sayfası (LandingPage.tsx)
│   ├── notifications/      # Gerçek zamanlı uyarı ve bildirim merkezi (NotificationsPage.tsx)
│   ├── profile/            # Kullanıcı hesabı kişiselleştirme formu (Profile.tsx)
│   ├── recipes/            # Tarif keşif matrisi ve listeleri (RecipeList.tsx)
│   └── recommendations/    # Yapay zeka destekli öneri motoru ekranı (RecommendationPage.tsx)
├── i18n/                   # Çok dilli dil matrisleri ve yapılandırma anahtarları
├── infrastructure/         # Çekirdek altyapı servis katmanları
│   ├── auth/               # AuthGate, AuthContext ve güvenli rota boru hatları
│   ├── di/                 # ServiceRegistry konteyner tanımları ve enjektörleri
│   ├── services/           # Servis kontratları, loglama ve auth katman sarmalayıcıları
│   ├── theme/              # Ortak koyu/açık mod context yapılandırması
│   └── ui/                 # Tanımlamalar ve yerelleştirilmiş arayüz düzenleri
└── services/               # Ortak API servis sağlayıcıları ve HTTP katman kancaları

```

## 🔐 Bağımlılık Enjeksiyonu ve Kimlik Doğrulama Entegrasyonu

Platform servisleri ve altyapı yönetimi, merkezi bir ServiceRegistry tarafından yönetilen **Bağımlılık Enjeksiyonu (DI)** mimarisine bağlıdır. Kimlik doğrulama katmanı, soyut bir servis arkasına gizlenmiş resmi keycloak-js adaptörü aracılığıyla OpenID Connect (OIDC) protokollerini yürütür.

### 1. Kimlik Doğrulama Servis Sözleşmesi (AuthService.ts)

Kimlik doğrulama süreçleri somut kütüphanelerden izole edilerek bir arayüz (interface) ile soyutlanmıştır. Bu sayede Keycloak devre dışı bırakıldığında sistem kesintiye uğramadan misafir profiline (GuestAuthService) geçiş yapabilir:

```typescript
// src/infrastructure/services/auth/AuthService.ts
import {AuthUser} from "../../auth/AuthContext";

export interface AuthService {
    init(): Promise<void>;
    isInitialized(): boolean;
    isAuthenticated(): boolean;
    getAccessToken(): Promise<string | null>;
    getUser(): AuthUser | undefined;
    login(redirectUri?: string): Promise<void>;
    register(redirectUri?: string): Promise<void>;
    logout(redirectUri?: string): Promise<void>;
    addAuthSuccessListener(listener: () => void): void;
    removeAuthSuccessListener(listener: () => void): void;
    addAuthFailureListener(listener: () => void): void;
    removeAuthFailureListener(listener: () => void): void;
    addTokenRefreshSuccessListener(listener: () => void): void;
    removeTokenRefreshSuccessListener(listener: () => void): void;
    addTokenRefreshErrorListener(listener: () => void): void;
    removeTokenRefreshErrorListener(listener: () => void): void;
    addUnauthorizedErrorListener(listener: () => void): void;
    removeUnauthorizedErrorListener(listener: () => void): void;
    addForbiddenErrorListener(listener: () => void): void;
    removeForbiddenErrorListener(listener: () => void): void;
    handleUnauthorizedError(): void;
    handleForbiddenError(): void;
    keycloak?: any;
}

```

### 2. Kurumsal Keycloak Mantığı (KeycloakAuthService.ts)

Platform, arka planda token geçerlilik sürelerini takip eder, süresi dolan token'ları ensureToken ile otomatik yeniler ve güvenli çıkış (logout) süreçlerinde yerel depolama/çerez temizliğini best-effort olarak tamamlar:

```typescript
// src/infrastructure/services/auth/KeycloakAuthService.ts
import Keycloak from 'keycloak-js';
import type {LoggerService} from '../logging/LoggerService';
import type {AuthService} from './AuthService';
import {AuthUser} from "../../auth/AuthContext";

// ... Yapılandırma sınırları ve dinleyici eşlemeleri ...
    async getAccessToken(): Promise<string | null> {
        if (!this.keycloak.token) {
            return null;
        }
        await this.ensureToken(30);
        return this.keycloak.token || null;
    }

    /**
     * Logout akışında cookie/storage temizliği
     *
     * Mevcut davranış (minimal ve güvenli):
     * - Sadece auth ile ilişkili anahtarlar hedeflenir: localStorage('auth','user'), sessionStorage (tam temizlik).
     * - Çerez tarafında best-effort silme yapılır (JSESSIONID, KC_RESTART vb.).
     * - Nihai bitiş Keycloak `logout()` ile sunucu tarafında session/token geçersizleştirmedir.
     */
    async logout(redirectUri?: string): Promise<void> {
        this.authenticated = false;

        // Minimal ve güvenli: Uygulama kapsamındaki storage ve temel çerezleri temizle
        try {
            // Local/Session storage temizliği (yalnızca mevcut origin için)
            globalThis.sessionStorage?.clear();
            // Uygulama verilerini korumak isterseniz burada belirli anahtarları seçerek de silebilirsiniz
            globalThis.localStorage?.removeItem('auth');
            globalThis.localStorage?.removeItem('user');
        } catch (e) {
            this.logger.warn?.('Storage temizlenirken hata oluştu (non-blocking)', e as Error);
        }

        try {
            // Basit çerez temizliği: path ve domain varyasyonları için best-effort
            const cookieStr = globalThis.document?.cookie ?? '';
            const cookies = cookieStr ? cookieStr.split(';') : [];
            for (const raw of cookies) {
                const name = raw.split('=')[0]?.trim();
                if (!name) continue;
                // Uygulama ile ilişkili yaygın çerezleri hedefleyelim (genel temizlik)
                const candidates = ['JSESSIONID', 'KC_RESTART', name];
                for (const c of candidates) {
                    if (globalThis.document) { globalThis.document.cookie = `${c}=; Max-Age=0; path=/;`; }
                    // Domain varyasyonu (mevcut host)
                    if (globalThis.document) { globalThis.document.cookie = `${c}=; Max-Age=0; path=/; domain=${globalThis.location?.hostname}`; }
                }
            }
        } catch (e) {
            this.logger.warn?.('Cookie temizlenirken hata oluştu (non-blocking)', e as Error);
        }

        await this.keycloak.logout({
            redirectUri: redirectUri || globalThis.location?.origin
        });
    }
// ...

```

## 🔄 Ağ Yönlendirmesi ve Otomatik Dinleyiciler (Interceptors)

Uygulama genelindeki tüm HTTP istekleri, başlangıç yaşam döngüsünde örneklenen asenkron bir Axios interceptor katmanı üzerinden merkezi olarak yönetilir.

```text
┌──────────────────────────────┐         Asenkron JWT         ┌──────────────────────────────┐
│     Uygulama Başlangıcı      ├─────────────────────────────>│       meal-backend API       │
│         (App.tsx)            │      Bearer Başlığı Ekleme   │         (Kök: /api)          │
└──────────────┬───────────────┘                              └──────────────────────────────┘
               │
               │ useApi() Kancası ile DI Çözümlemesi
               ▼
┌──────────────────────────────┐
│       Özellik Modülleri      │
│  (Envanter, AI Planlayıcı,..)│
└──────────────────────────────┘

```

### 1. Uygulama Giriş Yapılandırması (App.tsx)

Uygulama iskeleti bağımlılıkları haritalandırır, keycloak-config.json verilerine göre ilgili auth servisini ayağa kaldırır ve token enjeksiyon mantığını doğrudan HTTP istemcisine bağlar:

```typescript
// src/App.tsx
import React from 'react';
import axios from 'axios';
import { ServiceRegistry, ServiceProvider } from './infrastructure/di';
import { AuthServiceKey, HttpClientKey, LoggerServiceKey } from './infrastructure/services';
import { KeycloakAuthService } from './infrastructure/services/auth/KeycloakAuthService';
import keycloakConfig from './keycloak-config.json';

const registry = new ServiceRegistry();
const logger = new ConsoleLoggerService();
let authService: AuthService;

if (keycloakConfig.enabled) {
  authService = new KeycloakAuthService({
    url: keycloakConfig.url,
    realm: keycloakConfig.realm,
    clientId: keycloakConfig.clientId,
    logging: keycloakConfig.logging
  }, logger);
} else {
  authService = new GuestAuthService(logger);
}

const httpClient = axios.create({ baseURL: '/api' });

registry.register(LoggerServiceKey, () => logger);
registry.register(AuthServiceKey, () => authService);
registry.register(HttpClientKey, () => httpClient);

// Ağ isteklerine güncel JWT Token bilgisini otomatik ekleyen Interceptor yapısı
httpClient.interceptors.request.use(async (config) => {
  const token = await authService.getAccessToken();
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

```

### 2. Bağımlılık Enjeksiyonlu HTTP İstemci Tüketicisi (api.ts)

Arayüz modülleri asla rastgele ağ nesneleri oluşturmaz. Bunun yerine, React ağacı altındaki bileşenler interceptor ile sarmalanmış bu güvenli istemciye özel kancalar (hooks) aracılığıyla erişir:

```typescript
// src/services/api.ts
import { useService } from '../infrastructure/di';
import { HttpClientKey } from '../infrastructure/services';

/**
 * DI üzerinden yapılandırılmış Axios örneğine erişim sağlayan kanca (hook)
 */
export const useApi = () => {
  return useService(HttpClientKey);
};

// Kademeli geçiş uyumluluğu için geçici köprü bağlantısı
import axios from 'axios';
const api = axios.create({ baseURL: '/api' });
export default api;

```

## 🛠️ Öne Çıkan Modüler Özellikler

* **Yapay Zeka Öneri Arayüzü (RecommendationPage.tsx):** Kullanıcıların hedef yapay zeka modellerini/sağlayıcılarını seçmesine, anlık yiyecek arzusu (craving) girmesine ve kalıcı öneri geçmişine ulaşmasına olanak tanır.
* **Akıllı Stok Yönetimi (InventoryPage.tsx):** Kilerdeki malzemeleri takip eder, kalan raf ömürlerini ve son tüketim yaklaşımlarını görsel uyarılarla panoda listeler.
* **Rol Korumalı Yönetici Paneli (AdminPanel.tsx):** Yetkisiz erişimleri engellemek için Keycloak token rollerini (roles: ['ADMIN']) kontrol eden rota koruması ile korunan özel yönetim alanı.

---
