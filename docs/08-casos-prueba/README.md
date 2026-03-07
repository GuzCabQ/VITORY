# 08 - Casos de Prueba (Test Cases)

---

## Descripción

Esta carpeta contiene los casos de prueba detallados para validar el correcto funcionamiento de todos los módulos del sistema GestDeport. Cada documento incluye escenarios positivos, negativos y de límite con los datos de entrada y resultados esperados.

---

## Catálogo de Documentos

| ID | Documento | Módulo | Casos | Estado |
|----|-----------|--------|-------|--------|
| TC-001 | [Autenticación](./TC-001-autenticacion.md) | Login, Registro, Contraseñas, Bloqueo | 91 | ✅ |
| TC-002 | [Equipos y Roster](./TC-002-equipos-roster.md) | Equipos, Invitaciones, Límites | 60 | ✅ |
| TC-003 | [Pagos y Reembolsos](./TC-003-pagos-reembolsos.md) | Pagos, Errores, Reembolsos, Cancelaciones | 86 | ✅ |
| TC-004 | [Notificaciones](./TC-004-notificaciones.md) | Push, Email, Pre-registro, Árbitros, Emergencias | 131 | ✅ |
| TC-005 | [Certificación Árbitros](./TC-005-certificacion-arbitros.md) | Exámenes, Inscripción, Zonas, Certificados | 94 | ✅ |

---

## Resumen de Cobertura

| Métrica | Valor |
|---------|-------|
| **Total de casos de prueba** | 462 |
| **Casos positivos** | 228 (49%) |
| **Casos negativos** | 163 (35%) |
| **Casos de límite** | 71 (16%) |

---

## Estructura de un Caso de Prueba

```markdown
| ID | Escenario | Datos de Entrada | Resultado Esperado | Mensaje |
|----|-----------|------------------|--------------------| --------|
| TC-XXX-001 | Descripción | Datos | ✅ Acepta / ❌ Rechaza | Mensaje al usuario |
```

### Iconos de Resultado

| Icono | Significado |
|-------|-------------|
| ✅ | Caso exitoso / Acepta |
| ❌ | Caso de error / Rechaza |
| ⚠️ | Advertencia / Caso especial |
| 🔒 | Bloqueo de seguridad |
| 🔴 | Prioridad crítica |
| 🟡 | Prioridad media |
| 🟢 | Prioridad baja |

---

## Ejecución de Pruebas

### Prioridad de Ejecución

1. **Críticos (P0):** Autenticación, Pagos
2. **Altos (P1):** Registro, Equipos, Inscripciones
3. **Medios (P2):** Notificaciones, Preferencias
4. **Bajos (P3):** UI/UX, Optimizaciones

### Ambientes de Prueba

| Ambiente | URL | Propósito |
|----------|-----|-----------|
| Development | localhost:3000 | Desarrollo activo |
| Staging | staging.gestdeport.com | QA y pruebas |
| Production | gestdeport.com | Solo smoke tests |

---

## Referencias Cruzadas

| Caso de Prueba | RF Relacionado | CU Relacionado |
|----------------|----------------|----------------|
| TC-001 | RF-001 | CU-001 |
| TC-002 | RF-002 | CU-002 |
| TC-003 | RF-003 | CU-003 |
| TC-004 | RF-001, RF-005 | Varios |
| TC-005 | RF-008, RF-009 | CU-004 |

---

## Próximos Casos de Prueba (Pendientes)

| ID | Módulo | Prioridad |
|----|--------|-----------|
| TC-006 | Torneos y Calendario | P1 |
| TC-007 | Partidos y Resultados | P1 |
| TC-008 | Información Médica | P2 |

---

*Documentación de pruebas para el proyecto GestDeport*
