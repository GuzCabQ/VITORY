# RF-006: Gestión de Partidos y Resultados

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

| Campo | Valor |
|-------|-------|
| **ID** | RF-006 |
| **Nombre** | Gestión de Partidos y Resultados |
| **Módulo** | Gestión de Partidos |
| **Versión** | v1.0.0-beta |
| **Fecha Creación** | Febrero 2026 |
| **Última Actualización** | 26/02/2026 |
| **Estado** | En Desarrollo |
| **Prioridad** | 🔴 Alta |
| **Complejidad** | 🟡 Media |
| **Sprint** | Sprint 3 |
| **Caso de Uso** | [CU-005](../06-casos-uso/CU-005-registro-resultado.md) |

---

## 2. 📜 Histórico de Cambios

| Versión | Fecha | Autor | Descripción | Tipo |
|---------|-------|-------|-------------|------|
| v0.1.0 | 22/02/2026 | Analista | Creación inicial | Nueva |
| v0.2.0 | 25/02/2026 | Analista | Estadísticas individuales | Mejora |
| v1.0.0-beta | 26/02/2026 | Equipo | Documento completo | Mayor |

---

## 3. 📖 Introducción del Requerimiento

### 3.1 Descripción General

El sistema debe gestionar los partidos de Tocho Bandera incluyendo:

- Visualización de calendario de partidos
- Registro de resultados por el árbitro
- Captura de estadísticas individuales
- Validación múltiple (árbitro + capitanes)
- Actualización automática de tabla de posiciones
- Proceso de disputa de resultados

### 3.2 Sistema de Puntuación

| Evento | Puntos | Descripción |
|--------|--------|-------------|
| Touchdown | 6 | Anotación principal |
| Conversión 1pt | 1 | Desde línea de 3 yardas |
| Conversión 2pts | 2 | Desde línea de 10 yardas |
| Safety | 2 | Tacleado en zona de anotación propia |
| Pick-6 | 6 | Intercepción devuelta a TD |

### 3.3 Tabla de Posiciones

| Resultado | Puntos |
|-----------|--------|
| Victoria | 3 |
| Empate | 1 |
| Derrota | 0 |

**Criterios de desempate:** Puntos → Diferencia → Puntos a favor → Enfrentamiento directo

---

## 4. 🎯 Objetivo Principal

### 4.1 Objetivo General

> **Gestionar el ciclo de vida de los partidos: desde su programación hasta el registro de resultados, validación múltiple, actualización de estadísticas y mantenimiento de tablas de posiciones en tiempo real.**

### 4.2 Alcance Funcional

#### ✅ Incluido

| Funcionalidad | Descripción |
|---------------|-------------|
| Calendario de partidos | Vista por jornada/equipo |
| Registro de resultado | Marcador por tiempo |
| Estadísticas individuales | TD, INT, yardas, etc. |
| Validación triple | Árbitro + 2 capitanes |
| Tabla de posiciones | Automática |
| Disputa de resultados | Proceso formal |
| Reprogramación | Cambio de fecha/hora |

#### ❌ Excluido

| Funcionalidad | Versión |
|---------------|---------|
| Estadísticas en tiempo real | v2.0 |
| Video highlights | v2.5 |
| Play-by-play | v3.0 |
| Transmisión en vivo | v3.0 |

---

## 5. 📊 Diagramas del Requerimiento

### 5.1 Diagrama de Estado del Partido

```mermaid
stateDiagram-v2
    [*] --> Programado: Calendario generado

    state Programado {
        [*] --> Pendiente
        Pendiente --> ArbitroAsignado: Se asigna árbitro
        ArbitroAsignado --> Confirmado: Árbitro confirma
    }

    Confirmado --> EnCurso: Hora de inicio

    state EnCurso {
        [*] --> PrimerTiempo
        PrimerTiempo --> MedioTiempo
        MedioTiempo --> SegundoTiempo
        SegundoTiempo --> TiempoExtra: Empate
        SegundoTiempo --> Finalizado: Hay ganador
        TiempoExtra --> Finalizado
    }

    Finalizado --> RegistrandoResultado

    state RegistrandoResultado {
        [*] --> ArbitroRegistra
        ArbitroRegistra --> PendienteValidacion: Envía
        PendienteValidacion --> ValidadoLocal: Cap. local confirma
        ValidadoLocal --> ValidadoAmbos: Cap. visitante confirma
        PendienteValidacion --> Disputado: Capitán disputa
    }

    Disputado --> EnRevision: Organizador analiza
    EnRevision --> ValidadoAmbos: Resuelto

    ValidadoAmbos --> ResultadoOficial

    state ResultadoOficial {
        [*] --> ActualizandoTabla
        ActualizandoTabla --> ActualizandoStats
        ActualizandoStats --> Completado
    }

    Completado --> [*]

    Programado --> Pospuesto: Reprogramar
    Pospuesto --> Programado: Nueva fecha
    Programado --> Cancelado: Cancelar
    
    style ResultadoOficial fill:#4CAF50,color:#fff
```

### 5.2 Diagrama de Flujo - Registro de Resultado

```mermaid
flowchart TD
    START([🚀 PARTIDO FINALIZA]) --> A[Árbitro accede a registro]
    A --> B[Ingresar marcador 1T]
    B --> C[Ingresar marcador 2T]
    C --> D{¿Empate?}
    
    D -->|Sí| E[Ingresar tiempo extra]
    D -->|No| F[Calcular total]
    E --> F
    
    F --> G[Ingresar estadísticas individuales]
    G --> H{¿Datos completos?}
    
    H -->|No| I[Advertencia]
    I --> G
    
    H -->|Sí| J[Árbitro envía resultado]
    J --> K[Estado: PENDIENTE_VALIDACION]
    K --> L[Notificar capitanes]
    
    L --> M{¿Capitán local?}
    M -->|Disputa| N[Abrir disputa]
    M -->|Confirma| O{¿Capitán visitante?}
    
    O -->|Disputa| N
    O -->|Confirma| P[3/3 confirmaciones]
    
    N --> Q[Organizador revisa]
    Q --> R{¿Resolución?}
    R -->|Mantener| P
    R -->|Modificar| S[Corregir resultado]
    S --> P
    
    P --> T[RESULTADO OFICIAL]
    T --> U[Actualizar tabla]
    U --> V[Actualizar stats]
    V --> W[Notificar]
    W --> END([🏁 FIN])

    style START fill:#FF9800,color:#fff
    style END fill:#4CAF50,color:#fff
```

### 5.3 Diagrama de Secuencia

```mermaid
sequenceDiagram
    autonumber
    
    actor ARB as 🎯 Árbitro
    actor CL as ⭐ Cap. Local
    actor CV as ⭐ Cap. Visitante
    participant W as 🌐 Frontend
    participant API as ⚙️ API
    participant DB as 🗄️ PostgreSQL
    participant CALC as 📊 Calculadora

    Note over ARB: Partido finaliza
    ARB->>W: Registrar resultado
    W->>API: POST /partidos/:id/resultado
    API->>DB: INSERT resultado (PENDIENTE)
    API-->>W: Resultado guardado
    
    par Notificaciones
        API-->>CL: Email: confirma resultado
        API-->>CV: Email: confirma resultado
    end
    
    CL->>W: Ver resultado
    CL->>W: Confirmar ✓
    W->>API: PUT /resultados/:id/confirmar
    API->>DB: UPDATE confirmado_local = true
    
    CV->>W: Ver resultado
    CV->>W: Confirmar ✓
    W->>API: PUT /resultados/:id/confirmar
    API->>DB: UPDATE confirmado_visitante = true
    
    API->>DB: ¿3/3 confirmaciones?
    DB-->>API: Sí
    
    API->>DB: UPDATE estado = 'OFICIAL'
    API->>CALC: Recalcular tabla
    CALC->>DB: UPDATE posiciones
    CALC->>DB: UPDATE estadísticas_jugador
    
    API-->>CL: Resultado oficial
    API-->>CV: Resultado oficial
```

---

## 6. 📝 Especificación de Datos

### 6.1 Entidad: Resultado

| Campo | Tipo | Requerido | Descripción |
|-------|------|:---------:|-------------|
| `id` | UUID | Auto | Identificador |
| `partido_id` | UUID | ✅ | FK a partidos (unique) |
| `arbitro_id` | UUID | ✅ | FK a arbitros |
| `marcador_local_1t` | INT | ✅ | Puntos 1er tiempo |
| `marcador_local_2t` | INT | ✅ | Puntos 2do tiempo |
| `marcador_local_ot` | INT | ❌ | Puntos overtime |
| `marcador_visitante_1t` | INT | ✅ | Puntos 1er tiempo |
| `marcador_visitante_2t` | INT | ✅ | Puntos 2do tiempo |
| `marcador_visitante_ot` | INT | ❌ | Puntos overtime |
| `estado` | ENUM | Auto | Estado de validación |
| `confirmado_arbitro` | BOOLEAN | Auto | TRUE |
| `confirmado_local` | BOOLEAN | Auto | FALSE |
| `confirmado_visitante` | BOOLEAN | Auto | FALSE |
| `fecha_oficial` | TIMESTAMP | Auto | Cuando se oficializa |

### 6.2 Entidad: Estadistica_Partido

| Campo | Tipo | Requerido | Descripción |
|-------|------|:---------:|-------------|
| `id` | UUID | Auto | Identificador |
| `resultado_id` | UUID | ✅ | FK a resultados |
| `jugador_id` | UUID | ✅ | FK a jugadores |
| `equipo_id` | UUID | ✅ | FK a equipos |
| `td_pase` | INT | Auto | Touchdowns por pase |
| `td_acarreo` | INT | Auto | Touchdowns por acarreo |
| `yardas_pase` | INT | Auto | Yardas por pase |
| `yardas_acarreo` | INT | Auto | Yardas por acarreo |
| `intercepciones_lanzadas` | INT | Auto | INTs lanzadas |
| `intercepciones_atrapadas` | INT | Auto | INTs atrapadas |
| `sacks` | INT | Auto | Capturas al QB |
| `recepciones` | INT | Auto | Pases atrapados |
| `flag_pulls` | INT | Auto | Banderas arrancadas |

### 6.3 Entidad: Posiciones

| Campo | Tipo | Requerido | Descripción |
|-------|------|:---------:|-------------|
| `id` | UUID | Auto | Identificador |
| `torneo_id` | UUID | ✅ | FK a torneos |
| `equipo_id` | UUID | ✅ | FK a equipos |
| `partidos_jugados` | INT | Auto | PJ |
| `victorias` | INT | Auto | PG |
| `empates` | INT | Auto | PE |
| `derrotas` | INT | Auto | PP |
| `puntos_favor` | INT | Auto | PF |
| `puntos_contra` | INT | Auto | PC |
| `diferencia` | INT | Generated | PF - PC |
| `puntos` | INT | Generated | PG*3 + PE |
| `posicion` | INT | Calculated | Lugar en tabla |

### 6.4 Enumeraciones

```typescript
enum EstadoResultado {
  PENDIENTE_VALIDACION = 'PENDIENTE_VALIDACION',
  DISPUTADO = 'DISPUTADO',
  OFICIAL = 'OFICIAL'
}

enum EstadoPartido {
  PROGRAMADO = 'PROGRAMADO',
  EN_CURSO = 'EN_CURSO',
  FINALIZADO = 'FINALIZADO',
  POSPUESTO = 'POSPUESTO',
  CANCELADO = 'CANCELADO'
}
```

---

## 7. ✅ Validaciones

### 7.1 Validaciones de Resultado

| Campo | Validación | Mensaje |
|-------|------------|---------|
| `marcador` | 0-99 | "Marcador inválido" |
| Coherencia | Total = 1T + 2T + OT | "Suma incorrecta" |
| Múltiplos | Puntos válidos (1,2,6,7,8) | "Puntuación imposible" |
| Tiempo | Registro < 4h post-partido | "Tiempo límite excedido" |

### 7.2 Validaciones de Estadísticas

| Validación | Regla | Mensaje |
|------------|-------|---------|
| Jugador válido | ∈ roster_torneo | "Jugador no está en roster" |
| Valores positivos | >= 0 | "Valor negativo inválido" |
| TD coherentes | <= TD totales | "TDs exceden marcador" |

### 7.3 Validaciones de Negocio

```mermaid
flowchart TD
    V1{¿Partido FINALIZADO?}
    V1 -->|No| E1[Esperar fin]
    V1 -->|Sí| V2{¿Usuario es árbitro?}
    V2 -->|No| E2[Sin permiso]
    V2 -->|Sí| V3{¿Ya hay resultado?}
    V3 -->|Sí| E3[Ya registrado]
    V3 -->|No| V4{¿Dentro de 4h?}
    V4 -->|No| E4[Tiempo excedido]
    V4 -->|Sí| OK[✅ Puede registrar]
    
    style OK fill:#4CAF50,color:#fff
```

---

## 8. 🔒 Reglas de Negocio

### 8.1 Reglas de Registro

| ID | Regla | Descripción |
|----|-------|-------------|
| RN-006-01 | Solo árbitro | Solo el árbitro asignado registra |
| RN-006-02 | Tiempo límite | 4 horas después del partido |
| RN-006-03 | Un resultado | Un partido = un resultado |
| RN-006-04 | Datos mínimos | Marcador obligatorio |

### 8.2 Reglas de Validación

| ID | Regla | Descripción |
|----|-------|-------------|
| RN-006-05 | Triple validación | Árbitro + 2 capitanes |
| RN-006-06 | Timeout capitanes | 72h para confirmar |
| RN-006-07 | Confirmación tácita | Sin respuesta = acepta |
| RN-006-08 | Disputa formal | Requiere motivo |

### 8.3 Reglas de Tabla

| ID | Regla | Descripción |
|----|-------|-------------|
| RN-006-10 | Victoria = 3 pts | Ganar otorga 3 puntos |
| RN-006-11 | Empate = 1 pt | Empate otorga 1 punto |
| RN-006-12 | Derrota = 0 pts | Perder otorga 0 puntos |
| RN-006-13 | Desempate | Dif > PF > Enf. directo |

### 8.4 Reglas de Forfeit

| ID | Regla | Descripción |
|----|-------|-------------|
| RN-006-15 | No presentarse | 21-0 a favor del presente |
| RN-006-16 | Sanción | Equipo ausente recibe sanción |
| RN-006-17 | Sin stats | No se registran estadísticas |

---

## 9. ⚙️ Requerimientos No Funcionales

### 9.1 Rendimiento

| ID | Requerimiento | Métrica | Meta |
|----|---------------|---------|------|
| RNF-P01 | Registro resultado | Tiempo | < 3s |
| RNF-P02 | Actualizar tabla | Tiempo | < 5s |
| RNF-P03 | Carga calendario | Tiempo | < 2s |
| RNF-P04 | Calcular stats | Tiempo | < 10s |

### 9.2 Consistencia

| ID | Requerimiento | Descripción |
|----|---------------|-------------|
| RNF-C01 | Transaccional | Resultado + tabla atómico |
| RNF-C02 | Integridad | Stats consistentes con resultado |
| RNF-C03 | Ordenamiento | Tabla siempre ordenada |

---

## 10. 🖼️ Mockups de Interfaz

### 10.1 Calendario de Partidos

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 COPA PRIMAVERA 2026                                     Jornada 5   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  📅 SÁBADO 28 FEBRERO                                                   │
│  ─────────────────────────────────────────────────────────────────────  │
│  │ Hora  │ Local           │     │ Visitante       │ Campo    │ Estado ││
│  ├───────┼─────────────────┼─────┼─────────────────┼──────────┼────────┤│
│  │ 09:00 │ 🐯 Tigres       │ vs  │ 🦁 Leones       │ Norte    │ 🟢 PRO ││
│  │ 10:30 │ 🦅 Águilas      │ vs  │ 🐆 Panteras     │ Norte    │ 🟢 PRO ││
│  │ 12:00 │ 🐻 Osos         │ vs  │ 🐺 Lobos        │ Sur      │ 🟢 PRO ││
│  │ 13:30 │ 🦊 Zorros       │ vs  │ 🐍 Víboras      │ Sur      │ 🟢 PRO ││
│                                                                          │
│  📅 DOMINGO 01 MARZO                                                    │
│  ─────────────────────────────────────────────────────────────────────  │
│  │ 10:00 │ 🐯 Tigres       │ 21  │ 🐆 Panteras  14 │ Norte    │ ✅ FIN ││
│  │ 12:00 │ 🦅 Águilas      │ vs  │ 🐻 Osos         │ Sur      │ 🟢 PRO ││
│                                                                          │
│  [◀ Jornada 4]    [📊 Ver Tabla]    [Jornada 6 ▶]                      │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 10.2 Registro de Resultado

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 REGISTRAR RESULTADO                        🎯 Árbitro: Carlos Ruiz │
├─────────────────────────────────────────────────────────────────────────┤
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
│  🐯 TIGRES FC                                        [+ Agregar]        │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │ #10 Juan Pérez    │ TD: [2] │ Yds: [145] │ INT: [0]               │ │
│  │ #7  Carlos López  │ Rec: [4] │ Yds: [78] │ TD: [1]                │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
│         [GUARDAR BORRADOR]           [ENVIAR RESULTADO]                 │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 10.3 Tabla de Posiciones

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏆 TABLA DE POSICIONES - Copa Primavera 2026                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Jornada 5/10 completadas                                               │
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
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. ✨ Criterios de Aceptación

### 11.1 Registro de Resultado

```gherkin
Feature: RF-006 Gestión de Partidos

  @resultado @happy-path
  Scenario: Registro exitoso de resultado
    Given que soy el árbitro del partido "Tigres vs Leones"
    And el partido acaba de finalizar
    When registro marcador Local 21 - Visitante 14
    And agrego estadísticas de 5 jugadores
    And envío el resultado
    Then el resultado queda PENDIENTE_VALIDACION
    And ambos capitanes reciben notificación

  @validacion @confirmacion
  Scenario: Resultado oficializado
    Given existe resultado pendiente
    When el capitán local confirma
    And el capitán visitante confirma
    Then el resultado es OFICIAL
    And la tabla de posiciones se actualiza
    And las estadísticas se agregan
```

### 11.2 Tabla de Posiciones

```gherkin
  @tabla @actualizacion
  Scenario Outline: Actualización de tabla
    Given partido finaliza con resultado <local>-<visitante>
    When el resultado se oficializa
    Then equipo local recibe <pts_local> puntos
    And equipo visitante recibe <pts_visitante> puntos

    Examples:
      | local | visitante | pts_local | pts_visitante |
      | 21 | 14 | 3 | 0 |
      | 14 | 14 | 1 | 1 |
      | 7 | 28 | 0 | 3 |
```

### 11.3 Disputas

```gherkin
  @disputa
  Scenario: Capitán disputa resultado
    Given existe resultado Local 21 - Visitante 14
    When capitán visitante disputa
    And indica "El marcador fue 14-14"
    Then resultado cambia a DISPUTADO
    And organizador es notificado
    And tabla NO se actualiza
```

---

## 12. 🛠️ Especificación Técnica

### 12.1 API Endpoints

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|:----:|
| GET | `/api/v1/partidos/:id` | Obtener partido | ✅ |
| POST | `/api/v1/partidos/:id/resultado` | Registrar resultado | ✅ Árb |
| PUT | `/api/v1/resultados/:id/confirmar` | Confirmar | ✅ Cap |
| POST | `/api/v1/resultados/:id/disputar` | Disputar | ✅ Cap |
| PUT | `/api/v1/resultados/:id/resolver` | Resolver disputa | ✅ Org |
| GET | `/api/v1/torneos/:id/tabla` | Tabla posiciones | ✅ |
| GET | `/api/v1/torneos/:id/calendario` | Calendario | ✅ |
| GET | `/api/v1/jugadores/:id/stats` | Stats jugador | ✅ |

### 12.2 Modelo de Base de Datos

```sql
CREATE TABLE resultados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    partido_id UUID UNIQUE REFERENCES partidos(id),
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
    resultado_id UUID REFERENCES resultados(id) ON DELETE CASCADE,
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

CREATE TABLE posiciones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    torneo_id UUID REFERENCES torneos(id) ON DELETE CASCADE,
    equipo_id UUID REFERENCES equipos(id),
    grupo VARCHAR(1),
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
CREATE INDEX idx_estadisticas_jugador ON estadisticas_partido(jugador_id);
```

### 12.3 Cálculo de Tabla

```typescript
async function actualizarTabla(torneoId: string): Promise<void> {
  const resultados = await db.query(`
    SELECT r.*, p.equipo_local_id, p.equipo_visitante_id
    FROM resultados r
    JOIN partidos p ON r.partido_id = p.id
    WHERE p.torneo_id = $1 AND r.estado = 'OFICIAL'
  `, [torneoId]);
  
  const posiciones = new Map<string, Posicion>();
  
  for (const r of resultados) {
    const local = posiciones.get(r.equipo_local_id) || nuevaPosicion();
    const visitante = posiciones.get(r.equipo_visitante_id) || nuevaPosicion();
    
    local.partidos_jugados++;
    visitante.partidos_jugados++;
    local.puntos_favor += r.marcador_local_total;
    local.puntos_contra += r.marcador_visitante_total;
    visitante.puntos_favor += r.marcador_visitante_total;
    visitante.puntos_contra += r.marcador_local_total;
    
    if (r.marcador_local_total > r.marcador_visitante_total) {
      local.victorias++;
      visitante.derrotas++;
    } else if (r.marcador_local_total < r.marcador_visitante_total) {
      visitante.victorias++;
      local.derrotas++;
    } else {
      local.empates++;
      visitante.empates++;
    }
    
    posiciones.set(r.equipo_local_id, local);
    posiciones.set(r.equipo_visitante_id, visitante);
  }
  
  // Ordenar y asignar posición
  const ordenadas = [...posiciones.entries()]
    .sort((a, b) => {
      const ptsA = a[1].victorias * 3 + a[1].empates;
      const ptsB = b[1].victorias * 3 + b[1].empates;
      if (ptsA !== ptsB) return ptsB - ptsA;
      
      const difA = a[1].puntos_favor - a[1].puntos_contra;
      const difB = b[1].puntos_favor - b[1].puntos_contra;
      if (difA !== difB) return difB - difA;
      
      return b[1].puntos_favor - a[1].puntos_favor;
    });
  
  for (let i = 0; i < ordenadas.length; i++) {
    const [equipoId, pos] = ordenadas[i];
    await db.upsert('posiciones', {
      torneo_id: torneoId,
      equipo_id: equipoId,
      ...pos,
      posicion: i + 1
    });
  }
  
  await cache.del(`tabla:${torneoId}`);
}
```

---

## 13. 🧪 Casos de Prueba

| ID | Caso | Entrada | Resultado |
|----|------|---------|-----------|
| TC-P01 | Registro resultado | Datos válidos | Resultado guardado |
| TC-P02 | Confirmación triple | 3 confirmaciones | Estado OFICIAL |
| TC-P03 | Actualizar tabla | Resultado oficial | Tabla actualizada |
| TC-P04 | Disputa | Capitán disputa | Estado DISPUTADO |
| TC-P05 | Forfeit | Equipo no se presenta | 21-0 automático |
| TC-P06 | Stats individuales | Datos jugador | Stats agregadas |

---

## 14. 📎 Trazabilidad

| Elemento | Referencia | Enlace |
|----------|------------|--------|
| Caso de Uso | CU-005 | [Ver CU-005](../06-casos-uso/CU-005-registro-resultado.md) |
| Reglas de Negocio | RN-006-XX | [Ver Reglas](../04-reglas-negocio/reglas-negocio.md#6-reglas-de-partidos-rn-006-xx) |
| Diagrama ER | RESULTADO | [Ver DG-003](../05-diagramas/DG-003-entidad-relacion.md) |
| RF Anterior | RF-005 | [Ver RF-005](./RF-005-gestion-torneos.md) |
| Glosario | Términos | [Ver Glosario](../02-glosario/glosario.md) |

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | RF-006-gestion-partidos.md |
| **Versión** | v1.0.0-beta |
| **Última revisión** | 26/02/2026 |
