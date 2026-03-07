# CU-005: Registro de Resultado de Partido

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
| **ID** | CU-005 |
| **Nombre** | Registro de Resultado de Partido |
| **Versión** | v1.0.0-beta |
| **Fecha de Creación** | Febrero 2026 |
| **Última Actualización** | 26/02/2026 |
| **Estado** | En revisión |
| **Prioridad** | 🔴 Alta |
| **Complejidad** | 🟡 Media |
| **Sprint/Iteración** | Sprint 3 |
| **Autor** | Equipo de Análisis |
| **Dependencias** | CU-003, CU-004, CU-006 |

### Estado del Documento

```
[████████░░░░░░░░░░░░] 40% - En Desarrollo
```

---

## 2. 📜 Histórico de Cambios

| Versión | Fecha | Autor | Descripción del Cambio | Tipo |
|---------|-------|-------|------------------------|------|
| v0.1.0-alpha | 20/02/2026 | Analista | Creación inicial | Nueva |
| v0.2.0-alpha | 24/02/2026 | Analista | Estadísticas individuales | Mejora |
| v1.0.0-beta | 26/02/2026 | Equipo | Documento completo | Mayor |

---

## 3. 📖 Introducción del Requerimiento Funcional

### 3.1 Contexto del Negocio

El **Sistema GestDeport** necesita registrar los resultados de los partidos de Tocho Bandera de manera precisa y confiable, incluyendo:

- **Marcador final** de cada equipo
- **Estadísticas individuales** de jugadores
- **Eventos del partido** (touchdowns, intercepciones, etc.)
- **Validación por múltiples actores** (árbitro, capitanes)
- **Actualización automática** de tablas de posiciones

### 3.2 Sistema de Puntuación

| Evento | Puntos |
|--------|--------|
| Touchdown | 6 |
| Conversión (1 pt) | 1 |
| Conversión (2 pts) | 2 |
| Safety | 2 |
| Intercepción devuelta a TD | 6 |

### 3.3 Problema que Resuelve

| Problema Actual | Solución Propuesta |
|-----------------|-------------------|
| Resultados informales | Registro digital oficial |
| Sin estadísticas | Tracking por jugador |
| Discrepancias en marcadores | Validación múltiple |
| Tablas manuales | Cálculo automático |
| Sin historial | Base de datos completa |

### 3.4 Beneficios Esperados

- ✅ Resultados oficiales y verificables
- ✅ Estadísticas detalladas por jugador
- ✅ Tablas actualizadas en tiempo real
- ✅ Historial completo de partidos
- ✅ Transparencia con validación múltiple

---

## 4. 🎯 Objetivo Principal del Requerimiento

### 4.1 Objetivo General

> **Registrar los resultados de los partidos de forma oficial, incluyendo marcador, estadísticas individuales y eventos, con validación de múltiples actores y actualización automática de tablas de posiciones.**

### 4.2 Objetivos Específicos

| # | Objetivo | Métrica de Éxito |
|---|----------|------------------|
| O1 | Registrar marcador final | 100% partidos con resultado |
| O2 | Capturar estadísticas por jugador | Min. 5 stats por partido |
| O3 | Validar por árbitro y capitanes | 3 confirmaciones por partido |
| O4 | Actualizar tablas automáticamente | < 5s post-validación |
| O5 | Permitir resolución de disputas | < 24h tiempo de resolución |

### 4.3 Alcance

#### Incluido (In Scope)
- ✅ Registro de marcador por tiempo
- ✅ Estadísticas individuales (TD, INT, yardas, etc.)
- ✅ Validación por árbitro
- ✅ Confirmación por ambos capitanes
- ✅ Actualización de tabla de posiciones
- ✅ Proceso de disputa de resultado
- ✅ Historial de resultados

#### Excluido (Out of Scope)
- ❌ Video highlights (v2.0)
- ❌ Estadísticas en tiempo real durante partido (v2.5)
- ❌ Play-by-play detallado (v3.0)
- ❌ Integración con streaming (v3.0)

---

## 5. 📊 Diagramas del Sistema

### 5.1 Diagrama de Caso de Uso

```mermaid
flowchart LR
    subgraph Sistema["🖥️ Sistema GestDeport"]
        UC1((CU-005\nRegistrar\nResultado))
        UC2((Ingresar\nEstadísticas))
        UC3((Validar\nResultado))
        UC4((Disputar\nResultado))
        UC5((Actualizar\nTablas))
    end

    subgraph Actores["👥 Actores"]
        A1[/"🎯 Árbitro"/]
        A2[/"⭐ Capitán\nLocal"/]
        A3[/"⭐ Capitán\nVisitante"/]
        A4[/"📋 Organizador"/]
        A5[/"⚙️ Sistema"/]
    end

    A1 -->|"registra"| UC1
    UC1 -->|"include"| UC2
    A1 -->|"valida"| UC3
    A2 -->|"confirma"| UC3
    A3 -->|"confirma"| UC3
    A2 -->|"puede"| UC4
    A3 -->|"puede"| UC4
    A4 -->|"resuelve"| UC4
    A5 -->|"ejecuta"| UC5

    style UC1 fill:#4CAF50,color:#fff
    style UC3 fill:#FFC107,color:#000
    style UC5 fill:#9C27B0,color:#fff
```

### 5.2 Diagrama de Secuencia

```mermaid
sequenceDiagram
    autonumber
    
    actor ARB as 🎯 Árbitro
    actor CL as ⭐ Cap. Local
    actor CV as ⭐ Cap. Visitante
    participant W as 🌐 Frontend
    participant API as ⚙️ API REST
    participant DB as 🗄️ Base Datos
    participant CALC as 📊 Calculadora
    participant N as 📧 Notificaciones

    rect rgb(240, 248, 255)
        Note over ARB,W: Fase 1: Registro Inicial
        Note right of ARB: Partido finaliza
        ARB->>W: Accede a registrar resultado
        W->>API: GET /partidos/:id
        API->>DB: SELECT partido con equipos
        DB-->>API: Datos del partido
        API-->>W: Formulario de registro
        ARB->>W: Ingresa marcador final
        ARB->>W: Ingresa estadísticas
    end

    rect rgb(255, 248, 240)
        Note over ARB,DB: Fase 2: Envío del Árbitro
        ARB->>W: Envía resultado
        W->>API: POST /partidos/:id/resultado
        API->>DB: INSERT resultado (PENDIENTE_VALIDACION)
        API->>N: Notificar a capitanes
        N-->>CL: Email: Confirma resultado
        N-->>CV: Email: Confirma resultado
    end

    rect rgb(240, 255, 240)
        Note over CL,DB: Fase 3: Validación Capitanes
        par Capitán Local
            CL->>W: Ve resultado pendiente
            CL->>W: Confirma resultado ✓
            W->>API: PUT /resultados/:id/confirmar
            API->>DB: UPDATE confirmacion_local = true
        and Capitán Visitante
            CV->>W: Ve resultado pendiente
            CV->>W: Confirma resultado ✓
            W->>API: PUT /resultados/:id/confirmar
            API->>DB: UPDATE confirmacion_visitante = true
        end
    end

    rect rgb(255, 240, 245)
        Note over API,CALC: Fase 4: Oficialización
        API->>DB: ¿Todas las confirmaciones?
        DB-->>API: Sí (3/3)
        API->>DB: UPDATE resultado estado = OFICIAL
        API->>CALC: Recalcular tabla de posiciones
        CALC->>DB: UPDATE posiciones
        CALC->>DB: UPDATE estadísticas jugadores
        API->>N: Notificar resultado oficial
    end
```

### 5.3 Diagrama de Flujo Principal

```mermaid
flowchart TD
    START([🚀 INICIO]) --> A[Partido finaliza]
    A --> B[Árbitro accede a registro]
    B --> C[Mostrar formulario]
    C --> D[Ingresar marcador 1er tiempo]
    D --> E[Ingresar marcador 2do tiempo]
    E --> F[Calcular total automático]
    F --> G[Ingresar estadísticas individuales]
    G --> H{¿Datos completos?}
    
    H -->|No| I[Advertencia: faltan datos]
    I --> G
    
    H -->|Sí| J[Árbitro envía resultado]
    J --> K[Estado: PENDIENTE_VALIDACION]
    K --> L[Notificar a capitanes]
    L --> M{¿Capitán local\nconfirma?}
    
    M -->|Disputa| N[Abrir disputa]
    M -->|Confirma| O{¿Capitán visitante\nconfirma?}
    
    O -->|Disputa| N
    O -->|Confirma| P[3/3 confirmaciones]
    P --> Q[Resultado OFICIAL]
    Q --> R[Actualizar tabla posiciones]
    R --> S[Actualizar stats jugadores]
    S --> T[Notificar resultado oficial]
    T --> END1([🏁 FIN EXITOSO])

    N --> U[Organizador revisa]
    U --> V{¿Resolución?}
    V -->|Acepta original| W[Mantener resultado]
    V -->|Modifica| X[Corregir resultado]
    W --> Q
    X --> Q

    style START fill:#4CAF50,color:#fff
    style END1 fill:#4CAF50,color:#fff
```

### 5.4 Diagrama de Estado

```mermaid
stateDiagram-v2
    [*] --> PartidoEnCurso: Partido inicia

    state PartidoEnCurso {
        [*] --> PrimerTiempo
        PrimerTiempo --> MedioTiempo: Termina 1T
        MedioTiempo --> SegundoTiempo: Inicia 2T
        SegundoTiempo --> TiempoExtra: Empate
        SegundoTiempo --> Finalizado: Hay ganador
        TiempoExtra --> Finalizado: Desempate
    }

    Finalizado --> RegistrandoResultado

    state RegistrandoResultado {
        [*] --> Borrador
        Borrador --> PendienteValidacion: Árbitro envía
        PendienteValidacion --> ConfirmadoLocal: Local confirma
        PendienteValidacion --> Disputado: Local disputa
        ConfirmadoLocal --> ConfirmadoAmbos: Visitante confirma
        ConfirmadoLocal --> Disputado: Visitante disputa
        Disputado --> EnRevision: Organizador analiza
        EnRevision --> ConfirmadoAmbos: Se resuelve
    }

    ConfirmadoAmbos --> ResultadoOficial

    state ResultadoOficial {
        [*] --> ActualizandoTabla
        ActualizandoTabla --> ActualizandoStats
        ActualizandoStats --> Notificando
        Notificando --> Completado
    }

    Completado --> [*]

    style ResultadoOficial fill:#4CAF50,color:#fff
```

### 5.5 Diagrama de Actividades (BPMN)

```mermaid
flowchart TB
    subgraph LANE_ARBITRO["🎯 ÁRBITRO"]
        A1([○ Partido\nfinaliza])
        A2[Acceder a registro]
        A3[Ingresar marcador]
        A4[Ingresar estadísticas]
        A5[Enviar resultado]
    end

    subgraph LANE_SISTEMA["⚙️ SISTEMA"]
        S1[Validar datos]
        S2[Guardar resultado]
        S3[Notificar capitanes]
        S4{¿3 confirmaciones?}
        S5[Oficializar resultado]
        S6[Actualizar tablas]
        S7[Actualizar stats]
    end

    subgraph LANE_CAPITANES["⭐ CAPITANES"]
        C1[Reciben notificación]
        C2[Revisan resultado]
        C3{¿Confirman?}
        C4[Confirmar ✓]
        C5[Disputar ✗]
    end

    subgraph LANE_ORGANIZADOR["📋 ORGANIZADOR"]
        O1[Revisar disputa]
        O2{¿Resolución?}
        O3[Mantener]
        O4[Modificar]
    end

    A1 --> A2 --> A3 --> A4 --> A5 --> S1 --> S2 --> S3 --> C1
    C1 --> C2 --> C3
    C3 -->|Sí| C4 --> S4
    C3 -->|No| C5 --> O1 --> O2
    O2 -->|Aceptar| O3 --> S4
    O2 -->|Corregir| O4 --> S4
    S4 -->|No| C1
    S4 -->|Sí| S5 --> S6 --> S7

    style A1 fill:#4CAF50,color:#fff
    style S7 fill:#4CAF50,color:#fff
```

### 5.6 Diagrama de Decisión

```mermaid
flowchart TD
    subgraph DECISIONES["🔀 Árbol de Decisiones"]
        D1{¿Partido en\nestado FINALIZADO?}
        D1 -->|No| R1[No se puede registrar aún]
        D1 -->|Sí| D2{¿Usuario es\nel árbitro asignado?}
        
        D2 -->|No| R2[Sin permiso para registrar]
        D2 -->|Sí| D3{¿Datos completos?}
        
        D3 -->|No| R3[Completar información]
        D3 -->|Sí| D4{¿Marcador\ncoherente?}
        
        D4 -->|No| R4[Verificar suma de puntos]
        D4 -->|Sí| D5{¿Capitán local\nconfirma?}
        
        D5 -->|Disputa| D6{¿Organizador\nresuelve?}
        D5 -->|Sí| D7{¿Capitán visitante\nconfirma?}
        
        D6 -->|Acepta| D7
        D6 -->|Modifica| D8[Corregir y volver a validar]
        D8 --> D5
        
        D7 -->|Disputa| D6
        D7 -->|Sí| R5[✅ Resultado OFICIAL]
    end

    style R5 fill:#4CAF50,color:#fff
```

### 5.7 Diagrama de Arquitectura

```mermaid
flowchart TB
    subgraph CLIENTE["📱 CLIENTE"]
        C1[Formulario Resultado]
        C2[Panel Capitán]
        C3[Tabla Posiciones]
        C4[Stats Jugadores]
    end

    subgraph API["⚙️ MICROSERVICIOS"]
        A1[Partido Service]
        A2[Resultado Service]
        A3[Stats Service]
        A4[Posiciones Service]
        A5[Notificación Service]
    end

    subgraph JOBS["⏰ PROCESAMIENTO"]
        J1[Calculadora Posiciones]
        J2[Agregador Stats]
        J3[Generador Reportes]
    end

    subgraph DATA["📦 DATOS"]
        DB1[(PostgreSQL)]
        CACHE[(Redis)]
        QUEUE[(RabbitMQ)]
    end

    C1 --> A2 --> QUEUE
    QUEUE --> J1 & J2
    J1 --> A4 --> DB1
    J2 --> A3 --> DB1
    C2 --> A2
    C3 --> A4 --> CACHE
    C4 --> A3
    A2 --> A5

    style A2 fill:#4CAF50,color:#fff
    style J1 fill:#9C27B0,color:#fff
```

---

## 6. 👥 Actores Involucrados

### 6.1 Actor Principal

| Atributo | Descripción |
|----------|-------------|
| **Nombre** | Árbitro Asignado |
| **Tipo** | Humano, Interno |
| **Descripción** | Árbitro que dirigió el partido |
| **Responsabilidades** | Registrar marcador y estadísticas |
| **Prerrequisito** | Estar asignado al partido (CU-004) |

### 6.2 Actores Secundarios

| Actor | Tipo | Descripción |
|-------|------|-------------|
| ⭐ **Capitán Local** | Humano | Confirma o disputa el resultado |
| ⭐ **Capitán Visitante** | Humano | Confirma o disputa el resultado |
| 📋 **Organizador** | Humano | Resuelve disputas |
| ⚙️ **Sistema** | Sistema | Actualiza tablas y estadísticas |

### 6.3 Stakeholders

| Stakeholder | Interés |
|-------------|---------|
| Equipos | Resultados justos y transparentes |
| Jugadores | Estadísticas individuales |
| Liga | Tablas de posiciones correctas |
| Medios | Información para cobertura |

---

## 7. 🔄 Diagrama de Actividades Detallado

```mermaid
flowchart TD
    subgraph REGISTRO["📝 Registro de Resultado"]
        R1[Seleccionar partido finalizado]
        R2[Ingresar marcador 1T]
        R3[Ingresar marcador 2T]
        R4[Ingresar tiempo extra si aplica]
        R5[Calcular total automático]
    end

    subgraph ESTADISTICAS["📊 Estadísticas"]
        E1[Seleccionar jugador]
        E2[Registrar touchdowns]
        E3[Registrar intercepciones]
        E4[Registrar yardas por pase]
        E5[Registrar yardas por acarreo]
        E6[Registrar sacks]
        E7[Repetir por jugador]
    end

    subgraph VALIDACION["✓ Validación"]
        V1[Árbitro envía resultado]
        V2[Sistema notifica capitanes]
        V3[Capitán local revisa]
        V4[Capitán local confirma/disputa]
        V5[Capitán visitante revisa]
        V6[Capitán visitante confirma/disputa]
    end

    subgraph OFICIALIZACION["🏆 Oficialización"]
        O1[Verificar 3 confirmaciones]
        O2[Marcar como OFICIAL]
        O3[Calcular puntos en tabla]
        O4[Actualizar tabla posiciones]
        O5[Agregar a stats individuales]
        O6[Notificar público]
    end

    R1 --> R2 --> R3 --> R4 --> R5
    R5 --> E1 --> E2 --> E3 --> E4 --> E5 --> E6 --> E7
    E7 --> V1 --> V2 --> V3 --> V4 --> V5 --> V6
    V6 --> O1 --> O2 --> O3 --> O4 --> O5 --> O6
```

---

## 8. ✅ Precondiciones

### 8.1 Precondiciones del Sistema

| ID | Precondición | Tipo |
|----|--------------|------|
| PRE-SYS-01 | Sistema operativo | Obligatoria |
| PRE-SYS-02 | Partido existe y está en estado FINALIZADO | Obligatoria |
| PRE-SYS-03 | Servicio de cálculo de posiciones activo | Obligatoria |

### 8.2 Precondiciones del Partido

| ID | Precondición | Tipo |
|----|--------------|------|
| PRE-PAR-01 | Partido jugado en la fecha programada | Obligatoria |
| PRE-PAR-02 | Ambos equipos se presentaron | Obligatoria |
| PRE-PAR-03 | Árbitro estuvo presente | Obligatoria |
| PRE-PAR-04 | No hay resultado previo registrado | Obligatoria |

### 8.3 Precondiciones del Usuario

| ID | Precondición | Tipo |
|----|--------------|------|
| PRE-USR-01 | Usuario es el árbitro asignado | Obligatoria |
| PRE-USR-02 | Árbitro tiene sesión activa | Obligatoria |

---

## 9. 📝 Flujo de Eventos

### 9.1 Flujo Básico

| Paso | Actor | Acción | Sistema |
|------|-------|--------|---------|
| 1 | Árbitro | Accede a "Registrar resultado" | Muestra lista de partidos |
| 2 | Árbitro | Selecciona partido | Carga formulario |
| 3 | Árbitro | Ingresa marcador 1er tiempo | Valida formato |
| 4 | Árbitro | Ingresa marcador 2do tiempo | Calcula total |
| 5 | Árbitro | Ingresa estadísticas por jugador | Guarda temporalmente |
| 6 | Árbitro | Envía resultado | Cambia estado a PENDIENTE |
| 7 | Sistema | - | Notifica a ambos capitanes |
| 8 | Capitán Local | Revisa y confirma | Registra confirmación |
| 9 | Capitán Visitante | Revisa y confirma | Registra confirmación |
| 10 | Sistema | Detecta 3 confirmaciones | - |
| 11 | Sistema | - | Oficializa resultado |
| 12 | Sistema | - | Actualiza tabla posiciones |
| 13 | Sistema | - | Actualiza estadísticas |
| 14 | Sistema | - | Notifica resultado oficial |

### 9.2 Flujos Alternos

#### FA-01: Capitán disputa resultado

| Paso | Descripción |
|------|-------------|
| FA-01.1 | Capitán no está de acuerdo con marcador |
| FA-01.2 | Selecciona "Disputar resultado" |
| FA-01.3 | Ingresa motivo de disputa |
| FA-01.4 | Sistema notifica al organizador |
| FA-01.5 | Organizador revisa y decide |
| FA-01.6 | Mantiene o modifica resultado |

#### FA-02: Partido terminó en empate

| Paso | Descripción |
|------|-------------|
| FA-02.1 | Marcador regular está empatado |
| FA-02.2 | Se habilita sección de tiempo extra |
| FA-02.3 | Árbitro ingresa marcador de overtime |
| FA-02.4 | Si hay ganador, se procesa normal |
| FA-02.5 | Si sigue empate, aplicar reglas de desempate |

#### FA-03: Equipo no se presentó (Forfeit)

| Paso | Descripción |
|------|-------------|
| FA-03.1 | Árbitro indica que equipo no se presentó |
| FA-03.2 | Sistema asigna victoria por default |
| FA-03.3 | Marcador: 21-0 a favor del presente |
| FA-03.4 | No se registran estadísticas individuales |
| FA-03.5 | Equipo ausente recibe sanción |

### 9.3 Flujos de Excepción

#### FE-01: Timeout de validación

| Paso | Descripción |
|------|-------------|
| FE-01.1 | Capitán no confirma en 48 horas |
| FE-01.2 | Sistema envía recordatorio |
| FE-01.3 | Si pasan 72h sin respuesta |
| FE-01.4 | Se considera confirmación tácita |
| FE-01.5 | Resultado se oficializa |

---

## 10. 🔌 Puntos de Extensión

| ID | Punto de Extensión | Condición | Versión |
|----|-------------------|-----------|---------|
| PE-01 | Registro en tiempo real | Dispositivo en campo | v2.0 |
| PE-02 | Video highlights | Cámara disponible | v2.5 |
| PE-03 | Play-by-play | Anotador designado | v3.0 |
| PE-04 | Transmisión en vivo | Stream activo | v3.0 |
| PE-05 | Predicciones/apuestas | Integración externa | v3.0 |

```mermaid
flowchart TB
    CU005[["CU-005\nRegistro\nResultado"]]
    
    PE01[/"PE-01\nTiempo Real"/]
    PE02[/"PE-02\nVideo Highlights"/]
    PE03[/"PE-03\nPlay-by-Play"/]
    PE04[/"PE-04\nStreaming"/]
    
    CU005 -.->|"extend"| PE01
    CU005 -.->|"extend"| PE02
    CU005 -.->|"extend"| PE03
    CU005 -.->|"extend"| PE04
    
    style CU005 fill:#4CAF50,color:#fff
```

---

## 11. ⚙️ Requerimientos Especiales

### 11.1 Requerimientos de Estadísticas

| Estadística | Tipo | Descripción |
|-------------|------|-------------|
| TD_PASS | Ofensiva | Touchdowns por pase |
| TD_RUSH | Ofensiva | Touchdowns por acarreo |
| YDS_PASS | Ofensiva | Yardas por pase |
| YDS_RUSH | Ofensiva | Yardas por acarreo |
| INT_THROWN | Ofensiva | Intercepciones lanzadas |
| INT_CAUGHT | Defensiva | Intercepciones atrapadas |
| SACKS | Defensiva | Capturas al QB |
| FLAG_PULLS | Defensiva | Banderas arrancadas |
| REC | Receptores | Recepciones |
| REC_YDS | Receptores | Yardas por recepción |

### 11.2 Requerimientos de Cálculo de Posiciones

| Campo | Fórmula | Prioridad |
|-------|---------|-----------|
| Puntos | Victoria=3, Empate=1, Derrota=0 | 1 |
| Diferencia | Puntos_Favor - Puntos_Contra | 2 |
| Puntos a Favor | Suma de puntos anotados | 3 |
| Enfrentamiento Directo | Resultado entre empatados | 4 |

### 11.3 Requerimientos de Rendimiento

| ID | Requerimiento | Métrica |
|----|---------------|---------|
| RP-01 | Carga de formulario | < 2s |
| RP-02 | Guardado de resultado | < 3s |
| RP-03 | Actualización de tabla | < 5s |
| RP-04 | Cálculo de estadísticas | < 10s |

### 11.4 Requerimientos de Tiempo

| ID | Requerimiento |
|----|---------------|
| RT-01 | Resultado debe registrarse dentro de 4 horas post-partido |
| RT-02 | Capitanes tienen 72 horas para confirmar |
| RT-03 | Disputas deben resolverse en 24 horas |

---

## 12. ✔️ Post-Condiciones

### 12.1 Post-Condiciones de Éxito

| ID | Post-Condición |
|----|----------------|
| POST-OK-01 | Resultado guardado con estado OFICIAL |
| POST-OK-02 | Tabla de posiciones actualizada |
| POST-OK-03 | Estadísticas individuales agregadas |
| POST-OK-04 | Partido marcado como COMPLETADO |
| POST-OK-05 | Árbitro y capitanes notificados |
| POST-OK-06 | Historial del torneo actualizado |

### 12.2 Post-Condiciones de Disputa

| ID | Post-Condición |
|----|----------------|
| POST-DSP-01 | Resultado en estado DISPUTADO |
| POST-DSP-02 | Organizador notificado |
| POST-DSP-03 | Tabla no actualizada hasta resolución |
| POST-DSP-04 | Registro de motivo de disputa |

---

## 13. 🔍 Validaciones

### 13.1 Validaciones de Marcador

| Validación | Regla | Mensaje Error |
|------------|-------|---------------|
| Puntos | 0-99 por tiempo | "Marcador inválido" |
| Coherencia | Total = 1T + 2T + OT | "Suma no coincide" |
| Múltiplos | Puntos válidos de Tocho | "Puntuación imposible" |
| Diferente | Local ≠ Visitante (salvo empate regulado) | "Verificar empate" |

### 13.2 Validaciones de Estadísticas

| Validación | Regla | Mensaje Error |
|------------|-------|---------------|
| Jugador | Pertenece al roster del torneo | "Jugador no válido" |
| Rango | Valores no negativos | "Valor negativo" |
| Coherencia | TD ≤ anotaciones reales | "TDs exceden marcador" |
| Suma yardas | Consistente con jugadas | "Yardas excesivas" |

### 13.3 Validaciones de Negocio

```mermaid
flowchart TD
    V1{¿Partido estado\nFINALIZADO?}
    V1 -->|No| E1[Esperar fin del partido]
    V1 -->|Sí| V2{¿Usuario es\nárbitro asignado?}
    V2 -->|No| E2[Sin permiso]
    V2 -->|Sí| V3{¿Ya hay resultado?}
    V3 -->|Sí| E3[Resultado ya existe]
    V3 -->|No| V4{¿Dentro de 4h?}
    V4 -->|No| E4[Tiempo límite excedido]
    V4 -->|Sí| S[✅ Puede registrar]
    
    style S fill:#4CAF50,color:#fff
```

---

## 14. ✨ Criterios de Aceptación

### 14.1 Criterios de Registro

```gherkin
Feature: CU-005 Registro de Resultado

  @registro @happy-path
  Scenario: Registro exitoso de resultado
    Given que soy el árbitro asignado al partido "Tigres vs Leones"
    And el partido acaba de finalizar
    When accedo a registrar resultado
    And ingreso marcador: Local 21 - Visitante 14
    And registro estadísticas de al menos 5 jugadores
    And envío el resultado
    Then el resultado queda en estado PENDIENTE_VALIDACION
    And ambos capitanes reciben notificación
```

```gherkin
  @validacion @confirmacion
  Scenario: Resultado oficializado con 3 confirmaciones
    Given existe resultado pendiente para "Tigres vs Leones"
    And el árbitro ya registró: Local 21 - Visitante 14
    When el capitán de Tigres confirma el resultado
    And el capitán de Leones confirma el resultado
    Then el resultado cambia a estado OFICIAL
    And la tabla de posiciones se actualiza
    And las estadísticas individuales se agregan
```

### 14.2 Criterios de Disputa

```gherkin
  @disputa
  Scenario: Capitán disputa resultado
    Given existe resultado pendiente: Local 21 - Visitante 14
    When el capitán de Leones disputa el resultado
    And indica motivo "El marcador real fue 14-14"
    Then el resultado cambia a estado DISPUTADO
    And el organizador recibe notificación
    And la tabla no se actualiza hasta resolución
```

```gherkin
  @disputa @resolucion
  Scenario: Organizador resuelve disputa
    Given existe disputa sobre partido "Tigres vs Leones"
    And el motivo es "Marcador incorrecto"
    When el organizador revisa la evidencia
    And decide mantener el resultado original
    Then el resultado se oficializa
    And se notifica a ambos capitanes
```

### 14.3 Criterios de Tabla

```gherkin
  @tabla @actualizacion
  Scenario Outline: Actualización de tabla según resultado
    Given que el partido finalizó con resultado <local>-<visitante>
    When el resultado se oficializa
    Then el equipo local recibe <pts_local> puntos
    And el equipo visitante recibe <pts_visitante> puntos

    Examples:
      | local | visitante | pts_local | pts_visitante |
      | 21 | 14 | 3 | 0 |
      | 14 | 14 | 1 | 1 |
      | 7 | 28 | 0 | 3 |
```

---

## 15. 🔗 Casos de Uso Asociados

```mermaid
flowchart TB
    CU003[["CU-003\nInscripción\nTorneo"]]
    CU004[["CU-004\nRegistro\nÁrbitro"]]
    CU005[["CU-005\nRegistro\nResultado"]]
    CU006[["CU-006\nCrear\nTorneo"]]
    
    CU006 -->|"genera"| Partidos
    CU003 -->|"habilita"| Partidos
    CU004 -->|"asigna"| Partidos
    Partidos -->|"produce"| CU005
    
    style CU005 fill:#4CAF50,color:#fff
```

| Caso de Uso | Relación | Descripción |
|-------------|----------|-------------|
| CU-003 | Prerrequisito | Equipo debe estar inscrito |
| CU-004 | Prerrequisito | Árbitro debe estar asignado |
| CU-006 | Prerrequisito | Torneo genera los partidos |

---

## 16. 📚 Glosario de Términos

| Término | Definición |
|---------|------------|
| **Resultado** | Marcador final de un partido |
| **Estadística** | Dato numérico del rendimiento |
| **Touchdown (TD)** | Anotación de 6 puntos |
| **Conversión** | Punto(s) extra después de TD |
| **Intercepción** | Pase atrapado por la defensa |
| **Tabla de Posiciones** | Clasificación de equipos |
| **Disputa** | Desacuerdo sobre el resultado |
| **Forfeit** | Victoria por default |
| **Overtime** | Tiempo extra por empate |

---

## 17. 🛠️ Notas de Implementación

### 17.1 Endpoints API

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/partidos/:id/resultado` | Obtener resultado |
| POST | `/api/v1/partidos/:id/resultado` | Registrar resultado |
| PUT | `/api/v1/resultados/:id/confirmar` | Confirmar (capitán) |
| POST | `/api/v1/resultados/:id/disputar` | Disputar resultado |
| PUT | `/api/v1/resultados/:id/resolver` | Resolver disputa |
| GET | `/api/v1/torneos/:id/tabla` | Obtener tabla posiciones |
| GET | `/api/v1/jugadores/:id/stats` | Estadísticas jugador |

### 17.2 Modelo de Datos

```sql
CREATE TABLE resultados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    partido_id UUID REFERENCES partidos(id) UNIQUE,
    arbitro_id UUID REFERENCES arbitros(id),
    marcador_local_1t INT DEFAULT 0,
    marcador_local_2t INT DEFAULT 0,
    marcador_local_ot INT DEFAULT 0,
    marcador_visitante_1t INT DEFAULT 0,
    marcador_visitante_2t INT DEFAULT 0,
    marcador_visitante_ot INT DEFAULT 0,
    marcador_local_total INT GENERATED ALWAYS AS 
        (marcador_local_1t + marcador_local_2t + marcador_local_ot) STORED,
    marcador_visitante_total INT GENERATED ALWAYS AS 
        (marcador_visitante_1t + marcador_visitante_2t + marcador_visitante_ot) STORED,
    estado VARCHAR(30) DEFAULT 'PENDIENTE_VALIDACION',
    confirmado_arbitro BOOLEAN DEFAULT TRUE,
    confirmado_local BOOLEAN DEFAULT FALSE,
    confirmado_visitante BOOLEAN DEFAULT FALSE,
    fecha_oficial TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE estadisticas_partido (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resultado_id UUID REFERENCES resultados(id),
    jugador_id UUID REFERENCES jugadores(id),
    equipo_id UUID REFERENCES equipos(id),
    td_pase INT DEFAULT 0,
    td_acarreo INT DEFAULT 0,
    yardas_pase INT DEFAULT 0,
    yardas_acarreo INT DEFAULT 0,
    intercepciones_lanzadas INT DEFAULT 0,
    intercepciones_atrapadas INT DEFAULT 0,
    sacks INT DEFAULT 0,
    recepciones INT DEFAULT 0,
    yardas_recepcion INT DEFAULT 0,
    flag_pulls INT DEFAULT 0,
    UNIQUE(resultado_id, jugador_id)
);

CREATE TABLE disputas_resultado (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resultado_id UUID REFERENCES resultados(id),
    disputante_id UUID REFERENCES users(id),
    equipo_id UUID REFERENCES equipos(id),
    motivo TEXT NOT NULL,
    estado VARCHAR(20) DEFAULT 'ABIERTA',
    resolucion TEXT,
    resuelta_por UUID REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    resuelta_at TIMESTAMP
);

CREATE TABLE posiciones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    torneo_id UUID REFERENCES torneos(id),
    equipo_id UUID REFERENCES equipos(id),
    partidos_jugados INT DEFAULT 0,
    victorias INT DEFAULT 0,
    empates INT DEFAULT 0,
    derrotas INT DEFAULT 0,
    puntos_favor INT DEFAULT 0,
    puntos_contra INT DEFAULT 0,
    diferencia INT GENERATED ALWAYS AS (puntos_favor - puntos_contra) STORED,
    puntos INT GENERATED ALWAYS AS (victorias * 3 + empates) STORED,
    posicion INT,
    UNIQUE(torneo_id, equipo_id)
);

CREATE INDEX idx_resultados_estado ON resultados(estado);
CREATE INDEX idx_posiciones_torneo ON posiciones(torneo_id, puntos DESC, diferencia DESC);
```

### 17.3 Cálculo de Tabla

```typescript
async function actualizarTabla(torneoId: string): Promise<void> {
  // 1. Obtener todos los resultados oficiales
  const resultados = await db.query(`
    SELECT r.*, p.equipo_local_id, p.equipo_visitante_id
    FROM resultados r
    JOIN partidos p ON r.partido_id = p.id
    WHERE p.torneo_id = ? AND r.estado = 'OFICIAL'
  `, [torneoId]);
  
  // 2. Calcular posiciones por equipo
  const posiciones = new Map<string, PosicionEquipo>();
  
  for (const resultado of resultados) {
    const local = posiciones.get(resultado.equipo_local_id) || nuevaPosicion();
    const visitante = posiciones.get(resultado.equipo_visitante_id) || nuevaPosicion();
    
    local.partidos_jugados++;
    visitante.partidos_jugados++;
    
    local.puntos_favor += resultado.marcador_local_total;
    local.puntos_contra += resultado.marcador_visitante_total;
    visitante.puntos_favor += resultado.marcador_visitante_total;
    visitante.puntos_contra += resultado.marcador_local_total;
    
    if (resultado.marcador_local_total > resultado.marcador_visitante_total) {
      local.victorias++;
      visitante.derrotas++;
    } else if (resultado.marcador_local_total < resultado.marcador_visitante_total) {
      visitante.victorias++;
      local.derrotas++;
    } else {
      local.empates++;
      visitante.empates++;
    }
    
    posiciones.set(resultado.equipo_local_id, local);
    posiciones.set(resultado.equipo_visitante_id, visitante);
  }
  
  // 3. Ordenar y asignar posición
  const ordenadas = [...posiciones.entries()]
    .sort((a, b) => {
      // Puntos
      const ptsA = a[1].victorias * 3 + a[1].empates;
      const ptsB = b[1].victorias * 3 + b[1].empates;
      if (ptsA !== ptsB) return ptsB - ptsA;
      
      // Diferencia de gol
      const difA = a[1].puntos_favor - a[1].puntos_contra;
      const difB = b[1].puntos_favor - b[1].puntos_contra;
      if (difA !== difB) return difB - difA;
      
      // Puntos a favor
      return b[1].puntos_favor - a[1].puntos_favor;
    });
  
  // 4. Actualizar BD
  for (let i = 0; i < ordenadas.length; i++) {
    const [equipoId, pos] = ordenadas[i];
    await db.upsert('posiciones', {
      torneo_id: torneoId,
      equipo_id: equipoId,
      ...pos,
      posicion: i + 1
    });
  }
  
  // 5. Invalidar caché
  await cache.del(`tabla:${torneoId}`);
}
```

---

## 18. 🔀 Relación con Otros Requerimientos

| Este CU | Relación | Otro Elemento |
|---------|----------|---------------|
| CU-005 | Implementa | RF-006 |
| CU-005 | Aplica | RN-006-01 a RN-006-15 |
| CU-005 | Usa | DG-003 (RESULTADO, ESTADISTICA) |
| CU-005 | Requiere | CU-003, CU-004 |

### Matriz de Trazabilidad

| Requisito | CU | RN | Pruebas |
|-----------|----|----|---------|
| Registrar marcador | CU-005.1 | RN-006-01,02 | TC-005-01 |
| Estadísticas | CU-005.2 | RN-006-03,04 | TC-005-02 |
| Validación múltiple | CU-005.3 | RN-006-05,06 | TC-005-03 |
| Disputa | CU-005.4 | RN-006-08,09 | TC-005-04 |
| Tabla posiciones | CU-005.5 | RN-006-10,11 | TC-005-05 |

---

## 19. 📎 Trazabilidad

| Elemento | Referencia | Enlace |
|----------|------------|--------|
| Requerimiento Funcional | RF-006 | [Ver RF-006](../03-requerimientos/RF-006-gestion-partidos.md) |
| Reglas de Negocio | RN-006-XX | [Ver Reglas](../04-reglas-negocio/reglas-negocio.md#6-reglas-de-partidos-rn-006-xx) |
| Diagrama ER | RESULTADO | [Ver DG-003](../05-diagramas/DG-003-entidad-relacion.md) |
| CU Requerido | CU-003 | [Ver CU-003](./CU-003-inscripcion-torneo.md) |
| CU Requerido | CU-004 | [Ver CU-004](./CU-004-registro-arbitro.md) |
| Glosario | Términos | [Ver Glosario](../02-glosario/glosario.md) |

---

## 20. 🖼️ Mockups de Interfaz

### 20.1 Formulario de Registro

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 GESTDEPORT                        🎯 Árbitro: Carlos Ruiz           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│                    📝 REGISTRAR RESULTADO                               │
│                                                                          │
│  PARTIDO: Tigres FC vs Leones United                                    │
│  📅 26 Feb 2026 | 🕐 10:00 | 📍 Campo Norte | Copa Primavera            │
│                                                                          │
│  ═══════════════════════════════════════════════════════════════════   │
│                           MARCADOR                                       │
│  ═══════════════════════════════════════════════════════════════════   │
│                                                                          │
│            │ 1er Tiempo │ 2do Tiempo │ Overtime │   TOTAL  │            │
│  ──────────┼────────────┼────────────┼──────────┼──────────┤            │
│  🐯 Tigres │    [ 14 ]  │    [ 7 ]   │  [  0 ]  │    21    │            │
│  🦁 Leones │    [  7 ]  │    [ 7 ]   │  [  0 ]  │    14    │            │
│                                                                          │
│  ═══════════════════════════════════════════════════════════════════   │
│                    ESTADÍSTICAS INDIVIDUALES                            │
│  ═══════════════════════════════════════════════════════════════════   │
│                                                                          │
│  🐯 TIGRES FC                                        [+ Agregar jugador]│
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │ #10 Juan Pérez    │ TD Pase: [2] │ Yds Pase: [145] │ INT: [0]     │ │
│  │ #7  Carlos López  │ Rec: [4]     │ Yds Rec: [78]   │ TD: [1]      │ │
│  │ #3  Luis Ramírez  │ INT: [1]     │ Sacks: [2]      │ Flags: [5]   │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
│  🦁 LEONES UNITED                                    [+ Agregar jugador]│
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │ #12 Diego Martínez │ TD Pase: [1] │ Yds Pase: [98] │ INT: [1]     │ │
│  │ #88 Pedro García   │ Rec: [3]     │ Yds Rec: [52]  │ TD: [1]      │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
│  Notas del partido (opcional):                                          │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │ Partido disputado sin incidentes. Buen clima.                     │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
│          [GUARDAR BORRADOR]           [ENVIAR RESULTADO]                │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 20.2 Panel de Confirmación (Capitán)

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 GESTDEPORT                        ⭐ Capitán: Tigres FC             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│                  📋 RESULTADO PENDIENTE DE CONFIRMACIÓN                 │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │ 📅 26 Feb 2026 | Copa Primavera - Jornada 5                       │ │
│  │                                                                    │ │
│  │              🐯 TIGRES FC    vs    LEONES UNITED 🦁               │ │
│  │                                                                    │ │
│  │                    21    -    14                                   │ │
│  │                                                                    │ │
│  │  1er Tiempo:       14    -     7                                  │ │
│  │  2do Tiempo:        7    -     7                                  │ │
│  │                                                                    │ │
│  │  Árbitro: Carlos Ruiz (⭐ 4.2)                                    │ │
│  │  Registrado: 26 Feb 2026 12:15                                    │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
│  ESTADO DE VALIDACIÓN:                                                  │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │  ✓ Árbitro Carlos Ruiz             26 Feb 12:15                   │ │
│  │  ⏳ Capitán Tigres FC (TÚ)          Pendiente                      │ │
│  │  ⏳ Capitán Leones United           Pendiente                      │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ ⚠️ Al confirmar, el resultado será oficial y no podrá          │   │
│  │    modificarse. Tienes 72 horas para confirmar o disputar.     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│         [VER ESTADÍSTICAS]                                              │
│                                                                          │
│         [🔴 DISPUTAR RESULTADO]        [🟢 CONFIRMAR RESULTADO]         │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 20.3 Tabla de Posiciones

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 GESTDEPORT                                     Copa Primavera 2026  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│                        🏆 TABLA DE POSICIONES                           │
│                                                                          │
│  Jornada 5/10 completadas                      Última actualización: Hoy │
│                                                                          │
│  │ Pos │ Equipo              │ PJ │ PG │ PE │ PP │ PF │ PC │ DIF │ PTS ││
│  ├─────┼─────────────────────┼────┼────┼────┼────┼────┼────┼─────┼─────┤│
│  │  1  │ 🐯 Tigres FC       │  5 │  4 │  1 │  0 │ 112│  56│ +56 │  13 ││
│  │  2  │ 🦅 Águilas Doradas │  5 │  4 │  0 │  1 │  98│  63│ +35 │  12 ││
│  │  3  │ 🦁 Leones United   │  5 │  3 │  1 │  1 │  84│  70│ +14 │  10 ││
│  │  4  │ 🐆 Panteras Negras │  5 │  2 │  2 │  1 │  77│  70│  +7 │   8 ││
│  │─────┼─────────────────────┼────┼────┼────┼────┼────┼────┼─────┼─────┤│
│  │  5  │ 🐻 Osos Polares    │  5 │  2 │  1 │  2 │  70│  77│  -7 │   7 ││
│  │  6  │ 🐺 Lobos Grises    │  5 │  1 │  2 │  2 │  63│  84│ -21 │   5 ││
│  │  7  │ 🦊 Zorros Rojos    │  5 │  1 │  1 │  3 │  56│  91│ -35 │   4 ││
│  │  8  │ 🐍 Víboras         │  5 │  0 │  0 │  5 │  42│ 119│ -77 │   0 ││
│                                                                          │
│  ─── Clasifican a playoffs (posiciones 1-4) ───                         │
│                                                                          │
│  [📊 Ver estadísticas completas]  [📅 Calendario]  [📈 Gráficos]        │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | CU-005-registro-resultado.md |
| **Versión** | v1.0.0-beta |
| **Última revisión** | 26/02/2026 |
