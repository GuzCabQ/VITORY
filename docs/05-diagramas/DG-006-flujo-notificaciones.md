# DG-006: Flujos del Módulo de Notificaciones

---

## 1. Arquitectura de los Dos Sistemas

```mermaid
flowchart TB
    subgraph SISTEMA_A["📱 SISTEMA A — Notificaciones APK (Participantes)"]
        direction LR
        SA1[Torneos y Ligas\nAperturas, pre-registro]
        SA2[Partidos\nRecordatorios, marcadores]
        SA3[Inscripciones\nConfirmaciones, rechazos]
        SA4[Equipo\nInvitaciones, cambios]
    end

    subgraph SISTEMA_B["🌐 SISTEMA B — Notificaciones Web Operación"]
        direction LR
        SB1[Pagos\nPendientes, vencidos]
        SB2[Morosidades\nAviso / Urgente / Crítico]
        SB3[Aperturas internas\nTorneos, reportes]
        SB4[Membresía\nVencimientos, suspensión]
        SB5[Nuevas ligas\nInvitaciones inter-org]
    end

    subgraph MOTOR["⚙️ MOTOR DE NOTIFICACIONES (compartido)"]
        SEG[Motor de Segmentación\nTorneo · Liga · Rol · Zona · Categoría]
        PROG[Motor de Programación\nInmediata · Programada · Recurrente]
        TMPL[Gestor de Plantillas\nPush · Email · In-App]
        COLA[Cola de Envío\nBull + Redis]
    end

    subgraph CANALES["📤 CANALES"]
        CH1[Push FCM\nAndroid/iOS]
        CH2[Email\nSendGrid]
        CH3[In-App\nCentro notificaciones]
    end

    subgraph TRACKING["📊 TRACKING"]
        TR1[Log de envíos]
        TR2[Estado de entrega]
        TR3[Métricas apertura]
        TR4[Reportes de efectividad]
    end

    SISTEMA_A --> SEG
    SISTEMA_B --> SEG
    SEG --> PROG
    PROG --> TMPL
    TMPL --> COLA
    COLA --> CH1 & CH2 & CH3
    CH1 & CH2 & CH3 --> TRACKING
```

---

## 2. Flujo del Sistema A — Apertura de Torneo/Liga

```mermaid
sequenceDiagram
    actor OP as Operador (Web Op.)
    participant WO as Web Operación
    participant API as API REST
    participant SEG as Motor Segmentación
    participant COLA as Cola (Redis)
    participant FCM as Firebase Push
    participant EMAIL as SendGrid
    actor CAP as Capitán (APK)

    OP->>WO: Publica torneo (Estado: ABIERTO)
    WO->>API: PUT /tournaments/:id/publish
    API->>API: Evento: TORNEO_PUBLICADO
    API->>SEG: Calcular destinatarios
    Note over SEG: Filtra por:\n· Zona geográfica del torneo\n· Categoría del torneo\n· Capitanes con interés previo\n· Equipos activos en zona
    SEG-->>API: Lista: 247 capitanes

    API->>COLA: Encolar notificación\nPrioridad: ALTA\nCanal: Push + Email
    COLA-->>API: Encolado ✓

    Note over COLA: Background Worker procesa

    COLA->>FCM: Batch push 247 dispositivos
    FCM-->>CAP: 🏆 "¡Copa Verano 2026 abierta!"
    COLA->>EMAIL: Batch email 247 capitanes
    EMAIL-->>CAP: Email con detalles completos

    COLA->>API: Log: 247 push, 241 entregadas, 6 fallidas
    API->>WO: Notificación enviada — métricas disponibles
```

---

## 3. Flujo del Sistema B — Escalación de Morosidades

```mermaid
stateDiagram-v2
    [*] --> SIN_PAGO : Inscripción confirmada\nsin pago

    SIN_PAGO --> AVISO : Día 1 vencimiento\nNB-MO01 → Email + In-App\n⚠️ Primer aviso

    AVISO --> URGENTE : Día 4 vencimiento\nNB-MO02 → Email + Push\n🔴 Segundo aviso urgente

    URGENTE --> CRITICO : Día 8 vencimiento\nNB-MO03 → Email\n🚨 Posible exclusión

    CRITICO --> EXCLUIDO : Día 10 vencimiento\nNB-MO04 → Email + In-App\nEquipo excluido del torneo

    AVISO --> PAGADO : Pago recibido
    URGENTE --> PAGADO : Pago recibido
    CRITICO --> PAGADO : Pago recibido
    EXCLUIDO --> PAGADO : Pago recibido\n(reingreso manual)

    PAGADO --> [*] : NB-MO05 → Confirmación\n✅ Morosidad resuelta
```

---

## 4. Flujo del Motor de Segmentación

```mermaid
flowchart TD
    A[Operador configura notificación] --> B[Define segmento]

    B --> C{Dimensión 1\nTorneo/Liga}
    C --> C1[Torneo específico]
    C --> C2[Liga específica]
    C --> C3[Todos los torneos activos]

    B --> D{Dimensión 2\nTipo de liga/categoría}
    D --> D1[Varonil]
    D --> D2[Femenil]
    D --> D3[Mixto]
    D --> D4[Infantil/Juvenil/Veteranos]

    B --> E{Dimensión 3\nRol del destinatario}
    E --> E1[Solo capitanes]
    E --> E2[Capitán + equipo completo]
    E --> E3[Solo árbitros]
    E --> E4[Todos]

    B --> F{Dimensión 4\nZona geográfica}
    F --> F1[Nacional]
    F --> F2[Por zona RF-009]
    F --> F3[Por ciudad]
    F --> F4[Radio de distancia]

    B --> G{Dimensión 5\nEstado de inscripción}
    G --> G1[Solo inscritos]
    G --> G2[Solo pre-registrados]
    G --> G3[No inscritos aún]
    G --> G4[Todos]

    C1 & C2 & C3 --> H[Intersección de dimensiones]
    D1 & D2 & D3 & D4 --> H
    E1 & E2 & E3 & E4 --> H
    F1 & F2 & F3 & F4 --> H
    G1 & G2 & G3 & G4 --> H

    H --> I[Lista de user_ids únicos]
    I --> J{Audiencia\nestimada}
    J -->|= 0| K[⚠️ Sin destinatarios\nBloquear envío]
    J -->|> 0| L[✅ Confirmar y programar]
```

---

## 5. Flujo del Motor de Programación

```mermaid
flowchart TD
    A[Notificación configurada] --> B{Tipo de envío}

    B -->|Inmediata| C[Encolar con prioridad ALTA\nProcesar < 30 segundos]

    B -->|Programada| D[Guardar con timestamp\nfecha y hora exacta]
    D --> E[Cron verifica cada minuto\n¿Hora de envío llegó?]
    E -->|Sí| F{¿Dentro de ventana\nhoraria?}
    F -->|Sí| C
    F -->|No - no urgente| G[Posponer al inicio\nde siguiente ventana]
    F -->|Prioridad CRÍTICA| C

    B -->|Relativa al evento| H[Trigger registrado en BD\nEj: 48h antes del partido]
    H --> I[Cron evalúa triggers\ncada hora]
    I --> J{¿Evento se acerca\nal umbral?}
    J -->|Sí| C
    J -->|No| I

    B -->|Recurrente| K[Job programado\nCron expression]
    K --> L[Ejecuta en horario\ndefinido]
    L --> C

    C --> M[Worker procesa lote]
    M --> N[Envía a FCM / SendGrid / In-App]
    N --> O[Registra en notification_log]
    O --> P[Actualiza métricas]
```

---

## 6. Flujo Completo — Desde Creación Hasta Entrega

```mermaid
sequenceDiagram
    actor OP as Operador
    participant UI as Web Operación UI
    participant API as API REST
    participant DB as PostgreSQL
    participant REDIS as Redis Queue
    participant WORKER as Background Worker
    participant FCM as Firebase
    participant SG as SendGrid
    actor USER as Usuario Final (APK/Email)

    OP->>UI: Nueva notificación
    UI->>UI: Preview en tiempo real
    OP->>UI: Configura segmento
    UI->>API: GET /segment-estimate
    API->>DB: Query usuarios por segmento
    DB-->>API: count: 312 usuarios
    API-->>UI: Audiencia estimada: 312
    OP->>UI: Configura programación y confirma
    UI->>API: POST /org/notifications
    API->>DB: INSERT notification_queue
    DB-->>API: queue_id generado
    API-->>UI: Notificación programada ✓

    Note over REDIS, WORKER: En el horario programado...
    WORKER->>DB: SELECT notificaciones pendientes
    DB-->>WORKER: Notificación lista para enviar
    WORKER->>DB: Resuelve destinatarios del segmento
    DB-->>WORKER: Lista de 312 user_ids + canales
    WORKER->>DB: UPDATE queue status = PROCESANDO

    par Push notifications
        WORKER->>FCM: Batch push (max 500/request)
        FCM-->>USER: 📲 Notificación recibida
        FCM-->>WORKER: delivery_receipts
    and Emails
        WORKER->>SG: Batch email (312 emails)
        SG-->>USER: 📧 Email recibido
        SG-->>WORKER: delivery events webhook
    end

    WORKER->>DB: INSERT notification_log (312 registros)
    WORKER->>DB: UPDATE queue status = ENVIADA
    DB-->>UI: Métricas disponibles en panel
```

---

## 7. Preferencias de Notificación — Flujo de Configuración

```mermaid
flowchart LR
    subgraph APK["APK — Usuario configura preferencias"]
        P1[Ajustes > Notificaciones]
        P2{Tipo de notificación}
        P3[Torneos y ligas\nPush ✅ Email ✅]
        P4[Recordatorios\nPush ✅ Email ❌]
        P5[Resultados\nPush ✅ Email ❌]
        P6[Invitaciones equipo\nPush ✅ Email ✅\n⚠️ No desactivable]
        P7[Cambios de sede\nPush ✅ Email ✅\n⚠️ No desactivable]

        P1 --> P2
        P2 --> P3 & P4 & P5 & P6 & P7
    end

    subgraph ENVIO["Motor — Valida preferencias antes de enviar"]
        V1{¿Usuario tiene\npush habilitado?}
        V2[Enviar push]
        V3{¿Hay email\ncomo respaldo?}
        V4[Enviar email\ncomo respaldo]
        V5[Omitir usuario\npara este canal]

        V1 -->|Sí| V2
        V1 -->|No| V3
        V3 -->|Sí| V4
        V3 -->|No| V5
    end
```

---

## 8. Dashboard de Métricas (Web Operación)

```mermaid
flowchart LR
    subgraph METRICAS["Panel de Métricas de Notificaciones"]
        M1[Total enviadas\neste mes]
        M2[Tasa de entrega\n%]
        M3[Tasa de apertura\n% emails]
        M4[Tasa conversión\npre-reg → inscripción]
        M5[Top 3 notif\nmás abiertas]
        M6[Usuarios sin\npush activo %]
    end

    subgraph FILTROS["Filtros"]
        F1[Por periodo]
        F2[Por torneo]
        F3[Por tipo]
        F4[Por canal]
    end

    F1 & F2 & F3 & F4 --> METRICAS
```

---

## Referencias

- [RF-012: Módulo Avanzado de Notificaciones](../03-requerimientos/RF-012-modulo-notificaciones-avanzado.md)
- [RF-010: Sistema de Notificaciones base](../03-requerimientos/RF-010-sistema-notificaciones.md)
- [RF-009: Clasificación Geográfica](../03-requerimientos/RF-009-clasificacion-geografica.md)
- [RF-011: Roles y Permisos](../03-requerimientos/RF-011-roles-permisos.md)

---

| Metadata | Valor |
|----------|-------|
| **Documento** | DG-006-flujo-notificaciones.md |
| **Versión** | v1.0.0 |
| **Fecha** | 07/03/2026 |
