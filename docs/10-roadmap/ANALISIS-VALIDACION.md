# Análisis y Validación del Proyecto GestDeport

---

## Índice

- [1. Estado General del Proyecto](#1-estado-general-del-proyecto)
- [2. Inventario Completo de Documentos](#2-inventario-completo-de-documentos)
- [3. Validación por Módulo](#3-validación-por-módulo)
- [4. Inconsistencias y Gaps Detectados](#4-inconsistencias-y-gaps-detectados)
- [5. Convivencia entre Módulos — Validación](#5-convivencia-entre-módulos--validación)
- [6. Pendientes de Documentación](#6-pendientes-de-documentación)

---

## 1. Estado General del Proyecto

| Indicador | Valor |
|-----------|-------|
| **Fecha de análisis** | 07/03/2026 |
| **Total documentos** | 47 archivos |
| **Requerimientos funcionales** | 13 (RF-001 a RF-013) |
| **Especificaciones técnicas** | 7 (ET-001 a ET-007) |
| **Diagramas** | 8 (DG-000 a DG-007) |
| **Casos de uso** | 5 completos (CU-001 a CU-005) |
| **Casos de prueba** | 5 completos, 3 pendientes |
| **Reglas de negocio** | 18 secciones + nuevas en RF-011/RF-012/RF-013 |

### 1.1 Semáforo de completitud

| Módulo | Documento | Estado |
|--------|-----------|:------:|
| Registro jugadores | RF-001 | ✅ Completo |
| Registro equipos | RF-002 | ✅ Completo |
| Inscripción torneos | RF-003 | ✅ Completo |
| Registro árbitros | RF-004 | ✅ Completo |
| Gestión torneos | RF-005 | ✅ Completo |
| Gestión partidos | RF-006 | ✅ Completo |
| Información médica | RF-007 | ✅ Completo |
| Certificación árbitros | RF-008 | ✅ Completo |
| Clasificación geográfica | RF-009 | ✅ Completo |
| Notificaciones base | RF-010 | ✅ Completo (⚠️ supersedido por RF-012) |
| Roles y permisos | RF-011 | ✅ Completo (nuevo) |
| Notificaciones avanzadas | RF-012 | ✅ Completo (nuevo) |
| Módulo de pagos | RF-013 | ✅ Completo (nuevo) |
| Módulos y plataformas | ET-007 | ✅ Completo (nuevo) |
| Casos de prueba TC-006/007/008 | TC-006 a TC-008 | ❌ Pendientes |
| ER Diagram actualizado | DG-003 | ⚠️ Requiere actualización |
| Arquitectura actualizada | ET-001 | ⚠️ Requiere actualización |

---

## 2. Inventario Completo de Documentos

### 2.1 Requerimientos Funcionales

| ID | Nombre | Versión | Estado | Prioridad |
|----|--------|---------|--------|-----------|
| RF-001 | Registro de Jugadores | v1.0.0-beta | En Desarrollo | 🔴 Alta |
| RF-002 | Registro de Equipos | v1.0.0-beta | En Desarrollo | 🔴 Alta |
| RF-003 | Inscripción a Torneos | v1.0.0-beta | En Desarrollo | 🔴 Alta |
| RF-004 | Registro de Árbitros | v1.0.0-beta | En Desarrollo | 🔴 Alta |
| RF-005 | Gestión de Torneos | v1.0.0-beta | En Desarrollo | 🔴 Alta |
| RF-006 | Gestión de Partidos | v1.0.0-beta | En Desarrollo | 🔴 Alta |
| RF-007 | Información Médica | v1.0.0 | Definido | 🔴 Alta |
| RF-008 | Certificación Árbitros | v1.0.0 | Definido | 🔴 Alta |
| RF-009 | Clasificación Geográfica | v1.0.0 | Definido | 🔴 Alta |
| RF-010 | Notificaciones Base | v1.0.0 | ⚠️ Supersedido por RF-012 | 🔴 Alta |
| RF-011 | Roles y Permisos | v1.0.0 | ✅ Nuevo | 🔴 Alta |
| RF-012 | Notificaciones Avanzadas | v1.0.0 | ✅ Nuevo | 🔴 Alta |
| RF-013 | Módulo de Pagos | v1.0.0 | ✅ Nuevo | 🔴 Alta |

### 2.2 Especificaciones Técnicas

| ID | Nombre | Estado |
|----|--------|--------|
| ET-001 | Arquitectura General | ⚠️ Actualizar (portal único → 2 portales) |
| ET-002 | Publicación Android | ✅ OK |
| ET-003 | Despliegue Web | ✅ OK |
| ET-004 | Publicación iOS | ✅ OK (V3) |
| ET-005 | Consideraciones Legales | ✅ OK |
| ET-006 | Stack Tecnológico | ✅ OK |
| ET-007 | Módulos y Plataformas | ✅ Nuevo |

### 2.3 Diagramas

| ID | Nombre | Estado |
|----|--------|--------|
| DG-000 | Flujo original torneo | ✅ OK (referencia) |
| DG-001 | Flujo general | ⚠️ No refleja 3 módulos |
| DG-002 | Flujo inscripción | ✅ OK |
| DG-003 | Entidad-Relación | ❌ Faltan tablas nuevas (users, org, membresías, pagos, notificaciones) |
| DG-004 | Convivencia de módulos | ✅ Nuevo |
| DG-005 | Flujos de autenticación | ✅ Nuevo |
| DG-006 | Flujos de notificaciones | ✅ Nuevo |
| DG-007 | Flujos de pagos | ✅ Nuevo |

---

## 3. Validación por Módulo

### 3.1 ✅ Módulo: Registro de Jugadores (RF-001)

| Aspecto | Estado | Observación |
|---------|:------:|-------------|
| Flujo de registro | ✅ | Completo en RF-001 y CU-001 |
| Validaciones de campos | ✅ | Especificadas en RF-001 §6-7 |
| Verificación de email | ✅ | Detallado en RF-011 DG-005 |
| Información médica | ✅ | RF-007 complementa RF-001 |
| Casos de prueba | ✅ | TC-001 cubre autenticación |
| Casos de uso | ✅ | CU-001 completo |
| Integración con roles | ✅ | RF-011 define JUGADOR, CAPITAN |
| **Veredicto** | ✅ | **Sin gaps críticos** |

### 3.2 ✅ Módulo: Registro de Equipos (RF-002)

| Aspecto | Estado | Observación |
|---------|:------:|-------------|
| Creación de equipo | ✅ | RF-002, CU-002 |
| Gestión de roster | ✅ | 5-15 jugadores definido |
| Sistema de invitaciones | ✅ | Token por email, 7 días |
| Capitán → CAPITAN | ✅ | RF-011 §3.5 |
| Números de jersey | ✅ | Únicos por equipo |
| Casos de prueba | ✅ | TC-002 (60 casos) |
| **Veredicto** | ✅ | **Sin gaps críticos** |

### 3.3 ✅ Módulo: Inscripción a Torneos (RF-003)

| Aspecto | Estado | Observación |
|---------|:------:|-------------|
| Flujo de inscripción | ✅ | RF-003, CU-003 |
| Validación elegibilidad | ✅ | Categoría y roster |
| Pago tarjeta/SPEI | ✅ | TC-003, RF-013 Tipo 2 |
| Pago OXXO | ⚠️ | Definido en TC-003 pero marcado como V2 en RF-003 — **consistente** |
| Reembolsos | ✅ | RF-013 §8 define política completa |
| Comprobante PDF | ✅ | RF-013 §9 |
| Morosidades | ✅ | RF-012 + RF-013 escalación automática |
| Casos de prueba | ✅ | TC-003 (86 casos) |
| **Veredicto** | ✅ | **Sin gaps — RF-013 complementa RF-003** |

### 3.4 ✅ Módulo: Gestión de Árbitros (RF-004)

| Aspecto | Estado | Observación |
|---------|:------:|-------------|
| Registro y solicitud | ✅ | RF-004, CU-004, DG-005 |
| Rangos: Novato → Master | ✅ | RF-004 |
| Aprobación por operador | ✅ | RF-011 §3.6 define flujo |
| Asignación automática | ✅ | RF-004 |
| Evaluaciones post-partido | ✅ | RF-004 |
| Restricción conflicto interés | ✅ | RN-ACC-002 en RF-011 |
| Pago al árbitro | ✅ | RF-013 Tipo 3 |
| Disponibilidad semana | ✅ | RF-004 |
| **Veredicto** | ✅ | **RF-013 Tipo 3 complementa el pago al árbitro** |

### 3.5 ✅ Módulo: Gestión de Torneos (RF-005)

| Aspecto | Estado | Observación |
|---------|:------:|-------------|
| Crear/configurar torneo | ✅ | RF-005 |
| Formatos: Round Robin, Grupos+Playoffs, Eliminación | ✅ | RF-005 |
| Generación de calendario | ✅ | DG-000, RF-005 |
| Gestión de campos | ✅ | RF-005 |
| Apertura/cierre inscripciones | ✅ | RF-005, RF-003 |
| Publicación pública | ✅ | ET-007 §Web Operación público |
| Ligas | ⚠️ | Mencionadas en ET-007 pero RF separado no existe → V2 |
| **Veredicto** | ⚠️ | **Ligas requieren RF-014 en V2** |

### 3.6 ✅ Módulo: Gestión de Partidos y Resultados (RF-006)

| Aspecto | Estado | Observación |
|---------|:------:|-------------|
| Programar partido | ✅ | RF-006 |
| Registrar resultado (árbitro) | ✅ | RF-006, CU-005 |
| Sistema de puntos Flag Football | ✅ | TD=6, conv1=1, conv2=2, safety=2 |
| Tabla de posiciones | ✅ | RF-006 |
| Criterios de desempate | ✅ | RF-006 |
| Disputas/impugnaciones | ✅ | RF-006 |
| Marcador en tiempo real (APK) | ✅ | RF-012 NA-P05 |
| Casos de prueba | ❌ | TC-007 pendiente |
| **Veredicto** | ⚠️ | **TC-007 pendiente** |

### 3.7 ✅ Módulo: Información Médica (RF-007)

| Aspecto | Estado | Observación |
|---------|:------:|-------------|
| Tipo de sangre | ✅ | RF-007 |
| Alergias | ✅ | RF-007 |
| Contacto de emergencia | ✅ | RF-007 |
| Historial médico básico | ✅ | RF-007 |
| Acceso en emergencias | ✅ | Visible a operadores en Web Op. |
| Casos de prueba | ❌ | TC-008 pendiente |
| **Veredicto** | ⚠️ | **TC-008 pendiente** |

### 3.8 ⚠️ Módulo: Certificación de Árbitros (RF-008)

| Aspecto | Estado | Observación |
|---------|:------:|-------------|
| Exámenes teóricos por nivel | ✅ | RF-008 |
| Pago de examen | ⚠️ | RF-008 menciona pago pero RF-013 no lo incluye como TIPO-4 |
| Costos: Junior $300, Senior $500, Elite $800, Master $1,200 | ✅ | TC-005 |
| Promoción automática por rango | ✅ | RF-004 + RF-008 |
| Acceso a torneos por zona | ✅ | RF-009 |
| Casos de prueba | ✅ | TC-005 (94 casos) |
| **Veredicto** | ⚠️ | **Falta TIPO-4 pago de examen en RF-013** |

### 3.9 ✅ Módulo: Clasificación Geográfica (RF-009)

| Aspecto | Estado | Observación |
|---------|:------:|-------------|
| Jerarquía país→región→estado→ciudad→zona | ✅ | RF-009 |
| Filtro torneos por zona | ✅ | RF-009 |
| Árbitros autorizados por zona | ✅ | RF-009 + RF-004 |
| Segmentación en notificaciones | ✅ | RF-012 §5.4 usa zonas RF-009 |
| **Veredicto** | ✅ | **Bien integrado** |

### 3.10 ✅ Módulo: Roles y Permisos (RF-011)

| Aspecto | Estado | Observación |
|---------|:------:|-------------|
| 8 roles definidos | ✅ | RF-011 §2 |
| Alta por módulo documentada | ✅ | RF-011 §3 |
| Matriz de permisos | ✅ | RF-011 §4-5 |
| Flujos de login | ✅ | DG-005 |
| Flujo olvidé contraseña | ✅ | DG-005 §5 |
| Primer login usuarios invitados | ✅ | DG-005 §4 |
| Políticas de sesión | ✅ | RF-011 §6.5 |
| **Veredicto** | ✅ | **Completo** |

### 3.11 ✅ Módulo: Notificaciones (RF-012)

| Aspecto | Estado | Observación |
|---------|:------:|-------------|
| Sistema A (APK participantes) | ✅ | 22 tipos de notificación definidos |
| Sistema B (Web Operación) | ✅ | 22 tipos para operadores |
| Motor de segmentación (5 dimensiones) | ✅ | RF-012 §5 |
| Motor de programación | ✅ | RF-012 §6 |
| Ventanas horarias | ✅ | RF-012 §6.2 |
| Integración con pagos | ✅ | RF-013 §10 tabla completa |
| Relación con RF-010 | ⚠️ | RF-010 es subconjunto de RF-012 — marcar como supersedido |
| **Veredicto** | ✅ | **RF-010 debe marcarse como SUPERSEDIDO** |

### 3.12 ✅ Módulo: Pagos (RF-013)

| Aspecto | Estado | Observación |
|---------|:------:|-------------|
| Tipo 1 — Membresía SaaS | ✅ | Planes, ciclo, renovación |
| Tipo 2 — Inscripción | ✅ | Tarjeta, OXXO, SPEI |
| Tipo 3 — Arbitraje (3 modelos) | ✅ | Modelos A/B/C |
| Tipo 4 — Examen certificación | ❌ | **Falta agregar** |
| Webhooks Stripe | ✅ | RF-013 §13.2 |
| Reembolsos | ✅ | RF-013 §8 |
| Morosidades (escalación) | ✅ | RF-013 §4.3 + RF-012 |
| Comisiones de plataforma | ✅ | 10% configurable |
| **Veredicto** | ⚠️ | **Agregar Tipo 4 para certificación RF-008** |

---

## 4. Inconsistencias y Gaps Detectados

| # | Tipo | Descripción | Acción | Prioridad |
|---|------|-------------|--------|-----------|
| G-001 | **Gap** | RF-013 no incluye pago de examen de certificación (RF-008) | Agregar TIPO-4 en RF-013 | Media |
| G-002 | **Gap** | TC-006 (Torneos y Calendario) pendiente | Crear TC-006 | Alta |
| G-003 | **Gap** | TC-007 (Partidos y Resultados) pendiente | Crear TC-007 | Alta |
| G-004 | **Gap** | TC-008 (Información Médica) pendiente | Crear TC-008 | Media |
| G-005 | **Gap** | No existe RF para Gestión de Ligas (mencionado en ET-007) | Crear RF-014 en V2 | Media |
| G-006 | **Inconsistencia** | RF-010 sobrepuesto con RF-012 | Marcar RF-010 como SUPERSEDIDO por RF-012 | Baja |
| G-007 | **Inconsistencia** | DG-003 (ER) no tiene tablas: users, organizations, memberships, payments, notifications | Actualizar DG-003 | Alta |
| G-008 | **Inconsistencia** | ET-001 muestra "Portal Web" como único portal; ahora son 2 (Admin + Operación) | Actualizar ET-001 §4 | Media |
| G-009 | **Inconsistencia** | Vision v1 decía "Sistema de pagos excluido" | ✅ Ya corregido en vision-general.md v2.0 | Resuelto |
| G-010 | **Gap** | Falta CU para el módulo de pagos (CU-006) | Crear CU-006 en V2 | Baja |
| G-011 | **Gap** | Falta CU para notificaciones (CU-007) | Crear CU-007 en V2 | Baja |
| G-012 | **Gap** | Stakeholder "Público general" no tiene CU documentado | Pendiente | Baja |
| G-013 | **Inconsistencia** | DG-001 (flujo general) no refleja la estructura de 3 módulos | Actualizar o agregar nota | Baja |
| G-014 | **Gap** | No hay documentación de CFDI/facturación fiscal para México | Agregar en RF-013 v1.1 o ET-005 | Media |
| G-015 | **Gap** | No hay definición de términos de árbitro en glosario para nuevos términos de RF-012/013 | Actualizar glosario | Baja |

---

## 5. Convivencia entre Módulos — Validación

### 5.1 Mapa de dependencias verificado

```
RF-001 (Jugadores) ──────┐
RF-002 (Equipos)   ──────┤
RF-004 (Árbitros)  ──────┼──▶ RF-011 (Roles/Auth)
RF-008 (Certif.)   ──────┘         │
                                    │
RF-003 (Inscripción) ─────────────┐ │
RF-005 (Torneos) ─────────────────┤ │
RF-006 (Partidos) ────────────────┤─┘──▶ RF-013 (Pagos)
RF-009 (Zonas) ───────────────────┘         │
                                            │
RF-013 (Pagos) ─────────────────────────────┤
RF-005 (Torneos) ───────────────────────────┤──▶ RF-012 (Notificaciones)
RF-006 (Partidos) ──────────────────────────┘
```

### 5.2 Verificación de eventos ↔ notificaciones ↔ pagos

| Evento | Pago generado (RF-013) | Notificación generada (RF-012) | ¿Conectado? |
|--------|----------------------|-------------------------------|:-----------:|
| Equipo se inscribe | TIPO-2 PENDIENTE_PAGO | NB-PA01 (web op.) | ✅ |
| Pago confirmado | TIPO-2 COMPLETADO | NA-I02 (APK) + NB-PA02 (web op.) | ✅ |
| Pago rechazado | TIPO-2 FALLIDO | NB-PA07 | ✅ |
| Pago vencido día+1 | TIPO-2 vencido | NB-MO01 | ✅ |
| Árbitro confirma resultado | TIPO-3 liquidar | NA-P04 (resultado) | ✅ |
| Membresía por vencer | TIPO-1 | NB-MB01/02/03 | ✅ |
| Membresía suspendida | TIPO-1 VENCIDO | NB-MB05 | ✅ |
| Torneo publicado | — | NA-T02 (capitalnes en zona) | ✅ |
| Partido en 24h | — | NA-P02 | ✅ |

**Resultado: 100% de los eventos principales tienen notificación y/o pago conectado.**

---

## 6. Pendientes de Documentación

### 6.1 Acciones prioritarias

| Prioridad | Acción | Documento |
|-----------|--------|-----------|
| 🔴 Alta | Crear TC-006 (Torneos y Calendario) | `08-casos-prueba/TC-006-torneos-calendario.md` |
| 🔴 Alta | Crear TC-007 (Partidos y Resultados) | `08-casos-prueba/TC-007-partidos-resultados.md` |
| 🔴 Alta | Actualizar DG-003 (ER Diagram) con nuevas entidades | `05-diagramas/DG-003-entidad-relacion.md` |
| 🟡 Media | Agregar TIPO-4 (pago de examen) en RF-013 | `03-requerimientos/RF-013-modulo-pagos.md` |
| 🟡 Media | Crear TC-008 (Información Médica) | `08-casos-prueba/TC-008-informacion-medica.md` |
| 🟡 Media | Marcar RF-010 como supersedido por RF-012 | `03-requerimientos/RF-010-sistema-notificaciones.md` |
| 🟡 Media | Actualizar ET-001 para reflejar 2 portales web | `07-especificaciones-tecnicas/ET-001-arquitectura-general.md` |
| 🟢 Baja | Crear RF-014 (Gestión de Ligas) en V2 | `03-requerimientos/RF-014-gestion-ligas.md` |
| 🟢 Baja | Actualizar glosario con nuevos términos | `02-glosario/glosario.md` |

---

| Metadata | Valor |
|----------|-------|
| **Documento** | ANALISIS-VALIDACION.md |
| **Versión** | v1.0.0 |
| **Fecha** | 07/03/2026 |
