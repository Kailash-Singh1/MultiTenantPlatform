# Multi-Tenant WMS Frontend Architecture

## Complete Technical Specification for Large-Scale Deployment

**Tech Stack**: React.js 18+ | Vite 5+ | Redux Toolkit (RTK Query) | Formik + Yup | Tailwind CSS

---

## Executive Summary

This document outlines a comprehensive frontend architecture for a multi-tenant Warehouse Management System (WMS) supporting multiple networks, destinations, and user roles. The architecture leverages React with Vite for fast development, Redux Toolkit for state management, RTK Query for server state, Formik + Yup for form handling, and Tailwind CSS for styling.

---

## 1. High-Level Architecture Overview

### 1.1 Application Structure

The system requires **three distinct frontend applications** sharing a common codebase through a monorepo structure:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           MONOREPO STRUCTURE                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐                │
│  │  WMS App     │   │  Network     │   │  Destination │                │
│  │  Dashboard   │   │  Dashboard   │   │  Dashboard   │                │
│  │              │   │              │   │              │                │
│  │ wms.domain   │   │ network.     │   │ {dest}.      │                │
│  │ .com         │   │ domain.com   │   │ domain.com   │                │
│  └──────────────┘   └──────────────┘   └──────────────┘                │
│         │                  │                  │                        │
│         └──────────────────┼──────────────────┘                        │
│                            ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    SHARED PACKAGES                               │   │
│  │                                                                   │   │
│  │  @wms/ui-components   │  @wms/api-client   │  @wms/auth          │   │
│  │  @wms/hooks           │  @wms/utils        │  @wms/types         │   │
│  │  @wms/store           │  @wms/i18n         │  @wms/theme-engine  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Technology Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| Framework | React 18+ | Component-based UI, large ecosystem, hooks |
| Build Tool | Vite 5+ | Fast HMR, optimized builds, ESM-native |
| Language | TypeScript 5+ | Type safety, better DX, compile-time error catching |
| State Management | Redux Toolkit + RTK Query | Centralized state, built-in caching, API integration |
| Styling | Tailwind CSS + CSS Variables | Dynamic theming, utility-first, small bundle |
| Monorepo | Turborepo | Fast builds, caching, dependency management |
| Component Library | Radix UI + Custom Design System | Accessible primitives, fully customizable |
| Forms | Formik + Yup | Declarative forms, schema validation |
| Tables | TanStack Table | Virtual scrolling, sorting, filtering at scale |
| Charts | Recharts | Dashboard visualizations |
| Routing | React Router 6+ | Client-side routing, nested routes, loaders |
| Real-time | Socket.io Client | WebSocket connections for live updates |
| Testing | Vitest + Playwright | Unit and E2E testing |

---

## 2. Monorepo Structure

### 2.1 Directory Layout

```
wms-frontend/
├── apps/
│   ├── wms-dashboard/              # Warehouse staff application
│   │   ├── src/
│   │   │   ├── main.tsx            # Entry point
│   │   │   ├── App.tsx             # Root component with providers
│   │   │   ├── routes/             # Route definitions
│   │   │   │   ├── index.tsx       # Route configuration
│   │   │   │   ├── receiving/
│   │   │   │   ├── inspection/
│   │   │   │   └── storage/
│   │   │   ├── pages/              # Page components
│   │   │   ├── components/         # App-specific components
│   │   │   ├── hooks/              # App-specific hooks
│   │   │   └── lib/                # App-specific utilities
│   │   ├── index.html
│   │   ├── vite.config.ts
│   │   └── package.json
│   │
│   ├── network-dashboard/          # Network admin application
│   │   ├── src/
│   │   │   ├── main.tsx
│   │   │   ├── App.tsx
│   │   │   ├── routes/
│   │   │   ├── pages/
│   │   │   ├── components/
│   │   │   └── lib/
│   │   ├── vite.config.ts
│   │   └── package.json
│   │
│   └── destination-dashboard/      # Destination staff + customer app
│       ├── src/
│       │   ├── main.tsx
│       │   ├── App.tsx
│       │   ├── routes/
│       │   ├── pages/
│       │   ├── components/
│       │   └── lib/
│       ├── vite.config.ts
│       └── package.json
│
├── packages/
│   ├── ui/                         # Shared UI component library
│   │   ├── src/
│   │   │   ├── components/
│   │   │   │   ├── primitives/     # Button, Input, Select, etc.
│   │   │   │   ├── composite/      # DataTable, FormField, Modal, etc.
│   │   │   │   └── layouts/        # PageLayout, Sidebar, Header
│   │   │   ├── hooks/
│   │   │   └── index.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── store/                      # Redux store configuration
│   │   ├── src/
│   │   │   ├── index.ts            # Store setup
│   │   │   ├── slices/             # Redux slices
│   │   │   │   ├── authSlice.ts
│   │   │   │   ├── uiSlice.ts
│   │   │   │   └── index.ts
│   │   │   ├── api/                # RTK Query API definitions
│   │   │   │   ├── baseApi.ts
│   │   │   │   ├── packagesApi.ts
│   │   │   │   ├── customersApi.ts
│   │   │   │   ├── preAlertsApi.ts
│   │   │   │   └── index.ts
│   │   │   └── hooks.ts            # Typed hooks
│   │   └── package.json
│   │
│   ├── auth/                       # Authentication package
│   │   ├── src/
│   │   │   ├── AuthProvider.tsx
│   │   │   ├── hooks/
│   │   │   │   ├── useAuth.ts
│   │   │   │   └── usePermissions.ts
│   │   │   ├── guards/
│   │   │   │   ├── RouteGuard.tsx
│   │   │   │   └── RoleGuard.tsx
│   │   │   ├── utils/
│   │   │   │   └── permissions.ts
│   │   │   └── types.ts
│   │   └── package.json
│   │
│   ├── theme-engine/               # Dynamic theming system
│   │   ├── src/
│   │   │   ├── ThemeProvider.tsx
│   │   │   ├── hooks.ts
│   │   │   ├── utils.ts
│   │   │   └── types.ts
│   │   └── package.json
│   │
│   ├── forms/                      # Shared form configurations
│   │   ├── src/
│   │   │   ├── schemas/            # Yup validation schemas
│   │   │   │   ├── auth.ts
│   │   │   │   ├── preAlert.ts
│   │   │   │   ├── customer.ts
│   │   │   │   └── index.ts
│   │   │   ├── components/         # Formik field wrappers
│   │   │   │   ├── FormInput.tsx
│   │   │   │   ├── FormSelect.tsx
│   │   │   │   ├── FormTextarea.tsx
│   │   │   │   └── index.ts
│   │   │   └── index.ts
│   │   └── package.json
│   │
│   ├── types/                      # Shared TypeScript types
│   │   ├── src/
│   │   │   ├── entities/           # Package, Customer, etc.
│   │   │   ├── api/                # Request/Response types
│   │   │   ├── auth/               # User, Role, Permission
│   │   │   └── index.ts
│   │   └── package.json
│   │
│   ├── utils/                      # Shared utilities
│   │   ├── src/
│   │   │   ├── formatting/         # Date, currency, numbers
│   │   │   ├── validation/         # Helper validators
│   │   │   └── helpers/            # General utilities
│   │   └── package.json
│   │
│   ├── i18n/                       # Internationalization
│   │   ├── src/
│   │   │   ├── locales/            # Translation files
│   │   │   ├── I18nProvider.tsx
│   │   │   └── hooks.ts
│   │   └── package.json
│   │
│   └── config/                     # Shared configurations
│       ├── eslint/
│       ├── typescript/
│       ├── tailwind/
│       └── vite/
│
├── turbo.json                      # Turborepo configuration
├── package.json                    # Root package.json
├── pnpm-workspace.yaml             # Workspace configuration
└── tsconfig.json                   # Base TypeScript config
```

### 2.2 Root Package Configuration

```json
{
  "name": "wms-frontend",
  "private": true,
  "workspaces": ["apps/*", "packages/*"],
  "scripts": {
    "dev": "turbo run dev",
    "dev:wms": "turbo run dev --filter=wms-dashboard",
    "dev:network": "turbo run dev --filter=network-dashboard",
    "dev:destination": "turbo run dev --filter=destination-dashboard",
    "build": "turbo run build",
    "test": "turbo run test",
    "lint": "turbo run lint",
    "typecheck": "turbo run typecheck"
  },
  "devDependencies": {
    "turbo": "^2.0.0",
    "typescript": "^5.4.0"
  }
}
```

### 2.3 Turborepo Configuration

```json
{
  "$schema": "https://turbo.build/schema.json",
  "globalDependencies": ["**/.env.*local"],
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "lint": {},
    "typecheck": {
      "dependsOn": ["^build"]
    },
    "test": {
      "dependsOn": ["^build"]
    }
  }
}
```

### 2.4 Vite Configuration (Shared Base)

```typescript
// packages/config/vite/base.config.ts

import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tsconfigPaths from 'vite-tsconfig-paths';

export function createBaseConfig(options: { port: number }) {
  return defineConfig({
    plugins: [react(), tsconfigPaths()],
    server: {
      port: options.port,
      strictPort: true,
    },
    build: {
      sourcemap: true,
      rollupOptions: {
        output: {
          manualChunks: {
            vendor: ['react', 'react-dom', 'react-router-dom'],
            redux: ['@reduxjs/toolkit', 'react-redux'],
            forms: ['formik', 'yup'],
            ui: ['@radix-ui/react-dialog', '@radix-ui/react-dropdown-menu'],
          },
        },
      },
    },
    define: {
      'process.env': {},
    },
  });
}
```

```typescript
// apps/wms-dashboard/vite.config.ts

import { createBaseConfig } from '@wms/config/vite';

export default createBaseConfig({ port: 3000 });
```

---

## 3. Dynamic Theming System

### 3.1 Theme Architecture

The theming system supports three levels of branding:

```
┌─────────────────────────────────────────────────────────────────┐
│                     THEME HIERARCHY                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Level 1: Base Theme (System Defaults)                         │
│  ├── Typography scale                                          │
│  ├── Spacing scale                                              │
│  ├── Border radius                                              │
│  ├── Shadow definitions                                         │
│  └── Animation timings                                          │
│                                                                 │
│  Level 2: Network Theme (Applied to Network Dashboard)          │
│  ├── Primary color (from API)                                   │
│  ├── Logo (from API)                                            │
│  ├── Favicon (from API)                                         │
│  └── Computed color palette                                     │
│                                                                 │
│  Level 3: Destination Theme (Applied to Destination Dashboard)  │
│  ├── Primary color (from API)                                   │
│  ├── Logo (from API)                                            │
│  ├── Favicon (from API)                                         │
│  ├── Currency format                                            │
│  ├── Timezone                                                   │
│  └── Computed color palette                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Theme Provider Implementation

```typescript
// packages/theme-engine/src/ThemeProvider.tsx

import { createContext, useContext, useEffect, useState, ReactNode } from 'react';
import { generateColorPalette, lighten, darken } from './utils';
import type { BrandingConfig, Theme } from './types';

interface ThemeContextValue {
  theme: Theme;
  branding: BrandingConfig | null;
  isLoading: boolean;
  updateBranding: (config: BrandingConfig) => void;
}

const ThemeContext = createContext<ThemeContextValue | null>(null);

interface ThemeProviderProps {
  children: ReactNode;
  brandingEndpoint: string;
  identifier: string;
}

const defaultTheme: Theme = {
  colors: {
    primary: {
      50: '#eff6ff',
      100: '#dbeafe',
      200: '#bfdbfe',
      300: '#93c5fd',
      400: '#60a5fa',
      500: '#3b82f6',
      600: '#2563eb',
      700: '#1d4ed8',
      800: '#1e40af',
      900: '#1e3a8a',
      950: '#172554',
    },
  },
};

export function ThemeProvider({ 
  children,
  brandingEndpoint,
  identifier 
}: ThemeProviderProps) {
  const [branding, setBranding] = useState<BrandingConfig | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    async function fetchBranding() {
      try {
        const response = await fetch(`${brandingEndpoint}?id=${identifier}`);
        const data = await response.json();
        setBranding(data);
        applyThemeToDocument(data);
      } catch (error) {
        console.error('Failed to fetch branding:', error);
      } finally {
        setIsLoading(false);
      }
    }
    
    fetchBranding();
  }, [brandingEndpoint, identifier]);

  const theme = branding ? generateTheme(branding) : defaultTheme;

  return (
    <ThemeContext.Provider value={{ theme, branding, isLoading, updateBranding: setBranding }}>
      {children}
    </ThemeContext.Provider>
  );
}

function applyThemeToDocument(config: BrandingConfig) {
  const root = document.documentElement;
  const palette = generateColorPalette(config.primaryColor);
  
  // Apply CSS custom properties
  Object.entries(palette).forEach(([key, value]) => {
    root.style.setProperty(`--color-${key}`, value);
  });

  // Update favicon dynamically
  const favicon = document.querySelector("link[rel='icon']") as HTMLLinkElement;
  if (favicon && config.faviconUrl) {
    favicon.href = config.faviconUrl;
  }

  // Update document title
  if (config.companyName) {
    document.title = `${config.companyName} - Dashboard`;
  }
}

function generateTheme(config: BrandingConfig): Theme {
  return {
    colors: {
      primary: generateColorPalette(config.primaryColor),
    },
  };
}

function generateColorPalette(primaryColor: string) {
  return {
    50: lighten(primaryColor, 0.95),
    100: lighten(primaryColor, 0.9),
    200: lighten(primaryColor, 0.75),
    300: lighten(primaryColor, 0.6),
    400: lighten(primaryColor, 0.4),
    500: primaryColor,
    600: darken(primaryColor, 0.1),
    700: darken(primaryColor, 0.25),
    800: darken(primaryColor, 0.4),
    900: darken(primaryColor, 0.55),
    950: darken(primaryColor, 0.7),
  };
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
}
```

### 3.3 Tailwind Configuration with CSS Variables

```css
/* packages/config/tailwind/theme.css */

:root {
  /* Base system colors (always available) */
  --color-background: 255 255 255;
  --color-foreground: 10 10 10;
  --color-muted: 245 245 245;
  --color-muted-foreground: 115 115 115;
  --color-border: 229 229 229;
  
  /* Semantic colors */
  --color-success: 34 197 94;
  --color-warning: 234 179 8;
  --color-error: 239 68 68;
  --color-info: 59 130 246;
  
  /* Primary color palette (overridden by branding API) */
  --color-primary-50: 239 246 255;
  --color-primary-100: 219 234 254;
  --color-primary-200: 191 219 254;
  --color-primary-300: 147 197 253;
  --color-primary-400: 96 165 250;
  --color-primary-500: 59 130 246;
  --color-primary-600: 37 99 235;
  --color-primary-700: 29 78 216;
  --color-primary-800: 30 64 175;
  --color-primary-900: 30 58 138;
  --color-primary-950: 23 37 84;
  
  /* Typography */
  --font-sans: 'Inter', system-ui, sans-serif;
  --font-mono: 'JetBrains Mono', monospace;
  
  /* Border radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-full: 9999px;
  
  /* Shadows */
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);
}

/* Dark mode support */
.dark {
  --color-background: 10 10 10;
  --color-foreground: 250 250 250;
  --color-muted: 38 38 38;
  --color-muted-foreground: 163 163 163;
  --color-border: 38 38 38;
}
```

```typescript
// packages/config/tailwind/tailwind.config.ts

import type { Config } from 'tailwindcss';

const config: Config = {
  content: [
    './src/**/*.{js,ts,jsx,tsx}',
    '../../packages/ui/src/**/*.{js,ts,jsx,tsx}',
  ],
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        background: 'rgb(var(--color-background) / <alpha-value>)',
        foreground: 'rgb(var(--color-foreground) / <alpha-value>)',
        muted: {
          DEFAULT: 'rgb(var(--color-muted) / <alpha-value>)',
          foreground: 'rgb(var(--color-muted-foreground) / <alpha-value>)',
        },
        border: 'rgb(var(--color-border) / <alpha-value>)',
        primary: {
          50: 'rgb(var(--color-primary-50) / <alpha-value>)',
          100: 'rgb(var(--color-primary-100) / <alpha-value>)',
          200: 'rgb(var(--color-primary-200) / <alpha-value>)',
          300: 'rgb(var(--color-primary-300) / <alpha-value>)',
          400: 'rgb(var(--color-primary-400) / <alpha-value>)',
          500: 'rgb(var(--color-primary-500) / <alpha-value>)',
          600: 'rgb(var(--color-primary-600) / <alpha-value>)',
          700: 'rgb(var(--color-primary-700) / <alpha-value>)',
          800: 'rgb(var(--color-primary-800) / <alpha-value>)',
          900: 'rgb(var(--color-primary-900) / <alpha-value>)',
          950: 'rgb(var(--color-primary-950) / <alpha-value>)',
        },
        success: 'rgb(var(--color-success) / <alpha-value>)',
        warning: 'rgb(var(--color-warning) / <alpha-value>)',
        error: 'rgb(var(--color-error) / <alpha-value>)',
        info: 'rgb(var(--color-info) / <alpha-value>)',
      },
      fontFamily: {
        sans: ['var(--font-sans)'],
        mono: ['var(--font-mono)'],
      },
      borderRadius: {
        sm: 'var(--radius-sm)',
        md: 'var(--radius-md)',
        lg: 'var(--radius-lg)',
        xl: 'var(--radius-xl)',
      },
      boxShadow: {
        sm: 'var(--shadow-sm)',
        md: 'var(--shadow-md)',
        lg: 'var(--shadow-lg)',
      },
    },
  },
  plugins: [],
};

export default config;
```

---

## 4. Authentication & Authorization Architecture

### 4.1 Auth Flow Diagram

```
┌────────────────────────────────────────────────────────────────────────┐
│                        AUTHENTICATION FLOW                              │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  1. USER OPENS APP                                                     │
│     │                                                                  │
│     ▼                                                                  │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │  Fetch Branding (Public Endpoint - No Auth Required)              │ │
│  │  GET /api/branding?identifier={subdomain}                         │ │
│  │  Returns: logo, colors, company name, favicon                     │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│     │                                                                  │
│     ▼                                                                  │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │  Display Branded Login Page                                       │ │
│  │  User enters credentials                                          │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│     │                                                                  │
│     ▼                                                                  │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │  POST /api/auth/login                                             │ │
│  │  Body: { email, password }                                        │ │
│  │  Returns: { accessToken, refreshToken, user }                     │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│     │                                                                  │
│     ▼                                                                  │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │  Store Tokens                                                     │ │
│  │  - Access token: Redux store (memory)                             │ │
│  │  - Refresh token: HttpOnly cookie (set by server)                 │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│     │                                                                  │
│     ▼                                                                  │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │  Redirect Based on Role                                           │ │
│  │  - SUPERUSER → /admin                                             │ │
│  │  - NETWORK_ADMIN → /network/dashboard                             │ │
│  │  - DESTINATION_ADMIN → /dashboard                                 │ │
│  │  - CUSTOMER → /my-packages                                        │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Role-Based Access Control (RBAC)

```typescript
// packages/auth/src/types.ts

export enum UserRole {
  // Global roles
  SUPERUSER = 'SUPERUSER',
  
  // WMS roles
  WMS_OPERATOR = 'WMS_OPERATOR',
  WMS_RECEIVER = 'WMS_RECEIVER',
  WMS_INSPECTOR = 'WMS_INSPECTOR',
  WMS_STORAGE = 'WMS_STORAGE',
  
  // Network roles
  NETWORK_ADMIN = 'NETWORK_ADMIN',
  NETWORK_MANAGER = 'NETWORK_MANAGER',
  
  // Destination roles
  DESTINATION_ADMIN = 'DESTINATION_ADMIN',
  COMPLIANCE_OFFICER = 'COMPLIANCE_OFFICER',
  CUSTOMER_SERVICE = 'CUSTOMER_SERVICE',
  DELIVERY_AGENT = 'DELIVERY_AGENT',
  FINANCE = 'FINANCE',
  
  // Customer role
  CUSTOMER = 'CUSTOMER',
}

export interface Permission {
  resource: string;
  actions: ('create' | 'read' | 'update' | 'delete' | 'manage')[];
}

export interface User {
  id: string;
  email: string;
  fullName: string;
  role: UserRole;
  networkCode?: string;
  destinationCode?: string;
  accountNumber?: string;
  permissions: Permission[];
}
```

### 4.3 Permission Matrix

```typescript
// packages/auth/src/permissions.ts

import { UserRole, Permission } from './types';

export const ROLE_PERMISSIONS: Record<UserRole, Permission[]> = {
  [UserRole.SUPERUSER]: [
    { resource: '*', actions: ['manage'] }
  ],
  
  [UserRole.WMS_RECEIVER]: [
    { resource: 'packages', actions: ['read', 'create'] },
    { resource: 'pre-alerts', actions: ['read'] },
  ],
  
  [UserRole.WMS_INSPECTOR]: [
    { resource: 'packages', actions: ['read', 'update'] },
    { resource: 'inspections', actions: ['create', 'read', 'update'] },
    { resource: 'items', actions: ['create', 'read', 'update', 'delete'] },
  ],
  
  [UserRole.NETWORK_ADMIN]: [
    { resource: 'destinations', actions: ['manage'] },
    { resource: 'network-staff', actions: ['manage'] },
    { resource: 'manifests', actions: ['manage'] },
    { resource: 'network-fees', actions: ['manage'] },
    { resource: 'packages', actions: ['read'] },
  ],
  
  [UserRole.DESTINATION_ADMIN]: [
    { resource: 'destination-staff', actions: ['manage'] },
    { resource: 'packages', actions: ['read', 'update'] },
    { resource: 'customers', actions: ['manage'] },
    { resource: 'tariffs', actions: ['manage'] },
    { resource: 'authorization', actions: ['create'] },
    { resource: 'customs', actions: ['manage'] },
    { resource: 'delivery', actions: ['manage'] },
  ],
  
  [UserRole.COMPLIANCE_OFFICER]: [
    { resource: 'packages', actions: ['read', 'update'] },
    { resource: 'tariffs', actions: ['create', 'read', 'update'] },
    { resource: 'invoices', actions: ['read', 'update'] },
  ],
  
  [UserRole.CUSTOMER]: [
    { resource: 'own-packages', actions: ['read'] },
    { resource: 'pre-alerts', actions: ['create', 'read', 'update', 'delete'] },
    { resource: 'own-profile', actions: ['read', 'update'] },
    { resource: 'shipping-options', actions: ['read', 'create'] },
    { resource: 'payments', actions: ['create', 'read'] },
  ],
};

export function hasPermission(user: User, required: Permission): boolean {
  // Superuser has all permissions
  if (user.role === UserRole.SUPERUSER) return true;
  
  const userPermissions = ROLE_PERMISSIONS[user.role] || [];
  
  return userPermissions.some((permission) => {
    // Wildcard resource
    if (permission.resource === '*') return true;
    
    // Check specific resource
    if (permission.resource !== required.resource) return false;
    
    // Check if user has all required actions
    if (permission.actions.includes('manage')) return true;
    
    return required.actions.every((action) =>
      permission.actions.includes(action)
    );
  });
}
```

### 4.4 Auth Guard Component

```typescript
// packages/auth/src/guards/RouteGuard.tsx

import { useEffect } from 'react';
import { useNavigate, useLocation } from 'react-router-dom';
import { useAuth } from '../hooks/useAuth';
import { hasPermission } from '../utils/permissions';
import type { Permission, UserRole } from '../types';
import { LoadingScreen } from '@wms/ui';

interface RouteGuardProps {
  children: React.ReactNode;
  requiredPermissions?: Permission[];
  requiredRoles?: UserRole[];
  redirectTo?: string;
}

export function RouteGuard({
  children,
  requiredPermissions = [],
  requiredRoles = [],
  redirectTo = '/login',
}: RouteGuardProps) {
  const { user, isLoading, isAuthenticated } = useAuth();
  const navigate = useNavigate();
  const location = useLocation();

  useEffect(() => {
    if (isLoading) return;

    if (!isAuthenticated) {
      navigate(`${redirectTo}?returnUrl=${encodeURIComponent(location.pathname)}`, {
        replace: true,
      });
      return;
    }

    // Check role requirements
    if (requiredRoles.length > 0 && !requiredRoles.includes(user!.role)) {
      navigate('/unauthorized', { replace: true });
      return;
    }

    // Check permission requirements
    for (const permission of requiredPermissions) {
      if (!hasPermission(user!, permission)) {
        navigate('/unauthorized', { replace: true });
        return;
      }
    }
  }, [isLoading, isAuthenticated, user, requiredRoles, requiredPermissions, navigate, location, redirectTo]);

  if (isLoading) {
    return <LoadingScreen />;
  }

  if (!isAuthenticated) {
    return null;
  }

  return <>{children}</>;
}
```

### 4.5 useAuth Hook

```typescript
// packages/auth/src/hooks/useAuth.ts

import { useCallback } from 'react';
import { useAppSelector, useAppDispatch } from '@wms/store';
import { 
  selectUser, 
  selectIsAuthenticated, 
  selectIsLoading,
  setCredentials,
  logout as logoutAction,
} from '@wms/store/slices/authSlice';
import { useLoginMutation, useLogoutMutation } from '@wms/store/api/authApi';

export function useAuth() {
  const dispatch = useAppDispatch();
  const user = useAppSelector(selectUser);
  const isAuthenticated = useAppSelector(selectIsAuthenticated);
  const isLoading = useAppSelector(selectIsLoading);
  
  const [loginMutation, { isLoading: isLoginLoading }] = useLoginMutation();
  const [logoutMutation] = useLogoutMutation();

  const login = useCallback(async (email: string, password: string) => {
    const result = await loginMutation({ email, password }).unwrap();
    dispatch(setCredentials({ user: result.user, token: result.accessToken }));
    return result;
  }, [dispatch, loginMutation]);

  const logout = useCallback(async () => {
    await logoutMutation().unwrap();
    dispatch(logoutAction());
  }, [dispatch, logoutMutation]);

  return {
    user,
    isAuthenticated,
    isLoading: isLoading || isLoginLoading,
    login,
    logout,
  };
}
```

---

## 5. State Management Architecture

### 5.1 State Categories

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        STATE ARCHITECTURE                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    SERVER STATE (RTK Query)                      │   │
│  │                                                                   │   │
│  │  • Package data                • Inspection records              │   │
│  │  • Customer profiles           • Manifest data                   │   │
│  │  • Tariff codes                • Destination settings            │   │
│  │  • Pre-alerts                  • Notifications                   │   │
│  │                                                                   │   │
│  │  Characteristics:                                                 │   │
│  │  - Fetched from API            - Cacheable                       │   │
│  │  - Refetchable                 - Background updates              │   │
│  │  - Optimistic updates          - Pagination support              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    CLIENT STATE (Redux Slices)                   │   │
│  │                                                                   │   │
│  │  • Auth tokens                 • UI preferences                  │   │
│  │  • Current user                • Sidebar collapsed state         │   │
│  │  • Selected items              • Modal states                    │   │
│  │  • Form drafts                 • Filter/sort preferences         │   │
│  │                                                                   │   │
│  │  Characteristics:                                                 │   │
│  │  - UI-specific                 - Transient                       │   │
│  │  - Local to device             - Fast access                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    URL STATE (React Router)                      │   │
│  │                                                                   │   │
│  │  • Current page                • Search query                    │   │
│  │  • Active filters              • Pagination params               │   │
│  │  • Sort order                  • Selected tab                    │   │
│  │                                                                   │   │
│  │  Characteristics:                                                 │   │
│  │  - Shareable                   - Browser history                 │   │
│  │  - Bookmarkable                - Deep linking                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Store Configuration

```typescript
// packages/store/src/index.ts

import { configureStore } from '@reduxjs/toolkit';
import { setupListeners } from '@reduxjs/toolkit/query';
import { baseApi } from './api/baseApi';
import authReducer from './slices/authSlice';
import uiReducer from './slices/uiSlice';

export const createStore = () => {
  const store = configureStore({
    reducer: {
      [baseApi.reducerPath]: baseApi.reducer,
      auth: authReducer,
      ui: uiReducer,
    },
    middleware: (getDefaultMiddleware) =>
      getDefaultMiddleware({
        serializableCheck: {
          ignoredActions: ['persist/PERSIST'],
        },
      }).concat(baseApi.middleware),
    devTools: import.meta.env.DEV,
  });

  setupListeners(store.dispatch);

  return store;
};

export type AppStore = ReturnType<typeof createStore>;
export type RootState = ReturnType<AppStore['getState']>;
export type AppDispatch = AppStore['dispatch'];
```

### 5.3 Typed Hooks

```typescript
// packages/store/src/hooks.ts

import { useDispatch, useSelector, TypedUseSelectorHook } from 'react-redux';
import type { RootState, AppDispatch } from './index';

export const useAppDispatch = () => useDispatch<AppDispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

### 5.4 Base API Configuration (RTK Query)

```typescript
// packages/store/src/api/baseApi.ts

import { createApi, fetchBaseQuery, BaseQueryFn } from '@reduxjs/toolkit/query/react';
import type { RootState } from '../index';

const baseQuery = fetchBaseQuery({
  baseUrl: import.meta.env.VITE_API_URL,
  prepareHeaders: (headers, { getState }) => {
    const token = (getState() as RootState).auth.token;
    if (token) {
      headers.set('Authorization', `Bearer ${token}`);
    }
    return headers;
  },
  credentials: 'include', // For refresh token cookie
});

const baseQueryWithReauth: BaseQueryFn = async (args, api, extraOptions) => {
  let result = await baseQuery(args, api, extraOptions);

  if (result.error && result.error.status === 401) {
    // Try to refresh token
    const refreshResult = await baseQuery(
      { url: '/auth/refresh', method: 'POST' },
      api,
      extraOptions
    );

    if (refreshResult.data) {
      const { accessToken, user } = refreshResult.data as { accessToken: string; user: any };
      api.dispatch({ type: 'auth/setCredentials', payload: { token: accessToken, user } });
      // Retry the original request
      result = await baseQuery(args, api, extraOptions);
    } else {
      api.dispatch({ type: 'auth/logout' });
    }
  }

  return result;
};

export const baseApi = createApi({
  reducerPath: 'api',
  baseQuery: baseQueryWithReauth,
  tagTypes: [
    'Package',
    'Customer',
    'PreAlert',
    'Manifest',
    'Inspection',
    'Tariff',
    'Notification',
    'User',
  ],
  endpoints: () => ({}),
});
```

### 5.5 Packages API (RTK Query)

```typescript
// packages/store/src/api/packagesApi.ts

import { baseApi } from './baseApi';
import type { 
  Package, 
  PackageFilters, 
  PaginatedResponse,
  PackageStatus,
} from '@wms/types';

export const packagesApi = baseApi.injectEndpoints({
  endpoints: (builder) => ({
    // Get paginated packages list
    getPackages: builder.query<PaginatedResponse<Package>, PackageFilters>({
      query: (filters) => ({
        url: '/packages',
        params: filters,
      }),
      providesTags: (result) =>
        result
          ? [
              ...result.data.map(({ id }) => ({ type: 'Package' as const, id })),
              { type: 'Package', id: 'LIST' },
            ]
          : [{ type: 'Package', id: 'LIST' }],
    }),

    // Get single package
    getPackage: builder.query<Package, string>({
      query: (id) => `/packages/${id}`,
      providesTags: (result, error, id) => [{ type: 'Package', id }],
    }),

    // Get package by tracking number
    getPackageByTracking: builder.query<Package | null, string>({
      query: (trackingNumber) => `/packages/tracking/${trackingNumber}`,
    }),

    // Update package status
    updatePackageStatus: builder.mutation<
      Package,
      { id: string; status: PackageStatus }
    >({
      query: ({ id, status }) => ({
        url: `/packages/${id}/status`,
        method: 'PATCH',
        body: { status },
      }),
      // Optimistic update
      async onQueryStarted({ id, status }, { dispatch, queryFulfilled }) {
        const patchResult = dispatch(
          packagesApi.util.updateQueryData('getPackage', id, (draft) => {
            draft.status = status;
          })
        );
        try {
          await queryFulfilled;
        } catch {
          patchResult.undo();
        }
      },
      invalidatesTags: (result, error, { id }) => [
        { type: 'Package', id },
        { type: 'Package', id: 'LIST' },
      ],
    }),

    // Link package to customer
    linkPackageToCustomer: builder.mutation<
      Package,
      { packageId: string; customerId: string }
    >({
      query: ({ packageId, customerId }) => ({
        url: `/packages/${packageId}/link`,
        method: 'PATCH',
        body: { customerId },
      }),
      invalidatesTags: (result, error, { packageId }) => [
        { type: 'Package', id: packageId },
      ],
    }),
  }),
});

export const {
  useGetPackagesQuery,
  useGetPackageQuery,
  useGetPackageByTrackingQuery,
  useLazyGetPackageByTrackingQuery,
  useUpdatePackageStatusMutation,
  useLinkPackageToCustomerMutation,
} = packagesApi;
```

### 5.6 Auth Slice

```typescript
// packages/store/src/slices/authSlice.ts

import { createSlice, PayloadAction } from '@reduxjs/toolkit';
import type { User } from '@wms/types';
import type { RootState } from '../index';

interface AuthState {
  user: User | null;
  token: string | null;
  isLoading: boolean;
}

const initialState: AuthState = {
  user: null,
  token: null,
  isLoading: true,
};

const authSlice = createSlice({
  name: 'auth',
  initialState,
  reducers: {
    setCredentials: (
      state,
      action: PayloadAction<{ user: User; token: string }>
    ) => {
      state.user = action.payload.user;
      state.token = action.payload.token;
      state.isLoading = false;
    },
    updateUser: (state, action: PayloadAction<Partial<User>>) => {
      if (state.user) {
        state.user = { ...state.user, ...action.payload };
      }
    },
    logout: (state) => {
      state.user = null;
      state.token = null;
      state.isLoading = false;
    },
    setLoading: (state, action: PayloadAction<boolean>) => {
      state.isLoading = action.payload;
    },
  },
});

export const { setCredentials, updateUser, logout, setLoading } = authSlice.actions;

// Selectors
export const selectUser = (state: RootState) => state.auth.user;
export const selectToken = (state: RootState) => state.auth.token;
export const selectIsAuthenticated = (state: RootState) => !!state.auth.token;
export const selectIsLoading = (state: RootState) => state.auth.isLoading;

export default authSlice.reducer;
```

### 5.7 UI Slice

```typescript
// packages/store/src/slices/uiSlice.ts

import { createSlice, PayloadAction } from '@reduxjs/toolkit';
import type { RootState } from '../index';

interface UIState {
  sidebarCollapsed: boolean;
  theme: 'light' | 'dark' | 'system';
  selectedPackages: string[];
  activeModal: string | null;
}

const initialState: UIState = {
  sidebarCollapsed: false,
  theme: 'system',
  selectedPackages: [],
  activeModal: null,
};

const uiSlice = createSlice({
  name: 'ui',
  initialState,
  reducers: {
    toggleSidebar: (state) => {
      state.sidebarCollapsed = !state.sidebarCollapsed;
    },
    setSidebarCollapsed: (state, action: PayloadAction<boolean>) => {
      state.sidebarCollapsed = action.payload;
    },
    setTheme: (state, action: PayloadAction<'light' | 'dark' | 'system'>) => {
      state.theme = action.payload;
    },
    selectPackage: (state, action: PayloadAction<string>) => {
      if (!state.selectedPackages.includes(action.payload)) {
        state.selectedPackages.push(action.payload);
      }
    },
    deselectPackage: (state, action: PayloadAction<string>) => {
      state.selectedPackages = state.selectedPackages.filter(
        (id) => id !== action.payload
      );
    },
    clearPackageSelection: (state) => {
      state.selectedPackages = [];
    },
    setSelectedPackages: (state, action: PayloadAction<string[]>) => {
      state.selectedPackages = action.payload;
    },
    openModal: (state, action: PayloadAction<string>) => {
      state.activeModal = action.payload;
    },
    closeModal: (state) => {
      state.activeModal = null;
    },
  },
});

export const {
  toggleSidebar,
  setSidebarCollapsed,
  setTheme,
  selectPackage,
  deselectPackage,
  clearPackageSelection,
  setSelectedPackages,
  openModal,
  closeModal,
} = uiSlice.actions;

// Selectors
export const selectSidebarCollapsed = (state: RootState) => state.ui.sidebarCollapsed;
export const selectTheme = (state: RootState) => state.ui.theme;
export const selectSelectedPackages = (state: RootState) => state.ui.selectedPackages;
export const selectActiveModal = (state: RootState) => state.ui.activeModal;

export default uiSlice.reducer;
```

---

## 6. Forms Architecture (Formik + Yup)

### 6.1 Validation Schemas

```typescript
// packages/forms/src/schemas/preAlert.ts

import * as Yup from 'yup';

export const preAlertSchema = Yup.object().shape({
  trackingNumber: Yup.string()
    .min(10, 'Tracking number must be at least 10 characters')
    .max(50, 'Tracking number must be at most 50 characters')
    .matches(/^[A-Za-z0-9]+$/, 'Tracking number must be alphanumeric')
    .required('Tracking number is required'),
  
  storeName: Yup.string()
    .min(1, 'Store name is required')
    .max(100, 'Store name must be at most 100 characters')
    .required('Store name is required'),
  
  description: Yup.string()
    .min(1, 'Description is required')
    .max(500, 'Description must be at most 500 characters')
    .required('Description is required'),
  
  value: Yup.number()
    .positive('Value must be positive')
    .max(1000000, 'Value cannot exceed $1,000,000')
    .required('Value is required'),
  
  category: Yup.string()
    .oneOf(['electronics', 'clothing', 'documents', 'other'])
    .required('Category is required'),
});

export type PreAlertFormValues = Yup.InferType<typeof preAlertSchema>;
```

```typescript
// packages/forms/src/schemas/customer.ts

import * as Yup from 'yup';

export const customerRegistrationSchema = Yup.object().shape({
  email: Yup.string()
    .email('Invalid email address')
    .required('Email is required'),
  
  password: Yup.string()
    .min(8, 'Password must be at least 8 characters')
    .matches(/[A-Z]/, 'Password must contain an uppercase letter')
    .matches(/[a-z]/, 'Password must contain a lowercase letter')
    .matches(/[0-9]/, 'Password must contain a number')
    .required('Password is required'),
  
  confirmPassword: Yup.string()
    .oneOf([Yup.ref('password')], 'Passwords must match')
    .required('Please confirm your password'),
  
  fullName: Yup.string()
    .min(2, 'Name must be at least 2 characters')
    .max(100, 'Name must be at most 100 characters')
    .required('Full name is required'),
  
  phone: Yup.string()
    .matches(/^\+?[1-9]\d{9,14}$/, 'Invalid phone number')
    .required('Phone number is required'),
  
  acceptTerms: Yup.boolean()
    .oneOf([true], 'You must accept the terms and conditions')
    .required(),
});

export type CustomerRegistrationValues = Yup.InferType<typeof customerRegistrationSchema>;
```

```typescript
// packages/forms/src/schemas/auth.ts

import * as Yup from 'yup';

export const loginSchema = Yup.object().shape({
  email: Yup.string()
    .email('Invalid email address')
    .required('Email is required'),
  password: Yup.string()
    .required('Password is required'),
});

export type LoginFormValues = Yup.InferType<typeof loginSchema>;

export const forgotPasswordSchema = Yup.object().shape({
  email: Yup.string()
    .email('Invalid email address')
    .required('Email is required'),
});

export const resetPasswordSchema = Yup.object().shape({
  password: Yup.string()
    .min(8, 'Password must be at least 8 characters')
    .matches(/[A-Z]/, 'Password must contain an uppercase letter')
    .matches(/[a-z]/, 'Password must contain a lowercase letter')
    .matches(/[0-9]/, 'Password must contain a number')
    .required('Password is required'),
  confirmPassword: Yup.string()
    .oneOf([Yup.ref('password')], 'Passwords must match')
    .required('Please confirm your password'),
});
```

### 6.2 Reusable Form Components

```typescript
// packages/forms/src/components/FormInput.tsx

import { useField } from 'formik';
import { Input, Label } from '@wms/ui';
import { cn } from '@wms/utils';

interface FormInputProps {
  name: string;
  label: string;
  type?: string;
  placeholder?: string;
  disabled?: boolean;
  className?: string;
}

export function FormInput({
  name,
  label,
  type = 'text',
  placeholder,
  disabled,
  className,
}: FormInputProps) {
  const [field, meta] = useField(name);
  const hasError = meta.touched && meta.error;

  return (
    <div className={cn('space-y-2', className)}>
      <Label htmlFor={name} className={hasError ? 'text-error' : ''}>
        {label}
      </Label>
      <Input
        {...field}
        id={name}
        type={type}
        placeholder={placeholder}
        disabled={disabled}
        className={cn(
          hasError && 'border-error focus:ring-error'
        )}
        aria-invalid={hasError ? 'true' : 'false'}
        aria-describedby={hasError ? `${name}-error` : undefined}
      />
      {hasError && (
        <p id={`${name}-error`} className="text-sm text-error">
          {meta.error}
        </p>
      )}
    </div>
  );
}
```

```typescript
// packages/forms/src/components/FormSelect.tsx

import { useField } from 'formik';
import { Select, Label } from '@wms/ui';
import { cn } from '@wms/utils';

interface Option {
  value: string;
  label: string;
}

interface FormSelectProps {
  name: string;
  label: string;
  options: Option[];
  placeholder?: string;
  disabled?: boolean;
  className?: string;
}

export function FormSelect({
  name,
  label,
  options,
  placeholder,
  disabled,
  className,
}: FormSelectProps) {
  const [field, meta, helpers] = useField(name);
  const hasError = meta.touched && meta.error;

  return (
    <div className={cn('space-y-2', className)}>
      <Label htmlFor={name} className={hasError ? 'text-error' : ''}>
        {label}
      </Label>
      <Select
        value={field.value}
        onValueChange={(value) => helpers.setValue(value)}
        disabled={disabled}
      >
        <Select.Trigger
          id={name}
          className={cn(hasError && 'border-error')}
        >
          <Select.Value placeholder={placeholder} />
        </Select.Trigger>
        <Select.Content>
          {options.map((option) => (
            <Select.Item key={option.value} value={option.value}>
              {option.label}
            </Select.Item>
          ))}
        </Select.Content>
      </Select>
      {hasError && (
        <p id={`${name}-error`} className="text-sm text-error">
          {meta.error}
        </p>
      )}
    </div>
  );
}
```

```typescript
// packages/forms/src/components/FormTextarea.tsx

import { useField } from 'formik';
import { Textarea, Label } from '@wms/ui';
import { cn } from '@wms/utils';

interface FormTextareaProps {
  name: string;
  label: string;
  placeholder?: string;
  rows?: number;
  disabled?: boolean;
  className?: string;
  maxLength?: number;
}

export function FormTextarea({
  name,
  label,
  placeholder,
  rows = 4,
  disabled,
  className,
  maxLength,
}: FormTextareaProps) {
  const [field, meta] = useField(name);
  const hasError = meta.touched && meta.error;
  const charCount = field.value?.length || 0;

  return (
    <div className={cn('space-y-2', className)}>
      <div className="flex justify-between">
        <Label htmlFor={name} className={hasError ? 'text-error' : ''}>
          {label}
        </Label>
        {maxLength && (
          <span className="text-sm text-muted-foreground">
            {charCount}/{maxLength}
          </span>
        )}
      </div>
      <Textarea
        {...field}
        id={name}
        placeholder={placeholder}
        rows={rows}
        disabled={disabled}
        maxLength={maxLength}
        className={cn(hasError && 'border-error focus:ring-error')}
        aria-invalid={hasError ? 'true' : 'false'}
        aria-describedby={hasError ? `${name}-error` : undefined}
      />
      {hasError && (
        <p id={`${name}-error`} className="text-sm text-error">
          {meta.error}
        </p>
      )}
    </div>
  );
}
```

### 6.3 Pre-Alert Form Example

```typescript
// apps/destination-dashboard/src/components/customer/PreAlertForm.tsx

import { Formik, Form } from 'formik';
import { FormInput, FormSelect, FormTextarea, preAlertSchema } from '@wms/forms';
import type { PreAlertFormValues } from '@wms/forms';
import { Button } from '@wms/ui';
import { useCreatePreAlertMutation } from '@wms/store/api/preAlertsApi';
import { useNavigate } from 'react-router-dom';
import { toast } from 'sonner';

const categoryOptions = [
  { value: 'electronics', label: 'Electronics' },
  { value: 'clothing', label: 'Clothing & Accessories' },
  { value: 'documents', label: 'Documents' },
  { value: 'other', label: 'Other' },
];

const initialValues: PreAlertFormValues = {
  trackingNumber: '',
  storeName: '',
  description: '',
  value: 0,
  category: 'other',
};

export function PreAlertForm() {
  const navigate = useNavigate();
  const [createPreAlert, { isLoading }] = useCreatePreAlertMutation();

  const handleSubmit = async (values: PreAlertFormValues) => {
    try {
      await createPreAlert(values).unwrap();
      toast.success('Pre-alert created successfully');
      navigate('/pre-alerts');
    } catch (error) {
      toast.error('Failed to create pre-alert');
    }
  };

  return (
    <Formik
      initialValues={initialValues}
      validationSchema={preAlertSchema}
      onSubmit={handleSubmit}
    >
      {({ isValid, dirty }) => (
        <Form className="space-y-6">
          <FormInput
            name="trackingNumber"
            label="Tracking Number"
            placeholder="Enter tracking number"
          />

          <FormInput
            name="storeName"
            label="Store Name"
            placeholder="e.g., Amazon, eBay, Walmart"
          />

          <FormTextarea
            name="description"
            label="Item Description"
            placeholder="Describe the item(s) in your package"
            maxLength={500}
          />

          <FormInput
            name="value"
            label="Declared Value (USD)"
            type="number"
            placeholder="0.00"
          />

          <FormSelect
            name="category"
            label="Category"
            options={categoryOptions}
            placeholder="Select a category"
          />

          <div className="flex gap-4 pt-4">
            <Button
              type="button"
              variant="outline"
              onClick={() => navigate('/pre-alerts')}
            >
              Cancel
            </Button>
            <Button
              type="submit"
              disabled={!isValid || !dirty || isLoading}
              isLoading={isLoading}
            >
              Create Pre-Alert
            </Button>
          </div>
        </Form>
      )}
    </Formik>
  );
}
```

### 6.4 File Upload with Formik

```typescript
// packages/forms/src/components/FormFileUpload.tsx

import { useField } from 'formik';
import { useCallback, useState } from 'react';
import { useDropzone } from 'react-dropzone';
import { Label } from '@wms/ui';
import { cn } from '@wms/utils';
import { Upload, X, File } from 'lucide-react';

interface FormFileUploadProps {
  name: string;
  label: string;
  accept?: Record<string, string[]>;
  maxFiles?: number;
  maxSize?: number; // in bytes
  className?: string;
}

export function FormFileUpload({
  name,
  label,
  accept = {
    'application/pdf': ['.pdf'],
    'image/*': ['.png', '.jpg', '.jpeg'],
  },
  maxFiles = 5,
  maxSize = 3 * 1024 * 1024, // 3MB
  className,
}: FormFileUploadProps) {
  const [field, meta, helpers] = useField<File[]>(name);
  const hasError = meta.touched && meta.error;

  const onDrop = useCallback(
    (acceptedFiles: File[]) => {
      const currentFiles = field.value || [];
      const newFiles = [...currentFiles, ...acceptedFiles].slice(0, maxFiles);
      helpers.setValue(newFiles);
    },
    [field.value, helpers, maxFiles]
  );

  const removeFile = (index: number) => {
    const newFiles = [...(field.value || [])];
    newFiles.splice(index, 1);
    helpers.setValue(newFiles);
  };

  const { getRootProps, getInputProps, isDragActive } = useDropzone({
    onDrop,
    accept,
    maxFiles: maxFiles - (field.value?.length || 0),
    maxSize,
  });

  const files = field.value || [];

  return (
    <div className={cn('space-y-2', className)}>
      <Label className={hasError ? 'text-error' : ''}>{label}</Label>
      
      <div
        {...getRootProps()}
        className={cn(
          'border-2 border-dashed rounded-lg p-6 text-center cursor-pointer transition-colors',
          isDragActive ? 'border-primary-500 bg-primary-50' : 'border-border hover:border-primary-300',
          hasError && 'border-error'
        )}
      >
        <input {...getInputProps()} />
        <Upload className="mx-auto h-8 w-8 text-muted-foreground mb-2" />
        <p className="text-sm text-muted-foreground">
          {isDragActive
            ? 'Drop files here...'
            : `Drag & drop files here, or click to select (max ${maxFiles} files, ${maxSize / 1024 / 1024}MB each)`}
        </p>
      </div>

      {files.length > 0 && (
        <ul className="space-y-2">
          {files.map((file, index) => (
            <li
              key={`${file.name}-${index}`}
              className="flex items-center justify-between p-2 bg-muted rounded-md"
            >
              <div className="flex items-center gap-2">
                <File className="h-4 w-4 text-muted-foreground" />
                <span className="text-sm truncate max-w-[200px]">{file.name}</span>
                <span className="text-xs text-muted-foreground">
                  ({(file.size / 1024).toFixed(1)} KB)
                </span>
              </div>
              <button
                type="button"
                onClick={() => removeFile(index)}
                className="p-1 hover:bg-background rounded"
              >
                <X className="h-4 w-4" />
              </button>
            </li>
          ))}
        </ul>
      )}

      {hasError && (
        <p className="text-sm text-error">{meta.error}</p>
      )}
    </div>
  );
}
```

---

## 7. Routing Architecture

### 7.1 Router Configuration

```typescript
// apps/destination-dashboard/src/routes/index.tsx

import { createBrowserRouter, Navigate, Outlet } from 'react-router-dom';
import { RouteGuard, RoleGuard } from '@wms/auth';
import { UserRole } from '@wms/types';

// Layouts
import { RootLayout } from '../layouts/RootLayout';
import { CustomerLayout } from '../layouts/CustomerLayout';
import { StaffLayout } from '../layouts/StaffLayout';
import { AuthLayout } from '../layouts/AuthLayout';

// Pages
import { LoginPage } from '../pages/auth/LoginPage';
import { RegisterPage } from '../pages/auth/RegisterPage';
import { ForgotPasswordPage } from '../pages/auth/ForgotPasswordPage';

// Customer pages
import { CustomerDashboard } from '../pages/customer/Dashboard';
import { MyPackages } from '../pages/customer/MyPackages';
import { PackageDetail } from '../pages/customer/PackageDetail';
import { PreAlerts } from '../pages/customer/PreAlerts';
import { NewPreAlert } from '../pages/customer/NewPreAlert';
import { ShippingOptions } from '../pages/customer/ShippingOptions';
import { Payments } from '../pages/customer/Payments';

// Staff pages
import { StaffDashboard } from '../pages/staff/Dashboard';
import { AllPackages } from '../pages/staff/AllPackages';
import { TariffAssignment } from '../pages/staff/TariffAssignment';
import { CustomsClearance } from '../pages/staff/CustomsClearance';
import { DeliveryManagement } from '../pages/staff/DeliveryManagement';
import { CustomerManagement } from '../pages/staff/CustomerManagement';

// Error pages
import { NotFound } from '../pages/NotFound';
import { Unauthorized } from '../pages/Unauthorized';

export const router = createBrowserRouter([
  {
    path: '/',
    element: <RootLayout />,
    children: [
      // Public auth routes
      {
        element: <AuthLayout />,
        children: [
          { path: 'login', element: <LoginPage /> },
          { path: 'register', element: <RegisterPage /> },
          { path: 'forgot-password', element: <ForgotPasswordPage /> },
        ],
      },

      // Customer routes (protected)
      {
        element: (
          <RouteGuard requiredRoles={[UserRole.CUSTOMER]}>
            <CustomerLayout />
          </RouteGuard>
        ),
        children: [
          { index: true, element: <Navigate to="/dashboard" replace /> },
          { path: 'dashboard', element: <CustomerDashboard /> },
          { path: 'packages', element: <MyPackages /> },
          { path: 'packages/:packageId', element: <PackageDetail /> },
          { path: 'pre-alerts', element: <PreAlerts /> },
          { path: 'pre-alerts/new', element: <NewPreAlert /> },
          { path: 'pre-alerts/:preAlertId', element: <NewPreAlert /> },
          { path: 'shipping/:packageId', element: <ShippingOptions /> },
          { path: 'payments', element: <Payments /> },
        ],
      },

      // Staff routes (protected)
      {
        path: 'staff',
        element: (
          <RouteGuard
            requiredRoles={[
              UserRole.DESTINATION_ADMIN,
              UserRole.COMPLIANCE_OFFICER,
              UserRole.CUSTOMER_SERVICE,
              UserRole.DELIVERY_AGENT,
              UserRole.FINANCE,
            ]}
          >
            <StaffLayout />
          </RouteGuard>
        ),
        children: [
          { index: true, element: <Navigate to="/staff/dashboard" replace /> },
          { path: 'dashboard', element: <StaffDashboard /> },
          { path: 'packages', element: <AllPackages /> },
          { path: 'packages/:packageId', element: <PackageDetail /> },
          {
            path: 'tariffs',
            element: (
              <RoleGuard allowedRoles={[UserRole.COMPLIANCE_OFFICER, UserRole.DESTINATION_ADMIN]}>
                <TariffAssignment />
              </RoleGuard>
            ),
          },
          {
            path: 'customs',
            element: (
              <RoleGuard allowedRoles={[UserRole.COMPLIANCE_OFFICER, UserRole.DESTINATION_ADMIN]}>
                <CustomsClearance />
              </RoleGuard>
            ),
          },
          {
            path: 'delivery',
            element: (
              <RoleGuard allowedRoles={[UserRole.DELIVERY_AGENT, UserRole.DESTINATION_ADMIN]}>
                <DeliveryManagement />
              </RoleGuard>
            ),
          },
          {
            path: 'customers',
            element: (
              <RoleGuard allowedRoles={[UserRole.CUSTOMER_SERVICE, UserRole.DESTINATION_ADMIN]}>
                <CustomerManagement />
              </RoleGuard>
            ),
          },
        ],
      },

      // Error routes
      { path: 'unauthorized', element: <Unauthorized /> },
      { path: '*', element: <NotFound /> },
    ],
  },
]);
```

### 7.2 URL State Hook

```typescript
// packages/hooks/src/useUrlState.ts

import { useSearchParams } from 'react-router-dom';
import { useCallback, useMemo } from 'react';

interface UseUrlStateOptions<T> {
  defaultValue: T;
  parse?: (value: string) => T;
  serialize?: (value: T) => string;
}

export function useUrlState<T>(
  key: string,
  options: UseUrlStateOptions<T>
) {
  const [searchParams, setSearchParams] = useSearchParams();
  const { defaultValue, parse, serialize } = options;

  const value = useMemo(() => {
    const paramValue = searchParams.get(key);
    if (paramValue === null) return defaultValue;
    
    if (parse) return parse(paramValue);
    return paramValue as unknown as T;
  }, [searchParams, key, defaultValue, parse]);

  const setValue = useCallback(
    (newValue: T | ((prev: T) => T)) => {
      setSearchParams((prev) => {
        const nextValue =
          typeof newValue === 'function'
            ? (newValue as (prev: T) => T)(value)
            : newValue;

        const newParams = new URLSearchParams(prev);
        
        if (nextValue === defaultValue || nextValue === null || nextValue === undefined) {
          newParams.delete(key);
        } else {
          const serialized = serialize ? serialize(nextValue) : String(nextValue);
          newParams.set(key, serialized);
        }
        
        return newParams;
      });
    },
    [key, setSearchParams, value, defaultValue, serialize]
  );

  return [value, setValue] as const;
}

// Usage example for filters
export function usePackageFilters() {
  const [status, setStatus] = useUrlState('status', { defaultValue: '' });
  const [search, setSearch] = useUrlState('search', { defaultValue: '' });
  const [page, setPage] = useUrlState('page', {
    defaultValue: 1,
    parse: (v) => parseInt(v, 10),
  });
  const [pageSize, setPageSize] = useUrlState('pageSize', {
    defaultValue: 10,
    parse: (v) => parseInt(v, 10),
  });

  return {
    filters: { status, search, page, pageSize },
    setStatus,
    setSearch,
    setPage,
    setPageSize,
  };
}
```

---

## 8. Real-Time Communication

### 8.1 WebSocket Client

```typescript
// packages/api-client/src/websocket/client.ts

import { io, Socket } from 'socket.io-client';
import type { PackageStatusUpdate, Notification } from '@wms/types';

type EventMap = {
  'package:status-updated': PackageStatusUpdate;
  'notification:new': Notification;
  'manifest:finalized': { manifestId: string };
  'inspection:completed': { packageId: string };
};

class WebSocketClient {
  private socket: Socket | null = null;
  private listeners: Map<keyof EventMap, Set<Function>> = new Map();
  private reconnectAttempts = 0;
  private maxReconnectAttempts = 5;

  async connect(authToken: string): Promise<void> {
    return new Promise((resolve, reject) => {
      this.socket = io(import.meta.env.VITE_WS_URL, {
        auth: { token: authToken },
        transports: ['websocket'],
        reconnection: true,
        reconnectionAttempts: this.maxReconnectAttempts,
        reconnectionDelay: 1000,
        reconnectionDelayMax: 5000,
      });

      this.socket.on('connect', () => {
        console.log('WebSocket connected');
        this.reconnectAttempts = 0;
        resolve();
      });

      this.socket.on('connect_error', (error) => {
        console.error('WebSocket connection error:', error);
        reject(error);
      });

      this.socket.on('disconnect', (reason) => {
        console.log('WebSocket disconnected:', reason);
      });

      this.setupEventForwarding();
    });
  }

  private setupEventForwarding() {
    if (!this.socket) return;

    const events: (keyof EventMap)[] = [
      'package:status-updated',
      'notification:new',
      'manifest:finalized',
      'inspection:completed',
    ];

    events.forEach((event) => {
      this.socket!.on(event, (data) => {
        const eventListeners = this.listeners.get(event);
        eventListeners?.forEach((callback) => callback(data));
      });
    });
  }

  subscribe<K extends keyof EventMap>(
    event: K,
    callback: (data: EventMap[K]) => void
  ): () => void {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, new Set());
    }
    this.listeners.get(event)!.add(callback);

    return () => {
      this.listeners.get(event)?.delete(callback);
    };
  }

  disconnect() {
    this.socket?.disconnect();
    this.socket = null;
    this.listeners.clear();
  }

  isConnected(): boolean {
    return this.socket?.connected ?? false;
  }
}

export const wsClient = new WebSocketClient();
```

### 8.2 WebSocket React Hook

```typescript
// packages/hooks/src/useRealTimeUpdates.ts

import { useEffect } from 'react';
import { wsClient } from '@wms/api-client';
import { useAppDispatch, useAppSelector } from '@wms/store';
import { selectToken } from '@wms/store/slices/authSlice';
import { packagesApi } from '@wms/store/api/packagesApi';
import type { Notification } from '@wms/types';

export function useWebSocketConnection() {
  const token = useAppSelector(selectToken);

  useEffect(() => {
    if (!token) return;

    wsClient.connect(token).catch(console.error);

    return () => {
      wsClient.disconnect();
    };
  }, [token]);
}

export function useRealTimePackageUpdates() {
  const dispatch = useAppDispatch();

  useEffect(() => {
    const unsubscribe = wsClient.subscribe('package:status-updated', (update) => {
      // Update RTK Query cache
      dispatch(
        packagesApi.util.updateQueryData('getPackage', update.packageId, (draft) => {
          draft.status = update.newStatus;
          draft.updatedAt = update.timestamp;
        })
      );

      // Invalidate list to trigger refetch
      dispatch(packagesApi.util.invalidateTags([{ type: 'Package', id: 'LIST' }]));
    });

    return unsubscribe;
  }, [dispatch]);
}

export function useRealTimeNotifications(
  onNewNotification?: (notification: Notification) => void
) {
  useEffect(() => {
    const unsubscribe = wsClient.subscribe('notification:new', (notification) => {
      onNewNotification?.(notification);
    });

    return unsubscribe;
  }, [onNewNotification]);
}
```

---

## 9. Application Entry Point

### 9.1 Main Entry

```typescript
// apps/destination-dashboard/src/main.tsx

import React from 'react';
import ReactDOM from 'react-dom/client';
import { Provider } from 'react-redux';
import { RouterProvider } from 'react-router-dom';
import { Toaster } from 'sonner';
import { createStore } from '@wms/store';
import { ThemeProvider } from '@wms/theme-engine';
import { router } from './routes';
import './index.css';

const store = createStore();

// Get subdomain for branding
const subdomain = window.location.hostname.split('.')[0];

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <Provider store={store}>
      <ThemeProvider
        brandingEndpoint={import.meta.env.VITE_API_URL + '/branding'}
        identifier={subdomain}
      >
        <RouterProvider router={router} />
        <Toaster position="top-right" richColors />
      </ThemeProvider>
    </Provider>
  </React.StrictMode>
);
```

### 9.2 Root Layout

```typescript
// apps/destination-dashboard/src/layouts/RootLayout.tsx

import { Outlet } from 'react-router-dom';
import { useEffect } from 'react';
import { useWebSocketConnection } from '@wms/hooks';
import { useTheme } from '@wms/theme-engine';
import { LoadingScreen } from '@wms/ui';

export function RootLayout() {
  const { isLoading: themeLoading, branding } = useTheme();
  
  // Connect WebSocket on app load
  useWebSocketConnection();

  // Apply dark mode class
  useEffect(() => {
    const isDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
    document.documentElement.classList.toggle('dark', isDark);
  }, []);

  if (themeLoading) {
    return <LoadingScreen />;
  }

  return (
    <div className="min-h-screen bg-background text-foreground">
      <Outlet />
    </div>
  );
}
```

---

## 10. Performance Optimization

### 10.1 Code Splitting with React.lazy

```typescript
// apps/destination-dashboard/src/routes/lazyRoutes.ts

import { lazy } from 'react';

// Lazy load heavy components
export const CustomerDashboard = lazy(() => 
  import('../pages/customer/Dashboard').then(m => ({ default: m.CustomerDashboard }))
);

export const TariffAssignment = lazy(() =>
  import('../pages/staff/TariffAssignment').then(m => ({ default: m.TariffAssignment }))
);

export const ReportsDashboard = lazy(() =>
  import('../pages/staff/Reports').then(m => ({ default: m.ReportsDashboard }))
);

// Heavy third-party components
export const BarcodeScanner = lazy(() =>
  import('../components/BarcodeScanner').then(m => ({ default: m.BarcodeScanner }))
);

export const ChartDashboard = lazy(() =>
  import('../components/ChartDashboard').then(m => ({ default: m.ChartDashboard }))
);
```

```typescript
// Usage in routes with Suspense
import { Suspense } from 'react';
import { LoadingSpinner } from '@wms/ui';
import { CustomerDashboard } from './lazyRoutes';

function CustomerDashboardRoute() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <CustomerDashboard />
    </Suspense>
  );
}
```

### 10.2 Virtual Scrolling

```typescript
// packages/ui/src/components/composite/VirtualList.tsx

import { useVirtualizer } from '@tanstack/react-virtual';
import { useRef } from 'react';

interface VirtualListProps<T> {
  items: T[];
  renderItem: (item: T, index: number) => React.ReactNode;
  estimateSize: number;
  overscan?: number;
  className?: string;
}

export function VirtualList<T>({
  items,
  renderItem,
  estimateSize,
  overscan = 5,
  className,
}: VirtualListProps<T>) {
  const parentRef = useRef<HTMLDivElement>(null);

  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => estimateSize,
    overscan,
  });

  return (
    <div
      ref={parentRef}
      className={className}
      style={{ overflow: 'auto' }}
    >
      <div
        style={{
          height: `${virtualizer.getTotalSize()}px`,
          width: '100%',
          position: 'relative',
        }}
      >
        {virtualizer.getVirtualItems().map((virtualRow) => (
          <div
            key={virtualRow.key}
            style={{
              position: 'absolute',
              top: 0,
              left: 0,
              width: '100%',
              height: `${virtualRow.size}px`,
              transform: `translateY(${virtualRow.start}px)`,
            }}
          >
            {renderItem(items[virtualRow.index], virtualRow.index)}
          </div>
        ))}
      </div>
    </div>
  );
}
```

### 10.3 Image Optimization

```typescript
// packages/ui/src/components/primitives/OptimizedImage.tsx

import { useState, useEffect } from 'react';
import { cn } from '@wms/utils';

interface OptimizedImageProps {
  src: string;
  alt: string;
  width?: number;
  height?: number;
  className?: string;
  placeholder?: string;
  onLoad?: () => void;
  onError?: () => void;
}

export function OptimizedImage({
  src,
  alt,
  width,
  height,
  className,
  placeholder = 'data:image/svg+xml,...', // base64 placeholder
  onLoad,
  onError,
}: OptimizedImageProps) {
  const [isLoaded, setIsLoaded] = useState(false);
  const [error, setError] = useState(false);
  const [currentSrc, setCurrentSrc] = useState(placeholder);

  useEffect(() => {
    const img = new Image();
    img.src = src;
    
    img.onload = () => {
      setCurrentSrc(src);
      setIsLoaded(true);
      onLoad?.();
    };
    
    img.onerror = () => {
      setError(true);
      onError?.();
    };
  }, [src, onLoad, onError]);

  if (error) {
    return (
      <div
        className={cn('bg-muted flex items-center justify-center', className)}
        style={{ width, height }}
      >
        <span className="text-muted-foreground text-sm">Failed to load</span>
      </div>
    );
  }

  return (
    <img
      src={currentSrc}
      alt={alt}
      width={width}
      height={height}
      loading="lazy"
      decoding="async"
      className={cn(
        'transition-opacity duration-300',
        isLoaded ? 'opacity-100' : 'opacity-50',
        className
      )}
    />
  );
}
```

---

## 11. Testing Strategy

### 11.1 Testing Pyramid

```
                    ┌───────────────┐
                    │     E2E       │  <- 10% (Critical user journeys)
                    │   Playwright  │
                   ┌┴───────────────┴┐
                   │   Integration   │  <- 20% (Component interaction)
                   │     Vitest      │
                  ┌┴─────────────────┴┐
                  │       Unit        │  <- 70% (Utils, hooks, slices)
                  │      Vitest       │
                  └───────────────────┘
```

### 11.2 Vitest Configuration

```typescript
// vitest.config.ts

import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';
import tsconfigPaths from 'vite-tsconfig-paths';

export default defineConfig({
  plugins: [react(), tsconfigPaths()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      exclude: ['node_modules/', 'src/test/'],
    },
  },
});
```

### 11.3 Component Test Example

```typescript
// packages/forms/src/components/__tests__/FormInput.test.tsx

import { describe, it, expect, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { Formik, Form } from 'formik';
import * as Yup from 'yup';
import { FormInput } from '../FormInput';

const renderWithFormik = (
  ui: React.ReactNode,
  { initialValues = { email: '' }, validationSchema }: any = {}
) => {
  return render(
    <Formik
      initialValues={initialValues}
      validationSchema={validationSchema}
      onSubmit={vi.fn()}
    >
      <Form>{ui}</Form>
    </Formik>
  );
};

describe('FormInput', () => {
  it('renders with label', () => {
    renderWithFormik(<FormInput name="email" label="Email" />);
    expect(screen.getByLabelText('Email')).toBeInTheDocument();
  });

  it('shows error message on validation failure', async () => {
    const user = userEvent.setup();
    const schema = Yup.object({ email: Yup.string().email().required() });

    renderWithFormik(
      <FormInput name="email" label="Email" />,
      { validationSchema: schema }
    );

    const input = screen.getByLabelText('Email');
    await user.type(input, 'invalid');
    await user.tab(); // Blur to trigger validation

    expect(await screen.findByText(/invalid email/i)).toBeInTheDocument();
  });

  it('updates value on change', async () => {
    const user = userEvent.setup();
    renderWithFormik(<FormInput name="email" label="Email" />);

    const input = screen.getByLabelText('Email');
    await user.type(input, 'test@example.com');

    expect(input).toHaveValue('test@example.com');
  });
});
```

### 11.4 Redux Slice Test

```typescript
// packages/store/src/slices/__tests__/authSlice.test.ts

import { describe, it, expect } from 'vitest';
import authReducer, {
  setCredentials,
  logout,
  updateUser,
  selectIsAuthenticated,
} from '../authSlice';

describe('authSlice', () => {
  const initialState = {
    user: null,
    token: null,
    isLoading: true,
  };

  const mockUser = {
    id: '1',
    email: 'test@example.com',
    fullName: 'Test User',
    role: 'CUSTOMER' as const,
    permissions: [],
  };

  it('should handle initial state', () => {
    expect(authReducer(undefined, { type: 'unknown' })).toEqual(initialState);
  });

  it('should handle setCredentials', () => {
    const actual = authReducer(
      initialState,
      setCredentials({ user: mockUser, token: 'token123' })
    );

    expect(actual.user).toEqual(mockUser);
    expect(actual.token).toBe('token123');
    expect(actual.isLoading).toBe(false);
  });

  it('should handle logout', () => {
    const loggedInState = {
      user: mockUser,
      token: 'token123',
      isLoading: false,
    };

    const actual = authReducer(loggedInState, logout());

    expect(actual.user).toBeNull();
    expect(actual.token).toBeNull();
  });

  it('should handle updateUser', () => {
    const loggedInState = {
      user: mockUser,
      token: 'token123',
      isLoading: false,
    };

    const actual = authReducer(
      loggedInState,
      updateUser({ fullName: 'Updated Name' })
    );

    expect(actual.user?.fullName).toBe('Updated Name');
    expect(actual.user?.email).toBe('test@example.com');
  });
});
```

### 11.5 E2E Test Example

```typescript
// apps/destination-dashboard/e2e/pre-alert.spec.ts

import { test, expect } from '@playwright/test';

test.describe('Pre-Alert Creation', () => {
  test.beforeEach(async ({ page }) => {
    // Login as customer
    await page.goto('/login');
    await page.fill('[name="email"]', 'customer@test.com');
    await page.fill('[name="password"]', 'password123');
    await page.click('button[type="submit"]');
    await page.waitForURL('/dashboard');
  });

  test('can create a pre-alert', async ({ page }) => {
    await page.goto('/pre-alerts/new');

    await page.fill('[name="trackingNumber"]', '1Z999AA10123456784');
    await page.fill('[name="storeName"]', 'Amazon');
    await page.fill('[name="description"]', 'iPhone 15 Pro Case');
    await page.fill('[name="value"]', '29.99');
    
    await page.click('[name="category"]');
    await page.click('text=Electronics');

    await page.click('button[type="submit"]');

    await expect(page).toHaveURL('/pre-alerts');
    await expect(page.getByText('Pre-alert created successfully')).toBeVisible();
  });

  test('shows validation errors', async ({ page }) => {
    await page.goto('/pre-alerts/new');

    // Submit without filling form
    await page.click('button[type="submit"]');

    await expect(page.getByText('Tracking number is required')).toBeVisible();
    await expect(page.getByText('Store name is required')).toBeVisible();
  });
});
```

---

## 12. Environment Configuration

```typescript
// packages/config/src/env.ts

const envSchema = {
  VITE_API_URL: { required: true },
  VITE_WS_URL: { required: true },
  VITE_STRIPE_PUBLISHABLE_KEY: { required: true },
  VITE_SENTRY_DSN: { required: false },
  VITE_POSTHOG_KEY: { required: false },
  VITE_ENABLE_REAL_TIME: { required: false, default: 'true' },
};

function validateEnv() {
  const missing: string[] = [];

  Object.entries(envSchema).forEach(([key, config]) => {
    if (config.required && !import.meta.env[key]) {
      missing.push(key);
    }
  });

  if (missing.length > 0) {
    throw new Error(`Missing required environment variables: ${missing.join(', ')}`);
  }
}

validateEnv();

export const env = {
  apiUrl: import.meta.env.VITE_API_URL as string,
  wsUrl: import.meta.env.VITE_WS_URL as string,
  stripeKey: import.meta.env.VITE_STRIPE_PUBLISHABLE_KEY as string,
  sentryDsn: import.meta.env.VITE_SENTRY_DSN,
  posthogKey: import.meta.env.VITE_POSTHOG_KEY,
  enableRealTime: import.meta.env.VITE_ENABLE_REAL_TIME !== 'false',
  isDev: import.meta.env.DEV,
  isProd: import.meta.env.PROD,
};
```

```bash
# .env.example

VITE_API_URL=http://localhost:8080/api
VITE_WS_URL=ws://localhost:8080
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_xxx
VITE_SENTRY_DSN=
VITE_POSTHOG_KEY=
VITE_ENABLE_REAL_TIME=true
```

---

## 13. Deployment

### 13.1 GitHub Actions Workflow

```yaml
# .github/workflows/deploy.yml

name: Deploy

on:
  push:
    branches: [main, staging]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - run: pnpm install --frozen-lockfile

      - run: pnpm turbo run lint

      - run: pnpm turbo run typecheck

      - run: pnpm turbo run test

      - run: pnpm turbo run build

  deploy-staging:
    needs: build
    if: github.ref == 'refs/heads/staging'
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4
      
      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - run: pnpm install --frozen-lockfile

      - run: pnpm turbo run build
        env:
          VITE_API_URL: ${{ secrets.STAGING_API_URL }}
          VITE_WS_URL: ${{ secrets.STAGING_WS_URL }}
          VITE_STRIPE_PUBLISHABLE_KEY: ${{ secrets.STRIPE_TEST_KEY }}

      # Deploy to your hosting (Vercel, AWS, etc.)
      - name: Deploy to Staging
        run: |
          # Your deployment commands here

  deploy-production:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - run: pnpm install --frozen-lockfile

      - run: pnpm turbo run build
        env:
          VITE_API_URL: ${{ secrets.PROD_API_URL }}
          VITE_WS_URL: ${{ secrets.PROD_WS_URL }}
          VITE_STRIPE_PUBLISHABLE_KEY: ${{ secrets.STRIPE_LIVE_KEY }}
          VITE_SENTRY_DSN: ${{ secrets.SENTRY_DSN }}

      - name: Deploy to Production
        run: |
          # Your deployment commands here
```

---

## 14. Security Headers (Nginx/Cloudflare)

Since Vite builds static files, security headers should be configured at the deployment level:

```nginx
# nginx.conf

server {
    listen 80;
    server_name example.com;
    root /var/www/html;

    # Security headers
    add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' https://js.stripe.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: https:; frame-src https://js.stripe.com; connect-src 'self' https://api.wms.com wss://ws.wms.com https://api.stripe.com;" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=(self)" always;

    # SPA routing
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

---

## Summary

This architecture provides a scalable, maintainable, and performant foundation for the multi-tenant WMS system using your specified tech stack. Key features include:

1. **Monorepo structure** with Turborepo for efficient builds and code sharing
2. **React + Vite** for fast development and optimized production builds
3. **Redux Toolkit + RTK Query** for centralized state and API caching
4. **Formik + Yup** for declarative form handling with schema validation
5. **Dynamic theming** with Tailwind CSS and CSS variables for white-labeling
6. **Robust authentication** with role-based access control
7. **Real-time updates** via Socket.io integration
8. **Performance optimizations** including code splitting, virtual scrolling, and lazy loading
9. **Comprehensive testing** at unit, integration, and E2E levels
10. **Type safety** throughout with TypeScript

The architecture is designed to scale horizontally as the system grows, with clear separation of concerns and well-defined interfaces between components.
