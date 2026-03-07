# RF-001: Registro de Jugadores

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

| Versión      | Etiqueta       | Descripción              |
| ------------ | -------------- | ------------------------ |
| v1.0.0-alpha | Interno        | Funcionalidad incompleta |
| v1.0.0-beta  | QA/UAT         | Candidata para pruebas   |
| v1.0.0-rc    | Pre-producción | Release Candidate        |
| v1.0.0-MVP   | Producción     | Versión mínima funcional |

---

## 1. 📋 Información General

| Campo                    | Valor                                                |
| ------------------------ | ---------------------------------------------------- |
| **ID**                   | RF-001                                               |
| **Nombre**               | Registro de Jugadores                                |
| **Módulo**               | Gestión de Jugadores                                 |
| **Versión**              | v1.0.0-beta                                          |
| **Fecha Creación**       | Febrero 2026                                         |
| **Última Actualización** | 26/02/2026                                           |
| **Estado**               | En Desarrollo                                        |
| **Prioridad**            | 🔴 Alta                                               |
| **Complejidad**          | 🟡 Media                                              |
| **Sprint**               | Sprint 1                                             |
| **Autor**                | Equipo de Análisis                                   |
| **Caso de Uso**          | [CU-001](../06-casos-uso/CU-001-registro-jugador.md) |

### Estado del Requerimiento

```
[████████████░░░░░░░░] 60% - En Desarrollo
```

---

## 2. 📜 Histórico de Cambios

| Versión     | Fecha      | Autor    | Descripción            | Tipo   |
| ----------- | ---------- | -------- | ---------------------- | ------ |
| v0.1.0      | 18/02/2026 | Analista | Creación inicial       | Nueva  |
| v0.2.0      | 22/02/2026 | Analista | Validaciones agregadas | Mejora |
| v0.3.0      | 24/02/2026 | Analista | Seguridad mejorada     | Mejora |
| v1.0.0-beta | 26/02/2026 | Equipo   | Documento completo     | Mayor  |

---

## 3. 📖 Introducción del Requerimiento

### 3.1 Descripción General

El sistema debe permitir que cualquier persona se registre como jugador en la plataforma GestDeport, creando una cuenta personal que le permita:

- Crear o unirse a equipos de Tocho Bandera
- Inscribirse a torneos a través de su equipo
- Mantener un perfil con estadísticas e historial
- Recibir notificaciones sobre partidos y eventos

### 3.2 Contexto del Negocio

```mermaid
flowchart LR
    subgraph ANTES["❌ SIN SISTEMA"]
        A1[Registro manual]
        A2[Listas en papel]
        A3[Sin verificación]
        A4[Datos duplicados]
    end

    subgraph DESPUES["✅ CON GESTDEPORT"]
        B1[Registro digital]
        B2[Base de datos]
        B3[Email verificado]
        B4[Datos únicos]
    end

    ANTES -->|"Transformación"| DESPUES
```

### 3.3 Problema que Resuelve

| #   | Problema                | Impacto                    | Solución                  |
| --- | ----------------------- | -------------------------- | ------------------------- |
| 1   | Registro informal       | Jugadores no identificados | Cuenta verificada         |
| 2   | Datos inconsistentes    | Errores en comunicación    | Validación de datos       |
| 3   | Sin historial           | Pérdida de información     | Base de datos persistente |
| 4   | Identidad no verificada | Suplantación posible       | Verificación por email    |

### 3.4 Beneficios Esperados

- ✅ Base de datos confiable de jugadores
- ✅ Identidad verificada por email
- ✅ Datos estandarizados y validados
- ✅ Historial persistente de participación
- ✅ Comunicación directa con jugadores

---

## 4. 🎯 Objetivo Principal

### 4.1 Objetivo General

> **Permitir el registro de nuevos jugadores en el sistema mediante un formulario digital con validación de datos y verificación de identidad por correo electrónico.**

### 4.2 Objetivos Específicos

| #   | Objetivo                  | Métrica             | Meta  |
| --- | ------------------------- | ------------------- | ----- |
| O1  | Capturar datos personales | Campos completos    | 100%  |
| O2  | Validar formato de datos  | Errores de formato  | < 5%  |
| O3  | Verificar email           | Emails verificados  | > 95% |
| O4  | Crear cuenta segura       | Contraseñas seguras | 100%  |
| O5  | Enviar bienvenida         | Emails entregados   | > 99% |

### 4.3 Alcance Funcional

#### ✅ Incluido (In Scope)

| Funcionalidad             | Descripción                   |
| ------------------------- | ----------------------------- |
| Formulario de registro    | Captura de datos personales   |
| Validación en tiempo real | Feedback inmediato al usuario |
| Verificación de email     | Envío de token por correo     |
| Creación de cuenta        | Almacenamiento seguro         |
| Email de bienvenida       | Confirmación de registro      |

#### ❌ Excluido (Out of Scope)

| Funcionalidad                 | Versión Planeada |
| ----------------------------- | ---------------- |
| Registro con redes sociales   | v2.0             |
| Verificación por SMS          | v2.0             |
| Importación masiva            | v2.5             |
| Registro de menores con tutor | v2.0             |

---

## 5. 📊 Diagramas del Requerimiento

### 5.1 Diagrama de Flujo

```mermaid
flowchart TD
    START([🚀 INICIO]) --> A[Usuario accede al registro]
    A --> B[Sistema muestra formulario]
    B --> C[Usuario ingresa datos]
    C --> D{¿Datos válidos?}
    
    D -->|No| E[Mostrar errores]
    E --> C
    
    D -->|Sí| F{¿Email único?}
    
    F -->|No| G[Error: email ya registrado]
    G --> H[Sugerir recuperar contraseña]
    H --> C
    
    F -->|Sí| I[Crear cuenta pendiente]
    I --> J[Hashear contraseña]
    J --> K[Generar token verificación]
    K --> L[Enviar email verificación]
    L --> M[Mostrar: revisa tu correo]
    M --> N{¿Usuario verifica?}
    
    N -->|No, expira| O[Eliminar cuenta pendiente]
    O --> P([FIN - No verificado])
    
    N -->|Sí, click link| Q[Validar token]
    Q --> R{¿Token válido?}
    
    R -->|No| S[Error: token inválido]
    S --> T[Ofrecer reenviar]
    T --> L
    
    R -->|Sí| U[Activar cuenta]
    U --> V[Enviar email bienvenida]
    V --> W[Redirigir a login]
    W --> X([🏁 FIN EXITOSO])

    style START fill:#4CAF50,color:#fff
    style X fill:#4CAF50,color:#fff
```

### 5.2 Diagrama de Secuencia

```mermaid
sequenceDiagram
    autonumber
    
    actor U as 👤 Usuario
    participant W as 🌐 Frontend
    participant API as ⚙️ API REST
    participant V as 🔍 Validador
    participant DB as 🗄️ PostgreSQL
    participant CRYPTO as 🔐 Crypto
    participant EMAIL as 📧 SMTP

    rect rgb(240, 248, 255)
        Note over U,W: Fase 1: Captura de Datos
        U->>W: Accede a /registro
        W-->>U: Muestra formulario
        U->>W: Ingresa nombre
        W->>V: Validar nombre
        V-->>W: ✓ Válido
        U->>W: Ingresa email
        W->>API: GET /validar-email?email=x
        API->>DB: SELECT WHERE email = ?
        DB-->>API: No existe
        API-->>W: ✓ Disponible
        U->>W: Ingresa contraseña
        W->>V: Validar fortaleza
        V-->>W: ✓ Fuerte
    end

    rect rgb(255, 248, 240)
        Note over W,CRYPTO: Fase 2: Procesamiento
        U->>W: Click "Registrarme"
        W->>API: POST /auth/registro
        API->>V: Validar todos los campos
        V-->>API: ✓ Válidos
        API->>CRYPTO: bcrypt(password, 12)
        CRYPTO-->>API: hash
        API->>CRYPTO: generateToken(32)
        CRYPTO-->>API: token
        API->>DB: INSERT jugador (estado=PENDIENTE)
        DB-->>API: jugador_id
    end

    rect rgb(240, 255, 240)
        Note over API,EMAIL: Fase 3: Verificación
        API->>EMAIL: Enviar email verificación
        EMAIL-->>U: Email con link
        API-->>W: 201 Created
        W-->>U: "Revisa tu correo"
        
        Note over U: Usuario revisa email
        U->>W: Click link verificación
        W->>API: GET /auth/verificar/:token
        API->>DB: SELECT WHERE token = ?
        DB-->>API: Jugador encontrado
        API->>DB: UPDATE estado = ACTIVO
        API->>EMAIL: Enviar bienvenida
        API-->>W: Verificado
        W-->>U: Redirige a login
    end
```

### 5.3 Diagrama de Estado del Jugador

```mermaid
stateDiagram-v2
    [*] --> Formulario: Usuario accede

    state Formulario {
        [*] --> Vacío
        Vacío --> Llenando: Ingresa datos
        Llenando --> Validando: Blur/Submit
        Validando --> Errores: Falla validación
        Validando --> Listo: Pasa validación
        Errores --> Llenando: Corrige
    }

    Listo --> Registrado: Submit exitoso

    state Registrado {
        [*] --> PendienteVerificacion
        PendienteVerificacion --> Verificado: Click email
        PendienteVerificacion --> Expirado: 24h sin verificar
    }

    Expirado --> [*]: Cuenta eliminada
    Verificado --> Activo

    state Activo {
        [*] --> SinEquipo
        SinEquipo --> ConEquipo: Crea/une equipo
        ConEquipo --> Capitán: Crea equipo
        ConEquipo --> Jugador: Se une
    }

    Activo --> Suspendido: Sanción
    Activo --> Inactivo: 6 meses sin actividad
    Suspendido --> Activo: Cumple sanción
    Inactivo --> Activo: Reactiva

    style Activo fill:#4CAF50,color:#fff
```

### 5.4 Diagrama de Arquitectura

```mermaid
flowchart TB
    subgraph CLIENTE["📱 CLIENTE"]
        C1[Formulario Registro]
        C2[Validación Local]
    end

    subgraph CDN["🌐 CDN"]
        CDN1[Assets Estáticos]
    end

    subgraph GATEWAY["🔐 API GATEWAY"]
        G1[Rate Limiter]
        G2[CORS]
        G3[Logging]
    end

    subgraph API["⚙️ SERVICIOS"]
        A1[Auth Service]
        A2[User Service]
        A3[Validation Service]
    end

    subgraph SECURITY["🔒 SEGURIDAD"]
        S1[BCrypt]
        S2[JWT]
        S3[Token Generator]
    end

    subgraph DATA["📦 DATOS"]
        DB[(PostgreSQL)]
        CACHE[(Redis)]
    end

    subgraph EXTERNAL["📧 EXTERNOS"]
        SMTP[SendGrid SMTP]
    end

    C1 --> CDN1
    C1 --> G1 --> G2 --> G3
    G3 --> A1 & A2 & A3
    A1 --> S1 & S2 & S3
    A2 --> DB
    A1 --> SMTP
    A3 --> CACHE

    style A1 fill:#4CAF50,color:#fff
```

---

## 6. 📝 Especificación de Datos

### 6.1 Campos del Formulario

| Campo              | Tipo     | Requerido |  Min  |  Max  | Descripción                |
| ------------------ | -------- | :-------: | :---: | :---: | -------------------------- |
| `nombre`           | string   |     ✅     |   2   |  50   | Nombre(s) del jugador      |
| `apellido_paterno` | string   |     ✅     |   2   |  50   | Primer apellido            |
| `apellido_materno` | string   |     ❌     |   2   |  50   | Segundo apellido           |
| `email`            | email    |     ✅     |   5   |  100  | Correo electrónico único   |
| `password`         | password |     ✅     |   8   |  128  | Contraseña segura          |
| `password_confirm` | password |     ✅     |   8   |  128  | Confirmación de contraseña |
| `fecha_nacimiento` | date     |     ✅     |   -   |   -   | Fecha de nacimiento        |
| `genero`           | enum     |     ✅     |   -   |   -   | MASCULINO, FEMENINO, OTRO  |
| `telefono`         | string   |     ❌     |  10   |  15   | Teléfono de contacto       |
| `acepta_terminos`  | boolean  |     ✅     |   -   |   -   | Aceptación de términos     |

### 6.2 Campos Calculados/Generados

| Campo                | Tipo      | Generación | Descripción            |
| -------------------- | --------- | ---------- | ---------------------- |
| `id`                 | UUID      | Auto       | Identificador único    |
| `password_hash`      | string    | BCrypt     | Hash de contraseña     |
| `token_verificacion` | string    | Random     | Token de 32 bytes      |
| `token_expiracion`   | datetime  | +24h       | Fecha límite del token |
| `estado`             | enum      | Default    | PENDIENTE_VERIFICACION |
| `created_at`         | timestamp | Auto       | Fecha de creación      |
| `verified_at`        | timestamp | Evento     | Fecha de verificación  |

### 6.3 Enumeraciones

```typescript
enum EstadoJugador {
  PENDIENTE_VERIFICACION = 'PENDIENTE_VERIFICACION',
  ACTIVO = 'ACTIVO',
  SUSPENDIDO = 'SUSPENDIDO',
  INACTIVO = 'INACTIVO',
  ELIMINADO = 'ELIMINADO'
}

enum Genero {
  MASCULINO = 'MASCULINO',
  FEMENINO = 'FEMENINO',
  OTRO = 'OTRO'
}
```

---

## 7. ✅ Validaciones

### 7.1 Validaciones de Campo

| Campo              | Validación | Regex/Regla                      | Mensaje Error                  |
| ------------------ | ---------- | -------------------------------- | ------------------------------ |
| `nombre`           | Formato    | `^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]{2,50}$` | "Solo letras y espacios"       |
| `nombre`           | Longitud   | 2-50 caracteres                  | "Entre 2 y 50 caracteres"      |
| `email`            | Formato    | RFC 5322                         | "Email inválido"               |
| `email`            | Único      | DB query                         | "Email ya registrado"          |
| `email`            | Dominio    | MX lookup                        | "Dominio no válido"            |
| `password`         | Longitud   | ≥ 8 caracteres                   | "Mínimo 8 caracteres"          |
| `password`         | Mayúscula  | `[A-Z]`                          | "Incluye una mayúscula"        |
| `password`         | Minúscula  | `[a-z]`                          | "Incluye una minúscula"        |
| `password`         | Número     | `[0-9]`                          | "Incluye un número"            |
| `password`         | Especial   | `[!@#$%^&*]`                     | "Incluye un símbolo"           |
| `password_confirm` | Coincide   | == password                      | "Las contraseñas no coinciden" |
| `fecha_nacimiento` | Rango      | 8-80 años                        | "Edad no válida"               |
| `telefono`         | Formato    | `^\d{10,15}$`                    | "Teléfono inválido"            |
| `acepta_terminos`  | Requerido  | == true                          | "Debes aceptar los términos"   |

### 7.2 Diagrama de Validación

```mermaid
flowchart TD
    subgraph CLIENTE["🖥️ Validación Cliente"]
        C1{¿Formato OK?}
        C2{¿Longitud OK?}
        C3{¿Passwords iguales?}
    end

    subgraph SERVIDOR["⚙️ Validación Servidor"]
        S1{¿Email único?}
        S2{¿Dominio existe?}
        S3{¿Edad válida?}
        S4{¿No es bot?}
    end

    INPUT[Datos entrada] --> C1
    C1 -->|No| E1[Error formato]
    C1 -->|Sí| C2
    C2 -->|No| E2[Error longitud]
    C2 -->|Sí| C3
    C3 -->|No| E3[Passwords diferentes]
    C3 -->|Sí| ENVIAR[Enviar al servidor]
    
    ENVIAR --> S1
    S1 -->|No| E4[Email duplicado]
    S1 -->|Sí| S2
    S2 -->|No| E5[Dominio inválido]
    S2 -->|Sí| S3
    S3 -->|No| E6[Edad inválida]
    S3 -->|Sí| S4
    S4 -->|No| E7[Bloqueado bot]
    S4 -->|Sí| OK[✅ Crear cuenta]

    style OK fill:#4CAF50,color:#fff
```

### 7.3 Validaciones de Seguridad

| ID    | Validación        | Implementación    | Propósito           |
| ----- | ----------------- | ----------------- | ------------------- |
| VS-01 | Sanitización      | escape HTML/SQL   | Prevenir XSS/SQLi   |
| VS-02 | Rate limiting     | 5 intentos/IP/min | Anti-fuerza bruta   |
| VS-03 | CAPTCHA           | reCAPTCHA v3      | Anti-bot            |
| VS-04 | Password strength | zxcvbn score ≥ 3  | Contraseñas seguras |
| VS-05 | Email disposable  | Lista negra       | Emails reales       |

---

## 8. 🔒 Reglas de Negocio

### 8.1 Reglas Aplicables

| ID        | Regla               | Descripción                                  | Tipo        |
| --------- | ------------------- | -------------------------------------------- | ----------- |
| RN-001-01 | Email único         | Un email solo puede estar registrado una vez | Restricción |
| RN-001-02 | Edad mínima         | Jugadores deben tener mínimo 8 años          | Restricción |
| RN-001-03 | Edad máxima         | Jugadores deben tener máximo 80 años         | Restricción |
| RN-001-04 | Verificación 24h    | Token de verificación expira en 24 horas     | Temporal    |
| RN-001-05 | Password seguro     | Mínimo 8 caracteres con complejidad          | Seguridad   |
| RN-001-06 | Términos requeridos | Debe aceptar términos para registrarse       | Legal       |
| RN-001-07 | Email obligatorio   | Campo email es requerido y debe ser válido   | Restricción |
| RN-001-08 | Nombre completo     | Al menos nombre y apellido paterno           | Restricción |

### 8.2 Matriz de Reglas vs Campos

| Campo            | RN-001-01 | RN-001-02 | RN-001-05 | RN-001-06 | RN-001-08 |
| ---------------- | :-------: | :-------: | :-------: | :-------: | :-------: |
| email            |     ✅     |     -     |     -     |     -     |     -     |
| fecha_nacimiento |     -     |     ✅     |     -     |     -     |     -     |
| password         |     -     |     -     |     ✅     |     -     |     -     |
| acepta_terminos  |     -     |     -     |     -     |     ✅     |     -     |
| nombre           |     -     |     -     |     -     |     -     |     ✅     |
| apellido_paterno |     -     |     -     |     -     |     -     |     ✅     |

---

## 9. ⚙️ Requerimientos No Funcionales

### 9.1 Seguridad

| ID      | Requerimiento   | Especificación            | Prioridad |
| ------- | --------------- | ------------------------- | --------- |
| RNF-S01 | Hashing         | BCrypt con cost factor 12 | Alta      |
| RNF-S02 | Token aleatorio | crypto.randomBytes(32)    | Alta      |
| RNF-S03 | HTTPS           | TLS 1.3 obligatorio       | Alta      |
| RNF-S04 | Rate limiting   | 5 req/min por IP          | Alta      |
| RNF-S05 | Sanitización    | Escapar HTML y SQL        | Alta      |
| RNF-S06 | Headers seguros | CSP, X-Frame-Options      | Media     |

### 9.2 Rendimiento

| ID      | Requerimiento      | Métrica | Meta    |
| ------- | ------------------ | ------- | ------- |
| RNF-P01 | Carga formulario   | Tiempo  | < 2s    |
| RNF-P02 | Validación email   | Tiempo  | < 500ms |
| RNF-P03 | Submit formulario  | Tiempo  | < 3s    |
| RNF-P04 | Envío email        | Tiempo  | < 10s   |
| RNF-P05 | Verificación token | Tiempo  | < 1s    |

### 9.3 Usabilidad

| ID      | Requerimiento       | Especificación                           |
| ------- | ------------------- | ---------------------------------------- |
| RNF-U01 | Feedback visual     | Indicadores de validación en tiempo real |
| RNF-U02 | Mensajes claros     | Errores en español, específicos          |
| RNF-U03 | Responsive          | Funciona en móvil, tablet, desktop       |
| RNF-U04 | Accesibilidad       | WCAG 2.1 nivel AA                        |
| RNF-U05 | Indicador fortaleza | Barra visual de password                 |

### 9.4 Disponibilidad

| ID      | Requerimiento | Meta         |
| ------- | ------------- | ------------ |
| RNF-D01 | Uptime        | 99.9%        |
| RNF-D02 | Recuperación  | < 1 hora     |
| RNF-D03 | Backups       | Cada 6 horas |

---

## 10. 🖼️ Mockups de Interfaz

### 10.1 Formulario de Registro

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 GESTDEPORT                                          [Iniciar sesión]│
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│                         CREAR CUENTA                                    │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ 📧 Correo electrónico *                                         │   │
│  │ ┌─────────────────────────────────────────────────────────────┐ │   │
│  │ │ ejemplo@correo.com                                     ✓    │ │   │
│  │ └─────────────────────────────────────────────────────────────┘ │   │
│  │ ✓ Email disponible                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌──────────────────────────┐  ┌──────────────────────────┐            │
│  │ 👤 Nombre(s) *           │  │ 👤 Apellido paterno *    │            │
│  │ ┌──────────────────────┐ │  │ ┌──────────────────────┐ │            │
│  │ │ Juan Carlos          │ │  │ │ Pérez                │ │            │
│  │ └──────────────────────┘ │  │ └──────────────────────┘ │            │
│  └──────────────────────────┘  └──────────────────────────┘            │
│                                                                          │
│  ┌──────────────────────────┐  ┌──────────────────────────┐            │
│  │ 👤 Apellido materno      │  │ 📅 Fecha nacimiento *    │            │
│  │ ┌──────────────────────┐ │  │ ┌──────────────────────┐ │            │
│  │ │ López                │ │  │ │ 15/03/1990           │ │            │
│  │ └──────────────────────┘ │  │ └──────────────────────┘ │            │
│  └──────────────────────────┘  └──────────────────────────┘            │
│                                                                          │
│  ┌──────────────────────────┐  ┌──────────────────────────┐            │
│  │ 🚻 Género *              │  │ 📱 Teléfono (opcional)   │            │
│  │ ┌──────────────────────┐ │  │ ┌──────────────────────┐ │            │
│  │ │ ○ Masculino          │ │  │ │ 55 1234 5678         │ │            │
│  │ │ ○ Femenino           │ │  │ └──────────────────────┘ │            │
│  │ │ ○ Otro               │ │  └──────────────────────────┘            │
│  │ └──────────────────────┘ │                                          │
│  └──────────────────────────┘                                          │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ 🔒 Contraseña *                                                 │   │
│  │ ┌─────────────────────────────────────────────────────────────┐ │   │
│  │ │ ••••••••••••                                            👁  │ │   │
│  │ └─────────────────────────────────────────────────────────────┘ │   │
│  │ Fortaleza: [████████████░░░░░░░░] Fuerte                       │   │
│  │ ✓ 8+ caracteres  ✓ Mayúscula  ✓ Número  ✓ Símbolo             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ 🔒 Confirmar contraseña *                                       │   │
│  │ ┌─────────────────────────────────────────────────────────────┐ │   │
│  │ │ ••••••••••••                                            👁  │ │   │
│  │ └─────────────────────────────────────────────────────────────┘ │   │
│  │ ✓ Las contraseñas coinciden                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ☑ Acepto los [Términos y Condiciones] y la [Política de Privacidad]   │
│                                                                          │
│                   [      CREAR MI CUENTA      ]                         │
│                                                                          │
│  ────────────────────────────────────────────────────────────────────   │
│                                                                          │
│  ¿Ya tienes cuenta? [Iniciar sesión]                                   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 10.2 Pantalla de Verificación Pendiente

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 GESTDEPORT                                                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│                                                                          │
│                           📧                                            │
│                                                                          │
│                    ¡VERIFICA TU CORREO!                                │
│                                                                          │
│        Hemos enviado un correo de verificación a:                       │
│                                                                          │
│                 📬 juan.perez@ejemplo.com                               │
│                                                                          │
│        Haz clic en el enlace del correo para activar                   │
│        tu cuenta y comenzar a usar GestDeport.                         │
│                                                                          │
│        ┌─────────────────────────────────────────────────┐             │
│        │ ⏰ El enlace expira en 23:45:32                 │             │
│        └─────────────────────────────────────────────────┘             │
│                                                                          │
│        ¿No recibiste el correo?                                        │
│                                                                          │
│              [Reenviar correo de verificación]                          │
│                                                                          │
│        ───────────────────────────────────────────────                  │
│                                                                          │
│        💡 Revisa tu carpeta de spam si no lo encuentras                │
│                                                                          │
│                      [← Volver al inicio]                               │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 10.3 Email de Verificación

```
┌─────────────────────────────────────────────────────────────────────────┐
│  De: GestDeport <no-reply@gestdeport.com>                              │
│  Para: juan.perez@ejemplo.com                                          │
│  Asunto: Verifica tu cuenta de GestDeport                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│                         🏈 GESTDEPORT                                   │
│                                                                          │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                          │
│  Hola Juan Carlos,                                                      │
│                                                                          │
│  ¡Gracias por registrarte en GestDeport!                               │
│                                                                          │
│  Para completar tu registro y activar tu cuenta, haz clic              │
│  en el siguiente botón:                                                 │
│                                                                          │
│            ┌───────────────────────────────────┐                        │
│            │     VERIFICAR MI CUENTA           │                        │
│            └───────────────────────────────────┘                        │
│                                                                          │
│  O copia y pega este enlace en tu navegador:                           │
│  https://gestdeport.com/verificar/abc123xyz789token...                 │
│                                                                          │
│  ⚠️ Este enlace expira en 24 horas.                                    │
│                                                                          │
│  Si no solicitaste esta cuenta, ignora este correo.                    │
│                                                                          │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                          │
│  © 2026 GestDeport - Sistema de Gestión de Torneos                     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. ✨ Criterios de Aceptación

### 11.1 Criterios Funcionales

```gherkin
Feature: RF-001 Registro de Jugadores

  @registro @happy-path
  Scenario: Registro exitoso de nuevo jugador
    Given que estoy en la página de registro
    And no tengo una cuenta existente
    When ingreso email "juan@ejemplo.com"
    And ingreso nombre "Juan" y apellido "Pérez"
    And ingreso fecha de nacimiento "15/03/1990"
    And selecciono género "Masculino"
    And ingreso contraseña "MiPassword123!"
    And confirmo la contraseña "MiPassword123!"
    And acepto los términos y condiciones
    And hago clic en "Crear mi cuenta"
    Then veo mensaje "Revisa tu correo para verificar tu cuenta"
    And recibo un email de verificación en "juan@ejemplo.com"
```

```gherkin
  @verificacion
  Scenario: Verificación exitosa de email
    Given que me registré con email "juan@ejemplo.com"
    And recibí email de verificación
    When hago clic en el enlace de verificación
    And el token es válido y no ha expirado
    Then mi cuenta cambia a estado "ACTIVO"
    And recibo email de bienvenida
    And soy redirigido a la página de login
```

### 11.2 Criterios de Validación

```gherkin
  @validacion @email
  Scenario: Rechazo por email duplicado
    Given que existe usuario con email "existente@ejemplo.com"
    When intento registrarme con email "existente@ejemplo.com"
    Then veo error "Este email ya está registrado"
    And veo opción "¿Olvidaste tu contraseña?"
    And no se crea nueva cuenta

  @validacion @password
  Scenario Outline: Validación de fortaleza de contraseña
    When ingreso contraseña "<password>"
    Then veo mensaje "<mensaje>"
    And el indicador de fortaleza muestra "<nivel>"

    Examples:
      | password | mensaje | nivel |
      | abc | Mínimo 8 caracteres | Débil |
      | abcd1234 | Incluye una mayúscula | Débil |
      | Abcd1234 | Incluye un símbolo | Media |
      | Abcd1234! | Contraseña segura | Fuerte |
```

### 11.3 Criterios de Seguridad

```gherkin
  @seguridad @rate-limit
  Scenario: Bloqueo por intentos excesivos
    Given que se han realizado 5 intentos de registro desde mi IP
    When intento un 6to registro en menos de 1 minuto
    Then veo mensaje "Demasiados intentos. Espera 1 minuto."
    And el formulario se deshabilita temporalmente

  @seguridad @token
  Scenario: Token de verificación expirado
    Given que me registré hace más de 24 horas
    And no he verificado mi cuenta
    When hago clic en el enlace de verificación
    Then veo mensaje "El enlace ha expirado"
    And veo opción "Solicitar nuevo enlace"
```

---

## 12. 🛠️ Especificación Técnica

### 12.1 API Endpoints

| Método | Endpoint                             | Descripción              | Auth  |
| ------ | ------------------------------------ | ------------------------ | :---: |
| POST   | `/api/v1/auth/registro`              | Crear cuenta             |   ❌   |
| GET    | `/api/v1/auth/validar-email`         | Verificar disponibilidad |   ❌   |
| GET    | `/api/v1/auth/verificar/:token`      | Verificar email          |   ❌   |
| POST   | `/api/v1/auth/reenviar-verificacion` | Reenviar email           |   ❌   |

### 12.2 Request/Response

#### POST /api/v1/auth/registro

**Request:**
```json
{
  "email": "juan@ejemplo.com",
  "password": "MiPassword123!",
  "nombre": "Juan Carlos",
  "apellido_paterno": "Pérez",
  "apellido_materno": "López",
  "fecha_nacimiento": "1990-03-15",
  "genero": "MASCULINO",
  "telefono": "5512345678",
  "acepta_terminos": true
}
```

**Response 201:**
```json
{
  "success": true,
  "message": "Cuenta creada. Revisa tu correo para verificar.",
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "juan@ejemplo.com",
    "estado": "PENDIENTE_VERIFICACION"
  }
}
```

**Response 400:**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Errores de validación",
    "details": [
      { "field": "email", "message": "Email ya registrado" }
    ]
  }
}
```

### 12.3 Modelo de Base de Datos

```sql
CREATE TABLE jugadores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    nombre VARCHAR(50) NOT NULL,
    apellido_paterno VARCHAR(50) NOT NULL,
    apellido_materno VARCHAR(50),
    fecha_nacimiento DATE NOT NULL,
    genero VARCHAR(10) NOT NULL CHECK (genero IN ('MASCULINO', 'FEMENINO', 'OTRO')),
    telefono VARCHAR(15),
    estado VARCHAR(30) DEFAULT 'PENDIENTE_VERIFICACION',
    token_verificacion VARCHAR(64),
    token_expiracion TIMESTAMP,
    foto_url VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    verified_at TIMESTAMP,
    last_login TIMESTAMP,
    
    CONSTRAINT chk_email_format CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'),
    CONSTRAINT chk_edad CHECK (
        fecha_nacimiento <= CURRENT_DATE - INTERVAL '8 years' AND
        fecha_nacimiento >= CURRENT_DATE - INTERVAL '80 years'
    )
);

CREATE INDEX idx_jugadores_email ON jugadores(email);
CREATE INDEX idx_jugadores_estado ON jugadores(estado);
CREATE INDEX idx_jugadores_token ON jugadores(token_verificacion) WHERE token_verificacion IS NOT NULL;

CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER tr_jugadores_updated_at
    BEFORE UPDATE ON jugadores
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at();
```

### 12.4 Código de Implementación

```typescript
// services/auth.service.ts
import bcrypt from 'bcrypt';
import crypto from 'crypto';
import { db } from '../db';
import { emailService } from './email.service';

interface RegistroDTO {
  email: string;
  password: string;
  nombre: string;
  apellido_paterno: string;
  apellido_materno?: string;
  fecha_nacimiento: string;
  genero: 'MASCULINO' | 'FEMENINO' | 'OTRO';
  telefono?: string;
}

export class AuthService {
  private readonly SALT_ROUNDS = 12;
  private readonly TOKEN_BYTES = 32;
  private readonly TOKEN_EXPIRY_HOURS = 24;

  async registrar(data: RegistroDTO): Promise<{ id: string; email: string }> {
    // 1. Verificar email único
    const existente = await db.query(
      'SELECT id FROM jugadores WHERE email = $1',
      [data.email.toLowerCase()]
    );
    
    if (existente.rows.length > 0) {
      throw new ValidationError('email', 'Email ya registrado');
    }

    // 2. Hashear contraseña
    const passwordHash = await bcrypt.hash(data.password, this.SALT_ROUNDS);

    // 3. Generar token de verificación
    const token = crypto.randomBytes(this.TOKEN_BYTES).toString('hex');
    const tokenExpiracion = new Date();
    tokenExpiracion.setHours(tokenExpiracion.getHours() + this.TOKEN_EXPIRY_HOURS);

    // 4. Insertar jugador
    const result = await db.query(`
      INSERT INTO jugadores (
        email, password_hash, nombre, apellido_paterno, apellido_materno,
        fecha_nacimiento, genero, telefono, token_verificacion, token_expiracion
      ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10)
      RETURNING id, email
    `, [
      data.email.toLowerCase(),
      passwordHash,
      data.nombre,
      data.apellido_paterno,
      data.apellido_materno || null,
      data.fecha_nacimiento,
      data.genero,
      data.telefono || null,
      token,
      tokenExpiracion
    ]);

    // 5. Enviar email de verificación
    await emailService.sendVerificationEmail(
      data.email,
      data.nombre,
      token
    );

    return result.rows[0];
  }

  async verificarEmail(token: string): Promise<void> {
    const result = await db.query(`
      UPDATE jugadores 
      SET estado = 'ACTIVO',
          verified_at = CURRENT_TIMESTAMP,
          token_verificacion = NULL,
          token_expiracion = NULL
      WHERE token_verificacion = $1 
        AND token_expiracion > CURRENT_TIMESTAMP
        AND estado = 'PENDIENTE_VERIFICACION'
      RETURNING id, email, nombre
    `, [token]);

    if (result.rows.length === 0) {
      throw new ValidationError('token', 'Token inválido o expirado');
    }

    // Enviar email de bienvenida
    const { email, nombre } = result.rows[0];
    await emailService.sendWelcomeEmail(email, nombre);
  }
}
```

---

## 13. 🧪 Casos de Prueba

### 13.1 Pruebas Funcionales

| ID     | Caso de Prueba   | Entrada                 | Resultado Esperado           |
| ------ | ---------------- | ----------------------- | ---------------------------- |
| TC-001 | Registro exitoso | Datos válidos completos | Cuenta creada, email enviado |
| TC-002 | Email duplicado  | Email existente         | Error "Email ya registrado"  |
| TC-003 | Password débil   | "abc123"                | Error de validación          |
| TC-004 | Campos vacíos    | Formulario vacío        | Errores en campos requeridos |
| TC-005 | Edad inválida    | Nacimiento hoy          | Error "Edad no válida"       |
| TC-006 | Token válido     | Link correcto           | Cuenta activada              |
| TC-007 | Token expirado   | Link después de 24h     | Error "Token expirado"       |
| TC-008 | Token inválido   | Link modificado         | Error "Token inválido"       |

### 13.2 Pruebas de Seguridad

| ID     | Caso de Prueba   | Ataque                      | Resultado Esperado         |
| ------ | ---------------- | --------------------------- | -------------------------- |
| TS-001 | SQL Injection    | `'; DROP TABLE--`           | Query escapado, sin efecto |
| TS-002 | XSS en nombre    | `<script>alert(1)</script>` | HTML escapado              |
| TS-003 | Rate limiting    | 10 requests/segundo         | Bloqueado después de 5     |
| TS-004 | Password en logs | Revisar logs                | Password no visible        |

### 13.3 Pruebas de Rendimiento

| ID     | Caso de Prueba             | Métrica    | Umbral |
| ------ | -------------------------- | ---------- | ------ |
| TP-001 | Carga formulario           | Tiempo     | < 2s   |
| TP-002 | Submit registro            | Tiempo     | < 3s   |
| TP-003 | 100 registros concurrentes | Throughput | > 50/s |
| TP-004 | Envío email                | Tiempo     | < 10s  |

---

## 14. 📎 Trazabilidad

### 14.1 Documentos Relacionados

| Elemento          | Referencia | Enlace                                                                               |
| ----------------- | ---------- | ------------------------------------------------------------------------------------ |
| Caso de Uso       | CU-001     | [Ver CU-001](../06-casos-uso/CU-001-registro-jugador.md)                             |
| Reglas de Negocio | RN-001-XX  | [Ver Reglas](../04-reglas-negocio/reglas-negocio.md#1-reglas-de-jugadores-rn-001-xx) |
| Diagrama ER       | JUGADOR    | [Ver DG-003](../05-diagramas/DG-003-entidad-relacion.md)                             |
| Glosario          | Términos   | [Ver Glosario](../02-glosario/glosario.md)                                           |

### 14.2 Matriz de Trazabilidad

| RF                      | CU        | RN           | Pruebas        | API                |
| ----------------------- | --------- | ------------ | -------------- | ------------------ |
| RF-001.1 (Formulario)   | CU-001.3  | RN-001-08    | TC-001,004     | POST /registro     |
| RF-001.2 (Validación)   | CU-001.4  | RN-001-01,05 | TC-002,003     | GET /validar-email |
| RF-001.3 (Verificación) | CU-001.8  | RN-001-04    | TC-006,007,008 | GET /verificar     |
| RF-001.4 (Seguridad)    | CU-001.11 | RN-001-05    | TS-001,002,003 | -                  |

### 14.3 Dependencias

```mermaid
flowchart LR
    RF001[RF-001\nRegistro Jugador]
    RF002[RF-002\nRegistro Equipo]
    RF003[RF-003\nInscripción]
    
    RF001 -->|"precede"| RF002
    RF002 -->|"precede"| RF003
    
    style RF001 fill:#4CAF50,color:#fff
```

---

## Fin del Documento

| Metadata            | Valor                        |
| ------------------- | ---------------------------- |
| **Documento**       | RF-001-registro-jugadores.md |
| **Versión**         | v1.0.0-beta                  |
| **Última revisión** | 26/02/2026                   |
