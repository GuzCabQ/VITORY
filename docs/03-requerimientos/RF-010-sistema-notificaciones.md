# RF-010: Sistema de Notificaciones

---

## Índice del Documento

- [1. 📋 Información General](#1--información-general)
- [2. 📖 Introducción](#2--introducción)
- [3. 🎯 Objetivo](#3--objetivo)
- [4. 🔔 Tipos de Notificaciones](#4--tipos-de-notificaciones)
- [5. 🏆 Notificación de Apertura de Torneo](#5--notificación-de-apertura-de-torneo)
- [6. 📝 Flujo de Pre-Registro](#6--flujo-de-pre-registro)
- [7. ⏰ Recordatorios de Partido](#7--recordatorios-de-partido)
- [8. 📱 Canales de Notificación](#8--canales-de-notificación)
- [9. 🎨 Mockups](#9--mockups)
- [10. ✨ Criterios de Aceptación](#10--criterios-de-aceptación)
- [11. 💾 Especificación Técnica](#11--especificación-técnica)
- [12. 🚨 Cambios de Último Momento](#12--cambios-de-último-momento-sedehorario)
- [13. 👨‍⚖️ Comunicación con Árbitros](#13--comunicación-con-árbitros-en-cambios-de-último-momento)
- [14. 🔗 Trazabilidad](#14--trazabilidad)

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **ID** | RF-010 |
| **Nombre** | Sistema de Notificaciones |
| **Versión** | v1.0.0 |
| **Fecha** | 26/02/2026 |
| **Prioridad** | Alta |
| **Estado** | Definido |

---

## 2. 📖 Introducción

### 2.1 Descripción General

Este módulo implementa un sistema completo de notificaciones que incluye:
- Notificaciones de apertura de torneos con link a bases
- Sistema de pre-registro simplificado para apartar lugar
- Recordatorios automáticos de partidos (48h y 24h)
- Push notifications, emails y notificaciones in-app

### 2.2 Problema que Resuelve

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🎯 NECESIDADES IDENTIFICADAS                                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  EQUIPOS Y JUGADORES:                                                   │
│  ├── "¿Cómo me entero de nuevos torneos?"                              │
│  ├── "Quiero apartar mi lugar antes de pagar"                          │
│  ├── "Se me olvidan los partidos"                                      │
│  └── "¿A qué hora y dónde jugamos?"                                    │
│                                                                          │
│  ORGANIZADORES:                                                         │
│  ├── "Necesito que los equipos se enteren del torneo"                  │
│  ├── "Los equipos llegan tarde porque no saben el campo"               │
│  └── "Quiero pre-inscripciones para estimar la demanda"                │
│                                                                          │
│  SISTEMA:                                                               │
│  ├── Comunicación proactiva con usuarios                               │
│  ├── Reducir no-shows en partidos                                      │
│  └── Aumentar conversión de pre-registro a inscripción                 │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. 🎯 Objetivo

### 3.1 Objetivo General

Implementar un sistema de notificaciones que mantenga informados a equipos y jugadores sobre torneos disponibles, facilite el pre-registro y asegure que todos los participantes reciban recordatorios oportunos de sus partidos.

### 3.2 Objetivos Específicos

1. ✅ Notificar apertura de torneos a equipos relevantes
2. ✅ Implementar pre-registro simplificado (apartar lugar)
3. ✅ Enviar recordatorios 48h y 24h antes del partido
4. ✅ Incluir información completa de sede, horario y detalles
5. ✅ Soportar múltiples canales (push, email, in-app)
6. ✅ Permitir preferencias de notificación por usuario

---

## 4. 🔔 Tipos de Notificaciones

### 4.1 Catálogo de Notificaciones

| Categoría | Tipo | Canal | Prioridad |
|-----------|------|-------|-----------|
| **Torneos** | Apertura de torneo | Push + Email | Alta |
| **Torneos** | Recordatorio de cierre de inscripción | Push + Email | Alta |
| **Torneos** | Confirmación de pre-registro | Push + Email | Media |
| **Torneos** | Confirmación de inscripción completa | Push + Email | Alta |
| **Torneos** | Inicio de torneo | Push | Alta |
| **Partidos** | Recordatorio 48 horas | Push | Alta |
| **Partidos** | Recordatorio 24 horas | Push | Alta |
| **Partidos** | Cambio de horario/sede | Push + Email | Crítica |
| **Partidos** | Resultado del partido | Push | Media |
| **Pagos** | Confirmación de pago | Email | Alta |
| **Pagos** | Pago pendiente | Push + Email | Alta |
| **Pagos** | Reembolso procesado | Email | Alta |
| **Equipo** | Invitación a equipo | Push + Email | Media |
| **Equipo** | Jugador agregado al roster | Push | Baja |
| **Sistema** | Actualización importante | Push + Email | Media |

### 4.2 Flujo General de Notificaciones

```mermaid
flowchart TB
    subgraph TRIGGER["🎯 EVENTOS DISPARADORES"]
        T1[Torneo abierto]
        T2[Pre-registro realizado]
        T3[Pago confirmado]
        T4[Partido en 48h]
        T5[Partido en 24h]
    end

    subgraph PROCESO["⚙️ PROCESAMIENTO"]
        P1[Identificar destinatarios]
        P2[Construir mensaje]
        P3[Seleccionar canal]
        P4[Verificar preferencias]
    end

    subgraph ENVIO["📤 ENVÍO"]
        E1[Push Notification]
        E2[Email]
        E3[In-App]
    end

    subgraph TRACKING["📊 TRACKING"]
        TR1[Log de envío]
        TR2[Confirmación de entrega]
        TR3[Métricas de apertura]
    end

    T1 & T2 & T3 & T4 & T5 --> P1
    P1 --> P2 --> P3 --> P4
    P4 --> E1 & E2 & E3
    E1 & E2 & E3 --> TR1 --> TR2 --> TR3
```

---

## 5. 🏆 Notificación de Apertura de Torneo

### 5.1 Flujo Completo

```mermaid
flowchart TD
    A[Organizador publica torneo] --> B[Estado: ABIERTO]
    B --> C{¿Enviar notificación?}
    C -->|Sí| D[Identificar equipos objetivo]
    C -->|No| Z[Fin]
    
    D --> E{Criterios de segmentación}
    E --> F[Por zona geográfica]
    E --> G[Por categoría]
    E --> H[Por historial]
    
    F & G & H --> I[Lista de equipos destinatarios]
    I --> J[Generar notificación con link]
    J --> K[Enviar Push Notification]
    J --> L[Enviar Email]
    
    K & L --> M[Equipo recibe notificación]
    M --> N{¿Interesado?}
    N -->|Sí| O[Tap en notificación]
    N -->|No| Z
    
    O --> P[Ver bases y condiciones]
    P --> Q{¿Pre-registrarse?}
    Q -->|Sí| R[Flujo de Pre-Registro]
    Q -->|No| Z
```

### 5.2 Contenido de la Notificación

#### Push Notification

```yaml
titulo: "🏆 ¡Nuevo torneo disponible!"
cuerpo: "Copa Coyoacán Primavera 2026 - Inscripciones abiertas"
imagen: url_banner_torneo
datos:
  tipo: "torneo_apertura"
  torneo_id: "uuid"
  deep_link: "gestdeport://torneos/uuid"
acciones:
  - id: "ver_bases"
    titulo: "Ver bases"
    accion: "gestdeport://torneos/uuid/bases"
  - id: "pre_registro"
    titulo: "Pre-registrarme"
    accion: "gestdeport://torneos/uuid/pre-registro"
```

#### Email

```html
Asunto: 🏆 ¡Inscripciones abiertas! Copa Coyoacán Primavera 2026

─────────────────────────────────────────────────────────────────

Hola [Nombre del Capitán],

¡Tenemos un nuevo torneo que podría interesarte!

🏆 COPA COYOACÁN PRIMAVERA 2026
📅 Inicio: 15 de Marzo, 2026
📍 Zona: Coyoacán, CDMX Sur
🏷️ Categoría: Varonil
💰 Inscripción: $1,200 MXN por equipo

Cupo limitado a 16 equipos. ¡Aparta tu lugar ahora!

[VER BASES Y CONDICIONES]     [PRE-REGISTRARME]

─────────────────────────────────────────────────────────────────

Detalles del torneo:
• Formato: Grupos + Eliminatoria
• Partidos: Sábados 9:00-18:00
• Premios: $15,000 al campeón
• Fecha límite inscripción: 10 de Marzo

─────────────────────────────────────────────────────────────────
```

### 5.3 Segmentación de Destinatarios

| Criterio | Descripción | Ejemplo |
|----------|-------------|---------|
| **Zona** | Equipos de la zona del torneo | Torneos CDMX Sur → Equipos de Coyoacán, Tlalpan |
| **Categoría** | Equipos que juegan esa categoría | Torneo Varonil → Equipos varoniles |
| **Historial** | Equipos que jugaron torneos similares | Equipos de torneos anteriores en la zona |
| **Suscripción** | Equipos suscritos a la zona | Equipos que siguen "CDMX Sur" |
| **Preferencias** | Según configuración del equipo | Solo si aceptaron notificaciones de torneos |

### 5.4 Página de Bases y Condiciones

```
┌─────────────────────────────────────────────────────────────┐
│  ←  Bases del Torneo                                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  🏆 COPA COYOACÁN PRIMAVERA 2026                            │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  📋 INFORMACIÓN GENERAL                                      │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  📅 Fechas: 15 Marzo - 30 Abril 2026                        │
│  📍 Sede: Campo Deportivo Azteca, Coyoacán                  │
│  🏷️ Categoría: Varonil                                      │
│  👥 Equipos: 16 máximo                                      │
│  💰 Inscripción: $1,200 MXN                                 │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  📜 REGLAMENTO                                               │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  • Roster: Mínimo 8, máximo 15 jugadores                    │
│  • Partidos: 2 tiempos de 20 minutos                        │
│  • Árbitros: Certificados nivel Junior+                     │
│  • Faltas: Reglamento oficial Tocho Bandera                 │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  🗓️ FORMATO                                                  │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  • Fase de grupos: 4 grupos de 4 equipos                    │
│  • Clasifican: 2 primeros de cada grupo                     │
│  • Eliminatoria: Cuartos, Semis, Final                      │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  🏆 PREMIOS                                                  │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  🥇 Campeón: $15,000 + Trofeo                               │
│  🥈 Subcampeón: $5,000 + Trofeo                             │
│  🥉 Tercer lugar: $2,000 + Medallas                         │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  📞 CONTACTO                                                 │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  Organizador: Liga Coyoacán                                 │
│  WhatsApp: 55-1234-5678                                     │
│  Email: torneos@ligacoyoacan.mx                             │
│                                                              │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ✅ He leído y acepto las bases del torneo                  │
│                                                              │
│         [PRE-REGISTRAR MI EQUIPO - GRATIS]                  │
│                                                              │
│  ⏰ Quedan 12 lugares disponibles                           │
│  📅 Cierre de inscripciones: 10 de Marzo                    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. 📝 Flujo de Pre-Registro

### 6.1 Concepto de Pre-Registro

```
┌─────────────────────────────────────────────────────────────────────────┐
│  💡 ¿QUÉ ES EL PRE-REGISTRO?                                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  El PRE-REGISTRO permite a los equipos APARTAR SU LUGAR en el torneo   │
│  sin realizar el pago inmediatamente.                                   │
│                                                                          │
│  ✅ BENEFICIOS:                                                         │
│  ├── Reserva tu lugar sin pagar al momento                             │
│  ├── Tiempo para organizar el equipo y el pago                         │
│  ├── Recibe recordatorios antes del cierre                             │
│  └── Prioridad si se llena el cupo                                     │
│                                                                          │
│  ⚠️ CONDICIONES:                                                        │
│  ├── El lugar se reserva por 72 horas máximo                           │
│  ├── Después de 72h, el lugar puede liberarse                          │
│  └── El registro se completa al confirmar el pago                      │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Flujo de Pre-Registro

```mermaid
flowchart TD
    A[Capitán tap en Pre-registrar] --> B{¿Sesión iniciada?}
    B -->|No| C[Login/Registro rápido]
    B -->|Sí| D{¿Es capitán de algún equipo?}
    
    C --> D
    D -->|No| E[Crear equipo primero]
    D -->|Sí| F[Seleccionar equipo]
    
    F --> G{¿Equipo cumple requisitos?}
    G -->|No| H[Mostrar requisitos faltantes]
    G -->|Sí| I[Confirmar pre-registro]
    
    H --> J[Permitir completar después]
    J --> I
    
    I --> K[Pre-registro exitoso]
    K --> L[Notificación de confirmación]
    K --> M[Timer de 72 horas inicia]
    
    M --> N{¿Pago en 72h?}
    N -->|Sí| O[Registro completo ✅]
    N -->|No| P[Recordatorio a 48h]
    P --> Q{¿Pago después de recordatorio?}
    Q -->|Sí| O
    Q -->|No| R[Recordatorio a 24h]
    R --> S{¿Pago final?}
    S -->|Sí| O
    S -->|No| T[Lugar liberado]
    T --> U[Notificación de expiración]
```

### 6.3 Pantalla de Pre-Registro (Super Simple)

```
┌─────────────────────────────────────────────────────────────┐
│  ←  Pre-Registro                                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  🏆 Copa Coyoacán Primavera 2026                            │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  SELECCIONA TU EQUIPO                                        │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ ⚽ Águilas FC                                        │    │
│  │ 12 jugadores • Varonil                              │    │
│  │ ✅ Cumple requisitos                                │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ ⚽ Tigres Unidos                                     │    │
│  │ 6 jugadores • Varonil                               │    │
│  │ ⚠️ Faltan 2 jugadores para mínimo                   │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  RESUMEN                                                     │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  Equipo: Águilas FC                                         │
│  Torneo: Copa Coyoacán Primavera 2026                       │
│  Inscripción: $1,200 MXN (pagar después)                    │
│                                                              │
│  ⏰ Tu lugar estará reservado por 72 horas                  │
│  📱 Te enviaremos recordatorios para completar el pago      │
│                                                              │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ☑️ Acepto las bases y condiciones del torneo               │
│                                                              │
│           [APARTAR MI LUGAR - GRATIS]                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 6.4 Confirmación de Pre-Registro

```
┌─────────────────────────────────────────────────────────────┐
│                                                              │
│                     ✅ ¡LUGAR APARTADO!                      │
│                                                              │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  Tu equipo Águilas FC está pre-registrado en                │
│  Copa Coyoacán Primavera 2026                               │
│                                                              │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  📋 PRÓXIMOS PASOS:                                         │
│                                                              │
│  1️⃣ Completa el pago de $1,200 MXN                         │
│  2️⃣ Confirma tu roster (mín 8 jugadores)                   │
│  3️⃣ ¡Listo para jugar!                                     │
│                                                              │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ⏰ TIEMPO PARA COMPLETAR: 72 horas                         │
│  📅 Vence: Viernes 28 Feb, 14:30                            │
│                                                              │
│  ─────────────────────────────────────────────────          │
│                                                              │
│          [PAGAR AHORA - $1,200 MXN]                         │
│                                                              │
│              [Pagar después]                                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 6.5 Estados del Pre-Registro

```mermaid
stateDiagram-v2
    [*] --> PreRegistrado: Capitán aparta lugar
    
    PreRegistrado --> PagoPendiente: Timer 72h inicia
    PagoPendiente --> Recordatorio48h: 24h transcurridas
    Recordatorio48h --> Recordatorio24h: 48h transcurridas
    Recordatorio24h --> Expirado: 72h sin pago
    
    PreRegistrado --> Completado: Pago inmediato
    PagoPendiente --> Completado: Pago recibido
    Recordatorio48h --> Completado: Pago recibido
    Recordatorio24h --> Completado: Pago recibido
    
    Expirado --> [*]: Lugar liberado
    Completado --> [*]: Inscripción activa
    
    note right of PreRegistrado: Lugar reservado
    note right of Completado: Inscripción confirmada
    note right of Expirado: Volver a pre-registrar
```

---

## 7. ⏰ Recordatorios de Partido

### 7.1 Programación de Recordatorios

```mermaid
flowchart LR
    subgraph PARTIDO["⚽ PARTIDO"]
        P[Sábado 10:00 AM\nCampo Azteca]
    end

    subgraph R48["📱 48 HORAS ANTES"]
        N48[Push Notification\nJueves 10:00 AM]
    end

    subgraph R24["📱 24 HORAS ANTES"]
        N24[Push Notification\nViernes 10:00 AM]
    end

    N48 -->|24h después| N24
    N24 -->|24h después| P
```

### 7.2 Contenido del Recordatorio 48 Horas

#### Push Notification

```yaml
titulo: "⚽ Partido en 2 días - Águilas FC"
cuerpo: "Sábado 10:00 AM • Campo Azteca, Coyoacán"
imagen: mapa_campo
datos:
  tipo: "recordatorio_partido"
  partido_id: "uuid"
  horas_antes: 48
  deep_link: "gestdeport://partidos/uuid"
expandido:
  - "🆚 vs Tigres FC"
  - "🏆 Copa Coyoacán - Jornada 3"
  - "📍 Av. Universidad 1500, Coyoacán"
acciones:
  - id: "ver_detalles"
    titulo: "Ver detalles"
  - id: "como_llegar"
    titulo: "Cómo llegar"
```

### 7.3 Contenido del Recordatorio 24 Horas

#### Push Notification

```yaml
titulo: "⚽ ¡Mañana juegan! - Águilas FC"
cuerpo: "Sábado 10:00 AM • Campo Azteca, Coyoacán"
imagen: mapa_campo
prioridad: alta
datos:
  tipo: "recordatorio_partido"
  partido_id: "uuid"
  horas_antes: 24
expandido:
  - "🆚 vs Tigres FC"
  - "🏆 Copa Coyoacán - Jornada 3"
  - "📍 Av. Universidad 1500, Coyoacán"
  - "🚗 Google Maps: [link]"
acciones:
  - id: "confirmar_asistencia"
    titulo: "Confirmar asistencia"
  - id: "como_llegar"
    titulo: "Cómo llegar"
```

### 7.4 Destinatarios del Recordatorio

| Destinatario | Notificación | Información Incluida |
|--------------|--------------|----------------------|
| **Todos los jugadores del roster** | Push | Fecha, hora, sede, rival |
| **Capitán del equipo** | Push + Email | Todo + lista de convocados |
| **Árbitro asignado** | Push + Email | Horario, equipos, sede |

### 7.5 Pantalla de Recordatorio Expandido

```
┌─────────────────────────────────────────────────────────────┐
│  ←  Detalles del Partido                                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ⏰ ¡EN 24 HORAS!                                           │
│                                                              │
│  ─────────────────────────────────────────────────          │
│                                                              │
│       🔵 ÁGUILAS FC    vs    TIGRES FC 🟡                   │
│                                                              │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  📅 CUÁNDO                                                   │
│  Sábado 1 de Marzo, 2026                                    │
│  10:00 AM                                                    │
│                                                              │
│  📍 DÓNDE                                                    │
│  Campo Deportivo Azteca                                      │
│  Av. Universidad 1500, Coyoacán, CDMX                       │
│  [Ver en Google Maps]                                        │
│                                                              │
│  🏆 TORNEO                                                   │
│  Copa Coyoacán Primavera 2026                               │
│  Jornada 3 - Fase de Grupos                                 │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  👕 CONVOCADOS (12)                                          │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ✅ Juan Pérez (#10) - Confirmado                           │
│  ✅ Carlos García (#7) - Confirmado                         │
│  ⏳ Miguel López (#5) - Pendiente                           │
│  ⏳ Roberto Sánchez (#3) - Pendiente                        │
│  ... ver todos                                               │
│                                                              │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  [CONFIRMAR MI ASISTENCIA]    [CÓMO LLEGAR]                 │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  📞 Capitán: Carlos García - 55-1234-5678                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 7.6 Confirmación de Asistencia

```mermaid
flowchart TD
    A[Jugador recibe recordatorio] --> B[Tap en notificación]
    B --> C[Ver detalles del partido]
    C --> D{¿Puede asistir?}
    
    D -->|Sí| E[Confirmar asistencia]
    D -->|No| F[Indicar ausencia]
    D -->|No sabe| G[Dejar pendiente]
    
    E --> H[Estado: Confirmado ✅]
    F --> I[Estado: No asistirá ❌]
    G --> J[Estado: Pendiente ⏳]
    
    H & I & J --> K[Notificar al capitán]
    K --> L[Capitán ve resumen de asistencia]
```

---

## 8. 📱 Canales de Notificación

### 8.1 Push Notifications (Firebase FCM)

```yaml
configuracion:
  servicio: Firebase Cloud Messaging
  plataformas: [Android, iOS, Web]
  
caracteristicas:
  - Entrega inmediata
  - Rich notifications (imagen, acciones)
  - Deep links a la app
  - Notificaciones silenciosas para actualizaciones
  
personalizacion:
  - Sonido personalizado por tipo
  - Vibración configurable
  - LED (Android) por prioridad
  
limites:
  - Tamaño máximo payload: 4KB
  - Título máximo: 65 caracteres
  - Cuerpo máximo: 240 caracteres
```

### 8.2 Email (Resend/SendGrid)

```yaml
configuracion:
  servicio: Resend (MVP) / SendGrid (Producción)
  dominio: notifications@gestdeport.com
  
tipos:
  transaccionales:
    - Confirmaciones
    - Recordatorios importantes
    - Comprobantes de pago
    
  marketing:
    - Nuevos torneos (con opt-out)
    - Resumen semanal
    
templates:
  - Bienvenida
  - Confirmación de registro
  - Pre-registro
  - Recordatorio de pago
  - Recordatorio de partido
  - Resultado de partido
```

### 8.3 In-App Notifications

```yaml
ubicacion:
  - Icono de campana en header
  - Badge con contador
  - Centro de notificaciones
  
persistencia:
  - Últimas 100 notificaciones
  - 30 días de retención
  
estados:
  - No leída (badge activo)
  - Leída (sin badge)
  - Archivada
```

### 8.4 Preferencias del Usuario

```
┌─────────────────────────────────────────────────────────────┐
│  ←  Preferencias de Notificaciones                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ─────────────────────────────────────────────────          │
│  🔔 PUSH NOTIFICATIONS                                       │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  Nuevos torneos                          [●━━━━━━━○]  ON    │
│  Recordatorios de partido                [●━━━━━━━○]  ON    │
│  Resultados de partidos                  [●━━━━━━━○]  ON    │
│  Invitaciones a equipos                  [●━━━━━━━○]  ON    │
│  Actualizaciones del sistema             [○━━━━━━━●]  OFF   │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  📧 EMAIL                                                    │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  Confirmaciones de inscripción           [●━━━━━━━○]  ON    │
│  Comprobantes de pago                    [●━━━━━━━○]  ON    │
│  Recordatorios de partido                [○━━━━━━━●]  OFF   │
│  Nuevos torneos (marketing)              [●━━━━━━━○]  ON    │
│  Resumen semanal                         [○━━━━━━━●]  OFF   │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  🔕 HORARIOS DE NO MOLESTAR                                  │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  No enviar push de: [22:00] a [08:00]                       │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  📍 ZONAS DE INTERÉS                                         │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  Notificarme torneos de:                                    │
│  ☑️ CDMX Sur                                                │
│  ☑️ CDMX Centro                                             │
│  ☐ CDMX Norte                                               │
│  ☐ Estado de México                                         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 9. 🎨 Mockups

### 9.1 Centro de Notificaciones

```
┌─────────────────────────────────────────────────────────────┐
│  ←  Notificaciones                             [Marcar todo]│
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ─────────────────────────────────────────────────          │
│  HOY                                                         │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ 🔴 ⚽ ¡Mañana juegan! - Águilas FC                   │    │
│  │ Sábado 10:00 AM • Campo Azteca                      │    │
│  │ Hace 2 horas                                         │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ 🔴 🏆 ¡Nuevo torneo en tu zona!                      │    │
│  │ Copa Sur CDMX - Inscripciones abiertas              │    │
│  │ Hace 5 horas                                         │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  AYER                                                        │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ ✅ Pago confirmado                                   │    │
│  │ Copa Coyoacán - Águilas FC inscrito                 │    │
│  │ Ayer 14:30                                          │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ ⚽ Resultado: Águilas FC 21 - 14 Leones             │    │
│  │ Copa Coyoacán - Jornada 2                           │    │
│  │ Ayer 12:00                                          │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  ESTA SEMANA                                                 │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ 👥 Juan Pérez aceptó tu invitación                  │    │
│  │ Se unió a Águilas FC                                │    │
│  │ Hace 3 días                                         │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 9.2 Push Notification - Recordatorio 24h

```
┌──────────────────────────────────────────────┐
│                                               │
│  📱 GestDeport                    Ahora       │
│  ───────────────────────────────────────────  │
│                                               │
│  ⚽ ¡Mañana juegan! - Águilas FC             │
│                                               │
│  Sábado 10:00 AM                             │
│  Campo Azteca, Coyoacán                      │
│                                               │
│  vs Tigres FC • Copa Coyoacán               │
│                                               │
│  ┌─────────────────────────────────────────┐ │
│  │ 🗺️ [Mapa de ubicación]                  │ │
│  └─────────────────────────────────────────┘ │
│                                               │
│  [Ver detalles]        [Cómo llegar]         │
│                                               │
└──────────────────────────────────────────────┘
```

---

## 10. ✨ Criterios de Aceptación

### 10.1 Notificación de Apertura de Torneo

```gherkin
Feature: Notificación de apertura de torneo

  Scenario: Organizador publica torneo y se notifica a equipos
    Given el organizador crea un torneo en zona "CDMX Sur"
    And el torneo es categoría "Varonil"
    When el organizador cambia el estado a "Abierto"
    Then se envía push notification a capitanes de equipos varoniles en CDMX Sur
    And se envía email con link a las bases del torneo
    And la notificación incluye botón de "Pre-registrarme"

  Scenario: Equipo recibe notificación y accede a bases
    Given el equipo recibió notificación de nuevo torneo
    When el capitán tap en la notificación
    Then se abre la pantalla de bases y condiciones
    And puede ver toda la información del torneo
    And aparece botón de pre-registro

  Scenario: Equipo no recibe notificación si desactivó
    Given el capitán desactivó "Nuevos torneos" en preferencias
    When se publica un torneo en su zona
    Then el equipo NO recibe push notification
    And el equipo NO recibe email
```

### 10.2 Pre-Registro

```gherkin
Feature: Pre-registro de equipo en torneo

  Scenario: Capitán realiza pre-registro exitosamente
    Given el capitán está viendo las bases de un torneo
    And su equipo cumple los requisitos de categoría
    When acepta las bases y tap en "Apartar mi lugar"
    Then se crea pre-registro con estado "pendiente_pago"
    And el lugar queda reservado por 72 horas
    And recibe confirmación con próximos pasos

  Scenario: Pre-registro con equipo que no cumple requisitos
    Given el capitán tiene un equipo con solo 6 jugadores
    When intenta pre-registrarse en un torneo
    Then se muestra advertencia "Faltan 2 jugadores para mínimo"
    And permite continuar con el pre-registro
    And indica que debe completar roster antes del torneo

  Scenario: Pre-registro expira sin pago
    Given el capitán realizó pre-registro hace 72 horas
    And no ha realizado el pago
    When se cumple el tiempo límite
    Then el pre-registro cambia a estado "expirado"
    And el lugar se libera para otros equipos
    And se envía notificación de expiración
```

### 10.3 Recordatorios de Partido

```gherkin
Feature: Recordatorios de partido

  Scenario: Jugador recibe recordatorio 48 horas antes
    Given el jugador está en el roster de un partido programado
    And faltan 48 horas para el partido
    When se ejecuta el job de recordatorios
    Then el jugador recibe push notification
    And la notificación incluye fecha, hora y sede
    And la notificación incluye rival y torneo

  Scenario: Jugador recibe recordatorio 24 horas antes
    Given el jugador está en el roster de un partido
    And faltan 24 horas para el partido
    When se ejecuta el job de recordatorios
    Then el jugador recibe push notification de alta prioridad
    And la notificación incluye link a Google Maps
    And la notificación permite confirmar asistencia

  Scenario: Jugador confirma asistencia desde notificación
    Given el jugador recibió recordatorio de partido
    When tap en "Confirmar asistencia"
    Then su estado cambia a "confirmado"
    And el capitán recibe actualización del conteo
    And aparece confirmación visual
```

---

## 11. 💾 Especificación Técnica

### 11.1 Esquema de Base de Datos

```sql
-- Notificaciones enviadas
CREATE TABLE notificaciones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tipo VARCHAR(50) NOT NULL,
    titulo VARCHAR(100) NOT NULL,
    cuerpo TEXT NOT NULL,
    datos JSONB,
    imagen_url VARCHAR(255),
    prioridad VARCHAR(20) DEFAULT 'normal',
    created_at TIMESTAMP DEFAULT NOW()
);

-- Destinatarios de notificación
CREATE TABLE notificacion_destinatarios (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    notificacion_id UUID NOT NULL REFERENCES notificaciones(id),
    usuario_id UUID NOT NULL REFERENCES usuarios(id),
    canal VARCHAR(20) NOT NULL, -- 'push', 'email', 'in_app'
    estado VARCHAR(20) DEFAULT 'pendiente', -- 'pendiente', 'enviado', 'entregado', 'leido', 'fallido'
    enviado_at TIMESTAMP,
    entregado_at TIMESTAMP,
    leido_at TIMESTAMP,
    error_mensaje TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Pre-registros de torneos
CREATE TABLE pre_registros (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    torneo_id UUID NOT NULL REFERENCES torneos(id),
    equipo_id UUID NOT NULL REFERENCES equipos(id),
    capitan_id UUID NOT NULL REFERENCES usuarios(id),
    estado VARCHAR(30) DEFAULT 'activo', -- 'activo', 'convertido', 'expirado', 'cancelado'
    acepto_bases BOOLEAN DEFAULT FALSE,
    fecha_expiracion TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    convertido_at TIMESTAMP,
    UNIQUE(torneo_id, equipo_id)
);

-- Recordatorios programados
CREATE TABLE recordatorios_programados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tipo VARCHAR(50) NOT NULL, -- 'partido_48h', 'partido_24h', 'pago_pendiente'
    referencia_tipo VARCHAR(30) NOT NULL, -- 'partido', 'pre_registro', 'inscripcion'
    referencia_id UUID NOT NULL,
    programado_para TIMESTAMP NOT NULL,
    enviado BOOLEAN DEFAULT FALSE,
    enviado_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Preferencias de notificación
CREATE TABLE preferencias_notificacion (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    usuario_id UUID NOT NULL REFERENCES usuarios(id) UNIQUE,
    push_torneos BOOLEAN DEFAULT TRUE,
    push_partidos BOOLEAN DEFAULT TRUE,
    push_resultados BOOLEAN DEFAULT TRUE,
    push_invitaciones BOOLEAN DEFAULT TRUE,
    push_sistema BOOLEAN DEFAULT FALSE,
    email_confirmaciones BOOLEAN DEFAULT TRUE,
    email_comprobantes BOOLEAN DEFAULT TRUE,
    email_partidos BOOLEAN DEFAULT FALSE,
    email_marketing BOOLEAN DEFAULT TRUE,
    email_resumen BOOLEAN DEFAULT FALSE,
    horario_silencio_inicio TIME,
    horario_silencio_fin TIME,
    zonas_interes UUID[],
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Confirmaciones de asistencia
CREATE TABLE confirmaciones_asistencia (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    partido_id UUID NOT NULL REFERENCES partidos(id),
    jugador_id UUID NOT NULL REFERENCES usuarios(id),
    equipo_id UUID NOT NULL REFERENCES equipos(id),
    estado VARCHAR(20) DEFAULT 'pendiente', -- 'pendiente', 'confirmado', 'no_asistira'
    confirmado_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW(),
    UNIQUE(partido_id, jugador_id)
);

-- Índices
CREATE INDEX idx_notif_dest_usuario ON notificacion_destinatarios(usuario_id, estado);
CREATE INDEX idx_pre_registros_estado ON pre_registros(estado, fecha_expiracion);
CREATE INDEX idx_recordatorios_programados ON recordatorios_programados(programado_para, enviado);
CREATE INDEX idx_confirmaciones_partido ON confirmaciones_asistencia(partido_id);
```

### 11.2 API Endpoints

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/notificaciones` | Listar notificaciones del usuario |
| PUT | `/api/v1/notificaciones/{id}/leer` | Marcar como leída |
| PUT | `/api/v1/notificaciones/leer-todas` | Marcar todas como leídas |
| GET | `/api/v1/usuarios/{id}/preferencias-notificacion` | Obtener preferencias |
| PUT | `/api/v1/usuarios/{id}/preferencias-notificacion` | Actualizar preferencias |
| POST | `/api/v1/torneos/{id}/pre-registro` | Crear pre-registro |
| DELETE | `/api/v1/pre-registros/{id}` | Cancelar pre-registro |
| POST | `/api/v1/pre-registros/{id}/convertir` | Convertir a inscripción |
| POST | `/api/v1/partidos/{id}/confirmar-asistencia` | Confirmar asistencia |
| GET | `/api/v1/partidos/{id}/asistencia` | Ver confirmaciones |

### 11.3 Jobs Programados (Cron)

```typescript
// jobs/notificaciones.job.ts

// Recordatorio 48 horas antes
@Cron('0 * * * *') // Cada hora
async enviarRecordatorios48h() {
  const ahora = new Date();
  const en48h = new Date(ahora.getTime() + 48 * 60 * 60 * 1000);
  
  const partidos = await this.partidoService.findMany({
    where: {
      fecha_hora: {
        gte: ahora,
        lte: en48h
      },
      recordatorio_48h_enviado: false
    }
  });

  for (const partido of partidos) {
    await this.enviarRecordatorioPartido(partido, 48);
  }
}

// Recordatorio 24 horas antes
@Cron('0 * * * *')
async enviarRecordatorios24h() {
  const ahora = new Date();
  const en24h = new Date(ahora.getTime() + 24 * 60 * 60 * 1000);
  
  const partidos = await this.partidoService.findMany({
    where: {
      fecha_hora: {
        gte: ahora,
        lte: en24h
      },
      recordatorio_24h_enviado: false
    }
  });

  for (const partido of partidos) {
    await this.enviarRecordatorioPartido(partido, 24);
  }
}

// Expiración de pre-registros
@Cron('*/15 * * * *') // Cada 15 minutos
async expirarPreRegistros() {
  const expirados = await this.preRegistroService.findMany({
    where: {
      estado: 'activo',
      fecha_expiracion: { lte: new Date() }
    }
  });

  for (const preRegistro of expirados) {
    await this.preRegistroService.expirar(preRegistro.id);
    await this.notificarExpiracion(preRegistro);
  }
}
```

### 11.4 Service de Notificaciones

```typescript
// services/notificacion.service.ts
import { Injectable } from '@nestjs/common';
import * as admin from 'firebase-admin';
import { Resend } from 'resend';

@Injectable()
export class NotificacionService {
  private resend = new Resend(process.env.RESEND_API_KEY);

  // Notificar apertura de torneo
  async notificarAperturaTorneo(torneoId: string) {
    const torneo = await this.torneoService.findOne(torneoId);
    
    // Obtener equipos de la zona que coinciden con la categoría
    const equipos = await this.equipoService.findByZonaYCategoria(
      torneo.zona_id,
      torneo.categoria
    );

    const capitanes = equipos
      .filter(e => e.capitan.preferencias.push_torneos)
      .map(e => e.capitan);

    // Push notification
    const pushPayload = {
      notification: {
        title: '🏆 ¡Nuevo torneo disponible!',
        body: `${torneo.nombre} - Inscripciones abiertas`,
        image: torneo.banner_url
      },
      data: {
        tipo: 'torneo_apertura',
        torneo_id: torneoId,
        deep_link: `gestdeport://torneos/${torneoId}`
      }
    };

    await this.enviarPushMasivo(capitanes, pushPayload);

    // Email
    for (const capitan of capitanes) {
      if (capitan.preferencias.email_marketing) {
        await this.enviarEmailAperturaTorneo(capitan, torneo);
      }
    }
  }

  // Crear pre-registro
  async crearPreRegistro(data: PreRegistroDto) {
    const torneo = await this.torneoService.findOne(data.torneo_id);
    
    // Validar que hay cupo
    const cupoActual = await this.inscripcionService.count({
      where: { torneo_id: data.torneo_id }
    });
    
    if (cupoActual >= torneo.cupo_maximo) {
      throw new BadRequestException('No hay cupo disponible');
    }

    // Crear pre-registro con expiración de 72 horas
    const fechaExpiracion = new Date();
    fechaExpiracion.setHours(fechaExpiracion.getHours() + 72);

    const preRegistro = await this.prisma.preRegistro.create({
      data: {
        torneo_id: data.torneo_id,
        equipo_id: data.equipo_id,
        capitan_id: data.capitan_id,
        acepto_bases: data.acepto_bases,
        fecha_expiracion: fechaExpiracion
      }
    });

    // Programar recordatorios
    await this.programarRecordatoriosPago(preRegistro.id);

    // Notificar confirmación
    await this.notificarPreRegistroConfirmado(preRegistro);

    return preRegistro;
  }

  // Enviar recordatorio de partido
  async enviarRecordatorioPartido(partido: any, horasAntes: number) {
    const destinatarios = await this.getJugadoresDelPartido(partido.id);
    
    const titulo = horasAntes === 48 
      ? `⚽ Partido en 2 días - ${partido.equipo_local.nombre}`
      : `⚽ ¡Mañana juegan! - ${partido.equipo_local.nombre}`;

    const fechaFormateada = this.formatearFecha(partido.fecha_hora);
    
    const pushPayload = {
      notification: {
        title: titulo,
        body: `${fechaFormateada} • ${partido.campo.nombre}`,
        image: this.getMapaUrl(partido.campo.coordenadas)
      },
      data: {
        tipo: 'recordatorio_partido',
        partido_id: partido.id,
        horas_antes: horasAntes.toString(),
        deep_link: `gestdeport://partidos/${partido.id}`
      },
      android: {
        priority: horasAntes === 24 ? 'high' : 'normal'
      },
      apns: {
        payload: {
          aps: {
            sound: horasAntes === 24 ? 'reminder_urgent.wav' : 'reminder.wav'
          }
        }
      }
    };

    // Filtrar por preferencias y horario silencio
    const destinatariosActivos = destinatarios.filter(d => 
      d.preferencias.push_partidos && 
      !this.enHorarioSilencio(d.preferencias)
    );

    await this.enviarPushMasivo(destinatariosActivos, pushPayload);

    // Marcar como enviado
    const campo = horasAntes === 48 
      ? 'recordatorio_48h_enviado' 
      : 'recordatorio_24h_enviado';
    
    await this.partidoService.update(partido.id, { [campo]: true });
  }

  // Push masivo
  private async enviarPushMasivo(usuarios: any[], payload: any) {
    const tokens = usuarios
      .map(u => u.fcm_token)
      .filter(t => t);

    if (tokens.length === 0) return;

    // Firebase permite 500 tokens por lote
    const lotes = this.dividirEnLotes(tokens, 500);

    for (const lote of lotes) {
      try {
        await admin.messaging().sendMulticast({
          tokens: lote,
          ...payload
        });
      } catch (error) {
        console.error('Error enviando push:', error);
      }
    }
  }

  // Email de apertura de torneo
  private async enviarEmailAperturaTorneo(capitan: any, torneo: any) {
    await this.resend.emails.send({
      from: 'GestDeport <notifications@gestdeport.com>',
      to: capitan.email,
      subject: `🏆 ¡Inscripciones abiertas! ${torneo.nombre}`,
      html: this.renderEmailTemplate('apertura-torneo', {
        nombre_capitan: capitan.nombre,
        torneo,
        link_bases: `${process.env.WEB_URL}/torneos/${torneo.id}/bases`,
        link_preregistro: `${process.env.WEB_URL}/torneos/${torneo.id}/pre-registro`
      })
    });
  }

  private enHorarioSilencio(preferencias: any): boolean {
    if (!preferencias.horario_silencio_inicio || !preferencias.horario_silencio_fin) {
      return false;
    }
    
    const ahora = new Date();
    const hora = ahora.getHours() * 60 + ahora.getMinutes();
    const inicio = this.parseTime(preferencias.horario_silencio_inicio);
    const fin = this.parseTime(preferencias.horario_silencio_fin);
    
    if (inicio <= fin) {
      return hora >= inicio && hora <= fin;
    } else {
      return hora >= inicio || hora <= fin;
    }
  }
}
```

---

## 12. 🚨 Cambios de Último Momento (Sede/Horario)

### 12.1 Escenarios de Cambio Crítico

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🚨 TIPOS DE CAMBIOS CRÍTICOS                                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  CAMBIO DE SEDE                                                         │
│  ├── Campo no disponible (mantenimiento, clima, conflicto)             │
│  ├── Problemas de seguridad                                            │
│  └── Error de programación                                              │
│                                                                          │
│  CAMBIO DE HORARIO                                                      │
│  ├── Partido anterior se extendió                                      │
│  ├── Problemas climáticos (lluvia, calor extremo)                      │
│  ├── Retraso de árbitros                                               │
│  └── Solicitud de ambos equipos                                        │
│                                                                          │
│  CANCELACIÓN/SUSPENSIÓN                                                 │
│  ├── Clima extremo                                                      │
│  ├── Emergencia en el campo                                            │
│  └── Falta de árbitros disponibles                                     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 12.2 Flujo de Cambio de Último Momento

```mermaid
flowchart TD
    A[Organizador detecta problema] --> B{Tipo de cambio}
    
    B -->|Cambio de sede| C[Seleccionar nueva sede]
    B -->|Cambio de horario| D[Seleccionar nuevo horario]
    B -->|Cancelar/Suspender| E[Confirmar cancelación]
    
    C --> F[Validar disponibilidad de sede]
    D --> G[Validar disponibilidad de horario]
    E --> H[Seleccionar motivo]
    
    F --> I{¿Sede disponible?}
    G --> J{¿Horario válido?}
    H --> K[Confirmar acción]
    
    I -->|No| L[Buscar alternativas]
    I -->|Sí| M[Confirmar cambio]
    J -->|No| L
    J -->|Sí| M
    
    L --> M
    K --> N[Partido suspendido/cancelado]
    
    M --> O[NOTIFICACIÓN INMEDIATA]
    N --> O
    
    O --> P[Push CRÍTICO a todos]
    O --> Q[Email inmediato]
    O --> R[SMS opcional]
    O --> S[WhatsApp opcional]
    
    P & Q & R & S --> T[Confirmación de lectura]
    T --> U{¿Todos notificados?}
    U -->|No| V[Reintentar canales]
    U -->|Sí| W[Log completo]
```

### 12.3 Prioridad de Notificación según Tiempo

| Tiempo antes del partido | Prioridad | Canales | Acciones |
|--------------------------|-----------|---------|----------|
| **< 2 horas** | 🔴 CRÍTICA | Push + SMS + Llamada | Ignorar horario silencio |
| **2-6 horas** | 🔴 CRÍTICA | Push + Email + SMS | Ignorar horario silencio |
| **6-24 horas** | 🟠 ALTA | Push + Email | Ignorar horario silencio |
| **24-48 horas** | 🟡 MEDIA | Push + Email | Respetar preferencias |
| **> 48 horas** | 🟢 NORMAL | Push + Email | Respetar preferencias |

### 12.4 Contenido de Notificación de Cambio de Sede

#### Push Notification (Crítica)

```yaml
titulo: "🚨 CAMBIO DE SEDE - Partido HOY"
cuerpo: "Tu partido se movió a Campo Olímpico"
prioridad: "critical"
sonido: "alarm.wav"
vibrar: true
led: "#FF0000"
datos:
  tipo: "cambio_critico_sede"
  partido_id: "uuid"
  urgente: true
  deep_link: "gestdeport://partidos/uuid"
expandido:
  - "⚽ Águilas FC vs Tigres FC"
  - "📍 NUEVA SEDE: Campo Olímpico"
  - "📍 Av. Insurgentes 500, CDMX"
  - "🕐 Mismo horario: 10:00 AM"
  - "🗺️ [Ver en mapa]"
acciones:
  - id: "ver_mapa"
    titulo: "Cómo llegar"
  - id: "confirmar_visto"
    titulo: "Entendido ✓"
```

#### SMS (< 2 horas antes)

```
🚨 URGENTE GestDeport
Tu partido HOY 10:00 AM cambió de sede.
NUEVA: Campo Olímpico, Av. Insurgentes 500
Ver mapa: gestdep.link/xyz
```

#### Email

```html
Asunto: 🚨 URGENTE: Cambio de sede para tu partido de HOY

─────────────────────────────────────────────────────────────────

⚠️ CAMBIO IMPORTANTE - ACCIÓN REQUERIDA

Hola [Nombre],

Tu partido de hoy ha cambiado de sede.

⚽ PARTIDO:
Águilas FC vs Tigres FC
Copa Coyoacán - Jornada 5

❌ SEDE ANTERIOR:
Campo Azteca
Av. Universidad 1500, Coyoacán

✅ NUEVA SEDE:
Campo Olímpico
Av. Insurgentes 500, Benito Juárez

🕐 HORARIO: Sin cambios - 10:00 AM

📍 MOTIVO: El campo original no está disponible por mantenimiento.

[VER MAPA Y DIRECCIONES]     [CONFIRMAR QUE LO LEÍSTE]

─────────────────────────────────────────────────────────────────

Por favor confirma que recibiste este mensaje.
Es importante que todos los jugadores lleguen a la nueva sede.

─────────────────────────────────────────────────────────────────
```

### 12.5 Contenido de Notificación de Cambio de Horario

#### Push Notification (Crítica)

```yaml
titulo: "🚨 CAMBIO DE HORARIO - Partido HOY"
cuerpo: "Tu partido se movió a las 12:00 PM"
prioridad: "critical"
datos:
  tipo: "cambio_critico_horario"
  partido_id: "uuid"
expandido:
  - "⚽ Águilas FC vs Tigres FC"
  - "❌ Antes: 10:00 AM"
  - "✅ NUEVO: 12:00 PM"
  - "📍 Misma sede: Campo Azteca"
  - "💡 Motivo: Retraso por lluvia"
acciones:
  - id: "agregar_calendario"
    titulo: "Actualizar calendario"
  - id: "confirmar_visto"
    titulo: "Entendido ✓"
```

### 12.6 Contenido de Notificación de Suspensión/Cancelación

#### Push Notification (Crítica)

```yaml
titulo: "🚨 PARTIDO SUSPENDIDO"
cuerpo: "Tu partido de hoy ha sido suspendido"
prioridad: "critical"
sonido: "alert_critical.wav"
datos:
  tipo: "partido_suspendido"
  partido_id: "uuid"
expandido:
  - "⚽ Águilas FC vs Tigres FC"
  - "📅 Fecha original: Hoy 10:00 AM"
  - "⛈️ Motivo: Condiciones climáticas"
  - "📆 Nueva fecha: Por confirmar"
  - "💰 Tu inscripción sigue vigente"
acciones:
  - id: "ver_detalles"
    titulo: "Ver detalles"
```

### 12.7 Pantalla del Organizador - Realizar Cambio

```
┌─────────────────────────────────────────────────────────────┐
│  ←  Modificar Partido                                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ⚠️ ADVERTENCIA                                              │
│  El partido es en menos de 24 horas.                        │
│  Se enviará notificación URGENTE a todos los involucrados.  │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  PARTIDO ACTUAL                                              │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ⚽ Águilas FC vs Tigres FC                                  │
│  📅 Sábado 1 de Marzo, 10:00 AM                             │
│  📍 Campo Azteca, Coyoacán                                  │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  TIPO DE CAMBIO                                              │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ● Cambiar sede                                              │
│  ○ Cambiar horario                                           │
│  ○ Cambiar sede y horario                                    │
│  ○ Suspender partido                                         │
│  ○ Cancelar partido                                          │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  NUEVA SEDE                                                  │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  [Campo Olímpico                                        ▼]  │
│  Av. Insurgentes 500, Benito Juárez                         │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  MOTIVO DEL CAMBIO (obligatorio)                            │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ● Campo no disponible                                       │
│  ○ Problemas climáticos                                      │
│  ○ Conflicto de horarios                                     │
│  ○ Solicitud de equipos                                      │
│  ○ Otro: [                                              ]   │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  NOTIFICACIÓN                                                │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  Se notificará a:                                           │
│  ✅ 24 jugadores (ambos equipos)                            │
│  ✅ 2 árbitros asignados                                    │
│  ✅ 2 capitanes (email adicional)                           │
│                                                              │
│  Canales: Push + Email + SMS (por urgencia)                 │
│                                                              │
│  ─────────────────────────────────────────────────          │
│                                                              │
│       [CANCELAR]        [CONFIRMAR Y NOTIFICAR]             │
│                                                              │
│  ⚠️ Esta acción enviará notificaciones inmediatamente       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 12.8 Confirmación de Lectura

```mermaid
flowchart LR
    A[Notificación enviada] --> B{¿Leída en 30 min?}
    B -->|Sí| C[✅ Confirmado]
    B -->|No| D[Reintento por otro canal]
    
    D --> E{Canal alternativo}
    E -->|SMS| F[Enviar SMS]
    E -->|Llamada| G[Llamada automática]
    E -->|WhatsApp| H[Mensaje WhatsApp]
    
    F & G & H --> I{¿Respuesta?}
    I -->|Sí| C
    I -->|No| J[Escalar a organizador]
    
    J --> K[Organizador contacta manualmente]
```

### 12.9 Tracking de Notificaciones Críticas

```
┌─────────────────────────────────────────────────────────────┐
│  📊 Estado de Notificación - Cambio de Sede                 │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Enviada: Sábado 1 Mar, 07:30 AM                           │
│  Partido: 10:00 AM (en 2h 30min)                           │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  ÁGUILAS FC (12 jugadores)                                   │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ✅ Juan Pérez - Leído 07:31 (Push)                         │
│  ✅ Carlos García - Leído 07:32 (Push)                      │
│  ✅ Miguel López - Leído 07:35 (Email)                      │
│  ⏳ Roberto Sánchez - Push enviado, no leído                │
│     └─ SMS enviado 07:45                                    │
│  ⏳ Pedro Martínez - Push enviado, no leído                 │
│     └─ SMS enviado 07:45                                    │
│  ... ver todos (12)                                         │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  TIGRES FC (11 jugadores)                                    │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ✅ 9 de 11 confirmados                                     │
│  ⏳ 2 pendientes (SMS enviado)                              │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  ÁRBITROS (2)                                                │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ✅ Árbitro Principal - Leído 07:33                         │
│  ✅ Árbitro Asistente - Leído 07:40                         │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  RESUMEN                                                     │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  Total: 25 destinatarios                                    │
│  ✅ Confirmados: 21 (84%)                                   │
│  ⏳ Pendientes: 4 (16%)                                     │
│                                                              │
│  [REENVIAR A PENDIENTES]   [LLAMAR A PENDIENTES]            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 12.10 Reglas de Escalamiento

| Tiempo sin confirmar | Acción automática |
|---------------------|-------------------|
| **15 min** | Reenviar push con mayor prioridad |
| **30 min** | Enviar SMS |
| **45 min** | Enviar WhatsApp |
| **60 min** | Notificar al capitán para contacto manual |
| **90 min** | Alerta al organizador |

### 12.11 Criterios de Aceptación - Cambios Críticos

```gherkin
Feature: Cambios de último momento

  Scenario: Cambio de sede con menos de 2 horas
    Given hay un partido programado en 90 minutos
    When el organizador cambia la sede
    Then se envía push con prioridad CRÍTICA
    And se envía SMS a todos los jugadores
    And se ignora el horario de silencio
    And se registra log de cada notificación

  Scenario: Seguimiento de confirmación de lectura
    Given se envió notificación de cambio crítico
    When pasan 30 minutos sin que un jugador confirme
    Then se envía SMS automático
    And se notifica al capitán del jugador pendiente

  Scenario: Cancelación de partido por clima
    Given hay tormenta eléctrica en la zona del campo
    When el organizador suspende el partido
    Then se notifica a ambos equipos inmediatamente
    And se indica que la nueva fecha será comunicada
    And se mantiene vigente la inscripción del equipo

  Scenario: Jugador confirma recepción de cambio
    Given el jugador recibió notificación de cambio de sede
    When tap en "Entendido ✓"
    Then su estado cambia a "Confirmado"
    And el capitán ve la confirmación actualizada
    And no recibe más reintentos de notificación
```

### 12.12 Especificación Técnica - Cambios Críticos

```typescript
// services/cambio-critico.service.ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class CambioCriticoService {
  
  async procesarCambioSede(partidoId: string, nuevaSedeId: string, motivo: string) {
    const partido = await this.partidoService.findOne(partidoId);
    const horasAntes = this.calcularHorasAntes(partido.fecha_hora);
    
    // Determinar prioridad y canales
    const config = this.getConfigNotificacion(horasAntes);
    
    // Obtener todos los destinatarios
    const destinatarios = await this.getDestinatariosPartido(partidoId);
    
    // Actualizar partido
    await this.partidoService.update(partidoId, {
      campo_id: nuevaSedeId,
      motivo_cambio: motivo,
      fecha_cambio: new Date()
    });
    
    // Enviar notificaciones
    const notificacionId = await this.crearNotificacionCritica({
      tipo: 'cambio_sede',
      partido,
      nuevaSede: await this.campoService.findOne(nuevaSedeId),
      motivo
    });
    
    // Enviar por todos los canales según prioridad
    for (const destinatario of destinatarios) {
      await this.enviarNotificacionCritica(notificacionId, destinatario, config);
    }
    
    // Programar seguimiento
    await this.programarSeguimientoConfirmacion(notificacionId, destinatarios);
    
    return { notificacionId, destinatarios: destinatarios.length };
  }

  private getConfigNotificacion(horasAntes: number) {
    if (horasAntes < 2) {
      return {
        prioridad: 'critical',
        canales: ['push', 'sms', 'whatsapp', 'email'],
        ignorarSilencio: true,
        sonido: 'alarm.wav',
        reintentarCada: 15, // minutos
        escalarA: 60 // minutos
      };
    } else if (horasAntes < 6) {
      return {
        prioridad: 'critical',
        canales: ['push', 'email', 'sms'],
        ignorarSilencio: true,
        sonido: 'alert.wav',
        reintentarCada: 30,
        escalarA: 90
      };
    } else if (horasAntes < 24) {
      return {
        prioridad: 'high',
        canales: ['push', 'email'],
        ignorarSilencio: true,
        sonido: 'notification.wav',
        reintentarCada: 60,
        escalarA: 120
      };
    } else {
      return {
        prioridad: 'normal',
        canales: ['push', 'email'],
        ignorarSilencio: false,
        sonido: 'default',
        reintentarCada: null,
        escalarA: null
      };
    }
  }

  async verificarConfirmaciones(notificacionId: string) {
    const pendientes = await this.prisma.notificacionDestinatario.findMany({
      where: {
        notificacion_id: notificacionId,
        confirmado_at: null
      },
      include: { usuario: true, notificacion: true }
    });

    const notificacion = pendientes[0]?.notificacion;
    if (!notificacion) return;

    const minutosTranscurridos = this.calcularMinutos(notificacion.created_at);
    
    for (const pendiente of pendientes) {
      // Escalar según tiempo
      if (minutosTranscurridos >= 15 && !pendiente.sms_enviado) {
        await this.enviarSMS(pendiente.usuario, notificacion);
        await this.marcarSMSEnviado(pendiente.id);
      }
      
      if (minutosTranscurridos >= 30 && !pendiente.whatsapp_enviado) {
        await this.enviarWhatsApp(pendiente.usuario, notificacion);
        await this.marcarWhatsAppEnviado(pendiente.id);
      }
      
      if (minutosTranscurridos >= 60) {
        // Notificar al capitán
        await this.notificarCapitanJugadorPendiente(pendiente);
      }
      
      if (minutosTranscurridos >= 90) {
        // Escalar al organizador
        await this.escalarOrganizador(notificacion, pendiente);
      }
    }
  }

  async confirmarRecepcion(notificacionId: string, usuarioId: string) {
    await this.prisma.notificacionDestinatario.updateMany({
      where: {
        notificacion_id: notificacionId,
        usuario_id: usuarioId
      },
      data: {
        confirmado_at: new Date()
      }
    });

    // Notificar al capitán del equipo
    const destinatario = await this.prisma.notificacionDestinatario.findFirst({
      where: { notificacion_id: notificacionId, usuario_id: usuarioId },
      include: { usuario: { include: { equipos: true } } }
    });

    if (destinatario) {
      await this.actualizarConteoCapitan(destinatario);
    }
  }
}
```

---

## 13. 👨‍⚖️ Comunicación con Árbitros en Cambios de Último Momento

### 13.1 Escenarios de Comunicación con Árbitros

```
┌─────────────────────────────────────────────────────────────────────────┐
│  👨‍⚖️ ESCENARIOS DE COMUNICACIÓN CON ÁRBITROS                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  CAMBIOS QUE AFECTAN AL ÁRBITRO:                                        │
│  ├── Cambio de sede → Nueva ubicación                                  │
│  ├── Cambio de horario → Nuevo tiempo                                  │
│  ├── Partido suspendido → Liberación de asignación                     │
│  └── Partido cancelado → Compensación según políticas                  │
│                                                                          │
│  CAMBIOS QUE GENERA EL ÁRBITRO:                                         │
│  ├── Árbitro no puede asistir → Buscar reemplazo                       │
│  ├── Árbitro se retrasa → Notificar a equipos                          │
│  └── Emergencia del árbitro → Activar protocolo de reemplazo           │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 13.2 Flujo: Cambio de Sede/Horario → Notificar Árbitros

```mermaid
flowchart TD
    A[Organizador realiza cambio] --> B{Tipo de cambio}
    
    B -->|Cambio sede| C[Notificar nueva ubicación]
    B -->|Cambio horario| D[Notificar nuevo horario]
    B -->|Suspensión| E[Notificar liberación]
    
    C --> F[Push + Email + SMS al árbitro]
    D --> F
    E --> G[Actualizar disponibilidad árbitro]
    
    F --> H{¿Árbitro confirma?}
    H -->|Sí| I[✅ Árbitro confirmado]
    H -->|No en 15 min| J[Escalamiento]
    
    J --> K{¿Puede asistir con cambio?}
    K -->|Sí| I
    K -->|No| L[Iniciar búsqueda de reemplazo]
    
    G --> M[Liberar slot en agenda]
    M --> N[Informar compensación si aplica]
    
    L --> O[Protocolo de reemplazo de árbitro]
```

### 13.3 Flujo: Árbitro No Puede Asistir

```mermaid
flowchart TD
    A[Árbitro indica que no puede asistir] --> B{¿Tiempo antes del partido?}
    
    B -->|> 24 horas| C[Búsqueda normal de reemplazo]
    B -->|12-24 horas| D[Búsqueda urgente]
    B -->|< 12 horas| E[🚨 EMERGENCIA]
    
    C --> F[Notificar árbitros disponibles de la zona]
    D --> G[Notificar árbitros disponibles + zonas adyacentes]
    E --> H[Activar protocolo de emergencia]
    
    F --> I{¿Árbitro acepta?}
    G --> I
    
    I -->|Sí| J[Reasignar partido]
    I -->|No en 2h| K[Expandir búsqueda]
    
    H --> L[Llamar a árbitros de guardia]
    L --> M{¿Árbitro de guardia disponible?}
    M -->|Sí| J
    M -->|No| N[Notificar al organizador]
    
    J --> O[Notificar a equipos nuevo árbitro]
    N --> P[Decidir: retrasar o suspender]
    
    K --> Q[Notificar árbitros de otras zonas]
    Q --> I
```

### 13.4 Notificación al Árbitro - Cambio de Sede

#### Push Notification

```yaml
titulo: "🚨 CAMBIO DE SEDE - Tu partido"
cuerpo: "El partido que arbitrarás cambió de ubicación"
prioridad: "critical"
sonido: "urgent.wav"
datos:
  tipo: "cambio_sede_arbitro"
  partido_id: "uuid"
  deep_link: "gestdeport://arbitro/partidos/uuid"
expandido:
  - "⚽ Águilas FC vs Tigres FC"
  - "📅 Hoy 10:00 AM (sin cambios)"
  - "❌ Antes: Campo Azteca"
  - "✅ NUEVO: Campo Olímpico"
  - "📍 Av. Insurgentes 500"
  - "🗺️ A 15 min de tu ubicación actual"
acciones:
  - id: "confirmar_asistencia"
    titulo: "Puedo asistir ✓"
  - id: "no_puedo"
    titulo: "No puedo asistir"
  - id: "ver_mapa"
    titulo: "Ver mapa"
```

#### Email

```html
Asunto: 🚨 URGENTE: Cambio de sede para partido que arbitrarás HOY

─────────────────────────────────────────────────────────────────

⚠️ CAMBIO DE SEDE - ACCIÓN REQUERIDA

Hola [Nombre del Árbitro],

El partido que tienes asignado hoy ha cambiado de sede.

⚽ PARTIDO:
Águilas FC vs Tigres FC
Copa Coyoacán - Jornada 5
Rol: Árbitro Principal

❌ SEDE ANTERIOR:
Campo Azteca
Av. Universidad 1500, Coyoacán

✅ NUEVA SEDE:
Campo Olímpico
Av. Insurgentes 500, Benito Juárez
[Ver en Google Maps]

🕐 HORARIO: Sin cambios - 10:00 AM
(Te recomendamos llegar 30 min antes)

📍 DISTANCIA: ~15 min desde tu ubicación registrada

─────────────────────────────────────────────────────────────────

POR FAVOR CONFIRMA:

[PUEDO ASISTIR A LA NUEVA SEDE]   [NO PUEDO ASISTIR]

Si no puedes asistir, iniciaremos la búsqueda de un árbitro 
de reemplazo inmediatamente.

─────────────────────────────────────────────────────────────────
```

### 13.5 Notificación al Árbitro - Partido Suspendido

```yaml
titulo: "⏸️ Partido suspendido"
cuerpo: "Tu asignación ha sido cancelada"
prioridad: "high"
datos:
  tipo: "partido_suspendido_arbitro"
  partido_id: "uuid"
expandido:
  - "⚽ Águilas FC vs Tigres FC"
  - "📅 Era: Hoy 10:00 AM"
  - "⛈️ Motivo: Condiciones climáticas"
  - "💰 Compensación: $100 MXN (50% tarifa)"
  - "📆 Nueva fecha: Por confirmar"
```

### 13.6 Pantalla del Árbitro - Solicitud de Reemplazo

```
┌─────────────────────────────────────────────────────────────┐
│  ←  No puedo asistir al partido                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ⚠️ CANCELACIÓN DE ASIGNACIÓN                               │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  PARTIDO ASIGNADO                                           │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ⚽ Águilas FC vs Tigres FC                                  │
│  📅 Sábado 1 de Marzo, 10:00 AM                             │
│  📍 Campo Olímpico, CDMX                                    │
│  💵 Pago: $400 MXN                                          │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  MOTIVO DE CANCELACIÓN                                       │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ○ Enfermedad / Malestar                                     │
│  ● Emergencia familiar                                       │
│  ○ Conflicto de horario                                      │
│  ○ Problema de transporte                                    │
│  ○ Otro: [                                              ]   │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  IMPACTO EN TU PERFIL                                        │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ⚠️ Cancelar con < 24h de anticipación puede afectar       │
│     tu calificación como árbitro.                           │
│                                                              │
│  • Cancelaciones este mes: 1                                │
│  • Límite antes de penalización: 2                          │
│                                                              │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ☑️ Entiendo el impacto en mi perfil                        │
│                                                              │
│       [CANCELAR]        [CONFIRMAR CANCELACIÓN]             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 13.7 Flujo de Búsqueda de Árbitro de Reemplazo

```mermaid
flowchart TD
    A[Árbitro original no disponible] --> B[Sistema inicia búsqueda]
    
    B --> C{Tiempo antes del partido}
    
    C -->|> 24h| D[Prioridad: Normal]
    C -->|12-24h| E[Prioridad: Alta]
    C -->|6-12h| F[Prioridad: Urgente]
    C -->|< 6h| G[Prioridad: Emergencia]
    
    D --> H[Buscar en zona del partido]
    E --> I[Zona + zonas adyacentes]
    F --> J[Toda la ciudad + llamadas]
    G --> K[Árbitros de guardia + toda la ciudad]
    
    H --> L[Enviar solicitud a árbitros disponibles]
    I --> L
    J --> M[Push + SMS + Llamada automática]
    K --> N[Llamada directa a lista de guardia]
    
    L --> O{¿Respuesta en tiempo límite?}
    M --> O
    N --> O
    
    O -->|Acepta| P[Reasignar partido]
    O -->|Nadie acepta| Q{¿Hay tiempo?}
    
    Q -->|Sí| R[Expandir búsqueda]
    Q -->|No| S[Escalar a organizador]
    
    P --> T[Notificar a todos los involucrados]
    S --> U[Decidir: retrasar, jugar sin árbitro oficial, suspender]
    
    R --> L
```

### 13.8 Notificación a Árbitros Disponibles - Solicitud de Reemplazo

#### Push Notification

```yaml
titulo: "🆘 Se necesita árbitro de reemplazo"
cuerpo: "Partido en 3 horas - $400 MXN + bono"
prioridad: "high"
sonido: "opportunity.wav"
datos:
  tipo: "solicitud_reemplazo"
  partido_id: "uuid"
  urgente: true
expandido:
  - "⚽ Águilas FC vs Tigres FC"
  - "📅 HOY 10:00 AM (en 3 horas)"
  - "📍 Campo Olímpico, CDMX Sur"
  - "💵 Pago: $400 + $100 bono urgencia"
  - "🏆 Copa Coyoacán - Fase regular"
  - "⏰ Responde en los próximos 15 min"
acciones:
  - id: "aceptar"
    titulo: "¡Yo puedo! ✓"
  - id: "ver_detalles"
    titulo: "Ver más"
```

### 13.9 Panel del Organizador - Estado de Árbitros

```
┌─────────────────────────────────────────────────────────────┐
│  📊 Estado de Árbitros - Copa Coyoacán                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  PARTIDOS DE HOY (8)                                        │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  09:00 - Campo 1                                            │
│  ─────────────────────────────────────────────────          │
│  Leones vs Pumas                                            │
│  👨‍⚖️ Juan Pérez (Senior) - ✅ Confirmado                    │
│  👨‍⚖️ Carlos López (Junior) - ✅ Confirmado                  │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  10:00 - Campo 1                                            │
│  ─────────────────────────────────────────────────          │
│  Águilas vs Tigres                                          │
│  👨‍⚖️ Roberto García (Senior) - ⚠️ CANCELÓ                   │
│     └─ Motivo: Emergencia familiar                          │
│     └─ 🔄 Buscando reemplazo...                             │
│  👨‍⚖️ Miguel Torres (Junior) - ✅ Confirmado                 │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ 🔄 BÚSQUEDA DE REEMPLAZO EN CURSO                   │    │
│  │                                                      │    │
│  │ Solicitud enviada a 8 árbitros                      │    │
│  │ ⏰ Hace 5 minutos                                   │    │
│  │                                                      │    │
│  │ Respuestas:                                         │    │
│  │ • Ana Martínez (Elite) - ⏳ Sin respuesta           │    │
│  │ • Pedro Sánchez (Senior) - ❌ No disponible        │    │
│  │ • Luis Hernández (Senior) - ⏳ Sin respuesta       │    │
│  │                                                      │    │
│  │ [LLAMAR A ÁRBITROS]  [EXPANDIR BÚSQUEDA]           │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  11:00 - Campo 2                                            │
│  ─────────────────────────────────────────────────          │
│  Halcones vs Osos                                           │
│  👨‍⚖️ Fernando Ruiz (Elite) - ✅ Confirmado                  │
│  👨‍⚖️ Diana Flores (Senior) - ✅ Confirmado                  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 13.10 Notificación a Equipos - Nuevo Árbitro Asignado

```yaml
titulo: "👨‍⚖️ Nuevo árbitro asignado"
cuerpo: "Tu partido será arbitrado por Ana Martínez"
prioridad: "normal"
datos:
  tipo: "nuevo_arbitro"
  partido_id: "uuid"
expandido:
  - "⚽ Tu partido: Águilas FC vs Tigres FC"
  - "👨‍⚖️ Nuevo árbitro: Ana Martínez"
  - "🏆 Nivel: Elite"
  - "⭐ Calificación: 4.8/5"
  - "📅 Horario y sede sin cambios"
```

### 13.11 Árbitro de Guardia

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🚨 SISTEMA DE ÁRBITROS DE GUARDIA                                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ¿QUÉ ES?                                                               │
│  Los árbitros pueden inscribirse como "de guardia" para un día         │
│  específico. Si hay una emergencia, son los primeros en ser llamados.  │
│                                                                          │
│  BENEFICIOS:                                                            │
│  ├── Bono de disponibilidad: $150 MXN/día aunque no arbitren           │
│  ├── Bono por partido de emergencia: +25% sobre tarifa normal          │
│  ├── Prioridad en asignaciones futuras                                 │
│  └── Puntos extra para certificación                                   │
│                                                                          │
│  COMPROMISO:                                                            │
│  ├── Estar disponible de 8 AM a 8 PM                                   │
│  ├── Responder en máximo 10 minutos                                    │
│  ├── Poder llegar a cualquier sede de la zona en 45 min               │
│  └── Máximo 2 cancelaciones por mes                                    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 13.12 Compensación por Cancelación de Partido

| Tiempo antes | Compensación al árbitro | Nota |
|--------------|------------------------|------|
| > 48 horas | 0% | Sin compensación |
| 24-48 horas | 25% de tarifa | Por inconvenientes |
| 12-24 horas | 50% de tarifa | Tiempo perdido |
| < 12 horas | 75% de tarifa | Alta probabilidad de no conseguir otro |
| < 3 horas | 100% de tarifa | Ya estaba en camino |

### 13.13 Criterios de Aceptación - Comunicación con Árbitros

```gherkin
Feature: Comunicación con árbitros en cambios

  Scenario: Árbitro recibe notificación de cambio de sede
    Given hay un partido asignado al árbitro "Juan Pérez"
    When el organizador cambia la sede del partido
    Then el árbitro recibe push con prioridad crítica
    And el push incluye la nueva dirección y mapa
    And el árbitro puede confirmar o indicar que no puede asistir

  Scenario: Árbitro indica que no puede asistir
    Given el árbitro "Juan Pérez" tiene partido en 3 horas
    When indica que no puede asistir por emergencia
    Then se inicia búsqueda de reemplazo con prioridad URGENTE
    And se notifica a árbitros de la zona
    And se registra el motivo de cancelación

  Scenario: Búsqueda de reemplazo exitosa
    Given se está buscando árbitro de reemplazo
    When "Ana Martínez" acepta la solicitud
    Then se reasigna el partido a Ana
    And se notifica a ambos equipos del cambio
    And el árbitro original recibe confirmación

  Scenario: Activar árbitro de guardia
    Given no hay árbitros disponibles para reemplazo
    And el partido es en menos de 2 horas
    When se activa el protocolo de emergencia
    Then se llama automáticamente a árbitros de guardia
    And se ofrece bono de emergencia (+25%)
```

### 13.14 Especificación Técnica - Reemplazo de Árbitro

```typescript
// services/arbitro-reemplazo.service.ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class ArbitroReemplazoService {
  
  async iniciarBusquedaReemplazo(partidoId: string, arbitroOriginalId: string, motivo: string) {
    const partido = await this.partidoService.findOne(partidoId);
    const horasAntes = this.calcularHorasAntes(partido.fecha_hora);
    
    // Registrar cancelación del árbitro original
    await this.registrarCancelacionArbitro(arbitroOriginalId, partidoId, motivo, horasAntes);
    
    // Determinar prioridad y alcance de búsqueda
    const config = this.getConfigBusqueda(horasAntes);
    
    // Crear solicitud de reemplazo
    const solicitud = await this.prisma.solicitudReemplazo.create({
      data: {
        partido_id: partidoId,
        arbitro_original_id: arbitroOriginalId,
        motivo,
        prioridad: config.prioridad,
        bono_urgencia: config.bono,
        estado: 'activa',
        expira_at: new Date(Date.now() + config.tiempoLimite * 60 * 1000)
      }
    });
    
    // Buscar árbitros disponibles
    const arbitrosDisponibles = await this.buscarArbitrosDisponibles(
      partido,
      config.alcanceZonas
    );
    
    // Enviar solicitudes
    await this.enviarSolicitudesReemplazo(solicitud, arbitrosDisponibles, config);
    
    // Si es emergencia, activar guardia
    if (config.prioridad === 'emergencia') {
      await this.activarArbitrosGuardia(partido, solicitud);
    }
    
    // Programar escalamiento
    await this.programarEscalamiento(solicitud);
    
    return solicitud;
  }

  private getConfigBusqueda(horasAntes: number) {
    if (horasAntes < 6) {
      return {
        prioridad: 'emergencia',
        alcanceZonas: 'ciudad',
        bono: 0.25, // 25% extra
        tiempoLimite: 30, // minutos para responder
        canales: ['push', 'sms', 'llamada'],
        activarGuardia: true
      };
    } else if (horasAntes < 12) {
      return {
        prioridad: 'urgente',
        alcanceZonas: 'ciudad',
        bono: 0.15,
        tiempoLimite: 60,
        canales: ['push', 'sms'],
        activarGuardia: false
      };
    } else if (horasAntes < 24) {
      return {
        prioridad: 'alta',
        alcanceZonas: 'zonas_adyacentes',
        bono: 0.10,
        tiempoLimite: 120,
        canales: ['push', 'email'],
        activarGuardia: false
      };
    } else {
      return {
        prioridad: 'normal',
        alcanceZonas: 'zona_partido',
        bono: 0,
        tiempoLimite: 240,
        canales: ['push', 'email'],
        activarGuardia: false
      };
    }
  }

  async activarArbitrosGuardia(partido: any, solicitud: any) {
    const fecha = partido.fecha_hora.toISOString().split('T')[0];
    
    // Buscar árbitros de guardia del día
    const arbitrosGuardia = await this.prisma.arbitroGuardia.findMany({
      where: {
        fecha,
        zona_id: partido.campo.zona_id,
        disponible: true
      },
      include: { arbitro: true },
      orderBy: { arbitro: { nivel: 'desc' } }
    });

    for (const guardia of arbitrosGuardia) {
      // Llamada automática
      await this.llamadaAutomatica(guardia.arbitro, partido, solicitud);
      
      // Push con máxima prioridad
      await this.enviarPushEmergencia(guardia.arbitro, partido, solicitud);
    }
  }

  async aceptarReemplazo(solicitudId: string, arbitroId: string) {
    const solicitud = await this.prisma.solicitudReemplazo.findUnique({
      where: { id: solicitudId },
      include: { partido: true }
    });

    if (solicitud.estado !== 'activa') {
      throw new BadRequestException('Esta solicitud ya fue asignada');
    }

    // Asignar nuevo árbitro
    await this.prisma.partidoArbitro.updateMany({
      where: {
        partido_id: solicitud.partido_id,
        arbitro_id: solicitud.arbitro_original_id
      },
      data: {
        arbitro_id: arbitroId,
        es_reemplazo: true,
        bono_aplicado: solicitud.bono_urgencia
      }
    });

    // Cerrar solicitud
    await this.prisma.solicitudReemplazo.update({
      where: { id: solicitudId },
      data: {
        estado: 'asignada',
        arbitro_reemplazo_id: arbitroId,
        asignado_at: new Date()
      }
    });

    // Notificar a todos
    await this.notificarReasignacion(solicitud.partido, arbitroId);
    
    return { success: true };
  }

  private async notificarReasignacion(partido: any, nuevoArbitroId: string) {
    const nuevoArbitro = await this.arbitroService.findOne(nuevoArbitroId);
    
    // Notificar a equipos
    const jugadores = await this.getJugadoresDelPartido(partido.id);
    for (const jugador of jugadores) {
      await this.notificacionService.enviar({
        usuario_id: jugador.id,
        tipo: 'nuevo_arbitro',
        titulo: '👨‍⚖️ Nuevo árbitro asignado',
        cuerpo: `Tu partido será arbitrado por ${nuevoArbitro.nombre}`,
        datos: {
          partido_id: partido.id,
          arbitro_nombre: nuevoArbitro.nombre,
          arbitro_nivel: nuevoArbitro.nivel,
          arbitro_calificacion: nuevoArbitro.calificacion_promedio
        }
      });
    }

    // Notificar al árbitro original
    await this.notificacionService.enviar({
      usuario_id: partido.arbitro_original_id,
      tipo: 'reemplazo_confirmado',
      titulo: '✅ Reemplazo encontrado',
      cuerpo: `${nuevoArbitro.nombre} cubrirá tu partido`,
      datos: { partido_id: partido.id }
    });

    // Confirmar al nuevo árbitro
    await this.notificacionService.enviar({
      usuario_id: nuevoArbitroId,
      tipo: 'asignacion_confirmada',
      titulo: '✅ Asignación confirmada',
      cuerpo: `Has sido asignado a ${partido.equipo_local.nombre} vs ${partido.equipo_visitante.nombre}`,
      datos: { partido_id: partido.id }
    });
  }
}
```

---

## 14. 🔗 Trazabilidad

### 14.1 Documentos Relacionados

| Documento | Relación |
|-----------|----------|
| [RF-003](./RF-003-inscripcion-torneos.md) | Inscripción a torneos |
| [RF-004](./RF-004-registro-arbitros.md) | Registro de árbitros |
| [RF-005](./RF-005-gestion-torneos.md) | Gestión de torneos |
| [RF-006](./RF-006-gestion-partidos.md) | Gestión de partidos |
| [RF-008](./RF-008-certificacion-arbitros.md) | Certificación de árbitros |
| [TC-004](../08-casos-prueba/TC-004-notificaciones.md) | Casos de prueba |
| [ET-001](../07-especificaciones-tecnicas/ET-001-arquitectura-general.md) | Firebase FCM |

### 14.2 Reglas de Negocio Relacionadas

| ID | Regla |
|----|-------|
| RN-NOT-01 | Pre-registro reserva lugar por 72 horas máximo |
| RN-NOT-02 | Recordatorio de partido se envía a 48h y 24h |
| RN-NOT-03 | Respeta horario de silencio del usuario |
| RN-NOT-04 | Push de torneos solo a equipos de la zona |
| RN-NOT-05 | Pre-registro permite continuar con roster incompleto |
| RN-NOT-06 | Confirmación de asistencia visible para capitán |
| RN-NOT-16 | Árbitro debe confirmar en 15 min si puede asistir a cambio de sede |
| RN-NOT-17 | Búsqueda de reemplazo inicia inmediatamente si árbitro cancela |
| RN-NOT-18 | Árbitros de guardia reciben bono de disponibilidad |
| RN-NOT-19 | Bono de urgencia +25% para reemplazos <6 horas |
| RN-NOT-20 | Compensación al árbitro según tiempo de anticipación de cancelación |

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | RF-010-sistema-notificaciones.md |
| **Versión** | v1.0.0 |
| **Última revisión** | 26/02/2026 |
