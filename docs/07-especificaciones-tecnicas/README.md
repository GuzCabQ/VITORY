# 07 - Especificaciones Técnicas

---

## Descripción

Esta carpeta contiene la documentación técnica completa para el desarrollo, despliegue y mantenimiento de la plataforma GestDeport, incluyendo la aplicación móvil (Android/iOS) y el portal web.

---

## Catálogo de Documentos

| ID | Documento | Descripción | Estado |
|----|-----------|-------------|--------|
| ET-001 | [Arquitectura General](./ET-001-arquitectura-general.md) | Stack tecnológico, arquitectura del sistema, diagrama de componentes | ✅ Completo |
| ET-002 | [Publicación Android](./ET-002-publicacion-android.md) | Guía completa para publicar en Google Play Store | ✅ Completo |
| ET-003 | [Despliegue Web](./ET-003-despliegue-web.md) | Hosting, dominio, CI/CD, CDN para el portal web | ✅ Completo |
| ET-004 | [Publicación iOS](./ET-004-publicacion-ios.md) | Guía completa para publicar en Apple App Store | ✅ Completo |
| ET-005 | [Consideraciones Legales](./ET-005-consideraciones-legales.md) | LFPDPPP, GDPR, políticas de privacidad, términos | ✅ Completo |
| ET-006 | [Stack Tecnológico](./ET-006-stack-tecnologico.md) | **Tecnologías por fase, comparativas, roadmap de escalabilidad** | ✅ Completo |

---

## Resumen de Plataformas

### 📱 Aplicación Móvil

| Plataforma | Framework | Estado |
|------------|-----------|--------|
| **Android** | React Native / Flutter | Planificado |
| **iOS** | React Native / Flutter | Fase 2 |

**Requisitos clave:**
- Android 8.0+ (API 26)
- iOS 15.0+
- Cuenta Google Play (~$440 MXN único)
- Cuenta Apple Developer (~$1,730 MXN/año)

### 🌐 Portal Web

| Tecnología | Framework | Estado |
|------------|-----------|--------|
| **Frontend** | Next.js 14 | Planificado |
| **Backend** | NestJS | Planificado |
| **Base de Datos** | PostgreSQL | Planificado |

**Opciones de hosting recomendadas:**
- MVP: Vercel + Railway (~$190-350 MXN/mes)
- Producción: DigitalOcean (~$1,400-2,100 MXN/mes)
- Enterprise: AWS (~$5,250-8,750 MXN/mes)

---

## Stack Tecnológico Recomendado

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        STACK TECNOLÓGICO                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  FRONTEND                                                               │
│  ├── 📱 App Móvil: React Native 0.73+ / Flutter 3.x                    │
│  └── 🌐 Web: Next.js 14 + React 18 + Tailwind CSS                      │
│                                                                          │
│  BACKEND                                                                │
│  ├── ⚙️ API: NestJS 10 + TypeScript                                    │
│  ├── 🗄️ DB: PostgreSQL 15                                              │
│  └── 📦 Cache: Redis 7                                                 │
│                                                                          │
│  INFRAESTRUCTURA                                                        │
│  ├── ☁️ Hosting: Vercel / Railway / DigitalOcean                       │
│  ├── 🌐 CDN: Cloudflare                                                │
│  └── 📧 Email: SendGrid                                                │
│                                                                          │
│  SERVICIOS EXTERNOS                                                     │
│  ├── 💳 Pagos: Stripe                                                  │
│  ├── 🔔 Push: Firebase Cloud Messaging                                 │
│  └── 🗺️ Mapas: Google Maps                                             │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Costos Estimados (MXN)

> **Nota:** Tipo de cambio referencia: 1 USD ≈ $17.50 MXN

### Costos Únicos

| Concepto | Costo MXN |
|----------|-----------|
| Cuenta Google Play | ~$440 (único) |
| Cuenta Apple Developer | ~$1,730/año |
| Dominio .com | ~$210-260/año |
| Registro de marca (IMPI) | ~$3,500 |

### Costos Mensuales (MXN)

| Escenario | Hosting | DB | Extras | Total |
|-----------|---------|----|---------| ------|
| **MVP** | $0-85 | $85-260 | $0-175 | ~$190-525 |
| **Producción** | $350-875 | $260-525 | $525-875 | ~$1,400-2,275 |
| **Escala** | $1,750-3,500 | $875-1,750 | $1,750-2,625 | ~$5,250-7,875 |

---

## Proceso de Publicación

### Google Play Store (Android)

```mermaid
flowchart LR
    A[1. Cuenta ~$440 MXN] --> B[2. Build AAB]
    B --> C[3. Configurar Play Console]
    C --> D[4. Subir + Review]
    D --> E[5. Publicar]
    
    style A fill:#4CAF50
    style E fill:#4CAF50
```

**Tiempo total:** 1-2 semanas

### Apple App Store (iOS)

```mermaid
flowchart LR
    A[1. Cuenta ~$1,730 MXN/año] --> B[2. Certificados]
    B --> C[3. Build + TestFlight]
    C --> D[4. App Store Connect]
    D --> E[5. Review + Publicar]
    
    style A fill:#007AFF
    style E fill:#007AFF
```

**Tiempo total:** 2-4 semanas (requiere Mac)

### Portal Web

```mermaid
flowchart LR
    A[1. Dominio] --> B[2. Hosting]
    B --> C[3. CI/CD]
    C --> D[4. SSL]
    D --> E[5. Live]
    
    style A fill:#000
    style E fill:#000
```

**Tiempo total:** 1-3 días

---

## Checklist de Lanzamiento

### Pre-Lanzamiento

```
LEGAL
☐ Política de privacidad publicada
☐ Términos de servicio publicados
☐ Aviso de privacidad (LFPDPPP)

APP MÓVIL
☐ Cuenta Google Play creada y verificada
☐ Assets gráficos (ícono, screenshots)
☐ Build release firmado
☐ Ficha de Play Store completa

PORTAL WEB
☐ Dominio registrado
☐ SSL configurado
☐ CI/CD funcionando
☐ Monitoreo activo

BACKEND
☐ Base de datos en producción
☐ Variables de entorno seguras
☐ Backups automáticos
☐ Rate limiting activo
```

### Post-Lanzamiento

```
☐ Monitoreo de errores (Sentry)
☐ Analytics configurado
☐ Alertas de uptime
☐ Proceso de soporte definido
☐ Plan de actualizaciones
```

---

## Diagrama de Arquitectura

```mermaid
flowchart TB
    subgraph USERS["👥 Usuarios"]
        APP[📱 App Móvil]
        WEB[🌐 Portal Web]
    end

    subgraph EDGE["🌐 Edge"]
        CDN[Cloudflare CDN]
    end

    subgraph BACKEND["⚙️ Backend"]
        API[API NestJS]
        WS[WebSocket]
    end

    subgraph DATA["📦 Datos"]
        PG[(PostgreSQL)]
        REDIS[(Redis)]
        S3[(Storage)]
    end

    subgraph EXTERNAL["🔌 Externos"]
        STRIPE[Stripe]
        FCM[Firebase]
        EMAIL[SendGrid]
    end

    APP & WEB --> CDN --> API & WS
    API --> PG & REDIS & S3
    API --> STRIPE & FCM & EMAIL
```

---

## Referencias Cruzadas

| Área | Documentos Relacionados |
|------|------------------------|
| **Requisitos** | [RF-001](../03-requerimientos/RF-001-registro-jugadores.md) - [RF-006](../03-requerimientos/RF-006-gestion-partidos.md) |
| **Casos de Uso** | [CU-001](../06-casos-uso/CU-001-registro-jugador.md) - [CU-005](../06-casos-uso/CU-005-registro-resultado.md) |
| **Diagramas** | [DG-003 ER](../05-diagramas/DG-003-entidad-relacion.md) |
| **Reglas de Negocio** | [Reglas de Negocio](../04-reglas-negocio/reglas-negocio.md) |

---

## Contacto Técnico

Para dudas técnicas sobre esta documentación:
- **Email:** dev@gestdeport.com
- **Documentación:** Esta carpeta

---

## Historial de Cambios

| Versión | Fecha | Cambios |
|---------|-------|---------|
| v1.0.0 | 26/02/2026 | Creación inicial de documentos técnicos |

---

*Documentación generada para el proyecto GestDeport*
