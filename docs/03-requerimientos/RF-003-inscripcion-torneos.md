# RF-003: Inscripción a Torneos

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
| **ID** | RF-003 |
| **Nombre** | Inscripción de Equipos a Torneos |
| **Módulo** | Gestión de Torneos |
| **Versión** | v1.0.0-beta |
| **Fecha Creación** | Febrero 2026 |
| **Última Actualización** | 26/02/2026 |
| **Estado** | En Desarrollo |
| **Prioridad** | 🔴 Alta |
| **Complejidad** | 🔴 Alta |
| **Sprint** | Sprint 2 |
| **Caso de Uso** | [CU-003](../06-casos-uso/CU-003-inscripcion-torneo.md) |

---

## 2. 📜 Histórico de Cambios

| Versión | Fecha | Autor | Descripción | Tipo |
|---------|-------|-------|-------------|------|
| v0.1.0 | 20/02/2026 | Analista | Creación inicial | Nueva |
| v0.2.0 | 24/02/2026 | Analista | Flujo de pagos | Mejora |
| v1.0.0-beta | 26/02/2026 | Equipo | Documento completo | Mayor |

---

## 3. 📖 Introducción del Requerimiento

### 3.1 Descripción General

El sistema debe permitir que capitanes de equipos inscriban sus equipos a torneos disponibles, incluyendo:

- Validación de elegibilidad (categoría, roster)
- Proceso de pago de cuota de inscripción
- Selección de roster específico para el torneo
- Firma de responsiva digital
- Generación de comprobante

### 3.2 Beneficios Esperados

- ✅ Proceso de inscripción digital completo
- ✅ Pagos rastreables con comprobantes
- ✅ Validación automática de elegibilidad
- ✅ Roster por torneo independiente
- ✅ Documentación legal digitalizada

---

## 4. 🎯 Objetivo Principal

### 4.1 Objetivo General

> **Permitir que capitanes inscriban sus equipos a torneos disponibles, validando elegibilidad, procesando pagos y configurando el roster para la competencia.**

### 4.2 Alcance Funcional

#### ✅ Incluido

| Funcionalidad | Descripción |
|---------------|-------------|
| Búsqueda de torneos | Filtros por categoría, fecha, ubicación |
| Validación elegibilidad | Categoría y roster |
| Proceso de pago | Tarjeta, transferencia |
| Selección de roster | 5-12 jugadores por torneo |
| Responsiva digital | Firma electrónica |
| Comprobante PDF | Generación automática |

#### ❌ Excluido

| Funcionalidad | Versión |
|---------------|---------|
| Pagos en efectivo | v2.0 |
| Pagos fraccionados | v2.5 |
| Lista de espera auto | v2.0 |
| Códigos de descuento | v2.0 |

---

## 5. 📊 Diagramas del Requerimiento

### 5.1 Diagrama de Flujo Principal

```mermaid
flowchart TD
    START([🚀 INICIO]) --> A[Capitán busca torneos]
    A --> B{¿Hay torneos?}
    
    B -->|No| C[Sin torneos disponibles]
    B -->|Sí| D[Selecciona torneo]
    
    D --> E{¿Categoría\ncompatible?}
    E -->|No| F[Error categoría]
    
    E -->|Sí| G{¿Roster ≥ 5?}
    G -->|No| H[Invitar jugadores]
    
    G -->|Sí| I{¿Ya inscrito?}
    I -->|Sí| J[Error: ya inscrito]
    
    I -->|No| K[Mostrar costo]
    K --> L[Seleccionar método pago]
    L --> M{¿Pago exitoso?}
    
    M -->|No| N[Reintentar]
    N --> L
    
    M -->|Sí| O[Seleccionar roster 5-12]
    O --> P[Firmar responsiva]
    P --> Q[Generar comprobante]
    Q --> R[Inscripción confirmada]
    R --> END([🏁 FIN])

    style START fill:#4CAF50,color:#fff
    style END fill:#4CAF50,color:#fff
```

### 5.2 Diagrama de Secuencia

```mermaid
sequenceDiagram
    autonumber
    
    actor C as ⭐ Capitán
    participant W as 🌐 Frontend
    participant API as ⚙️ API
    participant PAY as 🏦 Stripe
    participant DB as 🗄️ PostgreSQL
    participant PDF as 📄 PDF Service

    C->>W: Selecciona torneo
    W->>API: GET /torneos/:id/elegibilidad
    API->>DB: Verificar categoría y roster
    DB-->>API: Elegible
    API-->>W: Puede inscribirse

    C->>W: Proceder al pago
    W->>API: POST /inscripciones/iniciar
    API->>DB: Crear inscripción PENDIENTE
    API->>PAY: Crear PaymentIntent
    PAY-->>W: clientSecret
    
    C->>PAY: Completar pago
    PAY->>API: Webhook: pago exitoso
    API->>DB: UPDATE estado = PAGADO
    
    C->>W: Seleccionar roster (8 jugadores)
    W->>API: POST /inscripciones/:id/roster
    API->>DB: INSERT roster_torneo
    
    C->>W: Firmar responsiva
    W->>API: POST /inscripciones/:id/responsiva
    API->>DB: Guardar firma
    API->>PDF: Generar comprobante
    PDF-->>API: URL PDF
    API-->>W: Inscripción completada
```

### 5.3 Diagrama de Estado

```mermaid
stateDiagram-v2
    [*] --> Explorando: Capitán busca torneos

    Explorando --> Elegible: Validación OK
    Explorando --> NoElegible: Falla validación

    Elegible --> PendientePago: Inicia inscripción
    PendientePago --> Pagado: Pago exitoso
    PendientePago --> Cancelado: Timeout 24h

    Pagado --> ConfigurandoRoster: Seleccionar jugadores
    ConfigurandoRoster --> PendienteResponsiva: Roster OK

    PendienteResponsiva --> Confirmado: Firma responsiva
    PendienteResponsiva --> Cancelado: No firma + reembolso

    Confirmado --> [*]: Inscripción completa

    style Confirmado fill:#4CAF50,color:#fff
```

---

## 6. 📝 Especificación de Datos

### 6.1 Entidad: Inscripción

| Campo | Tipo | Requerido | Descripción |
|-------|------|:---------:|-------------|
| `id` | UUID | Auto | Identificador único |
| `torneo_id` | UUID | ✅ | FK a torneos |
| `equipo_id` | UUID | ✅ | FK a equipos |
| `estado` | ENUM | Auto | Estado de inscripción |
| `monto_pagado` | DECIMAL | ✅ | Monto en MXN |
| `metodo_pago` | VARCHAR | ✅ | TARJETA, TRANSFERENCIA |
| `transaccion_id` | VARCHAR | ✅ | ID de Stripe |
| `responsiva_firmada` | BOOLEAN | Auto | ¿Firmó responsiva? |
| `firma_hash` | VARCHAR | ❌ | Hash SHA-256 de firma |
| `comprobante_url` | VARCHAR | Auto | URL del PDF |
| `created_at` | TIMESTAMP | Auto | Fecha inscripción |

### 6.2 Entidad: Roster_Torneo

| Campo | Tipo | Requerido | Descripción |
|-------|------|:---------:|-------------|
| `id` | UUID | Auto | Identificador |
| `inscripcion_id` | UUID | ✅ | FK a inscripciones |
| `jugador_id` | UUID | ✅ | FK a jugadores |
| `numero_jersey` | INT | ✅ | Número 1-99 |

### 6.3 Enumeraciones

```typescript
enum EstadoInscripcion {
  PENDIENTE_PAGO = 'PENDIENTE_PAGO',
  PAGADO = 'PAGADO',
  CONFIRMADO = 'CONFIRMADO',
  CANCELADO = 'CANCELADO',
  REEMBOLSADO = 'REEMBOLSADO'
}

enum MetodoPago {
  TARJETA = 'TARJETA',
  TRANSFERENCIA = 'TRANSFERENCIA'
}
```

---

## 7. ✅ Validaciones

### 7.1 Validaciones de Elegibilidad

| Validación | Regla | Mensaje Error |
|------------|-------|---------------|
| Categoría | equipo.categoria == torneo.categoria | "Tu equipo no aplica para esta categoría" |
| Roster mínimo | equipo.jugadores >= 5 | "Necesitas mínimo 5 jugadores" |
| No duplicado | !inscrito(torneo) | "Ya estás inscrito en este torneo" |
| Cupos | torneo.cupos > 0 | "Torneo sin cupos" |
| Fecha límite | hoy < fecha_limite | "Inscripciones cerradas" |

### 7.2 Validaciones de Roster del Torneo

| Validación | Regla | Mensaje |
|------------|-------|---------|
| Cantidad | 5 <= seleccionados <= 12 | "Selecciona entre 5 y 12 jugadores" |
| Pertenencia | jugador ∈ equipo.roster | "Jugador no pertenece al equipo" |
| Verificados | todos verificados | "Todos deben estar verificados" |
| Jersey único | únicos en selección | "Números de jersey duplicados" |

---

## 8. 🔒 Reglas de Negocio

### 8.1 Reglas de Inscripción

| ID | Regla | Descripción |
|----|-------|-------------|
| RN-003-01 | Categoría compatible | Equipo debe coincidir con categoría del torneo |
| RN-003-02 | Roster mínimo | Mínimo 5 jugadores en el equipo |
| RN-003-03 | Una inscripción | Un equipo solo puede inscribirse una vez por torneo |
| RN-003-04 | Pago obligatorio | Debe pagar antes de confirmar |
| RN-003-05 | Responsiva obligatoria | Debe firmar responsiva |

### 8.2 Reglas de Pago

| ID | Regla | Descripción |
|----|-------|-------------|
| RN-003-10 | Timeout pago | 24 horas para completar pago |
| RN-003-11 | Reembolso | 100% si cancela antes de 48h del inicio |
| RN-003-12 | Reembolso parcial | 50% entre 48h y 24h antes |
| RN-003-13 | Sin reembolso | 0% menos de 24h antes del inicio |

### 8.3 Reglas de Roster del Torneo

| ID | Regla | Descripción |
|----|-------|-------------|
| RN-003-20 | Roster torneo | 5-12 jugadores por torneo |
| RN-003-21 | Subconjunto | Roster torneo ⊆ roster equipo |
| RN-003-22 | Modificable | Modificable hasta 24h antes del inicio |

---

## 9. ⚙️ Requerimientos No Funcionales

### 9.1 Seguridad de Pagos

| ID | Requerimiento | Especificación |
|----|---------------|----------------|
| RNF-S01 | PCI DSS | Cumplimiento PCI DSS nivel 1 |
| RNF-S02 | Tokenización | No almacenar datos de tarjeta |
| RNF-S03 | HTTPS | TLS 1.3 para pagos |
| RNF-S04 | Firma digital | SHA-256 + timestamp |

### 9.2 Rendimiento

| ID | Requerimiento | Métrica | Meta |
|----|---------------|---------|------|
| RNF-P01 | Validar elegibilidad | Tiempo | < 1s |
| RNF-P02 | Proceso de pago | Tiempo | < 30s |
| RNF-P03 | Generar PDF | Tiempo | < 5s |
| RNF-P04 | Actualizar cupos | Tiempo | < 500ms |

---

## 10. 🖼️ Mockups de Interfaz

### 10.1 Lista de Torneos

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 GESTDEPORT                                 Mi Equipo: Tigres FC    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  TORNEOS DISPONIBLES                          [🔍 Buscar]               │
│                                                                          │
│  Filtros: [Varonil ▼] [CDMX ▼] [Marzo 2026 ▼]                          │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │ 🏆 COPA PRIMAVERA 2026                                            │ │
│  │ 📍 Campo Norte     📅 15 Mar - 30 Abr     💰 $1,500               │ │
│  │ 🏷️ Varonil        👥 12/16 equipos       ⏰ Cierre: 10 Mar        │ │
│  │                                                                    │ │
│  │ ✅ Tu equipo puede inscribirse                    [VER DETALLES]  │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │ 🏆 LIGA DOMINICAL                                                 │ │
│  │ 📍 Deportivo Sur   📅 01 Abr - 30 Jun     💰 $2,000               │ │
│  │ 🏷️ Mixto          👥 8/12 equipos        ⏰ Cierre: 25 Mar        │ │
│  │                                                                    │ │
│  │ ❌ Categoría incompatible                         [VER OTROS]     │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 10.2 Proceso de Pago

```
┌─────────────────────────────────────────────────────────────────────────┐
│  INSCRIPCIÓN: Copa Primavera 2026                                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Paso 1: ✓    Paso 2: PAGO    Paso 3: Roster    Paso 4: Responsiva     │
│  [═══════════════●═══════════════════════════════════════════════════]  │
│                                                                          │
│                         💳 PAGO DE INSCRIPCIÓN                          │
│                                                                          │
│  ┌─────────────────────────┐  ┌─────────────────────────────────────┐  │
│  │ ● Tarjeta de crédito   │  │ RESUMEN                             │  │
│  │ ○ Tarjeta de débito    │  │                                     │  │
│  │ ○ Transferencia SPEI   │  │ Inscripción Copa Primavera          │  │
│  └─────────────────────────┘  │ Equipo: Tigres FC                  │  │
│                               │                                     │  │
│  Número de tarjeta            │ Subtotal:    $1,500.00             │  │
│  ┌─────────────────────────┐  │ Comisión:       $45.00             │  │
│  │ 4242 4242 4242 4242     │  │ ─────────────────────              │  │
│  └─────────────────────────┘  │ TOTAL:       $1,545.00             │  │
│                               └─────────────────────────────────────┘  │
│  Vencimiento     CVV                                                    │
│  ┌───────┐       ┌────┐                                                │
│  │ 12/28 │       │ ***│       🔒 Pago seguro con Stripe               │
│  └───────┘       └────┘                                                │
│                                                                          │
│         [← VOLVER]                        [PAGAR $1,545.00 →]          │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. ✨ Criterios de Aceptación

### 11.1 Criterios Principales

```gherkin
Feature: RF-003 Inscripción a Torneos

  @inscripcion @happy-path
  Scenario: Inscripción exitosa
    Given que soy capitán de "Tigres FC" (categoría Varonil)
    And mi equipo tiene 10 jugadores
    And el torneo "Copa Primavera" es categoría Varonil
    And tiene cupos disponibles
    When accedo al torneo
    And pago $1,500 con tarjeta
    And selecciono 8 jugadores para el roster
    And firmo la responsiva
    Then mi equipo queda inscrito
    And recibo email con comprobante PDF
    And el torneo tiene un cupo menos

  @validacion @categoria
  Scenario: Rechazo por categoría incompatible
    Given que mi equipo es categoría "Femenil"
    And el torneo es categoría "Varonil"
    When intento inscribirme
    Then veo error "Tu equipo no aplica para esta categoría"
```

### 11.2 Criterios de Pago

```gherkin
  @pago @reembolso
  Scenario Outline: Política de reembolso
    Given que pagué inscripción
    And el torneo inicia en <horas> horas
    When cancelo mi inscripción
    Then recibo reembolso del <porcentaje>%

    Examples:
      | horas | porcentaje |
      | 72 | 100 |
      | 36 | 50 |
      | 12 | 0 |
```

---

## 12. 🛠️ Especificación Técnica

### 12.1 API Endpoints

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|:----:|
| GET | `/api/v1/torneos` | Listar torneos | ✅ |
| GET | `/api/v1/torneos/:id/elegibilidad` | Verificar elegibilidad | ✅ Capitán |
| POST | `/api/v1/inscripciones` | Iniciar inscripción | ✅ Capitán |
| POST | `/api/v1/inscripciones/:id/pago` | Procesar pago | ✅ |
| POST | `/api/v1/inscripciones/:id/roster` | Guardar roster | ✅ Capitán |
| POST | `/api/v1/inscripciones/:id/responsiva` | Firmar responsiva | ✅ Capitán |
| DELETE | `/api/v1/inscripciones/:id` | Cancelar (reembolso) | ✅ Capitán |

### 12.2 Modelo de Base de Datos

```sql
CREATE TABLE inscripciones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    torneo_id UUID NOT NULL REFERENCES torneos(id),
    equipo_id UUID NOT NULL REFERENCES equipos(id),
    estado VARCHAR(30) DEFAULT 'PENDIENTE_PAGO',
    monto_pagado DECIMAL(10,2),
    metodo_pago VARCHAR(20),
    transaccion_id VARCHAR(100),
    fecha_pago TIMESTAMP,
    responsiva_firmada BOOLEAN DEFAULT FALSE,
    firma_hash VARCHAR(64),
    firma_timestamp TIMESTAMP,
    comprobante_url VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(torneo_id, equipo_id)
);

CREATE TABLE roster_torneo (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    inscripcion_id UUID NOT NULL REFERENCES inscripciones(id) ON DELETE CASCADE,
    jugador_id UUID NOT NULL REFERENCES jugadores(id),
    numero_jersey INT NOT NULL CHECK (numero_jersey BETWEEN 1 AND 99),
    UNIQUE(inscripcion_id, jugador_id),
    UNIQUE(inscripcion_id, numero_jersey)
);

CREATE INDEX idx_inscripciones_torneo ON inscripciones(torneo_id);
CREATE INDEX idx_inscripciones_equipo ON inscripciones(equipo_id);
CREATE INDEX idx_inscripciones_estado ON inscripciones(estado);
```

### 12.3 Webhook de Pago

```typescript
// POST /webhooks/stripe
async function handleStripeWebhook(event: Stripe.Event) {
  if (event.type === 'payment_intent.succeeded') {
    const { inscripcion_id } = event.data.object.metadata;
    
    await db.query(`
      UPDATE inscripciones 
      SET estado = 'PAGADO',
          transaccion_id = $1,
          monto_pagado = $2,
          fecha_pago = NOW()
      WHERE id = $3
    `, [event.data.object.id, event.data.object.amount / 100, inscripcion_id]);
    
    // Notificar al frontend
    await websocket.emit(`inscripcion:${inscripcion_id}`, { event: 'PAGO_EXITOSO' });
  }
}
```

---

## 13. 🧪 Casos de Prueba

| ID | Caso | Entrada | Resultado Esperado |
|----|------|---------|-------------------|
| TC-I01 | Inscripción completa | Datos válidos | Inscrito + PDF |
| TC-I02 | Categoría incorrecta | Mixto → Varonil | Error categoría |
| TC-I03 | Roster insuficiente | 3 jugadores | Error mínimo 5 |
| TC-I04 | Pago fallido | Tarjeta inválida | Error pago |
| TC-I05 | Ya inscrito | Reinscribir | Error duplicado |
| TC-I06 | Reembolso 100% | Cancelar >48h | Reembolso completo |

---

## 14. 📎 Trazabilidad

| Elemento | Referencia | Enlace |
|----------|------------|--------|
| Caso de Uso | CU-003 | [Ver CU-003](../06-casos-uso/CU-003-inscripcion-torneo.md) |
| Reglas de Negocio | RN-003-XX | [Ver Reglas](../04-reglas-negocio/reglas-negocio.md#3-reglas-de-inscripción-rn-003-xx) |
| Diagrama ER | INSCRIPCION | [Ver DG-003](../05-diagramas/DG-003-entidad-relacion.md) |
| Diagrama Flujo | Inscripción | [Ver DG-002](../05-diagramas/DG-002-flujo-inscripcion.md) |
| RF Anterior | RF-002 | [Ver RF-002](./RF-002-registro-equipos.md) |

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | RF-003-inscripcion-torneos.md |
| **Versión** | v1.0.0-beta |
| **Última revisión** | 26/02/2026 |
