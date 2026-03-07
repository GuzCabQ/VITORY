# TC-005: Casos de Prueba - Certificación de Árbitros

---

## Índice del Documento

- [1. 📋 Información General](#1--información-general)
- [2. 📝 Inscripción a Exámenes](#2--inscripción-a-exámenes)
- [3. 📚 Presentación de Examen](#3--presentación-de-examen)
- [4. ✅ Calificación y Resultados](#4--calificación-y-resultados)
- [5. 🏆 Certificaciones](#5--certificaciones)
- [6. 🗺️ Zonas Geográficas](#6--zonas-geográficas)
- [7. 💳 Pagos de Certificación](#7--pagos-de-certificación)
- [8. 📊 Matriz de Cobertura](#8--matriz-de-cobertura)

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **Documento** | TC-005 |
| **Módulo** | Certificación de Árbitros |
| **RF Relacionado** | [RF-008](../03-requerimientos/RF-008-certificacion-arbitros.md) |
| **Versión** | v1.0.0 |
| **Fecha** | 26/02/2026 |

### 1.1 Configuración de Pruebas

```yaml
Niveles de Certificación:
  junior:
    requisito_partidos: 10
    requisito_evaluacion: N/A
    costo: $300 MXN
    aprobatorio: 70%
    
  senior:
    requisito_partidos: 30
    requisito_evaluacion: 4.0
    costo: $500 MXN
    aprobatorio: 75%
    
  elite:
    requisito_partidos: 80
    requisito_evaluacion: 4.3
    costo: $800 MXN
    aprobatorio: 80%
    
  master:
    requisito_partidos: 150
    requisito_evaluacion: 4.6
    costo: $1,200 MXN
    aprobatorio: 85%
```

---

## 2. 📝 Inscripción a Exámenes

### 2.1 Verificación de Requisitos

| ID | Escenario | Datos del Árbitro | Examen | Resultado | Mensaje |
|----|-----------|-------------------|--------|-----------|---------|
| TC-CERT-001 | Cumple todos los requisitos | 35 partidos, eval 4.2, rango Junior | Senior | ✅ Puede inscribirse | "Cumples los requisitos" |
| TC-CERT-002 | Falta partidos | 25 partidos, eval 4.1, rango Junior | Senior | ❌ No puede | "Te faltan 5 partidos (30 requeridos)" |
| TC-CERT-003 | Falta evaluación | 40 partidos, eval 3.8, rango Junior | Senior | ❌ No puede | "Tu evaluación es 3.8, se requiere 4.0" |
| TC-CERT-004 | No tiene certificación previa | Rango Novato | Senior | ❌ No puede | "Debes tener certificación Junior primero" |
| TC-CERT-005 | Ya tiene certificación vigente | Senior vigente | Senior | ⚠️ Renovación | "Tu certificación aún está vigente" |
| TC-CERT-006 | Certificación por vencer | Senior vence en 30 días | Senior | ✅ Puede renovar | "Renueva con 20% de descuento" |

### 2.2 Proceso de Inscripción

| ID | Escenario | Acción | Resultado Esperado | Mensaje |
|----|-----------|--------|--------------------| --------|
| TC-CERT-007 | Inscripción exitosa | Selecciona fecha, paga | ✅ Inscrito | "Inscripción confirmada para [fecha]" |
| TC-CERT-008 | Fecha no disponible | Selecciona fecha pasada | ❌ Rechaza | "Selecciona una fecha futura" |
| TC-CERT-009 | Horario lleno | Selecciona horario con cupo lleno | ❌ Rechaza | "Este horario está lleno" |
| TC-CERT-010 | Ya tiene inscripción activa | Intenta segunda inscripción | ❌ Rechaza | "Ya tienes una inscripción pendiente" |
| TC-CERT-011 | Cancelar inscripción (>7 días) | Cancela con anticipación | ✅ Reembolso 100% | "Inscripción cancelada" |
| TC-CERT-012 | Cancelar inscripción (3-7 días) | Cancela | ✅ Reembolso 50% | "Reembolso parcial aplicado" |
| TC-CERT-013 | Cancelar inscripción (<3 días) | Cancela | ⚠️ Crédito | "Se genera crédito para reprogramar" |

### 2.3 Descuentos

| ID | Escenario | Condición | Descuento | Precio Final |
|----|-----------|-----------|-----------|--------------|
| TC-CERT-014 | Pronto pago 30+ días | Examen Senior, 35 días antes | 10% | $450 MXN |
| TC-CERT-015 | Pronto pago 29 días | Examen Senior, 29 días antes | 0% | $500 MXN |
| TC-CERT-016 | Grupo de 5 árbitros | 5 inscritos juntos | 15% | $425 MXN c/u |
| TC-CERT-017 | Renovación anticipada | 60+ días antes de vencer | 20% | $400 MXN |
| TC-CERT-018 | Evaluación perfecta | Promedio 4.9 último año | 25% | $375 MXN |
| TC-CERT-019 | Reintento | Reprobó hace 35 días | 50% | $250 MXN |

---

## 3. 📚 Presentación de Examen

### 3.1 Inicio del Examen

| ID | Escenario | Condición | Resultado | Mensaje |
|----|-----------|-----------|-----------|---------|
| TC-EXA-001 | Inicio en hora correcta | Hora programada ±15 min | ✅ Inicia | "Examen iniciado. Tiempo: XX minutos" |
| TC-EXA-002 | Inicio muy temprano | >30 min antes | ❌ Espera | "El examen inicia a las [hora]" |
| TC-EXA-003 | Llegada tarde (16+ min) | 16 min después de hora | ❌ No puede | "El tiempo de tolerancia ha pasado" |
| TC-EXA-004 | Sin pago confirmado | Estado: pendiente | ❌ No puede | "Tu pago no ha sido confirmado" |
| TC-EXA-005 | Cámara no detectada | Sin webcam | ❌ No puede | "Se requiere cámara web activa" |

### 3.2 Durante el Examen

| ID | Escenario | Acción | Resultado Esperado |
|----|-----------|--------|-------------------|
| TC-EXA-006 | Responder pregunta | Selecciona opción | ✅ Respuesta guardada |
| TC-EXA-007 | Marcar para revisar | Click en "Marcar" | ✅ Pregunta marcada |
| TC-EXA-008 | Saltar pregunta | Click en "Siguiente" sin responder | ✅ Permite, cuenta como sin responder |
| TC-EXA-009 | Regresar a pregunta | Navegación hacia atrás | ✅ Permite modificar respuesta |
| TC-EXA-010 | Ver tiempo restante | Cualquier momento | ✅ Temporizador visible |
| TC-EXA-011 | Desconexión breve | Pierde conexión <5 min | ⚠️ Puede reconectar |
| TC-EXA-012 | Desconexión prolongada | Pierde conexión >5 min | ❌ Examen pausado, notifica |
| TC-EXA-013 | Segunda desconexión | 2da desconexión | ❌ Examen anulado |

### 3.3 Tipos de Preguntas

| ID | Escenario | Tipo Pregunta | Validación |
|----|-----------|---------------|------------|
| TC-EXA-014 | Opción múltiple simple | 4 opciones, 1 correcta | Solo permite 1 selección |
| TC-EXA-015 | Opción múltiple multiple | 5 opciones, 2+ correctas | Permite múltiples selecciones |
| TC-EXA-016 | Verdadero/Falso | V/F | Solo 2 opciones |
| TC-EXA-017 | Análisis de video | Reproduce video + preguntas | Video se puede pausar/repetir |
| TC-EXA-018 | Ensayo | Respuesta abierta | Mín 100 caracteres, máx 2000 |

### 3.4 Finalización del Examen

| ID | Escenario | Condición | Resultado |
|----|-----------|-----------|-----------|
| TC-EXA-019 | Envío manual | Todas respondidas | ✅ Confirma envío |
| TC-EXA-020 | Envío con preguntas sin responder | 5 sin responder | ⚠️ Advertencia antes de enviar |
| TC-EXA-021 | Tiempo agotado | Timer llega a 0 | ✅ Auto-envío |
| TC-EXA-022 | Confirmación de envío | Después de enviar | No puede modificar respuestas |

---

## 4. ✅ Calificación y Resultados

### 4.1 Calificación Automática

| ID | Escenario | Puntaje | Aprobatorio | Resultado |
|----|-----------|---------|-------------|-----------|
| TC-CAL-001 | Examen Junior aprobado | 75/100 | 70 | ✅ Aprobado |
| TC-CAL-002 | Examen Junior reprobado | 68/100 | 70 | ❌ No aprobado |
| TC-CAL-003 | Examen Senior aprobado | 76/100 | 75 | ✅ Aprobado |
| TC-CAL-004 | Examen Senior límite | 75/100 | 75 | ✅ Aprobado (límite exacto) |
| TC-CAL-005 | Examen Elite aprobado | 82/100 | 80 | ✅ Aprobado |
| TC-CAL-006 | Examen Master excelente | 92/100 | 85 | ✅ Aprobado + Insignia |

### 4.2 Calificación con Ensayos

| ID | Escenario | Puntaje Auto | Ensayo | Total | Resultado |
|----|-----------|--------------|--------|-------|-----------|
| TC-CAL-007 | Espera calificación manual | 70/85 | Pendiente | Pendiente | ⏳ "Resultado en 48h" |
| TC-CAL-008 | Ensayo bien evaluado | 70/85 | 12/15 | 82/100 | ✅ Aprobado |
| TC-CAL-009 | Ensayo mal evaluado | 70/85 | 5/15 | 75/100 | ❌ No aprobado |

### 4.3 Feedback de Resultados

| ID | Escenario | Resultado | Feedback Proporcionado |
|----|-----------|-----------|----------------------|
| TC-CAL-010 | Aprobado | ✅ | Certificado + resumen por sección |
| TC-CAL-011 | No aprobado | ❌ | Áreas a mejorar + % por categoría |
| TC-CAL-012 | Descalificado | 🚫 | Motivo + fecha permitida reintento |

---

## 5. 🏆 Certificaciones

### 5.1 Emisión de Certificado

| ID | Escenario | Condición | Resultado | Vigencia |
|----|-----------|-----------|-----------|----------|
| TC-CRT-001 | Certificado Junior emitido | Aprueba examen básico | ✅ Generado | 2 años |
| TC-CRT-002 | Certificado Senior emitido | Aprueba examen intermedio | ✅ Generado | 2 años |
| TC-CRT-003 | Certificado Elite emitido | Aprueba examen avanzado | ✅ Generado | 1 año |
| TC-CRT-004 | Certificado Master emitido | Aprueba examen master | ✅ Generado | 1 año |

### 5.2 Verificación de Certificado

| ID | Escenario | Código | Resultado |
|----|-----------|--------|-----------|
| TC-CRT-005 | Código válido y vigente | CERT-2026-SR-ABC123 | ✅ Muestra datos del árbitro |
| TC-CRT-006 | Código válido pero vencido | CERT-2024-SR-XYZ789 | ⚠️ "Certificado vencido el [fecha]" |
| TC-CRT-007 | Código inválido | CERT-FALSO-123 | ❌ "Código no encontrado" |
| TC-CRT-008 | Código revocado | CERT-2025-EL-REV001 | ❌ "Certificado revocado" |

### 5.3 Renovación

| ID | Escenario | Estado Actual | Acción | Resultado |
|----|-----------|---------------|--------|-----------|
| TC-CRT-009 | Renovar antes de vencer | Vence en 45 días | Presenta examen | ✅ Nueva vigencia desde aprobación |
| TC-CRT-010 | Renovar después de vencer | Venció hace 10 días | Presenta examen | ✅ Nueva vigencia, mismo nivel |
| TC-CRT-011 | Mucho tiempo vencido | Venció hace 6 meses | Presenta examen | ⚠️ Debe presentar nivel anterior |

---

## 6. 🗺️ Zonas Geográficas

### 6.1 Asignación de Zonas

| ID | Escenario | Rango | Zona Principal | Zonas Disponibles |
|----|-----------|-------|----------------|-------------------|
| TC-ZON-001 | Árbitro Junior | Junior | CDMX-S | CDMX-S, CDMX-C (adyacente) |
| TC-ZON-002 | Árbitro Senior | Senior | CDMX-S | CDMX-S, CDMX-C, CDMX-O, CDMX-P |
| TC-ZON-003 | Árbitro Elite | Elite | CDMX-S | Toda CDMX + Estados vecinos |
| TC-ZON-004 | Árbitro Master | Master | CDMX-S | Nacional |

### 6.2 Visualización de Torneos por Zona

| ID | Escenario | Rango | Zona Torneo | Resultado |
|----|-----------|-------|-------------|-----------|
| TC-ZON-005 | Junior ve torneo local | Junior (CDMX-S) | CDMX-S | ✅ Visible |
| TC-ZON-006 | Junior ve torneo lejano | Junior (CDMX-S) | CDMX-N | ❌ No visible |
| TC-ZON-007 | Senior ve torneo ciudad | Senior (CDMX-S) | CDMX-N | ✅ Visible |
| TC-ZON-008 | Elite ve torneo estatal | Elite (CDMX-S) | Toluca | ✅ Visible |
| TC-ZON-009 | Master ve torneo nacional | Master | Monterrey | ✅ Visible |

### 6.3 Solicitud de Asignación

| ID | Escenario | Rango | Tipo Torneo | Resultado |
|----|-----------|-------|-------------|-----------|
| TC-ZON-010 | Junior solicita fase regular | Junior | Local, fase regular | ✅ Puede solicitar |
| TC-ZON-011 | Junior solicita semifinal | Junior | Local, semifinal | ❌ Nivel insuficiente |
| TC-ZON-012 | Senior solicita cuartos | Senior | Zonal, cuartos | ✅ Puede solicitar |
| TC-ZON-013 | Senior solicita final | Senior | Zonal, final | ❌ Requiere Elite |
| TC-ZON-014 | Elite solicita final nacional | Elite | Nacional, final | ❌ Requiere Master |

---

## 7. 💳 Pagos de Certificación

### 7.1 Proceso de Pago

| ID | Escenario | Método | Monto | Resultado |
|----|-----------|--------|-------|-----------|
| TC-PAG-001 | Pago con tarjeta exitoso | Visa | $500 MXN | ✅ Confirmación inmediata |
| TC-PAG-002 | Pago con OXXO | OXXO | $500 MXN | ⏳ "Paga en OXXO, referencia: XXX" |
| TC-PAG-003 | Pago OXXO confirmado | OXXO | $500 MXN | ✅ "Pago confirmado" |
| TC-PAG-004 | Pago OXXO vencido | OXXO (72h) | $500 MXN | ❌ "Referencia expirada" |
| TC-PAG-005 | Pago con saldo GestDeport | Saldo | $500 MXN | ✅ Confirmación inmediata |
| TC-PAG-006 | Saldo insuficiente | Saldo ($300) | $500 MXN | ❌ "Saldo insuficiente" |

### 7.2 Reembolsos por Cancelación

| ID | Escenario | Días Antes | Monto Original | Reembolso |
|----|-----------|------------|----------------|-----------|
| TC-PAG-007 | Cancelación anticipada | 10 días | $500 MXN | $500 MXN (100%) |
| TC-PAG-008 | Cancelación media | 5 días | $500 MXN | $250 MXN (50%) |
| TC-PAG-009 | Cancelación tardía | 2 días | $500 MXN | $0 (crédito) |
| TC-PAG-010 | No se presenta | 0 días | $500 MXN | $0 |

---

## 8. 📊 Matriz de Cobertura

### 8.1 Resumen de Casos

| Módulo | Positivos | Negativos | Límite | Total |
|--------|-----------|-----------|--------|-------|
| Inscripción | 10 | 7 | 2 | 19 |
| Descuentos | 6 | 0 | 0 | 6 |
| Presentación Examen | 10 | 5 | 7 | 22 |
| Calificación | 8 | 3 | 1 | 12 |
| Certificaciones | 6 | 3 | 2 | 11 |
| Zonas Geográficas | 7 | 3 | 4 | 14 |
| Pagos | 5 | 3 | 2 | 10 |
| **TOTAL** | **52** | **24** | **18** | **94** |

---

## Referencias

- [RF-008 - Certificación de Árbitros](../03-requerimientos/RF-008-certificacion-arbitros.md)
- [RF-004 - Registro de Árbitros](../03-requerimientos/RF-004-registro-arbitros.md)
- [CU-004 - Caso de Uso Árbitros](../06-casos-uso/CU-004-registro-arbitro.md)

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | TC-005-certificacion-arbitros.md |
| **Total de casos** | 94 |
| **Última revisión** | 26/02/2026 |
