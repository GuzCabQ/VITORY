# DG-005: Flujos de Autenticación y Alta por Módulo

---

## 1. Mapa General de Autenticación por Módulo

```
┌─────────────────────────────────────────────────────────────────────┐
│                PUNTOS DE ENTRADA AL SISTEMA                         │
│                                                                     │
│  ┌───────────────────┐  ┌──────────────────┐  ┌─────────────────┐  │
│  │   WEB ADMIN       │  │  WEB OPERACIÓN   │  │   APK MÓVIL     │  │
│  │  admin.gestdeport │  │  app.gestdeport  │  │  Android APK    │  │
│  └───────────────────┘  └──────────────────┘  └─────────────────┘  │
│           │                      │                    │             │
│    Seed / Interno          Invitación por email  Auto-registro      │
│           │                      │                    │             │
│      SUPER_ADMIN          ORG_ADMIN               JUGADOR           │
│                           ORG_OPERADOR             CAPITAN          │
│                           ORG_CONSULTOR             ARBITRO         │
│                                                                     │
│                    API REST compartida                              │
│                   /auth/* endpoints                                 │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Flujo: Auto-registro APK (JUGADOR / ARBITRO)

```mermaid
flowchart TD
    A([Usuario descarga APK]) --> B[Pantalla de inicio]
    B --> C{¿Tiene cuenta?}
    C -->|Sí| D[Login]
    C -->|No| E[Registrarme]

    E --> F[Selecciona rol\nJugador o Árbitro]
    F --> G[Formulario:\nEmail + Contraseña\n+ Confirmar contraseña]
    G --> H[Acepta Términos\ny Condiciones]
    H --> I{Validaciones}

    I -->|Error| J[Muestra errores\nen formulario]
    J --> G

    I -->|OK| K[Crea cuenta\nEstado: PENDIENTE_VERIFICACION]
    K --> L[Envía email\nde verificación\nválido 24 horas]
    L --> M[Pantalla: Verifica tu email]
    M --> N{¿Hizo clic en link?}
    N -->|No - después de 24h| O[Link expirado]
    O --> P[Botón: Reenviar email]
    P --> L

    N -->|Sí| Q[Cuenta ACTIVA]
    Q --> R[Completa perfil:\nNombre, fecha nacimiento,\nfoto, posición]
    R --> S{¿Rol es ARBITRO?}
    S -->|Sí| T[Solicitar certificación\nde árbitro]
    T --> U[Sube documento\nDefine zonas y disponibilidad]
    U --> V[Estado: PENDIENTE_REVISION]
    V --> W[Espera aprobación\nde Web Operación]
    S -->|No - JUGADOR| X([Dashboard JUGADOR])
    W -->|Aprobado| Y([Dashboard ÁRBITRO])
    W -->|Rechazado| Z[Notificación + puede\nreenviar con correcciones]
```

---

## 3. Flujo: Invitación Web Operación (ORG_ADMIN / OPERADOR / CONSULTOR)

```mermaid
sequenceDiagram
    actor SA as Super Admin (Web Admin)
    actor OA as Org Admin (Web Operación)
    participant SYS as Sistema
    participant EMAIL as SendGrid Email
    actor NW as Nuevo Usuario

    Note over SA,SYS: Alta de ORG_ADMIN (por SUPER_ADMIN)

    SA->>SYS: Crea organización + plan membresía
    SA->>SYS: Registra pago
    SA->>SYS: Ingresa email del ORG_ADMIN
    SYS->>SYS: Genera contraseña temporal segura
    SYS->>SYS: Genera link de activación (48h)
    SYS->>EMAIL: Envía email bienvenida
    EMAIL->>NW: Email con credenciales + link

    NW->>SYS: Abre link de activación
    SYS->>SYS: Valida token (¿válido? ¿no expirado?)
    SYS->>NW: Pantalla: Establece tu contraseña
    NW->>SYS: Ingresa nueva contraseña
    SYS->>SYS: Actualiza contraseña\nprimer_login = false
    SYS->>NW: Redirige a dashboard ORG_ADMIN

    Note over OA,NW: Alta de ORG_OPERADOR/CONSULTOR (por ORG_ADMIN)

    OA->>SYS: Usuarios > Agregar usuario
    OA->>SYS: Ingresa email + selecciona rol
    OA->>SYS: Configura módulos accesibles (opcional)
    SYS->>EMAIL: Envía invitación (link 48h)
    EMAIL->>NW: Email de invitación
    NW->>SYS: Abre link + establece contraseña
    SYS->>NW: Dashboard según rol asignado
```

---

## 4. Flujo: Login estándar (todos los módulos)

```mermaid
flowchart TD
    A([Usuario accede a plataforma]) --> B[Pantalla de Login\nEmail + Contraseña]
    B --> C[Envía credenciales]
    C --> D{¿Email existe?}
    D -->|No| E[Error: Credenciales inválidas\nno revelar si existe o no]
    E --> B

    D -->|Sí| F{¿Contraseña correcta?}
    F -->|No| G[Incrementa intentos fallidos]
    G --> H{¿Intentos >= 5?}
    H -->|No| I[Error: Credenciales inválidas\nMostrar intentos restantes desde 3ro]
    I --> B
    H -->|Sí| J[Bloqueo temporal\nWeb Admin: 30 min\nOtros: 15 min]
    J --> K[Email: Cuenta bloqueada temporalmente]
    K --> L([Esperar tiempo de bloqueo])

    F -->|Sí| M[Resetea contador\nde intentos fallidos]
    M --> N{¿Email verificado?}
    N -->|No| O[Error: Verifica tu email\nOpción: Reenviar verificación]
    O --> B

    N -->|Sí| P{¿Primer login\ncontraseña temporal?}
    P -->|Sí| Q[Pantalla obligatoria:\nCambiar contraseña]
    Q --> B

    P -->|No| R{¿Requiere MFA?\nSolo SUPER_ADMIN}
    R -->|Sí| S[Solicitar código TOTP]
    S --> T{¿Código correcto?}
    T -->|No| U[Error: Código inválido\nReintentar]
    U --> S
    T -->|Sí| V
    R -->|No| V[Generar tokens\nJWT Access + Refresh]

    V --> W{Redirigir según rol}
    W -->|SUPER_ADMIN| X([Dashboard Web Admin])
    W -->|ORG_ADMIN/OPERADOR/CONSULTOR| Y([Dashboard Web Operación])
    W -->|JUGADOR/CAPITAN| Z([Dashboard APK])
    W -->|ARBITRO| AA([Panel Árbitro APK])
```

---

## 5. Flujo: Recuperación de contraseña

```mermaid
flowchart TD
    A([Login > ¿Olvidaste tu contraseña?]) --> B[Ingresa tu email]
    B --> C[POST /auth/forgot-password]
    C --> D{¿Email existe\nen sistema?}

    D -->|Siempre mostrar:| E["Si el correo existe, recibirás instrucciones\npor seguridad no se confirma si existe"]

    D -->|Existe internamente| F[Genera token reset\n32 bytes hex, único\nexpira en 30 MINUTOS]
    F --> G[Invalida tokens\nanteriores del usuario]
    G --> H[Email con link:\n/reset-password?token=xxx]

    D -->|No existe internamente| I[No hace nada internamente\npero muestra mismo mensaje]

    E --> J{¿Recibió email?}
    J -->|No| K[Revisar spam\nEsperar 2 min\nReintentar]
    K --> B

    J -->|Sí - hace clic en link| L{¿Token válido\ny no expirado?}
    L -->|No - expirado| M[Pantalla: Link inválido\nBotón: Solicitar nuevo link]
    M --> B

    L -->|Sí| N[Formulario:\nNueva contraseña\n+ Confirmar]
    N --> O{Validaciones:\n8+ chars, mayúscula,\nnúmero, símbolo}
    O -->|Error| P[Muestra requisitos\nno cumplidos]
    P --> N

    O -->|OK| Q{¿Es igual a\núltimas 3 contraseñas?}
    Q -->|Sí| R[Error: No puedes reutilizar\ncontraseñas anteriores]
    R --> N

    Q -->|No| S[Actualiza contraseña\ncifrada con BCrypt]
    S --> T[Invalida token de reset]
    T --> U[Cierra todas las sesiones\nactivas del usuario]
    U --> V[Email confirmación:\nTu contraseña fue cambiada]
    V --> W([Ir a Login])
```

---

## 6. Flujo: Alta de árbitro (certificación)

```mermaid
sequenceDiagram
    actor U as Usuario APK
    participant APK as App Móvil
    participant API as API REST
    participant WO as Web Operación
    actor OP as Operador/Org Admin

    U->>APK: Mi perfil > "Ser árbitro"
    APK->>U: Formulario de solicitud
    U->>APK: Sube certificación
    U->>APK: Define zonas geográficas
    U->>APK: Registra disponibilidad semanal (mín. 2 franjas)
    U->>APK: Acepta código de conducta
    APK->>API: POST /arbitros/solicitud
    API->>API: Valida documentos y datos
    API-->>APK: Solicitud recibida, estado: PENDIENTE_REVISION
    APK->>U: Notificación: "Solicitud enviada. Revisión en 72h."

    OP->>WO: Árbitros > Solicitudes pendientes
    WO->>API: GET /arbitros/solicitudes
    OP->>WO: Revisa documentación del candidato

    alt Aprobado
        OP->>WO: Aprobar solicitud
        WO->>API: PUT /arbitros/solicitudes/:id/aprobar
        API->>API: Cambia rol a ARBITRO\nAsigna rango NOVATO
        API-->>APK: Push: "¡Solicitud aprobada! Ya eres árbitro."
    else Rechazado
        OP->>WO: Rechazar + motivo
        WO->>API: PUT /arbitros/solicitudes/:id/rechazar
        API-->>APK: Push: "Solicitud rechazada: [motivo]"
        APK->>U: Puede corregir y reenviar solicitud
    end
```

---

## 7. Flujo: Convivencia de sesiones por rol

```mermaid
flowchart LR
    subgraph SESION["Gestión de Sesión"]
        AT[Access Token\nJWT corto plazo]
        RT[Refresh Token\nlargo plazo]
    end

    subgraph VALIDACION["Validación por petición"]
        REQ[Petición al API\nAuthorization: Bearer token]
        VAL{¿Token válido?}
        EXP{¿Expirado?}
        ROL{¿Tiene permiso\npara esta acción?}
    end

    subgraph RESPUESTA["Respuesta"]
        OK[200 OK\nRecurso retornado]
        R401[401 Unauthorized\nInicia sesión]
        R403[403 Forbidden\nSin permisos]
        R_REF[Renovar con\nRefresh Token]
    end

    REQ --> VAL
    VAL -->|Inválido| R401
    VAL -->|Válido| EXP
    EXP -->|Sí - expirado| R_REF
    R_REF -->|Refresh válido| AT
    AT --> REQ
    R_REF -->|Refresh inválido| R401
    EXP -->|No| ROL
    ROL -->|Sin permiso| R403
    ROL -->|Con permiso| OK
```

---

## 8. Estados de cuenta de usuario

```mermaid
stateDiagram-v2
    [*] --> PENDIENTE_VERIFICACION : Registro completado

    PENDIENTE_VERIFICACION --> ACTIVO : Email verificado
    PENDIENTE_VERIFICACION --> PENDIENTE_VERIFICACION : Reenvío de email

    ACTIVO --> BLOQUEADO : 5 intentos fallidos de login
    BLOQUEADO --> ACTIVO : Tiempo de bloqueo expirado
    BLOQUEADO --> ACTIVO : Admin desbloquea manualmente

    ACTIVO --> SUSPENDIDO : Admin suspende cuenta
    SUSPENDIDO --> ACTIVO : Admin reactiva cuenta

    ACTIVO --> ELIMINADO : Soft delete (usuario o admin)
    SUSPENDIDO --> ELIMINADO : Soft delete

    ELIMINADO --> [*]
```

---

## 9. Matriz de canales de autenticación por plataforma

| Plataforma | URL de acceso | Método de alta | Método de login | MFA |
|-----------|--------------|----------------|-----------------|-----|
| Web Admin | admin.gestdeport.com | Seed interno | Email + Password | ✅ Obligatorio |
| Web Operación | app.gestdeport.com | Invitación por email | Email + Password | ❌ Opcional |
| APK Móvil | Android APK | Auto-registro | Email + Password | ❌ No |
| Web pública | app.gestdeport.com/public | Sin registro | Sin login | ❌ No aplica |

---

## Referencias

- [RF-011: Roles, Permisos y Control de Acceso](../03-requerimientos/RF-011-roles-permisos.md)
- [TC-001: Casos de Prueba Autenticación](../08-casos-prueba/TC-001-autenticacion.md)
- [RF-001: Registro de Jugadores](../03-requerimientos/RF-001-registro-jugadores.md)
- [RF-004: Registro de Árbitros](../03-requerimientos/RF-004-registro-arbitros.md)

---

| Metadata | Valor |
|----------|-------|
| **Documento** | DG-005-flujos-autenticacion.md |
| **Versión** | v1.0.0 |
| **Fecha** | 07/03/2026 |
