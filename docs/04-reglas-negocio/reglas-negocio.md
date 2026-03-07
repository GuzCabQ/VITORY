# Reglas de Negocio - Sistema GestDeport

## Índice de Reglas de Negocio

Este documento consolida todas las reglas de negocio del sistema de gestión de torneos de Tocho Bandera.

### Navegación Rápida

| Sección | Enlace |
|---------|--------|
| Reglas de Jugadores | [RN-001-XX](#1-reglas-de-jugadores-rn-001-xx) |
| Reglas de Equipos | [RN-002-XX](#2-reglas-de-equipos-rn-002-xx) |
| Reglas de Inscripción | [RN-003-XX](#3-reglas-de-inscripción-rn-003-xx) |
| Reglas de Árbitros | [RN-004-XX](#4-reglas-de-árbitros-rn-004-xx) |
| Reglas de Torneos | [RN-005-XX](#5-reglas-de-torneos-rn-005-xx) |
| Reglas de Partidos | [RN-006-XX](#6-reglas-de-partidos-rn-006-xx) |

### Documentos Relacionados

- [Glosario de Términos](../02-glosario/glosario.md)
- [Casos de Uso](../06-casos-uso/README.md)
- [Requerimientos Funcionales](../03-requerimientos/)
- [Diagramas](../05-diagramas/)

---

## 1. Reglas de Jugadores (RN-001-XX)

> **Documentos relacionados:** [RF-001](../03-requerimientos/RF-001-registro-jugadores.md) | [CU-001](../06-casos-uso/CU-001-registro-jugador.md)

| ID | Regla | Prioridad |
|----|-------|-----------|
| RN-001-01 | El email debe ser único en el sistema | Alta |
| RN-001-02 | La edad mínima para registrarse es 6 años | Alta |
| RN-001-03 | El jugador debe verificar su email para activar la cuenta | Alta |
| RN-001-04 | Un jugador solo puede tener una cuenta activa | Alta |
| RN-001-05 | El peso es obligatorio para inscribirse en categorías +90kg | Media |
| RN-001-06 | La fecha de nacimiento determina automáticamente la categoría de edad | Alta |

---

## 2. Reglas de Equipos (RN-002-XX)

> **Documentos relacionados:** [RF-002](../03-requerimientos/RF-002-registro-equipos.md) | [CU-002](../06-casos-uso/CU-002-registro-equipo.md)

| ID | Regla | Prioridad |
|----|-------|-----------|
| RN-002-01 | El nombre del equipo debe ser único en el sistema | Alta |
| RN-002-02 | Solo jugadores registrados y verificados pueden crear equipos | Alta |
| RN-002-03 | El creador del equipo es automáticamente el capitán | Alta |
| RN-002-04 | Un equipo debe tener mínimo 5 jugadores para inscribirse a torneos | Alta |
| RN-002-05 | Un equipo puede tener máximo 15 jugadores en el roster | Alta |
| RN-002-06 | Un jugador puede pertenecer a múltiples equipos | Media |
| RN-002-07 | Un jugador solo puede ser capitán de un equipo a la vez | Alta |
| RN-002-08 | El capitán puede transferir el rol a otro jugador del equipo | Media |
| RN-002-09 | Los números de jersey deben ser únicos dentro del equipo | Media |
| RN-002-10 | Si el capitán abandona el equipo, debe asignar nuevo capitán primero | Alta |

---

## 3. Reglas de Inscripción (RN-003-XX)

> **Documentos relacionados:** [RF-003](../03-requerimientos/RF-003-inscripcion-torneos.md) | [CU-003](../06-casos-uso/CU-003-inscripcion-torneo.md)

| ID | Regla | Prioridad |
|----|-------|-----------|
| RN-003-01 | Solo el capitán puede inscribir al equipo | Alta |
| RN-003-02 | El torneo debe estar en estado "Abierto" para inscripciones | Alta |
| RN-003-03 | El roster del torneo debe tener mínimo 5 jugadores | Alta |
| RN-003-04 | El roster del torneo puede tener máximo 12 jugadores | Alta |
| RN-003-05 | Todos los jugadores del roster deben cumplir requisitos de categoría | Alta |
| RN-003-06 | Un equipo solo puede inscribirse una vez por categoría en el mismo torneo | Alta |
| RN-003-07 | El pago debe confirmarse antes de la fecha límite de inscripción | Alta |
| RN-003-08 | Si el cupo se llena, nuevas inscripciones van a lista de espera | Media |
| RN-003-09 | Las inscripciones en lista de espera se procesan por orden de llegada | Media |
| RN-003-10 | El capitán puede modificar el roster hasta 24 horas antes del primer partido | Media |
| RN-003-11 | Para categoría mixta, deben jugar mínimo 2 mujeres en cancha | Alta |
| RN-003-12 | Un jugador no puede estar inscrito en dos equipos del mismo torneo | Alta |

---

## 4. Reglas de Árbitros (RN-004-XX)

> **Documentos relacionados:** [RF-004](../03-requerimientos/RF-004-registro-arbitros.md) | [CU-004](../06-casos-uso/CU-004-registro-arbitro.md)

| ID | Regla | Prioridad |
|----|-------|-----------|
| RN-004-01 | Todo árbitro inicia como Novato | Alta |
| RN-004-02 | El ascenso requiere cumplir todos los requisitos del siguiente nivel | Alta |
| RN-004-03 | La calificación promedio se calcula sobre los últimos 50 partidos | Media |
| RN-004-04 | Un árbitro puede ser degradado si su calificación cae debajo del mínimo | Media |
| RN-004-05 | Los árbitros Master pueden rechazar asignaciones sin penalización | Baja |
| RN-004-06 | Un árbitro no puede arbitrar más de 4 partidos por jornada | Alta |
| RN-004-07 | Debe haber mínimo 1 hora entre partidos del mismo árbitro | Alta |
| RN-004-08 | Un árbitro no puede arbitrar si tiene conflicto de interés | Alta |
| RN-004-09 | Los partidos de playoffs requieren mínimo 2 árbitros | Alta |
| RN-004-10 | Las finales requieren 3 árbitros (1 principal + 2 de línea) | Alta |
| RN-004-11 | El árbitro puede declarar indisponibilidad con 48 horas de anticipación | Media |
| RN-004-12 | Cancelaciones tardías afectan la calificación del árbitro | Media |

---

## 5. Reglas de Torneos (RN-005-XX)

> **Documentos relacionados:** [RF-005](../03-requerimientos/RF-005-gestion-torneos.md)

| ID | Regla | Prioridad |
|----|-------|-----------|
| RN-005-01 | Solo administradores pueden crear torneos | Alta |
| RN-005-02 | La fecha de inscripción debe ser anterior a la fecha de inicio | Alta |
| RN-005-03 | El cupo mínimo para iniciar un torneo es 4 equipos | Alta |
| RN-005-04 | El cupo máximo depende de los recursos disponibles | Alta |
| RN-005-05 | Un torneo puede tener múltiples categorías | Media |
| RN-005-06 | El formato determina la cantidad mínima de partidos | Alta |
| RN-005-07 | No se puede modificar el formato después de iniciar inscripciones | Alta |
| RN-005-08 | Se puede extender la fecha de inscripción si hay cupo disponible | Media |
| RN-005-09 | Un torneo cancelado no puede reactivarse | Alta |
| RN-005-10 | Los resultados deben registrarse dentro de 24 horas del partido | Alta |

---

## 6. Reglas de Partidos (RN-006-XX)

> **Documentos relacionados:** [RF-006](../03-requerimientos/RF-006-gestion-partidos.md) | [CU-005](../06-casos-uso/CU-005-registro-resultado.md)

| ID | Regla | Prioridad |
|----|-------|-----------|
| RN-006-01 | Un equipo no puede tener 2 partidos el mismo día | Alta |
| RN-006-02 | Debe haber mínimo 2 horas entre partidos del mismo equipo | Alta |
| RN-006-03 | Los partidos de playoffs se programan después de la fase regular | Alta |
| RN-006-04 | Un partido requiere mínimo 1 árbitro asignado para iniciar | Alta |
| RN-006-05 | Solo el árbitro asignado puede registrar el resultado | Alta |
| RN-006-06 | El resultado debe registrarse dentro de 24 horas | Alta |
| RN-006-07 | Un partido puede reprogramarse hasta 48 horas antes | Media |
| RN-006-08 | Si un equipo no se presenta, se declara forfeit (3-0 al rival) | Alta |
| RN-006-09 | Los empates en fase regular se mantienen; en playoffs hay tiempo extra | Alta |
| RN-006-10 | Las finales requieren 3 árbitros | Alta |

---

## 7. Reglas de Categorías (RN-CAT-XX)

| ID | Regla | Categoría | Restricción |
|----|-------|-----------|-------------|
| RN-CAT-01 | Varonil | Solo hombres | Género = Masculino |
| RN-CAT-02 | Femenil | Solo mujeres | Género = Femenino |
| RN-CAT-03 | Mixto | Mínimo 2 mujeres en cancha | En cada jugada |
| RN-CAT-04 | Infantil | Edad 8-12 años | Todos los jugadores |
| RN-CAT-05 | Juvenil | Edad 13-17 años | Todos los jugadores |
| RN-CAT-06 | Adultos | Edad 18+ años | Sin límite superior |
| RN-CAT-07 | Veteranos | Edad 35+ años | Todos los jugadores |
| RN-CAT-08 | Especial +90kg | Peso mínimo 90kg | Todos los jugadores |

---

## 8. Reglas de Puntuación (RN-PTS-XX)

| ID | Regla | Descripción |
|----|-------|-------------|
| RN-PTS-01 | Victoria: 3 puntos | En tabla de posiciones |
| RN-PTS-02 | Empate: 1 punto | En tabla de posiciones |
| RN-PTS-03 | Derrota: 0 puntos | En tabla de posiciones |
| RN-PTS-04 | Forfeit perdedor: -1 punto adicional | Penalización por no presentarse |
| RN-PTS-05 | Touchdown: 6 puntos | En marcador del partido |
| RN-PTS-06 | Conversión corta: 1 punto | Desde 5 yardas |
| RN-PTS-07 | Conversión larga: 2 puntos | Desde 10 yardas |
| RN-PTS-08 | Safety: 2 puntos | Para la defensa |

---

## 9. Reglas de Desempate (RN-DES-XX)

Criterios de desempate en tabla de posiciones (en orden):

| Orden | Criterio | Descripción |
|-------|----------|-------------|
| 1 | Puntos | Mayor cantidad de puntos |
| 2 | Diferencia de puntos | Puntos a favor - puntos en contra |
| 3 | Enfrentamiento directo | Resultado entre los empatados |
| 4 | Puntos a favor | Mayor cantidad de puntos anotados |
| 5 | Puntos en contra | Menor cantidad de puntos recibidos |
| 6 | Sorteo | En caso de empate total |

---

## 10. Reglas de Rangos de Árbitros (RN-ARB-XX)

| Rango | Nivel | Requisitos para Ascenso | Partidos Permitidos |
|-------|-------|-------------------------|---------------------|
| Novato | 1 | - | Solo prácticas |
| Junior | 2 | 10 partidos + examen básico ($300 MXN) | Fase Regular local |
| Senior | 3 | 30 partidos + eval ≥4.0 + examen ($500 MXN) | Hasta Cuartos |
| Elite | 4 | 80 partidos + eval ≥4.3 + examen ($800 MXN) | Semifinales, Finales |
| Master | 5 | 150 partidos + eval ≥4.6 + examen ($1,200 MXN) | Todo + Nacional |

---

## 11. Reglas de Certificación de Árbitros (RN-CERT-XX)

> **Documentos relacionados:** [RF-008](../03-requerimientos/RF-008-certificacion-arbitros.md)

| ID | Regla | Prioridad |
|----|-------|-----------|
| RN-CERT-01 | Solo puede presentar examen si cumple todos los requisitos previos | Alta |
| RN-CERT-02 | Reintento de examen permitido después de 30 días | Alta |
| RN-CERT-03 | Certificaciones Junior/Senior vigentes 2 años; Elite/Master 1 año | Alta |
| RN-CERT-04 | Descuento 10% por pronto pago (30+ días anticipación) | Media |
| RN-CERT-05 | Descuento 50% en reintento de examen | Media |
| RN-CERT-06 | Descuento 20% por renovación anticipada (60+ días antes de vencer) | Media |
| RN-CERT-07 | Cancelación >7 días: 100% reembolso; 3-7 días: 50%; <3 días: crédito | Alta |
| RN-CERT-08 | Examen requiere cámara activa (proctoring) | Alta |
| RN-CERT-09 | 2 desconexiones durante examen = examen anulado | Alta |
| RN-CERT-10 | Árbitro descalificado por trampa: ban de 90 días | Alta |

---

## 12. Reglas de Zonas Geográficas (RN-ZON-XX)

> **Documentos relacionados:** [RF-009](../03-requerimientos/RF-009-clasificacion-geografica.md)

| ID | Regla | Prioridad |
|----|-------|-----------|
| RN-ZON-01 | Torneos locales solo aceptan equipos de la zona definida | Alta |
| RN-ZON-02 | Árbitros Junior solo arbitran en zona local + 1 adyacente | Alta |
| RN-ZON-03 | Árbitros Senior pueden arbitrar en todo el circuito | Alta |
| RN-ZON-04 | Árbitros Elite pueden arbitrar en toda la ciudad | Alta |
| RN-ZON-05 | Solo árbitros Master pueden arbitrar a nivel nacional | Alta |
| RN-ZON-06 | Torneos zonales requieren árbitros Senior mínimo | Alta |
| RN-ZON-07 | Finales de ciudad requieren árbitros Elite mínimo | Alta |
| RN-ZON-08 | Torneos nacionales requieren árbitros Master | Alta |
| RN-ZON-09 | Un árbitro debe tener zona principal asignada | Alta |
| RN-ZON-10 | Zonas adyacentes se determinan por proximidad geográfica | Media |

### Matriz de Zonas por Rango de Árbitro

| Rango | Zona Principal | Adyacentes | Circuito | Ciudad | Nacional |
|-------|----------------|------------|----------|--------|----------|
| ⚪ Novato | ✅ (asistente) | ❌ | ❌ | ❌ | ❌ |
| 🟢 Junior | ✅ | ✅ (1) | ❌ | ❌ | ❌ |
| 🔵 Senior | ✅ | ✅ | ✅ | ❌ | ❌ |
| 🟣 Elite | ✅ | ✅ | ✅ | ✅ | ❌ |
| 🟡 Master | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## 13. Reglas de Notificaciones y Pre-Registro (RN-NOT-XX)

> **Documentos relacionados:** [RF-010](../03-requerimientos/RF-010-sistema-notificaciones.md)

| ID | Regla | Prioridad |
|----|-------|-----------|
| RN-NOT-01 | Pre-registro reserva el lugar por 72 horas máximo | Alta |
| RN-NOT-02 | Pre-registro expirado libera el lugar automáticamente | Alta |
| RN-NOT-03 | Recordatorio de partido se envía 48h y 24h antes | Alta |
| RN-NOT-04 | Recordatorio incluye fecha, hora, sede y rival | Alta |
| RN-NOT-05 | Respetar horario de silencio configurado por usuario | Media |
| RN-NOT-06 | Notificación de apertura solo a equipos de la zona | Alta |
| RN-NOT-07 | Pre-registro permite continuar con roster incompleto | Media |
| RN-NOT-08 | Capitán puede ver confirmaciones de asistencia | Media |
| RN-NOT-09 | Cambio de sede/horario notifica con prioridad crítica | Alta |
| RN-NOT-10 | Usuario puede desactivar tipos específicos de notificaciones | Media |
| RN-NOT-11 | Cambio <2h: Push + SMS + WhatsApp, ignorar horario silencio | Alta |
| RN-NOT-12 | Reintento automático si no confirma en 15 minutos | Alta |
| RN-NOT-13 | Escalar a capitán si jugador no confirma en 60 minutos | Alta |
| RN-NOT-14 | Escalar a organizador si no hay confirmación en 90 minutos | Alta |
| RN-NOT-15 | Registrar log de cada notificación crítica enviada | Alta |
| RN-NOT-16 | Árbitro debe confirmar en 15 min si puede asistir a cambio de sede | Alta |
| RN-NOT-17 | Búsqueda de reemplazo inicia inmediatamente si árbitro cancela | Alta |
| RN-NOT-18 | Árbitros de guardia reciben bono de disponibilidad $150/día | Media |
| RN-NOT-19 | Bono de urgencia +25% para reemplazos con <6 horas | Media |
| RN-NOT-20 | Compensación al árbitro según tiempo de anticipación de cancelación | Alta |

### Compensación a Árbitros por Cancelación de Partido

| Tiempo Antes | Compensación |
|--------------|--------------|
| > 48 horas | 0% |
| 24-48 horas | 25% de tarifa |
| 12-24 horas | 50% de tarifa |
| < 12 horas | 75% de tarifa |
| < 3 horas | 100% de tarifa |

### Prioridad de Búsqueda de Árbitro Reemplazo

| Tiempo Antes | Prioridad | Alcance | Bono |
|--------------|-----------|---------|------|
| > 24 horas | Normal | Zona del partido | 0% |
| 12-24 horas | Alta | Zona + adyacentes | +10% |
| 6-12 horas | Urgente | Toda la ciudad | +15% |
| < 6 horas | Emergencia | Ciudad + guardia | +25% |

### Flujo de Pre-Registro

```
┌─────────────────────────────────────────────────────────────────────────┐
│  ESTADOS DEL PRE-REGISTRO                                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   [ACTIVO] ──────► [CONVERTIDO] ✅                                      │
│      │                 │                                                 │
│      │ (72h sin pago)  │ (pago confirmado)                              │
│      ▼                 │                                                 │
│  [EXPIRADO] ◄──────────┘                                                │
│      │                                                                   │
│      └──► Lugar liberado, puede pre-registrar de nuevo                  │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Cronograma de Recordatorios de Partido

| Momento | Tipo | Canal | Prioridad |
|---------|------|-------|-----------|
| 72h antes (si pre-reg sin pago) | Recordatorio de pago | Push + Email | Media |
| 48h antes | Recordatorio de partido | Push | Normal |
| 24h antes | Recordatorio urgente | Push (alta prioridad) | Alta |
| Día del partido | Si hay cambio | Push + Email | Crítica |

---

## Matriz de Validación por Categoría

```
┌─────────────┬─────────┬─────────┬───────┬──────────┬─────────┬───────────┬──────────┐
│             │ Varonil │ Femenil │ Mixto │ Infantil │ Juvenil │ Veteranos │ +90kg    │
├─────────────┼─────────┼─────────┼───────┼──────────┼─────────┼───────────┼──────────┤
│ Género M    │    ✅   │    ❌   │  ✅   │    ✅    │   ✅    │    ✅     │    ✅    │
│ Género F    │    ❌   │    ✅   │  ✅*  │    ✅    │   ✅    │    ✅     │    ✅    │
│ Edad 8-12   │    ✅   │    ✅   │  ✅   │    ✅    │   ❌    │    ❌     │    ❌    │
│ Edad 13-17  │    ✅   │    ✅   │  ✅   │    ❌    │   ✅    │    ❌     │    ✅    │
│ Edad 18-34  │    ✅   │    ✅   │  ✅   │    ❌    │   ❌    │    ❌     │    ✅    │
│ Edad 35+    │    ✅   │    ✅   │  ✅   │    ❌    │   ❌    │    ✅     │    ✅    │
│ Peso <90kg  │    ✅   │    ✅   │  ✅   │    ✅    │   ✅    │    ✅     │    ❌    │
│ Peso ≥90kg  │    ✅   │    ✅   │  ✅   │    ✅    │   ✅    │    ✅     │    ✅    │
└─────────────┴─────────┴─────────┴───────┴──────────┴─────────┴───────────┴──────────┘

* Mixto requiere mínimo 2 mujeres en cancha por jugada
```

---

## Diagrama de Validaciones

```mermaid
flowchart TD
    subgraph VALIDACION["🔍 Validación de Inscripción"]
        A[Equipo solicita inscripción] --> B{¿Torneo abierto?}
        B -->|No| X1[❌ Rechazado]
        B -->|Sí| C{¿Hay cupo?}
        C -->|No| X2[⏳ Lista espera]
        C -->|Sí| D{¿Mín 5 jugadores?}
        D -->|No| X3[❌ Roster incompleto]
        D -->|Sí| E{¿Máx 12 jugadores?}
        E -->|No| X4[❌ Excede límite]
        E -->|Sí| F[Validar categoría]
        
        F --> G{¿Categoría?}
        G -->|Varonil| H{¿Todos masculinos?}
        G -->|Femenil| I{¿Todas femeninas?}
        G -->|Mixto| J{¿Mín 2 mujeres?}
        G -->|Infantil| K{¿Todos 8-12?}
        G -->|Juvenil| L{¿Todos 13-17?}
        G -->|Veteranos| M{¿Todos 35+?}
        G -->|+90kg| N{¿Todos ≥90kg?}
        
        H -->|No| X5[❌ Género inválido]
        I -->|No| X5
        J -->|No| X6[❌ Faltan mujeres]
        K -->|No| X7[❌ Edad fuera rango]
        L -->|No| X7
        M -->|No| X7
        N -->|No| X8[❌ Peso insuficiente]
        
        H -->|Sí| O{¿Jugador en otro equipo?}
        I -->|Sí| O
        J -->|Sí| O
        K -->|Sí| O
        L -->|Sí| O
        M -->|Sí| O
        N -->|Sí| O
        
        O -->|Sí| X9[❌ Jugador duplicado]
        O -->|No| P[✅ Validación OK]
        P --> Q[Procesar pago]
    end
```
