# CU-004: Registro de Árbitro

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
| **ID** | CU-004 |
| **Nombre** | Registro y Gestión de Árbitros |
| **Versión** | v1.0.0-beta |
| **Fecha de Creación** | Febrero 2026 |
| **Última Actualización** | 26/02/2026 |
| **Estado** | En revisión |
| **Prioridad** | 🔴 Alta |
| **Complejidad** | 🔴 Alta |
| **Sprint/Iteración** | Sprint 2 |
| **Autor** | Equipo de Análisis |
| **Dependencias** | Sistema de Torneos |

### Estado del Documento

```
[████████░░░░░░░░░░░░] 40% - En Desarrollo
```

---

## 2. 📜 Histórico de Cambios

| Versión | Fecha | Autor | Descripción del Cambio | Tipo |
|---------|-------|-------|------------------------|------|
| v0.1.0-alpha | 19/02/2026 | Analista | Creación inicial | Nueva |
| v0.2.0-alpha | 23/02/2026 | Analista | Sistema de rangos | Mejora |
| v1.0.0-beta | 26/02/2026 | Equipo | Documento completo | Mayor |

---

## 3. 📖 Introducción del Requerimiento Funcional

### 3.1 Contexto del Negocio

El **Sistema GestDeport** requiere un módulo especializado para la gestión de árbitros que garantice:

- Registro formal de árbitros con certificaciones
- Sistema de **rangos jerárquicos** basado en experiencia
- **Asignación automática** a partidos según disponibilidad y rango
- Evaluación y progresión de carrera arbitral

### 3.2 Sistema de Rangos

```mermaid
flowchart LR
    R1[🟢 NOVATO\n0-10 partidos]
    R2[🔵 JUNIOR\n11-50 partidos]
    R3[🟡 SENIOR\n51-150 partidos]
    R4[🟠 ELITE\n151-300 partidos]
    R5[🔴 MASTER\n301+ partidos]
    
    R1 -->|Promoción| R2
    R2 -->|Promoción| R3
    R3 -->|Promoción| R4
    R4 -->|Promoción| R5
```

### 3.3 Problema que Resuelve

| Problema Actual | Solución Propuesta |
|-----------------|-------------------|
| Árbitros sin registro formal | Base de datos centralizada |
| Sin control de experiencia | Sistema de rangos automático |
| Asignaciones manuales | Algoritmo de asignación inteligente |
| Sin evaluación de desempeño | Sistema de calificaciones |
| Conflictos de disponibilidad | Gestión de calendario |

### 3.4 Beneficios Esperados

- ✅ Registro profesional de árbitros
- ✅ Progresión de carrera transparente
- ✅ Asignación justa y balanceada
- ✅ Evaluación continua del desempeño
- ✅ Gestión de disponibilidad automatizada

---

## 4. 🎯 Objetivo Principal del Requerimiento

### 4.1 Objetivo General

> **Gestionar el ciclo de vida completo de los árbitros: desde su registro inicial hasta la asignación automática a partidos según su rango, disponibilidad y evaluación de desempeño.**

### 4.2 Objetivos Específicos

| # | Objetivo | Métrica de Éxito |
|---|----------|------------------|
| O1 | Registrar árbitros con certificación | 100% con documentos |
| O2 | Clasificar por rango según experiencia | Rangos automáticos |
| O3 | Gestionar disponibilidad | Conflictos < 5% |
| O4 | Asignar a partidos automáticamente | 90% asignación auto |
| O5 | Evaluar desempeño post-partido | 100% partidos evaluados |
| O6 | Progresión transparente de carrera | Reglas claras |

### 4.3 Alcance

#### Incluido (In Scope)
- ✅ Registro de árbitros con datos personales
- ✅ Subida de certificaciones
- ✅ Sistema de 5 rangos jerárquicos
- ✅ Gestión de disponibilidad semanal
- ✅ Algoritmo de asignación automática
- ✅ Evaluación por capitanes y organizadores
- ✅ Historial de partidos arbitrados
- ✅ Pago/compensación por partido

#### Excluido (Out of Scope)
- ❌ Certificación en línea (v2.0)
- ❌ Video review de decisiones (v3.0)
- ❌ Comunicación en tiempo real con árbitros (v2.5)
- ❌ Sanciones/suspensiones automáticas (v2.0)

---

## 5. 📊 Diagramas del Sistema

### 5.1 Diagrama de Caso de Uso

```mermaid
flowchart LR
    subgraph Sistema["🖥️ Sistema GestDeport"]
        UC1((CU-004\nRegistrar\nÁrbitro))
        UC2((Gestionar\nDisponibilidad))
        UC3((Asignar a\nPartido))
        UC4((Evaluar\nDesempeño))
        UC5((Promover\nRango))
    end

    subgraph Actores["👥 Actores"]
        A1[/"🏃 Candidato\nÁrbitro"/]
        A2[/"📋 Organizador"/]
        A3[/"🎯 Árbitro\nAsignado"/]
        A4[/"⭐ Capitán"/]
        A5[/"⚙️ Sistema\nAutomático"/]
    end

    A1 -->|"solicita"| UC1
    A2 -->|"aprueba"| UC1
    A3 -->|"gestiona"| UC2
    A5 -->|"ejecuta"| UC3
    A2 -->|"evalúa"| UC4
    A4 -->|"califica"| UC4
    A5 -->|"procesa"| UC5

    style UC1 fill:#4CAF50,color:#fff
    style UC3 fill:#FFC107,color:#000
    style UC5 fill:#9C27B0,color:#fff
```

### 5.2 Diagrama de Secuencia

```mermaid
sequenceDiagram
    autonumber
    
    actor CA as 🏃 Candidato
    participant W as 🌐 Frontend
    participant API as ⚙️ API REST
    participant V as 🔍 Validador
    participant DB as 🗄️ Base Datos
    participant S as 📦 Storage
    participant N as 📧 Notificaciones
    actor ORG as 📋 Organizador

    rect rgb(240, 248, 255)
        Note over CA,W: Fase 1: Registro Inicial
        CA->>W: Accede a "Ser árbitro"
        W->>CA: Muestra formulario
        CA->>W: Completa datos personales
        CA->>W: Sube certificación
        W->>S: Almacenar documento
        S-->>W: URL documento
        CA->>W: Indica disponibilidad inicial
        CA->>W: Envía solicitud
        W->>API: POST /arbitros/solicitud
        API->>DB: INSERT solicitud (PENDIENTE)
    end

    rect rgb(255, 248, 240)
        Note over W,ORG: Fase 2: Revisión y Aprobación
        API->>N: Notificar a organizadores
        N-->>ORG: Email: nueva solicitud
        ORG->>W: Revisa solicitud
        W->>API: GET /arbitros/solicitudes/:id
        API->>DB: SELECT solicitud + documentos
        DB-->>API: Datos completos
        API-->>W: Mostrar solicitud
        ORG->>W: Aprueba solicitud
        W->>API: PUT /arbitros/solicitudes/:id/aprobar
    end

    rect rgb(240, 255, 240)
        Note over API,DB: Fase 3: Creación del Árbitro
        API->>DB: UPDATE solicitud APROBADA
        API->>DB: INSERT arbitro (rango=NOVATO)
        DB-->>API: arbitro_id
        API->>DB: INSERT disponibilidad_semanal
        API->>N: Notificar aprobación
        N-->>CA: Email: ¡Bienvenido árbitro!
        API-->>W: Árbitro creado
    end

    rect rgb(255, 240, 245)
        Note over CA,DB: Fase 4: Asignación Automática
        Note right of API: Trigger: partido necesita árbitro
        API->>DB: SELECT arbitros disponibles
        API->>V: Aplicar reglas de asignación
        V->>DB: Verificar: rango, ubicación, conflictos
        V-->>API: Árbitro óptimo
        API->>DB: INSERT asignacion_partido
        API->>N: Notificar asignación
        N-->>CA: Email: Asignado a partido
    end
```

### 5.3 Diagrama de Flujo Principal

```mermaid
flowchart TD
    START([🚀 INICIO]) --> A[Acceder a "Ser árbitro"]
    A --> B{¿Ya es árbitro?}
    
    B -->|Sí| C[Ir a panel de árbitro]
    B -->|No| D[Mostrar formulario]
    
    D --> E[Ingresar datos personales]
    E --> F[Subir certificación]
    F --> G{¿Documento válido?}
    
    G -->|No| H[Error: formato/tamaño]
    H --> F
    
    G -->|Sí| I[Indicar disponibilidad]
    I --> J[Aceptar términos]
    J --> K[Enviar solicitud]
    K --> L[Solicitud PENDIENTE]
    L --> M{¿Organizador revisa?}
    
    M -->|Rechaza| N[Notificar rechazo]
    N --> O[Puede volver a aplicar]
    O --> END1([FIN])
    
    M -->|Aprueba| P[Crear árbitro rango NOVATO]
    P --> Q[Activar cuenta]
    Q --> R[Notificar aprobación]
    R --> S[Árbitro activo]
    S --> T([🏁 FIN EXITOSO])

    style START fill:#4CAF50,color:#fff
    style T fill:#4CAF50,color:#fff
```

### 5.4 Diagrama de Estado

```mermaid
stateDiagram-v2
    [*] --> SolicitudEnviada: Candidato aplica

    state SolicitudEnviada {
        [*] --> Pendiente
        Pendiente --> EnRevision: Organizador abre
        EnRevision --> Aprobada: Cumple requisitos
        EnRevision --> Rechazada: No cumple
    }

    Rechazada --> [*]: Puede reaplicar después
    Aprobada --> ArbitroActivo

    state ArbitroActivo {
        [*] --> Novato
        Novato --> Junior: 10+ partidos
        Junior --> Senior: 50+ partidos
        Senior --> Elite: 150+ partidos
        Elite --> Master: 300+ partidos
    }

    state ArbitroActivo {
        [*] --> Disponible
        Disponible --> Asignado: Partido asignado
        Asignado --> EnPartido: Día del partido
        EnPartido --> Evaluado: Partido termina
        Evaluado --> Disponible: Calificación registrada
    }

    ArbitroActivo --> Suspendido: Sanción
    ArbitroActivo --> Inactivo: Sin actividad 6 meses
    Suspendido --> ArbitroActivo: Cumple sanción
    Inactivo --> ArbitroActivo: Reactiva cuenta

    style ArbitroActivo fill:#4CAF50,color:#fff
```

### 5.5 Diagrama de Actividades (BPMN)

```mermaid
flowchart TB
    subgraph LANE_CANDIDATO["🏃 CANDIDATO"]
        C1([○ Inicio])
        C2[Completar formulario]
        C3[Subir documentos]
        C4[Indicar disponibilidad]
        C5[Esperar aprobación]
        C6([◉ Árbitro activo])
    end

    subgraph LANE_SISTEMA["⚙️ SISTEMA"]
        S1[Validar datos]
        S2[Almacenar documentos]
        S3[Crear solicitud]
        S4[Notificar organizadores]
        S5[Crear árbitro]
        S6[Asignar rango inicial]
    end

    subgraph LANE_ORGANIZADOR["📋 ORGANIZADOR"]
        O1[Recibe notificación]
        O2[Revisa solicitud]
        O3{¿Aprueba?}
        O4[Rechazar]
        O5[Aprobar]
    end

    C1 --> C2 --> S1 --> C3 --> S2 --> C4 --> S3 --> S4
    S4 --> O1 --> O2 --> O3
    O3 -->|No| O4 --> C5
    O3 -->|Sí| O5 --> S5 --> S6 --> C6

    style C1 fill:#4CAF50,color:#fff
    style C6 fill:#4CAF50,color:#fff
```

### 5.6 Diagrama de Decisión - Asignación de Árbitros

```mermaid
flowchart TD
    subgraph ALGORITMO["🔀 Algoritmo de Asignación"]
        D1{¿Hay árbitros\ndisponibles?}
        D1 -->|No| R1[Alertar: sin cobertura]
        D1 -->|Sí| D2{¿Tipo de\npartido?}
        
        D2 -->|Final| D3{¿Hay ELITE\no MASTER?}
        D3 -->|No| R2[Buscar SENIOR más evaluado]
        D3 -->|Sí| D4{¿MASTER\ndisponible?}
        D4 -->|Sí| R3[Asignar MASTER]
        D4 -->|No| R4[Asignar ELITE]
        
        D2 -->|Semifinal| D5{¿Hay SENIOR+?}
        D5 -->|No| R5[Asignar JUNIOR más evaluado]
        D5 -->|Sí| R6[Asignar SENIOR/ELITE]
        
        D2 -->|Regular| D6{¿Priorizar\ncercanía?}
        D6 -->|Sí| R7[Árbitro más cercano ≥JUNIOR]
        D6 -->|No| D7{¿Balancear\ncarga?}
        D7 -->|Sí| R8[Árbitro con menos partidos mes]
        D7 -->|No| R9[Primero disponible ≥JUNIOR]
        
        D2 -->|Amistoso| R10[Cualquier rango disponible]
    end

    style R3 fill:#FF5722,color:#fff
    style R4 fill:#FF9800,color:#fff
    style R6 fill:#FFC107,color:#000
```

### 5.7 Diagrama de Arquitectura

```mermaid
flowchart TB
    subgraph CLIENTE["📱 CLIENTE"]
        C1[Formulario Registro]
        C2[Panel Árbitro]
        C3[Calendario Disponibilidad]
        C4[Historial Partidos]
    end

    subgraph API["⚙️ MICROSERVICIOS"]
        A1[Árbitro Service]
        A2[Asignación Service]
        A3[Evaluación Service]
        A4[Calendario Service]
        A5[Ranking Service]
    end

    subgraph JOBS["⏰ JOBS PROGRAMADOS"]
        J1[Asignación Automática]
        J2[Cálculo de Rangos]
        J3[Recordatorios]
    end

    subgraph DATA["📦 DATOS"]
        DB1[(PostgreSQL)]
        CACHE[(Redis Cache)]
        S3[(S3 Docs)]
    end

    C1 --> A1 --> DB1
    C2 --> A1
    C3 --> A4 --> DB1
    C4 --> A3 --> DB1
    
    A2 --> A1 & A4
    J1 --> A2
    J2 --> A5 --> DB1
    J3 --> A4
    
    A1 --> S3
    A2 --> CACHE

    style A2 fill:#FFC107,color:#000
    style J1 fill:#9C27B0,color:#fff
```

---

## 6. 👥 Actores Involucrados

### 6.1 Actor Principal

| Atributo | Descripción |
|----------|-------------|
| **Nombre** | Candidato a Árbitro |
| **Tipo** | Humano, Externo |
| **Descripción** | Persona con experiencia que desea arbitrar partidos |
| **Responsabilidades** | Proporcionar datos, certificaciones, disponibilidad |
| **Prerrequisito** | Conocimiento del reglamento de Tocho Bandera |

### 6.2 Actores Secundarios

| Actor | Tipo | Descripción |
|-------|------|-------------|
| 📋 **Organizador** | Humano | Aprueba/rechaza solicitudes |
| ⭐ **Capitán** | Humano | Evalúa árbitros post-partido |
| ⚙️ **Sistema Automático** | Sistema | Ejecuta asignaciones y promociones |
| 📧 **Notificaciones** | Sistema | Comunica asignaciones y alertas |

### 6.3 Stakeholders

| Stakeholder | Interés |
|-------------|---------|
| Liga/Federación | Árbitros certificados y profesionales |
| Equipos | Arbitraje justo e imparcial |
| Patrocinadores | Calidad del evento |

---

## 7. 🔄 Diagrama de Actividades Detallado

```mermaid
flowchart TD
    subgraph REGISTRO["📝 Registro de Árbitro"]
        A1[Llenar formulario]
        A2[Subir certificación]
        A3[Foto identificación]
        A4[Indicar disponibilidad]
        A5[Enviar solicitud]
    end

    subgraph APROBACION["✅ Proceso de Aprobación"]
        B1[Organizador recibe]
        B2[Verificar documentos]
        B3[Validar certificación]
        B4[Aprobar/Rechazar]
        B5[Crear cuenta árbitro]
    end

    subgraph ASIGNACION["🎯 Asignación a Partidos"]
        C1[Sistema detecta partido sin árbitro]
        C2[Buscar árbitros disponibles]
        C3[Filtrar por rango mínimo]
        C4[Priorizar por evaluación]
        C5[Verificar conflictos]
        C6[Asignar árbitro]
        C7[Notificar]
    end

    subgraph EVALUACION["⭐ Evaluación"]
        D1[Partido finaliza]
        D2[Capitanes califican]
        D3[Organizador evalúa]
        D4[Calcular promedio]
        D5[Actualizar ranking]
    end

    subgraph PROMOCION["🏆 Promoción de Rango"]
        E1[Verificar partidos totales]
        E2[Verificar promedio evaluación]
        E3[Cumple requisitos]
        E4[Promover rango]
        E5[Notificar promoción]
    end

    A1 --> A2 --> A3 --> A4 --> A5
    A5 --> B1 --> B2 --> B3 --> B4 --> B5
    B5 --> C1 --> C2 --> C3 --> C4 --> C5 --> C6 --> C7
    C7 --> D1 --> D2 --> D3 --> D4 --> D5
    D5 --> E1 --> E2 --> E3 --> E4 --> E5
```

---

## 8. ✅ Precondiciones

### 8.1 Precondiciones del Sistema

| ID | Precondición | Tipo |
|----|--------------|------|
| PRE-SYS-01 | Sistema operativo | Obligatoria |
| PRE-SYS-02 | Servicio de storage para documentos | Obligatoria |
| PRE-SYS-03 | Job de asignación automática activo | Obligatoria |
| PRE-SYS-04 | Torneos existentes en el sistema | Opcional |

### 8.2 Precondiciones del Usuario

| ID | Precondición | Tipo |
|----|--------------|------|
| PRE-USR-01 | Mayor de 18 años | Obligatoria |
| PRE-USR-02 | Certificación de arbitraje válida | Obligatoria |
| PRE-USR-03 | No tiene solicitud pendiente | Obligatoria |
| PRE-USR-04 | No está sancionado actualmente | Obligatoria |

---

## 9. 📝 Flujo de Eventos

### 9.1 Flujo Básico - Registro

| Paso | Actor | Acción | Sistema |
|------|-------|--------|---------|
| 1 | Candidato | Accede a "Ser árbitro" | Muestra formulario |
| 2 | Candidato | Ingresa datos personales | Valida en tiempo real |
| 3 | Candidato | Sube certificación | Valida formato/tamaño |
| 4 | Candidato | Sube identificación | Almacena en storage |
| 5 | Candidato | Indica disponibilidad semanal | Guarda preferencias |
| 6 | Candidato | Acepta términos y responsabilidades | - |
| 7 | Candidato | Envía solicitud | Crea solicitud PENDIENTE |
| 8 | Sistema | - | Notifica a organizadores |
| 9 | Organizador | Revisa solicitud | Muestra detalles |
| 10 | Organizador | Aprueba solicitud | - |
| 11 | Sistema | - | Crea árbitro rango NOVATO |
| 12 | Sistema | - | Notifica al nuevo árbitro |

### 9.2 Flujo Básico - Asignación

| Paso | Actor | Acción | Sistema |
|------|-------|--------|---------|
| 1 | Sistema | Detecta partido sin árbitro | - |
| 2 | Sistema | - | Busca árbitros disponibles |
| 3 | Sistema | - | Filtra por rango mínimo |
| 4 | Sistema | - | Prioriza por evaluación |
| 5 | Sistema | - | Verifica sin conflictos |
| 6 | Sistema | - | Asigna árbitro al partido |
| 7 | Sistema | - | Notifica al árbitro |
| 8 | Árbitro | Confirma asistencia | Actualiza estado |

### 9.3 Flujos Alternos

#### FA-01: Certificación no válida

| Paso | Descripción |
|------|-------------|
| FA-01.1 | Organizador detecta certificación inválida |
| FA-01.2 | Rechaza solicitud con motivo |
| FA-01.3 | Candidato puede volver a aplicar con documento válido |

#### FA-02: Árbitro no disponible para asignación

| Paso | Descripción |
|------|-------------|
| FA-02.1 | Ningún árbitro cumple requisitos |
| FA-02.2 | Sistema alerta al organizador |
| FA-02.3 | Organizador asigna manualmente o reprograma |

#### FA-03: Árbitro rechaza asignación

| Paso | Descripción |
|------|-------------|
| FA-03.1 | Árbitro tiene conflicto no registrado |
| FA-03.2 | Solicita liberación con justificación |
| FA-03.3 | Sistema busca reemplazo |
| FA-03.4 | Si es recurrente, afecta evaluación |

### 9.4 Flujos de Excepción

#### FE-01: Árbitro no se presenta

| Paso | Descripción |
|------|-------------|
| FE-01.1 | Árbitro no llega al partido |
| FE-01.2 | Organizador marca como "No presentado" |
| FE-01.3 | Sanción automática (3 partidos) |
| FE-01.4 | Afecta negativamente evaluación |

---

## 10. 🔌 Puntos de Extensión

| ID | Punto de Extensión | Condición | Versión |
|----|-------------------|-----------|---------|
| PE-01 | Certificación en línea | Curso aprobado | v2.0 |
| PE-02 | Video análisis de jugadas | Solicitud de revisión | v3.0 |
| PE-03 | Chat con organizador | Durante partido | v2.5 |
| PE-04 | Cobro automatizado | Partido finalizado | v2.0 |

```mermaid
flowchart TB
    CU004[["CU-004\nRegistro\nÁrbitro"]]
    
    PE01[/"PE-01\nCertificación Online"/]
    PE02[/"PE-02\nVideo Review"/]
    PE03[/"PE-03\nChat Tiempo Real"/]
    PE04[/"PE-04\nPago Automático"/]
    
    CU004 -.->|"extend"| PE01
    CU004 -.->|"extend"| PE02
    CU004 -.->|"extend"| PE03
    CU004 -.->|"extend"| PE04
    
    style CU004 fill:#4CAF50,color:#fff
```

---

## 11. ⚙️ Requerimientos Especiales

### 11.1 Requerimientos de Rangos

| Rango | Partidos Req. | Evaluación Mín. | Puede Arbitrar |
|-------|---------------|-----------------|----------------|
| 🟢 NOVATO | 0-10 | N/A | Amistosos, Liga menor |
| 🔵 JUNIOR | 11-50 | ≥ 3.5/5 | Fase regular |
| 🟡 SENIOR | 51-150 | ≥ 4.0/5 | Cuartos de final |
| 🟠 ELITE | 151-300 | ≥ 4.3/5 | Semifinales |
| 🔴 MASTER | 301+ | ≥ 4.5/5 | Finales |

### 11.2 Requerimientos de Evaluación

| Criterio | Peso | Evaluador |
|----------|------|-----------|
| Conocimiento del reglamento | 30% | Organizador |
| Control del partido | 25% | Organizador |
| Imparcialidad | 20% | Capitanes |
| Comunicación | 15% | Capitanes |
| Puntualidad | 10% | Sistema |

### 11.3 Requerimientos de Rendimiento

| ID | Requerimiento | Métrica |
|----|---------------|---------|
| RP-01 | Algoritmo de asignación | < 5s para 50 partidos |
| RP-02 | Carga de disponibilidad | < 1s |
| RP-03 | Notificación de asignación | < 30s |
| RP-04 | Cálculo de rangos | < 10s para 1000 árbitros |

---

## 12. ✔️ Post-Condiciones

### 12.1 Post-Condiciones de Registro Exitoso

| ID | Post-Condición |
|----|----------------|
| POST-OK-01 | Árbitro creado con rango NOVATO |
| POST-OK-02 | Disponibilidad inicial guardada |
| POST-OK-03 | Documentos almacenados |
| POST-OK-04 | Árbitro aparece en pool de asignación |
| POST-OK-05 | Puede recibir asignaciones de partidos amistosos |

### 12.2 Post-Condiciones de Asignación Exitosa

| ID | Post-Condición |
|----|----------------|
| POST-ASG-01 | Partido tiene árbitro asignado |
| POST-ASG-02 | Árbitro notificado |
| POST-ASG-03 | Calendario del árbitro actualizado |
| POST-ASG-04 | No hay conflictos de horario |

---

## 13. 🔍 Validaciones

### 13.1 Validaciones de Registro

| Campo | Regla | Mensaje Error |
|-------|-------|---------------|
| `nombre_completo` | 5-100 caracteres | "Nombre inválido" |
| `fecha_nacimiento` | Mayor de 18 años | "Debes ser mayor de edad" |
| `certificacion` | PDF/JPG ≤5MB | "Formato o tamaño inválido" |
| `telefono` | 10 dígitos | "Teléfono inválido" |
| `email` | Formato válido | "Email inválido" |
| `disponibilidad` | Al menos 2 slots/semana | "Indica más disponibilidad" |

### 13.2 Validaciones de Asignación

```mermaid
flowchart TD
    V1{¿Árbitro activo?}
    V1 -->|No| E1[No asignable]
    V1 -->|Sí| V2{¿Disponible fecha/hora?}
    V2 -->|No| E2[Conflicto horario]
    V2 -->|Sí| V3{¿Rango suficiente?}
    V3 -->|No| E3[Rango insuficiente]
    V3 -->|Sí| V4{¿No arbitró mismos equipos <3 veces?}
    V4 -->|No| E4[Exceso con equipos]
    V4 -->|Sí| S[✅ Puede asignarse]
    
    style S fill:#4CAF50,color:#fff
```

---

## 14. ✨ Criterios de Aceptación

### 14.1 Criterios de Registro

```gherkin
Feature: CU-004 Registro de Árbitro

  @registro @happy-path
  Scenario: Registro exitoso de árbitro
    Given que soy mayor de 18 años
    And tengo certificación válida de arbitraje
    When completo el formulario de registro
    And subo mi certificación en PDF
    And indico mi disponibilidad semanal
    And envío mi solicitud
    Then mi solicitud queda en estado PENDIENTE
    And el organizador recibe notificación
```

```gherkin
  @aprobacion
  Scenario: Organizador aprueba árbitro
    Given existe solicitud pendiente de "Carlos Ruiz"
    And la certificación es válida
    When el organizador aprueba la solicitud
    Then se crea árbitro con rango NOVATO
    And Carlos recibe email de bienvenida
    And puede recibir asignaciones
```

### 14.2 Criterios de Asignación

```gherkin
  @asignacion @automatica
  Scenario: Asignación automática a partido regular
    Given el partido "Tigres vs Leones" es fase regular
    And requiere árbitro rango mínimo JUNIOR
    And hay 5 árbitros JUNIOR+ disponibles
    When el sistema ejecuta asignación automática
    Then selecciona árbitro con mejor evaluación
    And que no haya arbitrado a estos equipos >2 veces
    And notifica al árbitro seleccionado
```

```gherkin
  @asignacion @final
  Scenario: Asignación a partido de final
    Given el partido es "Final Copa Primavera"
    And requiere árbitro rango ELITE o MASTER
    When el sistema busca árbitros disponibles
    Then prioriza MASTER sobre ELITE
    And selecciona el de mayor evaluación
```

### 14.3 Criterios de Promoción

```gherkin
  @promocion
  Scenario Outline: Promoción automática de rango
    Given que soy árbitro con rango <rango_actual>
    And he arbitrado <partidos> partidos
    And mi evaluación promedio es <evaluacion>
    When el sistema ejecuta cálculo de rangos
    Then <resultado>

    Examples:
      | rango_actual | partidos | evaluacion | resultado |
      | NOVATO | 10 | 3.5 | No promovido (partidos insuficientes) |
      | NOVATO | 15 | 3.0 | No promovido (evaluación baja) |
      | NOVATO | 15 | 3.8 | Promovido a JUNIOR |
      | JUNIOR | 55 | 4.1 | Promovido a SENIOR |
      | SENIOR | 160 | 4.4 | Promovido a ELITE |
      | ELITE | 310 | 4.6 | Promovido a MASTER |
```

---

## 15. 🔗 Casos de Uso Asociados

```mermaid
flowchart TB
    CU004[["CU-004\nRegistro\nÁrbitro"]]
    CU005[["CU-005\nRegistro\nResultado"]]
    CU006[["CU-006\nCrear\nTorneo"]]
    
    CU006 -->|"genera"| Partidos
    Partidos -->|"requieren"| CU004
    CU004 -->|"arbitra"| CU005
    
    style CU004 fill:#4CAF50,color:#fff
```

| Caso de Uso | Relación | Descripción |
|-------------|----------|-------------|
| CU-005 | Relacionado | Árbitro registra resultados |
| CU-006 | Dependiente | Torneos generan necesidad de árbitros |
| CU-003 | Paralelo | Equipos y árbitros son independientes |

---

## 16. 📚 Glosario de Términos

| Término | Definición |
|---------|------------|
| **Árbitro** | Persona certificada que dirige partidos |
| **Rango** | Nivel jerárquico basado en experiencia |
| **Certificación** | Documento que acredita capacitación |
| **Asignación** | Designación de árbitro a un partido |
| **Evaluación** | Calificación del desempeño del árbitro |
| **Disponibilidad** | Horarios en que puede arbitrar |
| **Pool de Árbitros** | Conjunto de árbitros activos |
| **Promoción** | Ascenso a un rango superior |

---

## 17. 🛠️ Notas de Implementación

### 17.1 Endpoints API

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/v1/arbitros/solicitud` | Crear solicitud |
| GET | `/api/v1/arbitros/solicitudes` | Listar solicitudes (org) |
| PUT | `/api/v1/arbitros/solicitudes/:id/aprobar` | Aprobar |
| PUT | `/api/v1/arbitros/solicitudes/:id/rechazar` | Rechazar |
| GET | `/api/v1/arbitros/:id` | Obtener árbitro |
| PUT | `/api/v1/arbitros/:id/disponibilidad` | Actualizar disponibilidad |
| GET | `/api/v1/arbitros/:id/asignaciones` | Historial de partidos |
| POST | `/api/v1/partidos/:id/asignar-arbitro` | Asignación manual |

### 17.2 Modelo de Datos

```sql
CREATE TYPE rango_arbitro AS ENUM ('NOVATO', 'JUNIOR', 'SENIOR', 'ELITE', 'MASTER');

CREATE TABLE arbitros (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    nombre_completo VARCHAR(100) NOT NULL,
    fecha_nacimiento DATE NOT NULL,
    telefono VARCHAR(15),
    rango rango_arbitro DEFAULT 'NOVATO',
    partidos_totales INT DEFAULT 0,
    evaluacion_promedio DECIMAL(3,2) DEFAULT 0.00,
    certificacion_url VARCHAR(255),
    identificacion_url VARCHAR(255),
    estado VARCHAR(20) DEFAULT 'ACTIVO',
    fecha_promocion_rango TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE disponibilidad_arbitro (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    arbitro_id UUID REFERENCES arbitros(id),
    dia_semana INT CHECK (dia_semana BETWEEN 0 AND 6),
    hora_inicio TIME,
    hora_fin TIME,
    activo BOOLEAN DEFAULT TRUE
);

CREATE TABLE asignaciones_partido (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    partido_id UUID REFERENCES partidos(id),
    arbitro_id UUID REFERENCES arbitros(id),
    estado VARCHAR(20) DEFAULT 'ASIGNADO',
    confirmado_at TIMESTAMP,
    compensacion DECIMAL(10,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(partido_id, arbitro_id)
);

CREATE TABLE evaluaciones_arbitro (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asignacion_id UUID REFERENCES asignaciones_partido(id),
    evaluador_id UUID REFERENCES users(id),
    tipo_evaluador VARCHAR(20), -- 'CAPITAN', 'ORGANIZADOR'
    conocimiento_reglamento INT CHECK (conocimiento_reglamento BETWEEN 1 AND 5),
    control_partido INT CHECK (control_partido BETWEEN 1 AND 5),
    imparcialidad INT CHECK (imparcialidad BETWEEN 1 AND 5),
    comunicacion INT CHECK (comunicacion BETWEEN 1 AND 5),
    comentarios TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_arbitros_rango ON arbitros(rango);
CREATE INDEX idx_arbitros_estado ON arbitros(estado);
CREATE INDEX idx_disponibilidad_arbitro ON disponibilidad_arbitro(arbitro_id, dia_semana);
```

### 17.3 Algoritmo de Asignación

```typescript
interface ArbitroCandidate {
  id: string;
  rango: Rango;
  evaluacionPromedio: number;
  partidosConEquipos: number;
  distanciaKm: number;
}

async function asignarArbitro(partido: Partido): Promise<Arbitro | null> {
  // 1. Obtener rango mínimo según tipo de partido
  const rangoMinimo = getRangoMinimo(partido.tipo);
  
  // 2. Buscar árbitros disponibles
  const candidatos = await db.query(`
    SELECT a.*, 
           COUNT(ap.id) as partidos_con_equipos
    FROM arbitros a
    JOIN disponibilidad_arbitro d ON a.id = d.arbitro_id
    LEFT JOIN asignaciones_partido ap ON a.id = ap.arbitro_id
      AND ap.partido_id IN (SELECT id FROM partidos WHERE equipo_local_id IN (?, ?) OR equipo_visitante_id IN (?, ?))
    WHERE a.estado = 'ACTIVO'
      AND a.rango >= ?
      AND d.dia_semana = ?
      AND d.hora_inicio <= ? AND d.hora_fin >= ?
      AND NOT EXISTS (
        SELECT 1 FROM asignaciones_partido ap2 
        WHERE ap2.arbitro_id = a.id 
        AND ap2.partido_id IN (SELECT id FROM partidos WHERE fecha = ?)
      )
    GROUP BY a.id
    HAVING partidos_con_equipos < 3
    ORDER BY 
      CASE WHEN ? = 'FINAL' THEN a.rango END DESC,
      a.evaluacion_promedio DESC
    LIMIT 1
  `, [params]);
  
  if (candidatos.length === 0) {
    await notificarSinCobertura(partido);
    return null;
  }
  
  // 3. Asignar
  const arbitro = candidatos[0];
  await db.insert('asignaciones_partido', {
    partido_id: partido.id,
    arbitro_id: arbitro.id,
    estado: 'ASIGNADO'
  });
  
  // 4. Notificar
  await notificarAsignacion(arbitro, partido);
  
  return arbitro;
}
```

---

## 18. 🔀 Relación con Otros Requerimientos

| Este CU | Relación | Otro Elemento |
|---------|----------|---------------|
| CU-004 | Implementa | RF-004 |
| CU-004 | Aplica | RN-004-01 a RN-004-20 |
| CU-004 | Usa | DG-003 (ARBITRO) |
| CU-004 | Precede | CU-005 |

### Matriz de Trazabilidad

| Requisito | CU | RN | Pruebas |
|-----------|----|----|---------|
| Registro árbitro | CU-004.1 | RN-004-01,02 | TC-004-01 |
| Sistema de rangos | CU-004.2 | RN-004-05,06,07,08,09 | TC-004-02 |
| Asignación automática | CU-004.3 | RN-004-10,11,12 | TC-004-03 |
| Evaluación | CU-004.4 | RN-004-15,16 | TC-004-04 |
| Promoción | CU-004.5 | RN-004-17,18 | TC-004-05 |

---

## 19. 📎 Trazabilidad

| Elemento | Referencia | Enlace |
|----------|------------|--------|
| Requerimiento Funcional | RF-004 | [Ver RF-004](../03-requerimientos/RF-004-gestion-arbitros.md) |
| Reglas de Negocio | RN-004-XX | [Ver Reglas](../04-reglas-negocio/reglas-negocio.md#4-reglas-de-árbitros-rn-004-xx) |
| Diagrama ER | ARBITRO | [Ver DG-003](../05-diagramas/DG-003-entidad-relacion.md) |
| CU Relacionado | CU-005 | [Ver CU-005](./CU-005-registro-resultado.md) |
| Glosario | Términos | [Ver Glosario](../02-glosario/glosario.md) |

---

## 20. 🖼️ Mockups de Interfaz

### 20.1 Formulario de Solicitud

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 GESTDEPORT                                                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│                    🎯 SOLICITUD PARA SER ÁRBITRO                        │
│                                                                          │
│  DATOS PERSONALES                                                       │
│  ─────────────────                                                      │
│  Nombre completo *                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Carlos Eduardo Ruiz Martínez                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  Fecha de nacimiento *           Teléfono *                             │
│  ┌────────────────┐              ┌────────────────────────────────┐    │
│  │ 15/03/1990     │              │ 55 1234 5678                   │    │
│  └────────────────┘              └────────────────────────────────┘    │
│                                                                          │
│  DOCUMENTOS                                                             │
│  ─────────────────                                                      │
│  Certificación de arbitraje *                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ 📄 certificacion_tocho_2025.pdf                    [Eliminar]   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│  Formatos: PDF, JPG. Máximo 5MB                                        │
│                                                                          │
│  Identificación oficial *                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ [📷 Subir identificación]                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  DISPONIBILIDAD SEMANAL                                                 │
│  ─────────────────────                                                  │
│  │ Día       │ Mañana │ Tarde │ Noche │                                │
│  ├───────────┼────────┼───────┼───────┤                                │
│  │ Lunes     │   ☐   │   ☑   │   ☐   │                                │
│  │ Martes    │   ☐   │   ☐   │   ☐   │                                │
│  │ Miércoles │   ☐   │   ☑   │   ☐   │                                │
│  │ Jueves    │   ☐   │   ☐   │   ☐   │                                │
│  │ Viernes   │   ☐   │   ☑   │   ☑   │                                │
│  │ Sábado    │   ☑   │   ☑   │   ☐   │                                │
│  │ Domingo   │   ☑   │   ☑   │   ☐   │                                │
│                                                                          │
│  ☑ Acepto los términos y responsabilidades de ser árbitro              │
│                                                                          │
│          [CANCELAR]              [ENVIAR SOLICITUD]                     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 20.2 Panel del Árbitro

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 GESTDEPORT                          🎯 Carlos Ruiz | 🔵 JUNIOR     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ 🏆 PROGRESIÓN DE RANGO                                           │  │
│  │ NOVATO ══════ JUNIOR ══════ SENIOR ══════ ELITE ══════ MASTER   │  │
│  │         ✓        ●                                               │  │
│  │                                                                   │  │
│  │ Partidos: 23/50 para SENIOR      Evaluación: ⭐ 4.2/5.0         │  │
│  │ [████████░░░░░░░░░░] 46%                                         │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  📅 PRÓXIMAS ASIGNACIONES                                               │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ SAB 28 FEB | 10:00 | Tigres vs Leones | Campo Norte              │  │
│  │            | Fase Regular | $350                    [CONFIRMAR]  │  │
│  ├──────────────────────────────────────────────────────────────────┤  │
│  │ DOM 01 MAR | 14:00 | Águilas vs Pumas | Deportivo Sur           │  │
│  │            | Fase Regular | $350                    [CONFIRMAR]  │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  📊 MIS ESTADÍSTICAS                                                    │
│  ┌────────────────┬────────────────┬────────────────┐                  │
│  │ Partidos       │ Este mes       │ Evaluación     │                  │
│  │ Totales: 23    │ Arbitrados: 4  │ Promedio: 4.2  │                  │
│  │ Este año: 15   │ Pendientes: 2  │ Última: 4.5    │                  │
│  └────────────────┴────────────────┴────────────────┘                  │
│                                                                          │
│  [📆 Mi Disponibilidad]  [📜 Historial]  [💰 Mis Pagos]                │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | CU-004-registro-arbitro.md |
| **Versión** | v1.0.0-beta |
| **Última revisión** | 26/02/2026 |
