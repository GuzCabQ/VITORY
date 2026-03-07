# ET-001: Especificaciones Técnicas - Arquitectura General

---

## Índice del Documento

- [1. 📋 Información General](#1--información-general)
- [2. 🏗️ Arquitectura de la Solución](#2--arquitectura-de-la-solución)
- [3. 📱 Aplicación Móvil (Android APK)](#3--aplicación-móvil-android-apk)
- [4. 🌐 Portal Web](#4--portal-web)
- [5. ⚙️ Backend/API](#5--backendapi)
- [6. 🗄️ Base de Datos](#6--base-de-datos)
- [7. ☁️ Infraestructura Cloud](#7--infraestructura-cloud)
- [8. 🔐 Seguridad](#8--seguridad)
- [9. 📊 Monitoreo y Analytics](#9--monitoreo-y-analytics)
- [10. 💰 Costos Estimados](#10--costos-estimados)

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **Documento** | ET-001 |
| **Nombre** | Arquitectura General del Sistema |
| **Versión** | v1.0.0-beta |
| **Fecha** | 26/02/2026 |
| **Autor** | Equipo Técnico |

### 1.1 Alcance de Plataformas

| Plataforma | Usuarios Objetivo | Funcionalidades |
|------------|-------------------|-----------------|
| 📱 **App Móvil** | Jugadores, Capitanes, Árbitros | Registro, gestión, notificaciones push |
| 🌐 **Portal Web** | Organizadores, Administradores, Público | Administración, reportes, visualización |
| ⚙️ **API REST** | Todas las plataformas | Backend centralizado |

---

## 2. 🏗️ Arquitectura de la Solución

### 2.1 Diagrama de Arquitectura General

```mermaid
flowchart TB
    subgraph CLIENTES["📱 CLIENTES"]
        APP[App Android\nReact Native/Flutter]
        WEB[Portal Web\nReact/Next.js]
        PWA[PWA\nProgressive Web App]
    end

    subgraph CDN["🌐 CDN"]
        CF[Cloudflare]
    end

    subgraph GATEWAY["🔐 API GATEWAY"]
        NGINX[NGINX/Kong]
        RATE[Rate Limiter]
        AUTH[Auth Middleware]
    end

    subgraph BACKEND["⚙️ BACKEND"]
        API[API REST\nNode.js/NestJS]
        WS[WebSocket Server]
        JOBS[Background Jobs]
    end

    subgraph SERVICES["🔧 MICROSERVICIOS"]
        S1[Auth Service]
        S2[User Service]
        S3[Tournament Service]
        S4[Notification Service]
        S5[Payment Service]
    end

    subgraph DATA["📦 DATOS"]
        PG[(PostgreSQL\nPrimario)]
        REDIS[(Redis\nCache/Sessions)]
        S3DB[(S3/Spaces\nArchivos)]
    end

    subgraph EXTERNAL["🌍 EXTERNOS"]
        STRIPE[Stripe\nPagos]
        FCM[Firebase\nPush Notifications]
        SMTP[SendGrid\nEmail]
        MAPS[Google Maps\nUbicaciones]
    end

    APP & WEB & PWA --> CF
    CF --> NGINX --> RATE --> AUTH
    AUTH --> API & WS
    API --> S1 & S2 & S3 & S4 & S5
    S1 & S2 & S3 --> PG
    S1 --> REDIS
    S4 --> FCM & SMTP
    S5 --> STRIPE
    JOBS --> PG & REDIS
    S3 --> S3DB

    style API fill:#4CAF50,color:#fff
    style PG fill:#336791,color:#fff
```

### 2.2 Stack Tecnológico Recomendado

| Capa | Tecnología | Justificación |
|------|------------|---------------|
| **App Móvil** | React Native / Flutter | Cross-platform, código compartido |
| **Portal Web** | Next.js 14+ (React) | SSR, SEO, rendimiento |
| **API** | Node.js + NestJS | TypeScript, escalable, documentado |
| **Base de Datos** | PostgreSQL 15+ | Robusto, ACID, JSON support |
| **Cache** | Redis 7+ | Sesiones, cache, pub/sub |
| **Storage** | AWS S3 / DigitalOcean Spaces | Archivos, imágenes, PDFs |
| **CDN** | Cloudflare | Rendimiento, DDoS protection |

### 2.3 Distribución de Funcionalidades

```mermaid
flowchart LR
    subgraph APP["📱 APP MÓVIL"]
        A1[Registro/Login]
        A2[Perfil jugador]
        A3[Mi equipo]
        A4[Calendario partidos]
        A5[Notificaciones push]
        A6[Registrar resultado\nÁrbitros]
        A7[Evaluar árbitro]
    end

    subgraph WEB["🌐 PORTAL WEB"]
        W1[Administración torneos]
        W2[Gestión de campos]
        W3[Reportes y estadísticas]
        W4[Gestión de árbitros]
        W5[Tabla de posiciones pública]
        W6[Calendario público]
        W7[Pagos y facturación]
    end

    subgraph SHARED["🔄 COMPARTIDO"]
        S1[Autenticación]
        S2[Ver resultados]
        S3[Ver estadísticas]
        S4[Perfil básico]
    end

    APP --> SHARED
    WEB --> SHARED
```

---

## 3. 📱 Aplicación Móvil (Android APK)

### 3.1 Especificaciones Técnicas

| Aspecto | Especificación |
|---------|----------------|
| **Plataforma inicial** | Android 8.0+ (API 26+) |
| **Framework** | React Native 0.73+ / Flutter 3.x |
| **Lenguaje** | TypeScript / Dart |
| **Tamaño APK** | < 50 MB objetivo |
| **Arquitectura** | arm64-v8a, armeabi-v7a, x86_64 |

### 3.2 Funcionalidades de la App

| Módulo | Funcionalidades | Prioridad |
|--------|-----------------|-----------|
| **Auth** | Login, registro, recuperar contraseña | 🔴 Alta |
| **Perfil** | Ver/editar perfil, foto, estadísticas | 🔴 Alta |
| **Equipos** | Ver mi equipo, roster, invitaciones | 🔴 Alta |
| **Torneos** | Ver torneos, inscripciones, calendario | 🔴 Alta |
| **Partidos** | Calendario, detalles, resultados | 🔴 Alta |
| **Árbitros** | Panel árbitro, registrar resultado | 🟡 Media |
| **Notificaciones** | Push notifications | 🔴 Alta |
| **Offline** | Modo offline básico | 🟢 Baja |

### 3.3 Dependencias Principales (React Native)

```json
{
  "dependencies": {
    "react-native": "0.73.x",
    "@react-navigation/native": "^6.x",
    "@react-navigation/stack": "^6.x",
    "react-native-firebase": "^18.x",
    "@react-native-async-storage/async-storage": "^1.x",
    "axios": "^1.x",
    "react-native-push-notification": "^8.x",
    "react-native-image-picker": "^7.x",
    "react-native-maps": "^1.x",
    "@stripe/stripe-react-native": "^0.x",
    "react-native-keychain": "^8.x",
    "react-native-svg": "^14.x"
  }
}
```

### 3.4 Estructura del Proyecto (React Native)

```
gestdeport-app/
├── android/                    # Configuración Android nativa
│   ├── app/
│   │   ├── build.gradle
│   │   └── src/main/
│   │       ├── AndroidManifest.xml
│   │       └── res/
│   └── gradle.properties
├── ios/                        # (Futuro) iOS
├── src/
│   ├── api/                    # Llamadas a API
│   ├── components/             # Componentes reutilizables
│   ├── screens/                # Pantallas
│   │   ├── Auth/
│   │   ├── Home/
│   │   ├── Teams/
│   │   ├── Tournaments/
│   │   └── Profile/
│   ├── navigation/             # Configuración navegación
│   ├── store/                  # Estado global (Redux/Zustand)
│   ├── hooks/                  # Custom hooks
│   ├── utils/                  # Utilidades
│   └── types/                  # TypeScript types
├── assets/                     # Imágenes, fuentes
├── __tests__/                  # Tests
├── app.json
├── package.json
├── tsconfig.json
└── babel.config.js
```

---

## 4. 🌐 Portal Web

### 4.1 Especificaciones Técnicas

| Aspecto | Especificación |
|---------|----------------|
| **Framework** | Next.js 14+ (App Router) |
| **Lenguaje** | TypeScript 5.x |
| **Estilos** | Tailwind CSS 3.x |
| **UI Components** | shadcn/ui / Radix UI |
| **Estado** | Zustand / React Query |
| **Navegadores** | Chrome 90+, Firefox 90+, Safari 14+, Edge 90+ |

### 4.2 Funcionalidades del Portal

| Módulo | Funcionalidades | Usuarios |
|--------|-----------------|----------|
| **Dashboard** | Resumen, métricas, alertas | Admin, Org |
| **Torneos** | CRUD torneos, calendario, bracket | Admin, Org |
| **Equipos** | Gestión equipos, rosters | Admin |
| **Árbitros** | Solicitudes, asignaciones, evaluaciones | Admin, Org |
| **Partidos** | Calendario, resultados, estadísticas | Admin, Org |
| **Usuarios** | Gestión usuarios, roles | Admin |
| **Reportes** | Estadísticas, exportar, gráficos | Admin, Org |
| **Configuración** | Sistema, campos, categorías | Admin |
| **Público** | Tabla posiciones, calendario, resultados | Todos |

### 4.3 Estructura del Proyecto (Next.js)

```
gestdeport-web/
├── app/                        # App Router (Next.js 14)
│   ├── (auth)/                 # Rutas autenticación
│   │   ├── login/
│   │   └── register/
│   ├── (dashboard)/            # Rutas protegidas
│   │   ├── layout.tsx
│   │   ├── page.tsx            # Dashboard
│   │   ├── tournaments/
│   │   ├── teams/
│   │   ├── referees/
│   │   ├── matches/
│   │   └── settings/
│   ├── (public)/               # Rutas públicas
│   │   ├── tournaments/[id]/
│   │   ├── standings/
│   │   └── schedule/
│   ├── api/                    # API Routes (BFF)
│   ├── layout.tsx
│   └── page.tsx                # Landing
├── components/
│   ├── ui/                     # Componentes base
│   ├── forms/                  # Formularios
│   ├── tables/                 # Tablas de datos
│   ├── charts/                 # Gráficos
│   └── layout/                 # Layout components
├── lib/
│   ├── api.ts                  # Cliente API
│   ├── auth.ts                 # Utilidades auth
│   └── utils.ts                # Utilidades generales
├── hooks/                      # Custom hooks
├── types/                      # TypeScript types
├── styles/
│   └── globals.css
├── public/                     # Assets estáticos
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
└── package.json
```

### 4.4 Dependencias Principales (Next.js)

```json
{
  "dependencies": {
    "next": "14.x",
    "react": "18.x",
    "react-dom": "18.x",
    "@tanstack/react-query": "^5.x",
    "zustand": "^4.x",
    "axios": "^1.x",
    "tailwindcss": "^3.x",
    "@radix-ui/react-dialog": "^1.x",
    "@radix-ui/react-dropdown-menu": "^2.x",
    "recharts": "^2.x",
    "date-fns": "^3.x",
    "zod": "^3.x",
    "react-hook-form": "^7.x",
    "@hookform/resolvers": "^3.x",
    "next-auth": "^5.x",
    "lucide-react": "^0.x"
  }
}
```

---

## 5. ⚙️ Backend/API

### 5.1 Especificaciones Técnicas

| Aspecto | Especificación |
|---------|----------------|
| **Framework** | NestJS 10.x |
| **Runtime** | Node.js 20 LTS |
| **Lenguaje** | TypeScript 5.x |
| **ORM** | Prisma 5.x / TypeORM |
| **Documentación** | Swagger/OpenAPI 3.0 |
| **Testing** | Jest, Supertest |

### 5.2 Estructura del Proyecto (NestJS)

```
gestdeport-api/
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   ├── common/
│   │   ├── decorators/
│   │   ├── filters/
│   │   ├── guards/
│   │   ├── interceptors/
│   │   └── pipes/
│   ├── config/
│   │   └── configuration.ts
│   ├── modules/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── players/
│   │   ├── teams/
│   │   ├── tournaments/
│   │   ├── matches/
│   │   ├── referees/
│   │   ├── payments/
│   │   └── notifications/
│   └── prisma/
│       ├── prisma.module.ts
│       ├── prisma.service.ts
│       └── schema.prisma
├── test/
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── docker-compose.yml
├── Dockerfile
├── nest-cli.json
├── package.json
└── tsconfig.json
```

---

## 6. 🗄️ Base de Datos

### 6.1 Especificaciones

| Aspecto | Especificación |
|---------|----------------|
| **Motor** | PostgreSQL 15+ |
| **Hosting** | AWS RDS / DigitalOcean Managed DB |
| **Respaldos** | Automáticos cada 6 horas |
| **Réplicas** | 1 réplica de lectura |
| **SSL** | Obligatorio |

### 6.2 Diagrama Simplificado

```mermaid
erDiagram
    users ||--o{ players : "is"
    users ||--o{ referees : "is"
    players ||--o{ team_players : "belongs"
    teams ||--o{ team_players : "has"
    teams ||--o{ inscriptions : "registers"
    tournaments ||--o{ inscriptions : "receives"
    tournaments ||--o{ matches : "contains"
    matches ||--o{ results : "has"
    referees ||--o{ match_assignments : "assigned"
    matches ||--o{ match_assignments : "requires"
```

---

## 7. ☁️ Infraestructura Cloud

### 7.1 Opción A: AWS

```mermaid
flowchart TB
    subgraph AWS["☁️ AWS"]
        CF[CloudFront CDN]
        ALB[Application Load Balancer]
        
        subgraph ECS["ECS Fargate"]
            API1[API Container 1]
            API2[API Container 2]
        end
        
        subgraph RDS["RDS"]
            PG[(PostgreSQL)]
            PG_READ[(Read Replica)]
        end
        
        REDIS[ElastiCache Redis]
        S3[S3 Bucket]
        SES[SES Email]
        
        CF --> ALB --> ECS
        ECS --> RDS & REDIS & S3
        ECS --> SES
    end
```

### 7.2 Opción B: DigitalOcean (Más económica)

```mermaid
flowchart TB
    subgraph DO["☁️ DigitalOcean"]
        CDN[Spaces CDN]
        LB[Load Balancer]
        
        subgraph APP["App Platform"]
            API1[API Service]
            WEB1[Web Service]
        end
        
        DB[(Managed PostgreSQL)]
        REDIS[(Managed Redis)]
        SPACES[Spaces Storage]
        
        CDN --> LB --> APP
        APP --> DB & REDIS & SPACES
    end
```

---

## 8. 🔐 Seguridad

### 8.1 Medidas de Seguridad

| Capa | Medida | Implementación |
|------|--------|----------------|
| **Transporte** | HTTPS/TLS 1.3 | Let's Encrypt / Cloudflare |
| **Auth** | JWT + Refresh Tokens | next-auth / Passport.js |
| **Passwords** | BCrypt (cost 12) | bcryptjs |
| **API** | Rate Limiting | express-rate-limit |
| **Input** | Validación/Sanitización | Zod, class-validator |
| **Headers** | Security Headers | Helmet.js |
| **CORS** | Whitelist origins | @nestjs/common |
| **Datos** | Encryption at rest | AWS/DO encryption |

### 8.2 Autenticación

```mermaid
sequenceDiagram
    participant U as Usuario
    participant APP as App/Web
    participant API as API
    participant DB as Database

    U->>APP: Login (email, password)
    APP->>API: POST /auth/login
    API->>DB: Verificar credenciales
    DB-->>API: Usuario válido
    API->>API: Generar JWT + Refresh Token
    API-->>APP: { accessToken, refreshToken }
    APP->>APP: Guardar tokens (Keychain/HttpOnly Cookie)
    
    Note over U,DB: Peticiones autenticadas
    APP->>API: GET /api/resource (Authorization: Bearer token)
    API->>API: Validar JWT
    API-->>APP: Recurso
    
    Note over U,DB: Token expirado
    APP->>API: POST /auth/refresh { refreshToken }
    API->>DB: Validar refresh token
    API-->>APP: { newAccessToken }
```

---

## 9. 📊 Monitoreo y Analytics

### 9.1 Herramientas Recomendadas

| Categoría | Herramienta | Propósito |
|-----------|-------------|-----------|
| **APM** | Sentry | Errores, performance |
| **Logs** | Papertrail / CloudWatch | Logs centralizados |
| **Métricas** | Prometheus + Grafana | Métricas servidor |
| **Analytics App** | Firebase Analytics | Uso de la app |
| **Analytics Web** | Plausible / GA4 | Tráfico web |
| **Uptime** | Better Uptime | Monitoreo disponibilidad |

---

## 10. 💰 Costos Estimados

> **Nota:** Costos en MXN. Tipo de cambio referencia: 1 USD ≈ $17.50 MXN

### 10.1 Costos Mensuales (Estimados MXN)

| Servicio | DigitalOcean | AWS |
|----------|:------------:|:---:|
| **Hosting API** | $420-840 | $875-1,750 |
| **Base de Datos** | $260-525 | $525-1,050 |
| **Redis Cache** | $260 | $440-875 |
| **Storage (50GB)** | $85 | $85-175 |
| **CDN** | Incluido | $175-350 |
| **Email (10k/mes)** | $260-350 | $175-260 |
| **SSL** | Gratis | Gratis |
| **Dominio** | $210/año | $210/año |
| **TOTAL MENSUAL** | **$1,295-2,065** | **$2,275-4,460** |

### 10.2 Costos Únicos

| Concepto | Costo MXN |
|----------|-----------|
| Cuenta Google Play | $440 (único) |
| Cuenta Apple Developer | $1,730/año |
| Dominio .com | $210-260/año |
| Certificado SSL | Gratis (Let's Encrypt) |
| Registro de marca (IMPI) | $3,500 |

---

## Referencias

- [Documento ET-002: Publicación App Android](./ET-002-publicacion-android.md)
- [Documento ET-003: Despliegue Portal Web](./ET-003-despliegue-web.md)

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | ET-001-arquitectura-general.md |
| **Versión** | v1.0.0-beta |
| **Última revisión** | 26/02/2026 |
