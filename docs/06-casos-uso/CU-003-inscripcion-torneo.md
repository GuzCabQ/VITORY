# CU-003: Inscripción a Torneo

---

## Índice del Documento

### Secciones Principales

- [1. 📋 Información General](#1--información-general)
- [2. 📜 Histórico de Cambios](#2--histórico-de-cambios)
- [3. 📖 Introducción del Requerimiento Funcional](#3--introducción-del-requerimiento-funcional)
- [4. 🎯 Objetivo Principal del Requerimiento](#4--objetivo-principal-del-requerimiento)
- [5. 📊 Diagramas del Sistema](#5--diagramas-del-sistema)
  - [5.1 Diagrama de Caso de Uso](#51-diagrama-de-caso-de-uso)
  - [5.2 Diagrama de Secuencia](#52-diagrama-de-secuencia)
  - [5.3 Diagrama de Flujo Principal](#53-diagrama-de-flujo-principal)
  - [5.4 Diagrama de Estado](#54-diagrama-de-estado)
  - [5.5 Diagrama de Actividades (BPMN)](#55-diagrama-de-actividades-bpmn)
  - [5.6 Diagrama de Decisión](#56-diagrama-de-decisión)
  - [5.7 Diagrama de Arquitectura](#57-diagrama-de-arquitectura)
- [6. 👥 Actores Involucrados](#6--actores-involucrados)
- [7. 🔄 Diagrama de Actividades Detallado](#7--diagrama-de-actividades-detallado)
- [8. ✅ Precondiciones](#8--precondiciones)
- [9. 📝 Flujo de Eventos](#9--flujo-de-eventos)
- [10. 🔌 Puntos de Extensión](#10--puntos-de-extensión)
- [11. ⚙️ Requerimientos Especiales](#11--requerimientos-especiales)
- [12. ✔️ Post-Condiciones](#12--post-condiciones)
- [13. 🔍 Validaciones](#13--validaciones)
- [14. ✨ Criterios de Aceptación](#14--criterios-de-aceptación)
- [15. 🔗 Casos de Uso Asociados](#15--casos-de-uso-asociados)
- [16. 📚 Glosario de Términos](#16--glosario-de-términos)
- [17. 🛠️ Notas de Implementación](#17--notas-de-implementación)
- [18. 🔀 Relación con Otros Requerimientos](#18--relación-con-otros-requerimientos)
- [19. 📎 Trazabilidad](#19--trazabilidad)
- [20. 🖼️ Mockups de Interfaz](#20--mockups-de-interfaz)

---

## Significado de Versiones y Etiquetas

| Versión | Etiqueta | Tipo | Descripción |
|---------|----------|------|-------------|
| v1.0.0-alpha | Interno | Alpha | Funcionalidad incompleta, inestable |
| v1.0.0-beta | QA / UAT | Beta | Versión candidata para pruebas funcionales |
| v1.0.0-rc | Pre-producción | Release Candidate | Cambios congelados |
| v1.0.0-MVP | Producción inicial | MVP | Versión mínima funcional |

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **ID** | CU-003 |
| **Nombre** | Inscripción de Equipo a Torneo |
| **Versión** | v1.0.0-beta |
| **Fecha de Creación** | Febrero 2026 |
| **Última Actualización** | 26/02/2026 |
| **Estado** | En revisión |
| **Prioridad** | 🔴 Alta |
| **Complejidad** | 🔴 Alta |
| **Sprint/Iteración** | Sprint 2 |
| **Autor** | Equipo de Análisis |
| **Dependencias** | CU-001, CU-002 |

### Estado del Documento

```
[████████░░░░░░░░░░░░] 40% - En Desarrollo
```

---

## 2. 📜 Histórico de Cambios

| Versión | Fecha | Autor | Descripción del Cambio | Tipo |
|---------|-------|-------|------------------------|------|
| v0.1.0-alpha | 19/02/2026 | Analista | Creación inicial | Nueva |
| v0.2.0-alpha | 23/02/2026 | Analista | Agregados flujos de pago | Mejora |
| v1.0.0-beta | 26/02/2026 | Equipo | Documento completo | Mayor |

---

## 3. 📖 Introducción del Requerimiento Funcional

### 3.1 Contexto del Negocio

El **Sistema GestDeport** permite que equipos formados se inscriban a torneos de Tocho Bandera. La inscripción involucra:

- Verificación de elegibilidad del equipo
- Validación de categoría compatible
- Proceso de pago de cuota
- Selección del roster definitivo para el torneo
- Firma de responsivas digitales

### 3.2 Problema que Resuelve

| Problema Actual | Solución Propuesta |
|-----------------|-------------------|
| Inscripciones informales | Proceso digital estructurado |
| Pagos sin comprobante | Sistema de pagos con recibos |
| Sin control de roster | Roster definitivo por torneo |
| Responsivas en papel | Firmas digitales |
| Categorías mezcladas | Validación automática |

### 3.3 Beneficios Esperados

- ✅ Control total del proceso de inscripción
- ✅ Pagos rastreables con recibos
- ✅ Validación automática de categorías
- ✅ Roster por torneo diferente al general
- ✅ Documentación legal digitalizada

---

## 4. 🎯 Objetivo Principal del Requerimiento

### 4.1 Objetivo General

> **Permitir que capitanes inscriban sus equipos a torneos disponibles, validando elegibilidad, procesando pagos y configurando el roster para la competencia.**

### 4.2 Objetivos Específicos

| # | Objetivo | Métrica de Éxito |
|---|----------|------------------|
| O1 | Validar elegibilidad automáticamente | 100% inscripciones válidas |
| O2 | Procesar pagos de forma segura | 0 fraudes |
| O3 | Permitir selección de roster | 5-12 jugadores por torneo |
| O4 | Generar comprobantes | 100% con recibo |
| O5 | Gestionar responsivas | 100% firmadas |

### 4.3 Alcance

#### Incluido (In Scope)
- ✅ Búsqueda y selección de torneos
- ✅ Validación de categoría
- ✅ Verificación de roster mínimo
- ✅ Proceso de pago (transferencia/tarjeta)
- ✅ Selección de roster para torneo
- ✅ Firma de responsivas digitales
- ✅ Generación de comprobantes

#### Excluido (Out of Scope)
- ❌ Pagos en efectivo (v2.0)
- ❌ Pagos fraccionados (v2.0)
- ❌ Patrocinios y descuentos (v3.0)
- ❌ Lista de espera automática (v2.5)

---

## 5. 📊 Diagramas del Sistema

### 5.1 Diagrama de Caso de Uso

```mermaid
flowchart LR
    subgraph Sistema["🖥️ Sistema GestDeport"]
        UC1((CU-003\nInscribir\nEquipo))
        UC2((Seleccionar\nRoster))
        UC3((Procesar\nPago))
        UC4((Firmar\nResponsiva))
        UC5((Confirmar\nInscripción))
    end

    subgraph Actores["👥 Actores"]
        A1[/"⭐ Capitán"/]
        A2[/"🏦 Pasarela\nPago"/]
        A3[/"📋 Organizador"/]
    end

    A1 -->|"inicia"| UC1
    UC1 -->|"include"| UC2
    UC1 -->|"include"| UC3
    UC1 -->|"include"| UC4
    UC3 -.->|"procesa"| A2
    UC1 -->|"resultado"| UC5
    A3 -.->|"aprueba"| UC5

    style UC1 fill:#4CAF50,color:#fff
    style UC3 fill:#FFC107,color:#000
```

### 5.2 Diagrama de Secuencia

```mermaid
sequenceDiagram
    autonumber
    
    actor C as ⭐ Capitán
    participant W as 🌐 Frontend
    participant API as ⚙️ API REST
    participant VAL as 🔍 Validador
    participant PAY as 🏦 Pasarela
    participant DB as 🗄️ Base Datos
    participant PDF as 📄 PDF Service
    participant N as 📧 Notificaciones

    rect rgb(240, 248, 255)
        Note over C,W: Fase 1: Selección de Torneo
        C->>W: Buscar torneos disponibles
        W->>API: GET /torneos?estado=ABIERTO
        API->>DB: SELECT torneos
        DB-->>API: Lista de torneos
        API-->>W: Torneos disponibles
        C->>W: Selecciona torneo
    end

    rect rgb(255, 248, 240)
        Note over W,VAL: Fase 2: Validación de Elegibilidad
        W->>API: Verificar elegibilidad equipo
        API->>VAL: Validar categoría
        VAL->>DB: ¿Categoría compatible?
        DB-->>VAL: Sí
        VAL->>DB: ¿Roster suficiente?
        DB-->>VAL: Sí (8 jugadores)
        VAL->>DB: ¿Ya inscrito?
        DB-->>VAL: No
        VAL-->>API: ✓ Elegible
        API-->>W: Puede inscribirse
    end

    rect rgb(240, 255, 240)
        Note over C,PAY: Fase 3: Proceso de Pago
        C->>W: Selecciona método de pago
        W->>API: POST /inscripciones/iniciar
        API->>DB: Crear inscripción PENDIENTE
        API->>PAY: Crear intención de pago
        PAY-->>W: URL de pago
        C->>PAY: Completa pago
        PAY->>API: Webhook: pago exitoso
        API->>DB: UPDATE inscripción PAGADO
    end

    rect rgb(255, 240, 245)
        Note over C,DB: Fase 4: Configuración de Roster
        W->>C: Seleccionar roster (5-12)
        C->>W: Selecciona 10 jugadores
        W->>API: POST /inscripciones/:id/roster
        API->>DB: INSERT roster_torneo
    end

    rect rgb(245, 240, 255)
        Note over C,PDF: Fase 5: Responsivas y Confirmación
        W->>C: Firmar responsiva digital
        C->>W: Acepta términos
        W->>API: POST /inscripciones/:id/responsiva
        API->>DB: Guardar firma digital
        API->>PDF: Generar comprobante
        PDF-->>API: PDF generado
        API->>N: Enviar confirmación
        N-->>C: Email con comprobante
        API->>DB: UPDATE estado = CONFIRMADO
        API-->>W: Inscripción completada
    end
```

### 5.3 Diagrama de Flujo Principal

```mermaid
flowchart TD
    START([🚀 INICIO]) --> A[Buscar torneos]
    A --> B{¿Hay torneos\ndisponibles?}
    
    B -->|No| C[Mostrar: Sin torneos abiertos]
    C --> D([FIN])
    
    B -->|Sí| E[Mostrar lista de torneos]
    E --> F[Capitán selecciona torneo]
    F --> G{¿Categoría\ncompatible?}
    
    G -->|No| H[Error: Categoría no aplica]
    H --> E
    
    G -->|Sí| I{¿Roster\nsuficiente?}
    
    I -->|No| J[Error: Necesitas más jugadores]
    J --> K[Ir a invitar jugadores]
    K --> E
    
    I -->|Sí| L{¿Ya inscrito\nen torneo?}
    
    L -->|Sí| M[Error: Ya inscrito]
    M --> E
    
    L -->|No| N[Mostrar detalles del torneo]
    N --> O[Mostrar costo de inscripción]
    O --> P[Seleccionar método de pago]
    P --> Q{¿Pago exitoso?}
    
    Q -->|No| R[Error de pago]
    R --> S{¿Reintentar?}
    S -->|Sí| P
    S -->|No| D
    
    Q -->|Sí| T[Seleccionar roster para torneo]
    T --> U{¿5-12 jugadores?}
    
    U -->|No| V[Ajustar selección]
    V --> T
    
    U -->|Sí| W[Mostrar responsiva]
    W --> X{¿Acepta\ntérminos?}
    
    X -->|No| Y[Cancelar proceso]
    Y --> Z[Reembolso automático]
    Z --> D
    
    X -->|Sí| AA[Guardar firma digital]
    AA --> BB[Generar comprobante PDF]
    BB --> CC[Enviar confirmación]
    CC --> DD[Inscripción completada]
    DD --> EE([🏁 FIN EXITOSO])

    style START fill:#4CAF50,color:#fff
    style EE fill:#4CAF50,color:#fff
    style Q fill:#FFC107,color:#000
```

### 5.4 Diagrama de Estado

```mermaid
stateDiagram-v2
    [*] --> Explorando: Capitán busca torneos

    state Explorando {
        [*] --> ListaTorneos
        ListaTorneos --> TorneoSeleccionado: Selecciona
        TorneoSeleccionado --> ValidandoElegibilidad: Verificar
    }

    ValidandoElegibilidad --> Elegible: Pasa validación
    ValidandoElegibilidad --> NoElegible: Falla validación
    NoElegible --> Explorando: Corregir y reintentar

    Elegible --> IniciandoPago: Continuar

    state IniciandoPago {
        [*] --> SeleccionandoMetodo
        SeleccionandoMetodo --> ProcesandoPago: Confirmar
        ProcesandoPago --> PagoExitoso: Éxito
        ProcesandoPago --> PagoFallido: Error
        PagoFallido --> SeleccionandoMetodo: Reintentar
    }

    PagoExitoso --> ConfigurandoRoster

    state ConfigurandoRoster {
        [*] --> MostrandoJugadores
        MostrandoJugadores --> SeleccionandoJugadores: Marcar
        SeleccionandoJugadores --> RosterCompleto: 5-12 jugadores
        SeleccionandoJugadores --> RosterIncompleto: < 5 jugadores
        RosterIncompleto --> MostrandoJugadores: Agregar más
    }

    RosterCompleto --> FirmandoResponsiva

    state FirmandoResponsiva {
        [*] --> MostrandoTerminos
        MostrandoTerminos --> Aceptado: Firma digital
        MostrandoTerminos --> Rechazado: Cancela
    }

    Rechazado --> Reembolsando
    Reembolsando --> [*]: Proceso cancelado

    Aceptado --> Confirmado
    Confirmado --> [*]: Inscripción exitosa

    style Confirmado fill:#4CAF50,color:#fff
```

### 5.5 Diagrama de Actividades (BPMN)

```mermaid
flowchart TB
    subgraph LANE_CAPITAN["⭐ CAPITÁN"]
        C1([○ Inicio])
        C2[Buscar torneo]
        C3[Seleccionar torneo]
        C4[Elegir método pago]
        C5[Completar pago]
        C6[Seleccionar roster]
        C7[Firmar responsiva]
        C8([◉ Inscrito])
    end

    subgraph LANE_SISTEMA["⚙️ SISTEMA"]
        S1[Mostrar torneos]
        S2{¿Elegible?}
        S3[Mostrar costo]
        S4[Crear inscripción pendiente]
        S5[Validar roster]
        S6[Guardar firma]
        S7[Generar comprobante]
    end

    subgraph LANE_PASARELA["🏦 PASARELA PAGO"]
        P1[Procesar pago]
        P2{¿Exitoso?}
        P3[Webhook confirmación]
    end

    subgraph LANE_ORGANIZADOR["📋 ORGANIZADOR"]
        O1[Recibe notificación]
        O2[Ve nuevo equipo inscrito]
    end

    C1 --> C2 --> S1 --> C3 --> S2
    S2 -->|No| C2
    S2 -->|Sí| S3 --> C4 --> S4 --> C5 --> P1
    P1 --> P2
    P2 -->|No| C4
    P2 -->|Sí| P3 --> C6 --> S5 --> C7 --> S6
    S6 --> S7 --> O1 --> O2 --> C8

    style C1 fill:#4CAF50,color:#fff
    style C8 fill:#4CAF50,color:#fff
```

### 5.6 Diagrama de Decisión

```mermaid
flowchart TD
    subgraph DECISIONES["🔀 Árbol de Decisiones"]
        D1{¿Hay torneos\nabiertos?}
        D1 -->|No| R1[Mostrar calendario futuro]
        D1 -->|Sí| D2{¿Categoría\ncompatible?}
        
        D2 -->|No| R2[Filtrar por otra categoría]
        D2 -->|Sí| D3{¿Roster ≥ 5?}
        
        D3 -->|No| R3[Ir a invitar jugadores]
        D3 -->|Sí| D4{¿Ya inscrito?}
        
        D4 -->|Sí| R4[Ver inscripción existente]
        D4 -->|No| D5{¿Cupos disponibles?}
        
        D5 -->|No| R5[Unirse a lista espera]
        D5 -->|Sí| D6{¿Pago exitoso?}
        
        D6 -->|No| R6[Reintentar o cancelar]
        D6 -->|Sí| D7{¿Roster 5-12?}
        
        D7 -->|No| R7[Ajustar selección]
        D7 -->|Sí| D8{¿Acepta responsiva?}
        
        D8 -->|No| R8[Proceso cancelado + reembolso]
        D8 -->|Sí| R9[✅ Inscripción confirmada]
    end

    style R9 fill:#4CAF50,color:#fff
```

### 5.7 Diagrama de Arquitectura

```mermaid
flowchart TB
    subgraph CLIENTE["📱 CLIENTE"]
        C1[Lista Torneos]
        C2[Detalles Torneo]
        C3[Checkout Pago]
        C4[Selector Roster]
        C5[Firma Digital]
    end

    subgraph GATEWAY["🔐 API GATEWAY"]
        G1[Load Balancer]
        G2[Rate Limiter]
        G3[Auth Middleware]
    end

    subgraph API["⚙️ MICROSERVICIOS"]
        A1[Torneo Service]
        A2[Inscripción Service]
        A3[Pago Service]
        A4[Roster Service]
        A5[PDF Service]
    end

    subgraph EXTERNAL["🌐 EXTERNOS"]
        E1[Stripe/PayPal]
        E2[SendGrid]
        E3[DocuSign]
    end

    subgraph DATA["📦 DATOS"]
        DB1[(PostgreSQL)]
        CACHE[(Redis Cache)]
        S3[(S3 PDFs)]
    end

    C1 & C2 --> G1 --> G2 --> G3
    G3 --> A1 & A2
    C3 --> A3 --> E1
    C4 --> A4
    C5 --> A5 --> E3
    
    A1 & A2 & A3 & A4 --> DB1
    A1 --> CACHE
    A5 --> S3
    A2 --> E2

    style A2 fill:#4CAF50,color:#fff
```

---

## 6. 👥 Actores Involucrados

### 6.1 Actor Principal

| Atributo | Descripción |
|----------|-------------|
| **Nombre** | Capitán del Equipo |
| **Tipo** | Humano, Interno |
| **Descripción** | Jugador responsable que representa al equipo |
| **Responsabilidades** | Iniciar inscripción, pagar, seleccionar roster |
| **Prerrequisito** | Haber completado CU-002 (es capitán de un equipo) |

### 6.2 Actores Secundarios

| Actor | Tipo | Descripción |
|-------|------|-------------|
| 🏦 **Pasarela de Pago** | Sistema Externo | Procesa transacciones (Stripe/PayPal) |
| 📧 **Sistema Notificaciones** | Sistema | Envía confirmaciones por email |
| 📄 **Servicio PDF** | Sistema | Genera comprobantes |
| 📋 **Organizador** | Humano | Aprueba/rechaza inscripciones |

### 6.3 Stakeholders

| Stakeholder | Interés |
|-------------|---------|
| Organizador de Torneos | Control de inscripciones y pagos |
| Tesorero | Seguimiento de ingresos |
| Jugadores | Confirmación de participación |

---

## 7. 🔄 Diagrama de Actividades Detallado

```mermaid
flowchart TD
    subgraph BUSCAR["🔍 Búsqueda de Torneo"]
        B1[Acceder a torneos]
        B2[Filtrar por categoría]
        B3[Filtrar por fecha]
        B4[Filtrar por ubicación]
        B5[Ver detalles]
    end

    subgraph VALIDAR["✓ Validación"]
        V1[Verificar categoría]
        V2[Verificar roster]
        V3[Verificar no duplicado]
        V4[Verificar cupo]
    end

    subgraph PAGAR["💳 Proceso de Pago"]
        P1[Mostrar costo]
        P2[Seleccionar método]
        P3[Ingresar datos]
        P4[Procesar pago]
        P5[Confirmar transacción]
    end

    subgraph ROSTER["👥 Configurar Roster"]
        R1[Mostrar jugadores equipo]
        R2[Seleccionar activos]
        R3[Validar cantidad]
        R4[Asignar números]
        R5[Confirmar roster]
    end

    subgraph FINALIZAR["✅ Finalización"]
        F1[Mostrar responsiva]
        F2[Capturar firma]
        F3[Generar PDF]
        F4[Enviar email]
        F5[Actualizar estado]
    end

    B1 --> B2 --> B3 --> B4 --> B5
    B5 --> V1 --> V2 --> V3 --> V4
    V4 --> P1 --> P2 --> P3 --> P4 --> P5
    P5 --> R1 --> R2 --> R3 --> R4 --> R5
    R5 --> F1 --> F2 --> F3 --> F4 --> F5
```

---

## 8. ✅ Precondiciones

### 8.1 Precondiciones del Sistema

| ID | Precondición | Tipo |
|----|--------------|------|
| PRE-SYS-01 | Sistema operativo | Obligatoria |
| PRE-SYS-02 | Pasarela de pago activa | Obligatoria |
| PRE-SYS-03 | Servicio PDF disponible | Obligatoria |
| PRE-SYS-04 | Al menos un torneo en estado ABIERTO | Obligatoria |

### 8.2 Precondiciones del Usuario

| ID | Precondición | Tipo |
|----|--------------|------|
| PRE-USR-01 | Usuario es capitán de un equipo (CU-002) | Obligatoria |
| PRE-USR-02 | Equipo tiene al menos 5 jugadores | Obligatoria |
| PRE-USR-03 | Equipo no está inscrito en el torneo seleccionado | Obligatoria |
| PRE-USR-04 | Categoría del equipo compatible con torneo | Obligatoria |

### 8.3 Precondiciones del Torneo

| ID | Precondición | Tipo |
|----|--------------|------|
| PRE-TOR-01 | Torneo en estado INSCRIPCIONES_ABIERTAS | Obligatoria |
| PRE-TOR-02 | Torneo tiene cupos disponibles | Obligatoria |
| PRE-TOR-03 | Fecha límite no ha pasado | Obligatoria |

---

## 9. 📝 Flujo de Eventos

### 9.1 Flujo Básico

| Paso | Actor | Acción | Sistema |
|------|-------|--------|---------|
| 1 | Capitán | Accede a "Torneos disponibles" | Muestra lista filtrada |
| 2 | Capitán | Selecciona torneo | Valida elegibilidad |
| 3 | Sistema | - | Verifica categoría compatible |
| 4 | Sistema | - | Verifica roster suficiente |
| 5 | Sistema | - | Verifica cupos disponibles |
| 6 | Sistema | - | Muestra detalles y costo |
| 7 | Capitán | Selecciona método de pago | - |
| 8 | Capitán | Completa datos de pago | - |
| 9 | Pasarela | Procesa transacción | - |
| 10 | Sistema | - | Registra pago exitoso |
| 11 | Sistema | - | Muestra selector de roster |
| 12 | Capitán | Selecciona 5-12 jugadores | - |
| 13 | Sistema | - | Valida cantidad |
| 14 | Sistema | - | Muestra responsiva |
| 15 | Capitán | Lee y acepta términos | - |
| 16 | Capitán | Firma digitalmente | - |
| 17 | Sistema | - | Genera comprobante PDF |
| 18 | Sistema | - | Envía email confirmación |
| 19 | Sistema | - | Inscripción CONFIRMADA |

### 9.2 Flujos Alternos

#### FA-01: Categoría incompatible

| Paso | Descripción |
|------|-------------|
| FA-01.1 | Sistema detecta categoría diferente |
| FA-01.2 | Muestra "Tu equipo es Mixto, torneo es Varonil" |
| FA-01.3 | Sugiere torneos compatibles |

#### FA-02: Roster insuficiente

| Paso | Descripción |
|------|-------------|
| FA-02.1 | Equipo tiene menos de 5 jugadores |
| FA-02.2 | Muestra "Necesitas al menos 5 jugadores" |
| FA-02.3 | Link directo a "Invitar jugadores" |

#### FA-03: Pago rechazado

| Paso | Descripción |
|------|-------------|
| FA-03.1 | Pasarela rechaza transacción |
| FA-03.2 | Muestra motivo (fondos, datos, etc.) |
| FA-03.3 | Ofrece reintentar o cambiar método |

#### FA-04: Torneo sin cupos

| Paso | Descripción |
|------|-------------|
| FA-04.1 | Torneo alcanzó límite de equipos |
| FA-04.2 | Ofrece unirse a lista de espera |
| FA-04.3 | Notifica si hay cancelación |

#### FA-05: Responsiva rechazada

| Paso | Descripción |
|------|-------------|
| FA-05.1 | Capitán no acepta términos |
| FA-05.2 | Proceso se cancela |
| FA-05.3 | Se inicia reembolso automático |

### 9.3 Flujos de Excepción

#### FE-01: Error en pasarela de pago

| Paso | Descripción |
|------|-------------|
| FE-01.1 | Servicio de pago no disponible |
| FE-01.2 | Guardar inscripción como PENDIENTE_PAGO |
| FE-01.3 | Enviar link de pago por email |
| FE-01.4 | Tiempo límite: 24 horas |

---

## 10. 🔌 Puntos de Extensión

| ID | Punto de Extensión | Condición | Versión |
|----|-------------------|-----------|---------|
| PE-01 | Aplicar código de descuento | Usuario tiene código | v2.0 |
| PE-02 | Pago fraccionado | Monto > $2000 | v2.5 |
| PE-03 | Lista de espera automática | Torneo lleno | v2.0 |
| PE-04 | Patrocinio de equipo | Tiene patrocinador | v3.0 |
| PE-05 | Inscripción grupal | Múltiples equipos | v2.5 |

```mermaid
flowchart TB
    CU003[["CU-003\nInscripción\nTorneo"]]
    
    PE01[/"PE-01\nDescuento"/]
    PE02[/"PE-02\nPago Fraccionado"/]
    PE03[/"PE-03\nLista Espera"/]
    PE04[/"PE-04\nPatrocinio"/]
    
    CU003 -.->|"extend"| PE01
    CU003 -.->|"extend"| PE02
    CU003 -.->|"extend"| PE03
    CU003 -.->|"extend"| PE04
    
    style CU003 fill:#4CAF50,color:#fff
```

---

## 11. ⚙️ Requerimientos Especiales

### 11.1 Requerimientos de Seguridad

| ID | Requerimiento | Implementación |
|----|---------------|----------------|
| RS-01 | Datos de pago | No almacenar en BD, usar tokenización |
| RS-02 | Transacciones | PCI DSS compliance |
| RS-03 | Firma digital | Hash SHA-256 + timestamp |
| RS-04 | Comprobantes | Firmados digitalmente |

### 11.2 Requerimientos de Rendimiento

| ID | Requerimiento | Métrica |
|----|---------------|---------|
| RP-01 | Carga de torneos | < 2s |
| RP-02 | Validación elegibilidad | < 1s |
| RP-03 | Proceso de pago | < 30s |
| RP-04 | Generación PDF | < 5s |

### 11.3 Requerimientos de Negocio

| ID | Requerimiento |
|----|---------------|
| RN-01 | Pago obligatorio antes de confirmar |
| RN-02 | Roster mínimo 5, máximo 12 por torneo |
| RN-03 | Un equipo = una inscripción por torneo |
| RN-04 | Responsiva obligatoria |
| RN-05 | Reembolso si cancela antes de 48h del inicio |

---

## 12. ✔️ Post-Condiciones

### 12.1 Post-Condiciones de Éxito

| ID | Post-Condición |
|----|----------------|
| POST-OK-01 | Inscripción creada con estado CONFIRMADO |
| POST-OK-02 | Pago registrado con ID transacción |
| POST-OK-03 | Roster del torneo guardado |
| POST-OK-04 | Responsiva firmada almacenada |
| POST-OK-05 | Comprobante PDF generado |
| POST-OK-06 | Email de confirmación enviado |
| POST-OK-07 | Cupo del torneo actualizado (-1) |
| POST-OK-08 | Equipo visible en lista de participantes |

### 12.2 Post-Condiciones de Fracaso

| ID | Post-Condición |
|----|----------------|
| POST-FAIL-01 | Inscripción en estado CANCELADO o PENDIENTE |
| POST-FAIL-02 | Si hubo pago, reembolso procesado |
| POST-FAIL-03 | Cupo del torneo no afectado |
| POST-FAIL-04 | Error registrado en logs |

---

## 13. 🔍 Validaciones

### 13.1 Validaciones de Elegibilidad

| Validación | Regla | Mensaje Error |
|------------|-------|---------------|
| Categoría | equipo.categoria == torneo.categoria | "Tu equipo no aplica para esta categoría" |
| Roster | equipo.jugadores >= 5 | "Necesitas mínimo 5 jugadores" |
| Duplicado | !inscrito_en(torneo) | "Ya estás inscrito en este torneo" |
| Cupos | torneo.cupos_disponibles > 0 | "Torneo sin cupos disponibles" |
| Fecha | fecha_actual < fecha_limite | "Inscripciones cerradas" |

### 13.2 Validaciones de Pago

| Validación | Regla | Mensaje Error |
|------------|-------|---------------|
| Monto | monto_pagado == costo_inscripcion | "Monto incorrecto" |
| Estado | transaccion.estado == APROBADA | "Pago no procesado" |

### 13.3 Validaciones de Roster

| Validación | Regla | Mensaje Error |
|------------|-------|---------------|
| Cantidad | 5 <= jugadores <= 12 | "Selecciona entre 5 y 12 jugadores" |
| Pertenencia | todos pertenecen al equipo | "Jugador no pertenece al equipo" |
| Verificados | todos verificados | "Todos los jugadores deben estar verificados" |

---

## 14. ✨ Criterios de Aceptación

### 14.1 Criterios Principales

```gherkin
Feature: CU-003 Inscripción a Torneo

  @principal @happy-path
  Scenario: Inscripción exitosa
    Given que soy capitán del equipo "Tigres FC"
    And mi equipo tiene 10 jugadores verificados
    And mi equipo es categoría "Varonil"
    And el torneo "Copa Primavera" acepta equipos "Varonil"
    And el torneo tiene cupos disponibles
    When accedo al torneo "Copa Primavera"
    And pago la inscripción de $1500
    And selecciono 8 jugadores para el roster
    And firmo la responsiva digital
    Then mi equipo aparece como inscrito
    And recibo email con comprobante PDF
    And el torneo tiene un cupo menos
```

```gherkin
  @validacion @categoria
  Scenario: Rechazo por categoría incompatible
    Given que mi equipo "Panteras" es categoría "Femenil"
    And el torneo "Copa Varonil" solo acepta "Varonil"
    When intento ver el torneo "Copa Varonil"
    Then el sistema muestra "Tu equipo no aplica para esta categoría"
    And sugiere torneos femeniles disponibles
```

```gherkin
  @pago @reembolso
  Scenario: Reembolso por cancelación antes de 48h
    Given que pagué inscripción al torneo
    And el torneo inicia en 72 horas
    When cancelo mi inscripción
    Then se procesa reembolso del 100%
    And el cupo se libera
```

### 14.2 Criterios de Roster

```gherkin
  @roster @minimo
  Scenario Outline: Validación de cantidad de roster
    Given que seleccioné <cantidad> jugadores
    When confirmo el roster
    Then el sistema <resultado>

    Examples:
      | cantidad | resultado |
      | 4 | muestra "Mínimo 5 jugadores" |
      | 5 | acepta la selección |
      | 12 | acepta la selección |
      | 13 | muestra "Máximo 12 jugadores" |
```

---

## 15. 🔗 Casos de Uso Asociados

```mermaid
flowchart TB
    CU001[["CU-001\nRegistro Jugador"]]
    CU002[["CU-002\nRegistro Equipo"]]
    CU003[["CU-003\nInscripción Torneo"]]
    CU005[["CU-005\nRegistro Resultado"]]
    
    CU001 -->|"precede"| CU002
    CU002 -->|"precede"| CU003
    CU003 -->|"precede"| CU005
    
    style CU003 fill:#4CAF50,color:#fff
```

| Caso de Uso | Relación | Descripción |
|-------------|----------|-------------|
| CU-001 | Prerrequisito | Jugadores registrados |
| CU-002 | Prerrequisito | Equipo creado con roster |
| CU-005 | Siguiente | Participa en partidos |
| CU-004 | Paralelo | Árbitros disponibles |

---

## 16. 📚 Glosario de Términos

| Término | Definición |
|---------|------------|
| **Inscripción** | Proceso de registro de un equipo en un torneo |
| **Roster de Torneo** | Subconjunto de jugadores que participarán |
| **Responsiva** | Documento legal de aceptación de reglas |
| **Cuota de Inscripción** | Monto a pagar para participar |
| **Lista de Espera** | Cola de equipos si no hay cupos |
| **Reembolso** | Devolución del pago por cancelación |

---

## 17. 🛠️ Notas de Implementación

### 17.1 Endpoints API

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/torneos?estado=ABIERTO` | Listar torneos disponibles |
| GET | `/api/v1/torneos/:id/elegibilidad/:equipoId` | Verificar elegibilidad |
| POST | `/api/v1/inscripciones` | Crear inscripción |
| POST | `/api/v1/inscripciones/:id/pago` | Iniciar pago |
| POST | `/api/v1/inscripciones/:id/roster` | Guardar roster |
| POST | `/api/v1/inscripciones/:id/responsiva` | Firmar responsiva |
| GET | `/api/v1/inscripciones/:id/comprobante` | Descargar PDF |

### 17.2 Modelo de Datos

```sql
CREATE TABLE inscripciones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    torneo_id UUID REFERENCES torneos(id),
    equipo_id UUID REFERENCES equipos(id),
    estado VARCHAR(20) DEFAULT 'PENDIENTE',
    monto_pagado DECIMAL(10,2),
    metodo_pago VARCHAR(20),
    transaccion_id VARCHAR(100),
    fecha_pago TIMESTAMP,
    responsiva_firmada BOOLEAN DEFAULT FALSE,
    firma_hash VARCHAR(64),
    firma_timestamp TIMESTAMP,
    comprobante_url VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(torneo_id, equipo_id)
);

CREATE TABLE roster_torneo (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    inscripcion_id UUID REFERENCES inscripciones(id),
    jugador_id UUID REFERENCES jugadores(id),
    numero_jersey INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(inscripcion_id, jugador_id),
    UNIQUE(inscripcion_id, numero_jersey)
);

CREATE INDEX idx_inscripciones_torneo ON inscripciones(torneo_id);
CREATE INDEX idx_inscripciones_estado ON inscripciones(estado);
```

### 17.3 Webhook de Pago

```typescript
// POST /webhooks/stripe
async function handlePaymentWebhook(event: StripeEvent) {
  if (event.type === 'payment_intent.succeeded') {
    const inscripcionId = event.data.object.metadata.inscripcion_id;
    
    await inscripcionService.updatePaymentStatus(inscripcionId, {
      estado: 'PAGADO',
      transaccion_id: event.data.object.id,
      monto_pagado: event.data.object.amount / 100,
      fecha_pago: new Date()
    });
    
    // Notificar al frontend via WebSocket
    notificationService.emit(`inscripcion:${inscripcionId}`, {
      event: 'PAYMENT_SUCCESS'
    });
  }
}
```

---

## 18. 🔀 Relación con Otros Requerimientos

| Este CU | Relación | Otro Elemento |
|---------|----------|---------------|
| CU-003 | Implementa | RF-003 |
| CU-003 | Aplica | RN-003-01 a RN-003-15 |
| CU-003 | Usa | DG-003 (INSCRIPCION) |
| CU-003 | Requiere | CU-001, CU-002 |
| CU-003 | Precede | CU-005 |

### Matriz de Trazabilidad

| Requisito | CU | RN | DG | Pruebas |
|-----------|----|----|-----|---------|
| Buscar torneos | CU-003.1 | - | DG-001 | TC-003-01 |
| Validar elegibilidad | CU-003.2 | RN-003-01,02,03 | - | TC-003-02 |
| Procesar pago | CU-003.3 | RN-003-10,11 | DG-003 | TC-003-03 |
| Configurar roster | CU-003.4 | RN-003-05,06 | DG-003 | TC-003-04 |
| Firmar responsiva | CU-003.5 | RN-003-12 | - | TC-003-05 |

---

## 19. 📎 Trazabilidad

| Elemento | Referencia | Enlace |
|----------|------------|--------|
| Requerimiento Funcional | RF-003 | [Ver RF-003](../03-requerimientos/RF-003-inscripcion-torneo.md) |
| Reglas de Negocio | RN-003-XX | [Ver Reglas](../04-reglas-negocio/reglas-negocio.md#3-reglas-de-inscripción-rn-003-xx) |
| Diagrama ER | INSCRIPCION | [Ver DG-003](../05-diagramas/DG-003-entidad-relacion.md) |
| Diagrama Flujo | Inscripción | [Ver DG-002](../05-diagramas/DG-002-flujo-inscripcion.md) |
| CU Anterior | CU-002 | [Ver CU-002](./CU-002-registro-equipo.md) |
| CU Siguiente | CU-005 | [Ver CU-005](./CU-005-registro-resultado.md) |

---

## 20. 🖼️ Mockups de Interfaz

### 20.1 Lista de Torneos

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 GESTDEPORT                                 Mi Equipo: Tigres FC    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  TORNEOS DISPONIBLES                          [🔍 Buscar]               │
│                                                                          │
│  Filtros: [Todos ▼] [Varonil ✓] [CDMX ▼] [Mar 2026 ▼]                  │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │ 🏆 COPA PRIMAVERA 2026                                            │ │
│  │ 📍 Campo Norte, CDMX     📅 15 Mar - 30 Abr     💰 $1,500         │ │
│  │ 🏷️ Varonil               👥 12/16 equipos       ⏰ Cierra: 10 Mar │ │
│  │                                                                    │ │
│  │ ✅ Tu equipo puede inscribirse                    [VER DETALLES]  │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │ 🏆 LIGA DOMINICAL                                                 │ │
│  │ 📍 Deportivo Sur, CDMX   📅 01 Abr - 30 Jun     💰 $2,000         │ │
│  │ 🏷️ Mixto                 👥 8/12 equipos        ⏰ Cierra: 25 Mar │ │
│  │                                                                    │ │
│  │ ❌ Categoría incompatible (tu equipo es Varonil)  [VER TORNEOS]   │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 20.2 Proceso de Pago

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 GESTDEPORT                           Inscripción: Copa Primavera    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Paso 1: Elegibilidad ✓    Paso 2: PAGO    Paso 3: Roster        │   │
│  │ [=========◉===============================]                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│                         💳 PAGO DE INSCRIPCIÓN                          │
│                                                                          │
│  ┌─────────────────────────┐  ┌─────────────────────────┐              │
│  │                         │  │ RESUMEN                 │              │
│  │  ○ Tarjeta de crédito  │  │                         │              │
│  │  ● Tarjeta de débito   │  │ Inscripción Copa        │              │
│  │  ○ Transferencia SPEI  │  │ Primavera 2026          │              │
│  │                         │  │                         │              │
│  └─────────────────────────┘  │ Equipo: Tigres FC      │              │
│                               │                         │              │
│  Número de tarjeta            │ Subtotal:    $1,500.00 │              │
│  ┌─────────────────────────┐  │ Comisión:       $45.00 │              │
│  │ 4242 4242 4242 4242     │  │ ──────────────────────  │              │
│  └─────────────────────────┘  │ TOTAL:       $1,545.00 │              │
│                               │                         │              │
│  Vencimiento     CVV         │                         │              │
│  ┌───────┐       ┌────┐      │                         │              │
│  │ 12/28 │       │ *** │     │                         │              │
│  └───────┘       └────┘      └─────────────────────────┘              │
│                                                                          │
│  🔒 Pago seguro procesado por Stripe                                    │
│                                                                          │
│          [← VOLVER]                    [PAGAR $1,545.00 →]              │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 20.3 Selector de Roster

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 GESTDEPORT                           Inscripción: Copa Primavera    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Paso 1: Elegibilidad ✓   Paso 2: Pago ✓   Paso 3: ROSTER        │   │
│  │ [==========================================◉================]    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│                    👥 SELECCIONA TU ROSTER (8/12 seleccionados)        │
│                                                                          │
│  ⚠️ Mínimo 5 jugadores, máximo 12                                      │
│                                                                          │
│  │ ☑ │ #  │ Jugador              │ Posición  │ Estado      │           │
│  ├───┼────┼──────────────────────┼───────────┼─────────────┤           │
│  │ ☑ │ 10 │ ⭐ Juan Pérez        │ QB        │ ✓ Verificado │           │
│  │ ☑ │  7 │ Carlos López         │ Receptor  │ ✓ Verificado │           │
│  │ ☑ │ 21 │ Miguel Torres        │ Receptor  │ ✓ Verificado │           │
│  │ ☑ │ 55 │ Roberto Díaz         │ Línea     │ ✓ Verificado │           │
│  │ ☑ │  3 │ Luis Ramírez         │ Rusher    │ ✓ Verificado │           │
│  │ ☑ │ 88 │ Pedro Sánchez        │ Receptor  │ ✓ Verificado │           │
│  │ ☑ │ 12 │ Ana García           │ QB        │ ✓ Verificado │           │
│  │ ☑ │ 99 │ María López          │ Receptor  │ ✓ Verificado │           │
│  │ ☐ │ 45 │ Fernando Ruiz        │ Línea     │ ⚠ Pendiente  │           │
│  │ ☐ │ 33 │ Sofía Hernández      │ Rusher    │ ✓ Verificado │           │
│                                                                          │
│  ⚠️ Fernando Ruiz tiene verificación pendiente                          │
│                                                                          │
│          [← VOLVER]                    [CONTINUAR →]                    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | CU-003-inscripcion-torneo.md |
| **Versión** | v1.0.0-beta |
| **Última revisión** | 26/02/2026 |
