# RF-013: Módulo de Pagos

---

## Índice del Documento

- [1. Información General](#1-información-general)
- [2. Tres Tipos de Pago](#2-tres-tipos-de-pago)
- [3. Tipo 1 — Pago de Membresía SaaS](#3-tipo-1--pago-de-membresía-saas)
- [4. Tipo 2 — Pago de Inscripción a Torneo/Liga](#4-tipo-2--pago-de-inscripción-a-torneoliga)
- [5. Tipo 3 — Pago de Arbitraje por Partido](#5-tipo-3--pago-de-arbitraje-por-partido)
- [6. Métodos de Pago Soportados](#6-métodos-de-pago-soportados)
- [7. Flujo de Fondos (Money Flow)](#7-flujo-de-fondos-money-flow)
- [8. Política de Reembolsos](#8-política-de-reembolsos)
- [9. Comprobantes y Facturación](#9-comprobantes-y-facturación)
- [10. Integración con Módulo de Notificaciones](#10-integración-con-módulo-de-notificaciones)
- [11. Conciliación y Reportes](#11-conciliación-y-reportes)
- [12. Reglas de Negocio](#12-reglas-de-negocio)
- [13. Especificaciones Técnicas](#13-especificaciones-técnicas)

---

## 1. Información General

| Campo | Valor |
|-------|-------|
| **Documento** | RF-013 |
| **Nombre** | Módulo de Pagos |
| **Versión** | v1.0.0 |
| **Fecha** | 07/03/2026 |
| **Prioridad** | Alta |
| **Extiende** | RF-003 (Inscripción a torneos — flujo de pago básico) |
| **Integra con** | RF-012 (Notificaciones), RF-011 (Roles), ET-007 (Módulos) |

### 1.1 Resumen de Tipos de Pago

| Tipo | Nombre | Pagador | Receptor | Plataforma |
|------|--------|---------|----------|-----------|
| **TIPO-1** | Membresía SaaS | Organización (ORG_ADMIN) | Sistema / Web Admin | Web Operación → Web Admin |
| **TIPO-2** | Inscripción a torneo/liga | Capitán del equipo | Organización | APK → Web Operación |
| **TIPO-3** | Arbitraje por partido | Equipos participantes | Árbitro / Organización | APK → Web Operación |

### 1.2 Flujo de Dinero General

```
┌──────────────────────────────────────────────────────────────────────┐
│                       FLUJO DE FONDOS                                │
│                                                                       │
│  CAPITÁN (APK)                                                       │
│  ├─ Pago Inscripción ($XXX) ──────▶ ORGANIZACIÓN (Web Op.)          │
│  └─ Pago Arbitraje ($XX) ─────────▶ ORGANIZACIÓN (Web Op.)          │
│                                            │                         │
│                                            ├─▶ Pago a Árbitro ($XX) │
│                                            └─▶ Ingresos Org.        │
│                                                                       │
│  ORGANIZACIÓN (Web Op.)                                              │
│  └─ Membresía SaaS ($XXX/mes) ────▶ SISTEMA / WEB ADMIN             │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. Tres Tipos de Pago

```
┌───────────────────────────────────────────────────────────────────┐
│                  MÓDULO DE PAGOS                                   │
│                                                                    │
│  ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐   │
│  │   TIPO 1         │ │   TIPO 2         │ │   TIPO 3         │   │
│  │   MEMBRESÍA      │ │   INSCRIPCIÓN    │ │   ARBITRAJE      │   │
│  │   SaaS           │ │   Torneo/Liga    │ │   Por partido    │   │
│  │                  │ │                  │ │                  │   │
│  │  Org → Admin     │ │  Capitán → Org   │ │  Equipo → Árb.   │   │
│  │  Mensual         │ │  Por torneo/liga │ │  Por partido     │   │
│  │  Semestral       │ │  Tarjeta/OXXO    │ │  Split 50/50     │   │
│  │  Anual           │ │  SPEI/Transfere. │ │  o Org absorbe   │   │
│  └──────────────────┘ └──────────────────┘ └──────────────────┘   │
│                                                                    │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │              CAPA DE ABSTRACCIÓN DE PAGOS                    │  │
│  │  Stripe · Conekta · OXXO · SPEI · Transferencia manual      │  │
│  └─────────────────────────────────────────────────────────────┘  │
│                                                                    │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │        INTEGRACIÓN CON NOTIFICACIONES (RF-012)               │  │
│  │  Confirmaciones · Recordatorios · Morosidades · Reembolsos  │  │
│  └─────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────┘
```

---

## 3. Tipo 1 — Pago de Membresía SaaS

> **Quién paga:** ORG_ADMIN de cada organización cliente
> **A quién:** Sistema GestDeport (gestionado desde Web Admin)
> **Cuándo:** Al contratar plan y en cada renovación

### 3.1 Planes y Precios

| Plan | Duración | Precio MXN | Equivalente/mes | Usuarios incluidos |
|------|----------|:---------:|:---------------:|:-----------------:|
| Mensual | 30 días | $499 | $499 | 1 admin + 2 op + 2 consul |
| Semestral | 180 días | $2,499 | $416 | 1 admin + 5 op + 5 consul |
| Anual | 365 días | $4,499 | $375 | 1 admin + ilimitados |

> Precios referenciales. El SUPER_ADMIN puede configurar precios desde Web Admin.

### 3.2 Ciclo de Vida de la Membresía

```
NUEVA ORGANIZACIÓN
       │
       ▼
SUPER_ADMIN selecciona plan y registra pago inicial
       │
       ▼
MEMBRESÍA ACTIVA ──────────────────────────────────────────┐
       │                                                    │
       │ (días antes del vencimiento)                       │
       ▼                                                    │
AVISOS AUTOMÁTICOS                                         │
  · 15 días antes → NB-MB01 email                         │
  ·  7 días antes → NB-MB02 email + in-app                │
  ·  3 días antes → NB-MB03 email + in-app urgente        │
       │                                                    │
       ▼                                                    │
¿ORG_ADMIN renovó?                                         │
  SÍ ──────────────────────────────────────────────────────┘
  NO ──▶ DÍA DE VENCIMIENTO
              │
              ▼
         GRACE PERIOD (3 días)
         → Sistema en modo solo lectura
         → Emails diarios al ORG_ADMIN
              │
              ▼ (si no paga en 3 días)
         MEMBRESÍA SUSPENDIDA
         → Acceso bloqueado a Web Operación
         → NB-MB05: Email + notificación
         → APK sigue funcionando para participantes
              │
              ▼ (si paga después)
         REACTIVACIÓN
         → NB-MB06: Email de confirmación
         → Acceso restaurado al instante
```

### 3.3 Métodos de Pago — Membresía

| Método | Disponible | Procesador | Notas |
|--------|:----------:|-----------|-------|
| Tarjeta crédito/débito | ✅ | Stripe | Cobro automático en renovación |
| Transferencia bancaria (SPEI) | ✅ | Manual + verificación | SUPER_ADMIN confirma manualmente |
| OXXO | ✅ | Stripe/Conekta | Solo pago inicial, no recurrente |
| Factura a empresa | ✅ | Manual | Requiere datos fiscales (RFC, razón social) |

### 3.4 Renovación Automática

| Parámetro | Valor |
|-----------|-------|
| Días antes del vencimiento | 3 días |
| Método | Solo si tiene tarjeta guardada en Stripe |
| Reintento si falla | 1 intento adicional 24h después |
| Si segundo intento falla | Desactiva renovación automática + notifica |

### 3.5 Gestión desde Web Admin

```
┌──────────────────────────────────────────────────────────────────┐
│  WEB ADMIN › Organizaciones › Liga Coyoacán › Membresía           │
├──────────────────────────────────────────────────────────────────┤
│  Plan actual:     Semestral ($2,499 MXN)                         │
│  Estado:          ✅ ACTIVA                                       │
│  Vencimiento:     15/09/2026                                      │
│  Días restantes:  192 días                                        │
│                                                                   │
│  [Cambiar plan]  [Registrar pago manual]  [Suspender]            │
│                                                                   │
│  Historial de pagos:                                              │
│  ┌──────────────┬──────────┬────────────┬──────────────────────┐ │
│  │ Fecha        │ Plan     │ Monto      │ Estado               │ │
│  ├──────────────┼──────────┼────────────┼──────────────────────┤ │
│  │ 15/03/2026   │Semestral │ $2,499     │ ✅ Pagado (SPEI)     │ │
│  │ 15/09/2025   │Mensual   │ $499       │ ✅ Pagado (Tarjeta)  │ │
│  │ 15/08/2025   │Mensual   │ $499       │ ✅ Pagado (Tarjeta)  │ │
│  └──────────────┴──────────┴────────────┴──────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
```

---

## 4. Tipo 2 — Pago de Inscripción a Torneo/Liga

> **Quién paga:** Capitán del equipo (desde APK)
> **A quién:** Organización que gestiona el torneo/liga
> **Cuándo:** Al confirmar inscripción del equipo

### 4.1 Configuración del Pago por Torneo

El organizador define la estructura de pago al crear el torneo:

| Campo | Descripción | Obligatorio |
|-------|-------------|:-----------:|
| Monto de inscripción | Costo en MXN por equipo | ✅ |
| Fecha límite de pago | Plazo máximo para completar el pago | ✅ |
| Métodos aceptados | Qué métodos habilitar para este torneo | ✅ |
| Política de reembolso | Usar política estándar o personalizada | ✅ |
| Reserva sin pago | ¿Permite pre-inscripción antes de pagar? | ✅ |
| Días de gracia | Días para completar pago tras pre-inscribirse | ❌ |
| Descuento pronto pago | % de descuento si paga en primeros X días | ❌ |

### 4.2 Flujo de Pago — Inscripción (desde APK)

```
CAPITÁN en APK selecciona torneo
         │
         ▼
Verifica elegibilidad:
  · Categoría del equipo coincide
  · Mínimo 5 jugadores en roster
  · No está ya inscrito
         │
         ▼
Pantalla de inscripción + resumen de pago:
  ┌──────────────────────────────────┐
  │ Copa Verano 2026 — Varonil       │
  │ Inscripción: $1,200 MXN          │
  │ Arbitraje: incluido              │
  │ TOTAL: $1,200 MXN               │
  │                                  │
  │ [Tarjeta] [OXXO] [SPEI]         │
  └──────────────────────────────────┘
         │
         ├─▶ TARJETA ─────▶ Stripe Elements (APK seguro)
         │                  · Datos nunca tocan nuestro server
         │                  · Stripe genera payment_intent
         │
         ├─▶ OXXO ──────▶ Genera referencia (válida 72h)
         │                · Email + APK muestran referencia
         │                · Webhook confirma cuando se paga en OXXO
         │
         └─▶ SPEI ──────▶ Genera CLABE dinámica (válida 24h)
                          · Email + APK muestran CLABE + importe
                          · Webhook confirma transferencia recibida
         │
         ▼
PAGO CONFIRMADO
  · Estado inscripción: INSCRITO
  · Notificación APK: "¡Tu equipo está inscrito! 🎉"
  · Email confirmación al capitán
  · Notificación in-app a Web Operación: "Nuevo pago recibido"
```

### 4.3 Estados de una Inscripción con Pago

| Estado | Descripción | Acción siguiente |
|--------|-------------|-----------------|
| `PENDIENTE_PAGO` | Inscripción iniciada, pago no completado | Pagar antes de la fecha límite |
| `PAGO_EN_PROCESO` | Pago enviado, esperando confirmación (OXXO/SPEI) | Esperar webhook |
| `INSCRITO` | Pago confirmado, equipo inscrito | Completar roster |
| `PAGO_RECHAZADO` | Pago fallido o declinado | Reintentar con otro método |
| `VENCIDO` | No pagó antes de la fecha límite | Inscripción cancelada automáticamente |
| `REEMBOLSADO` | Pago devuelto | Proceso cerrado |
| `CANCELADO` | Cancelación voluntaria o por organizador | Ver política de reembolso |

### 4.4 Pantalla de Estado de Pago en Web Operación

```
┌────────────────────────────────────────────────────────────────────┐
│  Copa Verano 2026 › Pagos de Inscripción                           │
├──────────────────┬────────┬────────────┬──────────┬───────────────┤
│ Equipo           │ Método │ Monto      │ Días     │ Estado        │
├──────────────────┼────────┼────────────┼──────────┼───────────────┤
│ Tigres FC        │ Tarjeta│ $1,200     │ —        │ ✅ Pagado     │
│ Águilas          │ OXXO   │ $1,200     │ —        │ ✅ Pagado     │
│ Rayos            │ SPEI   │ $1,200     │ Vence hoy│ 🕐 Pendiente  │
│ Leones           │ Tarjeta│ $1,200     │ +3 días  │ 🔴 Vencido    │
│ Cóndores         │ —      │ $1,200     │ +6 días  │ 🚨 Morosidad  │
└──────────────────┴────────┴────────────┴──────────┴───────────────┘
│ Total recaudado: $2,400   Pendiente: $3,600   [Exportar] [Notif.] │
└────────────────────────────────────────────────────────────────────┘
```

---

## 5. Tipo 3 — Pago de Arbitraje por Partido

> **Quién paga:** Los equipos participantes (o la organización, según modelo)
> **A quién:** Árbitro designado (via organización)
> **Cuándo:** Antes de cada partido (modelo A/B) o incluido en inscripción (modelo C)

### 5.1 Modelos de Cobro de Arbitraje

El organizador elige el modelo al crear el torneo. No se puede cambiar una vez iniciado.

#### Modelo A — Incluido en inscripción (recomendado)

```
La cuota de arbitraje está INCLUIDA en el pago de inscripción.
El sistema la separa contablemente (inscripción + arbitraje).

Ejemplo:
  Inscripción total: $1,500 MXN
  ├─ Cuota torneo: $1,000 MXN (va a la organización)
  └─ Fondo arbitraje: $500 MXN (se distribuye por partido)

Al término de cada partido:
  Fondo arbitraje del torneo ──▶ árbitro de ese partido
```

#### Modelo B — Por partido, split entre equipos

```
Antes de cada partido, ambos equipos pagan su parte de la tarifa:

  Tarifa árbitro partido: $200 MXN
  Equipo local paga:     $100 MXN
  Equipo visitante paga: $100 MXN

Pago se realiza:
  · Capitán paga desde APK (máximo 2h antes del partido)
  · Si no paga → recordatorio push
  · Si no paga 30 min antes → alerta a Web Operación
```

#### Modelo C — Organización absorbe el costo

```
La organización paga directamente al árbitro.
Los equipos NO realizan ningún pago de arbitraje.
El costo está cubierto por las cuotas de membresía o inscripción.
```

### 5.2 Configuración de Arbitraje en Torneo

```
┌──────────────────────────────────────────────────────────────────┐
│  WEB OPERACIÓN › Nuevo Torneo › Configuración de Arbitraje        │
├──────────────────────────────────────────────────────────────────┤
│  Modelo de cobro:                                                 │
│  [●] Modelo A — Incluido en inscripción                          │
│      Cuota total: $_____  →  Torneo: $_____  Arbitraje: $_____   │
│                                                                   │
│  [○] Modelo B — Por partido (split equipos)                      │
│      Tarifa por partido: $_____                                   │
│      Pago por equipo: $_____ (50%)                               │
│      Ventana de pago: [___] horas antes del partido              │
│                                                                   │
│  [○] Modelo C — Organización paga (sin cobro a equipos)          │
│      Tarifa por árbitro: $_____ por partido                      │
│                                                                   │
│  Pago al árbitro:                                                 │
│  [●] Al finalizar el partido (el árbitro confirma resultado)     │
│  [○] Al finalizar la jornada (suma de partidos del día)          │
│  [○] Al finalizar el torneo (pago total acumulado)               │
│                                                                   │
│  Método de pago al árbitro:                                      │
│  [●] Transferencia SPEI (CLABE del árbitro registrada)           │
│  [○] Efectivo (el organizador lo registra manualmente)           │
└──────────────────────────────────────────────────────────────────┘
```

### 5.3 Flujo Modelo B — Pago de arbitraje por partido (APK)

```
PARTIDO PROGRAMADO (24h antes)
         │
         ▼
Sistema envía recordatorio de pago de arbitraje:
  Push: "⚽ Copa Verano · Tigres vs Águilas
         Pago de arbitraje requerido: $100 MXN
         Vence: Sáb 14/03 10:00 AM"
         │
         ▼
CAPITÁN en APK:
  Mis partidos › Pago de arbitraje › [Pagar $100]
         │
         ├─▶ TARJETA ──▶ Stripe (mismo flujo que inscripción)
         └─▶ TRANSFERENCIA ──▶ Confirmación manual por operador
         │
         ▼
PAGO CONFIRMADO (ambos equipos)
  · Partido puede iniciar
  · Notifica al árbitro: "Arbitraje pagado para tu partido"

¿ Un equipo NO paga antes del partido?
  · Alerta a Web Operación: "Equipo Rayos sin pago de arbitraje"
  · Operador decide: Permitir partido / Suspender / Marcar deuda
```

### 5.4 Distribución del Pago al Árbitro

```
┌────────────────────────────────────────────────────────────────┐
│              LIQUIDACIÓN AL ÁRBITRO                             │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Al registrar y confirmar resultado del partido:               │
│                                                                 │
│  Sistema calcula:                                               │
│    Tarifa del partido    = $200 MXN                            │
│    Comisión plataforma   = $20 MXN (10%) — configurable        │
│    PAGO AL ÁRBITRO       = $180 MXN                            │
│                                                                 │
│  Métodos de liquidación:                                        │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ SPEI automático → CLABE del árbitro (registrada en APK) │  │
│  │ Registro manual → Operador marca como pagado en efectivo │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Árbitro puede ver en APK:                                      │
│    › Historial de pagos recibidos                              │
│    › Partidos pendientes de liquidación                        │
│    › Total acumulado del torneo                                │
└────────────────────────────────────────────────────────────────┘
```

---

## 6. Métodos de Pago Soportados

| Método | TIPO-1 Membresía | TIPO-2 Inscripción | TIPO-3 Arbitraje | Procesador | Confirmación |
|--------|:----------------:|:-----------------:|:----------------:|-----------|:------------:|
| Tarjeta crédito/débito | ✅ | ✅ | ✅ | Stripe | Inmediata |
| OXXO | ✅ (inicio) | ✅ | ❌ | Stripe/Conekta | 1-24h |
| SPEI / Transferencia | ✅ | ✅ | ✅ (arbitraje) | Stripe / Manual | 1-2h |
| Efectivo | ❌ | ❌ (v2) | ✅ (con registro) | Manual (operador) | Manual |
| Cobro recurrente | ✅ (solo membresía) | ❌ | ❌ | Stripe Subscriptions | Automática |

### 6.1 Validez de Referencias de Pago

| Método | Validez | ¿Qué pasa si vence? |
|--------|---------|---------------------|
| OXXO | 72 horas | Se cancela la referencia, se puede generar nueva |
| SPEI CLABE dinámica | 24 horas | Expira, se genera nueva CLABE |
| Tarjeta (3DS) | 15 minutos para completar auth | Se cancela el intento, reintentar |
| Link de pago (email) | 48 horas | Expira, operador puede reenviar |

---

## 7. Flujo de Fondos (Money Flow)

### 7.1 Diagrama de distribución por tipo

```mermaid
flowchart TD
    subgraph EQUIPOS["Equipos (Capitán APK)"]
        CAP1["💳 Pago inscripción\n$1,200 MXN"]
        CAP2["💳 Pago arbitraje\n$100 MXN"]
    end

    subgraph ORG["Organización (Web Operación)"]
        CAJA["Caja de la organización"]
        PAGO_ARB["Pago al árbitro\n$180 MXN (tras comisión)"]
        COMISION["Comisión plataforma\n$20 MXN (10%)"]
    end

    subgraph ADMIN["Sistema / Web Admin"]
        MEMBRESIA["Membresía SaaS\n$499-4,499 MXN"]
        INGRESOS_PLAT["Ingresos plataforma\n(comisiones)"]
    end

    subgraph ARBITRO["Árbitro (APK)"]
        COBRO_ARB["Recibe $180 MXN\npost-partido"]
    end

    CAP1 -->|"Inscripción"| CAJA
    CAP2 -->|"Arbitraje Modelo B"| CAJA
    CAJA -->|"Fondo arbitraje"| PAGO_ARB
    CAJA -->|"Comisión"| COMISION
    PAGO_ARB -->|"SPEI / Efectivo"| COBRO_ARB
    COMISION --> INGRESOS_PLAT
    ORG -->|"Pago mensual/semestral/anual"| MEMBRESIA
```

### 7.2 Conciliación de cuentas

| Cuenta | Descripción | Quién la ve |
|--------|-------------|-------------|
| Cuenta de inscripciones | Ingresos por inscripciones del torneo | ORG_ADMIN, SUPER_ADMIN |
| Fondo de arbitraje | Monto acumulado para pagar árbitros | ORG_ADMIN, ORG_OPERADOR |
| Comisiones plataforma | Porcentaje que retiene el sistema | SUPER_ADMIN |
| Ingresos membresías | Cobros SaaS de todas las organizaciones | SUPER_ADMIN |
| Cuenta del árbitro | Historial de pagos recibidos | ARBITRO (APK) |

---

## 8. Política de Reembolsos

### 8.1 Reembolsos — Pago de Inscripción (TIPO-2)

| Escenario | Días antes del inicio | Reembolso |
|-----------|:---------------------:|:---------:|
| Cancelación voluntaria del capitán | > 7 días | 100% |
| Cancelación voluntaria del capitán | 3 – 7 días | 50% |
| Cancelación voluntaria del capitán | < 3 días | 0% |
| Cancelación por el organizador | Cualquier momento | 100% |
| Torneo cancelado por fuerza mayor | Cualquier momento | 100% |
| Equipo descalificado por incumplimiento | Cualquier momento | 0% |

### 8.2 Reembolsos — Pago de Arbitraje (TIPO-3)

| Escenario | Reembolso |
|-----------|:---------:|
| Partido cancelado por el organizador | 100% |
| Partido suspendido antes del inicio | 100% |
| Partido suspendido después de iniciar | 50% |
| Árbitro no se presentó | 100% (+ penalización al árbitro) |
| Equipo no se presentó al partido | 0% |

### 8.3 Reembolsos — Membresía SaaS (TIPO-1)

| Escenario | Reembolso |
|-----------|:---------:|
| Cancelación en primeros 3 días | 100% (período de prueba) |
| Cancelación después de 3 días | 0% (sin reembolso prorrateado) |
| Falla técnica del sistema (>24h caída) | Crédito en cuenta (días de downtime) |

### 8.4 Proceso de Reembolso

```
ORG_ADMIN o SUPER_ADMIN aprueba reembolso en sistema
                    │
                    ▼
         ¿Método de pago original?
                    │
     ┌──────────────┼──────────────┐
     │              │              │
  TARJETA        OXXO/SPEI    EFECTIVO
     │              │              │
  Stripe         Transferencia  Registro
  reversa        SPEI manual    manual
     │              │              │
     └──────────────┼──────────────┘
                    │
                    ▼
           Plazo de devolución:
           · Tarjeta: 5-10 días hábiles
           · SPEI: 1-2 días hábiles
           · Efectivo: Inmediato (presencial)
                    │
                    ▼
           Notificación automática al capitán:
           Email + Push: "Tu reembolso de $XXX fue procesado"
```

---

## 10. Integración con Módulo de Notificaciones

### 10.1 Notificaciones disparadas por eventos de pago

> Integración directa con RF-012. Cada evento de pago dispara la notificación correspondiente en el motor.

| Evento de pago | Tipo RF-012 | Sistema | Destinatario | Canal |
|---------------|-------------|:-------:|-------------|-------|
| Inscripción creada sin pago | NB-PA01 | B | ORG_OPERADOR + ORG_ADMIN | Email + In-App |
| Pago de inscripción confirmado | NA-I02 + NB-PA02 | A + B | Capitán (push) + Operador (in-app) | Push + Email + In-App |
| Pago rechazado/fallido | NB-PA07 | B | ORG_ADMIN + Capitán (push) | Email + Push |
| Equipo con pago vencido — día 1 | NB-MO01 | B | ORG_ADMIN | Email + In-App |
| Equipo con pago vencido — día 4 | NB-MO02 | B | ORG_ADMIN | Email + Push urgente |
| Equipo con pago vencido — día 8 | NB-MO03 | B | ORG_ADMIN | Email crítico |
| Equipo excluido por morosidad | NB-MO04 | B | ORG_ADMIN + Capitán | Email + Push |
| Morosidad resuelta | NB-MO05 | B | ORG_ADMIN | In-App |
| Reporte diario pagos pendientes | NB-PA04 | B | ORG_ADMIN | Email (9 AM) |
| Reporte semanal de ingresos | NB-PA05 | B | ORG_ADMIN | Email (Lunes 8 AM) |
| Reembolso procesado | Push custom | A | Capitán | Push + Email |
| Pago arbitraje requerido (24h antes) | NA-P custom | A | Capitán | Push |
| Árbitro sin pago (30 min antes) | NB-OP06 | B | ORG_OPERADOR | In-App urgente |
| Pago a árbitro procesado | Interno | A | Árbitro | Push |
| Membresía vence en 15d | NB-MB01 | B | ORG_ADMIN | Email |
| Membresía vence en 7d | NB-MB02 | B | ORG_ADMIN | Email + In-App |
| Membresía vence en 3d | NB-MB03 | B | ORG_ADMIN | Email + In-App urgente |
| Membresía suspendida | NB-MB05 | B | ORG_ADMIN | Email |
| Membresía renovada | NB-MB04 | B | ORG_ADMIN | Email |

### 10.2 Flujo combinado: Pago + Notificación

```mermaid
sequenceDiagram
    actor CAP as Capitán (APK)
    participant APK as App Móvil
    participant API as API REST
    participant STRIPE as Stripe
    participant NOTIF as Motor Notificaciones
    participant EMAIL as SendGrid
    actor OP as Operador (Web Op.)

    CAP->>APK: Pago inscripción $1,200
    APK->>STRIPE: payment_intent
    STRIPE-->>APK: Pago aprobado
    APK->>API: POST /payments/inscriptions/:id/confirm
    API->>API: Actualiza inscripción → INSCRITO

    par Notificación Sistema A (APK)
        API->>NOTIF: Evento PAGO_INSCRIPCION_CONFIRMADO
        NOTIF->>APK: Push: "🎉 ¡Tu equipo está inscrito!"
        NOTIF->>EMAIL: Email confirmación al capitán
    and Notificación Sistema B (Web Op.)
        API->>NOTIF: Evento NUEVO_PAGO_RECIBIDO
        NOTIF->>OP: In-App: "Tigres FC — pago inscripción recibido $1,200"
    end

    Note over API,NOTIF: 5 días después, equipo Rayos no ha pagado

    API->>NOTIF: Cron: detecta pago vencido +1 día
    NOTIF->>EMAIL: NB-MO01 → Email aviso ORG_ADMIN
    NOTIF->>OP: In-App: "⚠️ Rayos FC tiene pago vencido (1 día)"

    Note over API,NOTIF: 3 días más sin pago (día 4)

    API->>NOTIF: Cron: vencido +4 días
    NOTIF->>EMAIL: NB-MO02 → Email urgente ORG_ADMIN
    NOTIF->>APK: Push urgente al capitán de Rayos FC
```

---

## 11. Conciliación y Reportes

### 11.1 Reportes disponibles en Web Operación

| Reporte | Descripción | Acceso | Frecuencia |
|---------|-------------|--------|-----------|
| Resumen de caja por torneo | Ingresos totales, pendientes, reembolsos | ORG_ADMIN, ORG_CONSULTOR | Tiempo real |
| Detalle por equipo | Estado de pago de cada equipo inscrito | ORG_ADMIN, ORG_OPERADOR | Tiempo real |
| Reporte de arbitraje | Partidos, árbitros, pagos realizados/pendientes | ORG_ADMIN | Tiempo real |
| Reporte de morosidades | Equipos con pagos vencidos y días de atraso | ORG_ADMIN | Tiempo real |
| Reporte diario | Pagos del día + pendientes | ORG_ADMIN | Automático 9 AM |
| Reporte semanal | Ingresos de la semana + proyección | ORG_ADMIN | Automático Lunes 8 AM |
| Exportar CSV/Excel | Exportar cualquier reporte | ORG_ADMIN, ORG_CONSULTOR | Bajo demanda |

### 11.2 Reportes disponibles en Web Admin

| Reporte | Descripción | Acceso |
|---------|-------------|--------|
| Ingresos por membresías | Cobros SaaS de todas las organizaciones | SUPER_ADMIN |
| Organizaciones por estado | Activas, suspendidas, en grace period | SUPER_ADMIN |
| Comisiones acumuladas | Total de comisiones de arbitraje | SUPER_ADMIN |
| Proyección de renovaciones | Organizaciones que vencen próximas 30/60/90 días | SUPER_ADMIN |

---

## 12. Reglas de Negocio

| ID | Regla |
|----|-------|
| RN-PAY-001 | Ningún dato de tarjeta bancaria se almacena en servidores propios; se usa tokenización de Stripe |
| RN-PAY-002 | Todo pago confirmado genera un comprobante único (folio alfanumérico) |
| RN-PAY-003 | Una inscripción en estado PENDIENTE_PAGO bloquea el cupo pero no lo confirma |
| RN-PAY-004 | Si la inscripción PENDIENTE_PAGO vence sin pago, el cupo se libera automáticamente |
| RN-PAY-005 | No se puede modificar el monto de inscripción una vez el torneo está ABIERTO |
| RN-PAY-006 | El modelo de arbitraje (A/B/C) no puede cambiarse una vez iniciado el torneo |
| RN-PAY-007 | El reembolso solo puede aprobarlo ORG_ADMIN (no ORG_OPERADOR) |
| RN-PAY-008 | Los reembolsos a tarjeta se gestionan via Stripe; los de SPEI son manuales con verificación |
| RN-PAY-009 | El árbitro cobra SOLO si confirmó el resultado oficial del partido |
| RN-PAY-010 | La comisión de plataforma por arbitraje es configurable por SUPER_ADMIN (default 10%) |
| RN-PAY-011 | Si un partido en Modelo B no tiene ambos equipos pagados, el árbitro puede reportarlo en APK |
| RN-PAY-012 | La membresía suspendida no interrumpe torneos ya en curso (acceso en modo solo lectura) |
| RN-PAY-013 | El grace period de membresía es de 3 días (configurable por SUPER_ADMIN) |
| RN-PAY-014 | Todos los movimientos de dinero generan un registro de auditoría inmutable |
| RN-PAY-015 | OXXO no está disponible para pago de arbitraje (requiere confirmación inmediata) |
| RN-PAY-016 | El descuento por pronto pago es opcional y lo configura el organizador por torneo |
| RN-PAY-017 | Un equipo no puede inscribirse a otro torneo si tiene morosidad pendiente en la misma organización |

---

## 13. Especificaciones Técnicas

### 13.1 Modelo de Datos

```sql
-- Tipos de pago del sistema
CREATE TYPE payment_type AS ENUM (
  'MEMBRESIA',       -- SaaS membership (Tipo 1)
  'INSCRIPCION',     -- Tournament/league registration (Tipo 2)
  'ARBITRAJE'        -- Referee fee per match (Tipo 3)
);

CREATE TYPE payment_status AS ENUM (
  'PENDIENTE',       -- Created, not yet paid
  'EN_PROCESO',      -- Awaiting webhook confirmation (OXXO/SPEI)
  'COMPLETADO',      -- Payment received and confirmed
  'FALLIDO',         -- Payment rejected or failed
  'VENCIDO',         -- Time limit expired without payment
  'REEMBOLSADO',     -- Fully refunded
  'REEMBOLSO_PARCIAL', -- Partially refunded
  'CANCELADO'        -- Manually cancelled
);

CREATE TYPE payment_method AS ENUM (
  'TARJETA', 'OXXO', 'SPEI', 'EFECTIVO', 'RECURRENTE'
);

-- Tabla principal de pagos
CREATE TABLE payments (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tipo              payment_type NOT NULL,
  estado            payment_status DEFAULT 'PENDIENTE',
  metodo            payment_method,
  org_id            UUID REFERENCES organizations(id),

  -- Referencia al objeto pagado
  referencia_tipo   VARCHAR(30),        -- 'inscripcion' | 'membresia' | 'arbitraje'
  referencia_id     UUID NOT NULL,      -- ID del objeto relacionado

  -- Partes del pago
  pagador_user_id   UUID REFERENCES users(id),
  receptor_org_id   UUID REFERENCES organizations(id),
  receptor_user_id  UUID REFERENCES users(id),  -- árbitro

  -- Montos
  monto_total       DECIMAL(10,2) NOT NULL,
  monto_comision    DECIMAL(10,2) DEFAULT 0,
  monto_neto        DECIMAL(10,2),       -- computed: total - comision

  -- Stripe
  stripe_payment_intent_id VARCHAR(255),
  stripe_charge_id          VARCHAR(255),
  stripe_customer_id        VARCHAR(255),

  -- OXXO / SPEI
  referencia_oxxo   VARCHAR(50),
  clabe_spei        VARCHAR(20),
  fecha_vencimiento TIMESTAMP,

  -- Reembolso
  monto_reembolsado DECIMAL(10,2) DEFAULT 0,
  fecha_reembolso   TIMESTAMP,
  motivo_reembolso  TEXT,
  reembolsado_por   UUID REFERENCES users(id),

  -- Comprobante
  folio             VARCHAR(20) UNIQUE,  -- e.g. PAY-2026-00123
  comprobante_url   VARCHAR(500),

  -- Auditoría
  created_at        TIMESTAMP DEFAULT NOW(),
  updated_at        TIMESTAMP DEFAULT NOW(),
  pagado_en         TIMESTAMP,
  notas             TEXT
);

-- Configuración de arbitraje por torneo
CREATE TABLE arbitraje_config (
  torneo_id         UUID PRIMARY KEY REFERENCES tournaments(id),
  modelo            VARCHAR(1) NOT NULL, -- 'A' | 'B' | 'C'
  tarifa_partido    DECIMAL(10,2),
  porcentaje_comision DECIMAL(5,2) DEFAULT 10.00,
  ventana_pago_horas  INTEGER DEFAULT 2,
  pago_al_arbitro   VARCHAR(20) DEFAULT 'POST_PARTIDO',
  created_at        TIMESTAMP DEFAULT NOW()
);

-- Liquidaciones a árbitros
CREATE TABLE arbitraje_liquidaciones (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  partido_id      UUID REFERENCES matches(id),
  arbitro_user_id UUID REFERENCES users(id),
  pago_id         UUID REFERENCES payments(id),
  monto_bruto     DECIMAL(10,2),
  comision        DECIMAL(10,2),
  monto_neto      DECIMAL(10,2),
  estado          VARCHAR(20) DEFAULT 'PENDIENTE', -- PENDIENTE | PAGADO
  metodo          payment_method,
  pagado_en       TIMESTAMP,
  registrado_por  UUID REFERENCES users(id),
  created_at      TIMESTAMP DEFAULT NOW()
);

-- Historial de estados de un pago (auditoría)
CREATE TABLE payment_audit_log (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  payment_id  UUID REFERENCES payments(id),
  estado_ant  payment_status,
  estado_nvo  payment_status,
  actor_id    UUID REFERENCES users(id),
  fuente      VARCHAR(30),  -- 'stripe_webhook' | 'manual' | 'cron'
  notas       TEXT,
  created_at  TIMESTAMP DEFAULT NOW()
);
```

### 13.2 Webhooks de Stripe

| Evento Stripe | Acción del sistema |
|--------------|-------------------|
| `payment_intent.succeeded` | Confirma pago → actualiza inscripción/membresía → dispara notificaciones |
| `payment_intent.payment_failed` | Marca pago como FALLIDO → notifica capitán/admin |
| `charge.refunded` | Registra reembolso → notifica capitán |
| `customer.subscription.renewed` | Renueva membresía automáticamente |
| `customer.subscription.deleted` | Cancela membresía → inicia grace period |
| `payment_method.oxxo_payment.waiting` | Confirma referencia OXXO generada |
| `payment_method.oxxo_payment.succeeded` | OXXO pagado → confirma inscripción |

### 13.3 Endpoints del Módulo de Pagos

| Método | Endpoint | Descripción | Roles |
|--------|----------|-------------|-------|
| `POST` | `/payments/inscriptions` | Iniciar pago de inscripción | CAPITAN |
| `GET` | `/payments/inscriptions/:id` | Estado de pago de inscripción | CAPITAN, ORG roles |
| `POST` | `/payments/inscriptions/:id/confirm-manual` | Confirmar pago manual (SPEI) | ORG_ADMIN, ORG_OPERADOR |
| `POST` | `/payments/inscriptions/:id/refund` | Iniciar reembolso | ORG_ADMIN |
| `POST` | `/payments/arbitrage/:matchId` | Pagar arbitraje de partido | CAPITAN |
| `GET` | `/payments/arbitrage/:matchId/status` | Estado pago arbitraje partido | Autenticado |
| `POST` | `/payments/arbitrage/:matchId/liquidate` | Liquidar pago al árbitro | ORG_ADMIN, ORG_OPERADOR |
| `GET` | `/referee/payments` | Historial pagos del árbitro | ARBITRO |
| `POST` | `/memberships/pay` | Iniciar pago de membresía | ORG_ADMIN |
| `POST` | `/memberships/renew` | Renovar membresía | ORG_ADMIN |
| `GET` | `/org/payments/summary` | Resumen financiero del torneo | ORG roles |
| `GET` | `/org/payments/arrears` | Equipos con morosidad | ORG_ADMIN, ORG_OPERADOR |
| `GET` | `/org/payments/export` | Exportar reporte CSV/Excel | ORG_ADMIN, ORG_CONSULTOR |
| `POST` | `/webhooks/stripe` | Webhook de Stripe (público sin auth) | Sistema |

---

## Trazabilidad

| Funcionalidad | Documento |
|--------------|-----------|
| Flujo base de inscripción + pago | RF-003 (Inscripción a torneos) |
| Tipos de pago soportados (tarjeta/OXXO/SPEI) | TC-003 (Casos de prueba pagos) |
| Notificaciones de pago y morosidad | RF-012 (Módulo de Notificaciones) |
| Roles que gestionan pagos | RF-011 (Roles y permisos) |
| Módulos que usan pagos | ET-007 (Módulos plataforma) |
| Árbitros y su registro bancario | RF-004 (Registro árbitros) |

---

| Metadata | Valor |
|----------|-------|
| **Documento** | RF-013-modulo-pagos.md |
| **Versión** | v1.0.0 |
| **Fecha** | 07/03/2026 |
