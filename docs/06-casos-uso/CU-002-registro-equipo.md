# CU-002: Registro de Equipo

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
| **ID** | CU-002 |
| **Nombre** | Registro de Equipo |
| **Versión** | v1.0.0-beta |
| **Fecha de Creación** | Febrero 2026 |
| **Última Actualización** | 26/02/2026 |
| **Estado** | En revisión |
| **Prioridad** | 🔴 Alta |
| **Complejidad** | 🟡 Media |
| **Sprint/Iteración** | Sprint 1 |
| **Autor** | Equipo de Análisis |
| **Dependencias** | CU-001 (Registro Jugador) |

### Estado del Documento

```
[████████░░░░░░░░░░░░] 40% - En Desarrollo
```

---

## 2. 📜 Histórico de Cambios

| Versión | Fecha | Autor | Descripción del Cambio | Tipo |
|---------|-------|-------|------------------------|------|
| v0.1.0-alpha | 18/02/2026 | Analista | Creación inicial | Nueva |
| v0.2.0-alpha | 22/02/2026 | Analista | Agregados diagramas | Mejora |
| v1.0.0-beta | 26/02/2026 | Equipo | Documento completo | Mayor |

---

## 3. 📖 Introducción del Requerimiento Funcional

### 3.1 Contexto del Negocio

El **Sistema GestDeport** requiere que los jugadores puedan organizarse en equipos para participar en torneos de Tocho Bandera. Un equipo:

- Es creado por un jugador verificado que se convierte en **Capitán**
- Puede tener entre 5 y 15 jugadores en su roster
- Tiene un nombre único en el sistema
- Puede inscribirse a múltiples torneos

### 3.2 Problema que Resuelve

| Problema Actual | Solución Propuesta |
|-----------------|-------------------|
| Equipos sin registro formal | Base de datos de equipos oficial |
| Sin control de roster | Gestión de jugadores por equipo |
| Responsabilidad difusa | Rol de Capitán definido |
| Nombres duplicados | Validación de unicidad |

### 3.3 Beneficios Esperados

- ✅ Organización formal de equipos
- ✅ Control de roster con límites definidos
- ✅ Responsabilidad clara del Capitán
- ✅ Base para inscripción a torneos

---

## 4. 🎯 Objetivo Principal del Requerimiento

### 4.1 Objetivo General

> **Permitir a jugadores verificados crear equipos de Tocho Bandera, asignando un Capitán responsable y permitiendo la gestión del roster de jugadores.**

### 4.2 Objetivos Específicos

| # | Objetivo | Métrica de Éxito |
|---|----------|------------------|
| O1 | Crear equipo con nombre único | 0 duplicados |
| O2 | Asignar capitán automáticamente | 100% equipos con capitán |
| O3 | Permitir gestión de roster | 5-15 jugadores por equipo |
| O4 | Permitir invitar jugadores | Sistema de invitaciones funcional |
| O5 | Validar números de jersey únicos | 0 duplicados por equipo |

### 4.3 Alcance

#### Incluido (In Scope)
- ✅ Creación de equipo
- ✅ Asignación de capitán
- ✅ Subida de logo
- ✅ Invitación de jugadores
- ✅ Gestión de roster
- ✅ Transferencia de capitanía

#### Excluido (Out of Scope)
- ❌ Fusión de equipos (v2.0)
- ❌ Estadísticas históricas de equipo (v2.0)
- ❌ Jerarquía de roles múltiples (v3.0)

---

## 5. 📊 Diagramas del Sistema

### 5.1 Diagrama de Caso de Uso

```mermaid
flowchart LR
    subgraph Sistema["🖥️ Sistema GestDeport"]
        UC1((CU-002\nCrear\nEquipo))
        UC2((Invitar\nJugador))
        UC3((Gestionar\nRoster))
        UC4((Transferir\nCapitanía))
    end

    subgraph Actores["👥 Actores"]
        A1[/"👤 Jugador\nVerificado"/]
        A2[/"⭐ Capitán"/]
        A3[/"📧 Sistema\nNotificaciones"/]
    end

    A1 -->|"Crea equipo"| UC1
    UC1 -->|"se convierte en"| A2
    A2 -->|"gestiona"| UC2
    A2 -->|"administra"| UC3
    A2 -->|"puede"| UC4
    A3 -.->|"notifica"| UC2

    style UC1 fill:#4CAF50,color:#fff
    style A2 fill:#FFC107,color:#000
```

### 5.2 Diagrama de Secuencia

```mermaid
sequenceDiagram
    autonumber
    
    actor J as 👤 Jugador
    participant W as 🌐 Frontend
    participant API as ⚙️ API REST
    participant V as 🔍 Validador
    participant DB as 🗄️ Base Datos
    participant S as 📦 Storage
    participant N as 📧 Notificaciones

    rect rgb(240, 248, 255)
        Note over J,W: Fase 1: Acceso al Formulario
        J->>W: Accede a "Crear equipo"
        W->>API: Verificar sesión y permisos
        API->>DB: ¿Es jugador verificado?
        DB-->>API: Sí, verificado
        API->>DB: ¿Ya es capitán de otro equipo?
        DB-->>API: No es capitán
        API-->>W: Puede crear equipo
        W->>J: Muestra formulario
    end

    rect rgb(255, 248, 240)
        Note over J,V: Fase 2: Ingreso de Datos
        J->>W: Ingresa nombre del equipo
        W->>API: Verificar disponibilidad nombre
        API->>DB: SELECT WHERE nombre = ?
        DB-->>API: Nombre disponible
        API-->>W: ✓ Nombre válido
        J->>W: Selecciona categoría
        J->>W: Sube logo (opcional)
        W->>S: Almacenar imagen
        S-->>W: URL del logo
    end

    rect rgb(240, 255, 240)
        Note over W,DB: Fase 3: Creación del Equipo
        J->>W: Confirma creación
        W->>API: POST /api/v1/equipos
        API->>DB: INSERT equipo
        DB-->>API: equipo_id
        API->>DB: INSERT equipo_jugador (capitán=true)
        DB-->>API: OK
        API-->>W: 201 Created
        W-->>J: Equipo creado exitosamente
    end

    rect rgb(255, 240, 245)
        Note over J,N: Fase 4: Invitar Jugadores
        J->>W: Buscar jugador para invitar
        W->>API: GET /api/v1/jugadores?q=nombre
        API->>DB: SELECT jugadores
        DB-->>API: Lista de jugadores
        API-->>W: Resultados búsqueda
        J->>W: Selecciona jugador
        J->>W: Enviar invitación
        W->>API: POST /api/v1/invitaciones
        API->>DB: INSERT invitacion
        API->>N: Enviar notificación
        N-->>J: Email de invitación enviado
    end
```

### 5.3 Diagrama de Flujo Principal

```mermaid
flowchart TD
    START([🚀 INICIO]) --> A{¿Usuario autenticado?}
    A -->|No| B[Redirigir a login]
    A -->|Sí| C{¿Cuenta verificada?}
    
    C -->|No| D[Solicitar verificación]
    C -->|Sí| E{¿Ya es capitán?}
    
    E -->|Sí| F[Mostrar: Ya eres capitán de X]
    F --> G{¿Transferir capitanía?}
    G -->|No| H[Ir a gestión de equipo]
    G -->|Sí| I[Flujo transferencia]
    I --> J[Puede crear nuevo equipo]
    
    E -->|No| J
    J --> K[Mostrar formulario]
    K --> L[Ingresar nombre equipo]
    L --> M{¿Nombre disponible?}
    
    M -->|No| N[Error: nombre en uso]
    N --> O[Sugerir nombres similares]
    O --> L
    
    M -->|Sí| P[Seleccionar categoría]
    P --> Q[Subir logo opcional]
    Q --> R[Agregar descripción]
    R --> S[Confirmar creación]
    S --> T[Crear equipo en BD]
    T --> U[Asignar como capitán]
    U --> V[Mostrar página del equipo]
    V --> W([🏁 FIN])

    style START fill:#4CAF50,color:#fff
    style W fill:#4CAF50,color:#fff
```

### 5.4 Diagrama de Estado

```mermaid
stateDiagram-v2
    [*] --> Formulario: Jugador accede

    state Formulario {
        [*] --> Vacío
        Vacío --> NombreIngresado: Escribe nombre
        NombreIngresado --> ValidandoNombre: Pierde foco
        ValidandoNombre --> NombreDisponible: Único
        ValidandoNombre --> NombreOcupado: Duplicado
        NombreOcupado --> NombreIngresado: Cambia nombre
        NombreDisponible --> CategoríaSeleccionada: Selecciona
        CategoríaSeleccionada --> LogoSubido: Sube logo
        CategoríaSeleccionada --> ListoParaCrear: Sin logo
        LogoSubido --> ListoParaCrear: Logo procesado
    }

    ListoParaCrear --> Creando: Click crear
    Creando --> Error: Falla
    Error --> Formulario: Reintentar
    Creando --> EquipoCreado: Éxito

    state EquipoCreado {
        [*] --> SinJugadores
        SinJugadores --> InvitandoJugadores: Invita
        InvitandoJugadores --> ConJugadores: Aceptan
        ConJugadores --> ListoParaTorneo: >= 5 jugadores
    end

    ListoParaTorneo --> [*]: Puede inscribirse

    style ListoParaTorneo fill:#4CAF50,color:#fff
    style EquipoCreado fill:#2196F3,color:#fff
```

### 5.5 Diagrama de Actividades (BPMN)

```mermaid
flowchart TB
    subgraph LANE_CAPITAN["⭐ CAPITÁN"]
        C1([○ Inicio])
        C2[Acceder a crear equipo]
        C3[Ingresar nombre]
        C4[Seleccionar categoría]
        C5[Subir logo]
        C6[Confirmar creación]
        C7[Buscar jugadores]
        C8[Enviar invitaciones]
        C9([◉ Equipo listo])
    end

    subgraph LANE_SISTEMA["⚙️ SISTEMA"]
        S1[Verificar permisos]
        S2{¿Puede crear?}
        S3[Validar nombre único]
        S4{¿Disponible?}
        S5[Procesar logo]
        S6[Crear equipo BD]
        S7[Asignar capitanía]
        S8[Buscar en BD]
        S9[Crear invitación]
    end

    subgraph LANE_JUGADOR["👤 JUGADOR INVITADO"]
        J1[Recibe notificación]
        J2{¿Acepta?}
        J3[Se une al equipo]
        J4[Rechaza invitación]
    end

    C1 --> C2 --> S1 --> S2
    S2 -->|No| C2
    S2 -->|Sí| C3 --> S3 --> S4
    S4 -->|No| C3
    S4 -->|Sí| C4 --> C5 --> S5
    S5 --> C6 --> S6 --> S7 --> C7
    C7 --> S8 --> C8 --> S9 --> J1
    J1 --> J2
    J2 -->|Sí| J3 --> C9
    J2 -->|No| J4

    style C1 fill:#4CAF50,color:#fff
    style C9 fill:#4CAF50,color:#fff
```

### 5.6 Diagrama de Decisión

```mermaid
flowchart TD
    subgraph DECISIONES["🔀 Árbol de Decisiones"]
        D1{¿Usuario autenticado?}
        D1 -->|No| R1[Redirigir a login]
        D1 -->|Sí| D2{¿Cuenta verificada?}
        
        D2 -->|No| R2[Solicitar verificación]
        D2 -->|Sí| D3{¿Ya es capitán?}
        
        D3 -->|Sí| D4{¿Quiere transferir?}
        D4 -->|No| R3[Gestionar equipo actual]
        D4 -->|Sí| R4[Flujo transferencia]
        
        D3 -->|No| D5{¿Nombre disponible?}
        
        D5 -->|No| R5[Sugerir alternativas]
        D5 -->|Sí| D6{¿Logo válido?}
        
        D6 -->|No| R6[Error formato/tamaño]
        D6 -->|Sí| R7[✅ Crear equipo]
    end

    style R7 fill:#4CAF50,color:#fff
```

### 5.7 Diagrama de Arquitectura

```mermaid
flowchart TB
    subgraph CLIENTE["📱 CLIENTE"]
        C1[Formulario Crear Equipo]
        C2[Gestión de Roster]
        C3[Panel de Invitaciones]
    end

    subgraph API["⚙️ API"]
        A1[/equipos]
        A2[/equipos/:id/jugadores]
        A3[/invitaciones]
    end

    subgraph SERVICES["🔧 SERVICIOS"]
        SVC1[Equipo Service]
        SVC2[Roster Service]
        SVC3[Invitación Service]
        SVC4[Notificación Service]
    end

    subgraph STORAGE["📦 ALMACENAMIENTO"]
        DB1[(PostgreSQL)]
        S3[(S3/CDN\nLogos)]
    end

    C1 --> A1 --> SVC1 --> DB1
    C2 --> A2 --> SVC2 --> DB1
    C3 --> A3 --> SVC3 --> DB1
    SVC3 --> SVC4
    SVC1 --> S3

    style SVC1 fill:#4CAF50,color:#fff
```

---

## 6. 👥 Actores Involucrados

### 6.1 Actor Principal

| Atributo | Descripción |
|----------|-------------|
| **Nombre** | Jugador Verificado |
| **Tipo** | Humano, Interno |
| **Descripción** | Usuario con cuenta verificada que desea crear un equipo |
| **Responsabilidades** | Proporcionar datos del equipo, gestionar roster |
| **Prerrequisito** | Haber completado CU-001 y verificado email |

### 6.2 Actores Secundarios

| Actor | Tipo | Descripción |
|-------|------|-------------|
| 📧 **Sistema Notificaciones** | Sistema | Envía invitaciones por email |
| 📦 **Servicio Storage** | Sistema | Almacena logos de equipos |
| 👤 **Jugador Invitado** | Humano | Recibe y responde invitaciones |

### 6.3 Stakeholders

| Stakeholder | Interés |
|-------------|---------|
| Organizador de Torneos | Equipos formales para competir |
| Jugadores | Pertenecer a equipos organizados |
| Patrocinadores | Equipos identificables con logo |

---

## 7. 🔄 Diagrama de Actividades Detallado

```mermaid
flowchart TD
    subgraph CREAR["📝 Crear Equipo"]
        A1[Verificar sesión activa]
        A2[Verificar cuenta verificada]
        A3[Verificar no es capitán actual]
        A4[Mostrar formulario]
        A5[Validar nombre único]
        A6[Procesar logo si existe]
        A7[Crear registro equipo]
        A8[Crear relación capitán]
    end

    subgraph INVITAR["📨 Invitar Jugadores"]
        B1[Buscar jugadores disponibles]
        B2[Seleccionar jugador]
        B3[Crear invitación]
        B4[Enviar notificación]
        B5{¿Jugador acepta?}
        B6[Agregar al roster]
        B7[Asignar número jersey]
    end

    subgraph GESTIONAR["⚙️ Gestionar Roster"]
        C1[Ver lista de jugadores]
        C2[Modificar números]
        C3[Remover jugador]
        C4[Ver estadísticas]
    end

    A1 --> A2 --> A3 --> A4 --> A5 --> A6 --> A7 --> A8
    A8 --> B1 --> B2 --> B3 --> B4 --> B5
    B5 -->|Sí| B6 --> B7
    B5 -->|No| B1
    B7 --> C1 --> C2 & C3 & C4
```

---

## 8. ✅ Precondiciones

### 8.1 Precondiciones del Sistema

| ID | Precondición | Tipo |
|----|--------------|------|
| PRE-SYS-01 | Sistema operativo | Obligatoria |
| PRE-SYS-02 | Servicio de storage disponible | Obligatoria |
| PRE-SYS-03 | Servicio de notificaciones activo | Obligatoria |

### 8.2 Precondiciones del Usuario

| ID | Precondición | Tipo |
|----|--------------|------|
| PRE-USR-01 | Usuario tiene cuenta verificada (CU-001 completado) | Obligatoria |
| PRE-USR-02 | Usuario ha iniciado sesión | Obligatoria |
| PRE-USR-03 | Usuario NO es capitán de otro equipo activo | Obligatoria |
| PRE-USR-04 | Usuario acepta responsabilidades de capitán | Obligatoria |

---

## 9. 📝 Flujo de Eventos

### 9.1 Flujo Básico

| Paso | Actor | Acción | Sistema |
|------|-------|--------|---------|
| 1 | Jugador | Accede a "Crear equipo" | Verifica permisos |
| 2 | Sistema | - | Muestra formulario |
| 3 | Jugador | Ingresa nombre del equipo | Valida disponibilidad |
| 4 | Jugador | Selecciona categoría principal | Registra selección |
| 5 | Jugador | Sube logo (opcional) | Procesa y almacena |
| 6 | Jugador | Agrega descripción | - |
| 7 | Jugador | Confirma creación | - |
| 8 | Sistema | - | Crea equipo en BD |
| 9 | Sistema | - | Asigna usuario como capitán |
| 10 | Sistema | - | Muestra página del equipo |

### 9.2 Flujos Alternos

#### FA-01: Nombre ya existe

| Paso | Descripción |
|------|-------------|
| FA-01.1 | Sistema detecta nombre duplicado |
| FA-01.2 | Muestra error "Nombre ya en uso" |
| FA-01.3 | Sugiere nombres similares disponibles |
| FA-01.4 | Usuario elige nuevo nombre |

#### FA-02: Usuario ya es capitán

| Paso | Descripción |
|------|-------------|
| FA-02.1 | Sistema detecta que usuario es capitán |
| FA-02.2 | Muestra "Ya eres capitán de [Equipo]" |
| FA-02.3 | Ofrece gestionar equipo actual |
| FA-02.4 | O transferir capitanía primero |

#### FA-03: Error en logo

| Paso | Descripción |
|------|-------------|
| FA-03.1 | Logo excede 2MB o formato inválido |
| FA-03.2 | Muestra error específico |
| FA-03.3 | Usuario puede subir otro o continuar sin logo |

### 9.3 Flujos de Excepción

#### FE-01: Error de almacenamiento

| Paso | Descripción |
|------|-------------|
| FE-01.1 | Falla servicio de storage |
| FE-01.2 | Se crea equipo sin logo |
| FE-01.3 | Se notifica para subir después |

---

## 10. 🔌 Puntos de Extensión

| ID | Punto de Extensión | Condición | Versión |
|----|-------------------|-----------|---------|
| PE-01 | Importar roster de Excel | Usuario tiene archivo | v2.0 |
| PE-02 | Invitación por código QR | Usuario escanea QR | v2.0 |
| PE-03 | Múltiples capitanes | Equipo grande | v3.0 |
| PE-04 | Plantillas de equipo | Usuario selecciona plantilla | v2.5 |

```mermaid
flowchart TB
    CU002[["CU-002\nRegistro Equipo"]]
    
    PE01[/"PE-01\nImportar Excel"/]
    PE02[/"PE-02\nCódigo QR"/]
    PE03[/"PE-03\nMulti-Capitán"/]
    
    CU002 -.->|"extend"| PE01
    CU002 -.->|"extend"| PE02
    CU002 -.->|"extend"| PE03
    
    style CU002 fill:#4CAF50,color:#fff
```

---

## 11. ⚙️ Requerimientos Especiales

### 11.1 Requerimientos de Almacenamiento

| ID | Requerimiento | Especificación |
|----|---------------|----------------|
| RA-01 | Logo máximo | 2MB |
| RA-02 | Formatos logo | JPG, PNG, WEBP |
| RA-03 | Dimensión logo | Redimensionar a 200x200px |
| RA-04 | Thumbnail | Generar 50x50px |

### 11.2 Requerimientos de Rendimiento

| ID | Requerimiento | Métrica |
|----|---------------|---------|
| RP-01 | Verificación nombre | < 500ms |
| RP-02 | Subida de logo | < 5s |
| RP-03 | Creación de equipo | < 2s |
| RP-04 | Búsqueda jugadores | < 1s |

### 11.3 Requerimientos de Negocio

| ID | Requerimiento |
|----|---------------|
| RN-01 | Nombre único en todo el sistema |
| RN-02 | Un jugador = un equipo como capitán |
| RN-03 | Roster mínimo 5, máximo 15 jugadores |
| RN-04 | Números de jersey únicos por equipo (1-99) |

---

## 12. ✔️ Post-Condiciones

### 12.1 Post-Condiciones de Éxito

| ID | Post-Condición |
|----|----------------|
| POST-OK-01 | Equipo creado en BD con ID único |
| POST-OK-02 | Usuario asignado como capitán |
| POST-OK-03 | Usuario agregado al roster del equipo |
| POST-OK-04 | Logo almacenado (si se proporcionó) |
| POST-OK-05 | Equipo visible en búsquedas |
| POST-OK-06 | Equipo disponible para inscripción a torneos |

### 12.2 Post-Condiciones de Fracaso

| ID | Post-Condición |
|----|----------------|
| POST-FAIL-01 | No se crea equipo |
| POST-FAIL-02 | Usuario puede reintentar |
| POST-FAIL-03 | Error registrado en logs |

---

## 13. 🔍 Validaciones

### 13.1 Validaciones de Entrada

| Campo | Regla | Mensaje Error |
|-------|-------|---------------|
| `nombre` | 3-50 caracteres | "Nombre debe tener entre 3 y 50 caracteres" |
| `nombre` | Único en BD | "Este nombre ya está en uso" |
| `nombre` | Alfanumérico + espacios + guiones | "Solo letras, números, espacios y guiones" |
| `categoria` | Valor de enum | "Selecciona una categoría" |
| `logo` | JPG/PNG/WEBP, ≤2MB | "Formato inválido o archivo muy grande" |
| `descripcion` | ≤500 caracteres | "Descripción muy larga" |

### 13.2 Validaciones de Negocio

```mermaid
flowchart TD
    V1{¿Usuario verificado?}
    V1 -->|No| E1[Verificar cuenta primero]
    V1 -->|Sí| V2{¿Ya es capitán?}
    V2 -->|Sí| E2[Transferir capitanía]
    V2 -->|No| V3{¿Nombre único?}
    V3 -->|No| E3[Elegir otro nombre]
    V3 -->|Sí| S[✅ Puede crear]
    
    style S fill:#4CAF50,color:#fff
```

### 13.3 Validaciones de Seguridad

| ID | Validación | Implementación |
|----|------------|----------------|
| VS-01 | Sanitización nombre | Prevenir XSS |
| VS-02 | Verificar sesión | JWT válido |
| VS-03 | Rate limiting | 3 equipos/usuario/día |
| VS-04 | Validar imagen | Verificar contenido real |

---

## 14. ✨ Criterios de Aceptación

### 14.1 Criterios Principales

```gherkin
Feature: CU-002 Registro de Equipo

  @principal @happy-path
  Scenario: Creación exitosa de equipo
    Given que soy un jugador verificado
    And no soy capitán de otro equipo
    And he iniciado sesión
    When accedo a "Crear equipo"
    And ingreso nombre "Tigres FC"
    And el nombre está disponible
    And selecciono categoría "Varonil"
    And subo un logo válido
    And confirmo la creación
    Then el equipo "Tigres FC" es creado
    And soy asignado como capitán
    And aparezco en el roster del equipo
    And veo la página de mi equipo
```

```gherkin
  @validacion @nombre
  Scenario: Rechazo por nombre duplicado
    Given que existe el equipo "Águilas Doradas"
    When intento crear equipo con nombre "Águilas Doradas"
    Then el sistema muestra "Este nombre ya está en uso"
    And sugiere nombres como "Águilas Doradas 2"
    And no se crea el equipo
```

```gherkin
  @validacion @capitan
  Scenario: Usuario ya es capitán
    Given que soy capitán del equipo "Leones FC"
    When intento crear un nuevo equipo
    Then el sistema muestra "Ya eres capitán de Leones FC"
    And ofrece "Gestionar mi equipo"
    And ofrece "Transferir capitanía"
```

### 14.2 Criterios de Invitación

```gherkin
  @invitacion
  Scenario: Invitar jugador exitosamente
    Given que soy capitán de "Tigres FC"
    When busco al jugador "Juan Pérez"
    And envío invitación
    Then Juan recibe email de invitación
    And la invitación aparece como "Pendiente"
    
  @invitacion @aceptar
  Scenario: Jugador acepta invitación
    Given que recibí invitación de "Tigres FC"
    When acepto la invitación
    Then soy agregado al roster de "Tigres FC"
    And puedo seleccionar mi número de jersey
```

---

## 15. 🔗 Casos de Uso Asociados

```mermaid
flowchart TB
    CU001[["CU-001\nRegistro Jugador"]]
    CU002[["CU-002\nRegistro Equipo"]]
    CU003[["CU-003\nInscripción Torneo"]]
    
    CU001 -->|"precede"| CU002
    CU002 -->|"precede"| CU003
    
    style CU002 fill:#4CAF50,color:#fff
```

| Caso de Uso | Relación | Descripción |
|-------------|----------|-------------|
| CU-001 | Prerrequisito | Jugador debe estar registrado |
| CU-003 | Siguiente | Equipo puede inscribirse a torneos |
| CU-010 | Relacionado | Login requerido |

---

## 16. 📚 Glosario de Términos

| Término | Definición |
|---------|------------|
| **Equipo** | Grupo de jugadores organizados para competir |
| **Capitán** | Jugador responsable de administrar el equipo |
| **Roster** | Lista de jugadores que pertenecen al equipo |
| **Invitación** | Solicitud para unirse a un equipo |
| **Categoría Principal** | Clasificación por defecto del equipo |

---

## 17. 🛠️ Notas de Implementación

### 17.1 Endpoints API

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/v1/equipos` | Crear equipo |
| GET | `/api/v1/equipos/:id` | Obtener equipo |
| PUT | `/api/v1/equipos/:id` | Actualizar equipo |
| POST | `/api/v1/equipos/:id/invitaciones` | Invitar jugador |
| GET | `/api/v1/equipos/:id/roster` | Obtener roster |

### 17.2 Modelo de Datos

```sql
CREATE TABLE equipos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(50) UNIQUE NOT NULL,
    categoria_principal VARCHAR(20) NOT NULL,
    logo_url VARCHAR(255),
    descripcion TEXT,
    capitan_id UUID REFERENCES jugadores(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE equipo_jugadores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equipo_id UUID REFERENCES equipos(id),
    jugador_id UUID REFERENCES jugadores(id),
    numero_jersey INT CHECK (numero_jersey BETWEEN 1 AND 99),
    es_capitan BOOLEAN DEFAULT FALSE,
    fecha_ingreso DATE DEFAULT CURRENT_DATE,
    estado VARCHAR(20) DEFAULT 'ACTIVO',
    UNIQUE(equipo_id, numero_jersey),
    UNIQUE(equipo_id, jugador_id)
);
```

---

## 18. 🔀 Relación con Otros Requerimientos

| Este CU | Relación | Otro Elemento |
|---------|----------|---------------|
| CU-002 | Implementa | RF-002 |
| CU-002 | Aplica | RN-002-01 a RN-002-10 |
| CU-002 | Usa | DG-003 (EQUIPO) |
| CU-002 | Requiere | CU-001 |
| CU-002 | Precede | CU-003 |

---

## 19. 📎 Trazabilidad

| Elemento | Referencia | Enlace |
|----------|------------|--------|
| Requerimiento Funcional | RF-002 | [Ver RF-002](../03-requerimientos/RF-002-registro-equipos.md) |
| Reglas de Negocio | RN-002-XX | [Ver Reglas](../04-reglas-negocio/reglas-negocio.md#2-reglas-de-equipos-rn-002-xx) |
| Diagrama ER | EQUIPO | [Ver DG-003](../05-diagramas/DG-003-entidad-relacion.md) |
| CU Anterior | CU-001 | [Ver CU-001](./CU-001-registro-jugador.md) |
| CU Siguiente | CU-003 | [Ver CU-003](./CU-003-inscripcion-torneo.md) |

---

## 20. 🖼️ Mockups de Interfaz

### 20.1 Formulario Crear Equipo

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 GESTDEPORT                                                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│                         CREAR NUEVO EQUIPO                              │
│                                                                          │
│  ┌─────────────────────┐                                                │
│  │                     │   Nombre del equipo *                          │
│  │      📷 LOGO        │   ┌─────────────────────────────────────────┐ │
│  │   Click para subir  │   │ Tigres FC                          ✓    │ │
│  │                     │   └─────────────────────────────────────────┘ │
│  │   JPG/PNG, máx 2MB  │   ✓ Nombre disponible                        │
│  └─────────────────────┘                                                │
│                                                                          │
│  Categoría principal *                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ ○ Varonil   ● Mixto   ○ Femenil                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  Colores del uniforme                                                   │
│  Principal: [🔵]    Secundario: [⚪]                                    │
│                                                                          │
│  Descripción (opcional)                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Equipo fundado en 2026, jugamos los fines de semana en CDMX... │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│  0/500 caracteres                                                       │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ ⚠️ Al crear el equipo serás asignado como CAPITÁN               │   │
│  │    Podrás invitar jugadores después de crear el equipo         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│          [CANCELAR]              [CREAR EQUIPO]                         │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 20.2 Gestión de Roster

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 TIGRES FC                                    [Editar] [Invitar +]   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ROSTER DEL EQUIPO                              Jugadores: 8/15         │
│                                                                          │
│  │ #  │ Jugador              │ Posición  │ Estado  │ Acciones │        │
│  ├────┼──────────────────────┼───────────┼─────────┼──────────┤        │
│  │ 10 │ ⭐ Juan Pérez        │ QB        │ Activo  │ [···]    │        │
│  │  7 │ Carlos López         │ Receptor  │ Activo  │ [···]    │        │
│  │ 21 │ Miguel Torres        │ Receptor  │ Activo  │ [···]    │        │
│  │ 55 │ Roberto Díaz         │ Línea     │ Activo  │ [···]    │        │
│  │  3 │ Luis Ramírez         │ Rusher    │ Activo  │ [···]    │        │
│  │ 88 │ Pedro Sánchez        │ Receptor  │ Activo  │ [···]    │        │
│  │ 12 │ Ana García           │ QB        │ Activo  │ [···]    │        │
│  │ 99 │ María López          │ Receptor  │ Activo  │ [···]    │        │
│                                                                          │
│  ⭐ = Capitán                                                           │
│                                                                          │
│  INVITACIONES PENDIENTES (2)                                            │
│  ├── Diego Hernández - Enviada hace 2 días - [Reenviar] [Cancelar]     │
│  └── Laura Martínez - Enviada hace 1 día - [Reenviar] [Cancelar]       │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | CU-002-registro-equipo.md |
| **Versión** | v1.0.0-beta |
| **Última revisión** | 26/02/2026 |
