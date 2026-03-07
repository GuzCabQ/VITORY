# TC-001: Casos de Prueba - Autenticación y Registro

---

## Índice del Documento

- [1. 📋 Información General](#1--información-general)
- [2. 🔐 Registro de Usuario](#2--registro-de-usuario)
- [3. 🔑 Inicio de Sesión (Login)](#3--inicio-de-sesión-login)
- [4. 🔄 Recuperación de Contraseña](#4--recuperación-de-contraseña)
- [5. 🔒 Cambio de Contraseña](#5--cambio-de-contraseña)
- [6. 🚫 Bloqueo de Cuenta](#6--bloqueo-de-cuenta)
- [7. ✉️ Verificación de Email](#7--verificación-de-email)
- [8. 📊 Matriz de Cobertura](#8--matriz-de-cobertura)

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **Documento** | TC-001 |
| **Módulo** | Autenticación |
| **RF Relacionado** | [RF-001](../03-requerimientos/RF-001-registro-jugadores.md) |
| **Versión** | v1.0.0 |
| **Fecha** | 26/02/2026 |

### 1.1 Alcance de Pruebas

| Funcionalidad | Incluida | Prioridad |
|---------------|----------|-----------|
| Registro de usuario | ✅ | Alta |
| Login | ✅ | Alta |
| Recuperar contraseña | ✅ | Alta |
| Cambio de contraseña | ✅ | Media |
| Bloqueo por intentos | ✅ | Alta |
| Verificación de email | ✅ | Alta |
| Logout | ✅ | Media |

---

## 2. 🔐 Registro de Usuario

### 2.1 Validación de Nombre

| ID | Escenario | Datos de Entrada | Resultado Esperado | Mensaje |
|----|-----------|------------------|--------------------| --------|
| TC-REG-001 | Nombre válido completo | `Juan Pérez García` | ✅ Acepta | - |
| TC-REG-002 | Solo nombre (sin apellido) | `Juan` | ❌ Rechaza | "Ingresa al menos nombre y apellido" |
| TC-REG-003 | Nombre con números | `Juan123 Pérez` | ❌ Rechaza | "El nombre solo puede contener letras" |
| TC-REG-004 | Nombre muy corto | `J P` | ❌ Rechaza | "El nombre debe tener al menos 3 caracteres" |
| TC-REG-005 | Nombre muy largo | `Juan...` (>100 chars) | ❌ Rechaza | "El nombre no puede exceder 100 caracteres" |
| TC-REG-006 | Nombre con acentos | `María José Núñez` | ✅ Acepta | - |
| TC-REG-007 | Nombre con ñ | `Iñaki Peña` | ✅ Acepta | - |
| TC-REG-008 | Nombre vacío | `` | ❌ Rechaza | "El nombre es requerido" |
| TC-REG-009 | Nombre con caracteres especiales | `Juan@ Pérez!` | ❌ Rechaza | "El nombre solo puede contener letras y espacios" |
| TC-REG-010 | Nombre con guion | `María-José López` | ✅ Acepta | - |

### 2.2 Validación de Email

| ID | Escenario | Datos de Entrada | Resultado Esperado | Mensaje |
|----|-----------|------------------|--------------------| --------|
| TC-REG-011 | Email válido | `juan@gmail.com` | ✅ Acepta | - |
| TC-REG-012 | Email sin @ | `juangmail.com` | ❌ Rechaza | "Ingresa un email válido" |
| TC-REG-013 | Email sin dominio | `juan@` | ❌ Rechaza | "Ingresa un email válido" |
| TC-REG-014 | Email sin extensión | `juan@gmail` | ❌ Rechaza | "Ingresa un email válido" |
| TC-REG-015 | Email con espacios | `juan @gmail.com` | ❌ Rechaza | "El email no puede contener espacios" |
| TC-REG-016 | Email ya registrado | `existente@gmail.com` | ❌ Rechaza | "Este email ya está registrado" |
| TC-REG-017 | Email vacío | `` | ❌ Rechaza | "El email es requerido" |
| TC-REG-018 | Email con mayúsculas | `Juan@Gmail.COM` | ✅ Acepta (normalizar) | - |
| TC-REG-019 | Email con + | `juan+test@gmail.com` | ✅ Acepta | - |
| TC-REG-020 | Email con subdominios | `juan@mail.empresa.com` | ✅ Acepta | - |

### 2.3 Validación de Contraseña

| ID | Escenario | Datos de Entrada | Resultado Esperado | Mensaje |
|----|-----------|------------------|--------------------| --------|
| TC-REG-021 | Contraseña válida | `MiPassword123!` | ✅ Acepta | - |
| TC-REG-022 | Contraseña muy corta | `Pass1!` | ❌ Rechaza | "La contraseña debe tener al menos 8 caracteres" |
| TC-REG-023 | Sin mayúscula | `mipassword123!` | ❌ Rechaza | "La contraseña debe incluir al menos una mayúscula" |
| TC-REG-024 | Sin minúscula | `MIPASSWORD123!` | ❌ Rechaza | "La contraseña debe incluir al menos una minúscula" |
| TC-REG-025 | Sin número | `MiPassword!!` | ❌ Rechaza | "La contraseña debe incluir al menos un número" |
| TC-REG-026 | Sin carácter especial | `MiPassword123` | ⚠️ Advertencia | "Recomendamos incluir un carácter especial" |
| TC-REG-027 | Contraseña vacía | `` | ❌ Rechaza | "La contraseña es requerida" |
| TC-REG-028 | Contraseña = email | `juan@gmail.com` | ❌ Rechaza | "La contraseña no puede ser igual al email" |
| TC-REG-029 | Contraseña común | `Password123!` | ⚠️ Advertencia | "Esta contraseña es muy común" |
| TC-REG-030 | Confirmar no coincide | `Pass1` ≠ `Pass2` | ❌ Rechaza | "Las contraseñas no coinciden" |

### 2.4 Validación de Fecha de Nacimiento

| ID | Escenario | Datos de Entrada | Resultado Esperado | Mensaje |
|----|-----------|------------------|--------------------| --------|
| TC-REG-031 | Edad válida (25 años) | `01/01/2001` | ✅ Acepta | - |
| TC-REG-032 | Menor de 8 años | `01/01/2020` | ❌ Rechaza | "Debes tener al menos 8 años para registrarte" |
| TC-REG-033 | Mayor de 80 años | `01/01/1940` | ❌ Rechaza | "La edad máxima permitida es 80 años" |
| TC-REG-034 | Fecha futura | `01/01/2030` | ❌ Rechaza | "La fecha de nacimiento no puede ser futura" |
| TC-REG-035 | Fecha inválida | `31/02/2000` | ❌ Rechaza | "Fecha de nacimiento inválida" |
| TC-REG-036 | Edad mínima exacta (8) | Hace 8 años exactos | ✅ Acepta | - |
| TC-REG-037 | Fecha vacía | `` | ❌ Rechaza | "La fecha de nacimiento es requerida" |
| TC-REG-038 | Formato incorrecto | `2000-13-45` | ❌ Rechaza | "Formato de fecha inválido" |

### 2.5 Validación de Términos y Condiciones

| ID | Escenario | Datos de Entrada | Resultado Esperado | Mensaje |
|----|-----------|------------------|--------------------| --------|
| TC-REG-039 | Acepta términos | ☑️ Marcado | ✅ Acepta | - |
| TC-REG-040 | No acepta términos | ☐ No marcado | ❌ Rechaza | "Debes aceptar los términos y condiciones" |
| TC-REG-041 | Acepta privacidad | ☑️ Marcado | ✅ Acepta | - |
| TC-REG-042 | No acepta privacidad | ☐ No marcado | ❌ Rechaza | "Debes aceptar la política de privacidad" |

---

## 3. 🔑 Inicio de Sesión (Login)

### 3.1 Escenarios de Login Exitoso

| ID | Escenario | Datos de Entrada | Resultado Esperado | Mensaje |
|----|-----------|------------------|--------------------| --------|
| TC-LOG-001 | Login válido | Email + Pass correctos | ✅ Ingresa | "Bienvenido, [Nombre]" |
| TC-LOG-002 | Login con email mayúsculas | `JUAN@GMAIL.COM` | ✅ Ingresa | - |
| TC-LOG-003 | Login con espacios en email | ` juan@gmail.com ` | ✅ Ingresa (trim) | - |
| TC-LOG-004 | Recordar sesión | ☑️ "Recuérdame" | ✅ Token persistente | - |

### 3.2 Escenarios de Login Fallido

| ID | Escenario | Datos de Entrada | Resultado Esperado | Mensaje | Intentos Restantes |
|----|-----------|------------------|--------------------| --------|-------------------|
| TC-LOG-005 | Email no existe | `noexiste@gmail.com` | ❌ Rechaza | "Credenciales incorrectas" | N/A |
| TC-LOG-006 | Contraseña incorrecta (1er intento) | Pass incorrecto | ❌ Rechaza | "Credenciales incorrectas" | 4 |
| TC-LOG-007 | Contraseña incorrecta (2do intento) | Pass incorrecto | ❌ Rechaza | "Credenciales incorrectas. Te quedan 3 intentos" | 3 |
| TC-LOG-008 | Contraseña incorrecta (3er intento) | Pass incorrecto | ❌ Rechaza | "Credenciales incorrectas. Te quedan 2 intentos" | 2 |
| TC-LOG-009 | Contraseña incorrecta (4to intento) | Pass incorrecto | ❌ Rechaza | "Credenciales incorrectas. Te queda 1 intento" | 1 |
| TC-LOG-010 | Contraseña incorrecta (5to intento) | Pass incorrecto | 🔒 Bloqueo | "Cuenta bloqueada por 15 minutos" | 0 |
| TC-LOG-011 | Login con cuenta bloqueada | Cualquiera | 🔒 Rechaza | "Tu cuenta está bloqueada. Intenta en [X] minutos" | - |
| TC-LOG-012 | Email vacío | `` | ❌ Rechaza | "El email es requerido" | - |
| TC-LOG-013 | Contraseña vacía | `` | ❌ Rechaza | "La contraseña es requerida" | - |
| TC-LOG-014 | Cuenta no verificada | Email no verificado | ❌ Rechaza | "Verifica tu email para continuar" | - |
| TC-LOG-015 | Cuenta suspendida | Cuenta suspendida | ❌ Rechaza | "Tu cuenta ha sido suspendida. Contacta soporte" | - |

### 3.3 Configuración de Bloqueo

```yaml
Política de Bloqueo:
  intentos_maximos: 5
  tiempo_bloqueo_inicial: 15 minutos
  tiempo_bloqueo_segundo: 30 minutos
  tiempo_bloqueo_tercero: 60 minutos
  tiempo_bloqueo_permanente: Después de 5 bloqueos en 24h
  
Desbloqueo:
  - Automático después del tiempo de espera
  - Manual por soporte
  - Por recuperación de contraseña exitosa
```

### 3.4 Mensajes de Error Seguros

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🔒 SEGURIDAD: MENSAJES GENÉRICOS                                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ❌ INCORRECTO (revela información):                                    │
│  "El email no existe en nuestro sistema"                               │
│  "La contraseña es incorrecta"                                         │
│                                                                          │
│  ✅ CORRECTO (genérico):                                                │
│  "Credenciales incorrectas"                                            │
│  "No pudimos verificar tus datos"                                      │
│                                                                          │
│  Razón: Evita que atacantes sepan si un email está registrado          │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. 🔄 Recuperación de Contraseña

### 4.1 Solicitud de Recuperación

| ID | Escenario | Datos de Entrada | Resultado Esperado | Mensaje |
|----|-----------|------------------|--------------------| --------|
| TC-REC-001 | Email existente | `juan@gmail.com` | ✅ Envía email | "Si el email existe, recibirás instrucciones" |
| TC-REC-002 | Email no existe | `noexiste@gmail.com` | ✅ Mismo mensaje | "Si el email existe, recibirás instrucciones" |
| TC-REC-003 | Email inválido | `invalid` | ❌ Rechaza | "Ingresa un email válido" |
| TC-REC-004 | Email vacío | `` | ❌ Rechaza | "El email es requerido" |
| TC-REC-005 | Múltiples solicitudes | 3 en 5 min | ⚠️ Rate limit | "Espera unos minutos antes de solicitar otro email" |

### 4.2 Token de Recuperación

| ID | Escenario | Condición | Resultado Esperado | Mensaje |
|----|-----------|-----------|--------------------| --------|
| TC-REC-006 | Token válido | < 1 hora | ✅ Permite cambio | - |
| TC-REC-007 | Token expirado | > 1 hora | ❌ Rechaza | "El enlace ha expirado. Solicita uno nuevo" |
| TC-REC-008 | Token ya usado | Usado antes | ❌ Rechaza | "Este enlace ya fue utilizado" |
| TC-REC-009 | Token inválido | Manipulado | ❌ Rechaza | "Enlace inválido" |
| TC-REC-010 | Token de otra cuenta | Otro usuario | ❌ Rechaza | "Enlace inválido" |

### 4.3 Establecer Nueva Contraseña

| ID | Escenario | Datos de Entrada | Resultado Esperado | Mensaje |
|----|-----------|------------------|--------------------| --------|
| TC-REC-011 | Nueva contraseña válida | `NuevaPass123!` | ✅ Cambia | "Contraseña actualizada correctamente" |
| TC-REC-012 | Nueva = anterior | Misma contraseña | ❌ Rechaza | "La nueva contraseña debe ser diferente" |
| TC-REC-013 | No cumple requisitos | `weak` | ❌ Rechaza | "La contraseña no cumple los requisitos" |
| TC-REC-014 | Confirmación no coincide | Pass1 ≠ Pass2 | ❌ Rechaza | "Las contraseñas no coinciden" |

---

## 5. 🔒 Cambio de Contraseña

### 5.1 Cambio desde Perfil (Autenticado)

| ID | Escenario | Datos de Entrada | Resultado Esperado | Mensaje |
|----|-----------|------------------|--------------------| --------|
| TC-CHG-001 | Cambio exitoso | Actual + Nueva válida | ✅ Cambia | "Contraseña actualizada" |
| TC-CHG-002 | Contraseña actual incorrecta | Actual incorrecta | ❌ Rechaza | "La contraseña actual es incorrecta" |
| TC-CHG-003 | Nueva = actual | Misma contraseña | ❌ Rechaza | "La nueva contraseña debe ser diferente" |
| TC-CHG-004 | Nueva muy reciente | Usada hace < 90 días | ⚠️ Advertencia | "Esta contraseña fue usada recientemente" |
| TC-CHG-005 | Sesión expirada | Token expirado | ❌ Rechaza | "Sesión expirada. Inicia sesión nuevamente" |

### 5.2 Historial de Contraseñas

```yaml
Política de Historial:
  contraseñas_recordadas: 5
  mensaje_repetida: "No puedes reutilizar las últimas 5 contraseñas"
  cambio_minimo: 24 horas entre cambios
```

---

## 6. 🚫 Bloqueo de Cuenta

### 6.1 Escenarios de Bloqueo

| ID | Escenario | Condición | Duración | Mensaje |
|----|-----------|-----------|----------|---------|
| TC-BLK-001 | Primer bloqueo | 5 intentos fallidos | 15 min | "Cuenta bloqueada por 15 minutos" |
| TC-BLK-002 | Segundo bloqueo | 5 intentos tras desbloqueo | 30 min | "Cuenta bloqueada por 30 minutos" |
| TC-BLK-003 | Tercer bloqueo | 5 intentos tras segundo | 60 min | "Cuenta bloqueada por 1 hora" |
| TC-BLK-004 | Bloqueo por seguridad | Actividad sospechosa | Manual | "Cuenta bloqueada por seguridad. Contacta soporte" |
| TC-BLK-005 | Bloqueo administrativo | Por admin | Manual | "Tu cuenta ha sido suspendida" |

### 6.2 Desbloqueo

| ID | Escenario | Acción | Resultado Esperado |
|----|-----------|--------|-------------------|
| TC-BLK-006 | Desbloqueo automático | Esperar tiempo | ✅ Puede intentar login |
| TC-BLK-007 | Desbloqueo por recuperación | Cambiar contraseña | ✅ Cuenta desbloqueada |
| TC-BLK-008 | Intentar antes de tiempo | Login antes de desbloqueo | ❌ "Cuenta bloqueada. Espera [X] minutos" |

---

## 7. ✉️ Verificación de Email

### 7.1 Envío de Verificación

| ID | Escenario | Condición | Resultado Esperado | Mensaje |
|----|-----------|-----------|--------------------| --------|
| TC-VER-001 | Envío inicial | Registro exitoso | ✅ Email enviado | "Te enviamos un email de verificación" |
| TC-VER-002 | Reenviar verificación | Usuario solicita | ✅ Reenvía | "Email de verificación reenviado" |
| TC-VER-003 | Límite de reenvíos | > 3 en 1 hora | ⚠️ Rate limit | "Espera antes de solicitar otro email" |

### 7.2 Token de Verificación

| ID | Escenario | Condición | Resultado Esperado | Mensaje |
|----|-----------|-----------|--------------------| --------|
| TC-VER-004 | Token válido | < 24 horas | ✅ Verifica | "¡Email verificado correctamente!" |
| TC-VER-005 | Token expirado | > 24 horas | ❌ Rechaza | "El enlace ha expirado. Solicita uno nuevo" |
| TC-VER-006 | Token ya usado | Email ya verificado | ⚠️ Info | "Tu email ya está verificado" |
| TC-VER-007 | Token inválido | Manipulado | ❌ Rechaza | "Enlace de verificación inválido" |

---

## 8. 📊 Matriz de Cobertura

### 8.1 Cobertura por Funcionalidad

| Funcionalidad | Casos Positivos | Casos Negativos | Casos Límite | Total |
|---------------|-----------------|-----------------|--------------|-------|
| Registro - Nombre | 4 | 5 | 1 | 10 |
| Registro - Email | 5 | 4 | 1 | 10 |
| Registro - Password | 3 | 5 | 2 | 10 |
| Registro - Fecha | 3 | 4 | 1 | 8 |
| Registro - Términos | 2 | 2 | 0 | 4 |
| Login | 4 | 11 | 0 | 15 |
| Recuperación | 5 | 5 | 4 | 14 |
| Cambio Password | 2 | 3 | 0 | 5 |
| Bloqueo | 0 | 5 | 3 | 8 |
| Verificación | 3 | 3 | 1 | 7 |
| **TOTAL** | **31** | **47** | **13** | **91** |

### 8.2 Prioridad de Ejecución

| Prioridad | Casos | % del Total |
|-----------|-------|-------------|
| 🔴 Alta (Críticos) | 35 | 38% |
| 🟡 Media | 40 | 44% |
| 🟢 Baja | 16 | 18% |

---

## Referencias

- [RF-001 - Registro de Jugadores](../03-requerimientos/RF-001-registro-jugadores.md)
- [CU-001 - Caso de Uso Registro](../06-casos-uso/CU-001-registro-jugador.md)
- [Reglas de Negocio](../04-reglas-negocio/reglas-negocio.md)

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | TC-001-autenticacion.md |
| **Total de casos** | 91 |
| **Última revisión** | 26/02/2026 |
