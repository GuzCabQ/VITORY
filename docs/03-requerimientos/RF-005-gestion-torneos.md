# RF-005: Gestión de Torneos

---

## Índice del Documento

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

## 1. 📋 Información General

| Campo                    | Valor                     |
| ------------------------ | ------------------------- |
| **ID**                   | RF-005                    |
| **Nombre**               | Gestión de Torneos        |
| **Módulo**               | Administración de Torneos |
| **Versión**              | v1.0.0-beta               |
| **Fecha Creación**       | Febrero 2026              |
| **Última Actualización** | 26/02/2026                |
| **Estado**               | En Desarrollo             |
| **Prioridad**            | 🔴 Alta                    |
| **Complejidad**          | 🔴 Alta                    |
| **Sprint**               | Sprint 2                  |

---

## 2. 📜 Histórico de Cambios

| Versión     | Fecha      | Autor    | Descripción           | Tipo   |
| ----------- | ---------- | -------- | --------------------- | ------ |
| v0.1.0      | 21/02/2026 | Analista | Creación inicial      | Nueva  |
| v0.2.0      | 25/02/2026 | Analista | Formatos y calendario | Mejora |
| v1.0.0-beta | 26/02/2026 | Equipo   | Documento completo    | Mayor  |

---

## 3. 📖 Introducción del Requerimiento

### 3.1 Descripción General

El sistema debe permitir a organizadores crear y administrar torneos de Tocho Bandera con las siguientes capacidades:

- Configuración de torneo (nombre, fechas, categoría, formato)
- Gestión de campos disponibles
- Apertura y cierre de inscripciones
- Generación automática de calendario de partidos
- Seguimiento del progreso del torneo
- Cierre y estadísticas finales

### 3.2 Formatos de Torneo Soportados

```mermaid
flowchart LR
    subgraph FORMATOS["🏆 Formatos Disponibles"]
        F1[Round Robin\nTodos vs todos]
        F2[Grupos + Playoffs\nFases combinadas]
        F3[Eliminación Directa\nSin segunda oportunidad]
    end
```

| Formato             | Descripción                    | Equipos | Partidos |
| ------------------- | ------------------------------ | ------- | -------- |
| Round Robin         | Todos juegan contra todos      | 4-12    | n(n-1)/2 |
| Grupos + Playoffs   | Fase de grupos + eliminatorias | 8-16    | Variable |
| Eliminación Directa | Pierdes = eliminado            | 4-16    | n-1      |

---

## 4. 🎯 Objetivo Principal

### 4.1 Objetivo General

> **Permitir a organizadores crear, configurar y administrar torneos de Tocho Bandera con generación automática de calendarios, gestión de inscripciones y seguimiento en tiempo real.**

### 4.2 Alcance Funcional

#### ✅ Incluido

| Funcionalidad            | Descripción              |
| ------------------------ | ------------------------ |
| Crear torneo             | Configuración completa   |
| Gestión de campos        | Disponibilidad horaria   |
| Control de inscripciones | Abrir/cerrar/cupos       |
| Generación de calendario | Automático según formato |
| Bracket de playoffs      | Visual interactivo       |
| Estados del torneo       | Flujo completo           |
| Tabla de posiciones      | Automática               |

#### ❌ Excluido

| Funcionalidad                    | Versión |
| -------------------------------- | ------- |
| Torneos recurrentes              | v2.0    |
| Múltiples categorías simultáneas | v2.5    |
| Integración streaming            | v3.0    |
| Predicciones/apuestas            | v3.0    |

---

## 5. 📊 Diagramas del Requerimiento

### 5.1 Diagrama de Estado del Torneo

```mermaid
stateDiagram-v2
    [*] --> Borrador: Organizador crea

    state Borrador {
        [*] --> Configurando
        Configurando --> CamposDefinidos: Agregar campos
        CamposDefinidos --> ConfigCompleta: Definir fechas
    }

    ConfigCompleta --> InscripcionesAbiertas: Publicar

    state InscripcionesAbiertas {
        [*] --> Esperando
        Esperando --> ConEquipos: Equipos se inscriben
        ConEquipos --> CupoLleno: Alcanza límite
    }

    InscripcionesAbiertas --> InscripcionesCerradas: Fecha límite/Manual

    state InscripcionesCerradas {
        [*] --> PendienteCalendario
        PendienteCalendario --> CalendarioGenerado: Generar
    }

    CalendarioGenerado --> EnCurso: Fecha inicio

    state EnCurso {
        [*] --> FaseRegular
        FaseRegular --> FasePlayoffs: Termina fase grupos
        FasePlayoffs --> Final: Semifinales completas
        Final --> Finalizado: Partido final jugado
    }

    Finalizado --> [*]: Torneo completado

    style EnCurso fill:#4CAF50,color:#fff
```

### 5.2 Diagrama de Flujo - Crear Torneo

```mermaid
flowchart TD
    START([🚀 INICIO]) --> A[Organizador accede]
    A --> B[Crear nuevo torneo]
    B --> C[Ingresar datos básicos]
    C --> D[Seleccionar formato]
    D --> E[Definir categoría]
    E --> F[Configurar fechas]
    F --> G[Agregar campos disponibles]
    G --> H[Definir horarios por campo]
    H --> I[Establecer costo inscripción]
    I --> J[Configurar cupo máximo]
    J --> K{¿Guardar como borrador?}
    
    K -->|Sí| L[Estado: BORRADOR]
    K -->|No| M[Publicar torneo]
    
    L --> N{¿Publicar después?}
    N -->|Sí| M
    N -->|No| END1([FIN])
    
    M --> O[Estado: INSCRIPCIONES_ABIERTAS]
    O --> P[Torneo visible para equipos]
    P --> END2([🏁 FIN])

    style START fill:#4CAF50,color:#fff
    style END2 fill:#4CAF50,color:#fff
```

### 5.3 Diagrama de Flujo - Generar Calendario

```mermaid
flowchart TD
    START([⚙️ GENERAR CALENDARIO]) --> A[Obtener equipos inscritos]
    A --> B[Obtener campos disponibles]
    B --> C[Obtener horarios por campo]
    C --> D{¿Formato?}
    
    D -->|Round Robin| E[Generar todos vs todos]
    D -->|Grupos + Playoffs| F[Crear grupos aleatorios]
    D -->|Eliminación| G[Crear bracket]
    
    E --> H[Calcular partidos necesarios]
    F --> I[Partidos por grupo + bracket]
    G --> J[Bracket de eliminación]
    
    H & I & J --> K[Distribuir en horarios]
    K --> L{¿Suficientes horarios?}
    
    L -->|No| M[Error: agregar más horarios]
    L -->|Sí| N[Asignar campos a partidos]
    
    N --> O[Evitar conflictos]
    O --> P[Generar jornadas]
    P --> Q[Guardar calendario]
    Q --> R[Notificar equipos]
    R --> END([🏁 FIN])

    style START fill:#9C27B0,color:#fff
    style END fill:#4CAF50,color:#fff
```

### 5.4 Diagrama de Secuencia

```mermaid
sequenceDiagram
    autonumber
    
    actor ORG as 📋 Organizador
    participant W as 🌐 Frontend
    participant API as ⚙️ API
    participant CAL as 📅 Calendar Service
    participant DB as 🗄️ PostgreSQL
    participant EMAIL as 📧 Notificaciones

    rect rgb(240, 248, 255)
        Note over ORG,DB: Crear Torneo
        ORG->>W: Crear torneo
        W->>API: POST /torneos
        API->>DB: INSERT torneo
        API-->>W: Torneo creado (BORRADOR)
    end

    rect rgb(255, 248, 240)
        Note over ORG,DB: Configurar Campos
        ORG->>W: Agregar campo "Norte"
        W->>API: POST /torneos/:id/campos
        API->>DB: INSERT campo_torneo
        ORG->>W: Agregar horarios
        W->>API: POST /campos/:id/horarios
        API->>DB: INSERT horarios
    end

    rect rgb(240, 255, 240)
        Note over ORG,EMAIL: Publicar
        ORG->>W: Publicar torneo
        W->>API: PUT /torneos/:id/publicar
        API->>DB: UPDATE estado = 'INSCRIPCIONES_ABIERTAS'
        API->>EMAIL: Notificar equipos elegibles
    end

    rect rgb(255, 240, 245)
        Note over ORG,EMAIL: Generar Calendario
        ORG->>W: Cerrar inscripciones
        W->>API: PUT /torneos/:id/cerrar-inscripciones
        ORG->>W: Generar calendario
        W->>API: POST /torneos/:id/generar-calendario
        API->>CAL: Crear calendario (formato, equipos, campos)
        CAL->>DB: INSERT partidos (múltiples)
        CAL-->>API: Calendario generado
        API->>EMAIL: Notificar calendario a todos
        API-->>W: Calendario listo
    end
```

---

## 6. 📝 Especificación de Datos

### 6.1 Entidad: Torneo

| Campo                      | Tipo         | Requerido | Descripción                               |
| -------------------------- | ------------ | :-------: | ----------------------------------------- |
| `id`                       | UUID         |   Auto    | Identificador                             |
| `nombre`                   | VARCHAR(100) |     ✅     | Nombre del torneo                         |
| `descripcion`              | TEXT         |     ❌     | Descripción                               |
| `formato`                  | ENUM         |     ✅     | ROUND_ROBIN, GRUPOS_PLAYOFFS, ELIMINACION |
| `categoria`                | ENUM         |     ✅     | VARONIL, FEMENIL, MIXTO                   |
| `fecha_inicio`             | DATE         |     ✅     | Inicio del torneo                         |
| `fecha_fin`                | DATE         |     ✅     | Fin esperado                              |
| `fecha_limite_inscripcion` | DATE         |     ✅     | Cierre inscripciones                      |
| `cupo_maximo`              | INT          |     ✅     | Máximo equipos                            |
| `cupo_minimo`              | INT          |     ✅     | Mínimo para realizar                      |
| `costo_inscripcion`        | DECIMAL      |     ✅     | Costo en MXN                              |
| `ubicacion`                | VARCHAR(200) |     ✅     | Ubicación general                         |
| `estado`                   | ENUM         |   Auto    | Estado del torneo                         |
| `organizador_id`           | UUID         |     ✅     | FK a users                                |

### 6.2 Entidad: Campo

| Campo                    | Tipo         | Requerido | Descripción          |
| ------------------------ | ------------ | :-------: | -------------------- |
| `id`                     | UUID         |   Auto    | Identificador        |
| `torneo_id`              | UUID         |     ✅     | FK a torneos         |
| `nombre`                 | VARCHAR(50)  |     ✅     | Nombre del campo     |
| `direccion`              | VARCHAR(200) |     ✅     | Ubicación específica |
| `capacidad_espectadores` | INT          |     ❌     | Aforo                |

### 6.3 Entidad: Horario_Campo

| Campo              | Tipo | Requerido | Descripción         |
| ------------------ | ---- | :-------: | ------------------- |
| `id`               | UUID |   Auto    | Identificador       |
| `campo_id`         | UUID |     ✅     | FK a campos         |
| `dia_semana`       | INT  |     ✅     | 0=Dom, 6=Sab        |
| `hora_inicio`      | TIME |     ✅     | Hora inicio         |
| `hora_fin`         | TIME |     ✅     | Hora fin            |
| `duracion_partido` | INT  |     ✅     | Minutos por partido |

### 6.4 Entidad: Partido

| Campo                 | Tipo | Requerido | Descripción                      |
| --------------------- | ---- | :-------: | -------------------------------- |
| `id`                  | UUID |   Auto    | Identificador                    |
| `torneo_id`           | UUID |     ✅     | FK a torneos                     |
| `jornada`             | INT  |     ✅     | Número de jornada                |
| `fase`                | ENUM |     ✅     | REGULAR, CUARTOS, SEMI, FINAL    |
| `equipo_local_id`     | UUID |     ✅     | FK a equipos                     |
| `equipo_visitante_id` | UUID |     ✅     | FK a equipos                     |
| `campo_id`            | UUID |     ✅     | FK a campos                      |
| `fecha`               | DATE |     ✅     | Fecha del partido                |
| `hora`                | TIME |     ✅     | Hora del partido                 |
| `estado`              | ENUM |   Auto    | PROGRAMADO, EN_CURSO, FINALIZADO |
| `arbitro_id`          | UUID |     ❌     | FK a arbitros                    |

### 6.5 Enumeraciones

```typescript
enum FormatoTorneo {
  ROUND_ROBIN = 'ROUND_ROBIN',
  GRUPOS_PLAYOFFS = 'GRUPOS_PLAYOFFS',
  ELIMINACION_DIRECTA = 'ELIMINACION_DIRECTA'
}

enum EstadoTorneo {
  BORRADOR = 'BORRADOR',
  INSCRIPCIONES_ABIERTAS = 'INSCRIPCIONES_ABIERTAS',
  INSCRIPCIONES_CERRADAS = 'INSCRIPCIONES_CERRADAS',
  EN_CURSO = 'EN_CURSO',
  FINALIZADO = 'FINALIZADO',
  CANCELADO = 'CANCELADO'
}

enum FasePartido {
  REGULAR = 'REGULAR',
  CUARTOS = 'CUARTOS',
  SEMIFINAL = 'SEMIFINAL',
  TERCER_LUGAR = 'TERCER_LUGAR',
  FINAL = 'FINAL'
}
```

---

## 7. ✅ Validaciones

### 7.1 Validaciones de Torneo

| Campo          | Validación       | Mensaje                            |
| -------------- | ---------------- | ---------------------------------- |
| `nombre`       | 5-100 caracteres | "Nombre inválido"                  |
| `fecha_inicio` | >= hoy + 7 días  | "Mínimo 7 días de anticipación"    |
| `fecha_fin`    | > fecha_inicio   | "Fecha fin debe ser posterior"     |
| `fecha_limite` | < fecha_inicio   | "Cierre debe ser antes del inicio" |
| `cupo_maximo`  | 4-32 equipos     | "Entre 4 y 32 equipos"             |
| `cupo_minimo`  | >= 4             | "Mínimo 4 equipos"                 |
| `costo`        | >= 0             | "Costo no puede ser negativo"      |

### 7.2 Validaciones de Calendario

| Validación           | Regla                   | Mensaje                |
| -------------------- | ----------------------- | ---------------------- |
| Horarios suficientes | partidos <= slots       | "Faltan horarios"      |
| Sin conflictos       | equipo en 1 partido/día | "Conflicto de horario" |
| Descanso mínimo      | >= 2h entre partidos    | "Muy poco descanso"    |

---

## 8. 🔒 Reglas de Negocio

### 8.1 Reglas de Creación

| ID        | Regla             | Descripción                                       |
| --------- | ----------------- | ------------------------------------------------- |
| RN-005-01 | Anticipación      | Torneos deben crearse con 7+ días de anticipación |
| RN-005-02 | Cupo mínimo       | Al menos 4 equipos para formato Round Robin       |
| RN-005-03 | Cupo potencia 2   | Eliminación directa requiere 4, 8, 16 equipos     |
| RN-005-04 | Campos requeridos | Mínimo 1 campo con horarios                       |

### 8.2 Reglas de Calendario

| ID        | Regla              | Descripción                                   |
| --------- | ------------------ | --------------------------------------------- |
| RN-005-10 | Round Robin        | Cada equipo juega contra todos los demás      |
| RN-005-11 | Grupos balanceados | Grupos de 4 equipos equilibrados              |
| RN-005-12 | Descanso           | Mínimo 2 horas entre partidos de mismo equipo |
| RN-005-13 | Local/Visitante    | Alternar condición cuando sea posible         |

### 8.3 Reglas de Estado

| ID        | Regla                | Descripción                         |
| --------- | -------------------- | ----------------------------------- |
| RN-005-20 | Publicar             | Solo con configuración completa     |
| RN-005-21 | Cerrar inscripciones | Manual o automático en fecha límite |
| RN-005-22 | Cancelar             | Solo si no ha iniciado              |
| RN-005-23 | Finalizar            | Todos los partidos completados      |

---

## 9. ⚙️ Requerimientos No Funcionales

### 9.1 Rendimiento

| ID      | Requerimiento      | Métrica | Meta                  |
| ------- | ------------------ | ------- | --------------------- |
| RNF-P01 | Generar calendario | Tiempo  | < 10s para 16 equipos |
| RNF-P02 | Cargar bracket     | Tiempo  | < 2s                  |
| RNF-P03 | Actualizar tabla   | Tiempo  | < 5s                  |

### 9.2 Escalabilidad

| ID      | Requerimiento        | Meta   |
| ------- | -------------------- | ------ |
| RNF-E01 | Torneos simultáneos  | 100+   |
| RNF-E02 | Equipos por torneo   | 32 máx |
| RNF-E03 | Partidos por jornada | 50+    |

---

## 10. 🖼️ Mockups de Interfaz

### 10.1 Crear Torneo

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 GESTDEPORT - ADMINISTRACIÓN                        📋 Organizador  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│                         CREAR NUEVO TORNEO                              │
│                                                                          │
│  INFORMACIÓN BÁSICA                                                     │
│  ─────────────────────────────────────────────────────────────────────  │
│  Nombre del torneo *                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Copa Primavera 2026                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  Categoría *                    Formato *                               │
│  ┌───────────────────┐         ┌───────────────────────────────────┐   │
│  │ ● Varonil        │         │ ○ Round Robin (todos vs todos)   │   │
│  │ ○ Femenil        │         │ ● Grupos + Playoffs              │   │
│  │ ○ Mixto          │         │ ○ Eliminación directa            │   │
│  └───────────────────┘         └───────────────────────────────────┘   │
│                                                                          │
│  FECHAS                                                                 │
│  ─────────────────────────────────────────────────────────────────────  │
│  Fecha inicio *       Fecha fin *         Cierre inscripciones *       │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐              │
│  │ 15/03/2026  │     │ 30/04/2026  │     │ 10/03/2026  │              │
│  └─────────────┘     └─────────────┘     └─────────────┘              │
│                                                                          │
│  CONFIGURACIÓN                                                          │
│  ─────────────────────────────────────────────────────────────────────  │
│  Cupo máximo *        Cupo mínimo         Costo inscripción *          │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐              │
│  │ 16 equipos  │     │ 8 equipos   │     │ $1,500 MXN  │              │
│  └─────────────┘     └─────────────┘     └─────────────┘              │
│                                                                          │
│         [GUARDAR BORRADOR]            [CONTINUAR: CAMPOS →]            │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 10.2 Bracket de Playoffs

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏆 COPA PRIMAVERA 2026 - PLAYOFFS                                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  CUARTOS              SEMIFINALES           FINAL           CAMPEÓN    │
│                                                                          │
│  ┌─────────────┐                                                        │
│  │ 1. Tigres   │──┐                                                     │
│  │    21       │  │     ┌─────────────┐                                │
│  └─────────────┘  ├────▶│ 1. Tigres   │──┐                             │
│  ┌─────────────┐  │     │    28       │  │                             │
│  │ 8. Víboras  │──┘     └─────────────┘  │     ┌─────────────┐        │
│  │    7        │                          ├────▶│ ?           │        │
│  └─────────────┘        ┌─────────────┐  │     │             │        │
│                         │ 4. Panteras │──┘     └─────────────┘        │
│  ┌─────────────┐  ┌────▶│    14       │              │                 │
│  │ 4. Panteras │──┤     └─────────────┘              │                 │
│  │    24       │  │                                  │    ┌─────────┐  │
│  └─────────────┘  │                                  ├───▶│ 🏆      │  │
│  ┌─────────────┐  │                                  │    │ ?       │  │
│  │ 5. Osos     │──┘                                  │    └─────────┘  │
│  │    21       │                                     │                 │
│  └─────────────┘        ┌─────────────┐              │                 │
│                         │ 2. Águilas  │──┐           │                 │
│  ┌─────────────┐  ┌────▶│    35       │  │     ┌─────────────┐        │
│  │ 2. Águilas  │──┤     └─────────────┘  ├────▶│ ?           │        │
│  │    28       │  │                       │     │             │        │
│  └─────────────┘  │     ┌─────────────┐  │     └─────────────┘        │
│  ┌─────────────┐  │     │ 3. Leones   │──┘                             │
│  │ 7. Zorros   │──┘     │    21       │                                │
│  │    14       │  ┌────▶└─────────────┘                                │
│  └─────────────┘  │                                                     │
│                   │                                                     │
│  ┌─────────────┐  │                                                     │
│  │ 3. Leones   │──┤                                                     │
│  │    35       │  │                                                     │
│  └─────────────┘  │                                                     │
│  ┌─────────────┐  │                                                     │
│  │ 6. Lobos    │──┘                                                     │
│  │    28       │                                                        │
│  └─────────────┘                                                        │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. ✨ Criterios de Aceptación

### 11.1 Crear Torneo

```gherkin
Feature: RF-005 Gestión de Torneos

  @crear @happy-path
  Scenario: Crear torneo exitosamente
    Given que soy organizador
    When creo torneo "Copa Primavera"
    And configuro formato "Grupos + Playoffs"
    And defino categoría "Varonil"
    And establezco cupo máximo 16 equipos
    And agrego campo "Norte" con horarios
    And publico el torneo
    Then el torneo aparece para inscripciones
    And equipos varoniles pueden inscribirse
```

### 11.2 Generar Calendario

```gherkin
  @calendario @round-robin
  Scenario: Generar calendario Round Robin
    Given torneo con 8 equipos inscritos
    And formato "Round Robin"
    And 2 campos con horarios sábado y domingo
    When genero el calendario
    Then se crean 28 partidos (n*(n-1)/2)
    And cada equipo juega contra todos
    And no hay conflictos de horario
    And equipos son notificados
```

```gherkin
  @calendario @grupos
  Scenario: Generar calendario Grupos + Playoffs
    Given torneo con 16 equipos
    And formato "Grupos + Playoffs"
    When genero el calendario
    Then se crean 4 grupos de 4 equipos
    And 24 partidos de fase de grupos
    And bracket de playoffs (cuartos, semi, final)
```

---

## 12. 🛠️ Especificación Técnica

### 12.1 API Endpoints

| Método | Endpoint                                   | Descripción    | Auth  |
| ------ | ------------------------------------------ | -------------- | :---: |
| POST   | `/api/v1/torneos`                          | Crear torneo   | ✅ Org |
| GET    | `/api/v1/torneos`                          | Listar torneos |   ✅   |
| GET    | `/api/v1/torneos/:id`                      | Obtener torneo |   ✅   |
| PUT    | `/api/v1/torneos/:id`                      | Actualizar     | ✅ Org |
| PUT    | `/api/v1/torneos/:id/publicar`             | Publicar       | ✅ Org |
| PUT    | `/api/v1/torneos/:id/cerrar-inscripciones` | Cerrar         | ✅ Org |
| POST   | `/api/v1/torneos/:id/generar-calendario`   | Generar        | ✅ Org |
| GET    | `/api/v1/torneos/:id/calendario`           | Ver calendario |   ✅   |
| GET    | `/api/v1/torneos/:id/tabla`                | Ver posiciones |   ✅   |
| POST   | `/api/v1/torneos/:id/campos`               | Agregar campo  | ✅ Org |

### 12.2 Modelo de Base de Datos

```sql
CREATE TABLE torneos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(100) NOT NULL,
    descripcion TEXT,
    formato VARCHAR(30) NOT NULL,
    categoria VARCHAR(20) NOT NULL,
    fecha_inicio DATE NOT NULL,
    fecha_fin DATE NOT NULL,
    fecha_limite_inscripcion DATE NOT NULL,
    cupo_maximo INT NOT NULL CHECK (cupo_maximo >= 4),
    cupo_minimo INT DEFAULT 4,
    costo_inscripcion DECIMAL(10,2) NOT NULL,
    ubicacion VARCHAR(200),
    estado VARCHAR(30) DEFAULT 'BORRADOR',
    organizador_id UUID NOT NULL REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE campos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    torneo_id UUID REFERENCES torneos(id) ON DELETE CASCADE,
    nombre VARCHAR(50) NOT NULL,
    direccion VARCHAR(200),
    capacidad_espectadores INT
);

CREATE TABLE horarios_campo (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    campo_id UUID REFERENCES campos(id) ON DELETE CASCADE,
    dia_semana INT CHECK (dia_semana BETWEEN 0 AND 6),
    hora_inicio TIME NOT NULL,
    hora_fin TIME NOT NULL,
    duracion_partido INT DEFAULT 60
);

CREATE TABLE partidos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    torneo_id UUID REFERENCES torneos(id) ON DELETE CASCADE,
    jornada INT NOT NULL,
    fase VARCHAR(20) DEFAULT 'REGULAR',
    grupo VARCHAR(1),
    equipo_local_id UUID REFERENCES equipos(id),
    equipo_visitante_id UUID REFERENCES equipos(id),
    campo_id UUID REFERENCES campos(id),
    fecha DATE NOT NULL,
    hora TIME NOT NULL,
    estado VARCHAR(20) DEFAULT 'PROGRAMADO',
    arbitro_id UUID REFERENCES arbitros(id)
);

CREATE INDEX idx_torneos_estado ON torneos(estado);
CREATE INDEX idx_torneos_categoria ON torneos(categoria);
CREATE INDEX idx_partidos_torneo ON partidos(torneo_id);
CREATE INDEX idx_partidos_fecha ON partidos(fecha);
```

### 12.3 Algoritmo Round Robin

```typescript
function generarRoundRobin(equipos: Equipo[]): Partido[] {
  const n = equipos.length;
  const partidos: Partido[] = [];
  
  // Si es impar, agregar "bye"
  if (n % 2 !== 0) {
    equipos.push({ id: 'BYE', nombre: 'Descansa' });
  }
  
  const totalEquipos = equipos.length;
  const jornadas = totalEquipos - 1;
  const partidosPorJornada = totalEquipos / 2;
  
  for (let jornada = 0; jornada < jornadas; jornada++) {
    for (let partido = 0; partido < partidosPorJornada; partido++) {
      const local = (jornada + partido) % (totalEquipos - 1);
      let visitante = (totalEquipos - 1 - partido + jornada) % (totalEquipos - 1);
      
      if (partido === 0) {
        visitante = totalEquipos - 1;
      }
      
      // Ignorar partidos con "bye"
      if (equipos[local].id !== 'BYE' && equipos[visitante].id !== 'BYE') {
        partidos.push({
          jornada: jornada + 1,
          equipo_local_id: equipos[local].id,
          equipo_visitante_id: equipos[visitante].id,
          fase: 'REGULAR'
        });
      }
    }
  }
  
  return partidos;
}
```

---

## 13. 🧪 Casos de Prueba

| ID     | Caso                 | Entrada         | Resultado              |
| ------ | -------------------- | --------------- | ---------------------- |
| TC-T01 | Crear torneo         | Datos válidos   | Torneo en BORRADOR     |
| TC-T02 | Publicar torneo      | Config completa | INSCRIPCIONES_ABIERTAS |
| TC-T03 | Generar RR 8 equipos | 8 equipos       | 28 partidos            |
| TC-T04 | Generar grupos 16    | 16 equipos      | 4 grupos + bracket     |
| TC-T05 | Conflicto horario    | Sin slots       | Error horarios         |
| TC-T06 | Cancelar torneo      | EN_CURSO        | Error no permitido     |

---

## 14. 📎 Trazabilidad

| Elemento          | Referencia | Enlace                                                                             |
| ----------------- | ---------- | ---------------------------------------------------------------------------------- |
| Reglas de Negocio | RN-005-XX  | [Ver Reglas](../04-reglas-negocio/reglas-negocio.md#5-reglas-de-torneos-rn-005-xx) |
| Diagrama ER       | TORNEO     | [Ver DG-003](../05-diagramas/DG-003-entidad-relacion.md)                           |
| Diagrama Flujo    | General    | [Ver DG-001](../05-diagramas/DG-001-flujo-general.md)                              |
| RF Relacionado    | RF-003     | [Ver RF-003](./RF-003-inscripcion-torneos.md)                                      |
| RF Siguiente      | RF-006     | [Ver RF-006](./RF-006-gestion-partidos.md)                                         |

---

## Fin del Documento

| Metadata            | Valor                     |
| ------------------- | ------------------------- |
| **Documento**       | RF-005-gestion-torneos.md |
| **Versión**         | v1.0.0-beta               |
| **Última revisión** | 26/02/2026                |
