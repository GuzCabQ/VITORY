# Índice de Casos de Uso - Sistema GestDeport

## Resumen Ejecutivo

Este documento presenta el catálogo completo de casos de uso del Sistema de Gestión de Torneos de Tocho Bandera (GestDeport).

---

## Catálogo de Casos de Uso

| ID | Nombre | Actor Principal | Prioridad | Complejidad | Estado |
|----|--------|-----------------|-----------|-------------|--------|
| CU-001 | [Registro de Jugador](./CU-001-registro-jugador.md) | Usuario Anónimo | Alta | Media | Definido |
| CU-002 | [Registro de Equipo](./CU-002-registro-equipo.md) | Jugador Verificado | Alta | Media | Definido |
| CU-003 | [Inscripción a Torneo](./CU-003-inscripcion-torneo.md) | Capitán | Alta | Alta | Definido |
| CU-004 | [Registro de Árbitro](./CU-004-registro-arbitro.md) | Candidato/Admin | Alta | Alta | Definido |
| CU-005 | [Registro de Resultado](./CU-005-registro-resultado.md) | Árbitro | Alta | Media | Definido |

---

## Diagrama de Casos de Uso

```mermaid
flowchart LR
    subgraph Actores["👥 ACTORES"]
        A1((Usuario\nAnónimo))
        A2((Jugador))
        A3((Capitán))
        A4((Árbitro))
        A5((Admin))
    end

    subgraph Jugadores["📋 MÓDULO JUGADORES"]
        CU01[CU-001\nRegistro Jugador]
        CU01B[Verificar Email]
        CU01C[Editar Perfil]
    end

    subgraph Equipos["🏈 MÓDULO EQUIPOS"]
        CU02[CU-002\nRegistro Equipo]
        CU02B[Invitar Jugadores]
        CU02C[Gestionar Roster]
    end

    subgraph Torneos["🏆 MÓDULO TORNEOS"]
        CU03[CU-003\nInscripción Torneo]
        CU03B[Crear Torneo]
        CU03C[Generar Calendario]
    end

    subgraph Arbitros["🏁 MÓDULO ÁRBITROS"]
        CU04[CU-004\nRegistro Árbitro]
        CU04B[Asignar Árbitro]
        CU04C[Evaluar Árbitro]
    end

    subgraph Partidos["⚽ MÓDULO PARTIDOS"]
        CU05[CU-005\nRegistrar Resultado]
        CU05B[Ver Calendario]
        CU05C[Reprogramar Partido]
    end

    A1 --> CU01
    A2 --> CU01B & CU01C
    A2 --> CU02
    A3 --> CU02B & CU02C
    A3 --> CU03
    A4 --> CU04
    A4 --> CU05
    A5 --> CU03B & CU03C
    A5 --> CU04B & CU04C
    A5 --> CU05C

    CU01 --> CU02
    CU02 --> CU03
    CU04 --> CU05
```

---

## Matriz de Actores vs Casos de Uso

| Caso de Uso | Anónimo | Jugador | Capitán | Árbitro | Admin |
|-------------|:-------:|:-------:|:-------:|:-------:|:-----:|
| CU-001 Registro Jugador | ✅ | - | - | - | - |
| CU-002 Registro Equipo | - | ✅ | - | - | - |
| CU-003 Inscripción Torneo | - | - | ✅ | - | - |
| CU-004 Registro Árbitro | ✅ | - | - | - | ✅ |
| CU-005 Registro Resultado | - | - | - | ✅ | - |
| Crear Torneo | - | - | - | - | ✅ |
| Generar Calendario | - | - | - | - | ✅ |
| Asignar Árbitro | - | - | - | - | ✅ |
| Ver Calendario | - | ✅ | ✅ | ✅ | ✅ |
| Ver Resultados | - | ✅ | ✅ | ✅ | ✅ |

---

## Dependencias entre Casos de Uso

```mermaid
flowchart TD
    CU01[CU-001\nRegistro Jugador]
    CU02[CU-002\nRegistro Equipo]
    CU03[CU-003\nInscripción Torneo]
    CU04[CU-004\nRegistro Árbitro]
    CU05[CU-005\nRegistrar Resultado]
    
    CT[Crear Torneo]
    GC[Generar Calendario]
    AA[Asignar Árbitro]
    
    CU01 -->|"Prerrequisito"| CU02
    CU02 -->|"Prerrequisito"| CU03
    CT -->|"Prerrequisito"| CU03
    CU03 -->|"Prerrequisito"| GC
    CU04 -->|"Prerrequisito"| AA
    GC -->|"Prerrequisito"| AA
    AA -->|"Prerrequisito"| CU05
```

---

## Plantilla de Caso de Uso

Cada caso de uso documentado sigue esta estructura completa de **20 secciones**:

### Estructura del Documento

| # | Sección | Descripción |
|---|---------|-------------|
| 1 | 📋 Información General | ID, versión, fecha, estado, prioridad, complejidad |
| 2 | 📜 Histórico de Cambios | Registro de versiones y modificaciones |
| 3 | 📖 Introducción del Requerimiento | Contexto, problema, solución, beneficios |
| 4 | 🎯 Objetivo Principal | Objetivo general, específicos, alcance (in/out) |
| 5 | 📊 Diagramas del Sistema | 7 diagramas: Caso de Uso, Secuencia, Flujo, Estado, BPMN, Decisión, Arquitectura |
| 6 | 👥 Actores Involucrados | Principal, secundarios, stakeholders |
| 7 | 🔄 Diagrama de Actividades Detallado | Flujo completo de actividades |
| 8 | ✅ Precondiciones | Sistema, usuario, técnicas |
| 9 | 📝 Flujo de Eventos | Básico, alternos, excepción |
| 10 | 🔌 Puntos de Extensión | Extensiones futuras planificadas |
| 11 | ⚙️ Requerimientos Especiales | Seguridad, rendimiento, usabilidad, datos |
| 12 | ✔️ Post-Condiciones | Éxito, verificación, fracaso |
| 13 | 🔍 Validaciones | Entrada, negocio, seguridad |
| 14 | ✨ Criterios de Aceptación | Principales y secundarios (Gherkin) |
| 15 | 🔗 Casos de Uso Asociados | Relaciones y dependencias |
| 16 | 📚 Glosario de Términos | Términos específicos del CU |
| 17 | 🛠️ Notas de Implementación | Endpoints, código, SQL |
| 18 | 🔀 Relación con Otros Requerimientos | Matriz de trazabilidad |
| 19 | 📎 Trazabilidad | Enlaces navegables a RF, RN, DG |
| 20 | 🖼️ Mockups de Interfaz | Representación ASCII de UI |

### Versionado Semántico

| Etiqueta | Tipo | Descripción |
|----------|------|-------------|
| v1.0.0-alpha | Interno | Funcionalidad incompleta |
| v1.0.0-beta | QA/UAT | Candidata para pruebas |
| v1.0.0-rc | Pre-producción | Release Candidate |
| v1.0.0-MVP | Producción inicial | Versión mínima funcional |
| v1.0.0-hotfix | Emergencia | Corrección urgente |

---

## Métricas de Casos de Uso

| Métrica | Valor |
|---------|-------|
| Total de Casos de Uso | 5 principales + 8 secundarios |
| Casos de Alta Prioridad | 5 |
| Casos de Alta Complejidad | 3 (CU-003, CU-004, CU-005) |
| Actores Identificados | 7 |
| Secciones por CU | 20 |
| Diagramas por CU | 7+ (Mermaid) |
| Criterios de Aceptación | 50+ (Gherkin) |
| Endpoints API documentados | 35+ |
| Tablas SQL definidas | 15+ |

---

## Cobertura por Módulo

| Módulo | Casos de Uso | Completitud |
|--------|--------------|-------------|
| Jugadores | CU-001 | ✅ 100% |
| Equipos | CU-002 | ✅ 100% |
| Torneos | CU-003 | ✅ 100% |
| Árbitros | CU-004 | ✅ 100% |
| Partidos | CU-005 | ✅ 100% |

---

## Referencias

- [Glosario de Términos](../02-glosario/glosario.md)
- [Reglas de Negocio](../04-reglas-negocio/reglas-negocio.md)
- [Diagrama Entidad-Relación](../05-diagramas/DG-003-entidad-relacion.md)
- [Requerimientos Funcionales](../03-requerimientos/)
