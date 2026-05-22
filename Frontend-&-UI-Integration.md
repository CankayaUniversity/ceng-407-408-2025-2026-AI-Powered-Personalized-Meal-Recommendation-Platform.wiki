
# Frontend & UI Integration

The frontend architecture of the proejct is engineered as an enterprise-grade, highly scalable, and loosely coupled single-page application (SPA). Built using **React 18, TypeScript, and Vite**, the platform incorporates strict type safety, modular design patterns, and a dependency injection (DI) structure that isolates core infrastructure layers from the functional business modules (features).

## 🎨 Design Philosophy & Layout Strategy

The user interface balances structural utility with modern and minimalist aesthetic refinement. Utilizing **Tailwind CSS and Lucide React**, the system provides a clean, highly scannable dashboard layout designed around accessibility, dense data presentation, and telemetry tracking.

* **MainLayout Blueprint:** A centralized template featuring a fully collapsible navigation sidebar, context-aware dynamic routing indicators, and contextual notification badges.
* **Localization Engine (i18n):** Native multi-language support (English and Turkish) managed through i18next, with runtime locale switchers seamlessly integrated into the shared sidebar components.

## 📁 Project Structure

To enforce absolute separation of concerns, the directory scheme avoids direct coupling between layout views and side-effects. Code artifacts are systematically partitioned into specialized architectural domains within the src/ root:

```text
src/
├── assets/                 # Static assets, branding graphics, and global styles
├── components/             # Generic, low-level atomic UI elements (e.g., PrivateRoute)
├── features/               # Self-contained functional business domains (Modules)
│   ├── about/              # Informational project overviews (AboutPage.tsx)
│   ├── admin/              # User/role management matrices (AdminPanel.tsx)
│   ├── consumption/        # Tracked nutritional history dashboards
│   ├── dashboard/          # Metric telemetry and summary statistics (Dashboard.tsx)
│   ├── inventory/          # Smart stock tracking interfaces (InventoryPage.tsx)
│   ├── landing-page/       # Public-facing application gateway view (LandingPage.tsx)
│   ├── notifications/      # Real-time warning alert center (NotificationsPage.tsx)
│   ├── profile/            # User account personalization forms (Profile.tsx)
│   ├── recipes/            # Recipe discovery matrix and grids (RecipeList.tsx)
│   └── recommendations/    # AI-powered suggestion controls (RecommendationPage.tsx)
├── i18n/                   # Multi-language configuration matrices and keys
├── infrastructure/         # Core infrastructural foundations
│   ├── auth/               # AuthGate, AuthContext, and secure routing pipelines
│   ├── di/                 # ServiceRegistry container definitions and injectors
│   ├── services/           # Service definitions, logger wrappers, and auth layers
│   ├── theme/              # Shared dark/light context definitions
│   └── ui/                 # Definition and localized interface layouts
└── services/               # Common API service providers and HTTP layer hooks

```

## 🔐 Dependency Injection & Authentication Integration

Platform services and infrastructure management are bound to an explicit **Dependency Injection (DI)** architecture driven by a centralized ServiceRegistry. The identity layer utilizes OpenID Connect (OIDC) protocols managed through the official keycloak-js adapter wrapped inside an abstract service layer.

### 1. Authentication Service Contract (AuthService.ts)

The authentication processes are completely decoupled from concrete libraries via an interface contract. This allows seamless fallback strategies—such as swapping to a guest profile (GuestAuthService) if Keycloak configurations are disabled—without disrupting the system:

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

### 2. Enterprise Keycloak Logic (KeycloakAuthService.ts)

The platform monitors token expiration times in the background, automatically refreshes expiring tokens using ensureToken, and handles a best-effort local storage and cookie cleanup during the secure logout process:

```typescript
// src/infrastructure/services/auth/KeycloakAuthService.ts
import Keycloak from 'keycloak-js';
import type {LoggerService} from '../logging/LoggerService';
import type {AuthService} from './AuthService';
import {AuthUser} from "../../auth/AuthContext";

// ... Configuration bounds and listener mappings ...
    async getAccessToken(): Promise<string | null> {
        if (!this.keycloak.token) {
            return null;
        }
        await this.ensureToken(30);
        return this.keycloak.token || null;
    }

    /**
     * Cookie/storage cleanup during logout flow
     *
     * Current behavior (minimal and secure):
     * - Only auth-related keys are targeted: localStorage('auth','user'), sessionStorage (full wipe).
     * - Best-effort deletion is performed on the cookie side (JSESSIONID, KC_RESTART, etc.).
     * - Final completion is server-side session/token invalidation via Keycloak `logout()`.
     */
    async logout(redirectUri?: string): Promise<void> {
        this.authenticated = false;

        // Minimal and secure: Clear application-scope storage and basic cookies
        try {
            // Local/Session storage cleanup (only for the current origin)
            globalThis.sessionStorage?.clear();
            // If you want to preserve application data, you can selectively remove specific keys here
            globalThis.localStorage?.removeItem('auth');
            globalThis.localStorage?.removeItem('user');
        } catch (e) {
            this.logger.warn?.('Storage clear failed (non-blocking)', e as Error);
        }

        try {
            // Simple cookie cleanup: best-effort for path and domain variations
            const cookieStr = globalThis.document?.cookie ?? '';
            const cookies = cookieStr ? cookieStr.split(';') : [];
            for (const raw of cookies) {
                const name = raw.split('=')[0]?.trim();
                if (!name) continue;
                // Target common cookies associated with the application (general cleanup)
                const candidates = ['JSESSIONID', 'KC_RESTART', name];
                for (const c of candidates) {
                    if (globalThis.document) { globalThis.document.cookie = `${c}=; Max-Age=0; path=/;`; }
                    // Domain variation (current host)
                    if (globalThis.document) { globalThis.document.cookie = `${c}=; Max-Age=0; path=/; domain=${globalThis.location?.hostname}`; }
                }
            }
        } catch (e) {
            this.logger.warn?.('Cookie clear failed (non-blocking)', e as Error);
        }

        await this.keycloak.logout({
            redirectUri: redirectUri || globalThis.location?.origin
        });
    }
// ...

```

## 🔄 Network Routing & Automated Interceptors

All application-wide HTTP requests are centralized through an asynchronous Axios interceptor layer instantiated during the application bootstrap lifecycle stage.

```text
┌──────────────────────────────┐         Asynchronous JWT         ┌──────────────────────────────┐
│      Application Entry       ├─────────────────────────────>│       meal-backend API       │
│         (App.tsx)            │      Bearer Header Injection │         (Base: /api)          │
└──────────────┬───────────────┘                              └──────────────────────────────┘
               │
               │ useApi() Hook Resolution via DI
               ▼
┌──────────────────────────────┐
│       Feature Modules        │
│  (Inventory, AI Planner, ..) │
└──────────────────────────────┘

```

### 1. Application Entry Pipeline (App.tsx)

The initialization tree maps components, configures runtime service switches based on keycloak-config.json, and hooks the token injection logic directly into the HTTP client instance:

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

// Request interceptor automatically attaches fresh JWT context from authService
httpClient.interceptors.request.use(async (config) => {
  const token = await authService.getAccessToken();
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

```

### 2. Dependency Injected HTTP Client Consumer (api.ts)

Feature modules never declare arbitrary network singletons. Instead, components within the React tree safely fetch the managed, interceptor-wrapped client instance using specialized hooks:

```typescript
// src/services/api.ts
import { useService } from '../infrastructure/di';
import { HttpClientKey } from '../infrastructure/services';

/**
 * Hook to access the configured Axios instance through DI
 */
export const useApi = () => {
  return useService(HttpClientKey);
};

// Temporary bridge for existing code that imports 'api' directly
import axios from 'axios';
const api = axios.create({ baseURL: '/api' });
export default api;

```

## 🛠️ Modularity & Feature Highlights

* **AI Recommendation Engine (RecommendationPage.tsx):** Provides a comprehensive dashboard allowing configuration of AI models and providers, fluid craving parameter entry, and access to persistent tracking histories.
* **Smart Stock Control (InventoryPage.tsx):** Monitors active pantry elements, displaying shelf-life tracking metrics and countdown visual triggers.
* **Role-Guarded Admin Panel (AdminPanel.tsx):** Protected view layer that blocks unauthorized actions by validating Keycloak access structures (roles: ['ADMIN']).

---