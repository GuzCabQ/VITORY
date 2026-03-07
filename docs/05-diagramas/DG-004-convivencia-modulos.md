# DG-004: Diagrama de Convivencia entre Módulos

---

## 1. Ecosistema General

```mermaid
graph TB
    subgraph ADMIN["🖥️ WEB ADMINISTRADOR (Control SaaS)"]
        ADM1[Membresías\nMensual / Semestral / Anual]
        ADM2[Pagos SaaS\nStripe / Transferencia]
        ADM3[Control de Acceso\na módulos]
        ADM4[Organizaciones\nClientes]
        ADM5[Reportes Globales\nKPIs del sistema]
    end

    subgraph OPER["🌐 WEB OPERACIÓN (Gestión de torneos)"]
        OP1[Torneos / Ligas]
        OP2[Horarios / Campos]
        OP3[Árbitros / Asignaciones]
        OP4[Clasificaciones]
        OP5[Inscripciones\nde equipos]
        OP6[Notificaciones\na jugadores]
    end

    subgraph APK["📱 APK MÓVIL (Participantes)"]
        MOV1[Jugadores\nPerfil / Equipo]
        MOV2[Capitanes\nRoster / Inscripciones]
        MOV3[Árbitros\nMarcadores]
        MOV4[Notificaciones\nPush]
        MOV5[Clasificaciones\nConsulta]
        MOV6[Pre-registro\na torneos]
    end

    ADM1 --> ADM2
    ADM2 --> ADM3
    ADM3 -->|Habilita acceso| OPER
    ADM4 -->|Administra| OPER

    OP1 -->|Abre torneo| MOV6
    OP1 -->|Genera calendario| MOV1
    OP3 -->|Asigna partido| MOV3
    OP5 -->|Confirma inscripción| MOV2
    OP6 -->|Envía push| MOV4
    OP4 -->|Publica stats| MOV5

    MOV2 -->|Inscribe equipo| OP5
    MOV3 -->|Registra marcador| OP4
    MOV6 -->|Pre-registra interés| OP1
```

---

## 2. Flujo de Activación de una Organización

```mermaid
sequenceDiagram
    actor SA as Super Admin
    participant WA as Web Admin
    participant WO as Web Operación
    participant API as API REST

    SA->>WA: Registra organización
    SA->>WA: Selecciona plan (mensual/semestral/anual)
    SA->>WA: Confirma pago
    WA->>API: Crea organización + membresía activa
    WA->>API: Habilita módulos seleccionados
    API-->>WO: Organización puede iniciar sesión
    WA-->>SA: Confirmación + credenciales enviadas al cliente
```

---

## 3. Flujo Completo de un Torneo

```mermaid
sequenceDiagram
    actor OP as Operador
    actor CAP as Capitán (APK)
    actor JUG as Jugador (APK)
    actor ARB as Árbitro (APK)

    participant WO as Web Operación
    participant APK as APK Móvil
    participant API as API REST

    OP->>WO: Crea torneo (formato, fechas, categoría)
    OP->>WO: Abre pre-registro
    API-->>APK: Push: "Torneo abierto para pre-registro"
    JUG->>APK: Se pre-registra al torneo

    OP->>WO: Abre inscripciones
    API-->>APK: Push: "¡Ya puedes inscribir tu equipo!"
    CAP->>APK: Inscribe equipo + pago
    OP->>WO: Confirma inscripción del equipo

    OP->>WO: Genera calendario de partidos
    API-->>APK: Push: "Tu partido: Viernes 7pm vs Águilas"
    OP->>WO: Asigna árbitro al partido
    API-->>APK: Push (árbitro): "Tienes partido asignado"

    Note over APK: Día del partido
    ARB->>APK: Registra marcador en tiempo real
    ARB->>APK: Confirma resultado final
    API-->>APK: Push (todos): "Resultado: Tigres 21 - Águilas 14"

    WO->>WO: Tabla de posiciones actualizada
    JUG->>APK: Consulta clasificación actualizada
```

---

## 4. Flujo de Notificaciones

```mermaid
flowchart LR
    subgraph ORIGENES["Orígenes de notificaciones"]
        WA[Web Admin\nMembresía por vencer]
        WO[Web Operación\nTorneos / Partidos / Resultados]
        APK_CAP[APK - Capitán\nInvitación a equipo]
        APK_ARB[APK - Árbitro\nResultado registrado]
        SISTEMA[Sistema automático\nRecordatorios]
    end

    subgraph CANAL["Canal"]
        FCM[Firebase Cloud Messaging]
        EMAIL[SendGrid Email]
    end

    subgraph DESTINOS["Destinos"]
        JUG[Jugadores APK]
        CAP[Capitanes APK]
        ARB[Árbitros APK]
        ORG[Operadores Web]
    end

    WA -->|Email| EMAIL
    WO -->|Push| FCM
    WO -->|Email| EMAIL
    APK_CAP -->|Push| FCM
    APK_ARB -->|Push| FCM
    SISTEMA -->|Push + Email| FCM
    SISTEMA -->|Push + Email| EMAIL

    FCM --> JUG
    FCM --> CAP
    FCM --> ARB
    EMAIL --> ORG
    EMAIL --> JUG
```

---

## 5. Mapa de Dependencias entre Módulos

```mermaid
flowchart TD
    subgraph CONTROL["Control (Web Admin)"]
        MEM[Membresía activa]
        PAY_SAAS[Pago SaaS]
        ACCESS[Acceso habilitado]
    end

    subgraph OPERACION["Operación (Web Operación)"]
        TOR[Torneo creado]
        TEAMS_OP[Equipos inscritos]
        CAL[Calendario generado]
        ARB_AS[Árbitro asignado]
        RES[Resultado registrado]
        STAND[Clasificación publicada]
    end

    subgraph PARTICIPACION["Participación (APK)"]
        PREREG[Pre-registro jugador]
        INS[Inscripción equipo]
        PARTIDO[Partido en app]
        MARCAR[Árbitro marca resultado]
        NOTIF[Notificación push recibida]
        CLASP[Consulta clasificación]
    end

    PAY_SAAS --> MEM
    MEM --> ACCESS
    ACCESS --> TOR

    TOR -->|abre pre-registro| PREREG
    PREREG -->|interés confirmado| TOR
    TOR -->|abre inscripciones| INS
    INS --> TEAMS_OP
    TEAMS_OP --> CAL
    CAL --> PARTIDO
    CAL --> ARB_AS
    ARB_AS --> MARCAR
    MARCAR --> RES
    RES --> STAND
    STAND --> CLASP

    TOR -.->|push| NOTIF
    ARB_AS -.->|push| NOTIF
    RES -.->|push| NOTIF
```

---

## 6. Roles y sus Módulos Accesibles

```mermaid
graph LR
    subgraph ROLES["Roles del sistema"]
        SA[Super Admin]
        OP[Operador]
        CAP[Capitán]
        JUG[Jugador]
        ARB[Árbitro]
        PUB[Público]
    end

    subgraph MODULOS["Módulos"]
        WA[Web Admin\nCompleto]
        WO_FULL[Web Operación\nCompleto]
        WO_PUB[Web Operación\nPúblico]
        APK_CAP[APK\nCap + Jugador]
        APK_ARB[APK\nÁrbitro]
    end

    SA --> WA
    SA -.->|Solo lectura| WO_FULL
    OP --> WO_FULL
    PUB --> WO_PUB
    CAP --> APK_CAP
    JUG --> APK_CAP
    ARB --> APK_ARB
```

---

## Referencias

- [ET-007: Clasificación de Módulos y Plataformas](../07-especificaciones-tecnicas/ET-007-modulos-plataforma.md)
- [ET-001: Arquitectura General](../07-especificaciones-tecnicas/ET-001-arquitectura-general.md)

---

| Metadata | Valor |
|----------|-------|
| **Documento** | DG-004-convivencia-modulos.md |
| **Versión** | v1.0.0 |
| **Fecha** | 07/03/2026 |
