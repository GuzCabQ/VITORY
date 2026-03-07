# CU-001: Registro de Jugador

---

## Índice del Documento

### Secciones Principales

- [1. 📋 Información General](#1--información-general)
- [2. 📜 Histórico de Cambios](#2--histórico-de-cambios)
- [3. 📖 Introducción del Requerimiento Funcional](#3--introducción-del-requerimiento-funcional)
- [4. 🎯 Objetivo Principal del Requerimiento](#4--objetivo-principal-del-requerimiento)
- [5. 📊 Diagramas del Sistema](#5--diagramas-del-sistema)
  - [5.1 Diagrama de Caso de Uso](#51-diagrama-de-caso-de-uso)
  - [5.2 Diagrama de Secuencia](#52-diagrama-de-secuencia)
  - [5.3 Diagrama de Flujo Principal](#53-diagrama-de-flujo-principal)
  - [5.4 Diagrama de Estado](#54-diagrama-de-estado)
  - [5.5 Diagrama de Actividades (BPMN)](#55-diagrama-de-actividades-bpmn)
  - [5.6 Diagrama de Decisión](#56-diagrama-de-decisión)
  - [5.7 Diagrama de Arquitectura](#57-diagrama-de-arquitectura)
- [6. 👥 Actores Involucrados](#6--actores-involucrados)
- [7. 🔄 Diagrama de Actividades Detallado](#7--diagrama-de-actividades-detallado)
- [8. ✅ Precondiciones](#8--precondiciones)
- [9. 📝 Flujo de Eventos](#9--flujo-de-eventos)
  - [9.1 Flujo Básico](#91-flujo-básico)
  - [9.2 Flujos Alternos](#92-flujos-alternos)
  - [9.3 Flujos de Excepción](#93-flujos-de-excepción)
- [10. 🔌 Puntos de Extensión](#10--puntos-de-extensión)
- [11. ⚙️ Requerimientos Especiales](#11--requerimientos-especiales)
- [12. ✔️ Post-Condiciones](#12--post-condiciones)
- [13. 🔍 Validaciones](#13--validaciones)
  - [13.1 Validaciones de Entrada](#131-validaciones-de-entrada)
  - [13.2 Validaciones de Negocio](#132-validaciones-de-negocio)
  - [13.3 Validaciones de Seguridad](#133-validaciones-de-seguridad)
- [14. ✨ Criterios de Aceptación](#14--criterios-de-aceptación)
  - [14.1 Criterios Principales](#141-criterios-principales)
  - [14.2 Criterios Secundarios](#142-criterios-secundarios)
- [15. 🔗 Casos de Uso Asociados](#15--casos-de-uso-asociados)
- [16. 📚 Glosario de Términos](#16--glosario-de-términos)
- [17. 🛠️ Notas de Implementación](#17--notas-de-implementación)
- [18. 🔀 Relación con Otros Requerimientos](#18--relación-con-otros-requerimientos)
- [19. 📎 Trazabilidad](#19--trazabilidad)
- [20. 🖼️ Mockups de Interfaz](#20--mockups-de-interfaz)

---

## Significado de Versiones y Etiquetas

| Versión | Etiqueta | Tipo | Descripción |
|---------|----------|------|-------------|
| v1.0.0-alpha | Interno | Alpha | Funcionalidad incompleta, inestable o en construcción. Puede presentar errores críticos. |
| v1.0.0-beta | QA / UAT | Beta | Versión candidata para pruebas funcionales. Riesgos moderados. No apta para producción. |
| v1.0.0-rc | Pre-producción | Release Candidate | Cambios congelados. Solo se permiten correcciones críticas antes de release. |
| v1.0.0-MVP | Producción inicial | MVP | Versión mínima funcional liberada a usuarios. Permite validar hipótesis de valor y usabilidad. |
| v1.0.0-hotfix | Emergencia | Hotfix | Corrección urgente aplicada directamente sobre producción. Impacta solo defectos críticos. |
| v2.0.0 | Major | Expansión | Segunda fase significativa del producto. Implica mejoras grandes en alcance. |
| v3.0.0 | Major | Expansión avanzada | Tercera fase significativa. Mejoras grandes en arquitectura, experiencia del usuario. |

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **ID** | CU-001 |
| **Nombre** | Registro de Jugador |
| **Versión** | v1.0.0-beta |
| **Fecha de Creación** | Febrero 2026 |
| **Última Actualización** | 26/02/2026 |
| **Estado** | En revisión |
| **Prioridad** | 🔴 Alta |
| **Complejidad** | 🟡 Media |
| **Sprint/Iteración** | Sprint 1 |
| **Autor** | Equipo de Análisis |
| **Revisor** | Product Owner |
| **Aprobador** | Stakeholder Principal |

### Estado del Documento

```
[██████████░░░░░░░░░░] 50% - En Revisión
```

| Fase | Estado | Fecha |
|------|--------|-------|
| Borrador | ✅ Completado | 20/02/2026 |
| Revisión Técnica | 🔄 En progreso | 26/02/2026 |
| Aprobación PO | ⏳ Pendiente | - |
| Aprobación Final | ⏳ Pendiente | - |

---

## 2. 📜 Histórico de Cambios

| Versión | Fecha | Autor | Descripción del Cambio | Tipo |
|---------|-------|-------|------------------------|------|
| v0.1.0-alpha | 15/02/2026 | Analista | Creación inicial del documento | Nueva |
| v0.2.0-alpha | 18/02/2026 | Analista | Agregados flujos alternos y validaciones | Mejora |
| v0.3.0-alpha | 20/02/2026 | Analista | Incorporados diagramas de secuencia | Mejora |
| v1.0.0-beta | 26/02/2026 | Equipo | Documento completo para revisión | Mayor |

### Cambios Pendientes

| ID | Descripción | Prioridad | Asignado a |
|----|-------------|-----------|------------|
| CHG-001 | Revisar validaciones de seguridad | Alta | Seguridad |
| CHG-002 | Validar mockups con UX | Media | UX Team |
| CHG-003 | Confirmar campos opcionales | Baja | PO |

---

## 3. 📖 Introducción del Requerimiento Funcional

### 3.1 Contexto del Negocio

El **Sistema de Gestión de Torneos de Tocho Bandera (GestDeport)** requiere un mecanismo robusto para el registro de jugadores que permita:

- Capturar información personal necesaria para la participación en torneos
- Validar elegibilidad según categorías (edad, género, peso)
- Crear una base de datos de jugadores activos
- Facilitar la formación de equipos y participación en competencias

### 3.2 Problema que Resuelve

| Problema Actual | Solución Propuesta |
|-----------------|-------------------|
| Registro manual en papel | Formulario digital con validación automática |
| Datos incompletos o erróneos | Validación en tiempo real de cada campo |
| Duplicidad de registros | Verificación de email único |
| Sin verificación de identidad | Confirmación por email obligatoria |
| Dificultad para categorizar | Cálculo automático de categoría por edad |

### 3.3 Beneficios Esperados

- ✅ Reducción del 90% en errores de captura de datos
- ✅ Eliminación de registros duplicados
- ✅ Automatización de la categorización por edad
- ✅ Base de datos centralizada y actualizada
- ✅ Proceso de registro en menos de 5 minutos

---

## 4. 🎯 Objetivo Principal del Requerimiento

### 4.1 Objetivo General

> **Permitir el registro de nuevos jugadores en el sistema GestDeport, capturando su información personal, validando su elegibilidad y creando una cuenta verificada que les permita participar en equipos y torneos.**

### 4.2 Objetivos Específicos

| # | Objetivo | Métrica de Éxito |
|---|----------|------------------|
| O1 | Capturar datos personales del jugador | 100% campos obligatorios completos |
| O2 | Validar formato y consistencia de datos | 0 errores de formato en BD |
| O3 | Verificar unicidad del email | 0 duplicados en sistema |
| O4 | Enviar y procesar verificación de email | > 95% emails entregados |
| O5 | Calcular categoría de edad automáticamente | 100% precisión en cálculo |
| O6 | Proteger datos sensibles | Cumplimiento LGPD |

### 4.3 Alcance

#### Incluido (In Scope)
- ✅ Registro de datos personales básicos
- ✅ Validación de campos en tiempo real
- ✅ Verificación de email
- ✅ Cálculo de edad y categoría
- ✅ Almacenamiento seguro de contraseña
- ✅ Generación de perfil de jugador

#### Excluido (Out of Scope)
- ❌ Registro mediante redes sociales (v2.0)
- ❌ Verificación biométrica (v3.0)
- ❌ Carga masiva de jugadores (v2.0)
- ❌ Integración con sistemas externos (v2.0)

---

## 5. 📊 Diagramas del Sistema

### 5.1 Diagrama de Caso de Uso

```mermaid
flowchart LR
    subgraph Sistema["🖥️ Sistema GestDeport"]
        UC1((CU-001\nRegistro\nJugador))
        UC2((Verificar\nEmail))
        UC3((Validar\nDatos))
    end

    subgraph Actores["👥 Actores"]
        A1[/"👤 Usuario\nAnónimo"/]
        A2[/"📧 Sistema\nEmail"/]
        A3[/"🔐 Sistema\nValidación"/]
    end

    A1 -->|"Solicita registro"| UC1
    UC1 -->|"include"| UC3
    UC1 -->|"include"| UC2
    A2 -.->|"Envía verificación"| UC2
    A3 -.->|"Valida campos"| UC3

    style UC1 fill:#4CAF50,color:#fff
    style UC2 fill:#2196F3,color:#fff
    style UC3 fill:#FF9800,color:#fff
```

### 5.2 Diagrama de Secuencia

```mermaid
sequenceDiagram
    autonumber
    
    actor U as 👤 Usuario
    participant W as 🌐 Frontend
    participant API as ⚙️ API REST
    participant V as 🔍 Validador
    participant DB as 🗄️ Base Datos
    participant E as 📧 Email Service
    participant C as 🔐 Crypto Service

    rect rgb(240, 248, 255)
        Note over U,W: Fase 1: Acceso al Formulario
        U->>W: Accede a /registro
        W->>U: Muestra formulario vacío
    end

    rect rgb(255, 248, 240)
        Note over U,V: Fase 2: Ingreso y Validación de Datos
        U->>W: Ingresa datos personales
        W->>V: Valida formato en tiempo real
        V-->>W: Resultado validación
        W-->>U: Feedback visual (✓/✗)
    end

    rect rgb(240, 255, 240)
        Note over W,DB: Fase 3: Verificación de Unicidad
        U->>W: Completa formulario
        W->>API: POST /api/v1/jugadores/registro
        API->>DB: SELECT * WHERE email = ?
        alt Email existe
            DB-->>API: Usuario encontrado
            API-->>W: 409 Conflict
            W-->>U: Error: "Email ya registrado"
        else Email disponible
            DB-->>API: No encontrado
            API->>API: Continuar proceso
        end
    end

    rect rgb(255, 240, 245)
        Note over API,C: Fase 4: Procesamiento Seguro
        API->>C: hashPassword(password)
        C-->>API: password_hash
        API->>C: generateToken()
        C-->>API: verification_token
        API->>DB: INSERT jugador (estado: PENDIENTE)
        DB-->>API: jugador_id
    end

    rect rgb(245, 245, 255)
        Note over API,E: Fase 5: Envío de Verificación
        API->>E: sendVerificationEmail(email, token)
        E-->>U: 📧 Email con link de verificación
        E-->>API: Email enviado OK
        API-->>W: 201 Created
        W-->>U: "Revisa tu email para verificar"
    end

    rect rgb(255, 255, 240)
        Note over U,DB: Fase 6: Verificación de Cuenta
        U->>W: Click en link de verificación
        W->>API: GET /api/v1/verificar/{token}
        API->>DB: SELECT * WHERE token = ?
        alt Token válido y no expirado
            API->>DB: UPDATE estado = ACTIVO
            DB-->>API: OK
            API-->>W: 200 OK - Cuenta verificada
            W-->>U: Redirige a login con éxito
        else Token inválido o expirado
            API-->>W: 400 Bad Request
            W-->>U: "Token inválido o expirado"
        end
    end
```

### 5.3 Diagrama de Flujo Principal

```mermaid
flowchart TD
    START([🚀 INICIO]) --> A[Usuario accede a registro]
    A --> B[Sistema muestra formulario]
    B --> C[Usuario ingresa datos]
    C --> D{¿Datos válidos?}
    
    D -->|No| E[Mostrar errores]
    E --> C
    
    D -->|Sí| F{¿Email único?}
    
    F -->|No| G[Error: Email registrado]
    G --> H{¿Recuperar cuenta?}
    H -->|Sí| I[Ir a recuperación]
    H -->|No| C
    
    F -->|Sí| J{¿Edad >= 6?}
    
    J -->|No| K[Error: Edad mínima]
    K --> C
    
    J -->|Sí| L{¿Términos aceptados?}
    
    L -->|No| M[Solicitar aceptación]
    M --> C
    
    L -->|Sí| N[Hashear contraseña]
    N --> O[Generar token verificación]
    O --> P[Crear cuenta PENDIENTE]
    P --> Q[Enviar email verificación]
    Q --> R{¿Email enviado?}
    
    R -->|No| S[Reintentar envío]
    S --> Q
    
    R -->|Sí| T[Mostrar confirmación]
    T --> U([🏁 FIN - Cuenta Pendiente])
    
    I --> V([🔄 Flujo Recuperación])

    style START fill:#4CAF50,color:#fff
    style U fill:#2196F3,color:#fff
    style V fill:#FF9800,color:#fff
```

### 5.4 Diagrama de Estado

```mermaid
stateDiagram-v2
    [*] --> Formulario: Usuario accede

    state Formulario {
        [*] --> Vacío
        Vacío --> Llenando: Ingresa datos
        Llenando --> Validando: Campo pierde foco
        Validando --> ConErrores: Validación falla
        Validando --> Válido: Validación OK
        ConErrores --> Llenando: Corrige campo
        Válido --> Llenando: Edita otro campo
        Válido --> Completo: Todos campos OK
    }

    Formulario --> Enviando: Click "Registrar"
    Enviando --> ErrorServidor: Error de red
    ErrorServidor --> Formulario: Reintentar
    
    Enviando --> Procesando: Datos recibidos
    
    state Procesando {
        [*] --> ValidandoEmail
        ValidandoEmail --> EmailDuplicado: Email existe
        ValidandoEmail --> ValidandoEdad: Email único
        ValidandoEdad --> EdadInvalida: Edad < 6
        ValidandoEdad --> CreandoCuenta: Edad válida
        CreandoCuenta --> EnviandoEmail
        EnviandoEmail --> CuentaCreada
    }

    EmailDuplicado --> Formulario: Mostrar error
    EdadInvalida --> Formulario: Mostrar error
    
    Procesando --> CuentaPendiente: Éxito

    state CuentaPendiente {
        [*] --> EsperandoVerificacion
        EsperandoVerificacion --> TokenExpirado: 24 horas
        EsperandoVerificacion --> TokenUsado: Click en link
        TokenExpirado --> ReenviarToken: Solicita reenvío
        ReenviarToken --> EsperandoVerificacion
    }

    TokenUsado --> ValidandoToken
    ValidandoToken --> TokenInvalido: Token no válido
    ValidandoToken --> CuentaActiva: Token válido
    TokenInvalido --> CuentaPendiente

    CuentaActiva --> [*]: Puede iniciar sesión

    style CuentaActiva fill:#4CAF50,color:#fff
    style CuentaPendiente fill:#FFC107,color:#000
    style EmailDuplicado fill:#f44336,color:#fff
    style EdadInvalida fill:#f44336,color:#fff
```

### 5.5 Diagrama de Actividades (BPMN)

```mermaid
flowchart TB
    subgraph LANE_USER["👤 USUARIO"]
        U1([○ Inicio])
        U2[Acceder a página de registro]
        U3[Completar formulario]
        U4{Revisar errores}
        U5[Corregir datos]
        U6[Aceptar términos]
        U7[Enviar formulario]
        U8[Revisar email]
        U9[Click en link verificación]
        U10([◉ Fin - Cuenta Activa])
    end

    subgraph LANE_SYSTEM["⚙️ SISTEMA"]
        S1[Cargar formulario]
        S2[Validar campos en tiempo real]
        S3{¿Todos válidos?}
        S4[Verificar email único]
        S5{¿Email disponible?}
        S6[Hashear contraseña]
        S7[Generar token]
        S8[Crear registro BD]
        S9[Activar cuenta]
        S10[Redirigir a login]
    end

    subgraph LANE_EMAIL["📧 SERVICIO EMAIL"]
        E1[Preparar template]
        E2[Enviar email]
        E3{¿Enviado OK?}
        E4[Reintentar envío]
    end

    U1 --> U2
    U2 --> S1
    S1 --> U3
    U3 --> S2
    S2 --> S3
    S3 -->|No| U4
    U4 --> U5
    U5 --> U3
    S3 -->|Sí| U6
    U6 --> U7
    U7 --> S4
    S4 --> S5
    S5 -->|No| U4
    S5 -->|Sí| S6
    S6 --> S7
    S7 --> S8
    S8 --> E1
    E1 --> E2
    E2 --> E3
    E3 -->|No| E4
    E4 --> E2
    E3 -->|Sí| U8
    U8 --> U9
    U9 --> S9
    S9 --> S10
    S10 --> U10

    style U1 fill:#4CAF50,color:#fff
    style U10 fill:#4CAF50,color:#fff
```

### 5.6 Diagrama de Decisión

```mermaid
flowchart TD
    subgraph DECISIONES["🔀 Árbol de Decisiones"]
        D1{¿Usuario tiene cuenta?}
        D1 -->|Sí| R1[Redirigir a Login]
        D1 -->|No| D2{¿Formato de datos válido?}
        
        D2 -->|No| R2[Mostrar errores de formato]
        D2 -->|Sí| D3{¿Email ya registrado?}
        
        D3 -->|Sí| R3[Ofrecer recuperación]
        D3 -->|No| D4{¿Edad >= 6 años?}
        
        D4 -->|No| R4[Rechazar por edad]
        D4 -->|Sí| D5{¿Contraseña segura?}
        
        D5 -->|No| R5[Solicitar contraseña más fuerte]
        D5 -->|Sí| D6{¿Términos aceptados?}
        
        D6 -->|No| R6[Requerir aceptación]
        D6 -->|Sí| R7[✅ Proceder con registro]
    end

    subgraph RESULTADOS["📋 Resultados Posibles"]
        R1 --> OUT1([Login existente])
        R2 --> OUT2([Corregir formulario])
        R3 --> OUT3([Recuperar cuenta])
        R4 --> OUT4([Registro rechazado])
        R5 --> OUT5([Mejorar contraseña])
        R6 --> OUT6([Aceptar términos])
        R7 --> OUT7([Cuenta creada])
    end

    style R7 fill:#4CAF50,color:#fff
    style OUT7 fill:#4CAF50,color:#fff
```

### 5.7 Diagrama de Arquitectura

```mermaid
flowchart TB
    subgraph CLIENT["📱 CLIENTE"]
        direction TB
        C1[Navegador Web]
        C2[App Móvil]
    end

    subgraph CDN["🌐 CDN"]
        CDN1[Assets Estáticos]
    end

    subgraph LB["⚖️ LOAD BALANCER"]
        LB1[HAProxy/Nginx]
    end

    subgraph API["⚙️ API GATEWAY"]
        AG1[Rate Limiting]
        AG2[Auth Middleware]
        AG3[Routing]
    end

    subgraph SERVICES["🔧 MICROSERVICIOS"]
        direction TB
        SVC1[Auth Service]
        SVC2[User Service]
        SVC3[Email Service]
        SVC4[Validation Service]
    end

    subgraph DATA["🗄️ DATOS"]
        direction TB
        DB1[(PostgreSQL\nPrimary)]
        DB2[(PostgreSQL\nReplica)]
        CACHE[(Redis\nCache)]
    end

    subgraph EXTERNAL["🌍 EXTERNOS"]
        EXT1[SMTP Server]
        EXT2[CDN Images]
    end

    C1 & C2 --> CDN1
    C1 & C2 --> LB1
    LB1 --> AG1
    AG1 --> AG2
    AG2 --> AG3
    AG3 --> SVC1 & SVC2 & SVC3 & SVC4
    
    SVC1 --> CACHE
    SVC2 --> DB1
    DB1 --> DB2
    SVC3 --> EXT1
    SVC4 --> CACHE

    style SVC2 fill:#4CAF50,color:#fff
    style DB1 fill:#2196F3,color:#fff
```

---

## 6. 👥 Actores Involucrados

### 6.1 Actor Principal

```mermaid
flowchart LR
    subgraph PRINCIPAL["Actor Principal"]
        A1[/"👤 Usuario Anónimo"/]
    end
    
    A1 --- D1["Persona sin cuenta en el sistema\nque desea registrarse como jugador\npara participar en torneos"]
```

| Atributo | Descripción |
|----------|-------------|
| **Nombre** | Usuario Anónimo |
| **Tipo** | Humano, Externo |
| **Descripción** | Persona física que desea crear una cuenta de jugador |
| **Responsabilidades** | Proporcionar datos veraces, verificar email, aceptar términos |
| **Frecuencia de Uso** | Una vez por usuario |
| **Nivel Técnico** | Básico |
| **Canal de Acceso** | Web, Móvil |

### 6.2 Actores Secundarios

| Actor | Tipo | Descripción | Interacción |
|-------|------|-------------|-------------|
| 📧 **Sistema de Email** | Sistema | Servicio SMTP para envío de correos | Envía email de verificación |
| 🔐 **Sistema de Validación** | Sistema | Componente que valida datos | Valida formato y reglas |
| 🗄️ **Base de Datos** | Sistema | PostgreSQL para persistencia | Almacena registro del jugador |
| 🔒 **Servicio de Seguridad** | Sistema | Encriptación y tokens | Hashea contraseña, genera token |

### 6.3 Stakeholders

| Stakeholder | Interés | Influencia |
|-------------|---------|------------|
| **Product Owner** | Funcionalidad completa | Alta |
| **Equipo de Desarrollo** | Especificaciones claras | Media |
| **Equipo de QA** | Criterios de aceptación | Media |
| **Administrador del Torneo** | Base de jugadores confiable | Alta |
| **Capitanes de Equipo** | Jugadores disponibles para invitar | Media |
| **Oficial de Seguridad** | Protección de datos | Alta |

---

## 7. 🔄 Diagrama de Actividades Detallado

```mermaid
flowchart TD
    subgraph INICIO["🚀 Inicio del Proceso"]
        A1([Usuario accede al sistema])
        A2{¿Sesión activa?}
        A3[Redirigir a Dashboard]
        A4[Mostrar página de registro]
    end

    subgraph FORMULARIO["📝 Completar Formulario"]
        B1[Cargar formulario HTML]
        B2[Usuario ingresa nombre]
        B3[Usuario ingresa apellidos]
        B4[Usuario ingresa fecha nacimiento]
        B5[Calcular edad automáticamente]
        B6[Usuario selecciona género]
        B7[Usuario ingresa email]
        B8[Validar formato email en tiempo real]
        B9[Usuario ingresa teléfono]
        B10[Usuario ingresa contraseña]
        B11[Mostrar indicador de fortaleza]
        B12[Usuario confirma contraseña]
        B13[Verificar coincidencia]
        B14[Usuario acepta términos]
    end

    subgraph VALIDACION["✅ Validación del Servidor"]
        C1[Enviar datos al servidor]
        C2[Validar todos los campos]
        C3{¿Validación OK?}
        C4[Verificar email único en BD]
        C5{¿Email disponible?}
        C6[Verificar edad mínima]
        C7{¿Edad >= 6?}
    end

    subgraph PROCESAMIENTO["⚙️ Procesamiento"]
        D1[Hashear contraseña con bcrypt]
        D2[Generar UUID para jugador]
        D3[Generar token de verificación]
        D4[Calcular categoría de edad]
        D5[Crear registro en BD estado=PENDIENTE]
        D6[Preparar email de verificación]
        D7[Enviar email via SMTP]
        D8{¿Email enviado?}
        D9[Reintentar envío]
        D10[Log error y alerta]
    end

    subgraph FIN["🏁 Finalización"]
        E1[Mostrar mensaje de éxito]
        E2[Indicar revisar email]
        E3[Ofrecer reenviar verificación]
        E4([Proceso completado])
    end

    A1 --> A2
    A2 -->|Sí| A3
    A2 -->|No| A4
    A4 --> B1
    B1 --> B2 --> B3 --> B4 --> B5
    B5 --> B6 --> B7 --> B8 --> B9
    B9 --> B10 --> B11 --> B12 --> B13
    B13 --> B14 --> C1
    C1 --> C2 --> C3
    C3 -->|No| B2
    C3 -->|Sí| C4 --> C5
    C5 -->|No| B7
    C5 -->|Sí| C6 --> C7
    C7 -->|No| B4
    C7 -->|Sí| D1
    D1 --> D2 --> D3 --> D4 --> D5
    D5 --> D6 --> D7 --> D8
    D8 -->|No| D9 --> D7
    D8 -->|Sí| E1 --> E2 --> E3 --> E4

    style A1 fill:#4CAF50,color:#fff
    style E4 fill:#4CAF50,color:#fff
```

---

## 8. ✅ Precondiciones

### 8.1 Precondiciones del Sistema

| ID | Precondición | Tipo | Verificación |
|----|--------------|------|--------------|
| PRE-SYS-01 | Sistema GestDeport está operativo | Obligatoria | Health check API |
| PRE-SYS-02 | Base de datos accesible | Obligatoria | Connection test |
| PRE-SYS-03 | Servicio de email operativo | Obligatoria | SMTP test |
| PRE-SYS-04 | Certificado SSL válido | Obligatoria | Certificate check |
| PRE-SYS-05 | Formulario de registro habilitado | Obligatoria | Feature flag |

### 8.2 Precondiciones del Usuario

| ID | Precondición | Tipo | Verificación |
|----|--------------|------|--------------|
| PRE-USR-01 | Usuario no tiene cuenta previa | Obligatoria | Email único en BD |
| PRE-USR-02 | Usuario tiene email válido y accesible | Obligatoria | Formato RFC 5322 |
| PRE-USR-03 | Usuario es mayor de 6 años | Obligatoria | Cálculo de edad |
| PRE-USR-04 | Usuario tiene acceso a navegador web | Deseable | N/A |
| PRE-USR-05 | Usuario acepta términos y condiciones | Obligatoria | Checkbox marcado |

### 8.3 Precondiciones Técnicas

| ID | Precondición | Tipo | Verificación |
|----|--------------|------|--------------|
| PRE-TEC-01 | JavaScript habilitado en navegador | Deseable | Feature detection |
| PRE-TEC-02 | Cookies habilitadas | Deseable | Cookie test |
| PRE-TEC-03 | Conexión a internet estable | Obligatoria | N/A |

---

## 9. 📝 Flujo de Eventos

### 9.1 Flujo Básico

| Paso | Actor | Acción | Sistema | Datos |
|------|-------|--------|---------|-------|
| 1 | Usuario | Accede a la URL `/registro` | Carga la página de registro | - |
| 2 | Sistema | - | Muestra formulario vacío | Formulario HTML |
| 3 | Usuario | Ingresa nombre(s) | Valida en tiempo real | `nombre: string` |
| 4 | Usuario | Ingresa apellido paterno | Valida en tiempo real | `apellido_paterno: string` |
| 5 | Usuario | Ingresa apellido materno | Valida en tiempo real | `apellido_materno: string` |
| 6 | Usuario | Selecciona fecha de nacimiento | Calcula edad y muestra | `fecha_nacimiento: date` |
| 7 | Usuario | Selecciona género | Valida selección | `genero: enum` |
| 8 | Usuario | Ingresa email | Valida formato | `email: string` |
| 9 | Usuario | Ingresa teléfono | Valida 10 dígitos | `telefono: string` |
| 10 | Usuario | Ingresa contraseña | Muestra fortaleza | `password: string` |
| 11 | Usuario | Confirma contraseña | Verifica coincidencia | `confirm_password: string` |
| 12 | Usuario | Marca checkbox de términos | Habilita botón enviar | `terminos: boolean` |
| 13 | Usuario | Click en "Registrarme" | - | - |
| 14 | Sistema | - | Envía datos al servidor | POST /api/registro |
| 15 | Sistema | - | Valida todos los campos | Validación servidor |
| 16 | Sistema | - | Verifica email único | SELECT WHERE email |
| 17 | Sistema | - | Hashea contraseña | bcrypt.hash() |
| 18 | Sistema | - | Genera token verificación | UUID v4 |
| 19 | Sistema | - | Crea registro estado PENDIENTE | INSERT jugador |
| 20 | Sistema | - | Envía email de verificación | SMTP send |
| 21 | Sistema | - | Muestra mensaje de éxito | "Revisa tu email" |
| 22 | Usuario | Revisa bandeja de entrada | - | - |
| 23 | Usuario | Click en link de verificación | - | GET /verificar/{token} |
| 24 | Sistema | - | Valida token | SELECT WHERE token |
| 25 | Sistema | - | Activa cuenta | UPDATE estado=ACTIVO |
| 26 | Sistema | - | Redirige a login | Redirect /login |

### 9.2 Flujos Alternos

#### FA-01: Email ya registrado

| Paso | Descripción | Origen |
|------|-------------|--------|
| FA-01.1 | Sistema detecta email existente en BD | Paso 16 |
| FA-01.2 | Sistema muestra error "Email ya registrado" | - |
| FA-01.3 | Sistema ofrece opción "¿Olvidaste tu contraseña?" | - |
| FA-01.4 | Usuario puede cambiar email y continuar | Regresa a Paso 8 |
| FA-01.5 | O usuario inicia recuperación de contraseña | Flujo separado |

#### FA-02: Validación de campo falla

| Paso | Descripción | Origen |
|------|-------------|--------|
| FA-02.1 | Sistema detecta campo con formato inválido | Pasos 3-11 |
| FA-02.2 | Sistema resalta campo en rojo | - |
| FA-02.3 | Sistema muestra mensaje específico de error | - |
| FA-02.4 | Usuario corrige el campo | - |
| FA-02.5 | Sistema revalida en tiempo real | Regresa al paso actual |

#### FA-03: Edad menor a 6 años

| Paso | Descripción | Origen |
|------|-------------|--------|
| FA-03.1 | Sistema calcula edad < 6 años | Paso 6 |
| FA-03.2 | Sistema muestra error "Edad mínima 6 años" | - |
| FA-03.3 | Usuario no puede continuar hasta corregir | - |
| FA-03.4 | Usuario corrige fecha de nacimiento | Regresa a Paso 6 |

#### FA-04: Error en envío de email

| Paso | Descripción | Origen |
|------|-------------|--------|
| FA-04.1 | Sistema falla al enviar email | Paso 20 |
| FA-04.2 | Sistema reintenta hasta 3 veces | - |
| FA-04.3 | Si falla, cuenta se crea pero se notifica error | - |
| FA-04.4 | Sistema ofrece "Reenviar verificación" | - |
| FA-04.5 | Sistema registra error para auditoría | - |

#### FA-05: Token de verificación expirado

| Paso | Descripción | Origen |
|------|-------------|--------|
| FA-05.1 | Usuario hace click después de 24 horas | Paso 23 |
| FA-05.2 | Sistema detecta token expirado | - |
| FA-05.3 | Sistema muestra "El enlace ha expirado" | - |
| FA-05.4 | Sistema ofrece "Reenviar verificación" | - |
| FA-05.5 | Usuario solicita nuevo email | - |
| FA-05.6 | Sistema genera nuevo token y envía | Regresa a Paso 20 |

### 9.3 Flujos de Excepción

#### FE-01: Error de conexión a base de datos

| Paso | Descripción |
|------|-------------|
| FE-01.1 | Sistema no puede conectar a BD |
| FE-01.2 | Se muestra página de error amigable |
| FE-01.3 | Se registra error en logs |
| FE-01.4 | Se notifica al equipo de operaciones |
| FE-01.5 | Usuario puede reintentar más tarde |

#### FE-02: Timeout de servidor

| Paso | Descripción |
|------|-------------|
| FE-02.1 | Solicitud excede tiempo máximo (30s) |
| FE-02.2 | Sistema cancela la operación |
| FE-02.3 | Se muestra mensaje "Intenta de nuevo" |
| FE-02.4 | Datos del formulario se preservan |
| FE-02.5 | Usuario puede reintentar |

---

## 10. 🔌 Puntos de Extensión

### 10.1 Extensiones Identificadas

| ID | Punto de Extensión | Condición | Caso de Uso Extendido |
|----|-------------------|-----------|----------------------|
| PE-01 | Registro con Google | Usuario selecciona "Registrar con Google" | CU-001-A OAuth Google |
| PE-02 | Registro con Facebook | Usuario selecciona "Registrar con Facebook" | CU-001-B OAuth Facebook |
| PE-03 | Verificación por SMS | Usuario prefiere verificación por SMS | CU-001-C Verificación SMS |
| PE-04 | Carga de foto | Usuario desea subir foto de perfil | CU-001-D Carga Imagen |
| PE-05 | Datos médicos | Usuario desea agregar información médica | CU-001-E Info Médica |

### 10.2 Diagrama de Puntos de Extensión

```mermaid
flowchart TB
    CU001[["CU-001\nRegistro Jugador"]]
    
    PE01[/"PE-01\nOAuth Google"/]
    PE02[/"PE-02\nOAuth Facebook"/]
    PE03[/"PE-03\nVerificación SMS"/]
    PE04[/"PE-04\nCarga Foto"/]
    PE05[/"PE-05\nInfo Médica"/]
    
    CU001 -.->|"extend"| PE01
    CU001 -.->|"extend"| PE02
    CU001 -.->|"extend"| PE03
    CU001 -.->|"extend"| PE04
    CU001 -.->|"extend"| PE05
    
    style CU001 fill:#4CAF50,color:#fff
    style PE01 fill:#DB4437,color:#fff
    style PE02 fill:#4267B2,color:#fff
    style PE03 fill:#25D366,color:#fff
    style PE04 fill:#FF9800,color:#fff
    style PE05 fill:#9C27B0,color:#fff
```

### 10.3 Planificación de Extensiones

| Extensión | Versión Planeada | Prioridad | Complejidad |
|-----------|-----------------|-----------|-------------|
| PE-01 OAuth Google | v2.0.0 | Alta | Media |
| PE-02 OAuth Facebook | v2.0.0 | Media | Media |
| PE-03 Verificación SMS | v2.5.0 | Baja | Alta |
| PE-04 Carga Foto | v1.5.0 | Media | Baja |
| PE-05 Info Médica | v3.0.0 | Baja | Media |

---

## 11. ⚙️ Requerimientos Especiales

### 11.1 Requerimientos de Seguridad

| ID | Requerimiento | Implementación | Prioridad |
|----|---------------|----------------|-----------|
| RS-01 | Contraseña hasheada | bcrypt con cost factor 12 | Crítica |
| RS-02 | Token único y aleatorio | UUID v4 | Crítica |
| RS-03 | Rate limiting | Max 5 intentos/IP/hora | Alta |
| RS-04 | Protección contra XSS | Sanitización de inputs | Alta |
| RS-05 | Protección contra CSRF | Token CSRF en formulario | Alta |
| RS-06 | Conexión HTTPS | TLS 1.3 obligatorio | Crítica |
| RS-07 | SQL Injection prevention | Prepared statements | Crítica |

### 11.2 Requerimientos de Rendimiento

| ID | Requerimiento | Métrica | Umbral |
|----|---------------|---------|--------|
| RP-01 | Tiempo carga de página | Tiempo hasta interactivo | < 2 segundos |
| RP-02 | Validación en tiempo real | Tiempo de respuesta | < 100 ms |
| RP-03 | Proceso de registro | Tiempo total servidor | < 5 segundos |
| RP-04 | Envío de email | Tiempo en cola | < 30 segundos |
| RP-05 | Concurrencia | Registros simultáneos | > 100/minuto |

### 11.3 Requerimientos de Usabilidad

| ID | Requerimiento | Descripción |
|----|---------------|-------------|
| RU-01 | Validación visual | Indicadores ✓/✗ en tiempo real |
| RU-02 | Mensajes claros | Errores específicos y accionables |
| RU-03 | Indicador de progreso | Spinner durante envío |
| RU-04 | Responsive design | Funcional en móvil y escritorio |
| RU-05 | Accesibilidad | WCAG 2.1 nivel AA |
| RU-06 | Autocompletado | Soporte para navegadores |
| RU-07 | Fortaleza contraseña | Indicador visual de seguridad |

### 11.4 Requerimientos de Datos

| ID | Requerimiento | Descripción |
|----|---------------|-------------|
| RD-01 | Encriptación en reposo | Datos sensibles encriptados en BD |
| RD-02 | Cumplimiento LGPD | Tratamiento de datos personales |
| RD-03 | Retención de datos | Política de retención definida |
| RD-04 | Backup | Respaldo diario de registros |
| RD-05 | Auditoría | Log de todas las operaciones |

---

## 12. ✔️ Post-Condiciones

### 12.1 Post-Condiciones de Éxito

| ID | Post-Condición | Verificación |
|----|----------------|--------------|
| POST-OK-01 | Registro de jugador creado en BD | `SELECT * FROM jugadores WHERE id = ?` |
| POST-OK-02 | Estado del registro = PENDIENTE | `estado = 'PENDIENTE'` |
| POST-OK-03 | Contraseña almacenada hasheada | `password_hash NOT NULL` |
| POST-OK-04 | Token de verificación generado | `verification_token NOT NULL` |
| POST-OK-05 | Email de verificación enviado | Log de email service |
| POST-OK-06 | Timestamp de creación registrado | `created_at NOT NULL` |
| POST-OK-07 | Categoría de edad calculada | `categoria_edad NOT NULL` |

### 12.2 Post-Condiciones de Verificación Exitosa

| ID | Post-Condición | Verificación |
|----|----------------|--------------|
| POST-VER-01 | Estado cambia a ACTIVO | `estado = 'ACTIVO'` |
| POST-VER-02 | Token invalidado | `verification_token = NULL` |
| POST-VER-03 | Fecha verificación registrada | `verified_at NOT NULL` |
| POST-VER-04 | Usuario puede iniciar sesión | Login exitoso |
| POST-VER-05 | Perfil visible en sistema | Datos accesibles via API |

### 12.3 Post-Condiciones de Fracaso

| ID | Post-Condición | Verificación |
|----|----------------|--------------|
| POST-FAIL-01 | No se crea registro en BD | `SELECT COUNT(*) = 0` |
| POST-FAIL-02 | No se envía email | No email en logs |
| POST-FAIL-03 | Error registrado en logs | Log de error presente |
| POST-FAIL-04 | Datos no persistidos | Rollback completado |

---

## 13. 🔍 Validaciones

### 13.1 Validaciones de Entrada

| Campo | Tipo | Regla | Mensaje de Error |
|-------|------|-------|------------------|
| `nombre` | String | `length >= 2 && length <= 50` | "El nombre debe tener entre 2 y 50 caracteres" |
| `nombre` | String | `matches(/^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$/)` | "El nombre solo puede contener letras" |
| `apellido_paterno` | String | `length >= 2 && length <= 50` | "El apellido debe tener entre 2 y 50 caracteres" |
| `apellido_materno` | String | `length >= 2 && length <= 50` | "El apellido debe tener entre 2 y 50 caracteres" |
| `fecha_nacimiento` | Date | `!= null && <= today` | "Selecciona una fecha válida" |
| `genero` | Enum | `in ['MASCULINO', 'FEMENINO']` | "Selecciona un género" |
| `email` | String | `matches(RFC5322)` | "Ingresa un email válido" |
| `telefono` | String | `matches(/^\d{10}$/)` | "El teléfono debe tener 10 dígitos" |
| `password` | String | `length >= 8` | "La contraseña debe tener mínimo 8 caracteres" |
| `password` | String | `matches(/[A-Z]/)` | "Debe contener al menos una mayúscula" |
| `password` | String | `matches(/\d/)` | "Debe contener al menos un número" |
| `confirm_password` | String | `== password` | "Las contraseñas no coinciden" |
| `terminos` | Boolean | `== true` | "Debes aceptar los términos y condiciones" |

### 13.2 Validaciones de Negocio

```mermaid
flowchart TD
    subgraph VN["Validaciones de Negocio"]
        VN1{Email único en BD}
        VN2{Edad >= 6 años}
        VN3{No registro previo pendiente}
        VN4{IP no bloqueada}
    end

    VN1 -->|Falla| E1[Error: Email ya registrado]
    VN1 -->|OK| VN2
    VN2 -->|Falla| E2[Error: Edad mínima 6 años]
    VN2 -->|OK| VN3
    VN3 -->|Falla| E3[Error: Verificación pendiente]
    VN3 -->|OK| VN4
    VN4 -->|Falla| E4[Error: Demasiados intentos]
    VN4 -->|OK| S[✅ Validación exitosa]

    style S fill:#4CAF50,color:#fff
```

| ID | Validación | Query/Lógica | Mensaje |
|----|------------|--------------|---------|
| VN-01 | Email único | `SELECT COUNT(*) FROM jugadores WHERE email = ?` | "Este email ya está registrado" |
| VN-02 | Edad mínima | `DATEDIFF(year, fecha_nacimiento, TODAY) >= 6` | "Debes tener al menos 6 años" |
| VN-03 | Sin duplicado pendiente | `WHERE email = ? AND estado = 'PENDIENTE'` | "Ya tienes una verificación pendiente" |
| VN-04 | Rate limit | `COUNT registros en última hora por IP < 5` | "Demasiados intentos, espera 1 hora" |

### 13.3 Validaciones de Seguridad

| ID | Validación | Implementación | Respuesta si Falla |
|----|------------|----------------|-------------------|
| VS-01 | Sanitización XSS | `DOMPurify.sanitize(input)` | Input limpiado silenciosamente |
| VS-02 | Token CSRF | Verificar token en header | 403 Forbidden |
| VS-03 | Rate limiting | Redis counter por IP | 429 Too Many Requests |
| VS-04 | Captcha | reCAPTCHA v3 score > 0.5 | Mostrar captcha v2 |
| VS-05 | Honeypot | Campo oculto vacío | 400 Bad Request (silencioso) |
| VS-06 | Validación servidor | Revalidar todos los campos | 422 Unprocessable Entity |

---

## 14. ✨ Criterios de Aceptación

### 14.1 Criterios Principales

#### CA-001: Registro exitoso con datos válidos

```gherkin
Feature: CU-001 Registro de Jugador

  @principal @happy-path
  Scenario: Registro exitoso con todos los datos válidos
    Given que soy un usuario sin cuenta en el sistema
    And accedo a la página de registro "/registro"
    And el sistema está operativo
    When ingreso los siguientes datos:
      | Campo            | Valor                    |
      | nombre           | Juan Carlos              |
      | apellido_paterno | Pérez                    |
      | apellido_materno | García                   |
      | fecha_nacimiento | 1990-05-15               |
      | genero           | MASCULINO                |
      | email            | juan.perez@example.com   |
      | telefono         | 5512345678               |
      | password         | MiPassword123            |
      | confirm_password | MiPassword123            |
    And acepto los términos y condiciones
    And hago clic en "Registrarme"
    Then el sistema crea mi cuenta con estado "PENDIENTE"
    And recibo un email de verificación en "juan.perez@example.com"
    And veo el mensaje "¡Cuenta creada! Revisa tu email para verificar"
    And mi categoría de edad se calcula automáticamente como "ADULTO"
```

#### CA-002: Rechazo por email duplicado

```gherkin
  @validacion @email
  Scenario: Rechazo cuando el email ya existe en el sistema
    Given que existe un jugador con email "existente@example.com"
    When intento registrarme con los datos:
      | Campo | Valor                   |
      | email | existente@example.com   |
    Then el sistema muestra el error "Este email ya está registrado"
    And el sistema ofrece la opción "¿Olvidaste tu contraseña?"
    And no se crea ningún registro nuevo en la base de datos
```

#### CA-003: Validación de edad mínima

```gherkin
  @validacion @edad
  Scenario: Rechazo por edad menor a 6 años
    Given que accedo a la página de registro
    When ingreso fecha de nacimiento "2022-01-01"
    Then el sistema calcula mi edad como menor a 6 años
    And el sistema muestra el error "Debes tener al menos 6 años para registrarte"
    And el campo fecha se resalta en rojo
    And el botón "Registrarme" permanece deshabilitado
```

#### CA-004: Verificación exitosa de email

```gherkin
  @verificacion @email
  Scenario: Verificación exitosa de cuenta
    Given que tengo una cuenta con estado "PENDIENTE"
    And recibí un email de verificación con un token válido
    When hago clic en el enlace de verificación
    And el token no ha expirado (menos de 24 horas)
    Then mi cuenta cambia a estado "ACTIVO"
    And el token de verificación se invalida
    And soy redirigido a la página de login
    And veo el mensaje "¡Cuenta verificada! Ya puedes iniciar sesión"
```

### 14.2 Criterios Secundarios

#### CA-005: Validación de contraseña segura

```gherkin
  @validacion @seguridad
  Scenario Outline: Validación de requisitos de contraseña
    Given que estoy en el formulario de registro
    When ingreso la contraseña "<password>"
    Then el indicador de fortaleza muestra "<fortaleza>"
    And el mensaje de error es "<mensaje>"

    Examples:
      | password      | fortaleza | mensaje                                    |
      | 123           | Débil     | La contraseña debe tener mínimo 8 caracteres |
      | password      | Débil     | Debe contener al menos una mayúscula       |
      | Password      | Media     | Debe contener al menos un número           |
      | Password1     | Fuerte    | (ninguno)                                  |
      | P@ssw0rd123!  | Muy fuerte| (ninguno)                                  |
```

#### CA-006: Token expirado

```gherkin
  @verificacion @expiracion
  Scenario: Token de verificación expirado
    Given que tengo una cuenta con estado "PENDIENTE"
    And el token fue generado hace más de 24 horas
    When hago clic en el enlace de verificación
    Then el sistema muestra "El enlace de verificación ha expirado"
    And el sistema ofrece "Reenviar email de verificación"
    And mi cuenta permanece en estado "PENDIENTE"
```

#### CA-007: Rate limiting

```gherkin
  @seguridad @rate-limit
  Scenario: Bloqueo por exceso de intentos
    Given que mi IP ha realizado 5 intentos de registro en la última hora
    When intento realizar un nuevo registro
    Then el sistema muestra "Demasiados intentos. Por favor espera 1 hora"
    And no se procesa la solicitud
    And se registra el intento bloqueado en el log de seguridad
```

---

## 15. 🔗 Casos de Uso Asociados

### 15.1 Diagrama de Relaciones

```mermaid
flowchart TB
    CU001[["CU-001\nRegistro Jugador"]]
    
    CU002[["CU-002\nRegistro Equipo"]]
    CU003[["CU-003\nInscripción Torneo"]]
    CU_LOGIN[["CU-010\nIniciar Sesión"]]
    CU_RECOVERY[["CU-011\nRecuperar Contraseña"]]
    CU_PROFILE[["CU-012\nEditar Perfil"]]
    
    CU001 -->|"precede"| CU002
    CU001 -->|"precede"| CU_LOGIN
    CU001 -.->|"relacionado"| CU_RECOVERY
    CU_LOGIN -->|"precede"| CU002
    CU_LOGIN -->|"precede"| CU003
    CU_LOGIN -->|"precede"| CU_PROFILE
    
    style CU001 fill:#4CAF50,color:#fff
```

### 15.2 Matriz de Dependencias

| Caso de Uso | Relación | Descripción |
|-------------|----------|-------------|
| **CU-002** Registro de Equipo | Siguiente | Requiere jugador registrado y verificado |
| **CU-003** Inscripción a Torneo | Indirecta | Requiere equipo (que requiere jugador) |
| **CU-010** Iniciar Sesión | Siguiente | Disponible después de verificación |
| **CU-011** Recuperar Contraseña | Alternativo | Si usuario olvida credenciales |
| **CU-012** Editar Perfil | Posterior | Modificar datos después de registro |

---

## 16. 📚 Glosario de Términos

| Término | Definición | Contexto |
|---------|------------|----------|
| **Jugador** | Persona física registrada en el sistema que puede participar en equipos y torneos | Entidad principal del sistema |
| **Verificación** | Proceso de confirmación de propiedad del email mediante token | Seguridad de cuenta |
| **Token** | Cadena única y aleatoria (UUID) usada para verificación | Autenticación |
| **Hash** | Función criptográfica unidireccional aplicada a contraseñas | Seguridad |
| **bcrypt** | Algoritmo de hashing para contraseñas con salt incorporado | Implementación |
| **PENDIENTE** | Estado inicial de cuenta antes de verificar email | Estado de cuenta |
| **ACTIVO** | Estado de cuenta después de verificación exitosa | Estado de cuenta |
| **Rate Limiting** | Límite de intentos por IP para prevenir abuso | Seguridad |
| **CSRF** | Cross-Site Request Forgery, ataque que se previene con tokens | Seguridad |
| **Categoría de Edad** | Clasificación automática (Infantil, Juvenil, Adulto, Veterano) | Regla de negocio |

---

## 17. 🛠️ Notas de Implementación

### 17.1 Tecnologías Sugeridas

| Componente | Tecnología | Justificación |
|------------|------------|---------------|
| Frontend | React + TypeScript | SPA con tipado fuerte |
| Validación cliente | Zod / Yup | Schema validation |
| Backend | Node.js + Express | API REST |
| Base de datos | PostgreSQL | Relacional, ACID |
| ORM | Prisma | Type-safe queries |
| Email | SendGrid / AWS SES | Deliverability |
| Cache | Redis | Rate limiting, sesiones |
| Hash | bcrypt | Estándar industria |

### 17.2 Consideraciones de Desarrollo

```typescript
// Ejemplo de schema de validación con Zod
const registroSchema = z.object({
  nombre: z.string().min(2).max(50).regex(/^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$/),
  apellido_paterno: z.string().min(2).max(50),
  apellido_materno: z.string().min(2).max(50),
  fecha_nacimiento: z.date().max(new Date()),
  genero: z.enum(['MASCULINO', 'FEMENINO']),
  email: z.string().email(),
  telefono: z.string().regex(/^\d{10}$/),
  password: z.string().min(8).regex(/[A-Z]/).regex(/\d/),
  terminos: z.literal(true),
});
```

### 17.3 Endpoints de API

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/v1/jugadores` | Crear nuevo jugador |
| GET | `/api/v1/verificar/:token` | Verificar cuenta |
| POST | `/api/v1/verificar/reenviar` | Reenviar email verificación |
| GET | `/api/v1/jugadores/:id` | Obtener perfil (autenticado) |

### 17.4 Modelo de Datos

```sql
CREATE TABLE jugadores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(50) NOT NULL,
    apellido_paterno VARCHAR(50) NOT NULL,
    apellido_materno VARCHAR(50) NOT NULL,
    fecha_nacimiento DATE NOT NULL,
    genero VARCHAR(10) NOT NULL CHECK (genero IN ('MASCULINO', 'FEMENINO')),
    email VARCHAR(255) UNIQUE NOT NULL,
    telefono VARCHAR(10) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    verification_token UUID,
    estado VARCHAR(20) DEFAULT 'PENDIENTE',
    categoria_edad VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    verified_at TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_jugadores_email ON jugadores(email);
CREATE INDEX idx_jugadores_estado ON jugadores(estado);
```

---

## 18. 🔀 Relación con Otros Requerimientos

### 18.1 Matriz de Trazabilidad

| Este CU | Relación | Otro Elemento | Descripción |
|---------|----------|---------------|-------------|
| CU-001 | Implementa | RF-001 | Requerimiento funcional de registro |
| CU-001 | Aplica | RN-001-01 | Email debe ser único |
| CU-001 | Aplica | RN-001-02 | Edad mínima 6 años |
| CU-001 | Aplica | RN-001-03 | Verificación obligatoria |
| CU-001 | Aplica | RN-001-04 | Una cuenta por jugador |
| CU-001 | Usa | DG-003 | Entidad JUGADOR del modelo ER |
| CU-001 | Precede | CU-002 | Registro de equipo |

### 18.2 Impacto en Otros Componentes

| Componente | Impacto | Descripción |
|------------|---------|-------------|
| Módulo Equipos | Alto | Depende de jugadores registrados |
| Módulo Torneos | Medio | Requiere jugadores para inscripción |
| Reportes | Bajo | Nuevos registros en estadísticas |
| Notificaciones | Medio | Templates de email de verificación |

---

## 19. 📎 Trazabilidad

| Elemento | Referencia | Enlace |
|----------|------------|--------|
| Requerimiento Funcional | RF-001 | [Ver RF-001](../03-requerimientos/RF-001-registro-jugadores.md) |
| Reglas de Negocio | RN-001-XX | [Ver Reglas de Jugadores](../04-reglas-negocio/reglas-negocio.md#1-reglas-de-jugadores-rn-001-xx) |
| Diagrama ER | Entidad JUGADOR | [Ver Diagrama ER](../05-diagramas/DG-003-entidad-relacion.md) |
| Diagrama de Flujo | Proceso de Inscripción | [Ver DG-002](../05-diagramas/DG-002-flujo-inscripcion.md) |
| Glosario General | Términos del sistema | [Ver Glosario](../02-glosario/glosario.md) |
| Visión del Proyecto | Alcance y objetivos | [Ver Visión](../01-vision/vision-general.md) |

### Documentos Relacionados

| Documento | Descripción | Enlace |
|-----------|-------------|--------|
| CU-002 | Registro de Equipo (siguiente) | [Ver CU-002](./CU-002-registro-equipo.md) |
| Índice de CU | Lista completa | [Ver índice](./README.md) |
| README Principal | Documentación del proyecto | [Ver README](../../README.md) |

---

## 20. 🖼️ Mockups de Interfaz

### 20.1 Formulario de Registro (Desktop)

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🏈 GESTDEPORT                                    [Iniciar Sesión]      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│                        CREAR CUENTA DE JUGADOR                          │
│                                                                          │
│  ╔═══════════════════════════════════════════════════════════════════╗  │
│  ║  📋 DATOS PERSONALES                                               ║  │
│  ╠═══════════════════════════════════════════════════════════════════╣  │
│  ║                                                                    ║  │
│  ║  Nombre(s) *                                                       ║  │
│  ║  ┌──────────────────────────────────────────────────────────────┐ ║  │
│  ║  │ Juan Carlos                                            ✓     │ ║  │
│  ║  └──────────────────────────────────────────────────────────────┘ ║  │
│  ║                                                                    ║  │
│  ║  Apellido Paterno *                    Apellido Materno *         ║  │
│  ║  ┌────────────────────────────────┐   ┌────────────────────────┐ ║  │
│  ║  │ Pérez                      ✓   │   │ García              ✓  │ ║  │
│  ║  └────────────────────────────────┘   └────────────────────────┘ ║  │
│  ║                                                                    ║  │
│  ║  Fecha de Nacimiento *                 Género *                   ║  │
│  ║  ┌────────────────────────────────┐   ┌────────────────────────┐ ║  │
│  ║  │ 15/05/1990               📅    │   │ Masculino          ▼   │ ║  │
│  ║  └────────────────────────────────┘   └────────────────────────┘ ║  │
│  ║  ✓ Edad: 35 años (Categoría: Adulto)                              ║  │
│  ║                                                                    ║  │
│  ╚═══════════════════════════════════════════════════════════════════╝  │
│                                                                          │
│  ╔═══════════════════════════════════════════════════════════════════╗  │
│  ║  📧 DATOS DE CONTACTO                                              ║  │
│  ╠═══════════════════════════════════════════════════════════════════╣  │
│  ║                                                                    ║  │
│  ║  Correo Electrónico *                                              ║  │
│  ║  ┌──────────────────────────────────────────────────────────────┐ ║  │
│  ║  │ juan.perez@email.com                                   ✓     │ ║  │
│  ║  └──────────────────────────────────────────────────────────────┘ ║  │
│  ║  ℹ️ Recibirás un email para verificar tu cuenta                    ║  │
│  ║                                                                    ║  │
│  ║  Teléfono *                                                        ║  │
│  ║  ┌──────────────────────────────────────────────────────────────┐ ║  │
│  ║  │ 55 1234 5678                                           ✓     │ ║  │
│  ║  └──────────────────────────────────────────────────────────────┘ ║  │
│  ║                                                                    ║  │
│  ╚═══════════════════════════════════════════════════════════════════╝  │
│                                                                          │
│  ╔═══════════════════════════════════════════════════════════════════╗  │
│  ║  🔐 SEGURIDAD                                                      ║  │
│  ╠═══════════════════════════════════════════════════════════════════╣  │
│  ║                                                                    ║  │
│  ║  Contraseña *                                                      ║  │
│  ║  ┌──────────────────────────────────────────────────────────────┐ ║  │
│  ║  │ ••••••••••••                                           👁️    │ ║  │
│  ║  └──────────────────────────────────────────────────────────────┘ ║  │
│  ║  Fortaleza: [████████████████░░░░░░░░] Fuerte                     ║  │
│  ║  ✓ Mínimo 8 caracteres                                            ║  │
│  ║  ✓ Al menos una mayúscula                                         ║  │
│  ║  ✓ Al menos un número                                             ║  │
│  ║                                                                    ║  │
│  ║  Confirmar Contraseña *                                           ║  │
│  ║  ┌──────────────────────────────────────────────────────────────┐ ║  │
│  ║  │ ••••••••••••                                           👁️    │ ║  │
│  ║  └──────────────────────────────────────────────────────────────┘ ║  │
│  ║  ✓ Las contraseñas coinciden                                      ║  │
│  ║                                                                    ║  │
│  ╚═══════════════════════════════════════════════════════════════════╝  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │ ☑️ Acepto los [Términos y Condiciones] y el [Aviso de Privacidad] │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│             ┌─────────────────────────────────────────────┐             │
│             │             CREAR MI CUENTA                  │             │
│             └─────────────────────────────────────────────┘             │
│                                                                          │
│                    ¿Ya tienes cuenta? [Inicia sesión]                   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 20.2 Mensaje de Confirmación

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                          │
│                          ┌─────────────────┐                            │
│                          │       ✉️         │                            │
│                          │    📧 EMAIL     │                            │
│                          └─────────────────┘                            │
│                                                                          │
│                      ¡CUENTA CREADA EXITOSAMENTE!                       │
│                                                                          │
│           Hemos enviado un email de verificación a:                     │
│                                                                          │
│                     📧 juan.perez@email.com                             │
│                                                                          │
│        Por favor revisa tu bandeja de entrada (y spam) y haz            │
│        clic en el enlace de verificación para activar tu cuenta.        │
│                                                                          │
│                   El enlace expira en 24 horas.                         │
│                                                                          │
│                 ┌─────────────────────────────┐                         │
│                 │   REENVIAR VERIFICACIÓN     │                         │
│                 └─────────────────────────────┘                         │
│                                                                          │
│                       [Volver al inicio]                                │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Fin del Documento

---

| Metadata | Valor |
|----------|-------|
| **Documento** | CU-001-registro-jugador.md |
| **Versión** | v1.0.0-beta |
| **Generado** | 26/02/2026 |
| **Palabras** | ~4,500 |
| **Última revisión** | Pendiente |
