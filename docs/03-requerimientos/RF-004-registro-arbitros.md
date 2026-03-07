# RF-004: Gestión de Árbitros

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

| Campo                    | Valor                                                |
| ------------------------ | ---------------------------------------------------- |
| **ID**                   | RF-004                                               |
| **Nombre**               | Gestión de Árbitros                                  |
| **Módulo**               | Gestión de Árbitros                                  |
| **Versión**              | v1.0.0-beta                                          |
| **Fecha Creación**       | Febrero 2026                                         |
| **Última Actualización** | 26/02/2026                                           |
| **Estado**               | En Desarrollo                                        |
| **Prioridad**            | 🔴 Alta                                               |
| **Complejidad**          | 🔴 Alta                                               |
| **Sprint**               | Sprint 2                                             |
| **Caso de Uso**          | [CU-004](../06-casos-uso/CU-004-registro-arbitro.md) |

---

## 2. 📜 Histórico de Cambios

| Versión     | Fecha      | Autor    | Descripción        | Tipo   |
| ----------- | ---------- | -------- | ------------------ | ------ |
| v0.1.0      | 20/02/2026 | Analista | Creación inicial   | Nueva  |
| v0.2.0      | 24/02/2026 | Analista | Sistema de rangos  | Mejora |
| v1.0.0-beta | 26/02/2026 | Equipo   | Documento completo | Mayor  |

---

## 3. 📖 Introducción del Requerimiento

### 3.1 Descripción General

El sistema debe gestionar el ciclo completo de árbitros de Tocho Bandera, incluyendo:

- Registro y aprobación de árbitros
- Sistema de rangos jerárquicos (NOVATO → MASTER)
- Gestión de disponibilidad horaria
- Algoritmo de asignación automática a partidos
- Sistema de evaluación y promoción

### 3.2 Sistema de Rangos

```mermaid
flowchart LR
    R1[🟢 NOVATO\n0-10 partidos]
    R2[🔵 JUNIOR\n11-50 partidos]
    R3[🟡 SENIOR\n51-150 partidos]
    R4[🟠 ELITE\n151-300 partidos]
    R5[🔴 MASTER\n301+ partidos]
    
    R1 -->|"≥10 + eval≥3.5"| R2
    R2 -->|"≥50 + eval≥4.0"| R3
    R3 -->|"≥150 + eval≥4.3"| R4
    R4 -->|"≥300 + eval≥4.5"| R5
```

### 3.3 Permisos por Rango

| Rango    | Partidos Req. | Eval. Mín. | Puede Arbitrar   |
| -------- | ------------- | ---------- | ---------------- |
| 🟢 NOVATO | 0-10          | N/A        | Amistosos        |
| 🔵 JUNIOR | 11-50         | ≥ 3.5      | Fase regular     |
| 🟡 SENIOR | 51-150        | ≥ 4.0      | Cuartos de final |
| 🟠 ELITE  | 151-300       | ≥ 4.3      | Semifinales      |
| 🔴 MASTER | 301+          | ≥ 4.5      | Finales          |

---

## 4. 🎯 Objetivo Principal

### 4.1 Objetivo General

> **Gestionar el ciclo de vida completo de los árbitros: registro, aprobación, asignación automática a partidos, evaluación y progresión de carrera.**

### 4.2 Alcance Funcional

#### ✅ Incluido

| Funcionalidad              | Descripción                 |
| -------------------------- | --------------------------- |
| Registro de árbitros       | Datos + certificación       |
| Aprobación por organizador | Flujo de revisión           |
| Sistema de 5 rangos        | NOVATO → MASTER             |
| Disponibilidad semanal     | Calendario de horarios      |
| Asignación automática      | Algoritmo inteligente       |
| Evaluación post-partido    | Por capitanes y organizador |
| Promoción automática       | Basada en métricas          |

#### ❌ Excluido

| Funcionalidad          | Versión |
| ---------------------- | ------- |
| Certificación en línea | v2.0    |
| Video review           | v3.0    |
| Chat en tiempo real    | v2.5    |
| Sanciones automáticas  | v2.0    |

---

## 5. 📊 Diagramas del Requerimiento

### 5.1 Diagrama de Flujo - Registro

```mermaid
flowchart TD
    START([🚀 INICIO]) --> A[Candidato accede]
    A --> B[Llenar formulario]
    B --> C[Subir certificación]
    C --> D[Indicar disponibilidad]
    D --> E[Enviar solicitud]
    E --> F[Estado: PENDIENTE]
    F --> G{Organizador revisa}
    
    G -->|Rechaza| H[Notificar rechazo]
    H --> I[Puede reaplicar]
    I --> END1([FIN])
    
    G -->|Aprueba| J[Crear árbitro NOVATO]
    J --> K[Notificar aprobación]
    K --> L[Árbitro activo]
    L --> END2([🏁 FIN EXITOSO])

    style START fill:#4CAF50,color:#fff
    style END2 fill:#4CAF50,color:#fff
```

### 5.2 Diagrama de Flujo - Asignación

```mermaid
flowchart TD
    START([⚙️ JOB ASIGNACIÓN]) --> A[Detectar partido sin árbitro]
    A --> B[Obtener rango mínimo requerido]
    B --> C[Buscar árbitros disponibles]
    C --> D{¿Hay candidatos?}
    
    D -->|No| E[Alertar: sin cobertura]
    E --> F[Notificar organizador]
    
    D -->|Sí| G[Filtrar por rango mínimo]
    G --> H[Ordenar por evaluación]
    H --> I[Verificar conflictos]
    I --> J{¿Conflictos?}
    
    J -->|Sí| K[Siguiente candidato]
    K --> H
    
    J -->|No| L[Asignar árbitro]
    L --> M[Notificar árbitro]
    M --> N[Actualizar calendario]
    N --> END([🏁 FIN])

    style START fill:#9C27B0,color:#fff
    style END fill:#4CAF50,color:#fff
```

### 5.3 Diagrama de Secuencia - Evaluación

```mermaid
sequenceDiagram
    autonumber
    
    actor ARB as 🎯 Árbitro
    actor CAP as ⭐ Capitanes
    actor ORG as 📋 Organizador
    participant API as ⚙️ API
    participant DB as 🗄️ PostgreSQL
    participant JOB as ⏰ Job Rangos

    Note over ARB,CAP: Partido finaliza
    
    CAP->>API: POST /evaluaciones (calificaciones)
    API->>DB: INSERT evaluacion (capitán)
    
    ORG->>API: POST /evaluaciones (calificaciones)
    API->>DB: INSERT evaluacion (organizador)
    
    API->>DB: Calcular promedio ponderado
    API->>DB: UPDATE arbitro.evaluacion_promedio
    
    Note over JOB,DB: Job nocturno
    JOB->>DB: SELECT árbitros para promoción
    DB-->>JOB: Lista candidatos
    
    loop Por cada candidato
        JOB->>DB: ¿Cumple requisitos?
        alt Cumple
            JOB->>DB: UPDATE rango
            JOB->>API: Notificar promoción
            API-->>ARB: Email: ¡Felicidades!
        end
    end
```

### 5.4 Diagrama de Estado

```mermaid
stateDiagram-v2
    [*] --> Solicitud: Candidato aplica

    state Solicitud {
        [*] --> Pendiente
        Pendiente --> EnRevision: Org. revisa
        EnRevision --> Aprobada: Cumple
        EnRevision --> Rechazada: No cumple
    }

    Rechazada --> [*]
    Aprobada --> Activo

    state Activo {
        [*] --> Novato
        Novato --> Junior: Promoción
        Junior --> Senior: Promoción
        Senior --> Elite: Promoción
        Elite --> Master: Promoción
    }

    state Disponibilidad {
        [*] --> Disponible
        Disponible --> Asignado: Partido asignado
        Asignado --> EnPartido: Día del partido
        EnPartido --> Evaluado: Partido termina
        Evaluado --> Disponible
    }

    Activo --> Suspendido: Sanción
    Activo --> Inactivo: Sin actividad
    Suspendido --> Activo: Cumple sanción

    style Activo fill:#4CAF50,color:#fff
```

---

## 6. 📝 Especificación de Datos

### 6.1 Entidad: Árbitro

| Campo                 | Tipo         | Requerido | Descripción        |
| --------------------- | ------------ | :-------: | ------------------ |
| `id`                  | UUID         |   Auto    | Identificador      |
| `user_id`             | UUID         |     ✅     | FK a users         |
| `nombre_completo`     | VARCHAR(100) |     ✅     | Nombre completo    |
| `fecha_nacimiento`    | DATE         |     ✅     | Mayor de 18        |
| `telefono`            | VARCHAR(15)  |     ✅     | Contacto           |
| `rango`               | ENUM         |   Auto    | NOVATO → MASTER    |
| `partidos_totales`    | INT          |   Auto    | Contador           |
| `evaluacion_promedio` | DECIMAL(3,2) |   Auto    | 0.00-5.00          |
| `certificacion_url`   | VARCHAR(255) |     ✅     | Documento          |
| `estado`              | ENUM         |   Auto    | ACTIVO, SUSPENDIDO |

### 6.2 Entidad: Disponibilidad_Arbitro

| Campo         | Tipo    | Requerido | Descripción   |
| ------------- | ------- | :-------: | ------------- |
| `id`          | UUID    |   Auto    | Identificador |
| `arbitro_id`  | UUID    |     ✅     | FK a arbitros |
| `dia_semana`  | INT     |     ✅     | 0=Dom, 6=Sab  |
| `hora_inicio` | TIME    |     ✅     | Hora inicio   |
| `hora_fin`    | TIME    |     ✅     | Hora fin      |
| `activo`      | BOOLEAN |   Auto    | Habilitado    |

### 6.3 Entidad: Evaluacion_Arbitro

| Campo             | Tipo | Requerido | Descripción          |
| ----------------- | ---- | :-------: | -------------------- |
| `id`              | UUID |   Auto    | Identificador        |
| `asignacion_id`   | UUID |     ✅     | FK a asignaciones    |
| `evaluador_id`    | UUID |     ✅     | FK a users           |
| `tipo_evaluador`  | ENUM |     ✅     | CAPITAN, ORGANIZADOR |
| `conocimiento`    | INT  |     ✅     | 1-5                  |
| `control_partido` | INT  |     ✅     | 1-5                  |
| `imparcialidad`   | INT  |     ✅     | 1-5                  |
| `comunicacion`    | INT  |     ✅     | 1-5                  |
| `comentarios`     | TEXT |     ❌     | Retroalimentación    |

### 6.4 Enumeraciones

```typescript
enum RangoArbitro {
  NOVATO = 'NOVATO',
  JUNIOR = 'JUNIOR',
  SENIOR = 'SENIOR',
  ELITE = 'ELITE',
  MASTER = 'MASTER'
}

enum TipoEvaluador {
  CAPITAN = 'CAPITAN',
  ORGANIZADOR = 'ORGANIZADOR'
}
```

---

## 7. ✅ Validaciones

### 7.1 Validaciones de Registro

| Campo              | Validación       | Mensaje                     |
| ------------------ | ---------------- | --------------------------- |
| `nombre_completo`  | 5-100 caracteres | "Nombre inválido"           |
| `fecha_nacimiento` | ≥ 18 años        | "Debes ser mayor de edad"   |
| `certificacion`    | PDF/JPG ≤5MB     | "Formato inválido"          |
| `disponibilidad`   | ≥ 2 slots/semana | "Indica más disponibilidad" |

### 7.2 Validaciones de Asignación

| Validación     | Regla            | Mensaje                        |
| -------------- | ---------------- | ------------------------------ |
| Disponibilidad | Slot libre       | "No disponible en ese horario" |
| Rango          | >= rango_minimo  | "Rango insuficiente"           |
| Conflicto      | Sin otro partido | "Ya tiene partido asignado"    |
| Equipos        | < 3 veces mismos | "Exceso con estos equipos"     |

---

## 8. 🔒 Reglas de Negocio

### 8.1 Reglas de Registro

| ID        | Regla          | Descripción                        |
| --------- | -------------- | ---------------------------------- |
| RN-004-01 | Mayor de edad  | Árbitros deben tener ≥ 18 años     |
| RN-004-02 | Certificación  | Debe subir documento válido        |
| RN-004-03 | Disponibilidad | Mínimo 2 slots semanales           |
| RN-004-04 | Aprobación     | Requiere aprobación de organizador |

### 8.2 Reglas de Rangos

| ID        | Regla            | Descripción                 |
| --------- | ---------------- | --------------------------- |
| RN-004-05 | Rango inicial    | Todos inician como NOVATO   |
| RN-004-06 | Promoción JUNIOR | ≥ 10 partidos + eval ≥ 3.5  |
| RN-004-07 | Promoción SENIOR | ≥ 50 partidos + eval ≥ 4.0  |
| RN-004-08 | Promoción ELITE  | ≥ 150 partidos + eval ≥ 4.3 |
| RN-004-09 | Promoción MASTER | ≥ 300 partidos + eval ≥ 4.5 |

### 8.3 Reglas de Asignación

| ID        | Regla                | Descripción                    |
| --------- | -------------------- | ------------------------------ |
| RN-004-10 | Rango mínimo         | Partido determina rango mínimo |
| RN-004-11 | Priorizar evaluación | Mayor evaluación = prioridad   |
| RN-004-12 | Evitar repetición    | Máx 3 veces mismos equipos     |
| RN-004-13 | Balancear carga      | Distribuir equitativamente     |

### 8.4 Reglas de Evaluación

| ID        | Regla                  | Descripción                     |
| --------- | ---------------------- | ------------------------------- |
| RN-004-15 | Evaluación obligatoria | Capitanes y organizador evalúan |
| RN-004-16 | Peso evaluación        | Org=40%, Capitanes=30%+30%      |
| RN-004-17 | Promedio acumulado     | Media ponderada histórica       |

---

## 9. ⚙️ Requerimientos No Funcionales

### 9.1 Rendimiento

| ID      | Requerimiento           | Métrica | Meta                     |
| ------- | ----------------------- | ------- | ------------------------ |
| RNF-P01 | Algoritmo asignación    | Tiempo  | < 5s para 50 partidos    |
| RNF-P02 | Búsqueda disponibilidad | Tiempo  | < 1s                     |
| RNF-P03 | Cálculo de rangos       | Tiempo  | < 10s para 1000 árbitros |

### 9.2 Disponibilidad

| ID      | Requerimiento     | Meta          |
| ------- | ----------------- | ------------- |
| RNF-D01 | Job de asignación | 99.9% uptime  |
| RNF-D02 | Notificaciones    | Entrega < 30s |

---

## 10. 🖼️ Mockups de Interfaz

### 10.1 Panel del Árbitro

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
│  │ SAB 28 | 10:00 | Tigres vs Leones | Campo Norte    [CONFIRMAR]  │  │
│  │ DOM 01 | 14:00 | Águilas vs Pumas | Deportivo Sur  [CONFIRMAR]  │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  📊 MIS ESTADÍSTICAS                                                    │
│  ┌────────────────┬────────────────┬────────────────┐                  │
│  │ Partidos: 23   │ Este mes: 4    │ Eval: 4.2 ⭐  │                  │
│  └────────────────┴────────────────┴────────────────┘                  │
│                                                                          │
│  [📆 Mi Disponibilidad]  [📜 Historial]  [💰 Mis Pagos]                │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. ✨ Criterios de Aceptación

### 11.1 Registro

```gherkin
Feature: RF-004 Gestión de Árbitros

  @registro @happy-path
  Scenario: Registro exitoso de árbitro
    Given que soy mayor de 18 años
    And tengo certificación válida
    When completo el formulario
    And subo mi certificación
    And indico disponibilidad semanal
    Then mi solicitud queda PENDIENTE
    And el organizador recibe notificación

  @aprobacion
  Scenario: Organizador aprueba árbitro
    Given existe solicitud pendiente de "Carlos Ruiz"
    When el organizador la aprueba
    Then se crea árbitro con rango NOVATO
    And Carlos recibe email de bienvenida
```

### 11.2 Asignación

```gherkin
  @asignacion @automatica
  Scenario: Asignación automática a partido regular
    Given el partido "Tigres vs Leones" requiere árbitro JUNIOR+
    And hay 5 árbitros JUNIOR+ disponibles
    When el sistema ejecuta asignación
    Then selecciona el de mejor evaluación
    And que no tenga conflictos
    And lo notifica por email
```

### 11.3 Promoción

```gherkin
  @promocion
  Scenario Outline: Promoción automática de rango
    Given soy árbitro <rango_actual>
    And tengo <partidos> partidos
    And evaluación promedio <eval>
    When el sistema calcula rangos
    Then <resultado>

    Examples:
      | rango_actual | partidos | eval | resultado |
      | NOVATO | 15 | 3.8 | Promovido a JUNIOR |
      | JUNIOR | 55 | 4.1 | Promovido a SENIOR |
      | NOVATO | 8 | 4.0 | No promovido |
```

---

## 12. 🛠️ Especificación Técnica

### 12.1 API Endpoints

| Método | Endpoint                                   | Descripción               | Auth  |
| ------ | ------------------------------------------ | ------------------------- | :---: |
| POST   | `/api/v1/arbitros/solicitud`               | Crear solicitud           |   ✅   |
| GET    | `/api/v1/arbitros/solicitudes`             | Listar solicitudes        | ✅ Org |
| PUT    | `/api/v1/arbitros/solicitudes/:id/aprobar` | Aprobar                   | ✅ Org |
| GET    | `/api/v1/arbitros/:id`                     | Obtener árbitro           |   ✅   |
| PUT    | `/api/v1/arbitros/:id/disponibilidad`      | Actualizar disponibilidad |   ✅   |
| POST   | `/api/v1/partidos/:id/asignar-arbitro`     | Asignación manual         | ✅ Org |
| POST   | `/api/v1/evaluaciones`                     | Crear evaluación          |   ✅   |

### 12.2 Modelo de Base de Datos

```sql
CREATE TYPE rango_arbitro AS ENUM ('NOVATO', 'JUNIOR', 'SENIOR', 'ELITE', 'MASTER');

CREATE TABLE arbitros (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID UNIQUE REFERENCES users(id),
    nombre_completo VARCHAR(100) NOT NULL,
    fecha_nacimiento DATE NOT NULL CHECK (fecha_nacimiento <= CURRENT_DATE - INTERVAL '18 years'),
    telefono VARCHAR(15),
    rango rango_arbitro DEFAULT 'NOVATO',
    partidos_totales INT DEFAULT 0,
    evaluacion_promedio DECIMAL(3,2) DEFAULT 0.00,
    certificacion_url VARCHAR(255) NOT NULL,
    estado VARCHAR(20) DEFAULT 'ACTIVO',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE disponibilidad_arbitro (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    arbitro_id UUID REFERENCES arbitros(id) ON DELETE CASCADE,
    dia_semana INT CHECK (dia_semana BETWEEN 0 AND 6),
    hora_inicio TIME NOT NULL,
    hora_fin TIME NOT NULL,
    activo BOOLEAN DEFAULT TRUE,
    UNIQUE(arbitro_id, dia_semana, hora_inicio)
);

CREATE TABLE asignaciones_partido (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    partido_id UUID REFERENCES partidos(id),
    arbitro_id UUID REFERENCES arbitros(id),
    estado VARCHAR(20) DEFAULT 'ASIGNADO',
    confirmado_at TIMESTAMP,
    compensacion DECIMAL(10,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(partido_id)
);

CREATE TABLE evaluaciones_arbitro (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asignacion_id UUID REFERENCES asignaciones_partido(id),
    evaluador_id UUID REFERENCES users(id),
    tipo_evaluador VARCHAR(20) CHECK (tipo_evaluador IN ('CAPITAN', 'ORGANIZADOR')),
    conocimiento INT CHECK (conocimiento BETWEEN 1 AND 5),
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

### 12.3 Algoritmo de Asignación

```typescript
async function asignarArbitro(partido: Partido): Promise<Arbitro | null> {
  const rangoMinimo = getRangoMinimo(partido.tipo);
  
  const candidatos = await db.query(`
    SELECT a.*, COUNT(ap.id) as partidos_equipos
    FROM arbitros a
    JOIN disponibilidad_arbitro d ON a.id = d.arbitro_id
    LEFT JOIN asignaciones_partido ap ON a.id = ap.arbitro_id
      AND ap.partido_id IN (
        SELECT id FROM partidos 
        WHERE equipo_local_id IN ($1, $2) OR equipo_visitante_id IN ($1, $2)
      )
    WHERE a.estado = 'ACTIVO'
      AND a.rango >= $3
      AND d.dia_semana = $4
      AND d.hora_inicio <= $5 AND d.hora_fin >= $6
      AND NOT EXISTS (
        SELECT 1 FROM asignaciones_partido 
        WHERE arbitro_id = a.id AND partido_id IN (
          SELECT id FROM partidos WHERE fecha = $7
        )
      )
    GROUP BY a.id
    HAVING COUNT(ap.id) < 3
    ORDER BY a.evaluacion_promedio DESC
    LIMIT 1
  `, [partido.equipo_local, partido.equipo_visitante, rangoMinimo, 
      partido.dia_semana, partido.hora, partido.hora, partido.fecha]);
  
  if (candidatos.length === 0) return null;
  
  await db.insert('asignaciones_partido', {
    partido_id: partido.id,
    arbitro_id: candidatos[0].id
  });
  
  await notificarArbitro(candidatos[0], partido);
  return candidatos[0];
}
```

---

## 13. 🧪 Casos de Prueba

| ID     | Caso             | Entrada               | Resultado        |
| ------ | ---------------- | --------------------- | ---------------- |
| TC-A01 | Registro exitoso | Datos válidos         | Solicitud creada |
| TC-A02 | Menor de edad    | 17 años               | Error edad       |
| TC-A03 | Aprobación       | Solicitud válida      | Árbitro NOVATO   |
| TC-A04 | Asignación auto  | Partido sin árbitro   | Árbitro asignado |
| TC-A05 | Promoción JUNIOR | 15 partidos, eval 4.0 | Promovido        |
| TC-A06 | Sin promoción    | 8 partidos            | Sigue NOVATO     |

---

## 14. 📎 Trazabilidad

| Elemento          | Referencia | Enlace                                                                              |
| ----------------- | ---------- | ----------------------------------------------------------------------------------- |
| Caso de Uso       | CU-004     | [Ver CU-004](../06-casos-uso/CU-004-registro-arbitro.md)                            |
| Reglas de Negocio | RN-004-XX  | [Ver Reglas](../04-reglas-negocio/reglas-negocio.md#4-reglas-de-árbitros-rn-004-xx) |
| Diagrama ER       | ARBITRO    | [Ver DG-003](../05-diagramas/DG-003-entidad-relacion.md)                            |
| Glosario          | Términos   | [Ver Glosario](../02-glosario/glosario.md)                                          |

---

## Fin del Documento

| Metadata            | Valor                       |
| ------------------- | --------------------------- |
| **Documento**       | RF-004-registro-arbitros.md |
| **Versión**         | v1.0.0-beta                 |
| **Última revisión** | 26/02/2026                  |
