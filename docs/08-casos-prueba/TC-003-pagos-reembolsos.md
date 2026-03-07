# TC-003: Casos de Prueba - Pagos y Reembolsos

---

## Índice del Documento

- [1. 📋 Información General](#1--información-general)
- [2. 💳 Proceso de Pago](#2--proceso-de-pago)
- [3. ❌ Pagos Fallidos](#3--pagos-fallidos)
- [4. 💰 Reembolsos](#4--reembolsos)
- [5. 🚫 Cancelación de Torneo](#5--cancelación-de-torneo)
- [6. 📧 Notificaciones de Pago](#6--notificaciones-de-pago)
- [7. 📊 Matriz de Cobertura](#7--matriz-de-cobertura)

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **Documento** | TC-003 |
| **Módulo** | Pagos y Reembolsos |
| **RF Relacionado** | [RF-003](../03-requerimientos/RF-003-inscripcion-torneos.md) |
| **Versión** | v1.0.0 |
| **Fecha** | 26/02/2026 |

### 1.1 Métodos de Pago Soportados

| Método | Estado | Procesador |
|--------|--------|------------|
| Tarjeta de crédito | ✅ Activo | Stripe |
| Tarjeta de débito | ✅ Activo | Stripe |
| OXXO | ✅ Activo | Stripe/Conekta |
| Transferencia SPEI | ✅ Activo | Stripe |
| PayPal | 🔄 Fase 2 | PayPal |

### 1.2 Política de Reembolsos

```yaml
Política de Reembolso:
  reembolso_completo:
    periodo: "Hasta 7 días antes del inicio del torneo"
    porcentaje: 100%
    
  reembolso_parcial:
    periodo: "Entre 7 y 3 días antes"
    porcentaje: 50%
    
  sin_reembolso:
    periodo: "Menos de 3 días antes"
    porcentaje: 0%
    excepcion: "Cancelación por parte del organizador"
    
  cancelacion_organizador:
    porcentaje: 100%
    plazo_devolucion: "5-10 días hábiles"
```

---

## 2. 💳 Proceso de Pago

### 2.1 Pago con Tarjeta - Exitoso

| ID | Escenario | Datos de Entrada | Resultado Esperado | Mensaje |
|----|-----------|------------------|--------------------| --------|
| TC-PAY-001 | Pago con Visa válida | 4242424242424242 | ✅ Aprobado | "¡Pago exitoso! Tu equipo está inscrito" |
| TC-PAY-002 | Pago con Mastercard | 5555555555554444 | ✅ Aprobado | "¡Pago exitoso!" |
| TC-PAY-003 | Pago con AMEX | 378282246310005 | ✅ Aprobado | "¡Pago exitoso!" |
| TC-PAY-004 | Pago 3D Secure | Tarjeta con 3DS | ✅ Aprobado (tras auth) | "Autenticación completada" |

### 2.2 Validación de Datos de Tarjeta

| ID | Escenario | Datos de Entrada | Resultado Esperado | Mensaje |
|----|-----------|------------------|--------------------| --------|
| TC-PAY-005 | Número incompleto | 424242424242 | ❌ Rechaza | "Número de tarjeta incompleto" |
| TC-PAY-006 | Número inválido (Luhn) | 4242424242424241 | ❌ Rechaza | "Número de tarjeta inválido" |
| TC-PAY-007 | CVV incorrecto | CVV: 12 | ❌ Rechaza | "CVV debe tener 3 o 4 dígitos" |
| TC-PAY-008 | Tarjeta expirada | Exp: 01/20 | ❌ Rechaza | "La tarjeta ha expirado" |
| TC-PAY-009 | Fecha futura inválida | Exp: 13/30 | ❌ Rechaza | "Fecha de expiración inválida" |
| TC-PAY-010 | Nombre vacío | Titular: `` | ❌ Rechaza | "El nombre del titular es requerido" |

### 2.3 Pago con OXXO

| ID | Escenario | Condición | Resultado Esperado | Mensaje |
|----|-----------|-----------|--------------------| --------|
| TC-PAY-011 | Generar referencia OXXO | Selecciona OXXO | ✅ Genera | "Referencia generada. Paga en OXXO antes de [fecha]" |
| TC-PAY-012 | Pago OXXO confirmado | Webhook recibido | ✅ Confirma inscripción | "Pago confirmado. ¡Estás inscrito!" |
| TC-PAY-013 | OXXO vencido | >3 días sin pago | ❌ Expira | "La referencia ha expirado" |
| TC-PAY-014 | Reenviar referencia | Solicita reenvío | ✅ Reenvía | "Referencia reenviada a tu email" |

### 2.4 Pago con SPEI

| ID | Escenario | Condición | Resultado Esperado | Mensaje |
|----|-----------|-----------|--------------------| --------|
| TC-PAY-015 | Generar CLABE | Selecciona SPEI | ✅ Genera | "Transfiere a la CLABE antes de [fecha]" |
| TC-PAY-016 | SPEI confirmado | Webhook recibido | ✅ Confirma | "Transferencia recibida. ¡Inscrito!" |
| TC-PAY-017 | SPEI monto incorrecto | Monto diferente | ⚠️ Pendiente | "El monto no coincide. Contacta soporte" |
| TC-PAY-018 | SPEI expirado | >24 horas | ❌ Expira | "La CLABE ha expirado" |

---

## 3. ❌ Pagos Fallidos

### 3.1 Errores de Tarjeta

| ID | Escenario | Código Error | Resultado Esperado | Mensaje al Usuario |
|----|-----------|--------------|--------------------| -------------------|
| TC-ERR-001 | Fondos insuficientes | insufficient_funds | ❌ Rechaza | "Fondos insuficientes. Intenta con otra tarjeta" |
| TC-ERR-002 | Tarjeta declinada | card_declined | ❌ Rechaza | "La tarjeta fue rechazada. Contacta a tu banco" |
| TC-ERR-003 | Tarjeta robada | stolen_card | ❌ Rechaza + Log | "No se pudo procesar el pago" |
| TC-ERR-004 | Tarjeta vencida | expired_card | ❌ Rechaza | "La tarjeta ha expirado" |
| TC-ERR-005 | CVV incorrecto | incorrect_cvc | ❌ Rechaza | "El código de seguridad es incorrecto" |
| TC-ERR-006 | Límite excedido | card_velocity_exceeded | ❌ Rechaza | "Demasiados intentos. Espera unos minutos" |
| TC-ERR-007 | Error de procesamiento | processing_error | ❌ Rechaza | "Error temporal. Intenta de nuevo" |
| TC-ERR-008 | 3DS fallido | authentication_required | ❌ Rechaza | "Autenticación fallida. Intenta de nuevo" |

### 3.2 Reintentos de Pago

| ID | Escenario | Condición | Resultado Esperado | Mensaje |
|----|-----------|-----------|--------------------| --------|
| TC-ERR-009 | Primer reintento | Fallo inicial | ✅ Permite | "Intenta de nuevo o usa otra tarjeta" |
| TC-ERR-010 | Segundo reintento | 2 fallos | ✅ Permite | "Segundo intento fallido" |
| TC-ERR-011 | Tercer reintento | 3 fallos | ⚠️ Sugiere | "Te sugerimos intentar con OXXO o SPEI" |
| TC-ERR-012 | Bloqueo por intentos | >5 fallos en 1h | 🔒 Bloqueo | "Demasiados intentos. Espera 1 hora" |

### 3.3 Errores de Sistema

| ID | Escenario | Condición | Resultado Esperado | Mensaje |
|----|-----------|-----------|--------------------| --------|
| TC-ERR-013 | Timeout de pasarela | Stripe no responde | ❌ Error | "Error de conexión. Intenta más tarde" |
| TC-ERR-014 | Error interno | Exception no manejada | ❌ Error | "Error inesperado. Tu tarjeta no fue cobrada" |
| TC-ERR-015 | Doble cobro detectado | Mismo pago 2 veces | ⚠️ Previene | "Este pago ya fue procesado" |
| TC-ERR-016 | Inscripción cerrada | Torneo lleno | ❌ Rechaza | "El torneo ya no acepta inscripciones" |

---

## 4. 💰 Reembolsos

### 4.1 Solicitud de Reembolso por Usuario

| ID | Escenario | Días Antes | % Reembolso | Resultado | Mensaje |
|----|-----------|------------|-------------|-----------|---------|
| TC-REF-001 | Reembolso > 7 días | 10 días | 100% | ✅ Aprueba | "Reembolso del 100% procesado" |
| TC-REF-002 | Reembolso 5 días | 5 días | 50% | ✅ Aprueba | "Reembolso del 50% procesado" |
| TC-REF-003 | Reembolso 3 días | 3 días | 50% | ✅ Aprueba | "Reembolso del 50% procesado" |
| TC-REF-004 | Sin reembolso | 2 días | 0% | ❌ Rechaza | "No es posible reembolsar a menos de 3 días" |
| TC-REF-005 | Mismo día | 0 días | 0% | ❌ Rechaza | "Las cancelaciones el mismo día no son reembolsables" |

### 4.2 Proceso de Reembolso

| ID | Escenario | Condición | Resultado Esperado | Tiempo |
|----|-----------|-----------|--------------------| -------|
| TC-REF-006 | Reembolso a tarjeta | Pago con tarjeta | ✅ A tarjeta original | 5-10 días hábiles |
| TC-REF-007 | Reembolso OXXO | Pagó con OXXO | ⚠️ Transferencia SPEI | Requiere CLABE del usuario |
| TC-REF-008 | Reembolso SPEI | Pagó con SPEI | ✅ A cuenta origen | 1-3 días hábiles |
| TC-REF-009 | Tarjeta ya no existe | Tarjeta cancelada | ⚠️ Solicita datos | "Proporciona cuenta para transferencia" |

### 4.3 Estados de Reembolso

| ID | Escenario | Estado | Mensaje al Usuario |
|----|-----------|--------|-------------------|
| TC-REF-010 | Solicitud enviada | `pending` | "Solicitud recibida. En revisión" |
| TC-REF-011 | Aprobado | `approved` | "Reembolso aprobado. Procesando..." |
| TC-REF-012 | Procesando | `processing` | "Tu reembolso está siendo procesado" |
| TC-REF-013 | Completado | `completed` | "Reembolso completado. Verifica tu cuenta" |
| TC-REF-014 | Rechazado | `rejected` | "Reembolso no procede. [Motivo]" |
| TC-REF-015 | Error | `failed` | "Error al procesar. Contacta soporte" |

### 4.4 Notificaciones de Reembolso

| ID | Escenario | Canal | Contenido |
|----|-----------|-------|-----------|
| TC-REF-016 | Solicitud recibida | Email | "Hemos recibido tu solicitud de reembolso" |
| TC-REF-017 | Reembolso aprobado | Email + Push | "Tu reembolso de $X ha sido aprobado" |
| TC-REF-018 | Reembolso completado | Email | "El reembolso de $X ha sido depositado" |
| TC-REF-019 | Reembolso rechazado | Email | "Tu solicitud de reembolso fue rechazada" |

---

## 5. 🚫 Cancelación de Torneo

### 5.1 Cancelación por Organizador

| ID | Escenario | Motivo | Reembolso | Mensaje |
|----|-----------|--------|-----------|---------|
| TC-CAN-001 | Cancelación anticipada | Clima/Fuerza mayor | 100% | "El torneo ha sido cancelado. Reembolso completo" |
| TC-CAN-002 | Cancelación día del evento | Emergencia | 100% | "Torneo cancelado por emergencia" |
| TC-CAN-003 | Equipos insuficientes | <4 equipos | 100% | "Torneo cancelado por falta de equipos" |
| TC-CAN-004 | Sede no disponible | Campo canceló | 100% | "Sede no disponible. Reembolso procesado" |

### 5.2 Proceso de Cancelación Masiva

| ID | Escenario | Condición | Resultado Esperado |
|----|-----------|-----------|-------------------|
| TC-CAN-005 | Notificar a todos los equipos | Cancelación | Email + Push a todos |
| TC-CAN-006 | Procesar reembolsos automáticos | Cancelación aprobada | Todos los pagos reembolsados |
| TC-CAN-007 | Generar reporte | Post-cancelación | Lista de reembolsos procesados |
| TC-CAN-008 | Liberar jugadores del roster | Cancelación | Jugadores pueden inscribirse a otros |

### 5.3 Reprogramación de Torneo

| ID | Escenario | Acción | Resultado | Opción Usuario |
|----|-----------|--------|-----------|----------------|
| TC-CAN-009 | Reprogramación aceptada | Usuario confirma | ✅ Mantiene inscripción | "Confirmar nueva fecha" |
| TC-CAN-010 | Reprogramación rechazada | Usuario rechaza | ✅ Reembolso 100% | "Solicitar reembolso" |
| TC-CAN-011 | Sin respuesta (7 días) | Timeout | ✅ Asume aceptación | Inscripción transferida |

---

## 6. 📧 Notificaciones de Pago

### 6.1 Notificaciones de Pago Exitoso

| ID | Escenario | Canal | Momento | Contenido |
|----|-----------|-------|---------|-----------|
| TC-NOT-001 | Confirmación de pago | Email | Inmediato | Recibo + detalles de inscripción |
| TC-NOT-002 | Confirmación de pago | Push | Inmediato | "¡Pago recibido! Estás inscrito a [Torneo]" |
| TC-NOT-003 | Recordatorio OXXO | Email | 24h antes de vencer | "Tu referencia OXXO vence mañana" |
| TC-NOT-004 | OXXO por vencer | Push | 12h antes | "Paga tu inscripción hoy" |

### 6.2 Notificaciones de Pago Fallido

| ID | Escenario | Canal | Momento | Contenido |
|----|-----------|-------|---------|-----------|
| TC-NOT-005 | Pago rechazado | Email | Inmediato | "Tu pago no pudo procesarse. [Motivo]" |
| TC-NOT-006 | OXXO vencido | Email + Push | Al vencer | "Tu referencia OXXO ha expirado" |
| TC-NOT-007 | Inscripción incompleta | Email | 24h después | "Completa tu inscripción a [Torneo]" |

### 6.3 Notificaciones de Reembolso

| ID | Escenario | Canal | Momento | Contenido |
|----|-----------|-------|---------|-----------|
| TC-NOT-008 | Reembolso solicitado | Email | Inmediato | "Solicitud de reembolso recibida" |
| TC-NOT-009 | Reembolso aprobado | Email + Push | Al aprobar | "Reembolso de $X aprobado" |
| TC-NOT-010 | Reembolso depositado | Email | Al completar | "El reembolso ha sido depositado" |

---

## 7. 📊 Matriz de Cobertura

### 7.1 Resumen de Casos

| Módulo | Positivos | Negativos | Límite | Total |
|--------|-----------|-----------|--------|-------|
| Pago Tarjeta | 6 | 10 | 2 | 18 |
| Pago OXXO/SPEI | 6 | 4 | 2 | 12 |
| Errores de Pago | 0 | 16 | 0 | 16 |
| Reembolsos | 8 | 4 | 7 | 19 |
| Cancelación Torneo | 8 | 0 | 3 | 11 |
| Notificaciones | 10 | 0 | 0 | 10 |
| **TOTAL** | **38** | **34** | **14** | **86** |

---

## Referencias

- [RF-003 - Inscripción a Torneos](../03-requerimientos/RF-003-inscripcion-torneos.md)
- [CU-003 - Caso de Uso Inscripción](../06-casos-uso/CU-003-inscripcion-torneo.md)
- [Políticas de Reembolso](../09-politicas/politicas-uso.md)

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | TC-003-pagos-reembolsos.md |
| **Total de casos** | 86 |
| **Última revisión** | 26/02/2026 |
