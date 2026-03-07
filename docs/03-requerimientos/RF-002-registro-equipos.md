# RF-002: Registro de Equipos

---

## Índice del Documento

### Secciones Principales

- [1. 📋 Información General](#1--información-general)
- [2. 📜 Histórico de Cambios](#2--histórico-de-cambios)
- [3. 📖 Introducción del Requerimiento](#3--introducción-del-requerimiento)
- [4. 🎯 Objetivo Principal](#4--objetivo-principal)
- [5. 📊 Diagramas del Requerimiento](#5--diagramas-del-requerimiento)
- [6. 📝 Especificación de Datos](#6--especificación-de-datos)
- [7. ✅ Validaciones](#7--validaciones)
- [8. 🔒 Reglas de Negocio](#8--reglas-de-negocio)
- [9. ⚙️ Requerimientos No Funcionales](#9--requerimientos-no-funcionales)
- [10. 🖼️ Mockups de Interfaz](#10--mockups-de-interfaz)
- [11. ✨ Criterios de Aceptación](#11--criterios-de-aceptación)
- [12. 🛠️ Especificación Técnica](#12--especificación-técnica)
- [13. 🧪 Casos de Prueba](#13--casos-de-prueba)
- [14. 📎 Trazabilidad](#14--trazabilidad)

---

## Significado de Versiones

| Versión | Etiqueta | Descripción |
|---------|----------|-------------|
| v1.0.0-alpha | Interno | Funcionalidad incompleta |
| v1.0.0-beta | QA/UAT | Candidata para pruebas |
| v1.0.0-rc | Pre-producción | Release Candidate |
| v1.0.0-MVP | Producción | Versión mínima funcional |

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **ID** | RF-002 |
| **Nombre** | Registro y Gestión de Equipos |
| **Módulo** | Gestión de Equipos |
| **Versión** | v1.0.0-beta |
| **Fecha Creación** | Febrero 2026 |
| **Última Actualización** | 26/02/2026 |
| **Estado** | En Desarrollo |
| **Prioridad** | 🔴 Alta |
| **Complejidad** | 🟡 Media |
| **Sprint** | Sprint 1 |
| **Autor** | Equipo de Análisis |
| **Caso de Uso** | [CU-002](../06-casos-uso/CU-002-registro-equipo.md) |

### Estado del Requerimiento

```
[████████████░░░░░░░░] 60% - En Desarrollo
```

---

## 2. 📜 Histórico de Cambios

| Versión | Fecha | Autor | Descripción | Tipo |
|---------|-------|-------|-------------|------|
| v0.1.0 | 19/02/2026 | Analista | Creación inicial | Nueva |
| v0.2.0 | 23/02/2026 | Analista | Sistema de invitaciones | Mejora |
| v1.0.0-beta | 26/02/2026 | Equipo | Documento completo | Mayor |

---

## 3. 📖 Introducción del Requerimiento

### 3.1 Descripción General

El sistema debe permitir que jugadores verificados creen equipos de Tocho Bandera, convirtiéndose en capitanes responsables de:

- Administrar la información del equipo
- Gestionar el roster de jugadores (5-15 miembros)
- Invitar jugadores al equipo
- Asignar números de jersey únicos
- Representar al equipo en inscripciones a torneos

### 3.2 Contexto del Negocio

```mermaid
flowchart LR
    subgraph ANTES["❌ SIN SISTEMA"]
        A1[Equipos informales]
        A2[Sin control roster]
        A3[Comunicación difícil]
        A4[Sin responsable claro]
    end

    subgraph DESPUES["✅ CON GESTDEPORT"]
        B1[Equipos registrados]
        B2[Roster controlado]
        B3[Invitaciones digitales]
        B4[Capitán responsable]
    end

    ANTES -->|"Transformación"| DESPUES
```

### 3.3 Beneficios Esperados

- ✅ Organización formal de equipos
- ✅ Control de roster con límites definidos
- ✅ Sistema de invitaciones digital
- ✅ Responsabilidad clara del capitán
- ✅ Números de jersey únicos garantizados

---

## 4. 🎯 Objetivo Principal

### 4.1 Objetivo General

> **Permitir la creación y gestión de equipos de Tocho Bandera con un sistema de capitanía, roster controlado e invitaciones digitales a jugadores.**

### 4.2 Objetivos Específicos

| # | Objetivo | Métrica | Meta |
|---|----------|---------|------|
| O1 | Crear equipos con nombre único | Nombres duplicados | 0 |
| O2 | Asignar capitán automáticamente | Equipos sin capitán | 0 |
| O3 | Gestionar roster | Jugadores por equipo | 5-15 |
| O4 | Sistema de invitaciones | Invitaciones enviadas | 100% entregadas |
| O5 | Números de jersey únicos | Duplicados por equipo | 0 |

### 4.3 Alcance Funcional

#### ✅ Incluido (In Scope)

| Funcionalidad | Descripción |
|---------------|-------------|
| Creación de equipo | Nombre, categoría, logo |
| Asignación de capitán | Creador automáticamente |
| Gestión de roster | Agregar/remover jugadores |
| Sistema de invitaciones | Email de invitación |
| Números de jersey | Asignación 1-99 únicos |
| Transferencia de capitanía | Cambio de capitán |

#### ❌ Excluido (Out of Scope)

| Funcionalidad | Versión Planeada |
|---------------|------------------|
| Múltiples capitanes | v2.0 |
| Fusión de equipos | v3.0 |
| Estadísticas de equipo | v2.0 |
| Importación de roster Excel | v2.0 |

---

## 5. 📊 Diagramas del Requerimiento

### 5.1 Diagrama de Flujo - Creación de Equipo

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
    
    E -->|No| J[Mostrar formulario]
    J --> K[Ingresar nombre equipo]
    K --> L{¿Nombre disponible?}
    
    L -->|No| M[Error: nombre en uso]
    M --> N[Sugerir nombres]
    N --> K
    
    L -->|Sí| O[Seleccionar categoría]
    O --> P[Subir logo opcional]
    P --> Q[Confirmar creación]
    Q --> R[Crear equipo en BD]
    R --> S[Asignar como capitán]
    S --> T([🏁 FIN EXITOSO])

    style START fill:#4CAF50,color:#fff
    style T fill:#4CAF50,color:#fff
```

### 5.2 Diagrama de Flujo - Invitación de Jugadores

```mermaid
flowchart TD
    START([🚀 INICIO]) --> A[Capitán accede a roster]
    A --> B{¿Roster < 15?}
    
    B -->|No| C[Error: roster lleno]
    B -->|Sí| D[Buscar jugador]
    
    D --> E{¿Jugador encontrado?}
    E -->|No| F[Sin resultados]
    E -->|Sí| G{¿Ya está en equipo?}
    
    G -->|Sí| H[Ya es miembro]
    G -->|No| I{¿Tiene invitación pendiente?}
    
    I -->|Sí| J[Ya invitado - reenviar?]
    I -->|No| K[Crear invitación]
    
    K --> L[Enviar email]
    L --> M[Mostrar: invitación enviada]
    M --> N([FIN])

    style START fill:#4CAF50,color:#fff
    style N fill:#4CAF50,color:#fff
```

### 5.3 Diagrama de Secuencia

```mermaid
sequenceDiagram
    autonumber
    
    actor C as ⭐ Capitán
    participant W as 🌐 Frontend
    participant API as ⚙️ API REST
    participant DB as 🗄️ PostgreSQL
    participant S3 as 📦 Storage
    participant EMAIL as 📧 SMTP

    rect rgb(240, 248, 255)
        Note over C,W: Fase 1: Crear Equipo
        C->>W: Accede a crear equipo
        W->>API: Verificar puede crear
        API->>DB: ¿Es jugador verificado? ¿No es capitán?
        DB-->>API: OK
        API-->>W: Mostrar formulario
        C->>W: Ingresa datos + logo
        W->>S3: Upload logo
        S3-->>W: URL logo
        C->>W: Confirma creación
        W->>API: POST /equipos
        API->>DB: INSERT equipo
        API->>DB: INSERT equipo_jugador (capitán)
        API-->>W: Equipo creado
    end

    rect rgb(255, 248, 240)
        Note over C,EMAIL: Fase 2: Invitar Jugadores
        C->>W: Buscar jugador "Juan"
        W->>API: GET /jugadores?q=Juan
        API->>DB: SELECT jugadores
        DB-->>API: Lista
        API-->>W: Resultados
        C->>W: Selecciona jugador
        C->>W: Enviar invitación
        W->>API: POST /equipos/:id/invitaciones
        API->>DB: INSERT invitacion
        API->>EMAIL: Enviar invitación
        EMAIL-->>C: OK
    end

    rect rgb(240, 255, 240)
        Note over C,DB: Fase 3: Jugador Acepta
        Note right of EMAIL: Jugador recibe email
        EMAIL-->>W: Click link
        W->>API: POST /invitaciones/:id/aceptar
        API->>DB: UPDATE invitacion ACEPTADA
        API->>DB: INSERT equipo_jugador
        API-->>W: Agregado al equipo
    end
```

### 5.4 Diagrama de Estado del Equipo

```mermaid
stateDiagram-v2
    [*] --> Creado: Capitán crea equipo

    state Creado {
        [*] --> SinJugadores
        SinJugadores --> ConJugadores: Jugadores aceptan
        ConJugadores --> RosterMinimo: >= 5 jugadores
        RosterMinimo --> RosterCompleto: >= 10 jugadores
    }

    RosterMinimo --> ListoParaTorneo
    RosterCompleto --> ListoParaTorneo

    state ListoParaTorneo {
        [*] --> Disponible
        Disponible --> Inscrito: Se inscribe
        Inscrito --> EnCompetencia: Torneo inicia
        EnCompetencia --> Disponible: Torneo termina
    }

    ListoParaTorneo --> Inactivo: 6 meses sin actividad
    Inactivo --> ListoParaTorneo: Reactiva
    ListoParaTorneo --> Disuelto: Capitán elimina

    style ListoParaTorneo fill:#4CAF50,color:#fff
```

### 5.5 Diagrama de Arquitectura

```mermaid
flowchart TB
    subgraph CLIENTE["📱 CLIENTE"]
        C1[Crear Equipo]
        C2[Gestión Roster]
        C3[Invitaciones]
    end

    subgraph API["⚙️ SERVICIOS"]
        A1[Equipo Service]
        A2[Roster Service]
        A3[Invitación Service]
    end

    subgraph STORAGE["📦 ALMACENAMIENTO"]
        DB[(PostgreSQL)]
        S3[(S3 Logos)]
        CACHE[(Redis)]
    end

    subgraph EXTERNAL["📧 EXTERNOS"]
        SMTP[SendGrid]
    end

    C1 --> A1 --> DB
    C2 --> A2 --> DB
    C3 --> A3 --> DB
    A1 --> S3
    A3 --> SMTP
    A1 --> CACHE

    style A1 fill:#4CAF50,color:#fff
```

---

## 6. 📝 Especificación de Datos

### 6.1 Entidad: Equipo

| Campo | Tipo | Requerido | Descripción |
|-------|------|:---------:|-------------|
| `id` | UUID | Auto | Identificador único |
| `nombre` | VARCHAR(50) | ✅ | Nombre único del equipo |
| `categoria_principal` | ENUM | ✅ | VARONIL, FEMENIL, MIXTO |
| `logo_url` | VARCHAR(255) | ❌ | URL del logo |
| `descripcion` | TEXT | ❌ | Descripción del equipo |
| `colores` | JSONB | ❌ | Colores del uniforme |
| `capitan_id` | UUID | ✅ | FK a jugadores |
| `estado` | ENUM | Auto | ACTIVO, INACTIVO, DISUELTO |
| `created_at` | TIMESTAMP | Auto | Fecha de creación |

### 6.2 Entidad: Equipo_Jugador (Roster)

| Campo | Tipo | Requerido | Descripción |
|-------|------|:---------:|-------------|
| `id` | UUID | Auto | Identificador único |
| `equipo_id` | UUID | ✅ | FK a equipos |
| `jugador_id` | UUID | ✅ | FK a jugadores |
| `numero_jersey` | INT | ✅ | Número 1-99 |
| `posicion` | VARCHAR(30) | ❌ | Posición principal |
| `es_capitan` | BOOLEAN | Auto | TRUE si es capitán |
| `fecha_ingreso` | DATE | Auto | Fecha de incorporación |
| `estado` | ENUM | Auto | ACTIVO, INACTIVO |

### 6.3 Entidad: Invitación

| Campo | Tipo | Requerido | Descripción |
|-------|------|:---------:|-------------|
| `id` | UUID | Auto | Identificador único |
| `equipo_id` | UUID | ✅ | FK a equipos |
| `jugador_id` | UUID | ✅ | FK a jugadores |
| `token` | VARCHAR(64) | Auto | Token único |
| `estado` | ENUM | Auto | PENDIENTE, ACEPTADA, RECHAZADA, EXPIRADA |
| `mensaje` | TEXT | ❌ | Mensaje personalizado |
| `created_at` | TIMESTAMP | Auto | Fecha de envío |
| `expires_at` | TIMESTAMP | Auto | +7 días |

### 6.4 Enumeraciones

```typescript
enum CategoriaEquipo {
  VARONIL = 'VARONIL',
  FEMENIL = 'FEMENIL',
  MIXTO = 'MIXTO'
}

enum EstadoEquipo {
  ACTIVO = 'ACTIVO',
  INACTIVO = 'INACTIVO',
  DISUELTO = 'DISUELTO'
}

enum EstadoInvitacion {
  PENDIENTE = 'PENDIENTE',
  ACEPTADA = 'ACEPTADA',
  RECHAZADA = 'RECHAZADA',
  EXPIRADA = 'EXPIRADA'
}
```

---

## 7. ✅ Validaciones

### 7.1 Validaciones de Equipo

| Campo | Validación | Regla | Mensaje Error |
|-------|------------|-------|---------------|
| `nombre` | Longitud | 3-50 caracteres | "Nombre debe tener 3-50 caracteres" |
| `nombre` | Formato | `^[a-zA-Z0-9áéíóúÁÉÍÓÚñÑ\s\-]+$` | "Solo letras, números, espacios y guiones" |
| `nombre` | Único | DB query | "Este nombre ya está en uso" |
| `logo` | Formato | JPG, PNG, WEBP | "Formato de imagen no soportado" |
| `logo` | Tamaño | ≤ 2MB | "Imagen muy grande (máx 2MB)" |
| `categoria` | Valor | Enum válido | "Selecciona una categoría" |

### 7.2 Validaciones de Roster

| Validación | Regla | Mensaje Error |
|------------|-------|---------------|
| Roster mínimo | ≥ 5 jugadores para torneo | "Necesitas mínimo 5 jugadores" |
| Roster máximo | ≤ 15 jugadores | "Roster lleno (máximo 15)" |
| Jersey único | Único por equipo | "Número ya asignado" |
| Jersey rango | 1-99 | "Número debe ser entre 1 y 99" |
| Jugador único | Un equipo activo | "Jugador ya está en un equipo" |

### 7.3 Validaciones de Negocio

```mermaid
flowchart TD
    V1{¿Usuario verificado?}
    V1 -->|No| E1[Verificar cuenta primero]
    V1 -->|Sí| V2{¿Ya es capitán?}
    V2 -->|Sí| E2[Ya tienes equipo]
    V2 -->|No| V3{¿Nombre disponible?}
    V3 -->|No| E3[Nombre en uso]
    V3 -->|Sí| V4{¿Logo válido?}
    V4 -->|No| E4[Error en imagen]
    V4 -->|Sí| OK[✅ Puede crear]
    
    style OK fill:#4CAF50,color:#fff
```

---

## 8. 🔒 Reglas de Negocio

### 8.1 Reglas de Equipo

| ID | Regla | Descripción |
|----|-------|-------------|
| RN-002-01 | Nombre único | No pueden existir dos equipos con el mismo nombre |
| RN-002-02 | Un capitán | Cada jugador puede ser capitán de máximo un equipo activo |
| RN-002-03 | Capitán obligatorio | Todo equipo debe tener exactamente un capitán |
| RN-002-04 | Transferencia | Solo el capitán actual puede transferir la capitanía |
| RN-002-05 | Logo opcional | El logo es opcional pero recomendado |

### 8.2 Reglas de Roster

| ID | Regla | Descripción |
|----|-------|-------------|
| RN-002-06 | Roster mínimo | Mínimo 5 jugadores para inscribirse a torneos |
| RN-002-07 | Roster máximo | Máximo 15 jugadores por equipo |
| RN-002-08 | Jersey único | Números 1-99, únicos dentro del equipo |
| RN-002-09 | Un equipo activo | Jugador solo puede pertenecer a un equipo activo |
| RN-002-10 | Capitán en roster | El capitán siempre está en el roster |

### 8.3 Reglas de Invitación

| ID | Regla | Descripción |
|----|-------|-------------|
| RN-002-11 | Invitación única | Solo una invitación pendiente por jugador/equipo |
| RN-002-12 | Expiración | Invitaciones expiran en 7 días |
| RN-002-13 | Solo capitán | Solo el capitán puede enviar invitaciones |
| RN-002-14 | Jugador verificado | Solo se puede invitar a jugadores verificados |

---

## 9. ⚙️ Requerimientos No Funcionales

### 9.1 Almacenamiento

| ID | Requerimiento | Especificación |
|----|---------------|----------------|
| RNF-A01 | Logo máximo | 2MB |
| RNF-A02 | Formatos logo | JPG, PNG, WEBP |
| RNF-A03 | Redimensionar | 200x200px principal, 50x50px thumbnail |
| RNF-A04 | CDN | Logos servidos desde CDN |

### 9.2 Rendimiento

| ID | Requerimiento | Métrica | Meta |
|----|---------------|---------|------|
| RNF-P01 | Crear equipo | Tiempo | < 3s |
| RNF-P02 | Búsqueda jugadores | Tiempo | < 1s |
| RNF-P03 | Carga roster | Tiempo | < 2s |
| RNF-P04 | Upload logo | Tiempo | < 5s |

### 9.3 Seguridad

| ID | Requerimiento | Especificación |
|----|---------------|----------------|
| RNF-S01 | Autorización | Solo capitán gestiona equipo |
| RNF-S02 | Token invitación | 32 bytes aleatorios |
| RNF-S03 | Validar imagen | Verificar tipo real de archivo |
| RNF-S04 | Sanitización | Nombre de equipo escapado |

---

## 10. 🖼️ Mockups de Interfaz

### 10.1 Formulario Crear Equipo

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 GESTDEPORT                                     [👤 Juan Pérez ▼]   │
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
│  │ ● Varonil   ○ Mixto   ○ Femenil                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  Colores del uniforme                                                   │
│  Principal: [🔵]    Secundario: [⚪]                                    │
│                                                                          │
│  Descripción (opcional)                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Equipo fundado en 2026, jugamos los fines de semana...         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│  0/500 caracteres                                                       │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ ⚠️ Al crear el equipo serás asignado como CAPITÁN               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│          [CANCELAR]              [CREAR EQUIPO]                         │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 10.2 Gestión de Roster

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 TIGRES FC                                    [Editar] [Invitar +]   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ROSTER DEL EQUIPO                              Jugadores: 8/15         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                          │
│  │ #  │ Jugador              │ Posición  │ Ingreso   │ Acciones │      │
│  ├────┼──────────────────────┼───────────┼───────────┼──────────┤      │
│  │ 10 │ ⭐ Juan Pérez        │ QB        │ 01/01/26  │ [···]    │      │
│  │  7 │ Carlos López         │ Receptor  │ 15/01/26  │ [···]    │      │
│  │ 21 │ Miguel Torres        │ Receptor  │ 15/01/26  │ [···]    │      │
│  │ 55 │ Roberto Díaz         │ Línea     │ 20/01/26  │ [···]    │      │
│  │  3 │ Luis Ramírez         │ Rusher    │ 01/02/26  │ [···]    │      │
│  │ 88 │ Pedro Sánchez        │ Receptor  │ 05/02/26  │ [···]    │      │
│  │ 12 │ Ana García           │ QB        │ 10/02/26  │ [···]    │      │
│  │ 99 │ María López          │ Receptor  │ 15/02/26  │ [···]    │      │
│                                                                          │
│  ⭐ = Capitán                                                           │
│                                                                          │
│  ─────────────────────────────────────────────────────────────────────  │
│  INVITACIONES PENDIENTES (2)                                            │
│  ├── Diego Hernández - Enviada hace 2 días - [Reenviar] [Cancelar]     │
│  └── Laura Martínez - Enviada hace 1 día - [Reenviar] [Cancelar]       │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ ✅ Tu equipo cumple el mínimo para torneos (5+ jugadores)       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. ✨ Criterios de Aceptación

### 11.1 Creación de Equipo

```gherkin
Feature: RF-002 Registro de Equipos

  @crear @happy-path
  Scenario: Crear equipo exitosamente
    Given que soy un jugador verificado
    And no soy capitán de otro equipo
    When accedo a "Crear equipo"
    And ingreso nombre "Tigres FC"
    And el nombre está disponible
    And selecciono categoría "Varonil"
    And confirmo la creación
    Then el equipo "Tigres FC" es creado
    And soy asignado como capitán
    And aparezco en el roster del equipo

  @validacion @nombre
  Scenario: Rechazo por nombre duplicado
    Given que existe el equipo "Águilas Doradas"
    When intento crear equipo con nombre "Águilas Doradas"
    Then veo error "Este nombre ya está en uso"
    And sugiere nombres alternativos
```

### 11.2 Gestión de Roster

```gherkin
  @roster @invitacion
  Scenario: Invitar jugador exitosamente
    Given que soy capitán de "Tigres FC"
    And el roster tiene 8 jugadores
    When busco al jugador "Pedro García"
    And envío invitación
    Then Pedro recibe email de invitación
    And la invitación aparece como "Pendiente"

  @roster @aceptar
  Scenario: Jugador acepta invitación
    Given que recibí invitación de "Tigres FC"
    When hago clic en el link de aceptar
    And elijo número de jersey "25"
    Then soy agregado al roster de "Tigres FC"
    And mi número es 25
```

### 11.3 Validaciones de Roster

```gherkin
  @roster @limite
  Scenario Outline: Validación de límites de roster
    Given que "Tigres FC" tiene <actual> jugadores
    When intento <accion>
    Then <resultado>

    Examples:
      | actual | accion | resultado |
      | 15 | invitar jugador | veo "Roster lleno" |
      | 4 | inscribir torneo | veo "Mínimo 5 jugadores" |
      | 8 | invitar jugador | invitación enviada |
```

---

## 12. 🛠️ Especificación Técnica

### 12.1 API Endpoints

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|:----:|
| POST | `/api/v1/equipos` | Crear equipo | ✅ |
| GET | `/api/v1/equipos/:id` | Obtener equipo | ✅ |
| PUT | `/api/v1/equipos/:id` | Actualizar equipo | ✅ Capitán |
| GET | `/api/v1/equipos/:id/roster` | Obtener roster | ✅ |
| POST | `/api/v1/equipos/:id/invitaciones` | Crear invitación | ✅ Capitán |
| POST | `/api/v1/invitaciones/:id/aceptar` | Aceptar invitación | ✅ |
| POST | `/api/v1/invitaciones/:id/rechazar` | Rechazar invitación | ✅ |
| DELETE | `/api/v1/equipos/:id/jugadores/:jugadorId` | Remover jugador | ✅ Capitán |

### 12.2 Modelo de Base de Datos

```sql
CREATE TABLE equipos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(50) UNIQUE NOT NULL,
    categoria_principal VARCHAR(20) NOT NULL 
        CHECK (categoria_principal IN ('VARONIL', 'FEMENIL', 'MIXTO')),
    logo_url VARCHAR(255),
    descripcion TEXT,
    colores JSONB DEFAULT '{"principal": null, "secundario": null}',
    capitan_id UUID NOT NULL REFERENCES jugadores(id),
    estado VARCHAR(20) DEFAULT 'ACTIVO' 
        CHECK (estado IN ('ACTIVO', 'INACTIVO', 'DISUELTO')),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE equipo_jugadores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equipo_id UUID NOT NULL REFERENCES equipos(id) ON DELETE CASCADE,
    jugador_id UUID NOT NULL REFERENCES jugadores(id),
    numero_jersey INT NOT NULL CHECK (numero_jersey BETWEEN 1 AND 99),
    posicion VARCHAR(30),
    es_capitan BOOLEAN DEFAULT FALSE,
    fecha_ingreso DATE DEFAULT CURRENT_DATE,
    estado VARCHAR(20) DEFAULT 'ACTIVO',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(equipo_id, jugador_id),
    UNIQUE(equipo_id, numero_jersey)
);

CREATE TABLE invitaciones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equipo_id UUID NOT NULL REFERENCES equipos(id) ON DELETE CASCADE,
    jugador_id UUID NOT NULL REFERENCES jugadores(id),
    token VARCHAR(64) UNIQUE NOT NULL,
    estado VARCHAR(20) DEFAULT 'PENDIENTE'
        CHECK (estado IN ('PENDIENTE', 'ACEPTADA', 'RECHAZADA', 'EXPIRADA')),
    mensaje TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP DEFAULT (CURRENT_TIMESTAMP + INTERVAL '7 days'),
    responded_at TIMESTAMP,
    UNIQUE(equipo_id, jugador_id, estado) 
        WHERE estado = 'PENDIENTE'
);

CREATE INDEX idx_equipos_nombre ON equipos(nombre);
CREATE INDEX idx_equipos_capitan ON equipos(capitan_id);
CREATE INDEX idx_equipo_jugadores_equipo ON equipo_jugadores(equipo_id);
CREATE INDEX idx_invitaciones_token ON invitaciones(token);
CREATE INDEX idx_invitaciones_pendientes ON invitaciones(equipo_id, estado) 
    WHERE estado = 'PENDIENTE';
```

### 12.3 Código de Implementación

```typescript
// services/equipo.service.ts
import { db } from '../db';
import { storageService } from './storage.service';
import { emailService } from './email.service';
import crypto from 'crypto';

interface CrearEquipoDTO {
  nombre: string;
  categoria_principal: 'VARONIL' | 'FEMENIL' | 'MIXTO';
  logo?: Express.Multer.File;
  descripcion?: string;
  colores?: { principal: string; secundario: string };
}

export class EquipoService {
  async crear(capitanId: string, data: CrearEquipoDTO) {
    // 1. Verificar que no es capitán de otro equipo
    const yaEsCapitan = await db.query(
      'SELECT id FROM equipos WHERE capitan_id = $1 AND estado = $2',
      [capitanId, 'ACTIVO']
    );
    if (yaEsCapitan.rows.length > 0) {
      throw new BusinessError('Ya eres capitán de un equipo');
    }

    // 2. Verificar nombre único
    const nombreExiste = await db.query(
      'SELECT id FROM equipos WHERE LOWER(nombre) = LOWER($1)',
      [data.nombre]
    );
    if (nombreExiste.rows.length > 0) {
      throw new ValidationError('nombre', 'Este nombre ya está en uso');
    }

    // 3. Subir logo si existe
    let logoUrl = null;
    if (data.logo) {
      logoUrl = await storageService.uploadLogo(data.logo);
    }

    // 4. Crear equipo en transacción
    const client = await db.getClient();
    try {
      await client.query('BEGIN');
      
      // Insertar equipo
      const equipoResult = await client.query(`
        INSERT INTO equipos (nombre, categoria_principal, logo_url, descripcion, colores, capitan_id)
        VALUES ($1, $2, $3, $4, $5, $6)
        RETURNING id
      `, [data.nombre, data.categoria_principal, logoUrl, data.descripcion, 
          JSON.stringify(data.colores || {}), capitanId]);
      
      const equipoId = equipoResult.rows[0].id;
      
      // Agregar capitán al roster
      await client.query(`
        INSERT INTO equipo_jugadores (equipo_id, jugador_id, numero_jersey, es_capitan)
        VALUES ($1, $2, $3, TRUE)
      `, [equipoId, capitanId, 10]); // Jersey 10 por defecto para capitán
      
      await client.query('COMMIT');
      return { id: equipoId, nombre: data.nombre };
    } catch (error) {
      await client.query('ROLLBACK');
      throw error;
    } finally {
      client.release();
    }
  }

  async invitarJugador(equipoId: string, capitanId: string, jugadorId: string, mensaje?: string) {
    // 1. Verificar que es el capitán
    const esCapitan = await db.query(
      'SELECT id FROM equipos WHERE id = $1 AND capitan_id = $2',
      [equipoId, capitanId]
    );
    if (esCapitan.rows.length === 0) {
      throw new AuthorizationError('Solo el capitán puede invitar');
    }

    // 2. Verificar roster no lleno
    const rosterCount = await db.query(
      'SELECT COUNT(*) FROM equipo_jugadores WHERE equipo_id = $1 AND estado = $2',
      [equipoId, 'ACTIVO']
    );
    if (parseInt(rosterCount.rows[0].count) >= 15) {
      throw new BusinessError('Roster lleno (máximo 15 jugadores)');
    }

    // 3. Verificar no hay invitación pendiente
    const invitacionExiste = await db.query(
      'SELECT id FROM invitaciones WHERE equipo_id = $1 AND jugador_id = $2 AND estado = $3',
      [equipoId, jugadorId, 'PENDIENTE']
    );
    if (invitacionExiste.rows.length > 0) {
      throw new BusinessError('Ya existe una invitación pendiente');
    }

    // 4. Crear invitación
    const token = crypto.randomBytes(32).toString('hex');
    await db.query(`
      INSERT INTO invitaciones (equipo_id, jugador_id, token, mensaje)
      VALUES ($1, $2, $3, $4)
    `, [equipoId, jugadorId, token, mensaje]);

    // 5. Enviar email
    const [equipo, jugador] = await Promise.all([
      this.getById(equipoId),
      db.query('SELECT email, nombre FROM jugadores WHERE id = $1', [jugadorId])
    ]);
    
    await emailService.sendTeamInvitation(
      jugador.rows[0].email,
      jugador.rows[0].nombre,
      equipo.nombre,
      token
    );

    return { success: true };
  }
}
```

---

## 13. 🧪 Casos de Prueba

### 13.1 Pruebas Funcionales

| ID | Caso | Entrada | Resultado Esperado |
|----|------|---------|-------------------|
| TC-E01 | Crear equipo | Datos válidos | Equipo creado, capitán asignado |
| TC-E02 | Nombre duplicado | Nombre existente | Error "Nombre en uso" |
| TC-E03 | Ya es capitán | Usuario con equipo | Error "Ya eres capitán" |
| TC-E04 | Invitar jugador | Jugador válido | Invitación enviada |
| TC-E05 | Roster lleno | 15 jugadores | Error "Roster lleno" |
| TC-E06 | Aceptar invitación | Token válido | Jugador agregado |
| TC-E07 | Jersey duplicado | Número existente | Error "Número asignado" |

### 13.2 Pruebas de Integración

| ID | Caso | Componentes | Resultado |
|----|------|-------------|-----------|
| TI-E01 | Upload logo | API + S3 | Logo almacenado |
| TI-E02 | Enviar invitación | API + Email | Email entregado |
| TI-E03 | Flujo completo | Crear → Invitar → Aceptar | Roster actualizado |

---

## 14. 📎 Trazabilidad

### 14.1 Documentos Relacionados

| Elemento | Referencia | Enlace |
|----------|------------|--------|
| Caso de Uso | CU-002 | [Ver CU-002](../06-casos-uso/CU-002-registro-equipo.md) |
| Reglas de Negocio | RN-002-XX | [Ver Reglas](../04-reglas-negocio/reglas-negocio.md#2-reglas-de-equipos-rn-002-xx) |
| Diagrama ER | EQUIPO | [Ver DG-003](../05-diagramas/DG-003-entidad-relacion.md) |
| RF Anterior | RF-001 | [Ver RF-001](./RF-001-registro-jugadores.md) |
| RF Siguiente | RF-003 | [Ver RF-003](./RF-003-inscripcion-torneos.md) |

### 14.2 Matriz de Dependencias

```mermaid
flowchart LR
    RF001[RF-001\nJugadores]
    RF002[RF-002\nEquipos]
    RF003[RF-003\nInscripción]
    
    RF001 -->|"prerrequisito"| RF002
    RF002 -->|"prerrequisito"| RF003
    
    style RF002 fill:#4CAF50,color:#fff
```

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | RF-002-registro-equipos.md |
| **Versión** | v1.0.0-beta |
| **Última revisión** | 26/02/2026 |
