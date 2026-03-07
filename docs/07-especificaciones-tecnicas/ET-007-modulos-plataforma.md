# ET-007: Clasificación de Módulos y Plataformas

---

## Índice del Documento

- [1. Visión General de Plataformas](#1-visión-general-de-plataformas)
- [2. Módulo 1 — Web Administrador](#2-módulo-1--web-administrador)
- [3. Módulo 2 — Web Operación](#3-módulo-2--web-operación)
- [4. Módulo 3 — APK Móvil](#4-módulo-3--apk-móvil)
- [5. Clasificación de Funcionalidades por Módulo](#5-clasificación-de-funcionalidades-por-módulo)
- [6. Convivencia entre Módulos](#6-convivencia-entre-módulos)
- [7. Matriz de Roles y Acceso](#7-matriz-de-roles-y-acceso)

---

## 1. Visión General de Plataformas

El sistema GestDeport se compone de **tres plataformas** con responsabilidades claramente diferenciadas:

| # | Plataforma | Audiencia Principal | Tipo |
|---|-----------|---------------------|------|
| 1 | **Web Administrador** | Dueño del sistema / Super Admin | Web (privada) |
| 2 | **Web Operación** | Organizadores de torneos, ligas | Web (restringida) |
| 3 | **APK Móvil** | Jugadores, Capitanes, Árbitros | Android APK |

```
┌──────────────────────────────────────────────────────────────────┐
│                     GESTDEPORT ECOSYSTEM                         │
│                                                                  │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────┐  │
│  │  WEB ADMIN      │    │  WEB OPERACIÓN  │    │  APK MÓVIL  │  │
│  │  Control total  │───▶│  Gestión torneos│◀──▶│  Jugadores  │  │
│  │  Membresías     │    │  Ligas/Horarios │    │  Árbitros   │  │
│  │  Pagos/Acceso   │    │  Clasificaciones│    │  Capitanes  │  │
│  └─────────────────┘    └─────────────────┘    └─────────────┘  │
│           │                      │                    │          │
│           └──────────────────────┴────────────────────┘          │
│                              API REST                            │
│                        (Backend compartido)                      │
└──────────────────────────────────────────────────────────────────┘
```

---

## 2. Módulo 1 — Web Administrador

> **Propósito:** Plataforma de control interno y gestión SaaS. Permite al super administrador controlar quién tiene acceso al sistema, gestionar membresías y pagos, y supervisar toda la operación.

### 2.1 Secciones del Módulo

#### 🔑 2.1.1 Gestión de Membresías

| Sección | Descripción | Tipo de Acceso |
|---------|-------------|----------------|
| Planes de membresía | Crear/editar planes: mensual, semestral, anual | Solo Admin |
| Alta de organización | Registrar un nuevo cliente (organización) | Solo Admin |
| Activación/suspensión | Activar o suspender acceso a Web Operación | Solo Admin |
| Renovaciones | Gestionar renovaciones automáticas o manuales | Solo Admin |
| Historial de membresías | Ver historial de cada organización | Solo Admin |

**Planes disponibles:**

| Plan | Duración | Descripción |
|------|----------|-------------|
| Mensual | 30 días | Acceso mensual renovable |
| Semestral | 180 días | Acceso por 6 meses |
| Anual | 365 días | Acceso anual (mejor precio) |

#### 💳 2.1.2 Gestión de Pagos

| Sección | Descripción |
|---------|-------------|
| Dashboard de pagos | Resumen de ingresos, pagos pendientes y vencidos |
| Registro de transacciones | Historial de todos los cobros realizados |
| Facturas y recibos | Generación de comprobantes de pago |
| Métodos de pago | Configurar pasarelas (Stripe, OXXO Pay, transferencia) |
| Alertas de vencimiento | Notificaciones automáticas antes del vencimiento |
| Reportes financieros | Ingresos por periodo, por organización |

#### 🏢 2.1.3 Gestión de Organizaciones (Clientes)

| Sección | Descripción |
|---------|-------------|
| Directorio de organizaciones | Lista de todas las organizaciones registradas |
| Perfil de organización | Datos, contacto, plan activo, módulos habilitados |
| Control de módulos | Habilitar/deshabilitar acceso a secciones de Web Operación |
| Límites operativos | Configurar límites: torneos simultáneos, jugadores, árbitros |
| Usuarios por organización | Gestionar cuentas de operadores dentro de una organización |

#### 🔐 2.1.4 Control de Acceso a Módulos

El Administrador puede habilitar o deshabilitar secciones de Web Operación por organización:

| Módulo controlable | Descripción |
|-------------------|-------------|
| ✅ Torneos | Crear y gestionar torneos |
| ✅ Ligas | Crear y gestionar ligas |
| ✅ Clasificaciones | Ver y publicar clasificaciones |
| ✅ Horarios y Calendarios | Programar partidos |
| ✅ Árbitros | Gestionar árbitros y asignaciones |
| ✅ Equipos y Rosters | Gestionar equipos inscritos |
| ✅ APK — Notificaciones | Enviar notificaciones push a jugadores |
| ✅ Pagos de inscripción | Cobrar inscripciones a equipos |

#### 📊 2.1.5 Reportes y Supervisión

| Sección | Descripción |
|---------|-------------|
| Panel de control global | KPIs del sistema: organizaciones activas, torneos activos, usuarios |
| Logs de actividad | Registro de acciones por organización |
| Soporte / Tickets | Gestión de solicitudes de soporte |
| Configuración del sistema | Parámetros globales, mantenimiento |

---

## 3. Módulo 2 — Web Operación

> **Propósito:** Plataforma operativa para organizadores. Acceden mediante membresía activa otorgada por Web Administrador. Gestiona el día a día de torneos, ligas, árbitros, horarios y clasificaciones.

### 3.1 Secciones del Módulo

#### 🏆 3.1.1 Gestión de Torneos

| Sección | Descripción | RF relacionado |
|---------|-------------|----------------|
| Crear torneo | Configurar nombre, categoría, formato, fechas | RF-005 |
| Configurar bracket | Liguilla, eliminación directa, grupos | RF-005 |
| Calendario de torneo | Programar fechas y fases del torneo | RF-005 |
| Apertura de torneo | Publicar torneo y abrir pre-registro / inscripciones | RF-003 |
| Gestión de inscripciones | Aprobar/rechazar inscripciones de equipos | RF-003 |
| Cierre de torneo | Finalizar y publicar campeón | RF-005 |
| Zona geográfica | Asignar torneo a zona/región | RF-009 |

#### 🥇 3.1.2 Gestión de Ligas

| Sección | Descripción |
|---------|-------------|
| Crear liga | Configurar liga por temporada/año |
| Equipos en liga | Inscribir y gestionar equipos participantes |
| Jornadas | Programar jornadas de la liga |
| Clasificación liga | Tabla de posiciones de la liga |
| Reglas de desempate | Configurar criterios de desempate |

#### 📊 3.1.3 Clasificaciones

| Sección | Descripción | RF relacionado |
|---------|-------------|----------------|
| Tabla de posiciones | Posiciones en tiempo real por torneo/liga | RF-006 |
| Estadísticas de equipos | Puntos, victorias, derrotas, diferencial | RF-006 |
| Estadísticas de jugadores | Touchdowns, intercepciones, capturas | RF-006 |
| Historial de resultados | Resultados de todos los partidos | RF-006 |
| Publicación pública | Compartir clasificaciones públicamente | RF-005 |

#### 📅 3.1.4 Horarios y Programación

| Sección | Descripción | RF relacionado |
|---------|-------------|----------------|
| Calendario general | Vista de todos los partidos programados | RF-005, RF-006 |
| Programar partido | Asignar fecha, hora, campo, árbitros | RF-006 |
| Gestión de campos | Registrar campos disponibles y horarios | RF-005 |
| Reprogramación | Cambiar fecha/hora de partido | RF-006 |
| Conflictos de horario | Detección automática de solapamientos | RF-006 |

#### 🦺 3.1.5 Gestión de Árbitros

| Sección | Descripción | RF relacionado |
|---------|-------------|----------------|
| Directorio de árbitros | Lista de árbitros certificados disponibles | RF-004, RF-008 |
| Asignación automática | Asignar árbitros a partidos por zona y rango | RF-004 |
| Asignación manual | Seleccionar árbitro específico para un partido | RF-006 |
| Evaluaciones | Revisar evaluaciones de desempeño de árbitros | RF-008 |
| Certificaciones | Ver estado de certificación de cada árbitro | RF-008 |
| Conflictos de interés | Bloqueo automático de asignaciones con conflicto | RF-004 |

#### 👥 3.1.6 Gestión de Equipos

| Sección | Descripción | RF relacionado |
|---------|-------------|----------------|
| Directorio de equipos | Todos los equipos registrados en la plataforma | RF-002 |
| Roster de equipo | Ver y gestionar integrantes del equipo | RF-002 |
| Elegibilidad | Verificar que jugadores cumplen requisitos | RF-002, RF-003 |
| Historial de torneos | Torneos en los que ha participado el equipo | RF-005 |

#### 💰 3.1.7 Pagos de Inscripción

| Sección | Descripción | RF relacionado |
|---------|-------------|----------------|
| Cobros de inscripción | Registrar pago de inscripción de equipos | RF-003 |
| Estado de pagos | Ver equipos con pago pendiente/confirmado | RF-003 |
| Reembolsos | Gestionar devoluciones de inscripción | RF-003 |

#### 📢 3.1.8 Comunicación y Notificaciones

| Sección | Descripción | RF relacionado |
|---------|-------------|----------------|
| Enviar notificación | Notificar apertura de torneo a jugadores/capitanes | RF-010 |
| Notificaciones masivas | Anuncios a todos los usuarios de la organización | RF-010 |
| Historial de comunicados | Registro de notificaciones enviadas | RF-010 |

---

## 4. Módulo 3 — APK Móvil

> **Propósito:** Aplicación para jugadores, capitanes y árbitros. Permite participar activamente en torneos: pre-registro, inscripciones, marcadores, notificaciones y seguimiento de resultados.

### 4.1 Secciones del Módulo

#### 🔐 4.1.1 Autenticación

| Sección | Descripción | RF relacionado |
|---------|-------------|----------------|
| Registro de cuenta | Crear cuenta con email verificado | RF-001 |
| Login | Acceso con email y contraseña / biométrico | RF-001 |
| Recuperar contraseña | Reset por email | RF-001 |
| Selección de rol | Jugador, Capitán, Árbitro | RF-001, RF-004 |

#### 👤 4.1.2 Perfil del Jugador

| Sección | Descripción | RF relacionado |
|---------|-------------|----------------|
| Datos personales | Nombre, CURP, fecha de nacimiento, foto | RF-001 |
| Información médica | Tipo de sangre, alergias, contacto emergencia | RF-007 |
| Posición de juego | Posición preferida en el campo | RF-001 |
| Estadísticas personales | Historial de partidos, touchdowns, logros | RF-006 |
| Historial de equipos | Equipos en los que ha participado | RF-002 |

#### 🏈 4.1.3 Equipos

| Sección | Descripción | RF relacionado |
|---------|-------------|----------------|
| Mi equipo | Ver equipo actual, roster y capitán | RF-002 |
| Invitaciones recibidas | Aceptar/rechazar invitaciones de equipo | RF-002 |
| Crear equipo | Crear equipo y convertirse en capitán | RF-002 |
| Gestión de roster (Capitán) | Invitar jugadores, gestionar posiciones | RF-002 |

#### 🏆 4.1.4 Torneos e Inscripciones

| Sección | Descripción | RF relacionado |
|---------|-------------|----------------|
| Explorar torneos | Ver torneos abiertos disponibles | RF-003 |
| Pre-registro | Registrar interés antes de apertura oficial | RF-010 |
| Inscripción a torneo | Inscribir equipo a torneo con pago | RF-003 |
| Inscripción a liga | Inscribir equipo a liga disponible | RF-003 |
| Mis torneos | Torneos en los que participa el equipo | RF-003, RF-005 |
| Notificación apertura | Recibir alerta cuando abre torneo de interés | RF-010 |

#### 📅 4.1.5 Calendario y Partidos

| Sección | Descripción | RF relacionado |
|---------|-------------|----------------|
| Calendario de partidos | Ver próximos partidos del equipo | RF-006 |
| Detalle de partido | Fecha, hora, campo, rival, árbitros | RF-006 |
| Resultados | Ver marcadores de partidos jugados | RF-006 |
| Bracket del torneo | Ver árbol de eliminación actualizado | RF-005 |

#### 📊 4.1.6 Clasificaciones (Consulta)

| Sección | Descripción | RF relacionado |
|---------|-------------|----------------|
| Tabla de posiciones | Ver posiciones del torneo/liga en tiempo real | RF-006 |
| Estadísticas de equipo | Puntos, victorias, diferencial de puntos | RF-006 |
| Estadísticas personales | Mis stats en el torneo activo | RF-006 |
| Clasificación geográfica | Posiciones por zona/región | RF-009 |

#### 🦺 4.1.7 Panel del Árbitro

| Sección | Descripción | RF relacionado |
|---------|-------------|----------------|
| Mis asignaciones | Partidos asignados como árbitro | RF-004, RF-006 |
| Registrar marcador | Capturar resultado del partido en tiempo real | RF-006 |
| Confirmar resultado | Validar y cerrar resultado oficial | RF-006 |
| Mi certificación | Ver nivel, zona y exámenes pendientes | RF-008 |
| Historial de partidos | Partidos arbitrados anteriormente | RF-004 |

#### 🔔 4.1.8 Notificaciones Push

| Tipo de Notificación | Origen | Descripción |
|---------------------|--------|-------------|
| Apertura de torneo | Web Operación | Se abrió torneo de interés (pre-registrado) |
| Invitación a equipo | Capitán (APK) | Un capitán te invita a su equipo |
| Inscripción confirmada | Web Operación | Tu equipo fue inscrito al torneo |
| Partido programado | Web Operación | Se programó tu próximo partido |
| Resultado registrado | Árbitro (APK) | Resultado oficial del partido capturado |
| Recordatorio de partido | Sistema | Aviso 24h y 2h antes del partido |
| Asignación árbitro | Web Operación | Fuiste asignado a arbitrar un partido |
| Pago requerido | Web Operación | Inscripción requiere pago pendiente |
| Membresía por vencer | Web Admin | Aviso de renovación próxima |

---

## 5. Clasificación de Funcionalidades por Módulo

### 5.1 Mapa Completo

| Funcionalidad / RF | Web Admin | Web Operación | APK Móvil |
|-------------------|:---------:|:-------------:|:---------:|
| Gestión de membresías | ✅ Principal | — | — |
| Gestión de pagos (SaaS) | ✅ Principal | — | — |
| Control de acceso a módulos | ✅ Principal | — | — |
| Directorio de organizaciones | ✅ Principal | — | — |
| Reportes globales del sistema | ✅ Principal | — | — |
| Crear/configurar torneos (RF-005) | — | ✅ Principal | — |
| Gestión de ligas | — | ✅ Principal | — |
| Programar partidos y horarios (RF-006) | — | ✅ Principal | — |
| Gestión de campos deportivos | — | ✅ Principal | — |
| Gestión de árbitros (RF-004) | — | ✅ Principal | — |
| Certificación de árbitros (RF-008) | — | ✅ Principal | ✅ Consulta |
| Asignación de árbitros a partidos | — | ✅ Principal | — |
| Inscripciones de equipos (RF-003) | — | ✅ Gestión | ✅ Acción |
| Pagos de inscripción a torneos | — | ✅ Gestión | ✅ Acción |
| Registro de jugadores (RF-001) | — | ✅ Consulta | ✅ Principal |
| Registro de equipos (RF-002) | — | ✅ Gestión | ✅ Principal |
| Invitaciones a equipo | — | — | ✅ Principal |
| Pre-registro a torneos (RF-010) | — | ✅ Consulta | ✅ Principal |
| Información médica (RF-007) | — | ✅ Emergencia | ✅ Principal |
| Registrar marcador/resultado | — | ✅ Supervisión | ✅ Árbitro |
| Tabla de posiciones (RF-006) | — | ✅ Administra | ✅ Consulta |
| Estadísticas de jugadores | — | ✅ Administra | ✅ Consulta |
| Clasificación geográfica (RF-009) | — | ✅ Principal | ✅ Consulta |
| Notificaciones push (RF-010) | — | ✅ Origen | ✅ Destino |
| Notificaciones email | ✅ Membresía | ✅ Torneos | — |
| Calendario público | — | ✅ Principal | ✅ Consulta |

---

## 6. Convivencia entre Módulos

### 6.1 Flujo de Activación (Admin → Operación)

```
Web Administrador                    Web Operación
─────────────────                    ─────────────
1. Registra organización
2. Asigna plan de membresía
3. Registra pago
4. Habilita módulos ──────────────▶  Organización obtiene acceso
5. Crea usuarios operadores ──────▶  Operadores pueden iniciar sesión
```

### 6.2 Flujo Operativo (Operación → APK)

```
Web Operación                        APK Móvil
─────────────                        ─────────
1. Crea torneo
2. Abre pre-registro ──────────────▶ Jugadores reciben notificación push
3. Abre inscripciones ─────────────▶ Capitanes inscriben equipos desde APK
4. Confirma equipos
5. Genera calendario ──────────────▶ Jugadores ven partidos en calendario
6. Asigna árbitros ────────────────▶ Árbitros reciben asignación en APK
7. Partido en curso ───────────────▶ Árbitro registra marcador en APK
8. Resultado confirmado ───────────▶ Todos reciben notificación de resultado
9. Actualiza tabla posiciones ─────▶ Jugadores consultan clasificación en APK
```

### 6.3 Flujo de Control (Admin supervisa todo)

```
Web Administrador
      │
      ├──▶ Supervisa organizaciones activas
      ├──▶ Monitorea pagos y renovaciones
      ├──▶ Puede suspender acceso a Web Operación
      ├──▶ Ve métricas globales (torneos, jugadores, árbitros)
      └──▶ Gestiona soporte a organizaciones
```

### 6.4 Diagrama de Dependencias

```
┌─────────────────────────────────────────────────────────┐
│                   WEB ADMINISTRADOR                      │
│                  (Capa de control)                       │
│                                                          │
│  ┌─────────────┐    ┌──────────────┐    ┌────────────┐  │
│  │ Membresías  │    │    Pagos     │    │   Acceso   │  │
│  │ activas     │───▶│   SaaS       │───▶│  a módulos │  │
│  └─────────────┘    └──────────────┘    └────────────┘  │
│                                               │          │
└───────────────────────────────────────────────┼──────────┘
                                                │ habilita
                                                ▼
┌─────────────────────────────────────────────────────────┐
│                  WEB OPERACIÓN                           │
│              (Capa operativa)                            │
│                                                          │
│  ┌──────────┐  ┌────────┐  ┌──────────┐  ┌──────────┐  │
│  │ Torneos/ │  │Horarios│  │Árbitros  │  │Clasific. │  │
│  │  Ligas   │  │Campos  │  │Asignac.  │  │Resultados│  │
│  └──────────┘  └────────┘  └──────────┘  └──────────┘  │
│       │            │             │             │         │
└───────┼────────────┼─────────────┼─────────────┼─────────┘
        │ eventos    │ calendarios │ asignaciones│ stats
        ▼            ▼             ▼             ▼
┌─────────────────────────────────────────────────────────┐
│                    APK MÓVIL                             │
│              (Capa de participación)                     │
│                                                          │
│  ┌──────────┐  ┌────────┐  ┌──────────┐  ┌──────────┐  │
│  │Jugadores │  │Equipos │  │ Árbitros │  │Notific.  │  │
│  │ Capitanes│  │Inscripc│  │Marcadores│  │Push      │  │
│  └──────────┘  └────────┘  └──────────┘  └──────────┘  │
└─────────────────────────────────────────────────────────┘
```

### 6.5 API Compartida — Endpoints por módulo

| Dominio | Módulo principal | Módulos consumidores |
|---------|-----------------|----------------------|
| `/auth/*` | Compartido | Admin, Operación, APK |
| `/organizations/*` | Web Admin | — |
| `/memberships/*` | Web Admin | Web Operación (valida acceso) |
| `/payments/saas/*` | Web Admin | — |
| `/tournaments/*` | Web Operación | APK (lectura) |
| `/leagues/*` | Web Operación | APK (lectura) |
| `/matches/*` | Web Operación | APK (lectura + árbitro escribe) |
| `/results/*` | APK (árbitro) | Web Operación (supervisión) |
| `/standings/*` | Web Operación | APK (lectura) |
| `/referees/*` | Web Operación | APK (árbitro gestiona perfil) |
| `/players/*` | APK | Web Operación (consulta) |
| `/teams/*` | APK | Web Operación (gestión) |
| `/inscriptions/*` | APK + Web Op. | Ambos con distintos permisos |
| `/notifications/*` | Web Operación | APK (recibe push) |
| `/payments/inscriptions/*` | APK + Web Op. | Ambos |

---

## 7. Matriz de Roles y Acceso

| Rol | Web Admin | Web Operación | APK Móvil |
|-----|:---------:|:-------------:|:---------:|
| **Super Admin** | ✅ Completo | ✅ Solo lectura/supervisión | — |
| **Operador de organización** | — | ✅ Completo | — |
| **Capitán de equipo** | — | — | ✅ Completo |
| **Jugador** | — | — | ✅ (sin panel árbitro) |
| **Árbitro** | — | — | ✅ (con panel árbitro) |
| **Público general** | — | ✅ Solo secciones públicas | — |

### 7.1 Secciones públicas de Web Operación (sin login)

- Tabla de posiciones publicada por el organizador
- Calendario público del torneo
- Resultados de partidos finalizados
- Información general del torneo

---

## Referencias

- [ET-001: Arquitectura General](./ET-001-arquitectura-general.md)
- [DG-004: Diagrama de Convivencia de Módulos](../05-diagramas/DG-004-convivencia-modulos.md)
- [RF-001 al RF-010: Requerimientos Funcionales](../03-requerimientos/)

---

| Metadata | Valor |
|----------|-------|
| **Documento** | ET-007-modulos-plataforma.md |
| **Versión** | v1.0.0 |
| **Fecha** | 07/03/2026 |
