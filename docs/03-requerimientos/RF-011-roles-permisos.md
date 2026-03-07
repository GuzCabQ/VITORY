# RF-011: Roles, Permisos y Control de Acceso

---

## Índice del Documento

- [1. Información General](#1-información-general)
- [2. Definición de Roles](#2-definición-de-roles)
- [3. Alta de Usuarios por Módulo](#3-alta-de-usuarios-por-módulo)
- [4. Permisos por Módulo](#4-permisos-por-módulo)
- [5. Matriz Completa de Permisos](#5-matriz-completa-de-permisos)
- [6. Flujo de Login y Recuperación de Contraseña](#6-flujo-de-login-y-recuperación-de-contraseña)
- [7. Reglas de Negocio de Acceso](#7-reglas-de-negocio-de-acceso)
- [8. Especificaciones Técnicas](#8-especificaciones-técnicas)

---

## 1. Información General

| Campo | Valor |
|-------|-------|
| **Documento** | RF-011 |
| **Nombre** | Roles, Permisos y Control de Acceso |
| **Versión** | v1.0.0 |
| **Fecha** | 07/03/2026 |
| **Plataformas** | Web Admin, Web Operación, APK Móvil |
| **Depende de** | RF-001, RF-002, RF-004, ET-007 |

---

## 2. Definición de Roles

El sistema cuenta con **8 roles** distribuidos entre las 3 plataformas.

### 2.1 Resumen de Roles

| ID | Rol | Plataforma | Descripción | ¿Cómo se da de alta? |
|----|-----|-----------|-------------|----------------------|
| R-01 | `SUPER_ADMIN` | Web Admin | Control total del sistema SaaS | Seed inicial / creación interna |
| R-02 | `ORG_ADMIN` | Web Operación | Administrador de la organización cliente | Creado por SUPER_ADMIN |
| R-03 | `ORG_OPERADOR` | Web Operación | Staff operativo con acceso de gestión | Creado por ORG_ADMIN |
| R-04 | `ORG_CONSULTOR` | Web Operación | Solo lectura: reportes y clasificaciones | Creado por ORG_ADMIN |
| R-05 | `CAPITAN` | APK Móvil | Jugador que crea y gestiona su equipo | Auto-registro + crea equipo |
| R-06 | `JUGADOR` | APK Móvil | Participante activo en torneos | Auto-registro en APK |
| R-07 | `ARBITRO` | APK Móvil | Árbitro que registra resultados | Auto-registro + solicitud de certificación |
| R-08 | `PUBLICO` | Web Operación | Visitante sin sesión (vista pública) | Sin registro |

### 2.2 Jerarquía de Roles

```
SUPER_ADMIN
    │
    └──▶ ORG_ADMIN (por organización)
              │
              ├──▶ ORG_OPERADOR
              └──▶ ORG_CONSULTOR

Auto-registro (APK):
    JUGADOR ──▶ CAPITAN (al crear equipo)
    JUGADOR ──▶ ARBITRO (al completar solicitud de certificación)
```

> **Nota:** Un mismo usuario puede tener rol `CAPITAN` y `JUGADOR` si es capitán de su equipo y también participa como jugador. No puede ser `ARBITRO` y `CAPITAN/JUGADOR` al mismo tiempo (conflicto de interés).

---

## 3. Alta de Usuarios por Módulo

### 3.1 Web Administrador — Alta de SUPER_ADMIN

El `SUPER_ADMIN` no se registra a través de ningún formulario público. Se crea mediante:

**Proceso:**
```
1. Script de seed al inicializar el sistema
2. Solo puede existir 1-3 cuentas SUPER_ADMIN máximo
3. El SUPER_ADMIN puede crear otros SUPER_ADMIN desde el panel
4. Requiere MFA (autenticación de dos factores) obligatorio
```

**Campos requeridos para seed/creación:**
| Campo | Descripción |
|-------|-------------|
| Nombre completo | Nombre del administrador |
| Email corporativo | Email del sistema (no público) |
| Contraseña temporal | Sistema genera contraseña temporal segura |
| MFA | Configuración obligatoria en primer login |

---

### 3.2 Web Operación — Alta de ORG_ADMIN

El `ORG_ADMIN` es creado por el `SUPER_ADMIN` al dar de alta una organización con membresía activa.

**Proceso de alta:**
```
SUPER_ADMIN en Web Admin:
  1. Registra organización (nombre, datos, plan de membresía)
  2. Confirma pago
  3. Ingresa email del administrador de la organización
  4. Sistema crea cuenta con contraseña temporal
  5. Sistema envía email de bienvenida con:
     - URL de acceso a Web Operación
     - Email de usuario
     - Contraseña temporal (válida 48 horas)
     - Instrucciones de primer login

ORG_ADMIN (primer login):
  1. Accede con contraseña temporal
  2. Sistema obliga cambio de contraseña
  3. Completa perfil de la organización
  4. Puede comenzar a operar
```

**Datos del ORG_ADMIN:**
| Campo | Requerido | Descripción |
|-------|:---------:|-------------|
| Nombre completo | ✅ | Nombre del administrador |
| Email | ✅ | Email corporativo o personal |
| Teléfono | ✅ | Contacto directo |
| Nombre de organización | ✅ | Nombre de la liga/organización |
| Logo | ❌ | Logo de la organización |

---

### 3.3 Web Operación — Alta de ORG_OPERADOR y ORG_CONSULTOR

El `ORG_ADMIN` puede crear usuarios adicionales dentro de su organización.

**Proceso de alta:**
```
ORG_ADMIN en Web Operación > Usuarios:
  1. Clic en "Agregar usuario"
  2. Ingresa email del nuevo usuario
  3. Selecciona rol: OPERADOR o CONSULTOR
  4. Opcionalmente configura módulos específicos accesibles
  5. Sistema envía invitación por email con link de activación (24 horas)
  6. El usuario activa cuenta y crea su contraseña
```

**Límites de usuarios por plan:**
| Plan | ORG_ADMIN | ORG_OPERADOR | ORG_CONSULTOR |
|------|:---------:|:------------:|:-------------:|
| Mensual | 1 | 2 | 2 |
| Semestral | 1 | 5 | 5 |
| Anual | 1 | Ilimitado | Ilimitado |

---

### 3.4 APK Móvil — Auto-registro de JUGADOR

Cualquier persona puede registrarse como jugador directamente desde la APK.

**Proceso de registro:**
```
APK > Pantalla de inicio > "Registrarme":
  1. Ingresa email
  2. Ingresa contraseña (mínimo 8 chars, mayúscula, número, símbolo)
  3. Confirma contraseña
  4. Acepta Términos y Condiciones
  5. Sistema envía email de verificación
  6. Verifica email (link válido 24 horas)
  7. Completa perfil:
     - Nombre y apellidos
     - Fecha de nacimiento
     - CURP (opcional para torneos que lo requieran)
     - Foto de perfil
     - Posición preferida
     - Información médica (tipo de sangre, alergias, contacto emergencia)
  8. Cuenta activada como JUGADOR
```

**Campos del registro inicial (obligatorios):**
| Campo | Validación |
|-------|-----------|
| Email | Formato válido, único en sistema |
| Contraseña | Mín. 8 chars, 1 mayúscula, 1 número, 1 símbolo |
| Confirmación contraseña | Debe coincidir |
| Términos y condiciones | Aceptación obligatoria |

---

### 3.5 APK Móvil — Promoción a CAPITAN

Un `JUGADOR` se convierte en `CAPITAN` al crear un equipo. No es un registro separado.

**Proceso:**
```
APK > Mis Equipos > "Crear equipo":
  1. Jugador ya autenticado como JUGADOR
  2. Ingresa nombre del equipo
  3. Selecciona categoría principal
  4. Sube logo del equipo (opcional)
  5. Sistema asigna rol CAPITAN al jugador en ese equipo
  6. El jugador ahora tiene rol dual: JUGADOR + CAPITAN
```

**Regla:** Un jugador solo puede ser capitán de un equipo activo a la vez.

---

### 3.6 APK Móvil — Alta de ARBITRO

El proceso es en dos pasos: primero auto-registro como usuario, luego solicitud de certificación como árbitro.

**Paso 1 — Registro base (igual que JUGADOR):**
```
APK > "Registrarme" > Selecciona rol "Árbitro":
  1. Email + contraseña
  2. Verificación de email
  3. Perfil básico (nombre, fecha de nacimiento, foto)
```

**Paso 2 — Solicitud de certificación de árbitro:**
```
APK > Mi perfil > "Solicitar certificación como árbitro":
  1. Sube documento de certificación vigente
  2. Define zonas geográficas de disponibilidad
  3. Registra disponibilidad semanal (mínimo 2 franjas)
  4. Acepta código de conducta de árbitros
  5. Estado: PENDIENTE_REVISION

ORG_OPERADOR/ORG_ADMIN en Web Operación > Árbitros > Solicitudes:
  6. Revisa documentación
  7. Aprueba o rechaza solicitud
  8. Si aprueba: rol cambia a ARBITRO con rango NOVATO
  9. APK notifica al árbitro resultado de solicitud
```

**Restricción:** Un usuario con rol `ARBITRO` no puede ser `CAPITAN` ni `JUGADOR` activo en torneos que arbitra (conflicto de interés).

---

## 4. Permisos por Módulo

### 4.1 Leyenda

| Símbolo | Significado |
|---------|-------------|
| ✅ | Acceso completo (crear, leer, editar, eliminar) |
| 👁️ | Solo lectura |
| ➕ | Puede crear, no eliminar |
| ✏️ | Puede leer y editar, no crear ni eliminar |
| ❌ | Sin acceso |

---

### 4.2 Web Administrador — Permisos de SUPER_ADMIN

| Sección | SUPER_ADMIN |
|---------|:-----------:|
| Organizaciones — CRUD | ✅ |
| Membresías — Crear/modificar planes | ✅ |
| Membresías — Activar/suspender acceso | ✅ |
| Pagos SaaS — Ver y gestionar | ✅ |
| Pagos SaaS — Reembolsos | ✅ |
| Usuarios ORG_ADMIN — Crear/gestionar | ✅ |
| Módulos habilitados por org — Configurar | ✅ |
| Reportes globales | ✅ |
| Logs de actividad | ✅ |
| Configuración del sistema | ✅ |
| Web Operación — Supervisión lectura | 👁️ |

---

### 4.3 Web Operación — Permisos por Rol

| Sección / Acción | ORG_ADMIN | ORG_OPERADOR | ORG_CONSULTOR | PUBLICO |
|-----------------|:---------:|:------------:|:-------------:|:-------:|
| **TORNEOS** | | | | |
| Crear torneo | ✅ | ✅ | ❌ | ❌ |
| Editar torneo | ✅ | ✅ | ❌ | ❌ |
| Eliminar torneo | ✅ | ❌ | ❌ | ❌ |
| Ver torneos (internos) | ✅ | ✅ | ✅ | ❌ |
| Publicar/abrir torneo | ✅ | ✅ | ❌ | ❌ |
| Ver torneos (público) | ✅ | ✅ | ✅ | ✅ |
| **LIGAS** | | | | |
| Crear / editar liga | ✅ | ✅ | ❌ | ❌ |
| Eliminar liga | ✅ | ❌ | ❌ | ❌ |
| Ver ligas | ✅ | ✅ | ✅ | ✅ |
| **HORARIOS Y PARTIDOS** | | | | |
| Programar partido | ✅ | ✅ | ❌ | ❌ |
| Reprogramar partido | ✅ | ✅ | ❌ | ❌ |
| Cancelar partido | ✅ | ❌ | ❌ | ❌ |
| Ver calendario | ✅ | ✅ | ✅ | ✅ |
| Gestionar campos | ✅ | ✅ | ❌ | ❌ |
| **ÁRBITROS** | | | | |
| Ver directorio árbitros | ✅ | ✅ | ✅ | ❌ |
| Aprobar solicitud árbitro | ✅ | ✅ | ❌ | ❌ |
| Rechazar solicitud árbitro | ✅ | ❌ | ❌ | ❌ |
| Asignar árbitro a partido | ✅ | ✅ | ❌ | ❌ |
| Ver evaluaciones árbitros | ✅ | ✅ | ✅ | ❌ |
| Sancionar árbitro | ✅ | ❌ | ❌ | ❌ |
| **EQUIPOS** | | | | |
| Ver equipos inscritos | ✅ | ✅ | ✅ | ❌ |
| Aprobar/rechazar inscripción | ✅ | ✅ | ❌ | ❌ |
| Ver roster de equipo | ✅ | ✅ | ✅ | ❌ |
| Verificar elegibilidad | ✅ | ✅ | ❌ | ❌ |
| **CLASIFICACIONES** | | | | |
| Ver tabla de posiciones | ✅ | ✅ | ✅ | ✅ |
| Publicar clasificación | ✅ | ✅ | ❌ | ❌ |
| Ver estadísticas detalladas | ✅ | ✅ | ✅ | ❌ |
| Estadísticas públicas | ✅ | ✅ | ✅ | ✅ |
| **PAGOS DE INSCRIPCIÓN** | | | | |
| Ver estado de pagos | ✅ | ✅ | ✅ | ❌ |
| Confirmar pago | ✅ | ✅ | ❌ | ❌ |
| Generar reembolso | ✅ | ❌ | ❌ | ❌ |
| Reportes de pagos | ✅ | ✅ | ✅ | ❌ |
| **NOTIFICACIONES** | | | | |
| Enviar notificación push | ✅ | ✅ | ❌ | ❌ |
| Ver historial notificaciones | ✅ | ✅ | ✅ | ❌ |
| **USUARIOS DE ORG** | | | | |
| Crear usuario operador/consultor | ✅ | ❌ | ❌ | ❌ |
| Editar usuario | ✅ | ❌ | ❌ | ❌ |
| Deshabilitar usuario | ✅ | ❌ | ❌ | ❌ |
| Ver usuarios de la organización | ✅ | ✅ | ❌ | ❌ |
| **CONFIGURACIÓN DE ORG** | | | | |
| Editar datos de organización | ✅ | ❌ | ❌ | ❌ |
| Ver datos de organización | ✅ | ✅ | ✅ | ❌ |
| Configurar categorías | ✅ | ✅ | ❌ | ❌ |
| **REPORTES** | | | | |
| Reportes operativos | ✅ | ✅ | ✅ | ❌ |
| Exportar datos | ✅ | ✅ | ✅ | ❌ |

---

### 4.4 APK Móvil — Permisos por Rol

| Sección / Acción | CAPITAN | JUGADOR | ARBITRO |
|----------------|:-------:|:-------:|:-------:|
| **PERFIL** | | | |
| Ver/editar mi perfil | ✅ | ✅ | ✅ |
| Información médica | ✅ | ✅ | ✅ |
| **EQUIPOS** | | | |
| Crear equipo | ✅ | ➕ | ❌ |
| Editar mi equipo | ✅ | ❌ | ❌ |
| Invitar jugadores al equipo | ✅ | ❌ | ❌ |
| Remover jugador del equipo | ✅ | ❌ | ❌ |
| Ver mi equipo | ✅ | ✅ | ❌ |
| Aceptar/rechazar invitación | ✅ | ✅ | ❌ |
| Salir de un equipo | ✅ | ✅ | ❌ |
| **TORNEOS** | | | |
| Ver torneos disponibles | ✅ | ✅ | 👁️ |
| Pre-registrarse a torneo | ✅ | ✅ | ❌ |
| Inscribir equipo a torneo | ✅ | ❌ | ❌ |
| Inscribir equipo a liga | ✅ | ❌ | ❌ |
| Ver mis torneos activos | ✅ | ✅ | ❌ |
| **CALENDARIO** | | | |
| Ver calendario del equipo | ✅ | ✅ | ❌ |
| Ver detalles del partido | ✅ | ✅ | ✅ |
| Ver mis asignaciones | ❌ | ❌ | ✅ |
| **RESULTADOS** | | | |
| Ver resultados de partidos | ✅ | ✅ | ✅ |
| Registrar marcador | ❌ | ❌ | ✅ |
| Confirmar resultado oficial | ❌ | ❌ | ✅ |
| Evaluar árbitro (post-partido) | ✅ | ❌ | ❌ |
| **CLASIFICACIONES** | | | |
| Ver tabla de posiciones | ✅ | ✅ | 👁️ |
| Ver estadísticas de equipo | ✅ | ✅ | 👁️ |
| Ver mis estadísticas | ✅ | ✅ | ❌ |
| **ÁRBITRO** | | | |
| Panel de árbitro | ❌ | ❌ | ✅ |
| Ver certificación y rango | ❌ | ❌ | ✅ |
| Actualizar disponibilidad | ❌ | ❌ | ✅ |
| Ver historial arbitrado | ❌ | ❌ | ✅ |
| **NOTIFICACIONES** | | | |
| Recibir notificaciones push | ✅ | ✅ | ✅ |
| Configurar preferencias | ✅ | ✅ | ✅ |

---

## 5. Matriz Completa de Permisos

### 5.1 Por funcionalidad transversal (todos los módulos)

| Funcionalidad | SUPER_ADMIN | ORG_ADMIN | ORG_OPERADOR | ORG_CONSULTOR | CAPITAN | JUGADOR | ARBITRO | PUBLICO |
|--------------|:-----------:|:---------:|:------------:|:-------------:|:-------:|:-------:|:-------:|:-------:|
| Iniciar sesión | ✅ Web Admin | ✅ Web Op. | ✅ Web Op. | ✅ Web Op. | ✅ APK | ✅ APK | ✅ APK | ❌ |
| Recuperar contraseña | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Ver perfil propio | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Editar perfil propio | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Ver clasificaciones públicas | 👁️ | ✅ | ✅ | ✅ | ✅ | ✅ | 👁️ | ✅ |
| Ver calendario público | 👁️ | ✅ | ✅ | ✅ | ✅ | ✅ | 👁️ | ✅ |

---

## 6. Flujo de Login y Recuperación de Contraseña

### 6.1 Flujo de Login estándar (todos los módulos)

```
┌─────────────────────────────────────────────────────────┐
│                  FLUJO DE LOGIN                          │
└─────────────────────────────────────────────────────────┘

  Usuario ingresa email + contraseña
            │
            ▼
  ¿Email existe en sistema?
     NO ──▶ Error: "Credenciales inválidas" (no revelar si email existe)
     SÍ
            │
            ▼
  ¿Contraseña correcta?
     NO ──▶ Incrementa contador de intentos fallidos
            │
            ├─ Intentos < 5 ──▶ Error: "Credenciales inválidas"
            │                    Mostrar intentos restantes a partir del 3ro
            │
            └─ Intentos = 5 ──▶ Bloqueo temporal 15 minutos
                               Email automático: "Cuenta bloqueada temporalmente"
     SÍ
            │
            ▼
  ¿Cuenta verificada (email)?
     NO ──▶ Error: "Verifica tu email"
            Opción: Reenviar email de verificación
     SÍ
            │
            ▼
  ¿Es primer login (contraseña temporal)?
     SÍ ──▶ Redirigir a "Cambiar contraseña obligatoriamente"
     NO
            │
            ▼
  ¿Rol tiene MFA activo? (solo SUPER_ADMIN)
     SÍ ──▶ Solicitar código TOTP/SMS
     NO
            │
            ▼
  Genera Access Token (JWT, 1 hora)
  Genera Refresh Token (30 días)
  Redirige al dashboard según rol
```

### 6.2 Flujo "Olvidé mi contraseña"

```
┌─────────────────────────────────────────────────────────┐
│           FLUJO RECUPERACIÓN DE CONTRASEÑA               │
└─────────────────────────────────────────────────────────┘

  Usuario hace clic en "¿Olvidaste tu contraseña?"
            │
            ▼
  Ingresa su email
            │
            ▼
  Sistema valida si email existe
  (SIEMPRE muestra: "Si el email existe, recibirás instrucciones")
  [Por seguridad: no confirmar si existe o no]
            │
            ▼
  Si email existe en sistema:
    1. Genera token seguro (32 bytes hex, único)
    2. Token expira en 30 MINUTOS
    3. Solo 1 token activo por cuenta
    4. Envía email con link:
       https://app.gestdeport.com/reset-password?token=xxxx

  Usuario abre link del email
            │
            ▼
  ¿Token válido y no expirado?
     NO ──▶ "Link inválido o expirado. Solicita uno nuevo."
     SÍ
            │
            ▼
  Formulario: Nueva contraseña + Confirmar contraseña
            │
            ▼
  Validaciones:
    - Mínimo 8 caracteres
    - Al menos 1 mayúscula
    - Al menos 1 número
    - Al menos 1 símbolo (!@#$%^&*)
    - No puede ser igual a las últimas 3 contraseñas
            │
            ▼
  Contraseña actualizada
  Token invalidado
  Cierra todas las sesiones activas (seguridad)
  Mensaje: "Contraseña actualizada. Inicia sesión."
  Email de confirmación: "Tu contraseña fue cambiada"
```

### 6.3 Verificación de email al registrarse (APK)

```
┌─────────────────────────────────────────────────────────┐
│           VERIFICACIÓN DE EMAIL (APK)                    │
└─────────────────────────────────────────────────────────┘

  Usuario completa formulario de registro
            │
            ▼
  Sistema crea cuenta con estado: PENDIENTE_VERIFICACION
            │
            ▼
  Envía email con link de verificación:
    - Link válido 24 horas
    - Contiene token único
            │
            ▼
  Usuario hace clic en link
            │
            ▼
  ¿Token válido y no expirado?
     NO ──▶ "Link expirado. Solicitar nuevo email."
            Botón: "Reenviar email de verificación"
     SÍ
            │
            ▼
  Cuenta activada: estado → ACTIVO
  Redirige a completar perfil (nombre, fecha de nacimiento, etc.)
  APK: Inicia sesión automáticamente
```

### 6.4 Primer Login para usuarios invitados (Web Operación)

```
┌─────────────────────────────────────────────────────────┐
│     PRIMER LOGIN - USUARIOS INVITADOS (WEB OPERACIÓN)    │
└─────────────────────────────────────────────────────────┘

  ORG_ADMIN/SUPER_ADMIN crea usuario
            │
            ▼
  Sistema genera:
    - Contraseña temporal (12 chars alfanumérica segura)
    - Link de activación (válido 48 horas)
            │
            ▼
  Email enviado al usuario invitado:
    - Nombre de la organización
    - Su email de acceso
    - Contraseña temporal
    - Link: "Activar cuenta" (directo a cambio de contraseña)
            │
            ▼
  Usuario abre link
            │
            ▼
  ¿Link válido y no expirado?
     NO ──▶ "Link expirado. Contacta al administrador."
     SÍ
            │
            ▼
  Pantalla obligatoria: "Establece tu contraseña"
    - Campo: nueva contraseña
    - Campo: confirmar contraseña
    - Reglas de contraseña visible
            │
            ▼
  Contraseña actualizada
  Flag: primer_login = false
  Redirige al dashboard según su rol
```

### 6.5 Políticas de sesión

| Parámetro | Web Admin | Web Operación | APK Móvil |
|-----------|:---------:|:-------------:|:---------:|
| Access Token | 1 hora | 4 horas | 1 hora |
| Refresh Token | 7 días | 30 días | 90 días |
| Inactividad | 30 min | 2 horas | 7 días |
| Intentos fallidos antes de bloqueo | 5 | 5 | 5 |
| Duración del bloqueo | 30 min | 15 min | 15 min |
| MFA obligatorio | ✅ Sí | ❌ No | ❌ No |
| Sesiones simultáneas | 1 | 3 | 2 |

---

## 7. Reglas de Negocio de Acceso

| ID | Regla |
|----|-------|
| RN-ACC-001 | Un usuario solo puede tener un rol activo por plataforma |
| RN-ACC-002 | El ARBITRO no puede jugar en torneos que arbitra (conflicto de interés) |
| RN-ACC-003 | El CAPITAN sigue siendo JUGADOR en su equipo |
| RN-ACC-004 | Un JUGADOR solo puede ser CAPITAN de 1 equipo activo |
| RN-ACC-005 | La Web Operación solo es accesible si la membresía de la organización está activa |
| RN-ACC-006 | Al suspender membresía, todos los usuarios de ORG quedan sin acceso |
| RN-ACC-007 | El ORG_ADMIN puede delegar permisos específicos a ORG_OPERADOR |
| RN-ACC-008 | El ORG_CONSULTOR nunca puede modificar datos, solo leer |
| RN-ACC-009 | El SUPER_ADMIN puede impersonar a cualquier usuario para soporte (con log de auditoría) |
| RN-ACC-010 | Las contraseñas nunca se almacenan en texto plano (BCrypt cost 12) |
| RN-ACC-011 | Los tokens de reset de contraseña expiran en 30 minutos |
| RN-ACC-012 | Los links de invitación expiran en 48 horas |
| RN-ACC-013 | Los links de verificación de email expiran en 24 horas |
| RN-ACC-014 | No se puede reutilizar las últimas 3 contraseñas |
| RN-ACC-015 | La eliminación de cuenta es lógica (soft delete), nunca física |

---

## 8. Especificaciones Técnicas

### 8.1 Estructura de JWT

```json
{
  "header": {
    "alg": "RS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "user_uuid",
    "email": "usuario@ejemplo.com",
    "rol": "ORG_OPERADOR",
    "org_id": "org_uuid",
    "org_slug": "liga-aguila",
    "modulos": ["torneos", "horarios", "arbitros"],
    "iat": 1741305600,
    "exp": 1741320000
  }
}
```

### 8.2 Endpoints de Autenticación

| Método | Endpoint | Descripción | Roles |
|--------|----------|-------------|-------|
| `POST` | `/auth/register` | Registro de jugador/árbitro | Público |
| `POST` | `/auth/verify-email` | Verificar email con token | Público |
| `POST` | `/auth/resend-verification` | Reenviar email verificación | Público |
| `POST` | `/auth/login` | Iniciar sesión | Público |
| `POST` | `/auth/logout` | Cerrar sesión | Autenticado |
| `POST` | `/auth/refresh` | Renovar Access Token | Autenticado |
| `POST` | `/auth/forgot-password` | Solicitar reset de contraseña | Público |
| `POST` | `/auth/reset-password` | Establecer nueva contraseña | Token válido |
| `POST` | `/auth/change-password` | Cambiar contraseña (autenticado) | Autenticado |
| `GET` | `/auth/me` | Datos del usuario actual | Autenticado |
| `POST` | `/auth/mfa/setup` | Configurar MFA | SUPER_ADMIN |
| `POST` | `/auth/mfa/verify` | Verificar código MFA | SUPER_ADMIN |

### 8.3 Tabla de usuarios en BD

```sql
CREATE TABLE users (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email         VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  rol           user_role NOT NULL,
  org_id        UUID REFERENCES organizations(id),
  estado        user_status DEFAULT 'PENDIENTE_VERIFICACION',
  primer_login  BOOLEAN DEFAULT true,
  mfa_activo    BOOLEAN DEFAULT false,
  mfa_secreto   VARCHAR(255),
  intentos_fallidos INTEGER DEFAULT 0,
  bloqueado_hasta   TIMESTAMP,
  email_verificado  BOOLEAN DEFAULT false,
  ultimo_login      TIMESTAMP,
  created_at    TIMESTAMP DEFAULT NOW(),
  updated_at    TIMESTAMP DEFAULT NOW(),
  deleted_at    TIMESTAMP  -- soft delete
);

CREATE TYPE user_role AS ENUM (
  'SUPER_ADMIN',
  'ORG_ADMIN',
  'ORG_OPERADOR',
  'ORG_CONSULTOR',
  'CAPITAN',
  'JUGADOR',
  'ARBITRO'
);

CREATE TYPE user_status AS ENUM (
  'PENDIENTE_VERIFICACION',
  'ACTIVO',
  'SUSPENDIDO',
  'BLOQUEADO',
  'ELIMINADO'
);
```

---

## Referencias

- [RF-001: Registro de Jugadores](./RF-001-registro-jugadores.md)
- [RF-004: Registro de Árbitros](./RF-004-registro-arbitros.md)
- [ET-007: Módulos y Plataformas](../07-especificaciones-tecnicas/ET-007-modulos-plataforma.md)
- [DG-005: Flujos de Autenticación](../05-diagramas/DG-005-flujos-autenticacion.md)
- [TC-001: Casos de Prueba Autenticación](../08-casos-prueba/TC-001-autenticacion.md)

---

| Metadata | Valor |
|----------|-------|
| **Documento** | RF-011-roles-permisos.md |
| **Versión** | v1.0.0 |
| **Fecha** | 07/03/2026 |
