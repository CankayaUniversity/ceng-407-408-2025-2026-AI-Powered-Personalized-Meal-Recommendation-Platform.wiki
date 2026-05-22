
# Frontend & UI Integration

The frontend architecture of Me-Al is engineered as an enterprise-grade, highly scalable, and loosely coupled single-page application (SPA). Built using **React 18, TypeScript, and Vite**, the platform incorporates strict type safety, modular design patterns, and dependency injection (DI) to isolate structural infrastructure layers from the functional feature modules.

## 🎨 Design Philosophy & Layout Strategy

The user interface balances structural utility with modern aesthetic refinement. Utilizing **Tailwind CSS and Lucide React**, the system provides a clean, highly scannable dashboard layout designed around accessibility and dense telemetry tracking.

* **MainLayout Blueprint:** A centralized layout template featuring a fully collapsible navigation sidebar, context-aware routing indicators, and dynamic notification badges.
* **Localization Engine (i18n):** Native multi-language support (English and Turkish) managed through i18next, with runtime locale triggers seamlessly integrated into the shared sidebar components.

## 📁 Project Structure

To enforce separation of concerns, the directory scheme avoids direct coupling between layout views and side-effects. Code artifacts are systematically partitioned into specialized architectural domains within the src/ root:

```text
src/
├── assets/                 # Static assets, branding graphics, and global styles
├── components/             # Generic, low-level atomic UI elements (e.g., PrivateRoute)
├── features/               # Self-contained functional business domains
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

Platform security and service tracking are bound to an explicit **Dependency Injection (DI)** architecture driven by a centralized ServiceRegistry. The identity layer utilizes OpenID Connect (OIDC) protocols managed through the official keycloak-js adapter wrapped inside an abstract service layer.

### 1. Cryptographic Authentication Strategy (AuthService.ts)

The kimlik doğrulama layers are decoupled from concrete libraries via a clean interface contract, allowing seamless fallback strategies (e.g., swapping to a guest profile if Keycloak configurations are disabled):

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

The platform initiates background validation checks, hooks into token expiration triggers, and handles best-effort local storage/cookie invalidation during termination routines:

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

    async logout(redirectUri?: string): Promise<void> {
        this.authenticated = false;
        try {
            globalThis.sessionStorage?.clear();
            globalThis.localStorage?.removeItem('auth');
            globalThis.localStorage?.removeItem('user');
        } catch (e) {
            this.logger.warn?.('Storage clear failed (non-blocking)', e as Error);
        }
        // ... Best-effort cookie teardown and runtime redirect to identity server ...
        await this.keycloak.logout({
            redirectUri: redirectUri || globalThis.location?.origin
        });
    }
// ...

```

## 🔄 Network Routing & Automated Interceptors

All application-wide HTTP requests are centralized through an asynchronous Axios interceptor layer instantiated at the bootstrap lifecycle stage.

```text
┌──────────────────────────────┐       Asynchronous JWT       ┌──────────────────────────────┐
│       React App Entry        ├─────────────────────────────>│       meal-backend API       │
│         (App.tsx)            │      Appends Bearer Header   │        (Base: /api)          │
└──────────────┬───────────────┘                              └──────────────────────────────┘
               │
               │ useApi() Resolution via DI Hook
               ▼
┌──────────────────────────────┐
│       Feature Modules        │
│  (Inventory, AI Planner, ..) │
└──────────────────────────────┘

```

### 1. Application Entry Pipeline (App.tsx)

The initialization tree maps dependencies, configures runtime switches based on keycloak-config.json, and hooks up token injection logic directly into the HTTP instance:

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

Feature modules never declare arbitrary network singletons. Instead, they fetch the managed, interceptor-wrapped instance safely down the React tree using specialized hooks:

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

// Legacy bridge for incremental migration compatibility
import axios from 'axios';
const api = axios.create({ baseURL: '/api' });
export default api;

```

## 🛠️ Feature Modules Highlights

* **AI Recommendation Platform (RecommendationPage.tsx):** Provides a robust dashboard allowing configuration of AI models and providers, custom craving parameter entry, and access to persistent tracking tables.
* **Smart Stock Control (InventoryPage.tsx):** Monitors active pantry components, showing tracking metrics and shelf-life warning signals.
* **Role Guarded Admin Panel (AdminPanel.tsx):** Protected view layer that blocks unauthorized users by validating Keycloak access structures (roles: ['ADMIN']).

---
