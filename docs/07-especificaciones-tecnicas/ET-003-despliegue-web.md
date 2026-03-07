# ET-003: Despliegue del Portal Web

---

## Índice del Documento

- [1. 📋 Información General](#1--información-general)
- [2. 🌐 Opciones de Hosting](#2--opciones-de-hosting)
- [3. 🔗 Registro de Dominio](#3--registro-de-dominio)
- [4. 🔐 Certificados SSL/TLS](#4--certificados-ssltls)
- [5. ☁️ Despliegue en Vercel](#5--despliegue-en-vercel)
- [6. 🐳 Despliegue con Docker](#6--despliegue-con-docker)
- [7. ⚙️ Configuración de CI/CD](#7--configuración-de-cicd)
- [8. 🌍 CDN y Optimización](#8--cdn-y-optimización)
- [9. 📧 Configuración de Email](#9--configuración-de-email)
- [10. 📊 Monitoreo y Analytics](#10--monitoreo-y-analytics)
- [11. 🔄 Ambientes de Desarrollo](#11--ambientes-de-desarrollo)
- [12. 💰 Costos y Comparativa](#12--costos-y-comparativa)
- [13. 📋 Checklist de Lanzamiento](#13--checklist-de-lanzamiento)

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **Documento** | ET-003 |
| **Nombre** | Guía de Despliegue Web |
| **Versión** | v1.0.0 |
| **Fecha** | 26/02/2026 |
| **Stack** | Next.js 14 + Node.js |

### 1.1 Componentes a Desplegar

| Componente | Tecnología | Tipo de Deploy |
|------------|------------|----------------|
| **Portal Web** | Next.js 14 | Static + SSR |
| **API Backend** | NestJS | Container/Serverless |
| **Base de Datos** | PostgreSQL | Managed Service |
| **Cache** | Redis | Managed Service |
| **Storage** | S3/Spaces | Cloud Storage |

---

## 2. 🌐 Opciones de Hosting

### 2.1 Comparativa de Plataformas

| Plataforma | Tipo | Pros | Contras | Costo Inicial |
|------------|------|------|---------|---------------|
| **Vercel** | PaaS | Fácil, optimizado Next.js | Costos escalan | Gratis → $20/mes |
| **Netlify** | PaaS | Fácil, buen CI/CD | Menos flexible | Gratis → $19/mes |
| **Railway** | PaaS | Simple, PostgreSQL incluido | Nuevo | $5/mes |
| **Render** | PaaS | Buen balance | Cold starts | $7/mes |
| **DigitalOcean** | IaaS/PaaS | Control total, económico | Más configuración | $5/mes |
| **AWS** | IaaS | Más completo, escalable | Complejo | Variable |
| **Azure** | IaaS | Integración Microsoft | Complejo | Variable |
| **GCP** | IaaS | BigQuery, ML | Complejo | Variable |

### 2.2 Recomendación por Fase

```mermaid
flowchart LR
    subgraph MVP["🚀 MVP"]
        V1[Vercel + Railway]
    end
    
    subgraph GROWTH["📈 Crecimiento"]
        V2[DigitalOcean App Platform]
    end
    
    subgraph SCALE["⚡ Escala"]
        V3[AWS / GCP]
    end
    
    MVP --> GROWTH --> SCALE
```

---

## 3. 🔗 Registro de Dominio

### 3.1 Registradores Recomendados

| Registrador | Precio .com (MXN/año) | Pros | Contras |
|-------------|----------------------|------|---------|
| **Cloudflare** | ~$160 | Sin markup, incluye DNS | Menos extensiones |
| **Namecheap** | ~$160-230 | WhoisGuard gratis | - |
| **Google Domains** | ~$210 | Integración GCP | Menos extensiones |
| **GoDaddy** | ~$210-350 | Popular | Upselling agresivo |

### 3.2 Proceso de Registro

```mermaid
flowchart TD
    A[Elegir nombre de dominio] --> B{¿Disponible?}
    B -->|No| C[Buscar alternativas]
    C --> A
    B -->|Sí| D[Seleccionar registrador]
    D --> E[Crear cuenta]
    E --> F[Completar compra]
    F --> G[Verificar email]
    G --> H[Configurar DNS]
    H --> I[Dominio activo]
```

### 3.3 Dominios Sugeridos

```
OPCIONES PRINCIPALES:
☐ gestdeport.com          (Nombre principal)
☐ gestdeport.mx           (México específico)
☐ gestdeport.app          (Enfoque en app)

PROTECCIÓN DE MARCA:
☐ gestdeport.net
☐ gestdeport.org
☐ gestiondeportiva.com
```

### 3.4 Configuración DNS Básica

```
# Ejemplo de registros DNS para Vercel

TYPE    NAME              VALUE                    TTL
─────────────────────────────────────────────────────────
A       @                 76.76.21.21              300
CNAME   www               cname.vercel-dns.com    300
CNAME   api               api-prod.railway.app    300
MX      @                 mx.sendgrid.net         300
TXT     @                 v=spf1 include:sendgrid.net ~all  300
```

---

## 4. 🔐 Certificados SSL/TLS

### 4.1 Opciones de SSL

| Opción | Costo | Validación | Recomendación |
|--------|-------|------------|---------------|
| **Let's Encrypt** | Gratis | DV (dominio) | ✅ Producción |
| **Cloudflare** | Gratis | DV | ✅ Con CDN |
| **Vercel** | Incluido | DV | ✅ Si usas Vercel |
| **DigiCert/Comodo** | $100+/año | OV/EV | Empresas grandes |

### 4.2 SSL Automático (Recomendado)

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🔒 SSL AUTOMÁTICO                                                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Las siguientes plataformas proveen SSL automático y gratuito:         │
│                                                                          │
│  ✓ Vercel       → Certificado automático al agregar dominio           │
│  ✓ Netlify      → Certificado automático al agregar dominio           │
│  ✓ Cloudflare   → Certificado en el edge + origin                     │
│  ✓ Railway      → Certificado automático                               │
│  ✓ Render       → Certificado automático                               │
│                                                                          │
│  ⚠️ NO necesitas comprar certificados SSL pagados para este proyecto  │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. ☁️ Despliegue en Vercel

### 5.1 Requisitos

| Requisito | Detalle |
|-----------|---------|
| Cuenta GitHub/GitLab | Repositorio del código |
| Cuenta Vercel | vercel.com (gratis) |
| Node.js 20+ | Para build local |
| Next.js app | Configuración correcta |

### 5.2 Configuración de Vercel

#### vercel.json

```json
{
  "version": 2,
  "framework": "nextjs",
  "buildCommand": "npm run build",
  "installCommand": "npm ci",
  "outputDirectory": ".next",
  "regions": ["iad1"],
  "env": {
    "DATABASE_URL": "@database-url",
    "NEXTAUTH_SECRET": "@nextauth-secret",
    "NEXTAUTH_URL": "https://gestdeport.com"
  },
  "headers": [
    {
      "source": "/api/(.*)",
      "headers": [
        { "key": "Access-Control-Allow-Origin", "value": "*" },
        { "key": "Access-Control-Allow-Methods", "value": "GET,POST,PUT,DELETE,OPTIONS" }
      ]
    }
  ],
  "rewrites": [
    {
      "source": "/api/v1/:path*",
      "destination": "https://api.gestdeport.com/:path*"
    }
  ]
}
```

### 5.3 Proceso de Despliegue

```bash
# 1. Instalar Vercel CLI
npm i -g vercel

# 2. Login
vercel login

# 3. Vincular proyecto
vercel link

# 4. Configurar variables de entorno
vercel env add DATABASE_URL production
vercel env add NEXTAUTH_SECRET production
vercel env add NEXTAUTH_URL production

# 5. Desplegar a producción
vercel --prod

# Output esperado:
# ✓ Production: https://gestdeport.com [1m 23s]
```

### 5.4 Configurar Dominio Personalizado

```mermaid
flowchart TD
    A[Vercel Dashboard] --> B[Project Settings]
    B --> C[Domains]
    C --> D[Add Domain: gestdeport.com]
    D --> E[Vercel muestra registros DNS]
    E --> F[Configurar en registrador]
    F --> G[Verificación automática]
    G --> H[SSL automático]
    H --> I[✓ Dominio activo]
```

### 5.5 Variables de Entorno en Vercel

| Variable | Ambiente | Descripción |
|----------|----------|-------------|
| `DATABASE_URL` | Production | URL de PostgreSQL |
| `REDIS_URL` | Production | URL de Redis |
| `NEXTAUTH_SECRET` | All | Secret para auth |
| `NEXTAUTH_URL` | Production | URL base |
| `STRIPE_SECRET_KEY` | Production | API key de Stripe |
| `STRIPE_WEBHOOK_SECRET` | Production | Webhook secret |
| `SENDGRID_API_KEY` | Production | API de emails |
| `S3_ACCESS_KEY` | Production | Storage key |
| `S3_SECRET_KEY` | Production | Storage secret |

---

## 6. 🐳 Despliegue con Docker

### 6.1 Dockerfile para Next.js

```dockerfile
# Dockerfile
FROM node:20-alpine AS base

# Dependencias
FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

# Builder
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

ENV NEXT_TELEMETRY_DISABLED 1

RUN npm run build

# Runner
FROM base AS runner
WORKDIR /app

ENV NODE_ENV production
ENV NEXT_TELEMETRY_DISABLED 1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000
ENV HOSTNAME "0.0.0.0"

CMD ["node", "server.js"]
```

### 6.2 Dockerfile para NestJS (API)

```dockerfile
# Dockerfile.api
FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Production
FROM node:20-alpine AS production

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY --from=builder /app/dist ./dist

ENV NODE_ENV production
ENV PORT 4000

EXPOSE 4000

CMD ["node", "dist/main"]
```

### 6.3 Docker Compose (Desarrollo)

```yaml
# docker-compose.yml
version: '3.8'

services:
  web:
    build:
      context: ./gestdeport-web
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/gestdeport
      - REDIS_URL=redis://redis:6379
    depends_on:
      - api
      - db
      - redis

  api:
    build:
      context: ./gestdeport-api
      dockerfile: Dockerfile
    ports:
      - "4000:4000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/gestdeport
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis

  db:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: gestdeport
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

### 6.4 Despliegue en DigitalOcean App Platform

```yaml
# .do/app.yaml
name: gestdeport
region: nyc
services:
  - name: web
    source:
      repo: your-username/gestdeport-web
      branch: main
      deploy_on_push: true
    build_command: npm run build
    run_command: npm start
    environment_slug: node-js
    instance_size_slug: basic-xxs
    instance_count: 1
    http_port: 3000
    envs:
      - key: DATABASE_URL
        scope: RUN_TIME
        value: ${db.DATABASE_URL}

  - name: api
    source:
      repo: your-username/gestdeport-api
      branch: main
      deploy_on_push: true
    dockerfile_path: Dockerfile
    instance_size_slug: basic-xs
    instance_count: 1
    http_port: 4000
    envs:
      - key: DATABASE_URL
        scope: RUN_TIME
        value: ${db.DATABASE_URL}

databases:
  - name: db
    engine: PG
    version: "15"
    size: db-s-1vcpu-1gb
    num_nodes: 1
```

---

## 7. ⚙️ Configuración de CI/CD

### 7.1 GitHub Actions para Next.js + Vercel

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
  VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run linter
        run: npm run lint
      
      - name: Run tests
        run: npm run test

  deploy-preview:
    needs: test
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Install Vercel CLI
        run: npm install -g vercel@latest
      
      - name: Pull Vercel Environment
        run: vercel pull --yes --environment=preview --token=${{ secrets.VERCEL_TOKEN }}
      
      - name: Build Project
        run: vercel build --token=${{ secrets.VERCEL_TOKEN }}
      
      - name: Deploy Preview
        run: vercel deploy --prebuilt --token=${{ secrets.VERCEL_TOKEN }}

  deploy-production:
    needs: test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Install Vercel CLI
        run: npm install -g vercel@latest
      
      - name: Pull Vercel Environment
        run: vercel pull --yes --environment=production --token=${{ secrets.VERCEL_TOKEN }}
      
      - name: Build Project
        run: vercel build --prod --token=${{ secrets.VERCEL_TOKEN }}
      
      - name: Deploy Production
        run: vercel deploy --prebuilt --prod --token=${{ secrets.VERCEL_TOKEN }}
```

### 7.2 GitHub Actions para API (Railway)

```yaml
# .github/workflows/deploy-api.yml
name: Deploy API

on:
  push:
    branches: [main]
    paths:
      - 'gestdeport-api/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Install Railway CLI
        run: npm install -g @railway/cli
      
      - name: Deploy to Railway
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}
        run: railway up --service api
```

---

## 8. 🌍 CDN y Optimización

### 8.1 Configuración de Cloudflare

```mermaid
flowchart LR
    subgraph USERS["👥 Usuarios"]
        U1[México]
        U2[USA]
        U3[Latam]
    end
    
    subgraph CF["☁️ Cloudflare"]
        E1[Edge MX]
        E2[Edge US]
        E3[Edge BR]
        CACHE[Cache]
        WAF[WAF/DDoS]
    end
    
    subgraph ORIGIN["🖥️ Origin"]
        WEB[Web Server]
        API[API Server]
    end
    
    U1 --> E1
    U2 --> E2
    U3 --> E3
    E1 & E2 & E3 --> CACHE --> WAF --> WEB & API
```

### 8.2 Reglas de Cache Recomendadas

```
# Page Rules en Cloudflare

# 1. API - No cache
gestdeport.com/api/*
  Cache Level: Bypass
  
# 2. Assets estáticos - Cache agresivo
gestdeport.com/_next/static/*
  Cache Level: Cache Everything
  Edge Cache TTL: 1 month
  Browser Cache TTL: 1 year

# 3. Imágenes - Cache moderado
gestdeport.com/images/*
  Cache Level: Cache Everything
  Edge Cache TTL: 1 week
  Polish: Lossy
  Mirage: On
```

### 8.3 Optimización de Imágenes

```typescript
// next.config.js
module.exports = {
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'storage.gestdeport.com',
      },
    ],
    formats: ['image/avif', 'image/webp'],
    deviceSizes: [640, 750, 828, 1080, 1200, 1920],
    imageSizes: [16, 32, 48, 64, 96, 128, 256],
  },
}
```

---

## 9. 📧 Configuración de Email

### 9.1 Opciones de Servicio de Email

| Servicio | Gratis | Precio/mes | Recomendación |
|----------|--------|------------|---------------|
| **SendGrid** | 100/día | $19.95/40k | ✅ Recomendado |
| **Mailgun** | 5k/mes 3 meses | $35/50k | Buena opción |
| **Postmark** | 100/mes | $15/10k | Alta deliverability |
| **Amazon SES** | 62k si desde EC2 | $0.10/1k | Más técnico |
| **Resend** | 3k/mes | $20/50k | Nuevo, moderno |

### 9.2 Configuración DNS para Email

```
# Registros DNS para SendGrid

TYPE    NAME                      VALUE
───────────────────────────────────────────────────────────────────
TXT     @                         v=spf1 include:sendgrid.net ~all
CNAME   em1234.gestdeport.com     u1234567.wl123.sendgrid.net
CNAME   s1._domainkey             s1.domainkey.u1234567.wl123.sendgrid.net
CNAME   s2._domainkey             s2.domainkey.u1234567.wl123.sendgrid.net
TXT     _dmarc                    v=DMARC1; p=none; rua=mailto:dmarc@gestdeport.com
```

### 9.3 Integración con NestJS

```typescript
// src/modules/email/email.service.ts
import { Injectable } from '@nestjs/common';
import * as sgMail from '@sendgrid/mail';

@Injectable()
export class EmailService {
  constructor() {
    sgMail.setApiKey(process.env.SENDGRID_API_KEY);
  }

  async sendVerificationEmail(to: string, token: string): Promise<void> {
    const msg = {
      to,
      from: 'noreply@gestdeport.com',
      templateId: 'd-xxxxxxxxxxxxx',
      dynamicTemplateData: {
        verification_url: `https://gestdeport.com/verificar?token=${token}`,
      },
    };
    await sgMail.send(msg);
  }

  async sendMatchReminder(to: string, match: any): Promise<void> {
    const msg = {
      to,
      from: 'torneos@gestdeport.com',
      templateId: 'd-yyyyyyyyyyyy',
      dynamicTemplateData: {
        match_date: match.fecha,
        match_time: match.hora,
        team_local: match.equipoLocal.nombre,
        team_visitor: match.equipoVisitante.nombre,
        location: match.campo.nombre,
      },
    };
    await sgMail.send(msg);
  }
}
```

---

## 10. 📊 Monitoreo y Analytics

### 10.1 Stack de Monitoreo Recomendado

| Herramienta | Propósito | Costo |
|-------------|-----------|-------|
| **Sentry** | Errores y performance | Gratis → $26/mes |
| **Vercel Analytics** | Web vitals | $10/mes |
| **Plausible** | Analytics web (privacy-friendly) | $9/mes |
| **Better Uptime** | Monitoreo uptime | Gratis → $20/mes |
| **Grafana Cloud** | Métricas servidor | Gratis tier |

### 10.2 Configuración de Sentry

```typescript
// sentry.client.config.ts
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1,
  replaysSessionSampleRate: 0.1,
  replaysOnErrorSampleRate: 1.0,
  integrations: [
    new Sentry.Replay({
      maskAllText: true,
      blockAllMedia: true,
    }),
  ],
});
```

```typescript
// sentry.server.config.ts
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1,
});
```

### 10.3 Health Check Endpoint

```typescript
// src/modules/health/health.controller.ts
import { Controller, Get } from '@nestjs/common';
import { HealthCheck, HealthCheckService, HttpHealthIndicator, TypeOrmHealthIndicator } from '@nestjs/terminus';

@Controller('health')
export class HealthController {
  constructor(
    private health: HealthCheckService,
    private http: HttpHealthIndicator,
    private db: TypeOrmHealthIndicator,
  ) {}

  @Get()
  @HealthCheck()
  check() {
    return this.health.check([
      () => this.db.pingCheck('database'),
      () => this.http.pingCheck('redis', 'redis://localhost:6379'),
    ]);
  }
}
```

---

## 11. 🔄 Ambientes de Desarrollo

### 11.1 Estructura de Ambientes

```mermaid
flowchart LR
    subgraph DEV["🔧 Development"]
        D1[localhost:3000]
        D2[localhost:4000]
        D3[PostgreSQL local]
    end
    
    subgraph STG["🧪 Staging"]
        S1[staging.gestdeport.com]
        S2[api-staging.gestdeport.com]
        S3[DB Staging]
    end
    
    subgraph PRD["🚀 Production"]
        P1[gestdeport.com]
        P2[api.gestdeport.com]
        P3[DB Production]
    end
    
    DEV -->|PR Merge| STG -->|Release| PRD
```

### 11.2 Variables por Ambiente

```bash
# .env.development
DATABASE_URL=postgresql://dev:dev@localhost:5432/gestdeport_dev
NEXT_PUBLIC_API_URL=http://localhost:4000
NEXT_PUBLIC_APP_URL=http://localhost:3000

# .env.staging
DATABASE_URL=postgresql://user:pass@staging-db.example.com:5432/gestdeport
NEXT_PUBLIC_API_URL=https://api-staging.gestdeport.com
NEXT_PUBLIC_APP_URL=https://staging.gestdeport.com

# .env.production
DATABASE_URL=postgresql://user:pass@prod-db.example.com:5432/gestdeport
NEXT_PUBLIC_API_URL=https://api.gestdeport.com
NEXT_PUBLIC_APP_URL=https://gestdeport.com
```

---

## 12. 💰 Costos y Comparativa

> **Nota:** Costos en MXN. Tipo de cambio referencia: 1 USD ≈ $17.50 MXN

### 12.1 Opción Económica (Inicio/MVP)

| Servicio | Proveedor | Costo/mes MXN |
|----------|-----------|---------------|
| Web hosting | Vercel (Free) | $0 |
| API hosting | Railway (Starter) | $85 |
| Database | Railway PostgreSQL | $85 |
| Redis | Upstash (Free) | $0 |
| Storage | Cloudflare R2 (Free tier) | $0 |
| Email | SendGrid (Free) | $0 |
| Domain | Cloudflare | $17 |
| **TOTAL** | | **~$190/mes** |

### 12.2 Opción Recomendada (Producción)

| Servicio | Proveedor | Costo/mes MXN |
|----------|-----------|---------------|
| Web hosting | Vercel Pro | $350 |
| API hosting | Railway Pro | $350 |
| Database | Railway PostgreSQL | $260 |
| Redis | Upstash Pro | $175 |
| Storage | Cloudflare R2 | $85 |
| Email | SendGrid Essentials | $350 |
| CDN | Cloudflare Pro | $350 |
| Monitoring | Sentry + BetterUptime | $260 |
| Domain | Cloudflare | $17 |
| **TOTAL** | | **~$2,200/mes** |

### 12.3 Opción Enterprise

| Servicio | Proveedor | Costo/mes MXN |
|----------|-----------|---------------|
| Web + API | AWS ECS Fargate | $2,625 |
| Database | AWS RDS | $1,750 |
| Redis | AWS ElastiCache | $875 |
| Storage | AWS S3 | $350 |
| CDN | CloudFront | $525 |
| Email | AWS SES | $175 |
| Monitoring | DataDog | $1,750 |
| WAF | AWS WAF | $875 |
| **TOTAL** | | **~$8,925/mes** |

---

## 13. 📋 Checklist de Lanzamiento

### 13.1 Pre-Lanzamiento

```
INFRAESTRUCTURA
☐ Dominio registrado y configurado
☐ SSL/TLS activo (HTTPS)
☐ CDN configurado
☐ Base de datos en producción
☐ Redis en producción
☐ Storage configurado
☐ Backups automáticos activados

SEGURIDAD
☐ Variables de entorno seguras
☐ Headers de seguridad configurados
☐ Rate limiting activo
☐ CORS configurado correctamente
☐ Input validation en todos los endpoints
☐ Autenticación funcionando
☐ Logs de seguridad activos

PERFORMANCE
☐ Lighthouse score > 90
☐ Core Web Vitals dentro de rangos
☐ Imágenes optimizadas
☐ JavaScript/CSS minificado
☐ Caching configurado

FUNCIONALIDAD
☐ Todas las features testeadas
☐ Flujo de registro funcional
☐ Flujo de pago funcional (si aplica)
☐ Emails transaccionales funcionando
☐ Notificaciones funcionando
```

### 13.2 Post-Lanzamiento

```
MONITOREO
☐ Sentry configurado y recibiendo eventos
☐ Analytics configurado
☐ Uptime monitoring activo
☐ Alertas configuradas
☐ Dashboards creados

DOCUMENTACIÓN
☐ README actualizado
☐ Runbook de operaciones
☐ Procedimiento de rollback documentado
☐ Contactos de emergencia definidos

LEGAL
☐ Política de privacidad publicada
☐ Términos de servicio publicados
☐ Aviso de cookies (si aplica)
☐ GDPR/LGPD compliance
```

---

## Resumen de Pasos

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🌐 PASOS PARA DESPLEGAR PORTAL WEB                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  1. DOMINIO                                                             │
│     ☐ Registrar dominio (Cloudflare: $9/año)                           │
│     ☐ Configurar DNS                                                   │
│     ☐ SSL automático (Let's Encrypt/Cloudflare)                        │
│                                                                          │
│  2. HOSTING WEB (Next.js)                                               │
│     ☐ Crear cuenta en Vercel                                           │
│     ☐ Conectar repositorio GitHub                                      │
│     ☐ Configurar variables de entorno                                  │
│     ☐ Agregar dominio personalizado                                    │
│     ☐ Deploy automático en cada push                                   │
│                                                                          │
│  3. HOSTING API (NestJS)                                                │
│     ☐ Crear cuenta en Railway                                          │
│     ☐ Conectar repositorio                                             │
│     ☐ Provisionar PostgreSQL + Redis                                   │
│     ☐ Configurar variables de entorno                                  │
│     ☐ Configurar dominio api.gestdeport.com                            │
│                                                                          │
│  4. SERVICIOS ADICIONALES                                               │
│     ☐ Configurar servicio de email (SendGrid)                          │
│     ☐ Configurar storage (S3/R2)                                       │
│     ☐ Configurar CDN (Cloudflare)                                      │
│                                                                          │
│  5. MONITOREO                                                           │
│     ☐ Configurar Sentry (errores)                                      │
│     ☐ Configurar uptime monitoring                                     │
│     ☐ Configurar analytics                                             │
│                                                                          │
│  6. CI/CD                                                               │
│     ☐ Configurar GitHub Actions                                        │
│     ☐ Tests automáticos en PR                                          │
│     ☐ Deploy automático a staging/production                           │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referencias

- [Vercel Documentation](https://vercel.com/docs)
- [Railway Documentation](https://docs.railway.app)
- [Cloudflare DNS](https://developers.cloudflare.com/dns/)
- [SendGrid Documentation](https://docs.sendgrid.com)

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | ET-003-despliegue-web.md |
| **Versión** | v1.0.0 |
| **Última revisión** | 26/02/2026 |
