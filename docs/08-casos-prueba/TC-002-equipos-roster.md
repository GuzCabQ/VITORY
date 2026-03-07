# TC-002: Casos de Prueba - Equipos y Roster

---

## Índice del Documento

- [1. 📋 Información General](#1--información-general)
- [2. 👥 Creación de Equipo](#2--creación-de-equipo)
- [3. 📋 Gestión de Roster](#3--gestión-de-roster)
- [4. ✉️ Invitaciones a Equipo](#4--invitaciones-a-equipo)
- [5. 🔢 Límites de Roster](#5--límites-de-roster)
- [6. 📊 Matriz de Cobertura](#6--matriz-de-cobertura)

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **Documento** | TC-002 |
| **Módulo** | Equipos y Roster |
| **RF Relacionado** | [RF-002](../03-requerimientos/RF-002-registro-equipos.md) |
| **Versión** | v1.0.0 |
| **Fecha** | 26/02/2026 |

### 1.1 Configuración de Límites de Roster

```yaml
Límites de Roster:
  minimo_jugadores: 8
  maximo_jugadores: 20
  minimo_para_partido: 5
  advertencia_roster_bajo: 10

Por Categoría:
  varonil:
    minimo: 8
    maximo: 20
  femenil:
    minimo: 8
    maximo: 20
  mixto:
    minimo: 10  # Mínimo 4 de cada género
    minimo_por_genero: 4
    maximo: 25
```

---

## 2. 👥 Creación de Equipo

### 2.1 Validación de Nombre de Equipo

| ID | Escenario | Datos de Entrada | Resultado Esperado | Mensaje |
|----|-----------|------------------|--------------------| --------|
| TC-EQP-001 | Nombre válido | `Los Tigres FC` | ✅ Acepta | - |
| TC-EQP-002 | Nombre muy corto | `AB` | ❌ Rechaza | "El nombre debe tener al menos 3 caracteres" |
| TC-EQP-003 | Nombre muy largo | `Equipo...` (>50 chars) | ❌ Rechaza | "El nombre no puede exceder 50 caracteres" |
| TC-EQP-004 | Nombre duplicado en liga | `Tigres` (ya existe) | ❌ Rechaza | "Ya existe un equipo con este nombre en la liga" |
| TC-EQP-005 | Nombre con palabras ofensivas | `Los @#$%` | ❌ Rechaza | "El nombre contiene palabras no permitidas" |
| TC-EQP-006 | Nombre vacío | `` | ❌ Rechaza | "El nombre del equipo es requerido" |
| TC-EQP-007 | Nombre con números | `Equipo 99` | ✅ Acepta | - |
| TC-EQP-008 | Nombre con caracteres especiales permitidos | `F.C. México` | ✅ Acepta | - |

### 2.2 Validación de Logo

| ID | Escenario | Datos de Entrada | Resultado Esperado | Mensaje |
|----|-----------|------------------|--------------------| --------|
| TC-EQP-009 | Logo válido JPG | logo.jpg (500KB, 500x500) | ✅ Acepta | - |
| TC-EQP-010 | Logo válido PNG | logo.png (300KB) | ✅ Acepta | - |
| TC-EQP-011 | Logo muy grande | logo.jpg (6MB) | ❌ Rechaza | "El logo no puede exceder 5MB" |
| TC-EQP-012 | Formato no permitido | logo.gif | ❌ Rechaza | "Solo se permiten archivos JPG, PNG o WebP" |
| TC-EQP-013 | Dimensiones muy pequeñas | logo.jpg (50x50) | ⚠️ Advertencia | "Recomendamos una imagen de al menos 200x200" |
| TC-EQP-014 | Sin logo | No subir | ✅ Acepta | Logo por defecto asignado |

### 2.3 Creación por Tipo de Usuario

| ID | Escenario | Usuario | Resultado Esperado | Mensaje |
|----|-----------|---------|--------------------| --------|
| TC-EQP-015 | Jugador crea equipo | Jugador verificado | ✅ Crea (es capitán) | "Equipo creado. Eres el capitán" |
| TC-EQP-016 | Jugador con equipo activo | Ya tiene equipo | ❌ Rechaza | "Ya perteneces a un equipo activo" |
| TC-EQP-017 | Usuario no verificado | Email no verificado | ❌ Rechaza | "Verifica tu email para crear un equipo" |
| TC-EQP-018 | Crear segundo equipo | Capitán de otro | ⚠️ Advertencia | "Ya eres capitán de otro equipo" |

---

## 3. 📋 Gestión de Roster

### 3.1 Agregar Jugadores

| ID | Escenario | Condición | Resultado Esperado | Mensaje |
|----|-----------|-----------|--------------------| --------|
| TC-ROS-001 | Agregar jugador válido | Jugador libre | ✅ Envía invitación | "Invitación enviada a [Jugador]" |
| TC-ROS-002 | Agregar jugador ya en equipo | Tiene otro equipo | ❌ Rechaza | "El jugador ya pertenece a otro equipo" |
| TC-ROS-003 | Agregar a sí mismo | Capitán se agrega | ⚠️ Info | "Ya eres parte del equipo" |
| TC-ROS-004 | Roster lleno | 20 jugadores | ❌ Rechaza | "El roster está lleno (máximo 20)" |
| TC-ROS-005 | Jugador suspendido | Suspendido por liga | ❌ Rechaza | "El jugador está suspendido" |
| TC-ROS-006 | Jugador no existe | Email no registrado | ⚠️ Invita | "Se enviará invitación al registrarse" |

### 3.2 Eliminar Jugadores

| ID | Escenario | Condición | Resultado Esperado | Mensaje |
|----|-----------|-----------|--------------------| --------|
| TC-ROS-007 | Eliminar jugador (capitán) | Capitán elimina | ✅ Elimina | "Jugador removido del equipo" |
| TC-ROS-008 | Eliminar al capitán | Intentar eliminar capitán | ❌ Rechaza | "No puedes eliminar al capitán" |
| TC-ROS-009 | Eliminar durante torneo | Torneo activo | ⚠️ Advertencia | "El jugador quedará inactivo para este torneo" |
| TC-ROS-010 | Jugador se sale | Jugador abandona | ✅ Sale | "Has abandonado el equipo" |
| TC-ROS-011 | Roster mínimo alcanzado | Solo 8 jugadores | ❌ Rechaza | "No puedes tener menos de 8 jugadores" |
| TC-ROS-012 | No es capitán | Jugador regular intenta | ❌ Rechaza | "Solo el capitán puede gestionar el roster" |

### 3.3 Asignación de Roles

| ID | Escenario | Acción | Resultado Esperado | Mensaje |
|----|-----------|--------|--------------------| --------|
| TC-ROS-013 | Asignar co-capitán | Capitán asigna | ✅ Asigna | "[Jugador] ahora es co-capitán" |
| TC-ROS-014 | Transferir capitanía | Capitán transfiere | ✅ Transfiere | "La capitanía ha sido transferida" |
| TC-ROS-015 | Más de 2 co-capitanes | Agregar tercero | ❌ Rechaza | "Máximo 2 co-capitanes permitidos" |
| TC-ROS-016 | Co-capitán gestiona roster | Co-capitán agrega | ✅ Permite | - |

### 3.4 Número de Playera

| ID | Escenario | Datos de Entrada | Resultado Esperado | Mensaje |
|----|-----------|------------------|--------------------| --------|
| TC-ROS-017 | Número válido | `10` | ✅ Acepta | - |
| TC-ROS-018 | Número duplicado | `10` (ya usado) | ❌ Rechaza | "El número 10 ya está asignado" |
| TC-ROS-019 | Número fuera de rango | `150` | ❌ Rechaza | "El número debe estar entre 0 y 99" |
| TC-ROS-020 | Número negativo | `-5` | ❌ Rechaza | "El número debe ser positivo" |
| TC-ROS-021 | Sin número | Vacío | ⚠️ Advertencia | "Se recomienda asignar un número" |

---

## 4. ✉️ Invitaciones a Equipo

### 4.1 Envío de Invitaciones

| ID | Escenario | Condición | Resultado Esperado | Mensaje |
|----|-----------|-----------|--------------------| --------|
| TC-INV-001 | Enviar invitación válida | Email de jugador | ✅ Envía | "Invitación enviada" |
| TC-INV-002 | Invitación pendiente existe | Ya invitado | ❌ Rechaza | "Ya existe una invitación pendiente" |
| TC-INV-003 | Email inválido | `invalid` | ❌ Rechaza | "Email inválido" |
| TC-INV-004 | Límite de invitaciones | >10 pendientes | ❌ Rechaza | "Máximo 10 invitaciones pendientes" |
| TC-INV-005 | Invitar a usuario de otro equipo | Ya tiene equipo | ❌ Rechaza | "El usuario ya pertenece a otro equipo" |

### 4.2 Respuesta a Invitaciones

| ID | Escenario | Acción | Resultado Esperado | Mensaje |
|----|-----------|--------|--------------------| --------|
| TC-INV-006 | Aceptar invitación | Jugador acepta | ✅ Une al equipo | "¡Te has unido a [Equipo]!" |
| TC-INV-007 | Rechazar invitación | Jugador rechaza | ✅ Elimina invitación | "Invitación rechazada" |
| TC-INV-008 | Invitación expirada | >7 días | ❌ Rechaza | "La invitación ha expirado" |
| TC-INV-009 | Aceptar con equipo actual | Ya tiene equipo | ❌ Rechaza | "Debes abandonar tu equipo actual primero" |
| TC-INV-010 | Cancelar invitación | Capitán cancela | ✅ Cancela | "Invitación cancelada" |

### 4.3 Expiración de Invitaciones

```yaml
Política de Invitaciones:
  duracion: 7 días
  recordatorio: Enviar a los 5 días
  maximo_por_equipo: 10 pendientes
  reenvio_permitido: Después de 24 horas de rechazo
```

---

## 5. 🔢 Límites de Roster

### 5.1 Validación de Mínimos

| ID | Escenario | Jugadores | Resultado Esperado | Mensaje |
|----|-----------|-----------|--------------------| --------|
| TC-LIM-001 | Inscribir con roster completo | 12 jugadores | ✅ Permite | - |
| TC-LIM-002 | Inscribir con mínimo exacto | 8 jugadores | ✅ Permite | - |
| TC-LIM-003 | Inscribir bajo mínimo | 6 jugadores | ❌ Rechaza | "Se requieren mínimo 8 jugadores para inscribirse" |
| TC-LIM-004 | Partido con menos de 5 | 4 asisten | ⚠️ Advertencia | "Riesgo de forfeit si asisten menos de 5" |
| TC-LIM-005 | Advertencia roster bajo | 9 jugadores | ⚠️ Advertencia | "Tu roster está cerca del mínimo" |

### 5.2 Validación de Máximos

| ID | Escenario | Jugadores | Resultado Esperado | Mensaje |
|----|-----------|-----------|--------------------| --------|
| TC-LIM-006 | Agregar jugador 21 | Ya tiene 20 | ❌ Rechaza | "Roster completo (máximo 20)" |
| TC-LIM-007 | Agregar al límite | Tiene 19 | ✅ Permite | "Roster casi completo (19/20)" |

### 5.3 Roster Mixto

| ID | Escenario | Composición | Resultado Esperado | Mensaje |
|----|-----------|-------------|--------------------| --------|
| TC-LIM-008 | Mixto válido | 5H + 5M | ✅ Permite | - |
| TC-LIM-009 | Mixto desbalanceado | 8H + 2M | ❌ Rechaza | "Se requieren mínimo 4 jugadoras" |
| TC-LIM-010 | Mixto en límite | 4H + 4M | ✅ Permite | - |
| TC-LIM-011 | Verificar género | Inscripción mixto | Sistema valida | Verifica género de jugadores |

---

## 6. 📊 Matriz de Cobertura

### 6.1 Resumen de Casos

| Módulo | Positivos | Negativos | Límite | Total |
|--------|-----------|-----------|--------|-------|
| Creación Equipo | 6 | 6 | 6 | 18 |
| Gestión Roster | 6 | 10 | 0 | 16 |
| Invitaciones | 5 | 7 | 3 | 15 |
| Límites Roster | 3 | 5 | 3 | 11 |
| **TOTAL** | **20** | **28** | **12** | **60** |

---

## Referencias

- [RF-002 - Registro de Equipos](../03-requerimientos/RF-002-registro-equipos.md)
- [CU-002 - Caso de Uso Equipos](../06-casos-uso/CU-002-registro-equipo.md)

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | TC-002-equipos-roster.md |
| **Total de casos** | 60 |
| **Última revisión** | 26/02/2026 |
