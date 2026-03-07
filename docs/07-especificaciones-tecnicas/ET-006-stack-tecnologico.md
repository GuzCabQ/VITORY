# ET-006: Stack Tecnológico y Roadmap de Escalabilidad

---

## Índice del Documento

- [1. 📋 Información General](#1--información-general)
- [2. 🎯 Criterios de Selección](#2--criterios-de-selección)
- [3. 🚀 Fase 1: MVP (Presupuesto Mínimo)](#3--fase-1-mvp-presupuesto-mínimo)
- [4. 📈 Fase 2: Crecimiento](#4--fase-2-crecimiento)
- [5. ⚡ Fase 3: Escala](#5--fase-3-escala)
- [6. 🔌 APIs y Servicios Externos](#6--apis-y-servicios-externos)
- [7. 📱 Tecnologías Mobile](#7--tecnologías-mobile)
- [8. 🌐 Tecnologías Web](#8--tecnologías-web)
- [9. ⚙️ Tecnologías Backend](#9--tecnologías-backend)
- [10. 🗄️ Bases de Datos](#10--bases-de-datos)
- [11. 🔄 Comparativa de Frameworks](#11--comparativa-de-frameworks)
- [12. 🛣️ Roadmap de Evolución](#12--roadmap-de-evolución)
- [13. 💰 Resumen de Costos por Fase](#13--resumen-de-costos-por-fase)
- [14. ✅ Recomendación Final](#14--recomendación-final)

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **Documento** | ET-006 |
| **Nombre** | Stack Tecnológico y Roadmap de Escalabilidad |
| **Versión** | v1.0.0 |
| **Fecha** | 26/02/2026 |
| **Objetivo** | Definir tecnologías por fase de crecimiento |

### 1.1 Filosofía de Selección

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🎯 PRINCIPIOS DE SELECCIÓN TECNOLÓGICA                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  1. COMENZAR SIMPLE                                                     │
│     → No sobre-ingenierizar desde el inicio                            │
│     → Validar la idea antes de invertir en infraestructura             │
│                                                                          │
│  2. ESCALABILIDAD PROGRESIVA                                            │
│     → Diseñar para poder escalar, no escalar desde día 1               │
│     → Migración gradual sin reescribir todo                            │
│                                                                          │
│  3. COSTO-EFECTIVIDAD                                                   │
│     → Aprovechar tiers gratuitos mientras sea posible                  │
│     → Pagar solo cuando hay ingresos o usuarios reales                 │
│                                                                          │
│  4. EXPERIENCIA DEL DESARROLLADOR                                       │
│     → Tecnologías con buena documentación                              │
│     → Comunidad activa para resolver problemas                         │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 🎯 Criterios de Selección

### 2.1 Matriz de Evaluación

| Criterio | Peso | Descripción |
|----------|------|-------------|
| **Costo inicial** | 25% | ¿Tiene tier gratuito? ¿Qué tan económico es empezar? |
| **Escalabilidad** | 20% | ¿Puede crecer sin reescribir? |
| **Curva de aprendizaje** | 20% | ¿Qué tan rápido se puede ser productivo? |
| **Comunidad** | 15% | ¿Hay soporte, tutoriales, respuestas en Stack Overflow? |
| **Rendimiento** | 10% | ¿Es suficientemente rápido para el caso de uso? |
| **Madurez** | 10% | ¿Es estable? ¿Tiene futuro? |

### 2.2 Escenarios de Usuario

| Fase | Usuarios | Equipos | Torneos Activos | Partidos/Semana |
|------|----------|---------|-----------------|-----------------|
| **MVP** | 100-500 | 10-30 | 1-3 | 10-30 |
| **Crecimiento** | 500-5,000 | 30-200 | 5-20 | 50-200 |
| **Escala** | 5,000-50,000+ | 200-2,000+ | 20-100+ | 200-1,000+ |

---

## 3. 🚀 Fase 1: MVP (Presupuesto Mínimo)

### 3.1 Objetivo de esta Fase

> **Meta:** Validar la idea con usuarios reales gastando lo mínimo posible ($0-500 MXN/mes)

### 3.2 Stack Recomendado MVP

```mermaid
flowchart TB
    subgraph FRONTEND["📱 FRONTEND"]
        WEB[Next.js 14\nVercel Free]
        APP[Expo/React Native\nExpo Go]
    end

    subgraph BACKEND["⚙️ BACKEND"]
        API[Supabase\nBackend as a Service]
    end

    subgraph DATA["📦 DATOS"]
        DB[(Supabase PostgreSQL\n500MB gratis)]
        AUTH[Supabase Auth\nGratis]
        STORAGE[Supabase Storage\n1GB gratis]
    end

    WEB & APP --> API
    API --> DB & AUTH & STORAGE

    style API fill:#3ECF8E,color:#fff
    style DB fill:#3ECF8E,color:#fff
```

### 3.3 Tecnologías MVP Detalladas

#### Frontend Web

| Tecnología | Justificación | Costo |
|------------|---------------|-------|
| **Next.js 14** | SSR, SEO, App Router, excelente DX | Gratis |
| **Tailwind CSS** | Desarrollo rápido, responsive | Gratis |
| **shadcn/ui** | Componentes accesibles y personalizables | Gratis |
| **Vercel** | Deploy automático, SSL, CDN | Gratis (hobby) |

#### Frontend Mobile

| Tecnología | Justificación | Costo |
|------------|---------------|-------|
| **Expo (React Native)** | Sin necesidad de Xcode/Android Studio inicial | Gratis |
| **Expo Go** | Testing instantáneo en dispositivo real | Gratis |
| **NativeWind** | Tailwind para React Native | Gratis |

#### Backend + Base de Datos

| Tecnología | Justificación | Costo |
|------------|---------------|-------|
| **Supabase** | PostgreSQL + Auth + Storage + Realtime | Gratis (500MB DB) |
| **Supabase Auth** | Autenticación completa, social login | Gratis |
| **Supabase Storage** | Almacenamiento de archivos | Gratis (1GB) |
| **Supabase Edge Functions** | Lógica serverless | Gratis (500K invocaciones) |

### 3.4 Arquitectura MVP

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        ARQUITECTURA MVP                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Usuario                                                                │
│     │                                                                   │
│     ├──→ 📱 Expo App ──────────┐                                       │
│     │    (React Native)        │                                       │
│     │                          ▼                                       │
│     └──→ 🌐 Next.js ────→ Supabase ────→ PostgreSQL                    │
│          (Vercel)         (BaaS)         (500MB gratis)                │
│                              │                                         │
│                              ├──→ Auth (usuarios)                      │
│                              ├──→ Storage (fotos)                      │
│                              └──→ Realtime (notificaciones)            │
│                                                                          │
│  COSTO MENSUAL: $0 MXN (dentro de límites gratuitos)                   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.5 Límites del Tier Gratuito de Supabase

| Recurso | Límite Gratis | Suficiente para MVP |
|---------|---------------|---------------------|
| Base de datos | 500 MB | ✅ ~10,000 usuarios |
| Almacenamiento | 1 GB | ✅ ~2,000 fotos |
| Ancho de banda | 2 GB/mes | ✅ Uso moderado |
| Edge Functions | 500K/mes | ✅ Suficiente |
| Auth users | Ilimitados | ✅ |
| Realtime | 200 conexiones | ⚠️ Límite a considerar |

### 3.6 Código de Ejemplo MVP

#### Configuración Supabase + Next.js

```typescript
// lib/supabase.ts
import { createClient } from '@supabase/supabase-js';

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!;
const supabaseKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!;

export const supabase = createClient(supabaseUrl, supabaseKey);

// Tipos generados automáticamente
export type Database = {
  public: {
    Tables: {
      jugadores: {
        Row: {
          id: string;
          nombre: string;
          email: string;
          fecha_nacimiento: string;
          genero: 'M' | 'F';
          created_at: string;
        };
        Insert: Omit<Row, 'id' | 'created_at'>;
        Update: Partial<Insert>;
      };
      // ... más tablas
    };
  };
};
```

#### CRUD Básico

```typescript
// services/jugadores.ts
import { supabase } from '@/lib/supabase';

export const jugadoresService = {
  // Crear jugador
  async crear(data: JugadorInsert) {
    const { data: jugador, error } = await supabase
      .from('jugadores')
      .insert(data)
      .select()
      .single();
    
    if (error) throw error;
    return jugador;
  },

  // Listar jugadores de un equipo
  async listarPorEquipo(equipoId: string) {
    const { data, error } = await supabase
      .from('jugadores')
      .select(`
        *,
        equipo_jugadores!inner(
          equipo_id,
          posicion,
          numero_playera
        )
      `)
      .eq('equipo_jugadores.equipo_id', equipoId);
    
    if (error) throw error;
    return data;
  },

  // Actualizar
  async actualizar(id: string, data: JugadorUpdate) {
    const { data: jugador, error } = await supabase
      .from('jugadores')
      .update(data)
      .eq('id', id)
      .select()
      .single();
    
    if (error) throw error;
    return jugador;
  }
};
```

### 3.7 Costos Fase MVP

| Servicio | Costo MXN/mes |
|----------|---------------|
| Supabase | $0 (Free tier) |
| Vercel | $0 (Hobby) |
| Expo | $0 |
| Dominio | ~$17 |
| **TOTAL** | **~$17-50/mes** |

---

## 4. 📈 Fase 2: Crecimiento

### 4.1 Cuándo Migrar a Fase 2

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🚨 SEÑALES PARA MIGRAR A FASE 2                                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ✓ Base de datos > 400 MB (80% del límite)                             │
│  ✓ Más de 200 conexiones simultáneas de realtime                       │
│  ✓ Necesidad de lógica de negocio más compleja                         │
│  ✓ Requisitos de personalización que Supabase no cubre                 │
│  ✓ Ingresos que justifican la inversión                                │
│  ✓ Más de 1,000 usuarios activos mensuales                             │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Stack Recomendado Fase 2

```mermaid
flowchart TB
    subgraph FRONTEND["📱 FRONTEND"]
        WEB[Next.js 14\nVercel Pro]
        APP[React Native CLI\nEAS Build]
    end

    subgraph GATEWAY["🔐 GATEWAY"]
        CDN[Cloudflare]
    end

    subgraph BACKEND["⚙️ BACKEND"]
        API[NestJS\nRailway]
    end

    subgraph DATA["📦 DATOS"]
        PG[(PostgreSQL\nSupabase Pro / Railway)]
        REDIS[(Upstash Redis)]
        S3[Cloudflare R2]
    end

    subgraph SERVICES["🔧 SERVICIOS"]
        AUTH[Auth.js / Supabase Auth]
        PUSH[Firebase FCM]
        EMAIL[Resend]
        PAY[Stripe]
    end

    WEB & APP --> CDN --> API
    API --> PG & REDIS & S3
    API --> AUTH & PUSH & EMAIL & PAY

    style API fill:#E0234E,color:#fff
    style PG fill:#336791,color:#fff
```

### 4.3 Tecnologías Fase 2 Detalladas

#### Backend

| Tecnología | Justificación | Costo MXN/mes |
|------------|---------------|---------------|
| **NestJS** | Framework estructurado, TypeScript, escalable | $0 (código) |
| **Railway** | PaaS simple, buen precio, PostgreSQL incluido | ~$175-350 |
| **Prisma ORM** | Type-safe, migraciones, excelente DX | $0 |

#### Base de Datos

| Opción | Capacidad | Costo MXN/mes |
|--------|-----------|---------------|
| **Supabase Pro** | 8 GB, backups diarios | ~$440 |
| **Railway PostgreSQL** | 1-8 GB según uso | ~$85-350 |
| **PlanetScale** | MySQL, branching | ~$500+ |

#### Cache y Sesiones

| Tecnología | Justificación | Costo MXN/mes |
|------------|---------------|---------------|
| **Upstash Redis** | Serverless Redis, pay-per-use | ~$0-175 |
| **Redis Cloud** | Redis gestionado | ~$0-260 |

#### Mobile

| Tecnología | Justificación | Costo MXN/mes |
|------------|---------------|---------------|
| **React Native CLI** | Más control que Expo | $0 |
| **EAS Build** | Builds en la nube | ~$500+ |
| **Fastlane** | CI/CD para apps | $0 |

### 4.4 Arquitectura Fase 2

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      ARQUITECTURA FASE 2                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Usuarios                                                               │
│     │                                                                   │
│     ├──→ 📱 React Native ──┐                                           │
│     │                      │                                           │
│     └──→ 🌐 Next.js ───────┼──→ Cloudflare ──→ NestJS API             │
│                            │       CDN           (Railway)             │
│                            │                        │                  │
│                            │                        ├──→ PostgreSQL    │
│                            │                        ├──→ Redis         │
│                            │                        └──→ R2 Storage    │
│                            │                                           │
│                            └──→ Supabase Realtime (WebSockets)         │
│                                                                          │
│  COSTO MENSUAL: ~$1,000-2,000 MXN                                      │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.5 Estructura del Proyecto NestJS

```
gestdeport-api/
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   │
│   ├── common/
│   │   ├── decorators/
│   │   │   └── current-user.decorator.ts
│   │   ├── guards/
│   │   │   ├── jwt-auth.guard.ts
│   │   │   └── roles.guard.ts
│   │   ├── filters/
│   │   │   └── http-exception.filter.ts
│   │   └── interceptors/
│   │       └── transform.interceptor.ts
│   │
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── auth.module.ts
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── strategies/
│   │   │   │   └── jwt.strategy.ts
│   │   │   └── dto/
│   │   │       ├── login.dto.ts
│   │   │       └── register.dto.ts
│   │   │
│   │   ├── jugadores/
│   │   │   ├── jugadores.module.ts
│   │   │   ├── jugadores.controller.ts
│   │   │   ├── jugadores.service.ts
│   │   │   └── dto/
│   │   │
│   │   ├── equipos/
│   │   ├── torneos/
│   │   ├── partidos/
│   │   ├── arbitros/
│   │   └── pagos/
│   │
│   └── prisma/
│       ├── prisma.module.ts
│       └── prisma.service.ts
│
├── prisma/
│   ├── schema.prisma
│   └── migrations/
│
├── test/
├── Dockerfile
├── docker-compose.yml
└── package.json
```

### 4.6 Costos Fase 2

| Servicio | Costo MXN/mes |
|----------|---------------|
| Vercel Pro | $350 |
| Railway (API + DB) | $350-700 |
| Upstash Redis | $85-175 |
| Cloudflare Pro | $350 |
| Resend (emails) | $0-350 |
| Firebase (push) | $0 |
| EAS Build | $500 |
| **TOTAL** | **~$1,500-2,500/mes** |

---

## 5. ⚡ Fase 3: Escala

### 5.1 Cuándo Migrar a Fase 3

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🚨 SEÑALES PARA MIGRAR A FASE 3                                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ✓ Más de 10,000 usuarios activos                                      │
│  ✓ Necesidad de alta disponibilidad (99.9%+)                           │
│  ✓ Picos de tráfico significativos (días de partido)                   │
│  ✓ Requerimientos de compliance (datos sensibles)                      │
│  ✓ Múltiples equipos de desarrollo trabajando                          │
│  ✓ Ingresos > $50,000 MXN/mes                                          │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Stack Recomendado Fase 3

```mermaid
flowchart TB
    subgraph LB["⚖️ LOAD BALANCING"]
        CF[Cloudflare]
        ALB[AWS ALB]
    end

    subgraph COMPUTE["🖥️ COMPUTE"]
        ECS1[ECS Task 1]
        ECS2[ECS Task 2]
        ECS3[ECS Task 3]
    end

    subgraph DATA["📦 DATOS"]
        RDS[(RDS PostgreSQL\nMulti-AZ)]
        REDIS[(ElastiCache\nRedis Cluster)]
        S3[(S3 + CloudFront)]
    end

    subgraph ASYNC["📨 ASYNC"]
        SQS[SQS Queues]
        LAMBDA[Lambda Workers]
    end

    subgraph MONITOR["📊 MONITOREO"]
        CW[CloudWatch]
        XRAY[X-Ray]
        SENTRY[Sentry]
    end

    CF --> ALB --> ECS1 & ECS2 & ECS3
    ECS1 & ECS2 & ECS3 --> RDS & REDIS
    ECS1 & ECS2 & ECS3 --> SQS --> LAMBDA
    ECS1 & ECS2 & ECS3 --> CW & XRAY
    
    style RDS fill:#336791,color:#fff
    style REDIS fill:#DC382D,color:#fff
```

### 5.3 Tecnologías Fase 3 Detalladas

#### Infraestructura

| Tecnología | Justificación | Costo MXN/mes |
|------------|---------------|---------------|
| **AWS ECS Fargate** | Containers sin servidores, auto-scaling | ~$1,750-3,500 |
| **AWS ALB** | Load balancing, SSL termination | ~$350-700 |
| **AWS RDS** | PostgreSQL gestionado, Multi-AZ | ~$1,750-3,500 |
| **AWS ElastiCache** | Redis cluster, alta disponibilidad | ~$875-1,750 |

#### Procesamiento Async

| Tecnología | Justificación | Costo MXN/mes |
|------------|---------------|---------------|
| **AWS SQS** | Colas de mensajes, desacople | ~$50-175 |
| **AWS Lambda** | Workers serverless | ~$0-350 |
| **EventBridge** | Eventos programados | ~$50 |

#### Monitoreo

| Tecnología | Justificación | Costo MXN/mes |
|------------|---------------|---------------|
| **CloudWatch** | Métricas y logs AWS | ~$175-525 |
| **Sentry** | Error tracking, performance | ~$440-875 |
| **DataDog** | APM completo (alternativa) | ~$1,750+ |

### 5.4 Arquitectura Fase 3

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      ARQUITECTURA FASE 3 (AWS)                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Internet                                                               │
│     │                                                                   │
│     ▼                                                                   │
│  Cloudflare (WAF + CDN)                                                │
│     │                                                                   │
│     ▼                                                                   │
│  AWS ALB (Load Balancer)                                               │
│     │                                                                   │
│     ├──────────┬──────────┐                                            │
│     ▼          ▼          ▼                                            │
│  ECS Task   ECS Task   ECS Task    (Auto-scaling 2-10)                 │
│     │          │          │                                            │
│     └──────────┼──────────┘                                            │
│                │                                                        │
│     ┌──────────┼──────────┐                                            │
│     ▼          ▼          ▼                                            │
│  RDS       ElastiCache    S3                                           │
│  (Multi-AZ)  (Cluster)   (CDN)                                         │
│                │                                                        │
│                ▼                                                        │
│  SQS ──→ Lambda Workers ──→ SNS (notificaciones)                       │
│                                                                          │
│  COSTO MENSUAL: ~$7,000-15,000 MXN                                     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.5 Costos Fase 3

| Servicio | Costo MXN/mes |
|----------|---------------|
| AWS ECS Fargate | $1,750-3,500 |
| AWS RDS Multi-AZ | $1,750-3,500 |
| AWS ElastiCache | $875-1,750 |
| AWS ALB | $350-700 |
| AWS S3 + CloudFront | $175-525 |
| AWS SQS + Lambda | $175-525 |
| CloudWatch | $175-350 |
| Sentry | $440-875 |
| Cloudflare Enterprise | $3,500+ |
| **TOTAL** | **~$9,000-15,000/mes** |

---

## 6. 🔌 APIs y Servicios Externos

### 6.1 Autenticación

| Servicio | Tier Gratis | Costo Pro | Recomendación |
|----------|-------------|-----------|---------------|
| **Supabase Auth** | Ilimitado | Incluido | ✅ MVP |
| **Auth0** | 7,500 MAU | $400+/mes | Fase 2+ |
| **Clerk** | 10,000 MAU | $440+/mes | Fase 2+ |
| **Firebase Auth** | Ilimitado | $0 | ✅ Alternativa |
| **Auth.js (NextAuth)** | N/A | $0 | ✅ Self-hosted |

### 6.2 Pagos

| Servicio | Comisión | Características | Recomendación |
|----------|----------|-----------------|---------------|
| **Stripe** | 3.6% + $3 MXN | Completo, buena API | ✅ Todas las fases |
| **MercadoPago** | 3.49% + IVA | Popular en LATAM | Alternativa MX |
| **Conekta** | 2.9% + $2.5 MXN | Mexicano, OXXO | Alternativa MX |
| **OpenPay** | 2.9% + $2.5 MXN | Mexicano, Bancos | Alternativa MX |

### 6.3 Notificaciones Push

| Servicio | Tier Gratis | Costo | Recomendación |
|----------|-------------|-------|---------------|
| **Firebase FCM** | Ilimitado | $0 | ✅ Todas las fases |
| **OneSignal** | 10,000 subs | $175+/mes | Alternativa |
| **Expo Notifications** | Ilimitado | $0 | ✅ Con Expo |

### 6.4 Email Transaccional

| Servicio | Tier Gratis | Costo/1000 | Recomendación |
|----------|-------------|------------|---------------|
| **Resend** | 3,000/mes | $35/mes (50k) | ✅ MVP/Fase 2 |
| **SendGrid** | 100/día | $350/mes (40k) | Fase 2+ |
| **AWS SES** | 62k (desde EC2) | $1.75/1000 | Fase 3 |
| **Mailgun** | 5,000/mes (3 meses) | $615/mes (50k) | Alternativa |

### 6.5 Almacenamiento de Archivos

| Servicio | Tier Gratis | Costo/GB | Recomendación |
|----------|-------------|----------|---------------|
| **Supabase Storage** | 1 GB | $4.40/GB | ✅ MVP |
| **Cloudflare R2** | 10 GB | $0.26/GB | ✅ Fase 2+ |
| **AWS S3** | 5 GB (12 meses) | $0.40/GB | Fase 3 |
| **DigitalOcean Spaces** | N/A | $85/250GB | Alternativa |

### 6.6 Mapas y Ubicación

| Servicio | Tier Gratis | Costo | Recomendación |
|----------|-------------|-------|---------------|
| **Google Maps** | $3,500/mes crédito | $12/1000 loads | ✅ Producción |
| **Mapbox** | 50,000 loads/mes | $8.75/1000 | Alternativa |
| **OpenStreetMap** | Ilimitado | $0 | ✅ MVP (básico) |

### 6.7 Analytics

| Servicio | Tier Gratis | Costo | Recomendación |
|----------|-------------|-------|---------------|
| **Plausible** | N/A | $150+/mes | ✅ Privacy-first |
| **Google Analytics** | Ilimitado | $0 | ✅ Todas las fases |
| **Mixpanel** | 20M eventos/mes | $440+/mes | Fase 2+ |
| **PostHog** | 1M eventos/mes | $0 | ✅ Self-hosteable |

---

## 7. 📱 Tecnologías Mobile

### 7.1 Comparativa de Frameworks

| Framework | Lenguaje | Performance | Ecosistema | Curva | Recomendación |
|-----------|----------|-------------|------------|-------|---------------|
| **React Native** | TypeScript | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Media | ✅ Recomendado |
| **Flutter** | Dart | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Media | Alternativa |
| **Expo** | TypeScript | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Fácil | ✅ MVP |
| **Ionic** | TypeScript | ⭐⭐⭐ | ⭐⭐⭐ | Fácil | Web-first |
| **Nativo (Kotlin/Swift)** | Kotlin/Swift | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Difícil | Máximo control |

### 7.2 Expo vs React Native CLI

| Aspecto | Expo | React Native CLI |
|---------|------|------------------|
| **Setup** | Minutos | Horas |
| **OTA Updates** | ✅ Incluido | Configurar CodePush |
| **Librerías nativas** | Limitadas (Expo SDK) | Todas |
| **Build** | EAS (nube) | Local o CI/CD |
| **Tamaño APK** | Mayor (~50MB+) | Menor (~20-30MB) |
| **Ejecting** | Posible | N/A |

### 7.3 Recomendación por Fase

```
┌─────────────────────────────────────────────────────────────────────────┐
│  📱 RECOMENDACIÓN MOBILE POR FASE                                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  FASE 1 (MVP):                                                          │
│  └── Expo managed workflow                                             │
│      ✓ Setup instantáneo                                               │
│      ✓ Testing con Expo Go                                             │
│      ✓ OTA updates gratis                                              │
│      ✓ Suficiente para 90% de features                                 │
│                                                                          │
│  FASE 2 (Crecimiento):                                                  │
│  └── Expo con desarrollo customs (expo-dev-client)                     │
│      ✓ Librerías nativas cuando se necesiten                           │
│      ✓ Mantiene beneficios de Expo                                     │
│      ✓ EAS Build para compilación                                      │
│                                                                          │
│  FASE 3 (Escala):                                                       │
│  └── Expo prebuild o React Native CLI                                  │
│      ✓ Control total                                                   │
│      ✓ Optimizaciones de rendimiento                                   │
│      ✓ CI/CD propio                                                    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.4 Librerías Esenciales React Native

```json
{
  "dependencies": {
    "expo": "~50.0.0",
    "@react-navigation/native": "^6.x",
    "@react-navigation/native-stack": "^6.x",
    "@tanstack/react-query": "^5.x",
    "zustand": "^4.x",
    "nativewind": "^4.x",
    "react-native-reanimated": "~3.6.0",
    "react-native-gesture-handler": "~2.14.0",
    "expo-image": "~1.10.0",
    "expo-notifications": "~0.27.0",
    "expo-secure-store": "~12.8.0",
    "@supabase/supabase-js": "^2.x",
    "react-hook-form": "^7.x",
    "zod": "^3.x",
    "date-fns": "^3.x"
  }
}
```

---

## 8. 🌐 Tecnologías Web

### 8.1 Comparativa de Frameworks Frontend

| Framework | SSR/SSG | Rendimiento | Ecosistema | Curva | Recomendación |
|-----------|---------|-------------|------------|-------|---------------|
| **Next.js 14** | ✅/✅ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Media | ✅ Recomendado |
| **Nuxt 3** | ✅/✅ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Media | Si prefieres Vue |
| **Remix** | ✅/❌ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Media | Alternativa |
| **Astro** | ❌/✅ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Fácil | Contenido estático |
| **SvelteKit** | ✅/✅ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | Fácil | Alternativa |

### 8.2 UI Component Libraries

| Librería | Estilo | Personalización | Accesibilidad | Recomendación |
|----------|--------|-----------------|---------------|---------------|
| **shadcn/ui** | Tailwind | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ✅ Recomendado |
| **Radix UI** | Unstyled | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Base de shadcn |
| **Chakra UI** | Styled | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Alternativa |
| **MUI** | Material | ⭐⭐⭐ | ⭐⭐⭐⭐ | Si usas Material |
| **Mantine** | Styled | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Alternativa |

### 8.3 State Management

| Librería | Complejidad | Tamaño | DevTools | Recomendación |
|----------|-------------|--------|----------|---------------|
| **Zustand** | Baja | 1KB | ✅ | ✅ Estado global simple |
| **Jotai** | Baja | 2KB | ✅ | Atoms (como Recoil) |
| **TanStack Query** | Media | 12KB | ✅ | ✅ Server state |
| **Redux Toolkit** | Alta | 10KB | ✅ | Apps muy complejas |

### 8.4 Librerías Esenciales Web

```json
{
  "dependencies": {
    "next": "14.x",
    "react": "18.x",
    "@tanstack/react-query": "^5.x",
    "zustand": "^4.x",
    "tailwindcss": "^3.x",
    "@radix-ui/react-dialog": "^1.x",
    "@radix-ui/react-dropdown-menu": "^2.x",
    "@radix-ui/react-toast": "^1.x",
    "react-hook-form": "^7.x",
    "@hookform/resolvers": "^3.x",
    "zod": "^3.x",
    "date-fns": "^3.x",
    "recharts": "^2.x",
    "lucide-react": "^0.x",
    "@supabase/ssr": "^0.x",
    "next-themes": "^0.x"
  }
}
```

---

## 9. ⚙️ Tecnologías Backend

### 9.1 Comparativa de Frameworks

| Framework | Lenguaje | Performance | Estructura | Docs | Recomendación |
|-----------|----------|-------------|------------|------|---------------|
| **NestJS** | TypeScript | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ✅ Fase 2+ |
| **Express** | JS/TS | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ | Simple/MVP |
| **Fastify** | JS/TS | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | Alta performance |
| **Hono** | TypeScript | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | Edge/Serverless |
| **Django** | Python | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Si prefieres Python |
| **Laravel** | PHP | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Si prefieres PHP |
| **Go (Fiber/Gin)** | Go | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | Máxima performance |

### 9.2 Backend as a Service (BaaS)

| Servicio | DB | Auth | Storage | Functions | Recomendación |
|----------|-----|------|---------|-----------|---------------|
| **Supabase** | PostgreSQL | ✅ | ✅ | ✅ | ✅ MVP |
| **Firebase** | NoSQL | ✅ | ✅ | ✅ | Alternativa |
| **Appwrite** | MariaDB | ✅ | ✅ | ✅ | Self-hosted |
| **PocketBase** | SQLite | ✅ | ✅ | ❌ | Ultra simple |
| **Nhost** | PostgreSQL | ✅ | ✅ | ✅ | + GraphQL |

### 9.3 ORMs

| ORM | Lenguaje | Type Safety | Migraciones | Performance | Recomendación |
|-----|----------|-------------|-------------|-------------|---------------|
| **Prisma** | TypeScript | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ✅ Recomendado |
| **Drizzle** | TypeScript | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Alternativa ligera |
| **TypeORM** | TypeScript | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | Más antiguo |
| **Sequelize** | JS/TS | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | Legacy |

---

## 10. 🗄️ Bases de Datos

### 10.1 Comparativa de Bases de Datos

| Base de Datos | Tipo | Escalabilidad | Costo | Casos de Uso |
|---------------|------|---------------|-------|--------------|
| **PostgreSQL** | Relacional | Alta | Medio | ✅ General, GestDeport |
| **MySQL** | Relacional | Alta | Bajo | Web tradicional |
| **MongoDB** | Documento | Muy alta | Medio | Datos flexibles |
| **Redis** | Key-Value | Muy alta | Bajo | Cache, sesiones |
| **SQLite** | Relacional | Baja | $0 | Prototipos, mobile |

### 10.2 PostgreSQL: Opciones de Hosting

| Proveedor | Tier Gratis | Plan Pro MXN/mes | Características |
|-----------|-------------|------------------|-----------------|
| **Supabase** | 500 MB | $440 (8GB) | + Auth, Storage, Realtime |
| **Railway** | $85 crédito | ~$85-350 | Simple, buen DX |
| **Neon** | 512 MB | $350 (10GB) | Serverless, branching |
| **PlanetScale** | 5 GB (MySQL) | $500 | Branching (MySQL) |
| **AWS RDS** | 12 meses | $1,000+ | Enterprise |
| **DigitalOcean** | N/A | $260+ | Managed |

### 10.3 Recomendación de Base de Datos por Fase

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🗄️ BASE DE DATOS POR FASE                                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  FASE 1 (MVP):                                                          │
│  └── Supabase PostgreSQL (500 MB gratis)                               │
│      ✓ Incluye Auth y Storage                                          │
│      ✓ Dashboard visual                                                │
│      ✓ Realtime incluido                                               │
│                                                                          │
│  FASE 2 (Crecimiento):                                                  │
│  └── Supabase Pro o Railway PostgreSQL                                 │
│      ✓ Mayor capacidad (8GB+)                                          │
│      ✓ Backups diarios                                                 │
│      ✓ + Upstash Redis para cache                                      │
│                                                                          │
│  FASE 3 (Escala):                                                       │
│  └── AWS RDS PostgreSQL Multi-AZ                                       │
│      ✓ Alta disponibilidad                                             │
│      ✓ Réplicas de lectura                                             │
│      ✓ + ElastiCache Redis cluster                                     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. 🔄 Comparativa de Frameworks

### 11.1 Stack Completo: Opción A (Recomendada)

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🥇 STACK RECOMENDADO: TYPESCRIPT FULL-STACK                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  📱 Mobile:    Expo (React Native) + NativeWind                        │
│  🌐 Web:       Next.js 14 + Tailwind + shadcn/ui                       │
│  ⚙️ Backend:   MVP → Supabase / Fase 2+ → NestJS                       │
│  🗄️ Database:  PostgreSQL (Supabase/Railway)                           │
│  📦 ORM:       Prisma (Fase 2+)                                        │
│  🔐 Auth:      Supabase Auth / Auth.js                                 │
│  💳 Pagos:     Stripe                                                  │
│  📧 Email:     Resend                                                  │
│  🔔 Push:      Firebase FCM                                            │
│                                                                          │
│  VENTAJAS:                                                              │
│  ✓ Un solo lenguaje (TypeScript) en todo el stack                     │
│  ✓ Tipos compartidos entre frontend y backend                          │
│  ✓ Comunidad enorme (React ecosystem)                                  │
│  ✓ Fácil encontrar desarrolladores                                     │
│  ✓ Muchos recursos de aprendizaje                                      │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 11.2 Stack Completo: Opción B (Flutter)

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🥈 STACK ALTERNATIVO: FLUTTER + DART                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  📱 Mobile:    Flutter + Material 3                                    │
│  🌐 Web:       Flutter Web (o Next.js separado)                        │
│  ⚙️ Backend:   Supabase / Firebase / Dart Shelf                        │
│  🗄️ Database:  PostgreSQL o Firestore                                  │
│  🔐 Auth:      Supabase Auth / Firebase Auth                           │
│                                                                          │
│  VENTAJAS:                                                              │
│  ✓ Mejor rendimiento nativo que React Native                           │
│  ✓ Un solo codebase para iOS, Android, Web, Desktop                   │
│  ✓ Widgets consistentes cross-platform                                 │
│  ✓ Hot reload muy rápido                                               │
│                                                                          │
│  DESVENTAJAS:                                                           │
│  ✓ Dart menos popular que TypeScript                                   │
│  ✓ Ecosistema de paquetes menor                                        │
│  ✓ Más difícil encontrar desarrolladores                               │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 11.3 Stack Completo: Opción C (Python)

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🥉 STACK ALTERNATIVO: PYTHON BACKEND                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  📱 Mobile:    React Native / Flutter                                  │
│  🌐 Web:       Next.js o Django Templates                              │
│  ⚙️ Backend:   Django REST Framework / FastAPI                         │
│  🗄️ Database:  PostgreSQL                                              │
│  📦 ORM:       Django ORM / SQLAlchemy                                 │
│                                                                          │
│  VENTAJAS:                                                              │
│  ✓ Django muy maduro y "baterías incluidas"                           │
│  ✓ FastAPI muy rápido y moderno                                        │
│  ✓ Excelente para ML/AI futuro                                         │
│  ✓ Gran comunidad Python                                               │
│                                                                          │
│  DESVENTAJAS:                                                           │
│  ✓ Dos lenguajes (Python backend + TS frontend)                       │
│  ✓ Tipos no compartidos automáticamente                                │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. 🛣️ Roadmap de Evolución

### 12.1 Diagrama de Evolución

```mermaid
flowchart TB
    subgraph MVP["🚀 FASE 1: MVP (0-6 meses)"]
        M1[Expo + Next.js]
        M2[Supabase BaaS]
        M3[Vercel Free]
        M1 --> M2 --> M3
    end

    subgraph GROWTH["📈 FASE 2: Crecimiento (6-18 meses)"]
        G1[React Native CLI]
        G2[NestJS + Prisma]
        G3[Railway + Redis]
        G1 --> G2 --> G3
    end

    subgraph SCALE["⚡ FASE 3: Escala (18+ meses)"]
        S1[Native optimizations]
        S2[Microservicios]
        S3[AWS/GCP]
        S1 --> S2 --> S3
    end

    MVP -->|"✓ Product-Market Fit\n✓ >1,000 usuarios\n✓ Ingresos"| GROWTH
    GROWTH -->|"✓ >10,000 usuarios\n✓ Alta disponibilidad\n✓ Equipo grande"| SCALE
```

### 12.2 Checklist de Migración MVP → Fase 2

```markdown
## Pre-requisitos para migrar a Fase 2

### Indicadores de negocio
☐ Product-market fit validado
☐ >500 usuarios activos mensuales
☐ Ingresos o financiamiento asegurado
☐ Feedback positivo de usuarios

### Indicadores técnicos
☐ Base de datos >300 MB (60% del límite)
☐ Necesidad de lógica compleja no cubierta por Supabase
☐ Requerimientos de personalización
☐ Más de 200 conexiones realtime simultáneas

### Acciones de migración
☐ Exportar esquema de Supabase
☐ Configurar NestJS con Prisma
☐ Migrar autenticación (o mantener Supabase Auth)
☐ Configurar Railway o similar
☐ Migrar datos de producción
☐ Testing exhaustivo
☐ Rollout gradual
```

### 12.3 Checklist de Migración Fase 2 → Fase 3

```markdown
## Pre-requisitos para migrar a Fase 3

### Indicadores de negocio
☐ >5,000 usuarios activos
☐ Ingresos >$50,000 MXN/mes
☐ Requisitos de SLA (99.9%+)
☐ Múltiples equipos de desarrollo

### Indicadores técnicos
☐ Picos de tráfico problemáticos
☐ Necesidad de auto-scaling
☐ Requisitos de compliance
☐ Procesamiento async necesario

### Acciones de migración
☐ Diseñar arquitectura multi-AZ
☐ Containerizar servicios (Docker)
☐ Configurar Terraform/Pulumi para IaC
☐ Implementar CI/CD robusto
☐ Configurar monitoreo completo
☐ Documentar runbooks
☐ Plan de disaster recovery
```

---

## 13. 💰 Resumen de Costos por Fase

### 13.1 Tabla Comparativa

| Concepto | Fase 1 (MVP) | Fase 2 | Fase 3 |
|----------|-------------|--------|--------|
| **Hosting Web** | $0 | $350 | $1,750+ |
| **Hosting API** | $0 (Supabase) | $350 | $2,625+ |
| **Base de Datos** | $0 | $350-440 | $1,750+ |
| **Cache (Redis)** | $0 | $85-175 | $875+ |
| **Storage** | $0 | $85 | $175+ |
| **Email** | $0 | $175 | $175 |
| **Push** | $0 | $0 | $0 |
| **CDN** | $0 | $350 | $525+ |
| **Monitoreo** | $0 | $260 | $875+ |
| **Dominio** | $17 | $17 | $17 |
| **TOTAL MXN/mes** | **$17-50** | **$1,500-2,500** | **$8,000-15,000** |

### 13.2 Costos Únicos por Fase

| Concepto | Fase 1 | Fase 2 | Fase 3 |
|----------|--------|--------|--------|
| Google Play | $440 | - | - |
| Apple Developer | - | $1,730/año | $1,730/año |
| Dominio (anual) | $210 | $210 | $210 |
| EAS Build | - | $500+/mes | - |
| **TOTAL INICIAL** | **~$650** | **~$2,440** | **~$1,940** |

### 13.3 ROI Esperado

```
┌─────────────────────────────────────────────────────────────────────────┐
│  💹 MODELO DE ROI                                                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  INGRESOS POTENCIALES:                                                  │
│  ├── Inscripción por equipo: $300-500 MXN                              │
│  ├── Comisión por torneo: 5-10% del total                              │
│  ├── Suscripción organizador: $500-2,000 MXN/mes                       │
│  └── Arbitraje (comisión): 5% del pago                                 │
│                                                                          │
│  BREAK-EVEN ESTIMADO:                                                   │
│  ├── Fase 1: ~0 equipos (gratis)                                       │
│  ├── Fase 2: ~5-10 torneos/mes con 10 equipos c/u                      │
│  └── Fase 3: ~20-30 torneos/mes con 15+ equipos c/u                    │
│                                                                          │
│  EJEMPLO FASE 2:                                                        │
│  10 torneos × 10 equipos × $400 = $40,000 MXN/mes ingresos            │
│  - Costos $2,000 MXN/mes                                               │
│  = $38,000 MXN/mes utilidad bruta                                      │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 14. ✅ Recomendación Final

### 14.1 Stack Recomendado para GestDeport

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏆 STACK FINAL RECOMENDADO                                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  LENGUAJE PRINCIPAL: TypeScript (todo el stack)                        │
│                                                                          │
│  📱 MOBILE                                                              │
│  ├── Framework: Expo (React Native)                                    │
│  ├── UI: NativeWind (Tailwind)                                         │
│  ├── State: Zustand + TanStack Query                                   │
│  └── Build: EAS Build                                                  │
│                                                                          │
│  🌐 WEB                                                                 │
│  ├── Framework: Next.js 14 (App Router)                                │
│  ├── UI: Tailwind CSS + shadcn/ui                                      │
│  ├── State: Zustand + TanStack Query                                   │
│  └── Deploy: Vercel                                                    │
│                                                                          │
│  ⚙️ BACKEND                                                             │
│  ├── MVP: Supabase (BaaS completo)                                     │
│  ├── Fase 2+: NestJS + Prisma                                          │
│  └── Deploy: Railway → AWS                                             │
│                                                                          │
│  🗄️ DATOS                                                               │
│  ├── DB: PostgreSQL                                                    │
│  ├── Cache: Redis (Upstash → ElastiCache)                              │
│  └── Storage: Supabase → Cloudflare R2 → S3                            │
│                                                                          │
│  🔌 SERVICIOS                                                           │
│  ├── Auth: Supabase Auth                                               │
│  ├── Pagos: Stripe                                                     │
│  ├── Email: Resend                                                     │
│  ├── Push: Firebase FCM                                                │
│  └── Maps: Google Maps                                                 │
│                                                                          │
│  📊 MONITOREO                                                           │
│  ├── Errors: Sentry                                                    │
│  ├── Analytics: Plausible + Firebase                                   │
│  └── Uptime: Better Uptime                                             │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 14.2 Próximos Pasos Inmediatos

```markdown
## Para comenzar HOY (Fase MVP):

1. ☐ Crear cuenta en Supabase (gratis)
2. ☐ Crear proyecto Next.js con shadcn/ui
3. ☐ Crear proyecto Expo
4. ☐ Definir schema de base de datos en Supabase
5. ☐ Implementar autenticación
6. ☐ Implementar CRUD de jugadores y equipos
7. ☐ Deploy en Vercel
8. ☐ Testing con usuarios reales
9. ☐ Iterar basado en feedback

## Tiempo estimado para MVP funcional: 4-8 semanas
```

---

## Referencias

- [Supabase Documentation](https://supabase.com/docs)
- [Next.js Documentation](https://nextjs.org/docs)
- [Expo Documentation](https://docs.expo.dev)
- [NestJS Documentation](https://docs.nestjs.com)
- [Prisma Documentation](https://www.prisma.io/docs)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [shadcn/ui](https://ui.shadcn.com)

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | ET-006-stack-tecnologico.md |
| **Versión** | v1.0.0 |
| **Última revisión** | 26/02/2026 |
