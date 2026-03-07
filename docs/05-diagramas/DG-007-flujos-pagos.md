# DG-007: Flujos del Módulo de Pagos

---

## 1. Los Tres Tipos de Pago y su Relación

```mermaid
flowchart LR
    subgraph PAGADORES["Pagadores"]
        CAP["👤 Capitán\n(APK Móvil)"]
        ORG_P["🏢 Organización\n(Web Operación)"]
    end

    subgraph TIPOS["Tipos de Pago"]
        T1["TIPO 1\nMembresía SaaS\nMensual/Semestral/Anual"]
        T2["TIPO 2\nInscripción\nTorneo / Liga"]
        T3["TIPO 3\nArbitraje\nPor partido"]
    end

    subgraph RECEPTORES["Receptores"]
        ADM["⚙️ Sistema\nWeb Admin"]
        ORG_R["🏢 Organización"]
        ARB["🦺 Árbitro"]
    end

    ORG_P -->|"$499-$4,499/periodo"| T1
    CAP -->|"$XXX por torneo/liga"| T2
    CAP -->|"$XX por partido\n(Modelo B)"| T3
    ORG_P -->|"Fondo inscripción\n(Modelo A)"| T3

    T1 --> ADM
    T2 --> ORG_R
    T3 -->|"Neto (tarifa - comisión)"| ARB
    T3 -->|"Comisión (10%)"| ADM
```

---

## 2. Flujo Tipo 1 — Membresía SaaS

```mermaid
stateDiagram-v2
    [*] --> NUEVA_ORG : SUPER_ADMIN crea organización

    NUEVA_ORG --> PAGO_INICIAL : Selecciona plan\nRegistra pago

    PAGO_INICIAL --> ACTIVA : Pago confirmado\n(tarjeta/SPEI/OXXO)

    ACTIVA --> AVISO_15D : 15 días antes del vencimiento\nNB-MB01 → Email

    AVISO_15D --> AVISO_7D : Sin renovación\n7 días antes\nNB-MB02 → Email + In-App

    AVISO_7D --> AVISO_3D : Sin renovación\n3 días antes\nNB-MB03 → Urgente

    AVISO_3D --> ACTIVA : ORG_ADMIN renueva\nNB-MB04 → Confirmación

    AVISO_3D --> GRACE_PERIOD : Vence sin pago\nModo solo lectura

    ACTIVA --> ACTIVA : Renovación automática\n(si tiene tarjeta guardada)

    GRACE_PERIOD --> ACTIVA : Paga en 3 días\nNB-MB06 → Acceso restaurado

    GRACE_PERIOD --> SUSPENDIDA : Sin pago en 3 días\nNB-MB05 → Acceso bloqueado

    SUSPENDIDA --> ACTIVA : ORG_ADMIN paga\nNB-MB06 → Acceso restaurado

    SUSPENDIDA --> CANCELADA : 30 días suspendida\nsin renovación

    CANCELADA --> [*]
```

---

## 3. Flujo Tipo 2 — Pago de Inscripción (APK)

```mermaid
flowchart TD
    A([Capitán selecciona torneo]) --> B{¿Equipo elegible?}
    B -->|No| C[Error elegibilidad\nRoster incompleto / Categoría]
    B -->|Sí| D[Pantalla de inscripción\nResumen del pago]

    D --> E{¿Hay cupo?}
    E -->|No| F[Lista de espera]
    E -->|Sí| G{Selecciona método}

    G -->|Tarjeta| H[Stripe Elements\nen APK]
    G -->|OXXO| I[Genera referencia\nválida 72h]
    G -->|SPEI| J[Genera CLABE\nválida 24h]

    H --> K{¿Pago aprobado?}
    K -->|Rechazado| L[Error tarjeta\nReintentar o cambiar método]
    K -->|Aprobado| M

    I --> N[Capitán paga en OXXO]
    N --> O{Webhook recibido?}
    O -->|Sí dentro de 72h| M
    O -->|No — vence| P[Referencia expirada\nGenerar nueva]

    J --> Q[Capitán hace transferencia]
    Q --> R{Webhook recibido?}
    R -->|Sí dentro de 24h| M
    R -->|No — vence| S[CLABE expirada\nGenerar nueva]

    M([Pago confirmado]) --> T[Inscripción → INSCRITO]
    T --> U[Genera comprobante PDF\nFolio PAY-2026-XXXXX]
    T --> V[Notificaciones automáticas]

    V --> V1[Push APK:\n¡Tu equipo está inscrito!]
    V --> V2[Email: comprobante]
    V --> V3[In-App Web Op.:\nNuevo pago recibido]
```

---

## 4. Escalación de Morosidades — Tipo 2

```mermaid
flowchart TD
    A[Inscripción PENDIENTE_PAGO\nFecha límite definida] --> B{¿Pagó?}

    B -->|Sí| C([✅ Inscripción confirmada])

    B -->|Vence| D[Día 0 — Vencimiento]

    D --> E[Día +1\nNB-MO01: Email aviso ⚠️\n+ In-App a ORG_ADMIN]

    E --> F{¿Pagó?}
    F -->|Sí| G([✅ Morosidad resuelta — NB-MO05])

    F -->|No| H[Día +4\nNB-MO02: Email urgente 🔴\n+ Push urgente al capitán]

    H --> I{¿Pagó?}
    I -->|Sí| G

    I -->|No| J[Día +8\nNB-MO03: Email crítico 🚨\nAviso exclusión inminente]

    J --> K{¿Pagó?}
    K -->|Sí| G

    K -->|No| L[Día +10\nNB-MO04: Exclusión automática 🚫]

    L --> M[Inscripción → CANCELADO\nCupo liberado\nEmail + Push al capitán]
    M --> N{Paga después\nde exclusión}
    N -->|Sí + ORG_ADMIN aprueba| O[Reingreso manual\nSi hay cupo disponible]
    N -->|No| P([Caso cerrado])

    style D fill:#fff3e0
    style H fill:#ffebee
    style J fill:#ff8f00,color:#fff
    style L fill:#b71c1c,color:#fff
    style G fill:#e8f5e9
```

---

## 5. Flujo Tipo 3 — Arbitraje por Partido

```mermaid
flowchart TD
    subgraph CONFIG["Organizador configura torneo"]
        C1{Modelo elegido}
        C1 -->|A| MA[Incluido en inscripción\nFondo arbitraje separado]
        C1 -->|B| MB[Por partido — split equipos]
        C1 -->|C| MC[Organización absorbe]
    end

    subgraph MODELO_A["Modelo A — Flujo"]
        MA --> A1[Capitán paga inscripción total\nincluyendo arbitraje]
        A1 --> A2[Sistema separa:\nFondo torneo + Fondo arbitraje]
        A2 --> A3[Al confirmar resultado\nárbitro recibe su parte]
    end

    subgraph MODELO_B["Modelo B — Flujo"]
        MB --> B1[24h antes del partido\nPush a ambos capitanes\nPago de arbitraje requerido]
        B1 --> B2[Capitán local paga 50%\nCapitán visitante paga 50%]
        B2 --> B3{¿Ambos pagaron?}
        B3 -->|Sí| B4[Partido puede iniciar\nÁrbitro notificado]
        B3 -->|No 30 min antes| B5[Alerta urgente\nNB-OP06 → Web Operación]
        B5 --> B6{Decisión operador}
        B6 -->|Permite partido| B4
        B6 -->|Suspende| B7[Partido suspendido\nReembolso 100% al equipo que sí pagó]
    end

    subgraph LIQUIDACION["Liquidación al Árbitro"]
        A3 --> LIQ
        B4 --> LIQ[Partido finalizado\nResultado confirmado]
        LIQ --> L1[Calcular pago neto\nTarifa − comisión 10%]
        L1 --> L2{Método liquidación}
        L2 -->|SPEI automático| L3[Transferencia a CLABE del árbitro]
        L2 -->|Efectivo manual| L4[Operador registra pago\ncomo pagado en efectivo]
        L3 & L4 --> L5[Push al árbitro APK:\nPago de $XXX recibido]
        L3 & L4 --> L6[Registro en arbitraje_liquidaciones]
    end
```

---

## 6. Flujo Completo: Pago + Notificaciones integradas

```mermaid
sequenceDiagram
    actor CAP as Capitán (APK)
    participant APK as App Móvil
    participant API as API REST
    participant STRIPE as Stripe
    participant DB as PostgreSQL
    participant NOTIF as Motor Notif. (RF-012)
    participant FCM as Firebase Push
    participant MAIL as SendGrid Email
    actor OP as Operador (Web Op.)
    actor ADM as ORG_ADMIN (Web Op.)

    Note over CAP,MAIL: ESCENARIO: Inscripción con tarjeta
    CAP->>APK: Confirma inscripción + selecciona tarjeta
    APK->>STRIPE: Crea payment_intent
    STRIPE-->>APK: client_secret
    APK->>STRIPE: Confirma con datos tarjeta
    STRIPE-->>API: Webhook: payment_intent.succeeded
    API->>DB: UPDATE inscripcion → INSCRITO
    API->>DB: INSERT payment (COMPLETADO, folio generado)

    par Notif. Sistema A
        API->>NOTIF: PAGO_CONFIRMADO + usuario_id=capitán
        NOTIF->>FCM: Push: "🎉 ¡Tigres FC inscrito en Copa Verano!"
        FCM-->>CAP: 📲 Notificación push
        NOTIF->>MAIL: Email: comprobante PAY-2026-00123
        MAIL-->>CAP: 📧 Email con PDF comprobante
    and Notif. Sistema B
        API->>NOTIF: NUEVO_PAGO_RECIBIDO + org_id
        NOTIF->>OP: In-App: "💰 Tigres FC — $1,200 recibidos"
    end

    Note over CAP,MAIL: 6 DÍAS DESPUÉS — Equipo Rayos no ha pagado
    DB->>API: Cron job detecta morosidad día+1
    API->>NOTIF: MOROSIDAD_DIA1 + equipo_id=Rayos
    NOTIF->>MAIL: NB-MO01 → Email ORG_ADMIN ⚠️
    NOTIF->>ADM: In-App: "⚠️ Rayos FC vencido 1 día"

    Note over CAP,MAIL: 3 DÍAS MÁS — Día +4 sin pago
    DB->>API: Cron job morosidad día+4
    API->>NOTIF: MOROSIDAD_DIA4 + equipo_id=Rayos
    NOTIF->>MAIL: NB-MO02 → Email urgente ORG_ADMIN 🔴
    NOTIF->>FCM: Push urgente al capitán de Rayos
    FCM-->>CAP: 📲 "🔴 Pago vencido — Inscripción en riesgo"
```

---

## 7. Flujo de Reembolso

```mermaid
flowchart TD
    A{Origen del reembolso} -->|Capitán solicita| B[Capitán solicita desde APK]
    A -->|Organizador cancela torneo| C[Org cancela → reembolso automático 100%]
    A -->|Árbitro no se presentó| D[Operador registra incidente]

    B --> E[ORG_ADMIN revisa solicitud en Web Op.]
    E --> F{¿Aplica política?}
    F -->|>7 días antes| G[Aprueba 100%]
    F -->|3-7 días antes| H[Aprueba 50%]
    F -->|<3 días antes| I[Rechaza / 0%]

    C --> G
    D --> G

    G & H --> J{Método de pago original}
    J -->|Tarjeta| K[Stripe: refund automático\n5-10 días hábiles]
    J -->|OXXO| L[Transferencia SPEI manual\n1-2 días hábiles]
    J -->|SPEI| L

    K & L --> M[UPDATE payment → REEMBOLSADO/PARCIAL]
    M --> N[Notificación al capitán]
    N --> N1[Push APK: Tu reembolso de $XXX fue procesado]
    N --> N2[Email: comprobante de reembolso]
    M --> O[In-App Web Op.: Reembolso procesado]
```

---

## 8. Dashboard Financiero Web Operación

```mermaid
flowchart LR
    subgraph DASHBOARD["Panel Financiero — Copa Verano 2026"]
        D1["💰 Ingresos totales\n$14,400 MXN"]
        D2["🕐 Pendientes\n$3,600 MXN (3 equipos)"]
        D3["🚨 Morosidades\n$1,200 MXN (1 equipo >4 días)"]
        D4["🦺 Fondo arbitraje\n$4,800 MXN"]
        D5["💸 Pagado a árbitros\n$2,160 MXN (12 partidos)"]
        D6["⚙️ Comisión plataforma\n$240 MXN"]
    end

    subgraph ACCIONES["Acciones rápidas"]
        A1[Enviar recordatorio\na morosos]
        A2[Exportar reporte\nCSV/Excel]
        A3[Liquidar árbitros\npendientes]
        A4[Ver detalle\npor equipo]
    end

    DASHBOARD --> ACCIONES
```

---

## 9. Integración con Notificaciones — Mapa completo

```mermaid
flowchart TD
    subgraph EVENTOS_PAGO["Eventos del Módulo de Pagos"]
        EP1[Pago inscripción confirmado]
        EP2[Pago rechazado]
        EP3[Pago vencido día+1]
        EP4[Pago vencido día+4]
        EP5[Pago vencido día+8]
        EP6[Equipo excluido]
        EP7[Reembolso procesado]
        EP8[Arbitraje pagado a árbitro]
        EP9[Arbitraje sin pago 30min antes]
        EP10[Membresía vence 15d]
        EP11[Membresía vence 7d]
        EP12[Membresía vence 3d]
        EP13[Membresía suspendida]
        EP14[Membresía renovada]
    end

    subgraph MOTOR["Motor RF-012"]
        SEG[Segmentación]
        PROG[Programación]
        CANAL[Canales]
    end

    subgraph DESTINOS["Destinos y canales"]
        APK_CAP["📱 APK Capitán\n(Push)"]
        APK_ARB["📱 APK Árbitro\n(Push)"]
        WEB_OP["🌐 Web Operación\n(In-App)"]
        EMAIL_CAP["📧 Email Capitán"]
        EMAIL_ADM["📧 Email ORG_ADMIN"]
    end

    EP1 --> SEG
    EP2 --> SEG
    EP3 --> SEG
    EP4 --> SEG
    EP5 --> SEG
    EP6 --> SEG
    EP7 --> SEG
    EP8 --> SEG
    EP9 --> SEG
    EP10 --> SEG
    EP11 --> SEG
    EP12 --> SEG
    EP13 --> SEG
    EP14 --> SEG

    SEG --> PROG --> CANAL

    CANAL --> APK_CAP
    CANAL --> APK_ARB
    CANAL --> WEB_OP
    CANAL --> EMAIL_CAP
    CANAL --> EMAIL_ADM
```

---

## Referencias

- [RF-013: Módulo de Pagos](../03-requerimientos/RF-013-modulo-pagos.md)
- [RF-012: Módulo de Notificaciones](../03-requerimientos/RF-012-modulo-notificaciones-avanzado.md)
- [RF-003: Inscripción a Torneos](../03-requerimientos/RF-003-inscripcion-torneos.md)
- [TC-003: Casos de Prueba Pagos y Reembolsos](../08-casos-prueba/TC-003-pagos-reembolsos.md)
- [RF-004: Registro de Árbitros](../03-requerimientos/RF-004-registro-arbitros.md)

---

| Metadata | Valor |
|----------|-------|
| **Documento** | DG-007-flujos-pagos.md |
| **Versión** | v1.0.0 |
| **Fecha** | 07/03/2026 |
