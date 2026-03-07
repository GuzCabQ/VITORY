# RF-012: Módulo Avanzado de Notificaciones y Comunicación Segmentada

---

## Índice del Documento

- [1. Información General](#1-información-general)
- [2. Arquitectura del Módulo](#2-arquitectura-del-módulo)
- [3. Sistema A — Notificaciones a Participantes (APK)](#3-sistema-a--notificaciones-a-participantes-apk)
- [4. Sistema B — Notificaciones Operativas (Web Operación)](#4-sistema-b--notificaciones-operativas-web-operación)
- [5. Motor de Segmentación](#5-motor-de-segmentación)
- [6. Motor de Programación y Horarios](#6-motor-de-programación-y-horarios)
- [7. Catálogo Completo de Notificaciones](#7-catálogo-completo-de-notificaciones)
- [8. Gestión de Plantillas](#8-gestión-de-plantillas)
- [9. Centro de Notificaciones (UI)](#9-centro-de-notificaciones-ui)
- [10. Reglas de Negocio](#10-reglas-de-negocio)
- [11. Especificaciones Técnicas](#11-especificaciones-técnicas)
- [12. Trazabilidad](#12-trazabilidad)

---

## 1. Información General

| Campo | Valor |
|-------|-------|
| **Documento** | RF-012 |
| **Nombre** | Módulo Avanzado de Notificaciones y Comunicación Segmentada |
| **Versión** | v1.0.0 |
| **Fecha** | 07/03/2026 |
| **Prioridad** | Alta |
| **Extiende** | RF-010 (Sistema de Notificaciones base) |
| **Depende de** | RF-005 (Torneos), RF-003 (Inscripciones), RF-009 (Zonas), RF-011 (Roles) |

### 1.1 Propósito

Este módulo define **dos sistemas de notificación** diferenciados que conviven sobre la misma infraestructura:

| Sistema | Audiencia | Plataforma | Enfoque |
|---------|-----------|-----------|---------|
| **Sistema A** | Jugadores, Capitanes, Árbitros | APK Móvil | Torneos, ligas, partidos, marcadores, invitaciones |
| **Sistema B** | Operadores, Administradores de organización | Web Operación | Pagos, morosidades, aperturas internas, alertas operativas |

---

## 2. Arquitectura del Módulo

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    MÓDULO DE NOTIFICACIONES                               │
│                                                                           │
│  ┌─────────────────────────┐    ┌─────────────────────────────────────┐  │
│  │    SISTEMA A            │    │    SISTEMA B                        │  │
│  │  Notificaciones APK     │    │  Notificaciones Web Operación       │  │
│  │  ─────────────────      │    │  ─────────────────────────────      │  │
│  │  · Torneos/Ligas        │    │  · Pagos y morosidades              │  │
│  │  · Partidos/Marcadores  │    │  · Alertas de membresía             │  │
│  │  · Inscripciones        │    │  · Nuevas ligas disponibles         │  │
│  │  · Invitaciones equipo  │    │  · Reportes de actividad            │  │
│  └────────────┬────────────┘    └──────────────┬──────────────────────┘  │
│               │                                │                         │
│               └──────────────┬─────────────────┘                         │
│                              ▼                                            │
│              ┌───────────────────────────────┐                           │
│              │    MOTOR DE SEGMENTACIÓN       │                           │
│              │  · Por torneo                 │                           │
│              │  · Por tipo de liga           │                           │
│              │  · Por tipo de notificación   │                           │
│              │  · Por rol (capitán, jugador) │                           │
│              │  · Por zona/ubicación         │                           │
│              └───────────────┬───────────────┘                           │
│                              ▼                                            │
│              ┌───────────────────────────────┐                           │
│              │    MOTOR DE PROGRAMACIÓN       │                           │
│              │  · Inmediata                  │                           │
│              │  · Programada (fecha/hora)    │                           │
│              │  · Recurrente                 │                           │
│              │  · Disparada por evento       │                           │
│              └───────────────┬───────────────┘                           │
│                              ▼                                            │
│     ┌────────────────────────────────────────────────────────┐           │
│     │                  CANALES DE ENVÍO                       │           │
│     │  Push (FCM) │ Email (SendGrid) │ In-App │ SMS (futuro) │           │
│     └────────────────────────────────────────────────────────┘           │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Sistema A — Notificaciones a Participantes (APK)

### 3.1 Tipos de Notificación — Sistema A

#### 3.1.1 Categoría: Torneos y Ligas

| ID | Evento | Canal | Destinatarios | Cuándo |
|----|--------|-------|---------------|--------|
| NA-T01 | Liga abierta — nuevas inscripciones disponibles | Push + Email | Capitanes de la zona | Al publicar liga |
| NA-T02 | Torneo abierto — inscripciones abiertas | Push + Email | Capitanes con interés previo y zona | Al abrir torneo |
| NA-T03 | Ya puedes inscribirte | Push | Capitanes pre-registrados | Al abrir inscripciones |
| NA-T04 | Próximos torneos en tu zona | Push + Email | Capitanes y jugadores activos | Programado (semanal) |
| NA-T05 | Último día para inscribirse | Push | Capitanes no inscritos, con interés | 24h antes del cierre |
| NA-T06 | Torneo confirmado — ¡arranca pronto! | Push + Email | Todos los inscritos | Al confirmar inicio |
| NA-T07 | Nueva liga de tu categoría disponible | Push | Capitanes por categoría | Al crear liga |
| NA-T08 | Invitación especial a nueva liga | Push + Email | Seleccionados por el organizador | Manual desde Web Op. |

#### 3.1.2 Categoría: Partidos y Marcadores

| ID | Evento | Canal | Destinatarios | Cuándo |
|----|--------|-------|---------------|--------|
| NA-P01 | Recordatorio de partido — 48 horas | Push | Jugadores y capitán del equipo | 48h antes |
| NA-P02 | Recordatorio de partido — 24 horas | Push | Jugadores y capitán del equipo | 24h antes |
| NA-P03 | Recordatorio de partido — 2 horas | Push | Jugadores y capitán del equipo | 2h antes |
| NA-P04 | Resultado del partido registrado | Push | Todos los jugadores de ambos equipos | Al confirmar resultado |
| NA-P05 | Marcador en tiempo real (durante partido) | Push | Capitanes de ambos equipos | Cada anotación |
| NA-P06 | Partido cancelado o reprogramado | Push + Email | Jugadores, capitanes, árbitros | Al cancelar/reprogramar |
| NA-P07 | Partido asignado a árbitro | Push | Árbitro asignado | Al asignar |
| NA-P08 | Cambio de sede o campo | Push + Email | Todos los involucrados | Al cambiar sede |

#### 3.1.3 Categoría: Inscripciones y Pre-registro

| ID | Evento | Canal | Destinatarios | Cuándo |
|----|--------|-------|---------------|--------|
| NA-I01 | Pre-registro confirmado | Push + Email | Capitán | Al pre-registrarse |
| NA-I02 | Inscripción confirmada | Push + Email | Capitán + jugadores del equipo | Al confirmar inscripción |
| NA-I03 | Inscripción rechazada + motivo | Push + Email | Capitán | Al rechazar |
| NA-I04 | Lista de espera — hay lugar disponible | Push + Email | Capitán en lista de espera | Al liberarse un cupo |

#### 3.1.4 Categoría: Equipo e Invitaciones

| ID | Evento | Canal | Destinatarios | Cuándo |
|----|--------|-------|---------------|--------|
| NA-E01 | Invitación a unirse a equipo | Push + Email | Jugador invitado | Al enviar invitación |
| NA-E02 | Jugador aceptó unirse al equipo | Push | Capitán | Al aceptar invitación |
| NA-E03 | Jugador rechazó la invitación | Push | Capitán | Al rechazar invitación |
| NA-E04 | Fuiste removido del equipo | Push + Email | Jugador removido | Al remover |
| NA-E05 | Nuevo capitán asignado | Push | Todo el equipo | Al cambiar capitán |

---

## 4. Sistema B — Notificaciones Operativas (Web Operación)

### 4.1 Tipos de Notificación — Sistema B

#### 4.1.1 Categoría: Pagos e Inscripciones

| ID | Evento | Canal | Destinatarios | Cuándo |
|----|--------|-------|---------------|--------|
| NB-PA01 | Nueva inscripción recibida — pago pendiente | Email + In-App | ORG_ADMIN, ORG_OPERADOR | Al inscribirse equipo |
| NB-PA02 | Pago de inscripción confirmado | Email + In-App | ORG_ADMIN, ORG_OPERADOR | Al confirmar pago |
| NB-PA03 | Equipo con pago vencido (morosidad) | Email + In-App | ORG_ADMIN | Cada 24h si no paga |
| NB-PA04 | Reporte diario de pagos pendientes | Email | ORG_ADMIN | Diario 9:00 AM |
| NB-PA05 | Reporte semanal de ingresos | Email | ORG_ADMIN | Lunes 8:00 AM |
| NB-PA06 | Equipo canceló inscripción — reembolso pendiente | Email + In-App | ORG_ADMIN | Al cancelar |
| NB-PA07 | Pago rechazado — acción requerida | Email + In-App | ORG_ADMIN, ORG_OPERADOR | Al rechazar pago |

#### 4.1.2 Categoría: Morosidades

| ID | Evento | Canal | Nivel de Urgencia | Cuándo |
|----|--------|-------|------------------:|--------|
| NB-MO01 | Primer aviso — pago vencido (1-3 días) | Email + In-App | ⚠️ Aviso | Día 1 de vencimiento |
| NB-MO02 | Segundo aviso — pago vencido (4-7 días) | Email + Push | 🔴 Urgente | Día 4 de vencimiento |
| NB-MO03 | Aviso crítico — posible exclusión (8+ días) | Email | 🚨 Crítico | Día 8 de vencimiento |
| NB-MO04 | Equipo excluido por falta de pago | Email + In-App | 🚨 Acción | Al excluir al equipo |
| NB-MO05 | Morosidad resuelta — pago recibido | Email + In-App | ✅ Info | Al recibir pago |

#### 4.1.3 Categoría: Aperturas y Operaciones Internas

| ID | Evento | Canal | Destinatarios | Cuándo |
|----|--------|-------|---------------|--------|
| NB-OP01 | Liga lista para publicar — revisión pendiente | In-App | ORG_ADMIN | Al terminar config |
| NB-OP02 | Torneo publicado exitosamente | In-App + Email | ORG_ADMIN, ORG_OPERADOR | Al publicar |
| NB-OP03 | Torneo alcanzó cupo máximo | In-App | ORG_ADMIN, ORG_OPERADOR | Al llenarse |
| NB-OP04 | Torneo con pocas inscripciones — 5 días para cierre | Email | ORG_ADMIN | Auto, 5 días antes cierre |
| NB-OP05 | Resultado de partido sin registrar — árbitro pendiente | In-App | ORG_OPERADOR | 2h después del partido |
| NB-OP06 | Árbitro sin confirmar asignación | In-App | ORG_OPERADOR | 24h antes del partido |
| NB-OP07 | Solicitud de árbitro pendiente de revisión | In-App | ORG_ADMIN, ORG_OPERADOR | Al recibir solicitud |

#### 4.1.4 Categoría: Membresía (desde Web Admin → Web Operación)

| ID | Evento | Canal | Destinatarios | Cuándo |
|----|--------|-------|---------------|--------|
| NB-MB01 | Tu membresía vence en 15 días | Email + In-App | ORG_ADMIN | 15 días antes |
| NB-MB02 | Tu membresía vence en 7 días | Email + In-App | ORG_ADMIN | 7 días antes |
| NB-MB03 | Tu membresía vence en 3 días | Email + In-App | ORG_ADMIN | 3 días antes |
| NB-MB04 | Membresía renovada exitosamente | Email | ORG_ADMIN | Al renovar |
| NB-MB05 | Membresía suspendida — acceso bloqueado | Email | ORG_ADMIN | Al suspender |
| NB-MB06 | Acceso restaurado | Email + In-App | ORG_ADMIN | Al reactivar |

#### 4.1.5 Categoría: Invitaciones a Nuevas Ligas

| ID | Evento | Canal | Destinatarios | Cuándo |
|----|--------|-------|---------------|--------|
| NB-LG01 | Invitación a unirse a nueva liga regional | Email | ORG_ADMIN de otras organizaciones | Manual desde Web Admin |
| NB-LG02 | Liga inter-organizacional disponible | Email + In-App | ORG_ADMIN seleccionados | Al crear liga compartida |
| NB-LG03 | Otra organización aceptó unirse a tu liga | In-App | ORG_ADMIN anfitrión | Al aceptar invitación |

---

## 5. Motor de Segmentación

### 5.1 Dimensiones de Segmentación

El sistema permite combinar hasta **5 dimensiones** para construir una audiencia precisa:

```
┌────────────────────────────────────────────────────────────────────┐
│                  DIMENSIONES DE SEGMENTACIÓN                        │
│                                                                     │
│  1. TORNEO          2. TIPO DE LIGA     3. TIPO NOTIFICACIÓN       │
│  ─────────────      ──────────────────  ─────────────────────      │
│  · Torneo X         · Varonil           · Apertura                 │
│  · Torneo Y         · Femenil           · Recordatorio             │
│  · Todos            · Mixto             · Urgente                  │
│  · Por zona         · Infantil          · Informativa              │
│  · Por categoría    · Juvenil           · Pago                     │
│                     · Veteranos         · Resultado                │
│                     · Especial +90kg                               │
│                                                                     │
│  4. ROL/JEFE        5. ZONA GEOGRÁFICA                             │
│  ─────────────      ──────────────────                             │
│  · Solo capitanes   · Nacional                                     │
│  · Solo jugadores   · Por estado                                   │
│  · Capitán + equipo · Por ciudad                                   │
│  · Árbitros         · Por zona RF-009                              │
│  · Todos            · Radio de distancia                           │
└────────────────────────────────────────────────────────────────────┘
```

### 5.2 Constructor de Segmento (UI Web Operación)

```
┌──────────────────────────────────────────────────────────────────┐
│  NUEVA NOTIFICACIÓN — Configurar Audiencia                        │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Torneo/Liga:  [Seleccionar ▼]   [Todos los torneos activos]     │
│                                                                   │
│  Tipo de liga: [☑] Varonil  [☑] Femenil  [☐] Mixto              │
│                [☐] Infantil [☐] Juvenil  [☐] Veteranos           │
│                                                                   │
│  Dirigida a:   [●] Solo Capitanes                                │
│                [○] Solo Jugadores                                │
│                [○] Capitán y todo su equipo                      │
│                [○] Árbitros                                      │
│                [○] Todos (capitanes + jugadores + árbitros)      │
│                                                                   │
│  Zona:         [Seleccionar zona ▼]   [Todas las zonas]          │
│                [Mapa interactivo para seleccionar área]           │
│                                                                   │
│  Estado:       [●] Inscritos  [○] Pre-registrados  [○] Todos    │
│                                                                   │
│  ─────────────────────────────────────────────────────────────   │
│  Audiencia estimada:  → 247 capitanes  /  1,832 jugadores        │
└──────────────────────────────────────────────────────────────────┘
```

### 5.3 Reglas de Segmentación Automática

| Escenario | Segmentación automática |
|-----------|------------------------|
| Torneo se publica | Capitanes activos en la misma zona + categoría coincide + historial de interés |
| Partido en 48h | Todos los jugadores del equipo + árbitro asignado |
| Resultado registrado | Jugadores de ambos equipos del partido |
| Pago vencido (morosidad) | Solo el capitán del equipo moroso |
| Nueva liga en zona | Capitanes con equipos en esa zona geográfica |
| Invitación a liga especial | Lista manual definida por el organizador |

### 5.4 Segmentación por Zona Geográfica

```mermaid
flowchart TD
    subgraph ZONAS["Dimensión: Zona Geográfica"]
        Z1[Nacional\nTodo el país]
        Z2[Zona Norte\nNL, Coahuila, Chih...]
        Z3[Zona Centro\nCDMX, Edomex, Pue...]
        Z4[Zona Sur\nOax, Ver, Chis...]
        Z5[Ciudad específica\nel. CDMX, Monterrey]
        Z6[Zona RF-009\nZonas definidas en sistema]
        Z7[Radio de distancia\nX km desde un punto]
    end

    Z1 --> TODOS[Todos los usuarios]
    Z2 --> REG_NORTE[Usuarios en estados norte]
    Z3 --> REG_CENTRO[Usuarios en estados centro]
    Z4 --> REG_SUR[Usuarios en estados sur]
    Z5 --> CIUDAD[Usuarios en ciudad]
    Z6 --> ZONA_SYS[Usuarios en zona del sistema]
    Z7 --> RADIO[Usuarios dentro del radio]
```

---

## 6. Motor de Programación y Horarios

### 6.1 Tipos de Programación

| Tipo | Descripción | Ejemplo de uso |
|------|-------------|----------------|
| **Inmediata** | Se envía al instante al activarse el evento | Resultado de partido registrado |
| **Programada** | Se programa para fecha y hora específica | Anuncio de torneo para el viernes 9 AM |
| **Relativa al evento** | X horas/días antes o después de un evento | Recordatorio 24h antes del partido |
| **Recurrente** | Se repite en un patrón definido | Reporte de pagos pendientes cada lunes |
| **Por ventana horaria** | Solo se envía dentro de horario permitido | Nunca entre 10 PM y 8 AM |

### 6.2 Reglas de Ventana Horaria

```
┌──────────────────────────────────────────────────────────────────┐
│               VENTANAS HORARIAS DE ENVÍO                          │
├──────────────────────────────────────────────────────────────────┤
│  Prioridad CRÍTICA  │ Cualquier hora (cambio de sede, cancelación)│
│  Prioridad ALTA     │ 7:00 AM — 9:00 PM hora local               │
│  Prioridad MEDIA    │ 8:00 AM — 8:00 PM hora local               │
│  Prioridad BAJA     │ 9:00 AM — 7:00 PM hora local               │
│  Reporte diario     │ 9:00 AM hora local fija                     │
│  Reporte semanal    │ Lunes 8:00 AM hora local fija               │
└──────────────────────────────────────────────────────────────────┘

Si una notificación programada cae fuera de ventana:
→ Se pospone automáticamente al inicio de la siguiente ventana
→ El operador puede forzar envío inmediato marcando "Urgente"
```

### 6.3 Configurador de Programación (UI Web Operación)

```
┌──────────────────────────────────────────────────────────────────┐
│  NUEVA NOTIFICACIÓN — Programar Envío                             │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Tipo de envío:                                                  │
│  [●] Inmediato                                                   │
│  [○] Programado:  Fecha [07/03/2026 ▼]  Hora [09:00 ▼]         │
│  [○] Recurrente:  Cada [──] [días/semanas ▼] a las [09:00 ▼]   │
│                                                                   │
│  Zona horaria:   [América/Mexico_City ▼]                         │
│                                                                   │
│  Recordatorios adicionales:                                      │
│  [☑] Enviar también 3 días antes     [09:00 AM ▼]               │
│  [☑] Enviar también 1 día antes      [09:00 AM ▼]               │
│  [☐] Enviar también el mismo día     [────── ▼]                 │
│                                                                   │
│  Respetar ventana horaria:  [●] Sí  [○] No (solo urgente)       │
│                                                                   │
│  Vista previa de programación:                                   │
│  → 1er envío: Vie 07/03 09:00 AM                                │
│  → Recordatorio: Mar 10/03 09:00 AM                             │
│  → Recordatorio: Jue 12/03 09:00 AM                             │
└──────────────────────────────────────────────────────────────────┘
```

### 6.4 Cola de Notificaciones Programadas

```mermaid
flowchart LR
    subgraph COLA["Cola de Notificaciones (Redis)"]
        Q1[Inmediatas\nPrioridad máxima]
        Q2[Alta Prioridad\nwithin 1h]
        Q3[Media Prioridad\nProgramadas]
        Q4[Baja Prioridad\nReportes/Digests]
    end

    subgraph WORKERS["Background Workers"]
        W1[Worker 1\nPush FCM]
        W2[Worker 2\nEmail SendGrid]
        W3[Worker 3\nIn-App Store]
    end

    Q1 --> W1 & W2 & W3
    Q2 --> W1 & W2
    Q3 --> W2 & W3
    Q4 --> W2
```

---

## 7. Catálogo Completo de Notificaciones

### 7.1 Plantillas de Push Notification

#### NA-T01 — Liga abierta

```yaml
titulo: "🏆 ¡Nueva liga disponible en tu zona!"
cuerpo: "{{liga_nombre}} — {{liga_categoria}} ya tiene inscripciones abiertas"
imagen: "{{liga_banner_url}}"
deep_link: "gestdeport://ligas/{{liga_id}}"
acciones:
  - id: "ver_liga"
    titulo: "Ver detalles"
  - id: "pre_registro"
    titulo: "Pre-registrarme"
datos:
  tipo: "liga_apertura"
  liga_id: "{{liga_id}}"
  categoria: "{{categoria}}"
  zona: "{{zona_nombre}}"
```

#### NA-T02 — Torneo abierto

```yaml
titulo: "🏈 ¡{{torneo_nombre}} ya está abierto!"
cuerpo: "Inscripciones abiertas · {{categoria}} · {{zona}} · hasta {{fecha_cierre}}"
imagen: "{{torneo_banner_url}}"
deep_link: "gestdeport://torneos/{{torneo_id}}"
acciones:
  - id: "inscribir"
    titulo: "Inscribir mi equipo"
  - id: "ver_bases"
    titulo: "Ver bases"
```

#### NA-P04 — Resultado registrado

```yaml
titulo: "📊 Resultado final: {{equipo_local}} vs {{equipo_visitante}}"
cuerpo: "{{marcador_local}} — {{marcador_visitante}} · {{torneo_nombre}}"
deep_link: "gestdeport://partidos/{{partido_id}}/resultado"
datos:
  tipo: "resultado_partido"
  partido_id: "{{partido_id}}"
  ganador_id: "{{equipo_ganador_id}}"
```

#### NB-MO02 — Segundo aviso morosidad (Web Operación)

```yaml
# Email HTML a ORG_ADMIN
asunto: "🔴 [Urgente] {{equipo_nombre}} tiene pago vencido {{dias_vencido}} días"
plantilla: "morosidad-urgente"
variables:
  equipo_nombre: "{{equipo_nombre}}"
  torneo_nombre: "{{torneo_nombre}}"
  monto_pendiente: "${{monto}} MXN"
  dias_vencido: "{{dias}}"
  fecha_limite_exclusion: "{{fecha}}"
  link_gestionar: "{{url_pago}}"
```

### 7.2 Plantilla de Email — Apertura de Torneo (Sistema A)

```
Asunto: 🏆 ¡{{torneo_nombre}} — Inscripciones abiertas!

Hola {{nombre_capitan}},

¡Un nuevo torneo está disponible para tu equipo!

════════════════════════════════════
  {{torneo_nombre}}
════════════════════════════════════

📅 Inicio:         {{fecha_inicio}}
⏰ Cierre inscrip: {{fecha_cierre_inscripcion}}
📍 Zona:           {{zona_nombre}}
🏷️  Categoría:      {{categoria}}
💰 Costo:          ${{costo_inscripcion}} MXN
👥 Cupo:           {{equipos_inscritos}}/{{cupo_maximo}} equipos

Formato: {{formato_torneo}}
Días de juego: {{dias_juego}}

────────────────────────────────────
  [PRE-REGISTRARME]    [VER BASES]
────────────────────────────────────

Este mensaje llegó porque tienes equipos activos
en la zona {{zona_nombre}} con categoría {{categoria}}.

Gestionar preferencias de notificación
```

### 7.3 Plantilla de Email — Reporte de Morosidades (Sistema B)

```
Asunto: 📋 Reporte diario — Pagos pendientes {{fecha}}

Hola {{nombre_operador}},

Resumen de pagos pendientes al día de hoy:

════════════════════════════════════════════════
  {{torneo_nombre}} — Pagos Pendientes
════════════════════════════════════════════════

⚠️  VENCIDOS (requieren atención):
┌────────────────────────┬───────────┬────────┐
│ Equipo                 │ Monto     │ Días   │
├────────────────────────┼───────────┼────────┤
│ {{equipo_1}}           │ ${{monto}}│ {{d}}  │
│ {{equipo_2}}           │ ${{monto}}│ {{d}}  │
└────────────────────────┴───────────┴────────┘

🕐  PENDIENTES (no vencidos aún):
  · {{equipo_3}} — vence {{fecha}}
  · {{equipo_4}} — vence {{fecha}}

Total pendiente: ${{total_pendiente}} MXN
Total equipos con adeudo: {{cantidad_equipos}}

────────────────────────────────────────────────
  [VER PANEL DE PAGOS]
────────────────────────────────────────────────
```

---

## 8. Gestión de Plantillas

### 8.1 Editor de Plantillas (Web Operación)

El organizador puede personalizar las plantillas de notificación desde Web Operación:

| Funcionalidad | Descripción |
|--------------|-------------|
| Editor visual | Editar contenido de push y email con preview en tiempo real |
| Variables disponibles | Listado de variables `{{variable}}` disponibles por tipo |
| Vista previa | Preview de push notification y email antes de guardar |
| Versiones | Historial de versiones de plantilla |
| Plantillas por organización | Cada org tiene sus propias plantillas (logo, colores) |

### 8.2 Variables Disponibles por Contexto

| Contexto | Variables |
|---------|-----------|
| Torneo | `{{torneo_nombre}}`, `{{torneo_id}}`, `{{fecha_inicio}}`, `{{fecha_cierre_inscripcion}}`, `{{cupo_maximo}}`, `{{equipos_inscritos}}`, `{{costo_inscripcion}}`, `{{formato_torneo}}` |
| Liga | `{{liga_nombre}}`, `{{liga_id}}`, `{{categoria}}`, `{{temporada}}`, `{{fecha_inicio_liga}}` |
| Partido | `{{partido_id}}`, `{{equipo_local}}`, `{{equipo_visitante}}`, `{{fecha_partido}}`, `{{hora_partido}}`, `{{campo_nombre}}`, `{{campo_direccion}}`, `{{arbitro_nombre}}` |
| Resultado | `{{marcador_local}}`, `{{marcador_visitante}}`, `{{equipo_ganador}}` |
| Destinatario | `{{nombre_capitan}}`, `{{nombre_jugador}}`, `{{nombre_equipo}}`, `{{nombre_operador}}` |
| Pago | `{{monto}}`, `{{fecha_vencimiento}}`, `{{dias_vencido}}`, `{{metodo_pago}}` |
| Zona | `{{zona_nombre}}`, `{{ciudad}}`, `{{estado}}` |

---

## 9. Centro de Notificaciones (UI)

### 9.1 Vista en Web Operación — Panel de Notificaciones

```
┌──────────────────────────────────────────────────────────────────────┐
│  CENTRO DE NOTIFICACIONES                          [+ Nueva Notif.]  │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  FILTROS: [Todas ▼]  [Todos los torneos ▼]  [Cualquier estado ▼]    │
│                                                                       │
│  PENDIENTES DE ENVÍO (3)                                             │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ 🕐 Apertura torneo "Copa Verano 2026"                          │  │
│  │    Audiencia: 312 capitanes · Varonil + Mixto · CDMX Sur      │  │
│  │    Programada: Vie 07/03 09:00 AM                              │  │
│  │    [Vista previa]  [Editar]  [Cancelar]                       │  │
│  ├────────────────────────────────────────────────────────────────┤  │
│  │ 🕐 Recordatorio pago — 3 equipos con morosidad                 │  │
│  │    Audiencia: 3 capitanes · Automática                        │  │
│  │    Programada: Hoy 09:00 AM                                   │  │
│  │    [Vista previa]  [Enviar ahora]  [Cancelar]                 │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                       │
│  ENVIADAS RECIENTEMENTE                                               │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ ✅ Resultado partido: Tigres 21 - Águilas 14                   │  │
│  │    Enviada: Hoy 15:32 · 48 push · 48/48 entregadas (100%)     │  │
│  ├────────────────────────────────────────────────────────────────┤  │
│  │ ✅ Invitación liga Primavera 2026                              │  │
│  │    Enviada: Ayer 09:00 · 187 emails · 76% apertura            │  │
│  └────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

### 9.2 Creador de Notificación Manual (Web Operación)

```
┌──────────────────────────────────────────────────────────────────────┐
│  NUEVA NOTIFICACIÓN                                                   │
├──────────────────────────────────────────────────────────────────────┤
│  Paso 1: Contenido                                                    │
│  ────────────────                                                     │
│  Título:   [_________________________________]  (max 60 chars)       │
│  Mensaje:  [_________________________________]  (max 120 chars)      │
│            [_________________________________]                        │
│  Imagen:   [Subir imagen]  o  [URL]                                  │
│  Acción:   [Abrir torneo ▼]  Torneo: [Seleccionar ▼]                │
│                                                                       │
│  Canal:    [☑] Push Notification                                     │
│            [☑] Email                                                 │
│            [☑] In-App                                                │
│                                                                       │
│  Paso 2: Audiencia                                                    │
│  ─────────────────                                                    │
│  [Ver sección 5.2 — Constructor de Segmento]                         │
│  Estimado: → 247 destinatarios                                       │
│                                                                       │
│  Paso 3: Programación                                                 │
│  ─────────────────────                                                │
│  [Ver sección 6.3 — Configurador de Programación]                    │
│                                                                       │
│  [Vista previa completa]      [Guardar borrador]  [Programar ▶]      │
└──────────────────────────────────────────────────────────────────────┘
```

### 9.3 Centro de Notificaciones en APK

```
┌────────────────────────────────┐
│  🔔 Notificaciones    [Marcar todo leído] │
├────────────────────────────────┤
│  HOY                           │
│  ┌──────────────────────────┐  │
│  │ 🏆 Liga Primavera 2026   │  │
│  │ Abierta para inscripción │  │
│  │ Varonil · CDMX Sur       │  │
│  │ Hace 2 horas         ›   │  │
│  ├──────────────────────────┤  │
│  │ 📊 Resultado              │  │
│  │ Tigres 21 - Águilas 14  │  │
│  │ Copa Verano · Jornada 3  │  │
│  │ Hace 3 horas         ›   │  │
│  └──────────────────────────┘  │
│  AYER                          │
│  ┌──────────────────────────┐  │
│  │ ⏰ Recordatorio partido  │  │
│  │ Mañana 10:00 AM          │  │
│  │ vs Rayos · Campo Norte   │  │
│  │ Ayer 09:00 AM        ›   │  │
│  └──────────────────────────┘  │
│  Preferencias de notificación  │
└────────────────────────────────┘
```

### 9.4 Preferencias de Notificación (APK — por usuario)

| Categoría | Push | Email | In-App |
|-----------|:----:|:-----:|:------:|
| Apertura de torneos | ✅ Editable | ✅ Editable | ✅ Siempre |
| Recordatorios de partido | ✅ Editable | ❌ No | ✅ Siempre |
| Resultados | ✅ Editable | ❌ No | ✅ Siempre |
| Invitaciones a equipo | ✅ Siempre | ✅ Siempre | ✅ Siempre |
| Cambios de sede/hora | ✅ Siempre | ✅ Siempre | ✅ Siempre |
| Novedades de ligas | ✅ Editable | ✅ Editable | ✅ Siempre |

> **Nota:** Las notificaciones marcadas como "Siempre" no se pueden desactivar (son obligatorias por impacto en la operación).

---

## 10. Reglas de Negocio

| ID | Regla |
|----|-------|
| RN-NOT-101 | Una notificación no puede enviarse fuera de su ventana horaria excepto si es prioridad CRÍTICA |
| RN-NOT-102 | Si el usuario tiene notificaciones push desactivadas en el dispositivo, el sistema envía email como respaldo (si aplica) |
| RN-NOT-103 | Las notificaciones de morosidad escalan automáticamente de aviso a urgente a crítico según los días de vencimiento |
| RN-NOT-104 | Un equipo excluido por morosidad recibe notificación en todos los canales disponibles (push + email) |
| RN-NOT-105 | Los recordatorios de partido (48h, 24h, 2h) no pueden desactivarse por el usuario |
| RN-NOT-106 | El organizador puede ver el estado de entrega de cada notificación enviada |
| RN-NOT-107 | El sistema no puede enviar más de 5 push notifications por día al mismo usuario (anti-spam) |
| RN-NOT-108 | Las notificaciones de membresía (NB-MB01 al MB06) son enviadas por Web Admin, no por Web Operación |
| RN-NOT-109 | Solo ORG_ADMIN y ORG_OPERADOR pueden enviar notificaciones manuales (ORG_CONSULTOR no) |
| RN-NOT-110 | Toda notificación enviada queda registrada con: destinatarios, estado entrega, timestamp, operador que la envió |
| RN-NOT-111 | Los reportes automáticos (diario/semanal) no cuentan contra el límite de 5 push/día |
| RN-NOT-112 | Las segmentaciones se calculan en tiempo real al configurar la audiencia (no en caché) |
| RN-NOT-113 | Si la audiencia estimada es 0, el sistema bloquea el envío y muestra advertencia |
| RN-NOT-114 | Las notificaciones programadas se pueden cancelar hasta 5 minutos antes del horario de envío |
| RN-NOT-115 | El sistema respeta la zona horaria del destinatario para notificaciones no críticas |

---

## 11. Especificaciones Técnicas

### 11.1 Modelo de Datos

```sql
-- Plantillas de notificación
CREATE TABLE notification_templates (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id      UUID REFERENCES organizations(id),
  tipo        notification_type NOT NULL,
  nombre      VARCHAR(100) NOT NULL,
  canal       notification_channel NOT NULL,
  titulo      VARCHAR(60),
  cuerpo      VARCHAR(255),
  html_body   TEXT,
  variables   JSONB,          -- variables disponibles
  activa      BOOLEAN DEFAULT true,
  created_at  TIMESTAMP DEFAULT NOW()
);

-- Cola de notificaciones programadas/pendientes
CREATE TABLE notification_queue (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID REFERENCES organizations(id),
  template_id     UUID REFERENCES notification_templates(id),
  sistema         VARCHAR(1) NOT NULL,   -- 'A' (APK) o 'B' (Operación)
  tipo            notification_type NOT NULL,
  canal           notification_channel NOT NULL,
  segmento        JSONB NOT NULL,        -- criterios de segmentación
  destinatarios   JSONB,                 -- lista resuelta de user_ids
  payload         JSONB NOT NULL,        -- variables del template
  prioridad       notification_priority DEFAULT 'ALTA',
  estado          queue_status DEFAULT 'PENDIENTE',
  programada_para TIMESTAMP,
  enviada_en      TIMESTAMP,
  creada_por      UUID REFERENCES users(id),
  created_at      TIMESTAMP DEFAULT NOW()
);

-- Log de envíos individuales
CREATE TABLE notification_log (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  queue_id        UUID REFERENCES notification_queue(id),
  user_id         UUID REFERENCES users(id),
  canal           notification_channel NOT NULL,
  estado          delivery_status NOT NULL,
  fcm_message_id  VARCHAR(255),
  error_message   TEXT,
  entregada_en    TIMESTAMP,
  abierta_en      TIMESTAMP,
  created_at      TIMESTAMP DEFAULT NOW()
);

-- Preferencias por usuario
CREATE TABLE notification_preferences (
  user_id     UUID PRIMARY KEY REFERENCES users(id),
  preferencias JSONB NOT NULL DEFAULT '{
    "torneo_apertura":   {"push": true, "email": true},
    "recordatorio":      {"push": true, "email": false},
    "resultado":         {"push": true, "email": false},
    "invitacion_equipo": {"push": true, "email": true},
    "novedades_liga":    {"push": true, "email": true}
  }',
  updated_at  TIMESTAMP DEFAULT NOW()
);

CREATE TYPE notification_type AS ENUM (
  'TORNEO_APERTURA','LIGA_APERTURA','PUEDE_INSCRIBIRSE',
  'PROXIMOS_TORNEOS','INSCRIPCION_CONFIRMADA','INSCRIPCION_RECHAZADA',
  'PARTIDO_RECORDATORIO','PARTIDO_RESULTADO','PARTIDO_CAMBIO',
  'MARCADOR_TIEMPO_REAL','INVITACION_EQUIPO','PAGO_PENDIENTE',
  'PAGO_CONFIRMADO','MOROSIDAD','MEMBRESIA_VENCIMIENTO',
  'ARBITRO_ASIGNACION','REPORTE_OPERATIVO','INVITACION_LIGA'
);

CREATE TYPE notification_channel AS ENUM ('PUSH','EMAIL','IN_APP','SMS');
CREATE TYPE notification_priority AS ENUM ('CRITICA','ALTA','MEDIA','BAJA');
CREATE TYPE queue_status AS ENUM ('PENDIENTE','PROCESANDO','ENVIADA','CANCELADA','ERROR');
CREATE TYPE delivery_status AS ENUM ('PENDIENTE','ENTREGADA','FALLIDA','ABIERTA');
```

### 11.2 Endpoints del Módulo

| Método | Endpoint | Descripción | Roles |
|--------|----------|-------------|-------|
| `GET` | `/notifications/my` | Mis notificaciones (APK) | JUGADOR, CAPITAN, ARBITRO |
| `PUT` | `/notifications/:id/read` | Marcar como leída | Autenticado |
| `GET` | `/notifications/preferences` | Ver preferencias | APK roles |
| `PUT` | `/notifications/preferences` | Actualizar preferencias | APK roles |
| `GET` | `/org/notifications` | Lista notificaciones de la org | ORG roles |
| `POST` | `/org/notifications` | Crear nueva notificación | ORG_ADMIN, ORG_OPERADOR |
| `GET` | `/org/notifications/:id` | Ver detalle + métricas | ORG roles |
| `PUT` | `/org/notifications/:id` | Editar notificación pendiente | ORG_ADMIN, ORG_OPERADOR |
| `DELETE` | `/org/notifications/:id` | Cancelar notificación pendiente | ORG_ADMIN, ORG_OPERADOR |
| `POST` | `/org/notifications/preview` | Preview sin enviar | ORG_ADMIN, ORG_OPERADOR |
| `GET` | `/org/notifications/segment-estimate` | Estimar audiencia de segmento | ORG_ADMIN, ORG_OPERADOR |
| `GET` | `/org/notifications/templates` | Listar plantillas | ORG roles |
| `POST` | `/org/notifications/templates` | Crear plantilla | ORG_ADMIN |
| `PUT` | `/org/notifications/templates/:id` | Editar plantilla | ORG_ADMIN |

### 11.3 Servicios externos

| Servicio | Uso | Límites |
|---------|-----|---------|
| Firebase Cloud Messaging | Push notifications Android/iOS | Sin límite (por cuota) |
| SendGrid | Emails transaccionales y masivos | Plan según volumen |
| Bull + Redis | Cola de trabajos y programación | En infraestructura propia |
| Cron (NestJS Schedule) | Disparadores de reportes automáticos | En infraestructura propia |

---

## 12. Trazabilidad

| Funcionalidad | Documento origen |
|--------------|-----------------|
| Pre-registro a torneos | RF-010 §6 |
| Recordatorios de partido | RF-010 §7 |
| Segmentación geográfica | RF-009 (Clasificación geográfica) |
| Tipos de liga y categorías | RF-005 (Gestión de torneos) |
| Roles de destinatarios | RF-011 (Roles y permisos) |
| Pagos e inscripciones | RF-003 (Inscripción a torneos) |
| Árbitros y asignaciones | RF-004 (Registro árbitros) |
| Módulos y plataformas | ET-007 (Módulos plataforma) |

---

| Metadata | Valor |
|----------|-------|
| **Documento** | RF-012-modulo-notificaciones-avanzado.md |
| **Versión** | v1.0.0 |
| **Fecha** | 07/03/2026 |
