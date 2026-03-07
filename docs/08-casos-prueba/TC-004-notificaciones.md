# TC-004: Casos de Prueba - Notificaciones

---

## Índice del Documento

- [1. 📋 Información General](#1--información-general)
- [2. 🔔 Notificaciones Push](#2--notificaciones-push)
- [3. 📧 Notificaciones por Email](#3--notificaciones-por-email)
- [4. 🏆 Notificaciones de Torneos](#4--notificaciones-de-torneos)
- [5. ⚽ Notificaciones de Partidos](#5--notificaciones-de-partidos)
- [6. 📝 Pre-Registro y Apartado de Lugar](#6--pre-registro-y-apartado-de-lugar)
- [7. ⏰ Recordatorios de Partido (48h y 24h)](#7--recordatorios-de-partido-48h-y-24h)
- [8. 🚨 Cambios de Último Momento](#8--cambios-de-último-momento)
- [9. 👨‍⚖️ Comunicación con Árbitros](#9--comunicación-con-árbitros)
- [10. ⚙️ Preferencias de Usuario](#10--preferencias-de-usuario)
- [11. 📊 Matriz de Cobertura](#11--matriz-de-cobertura)

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **Documento** | TC-004 |
| **Módulo** | Sistema de Notificaciones |
| **Versión** | v1.0.0 |
| **Fecha** | 26/02/2026 |

### 1.1 Tipos de Notificaciones

| Tipo | Canal | Prioridad |
|------|-------|-----------|
| Apertura de torneo | Push + Email | Alta |
| Recordatorio de partido | Push + Email | Alta |
| Resultado de partido | Push | Media |
| Invitación a equipo | Push + Email | Alta |
| Cambio de horario | Push + Email | Crítica |
| Cancelación de torneo | Push + Email + SMS | Crítica |
| Promociones | Email | Baja |

---

## 2. 🔔 Notificaciones Push

### 2.1 Configuración de Permisos

| ID | Escenario | Condición | Resultado Esperado | Mensaje |
|----|-----------|-----------|--------------------| --------|
| TC-NTF-001 | Solicitar permiso (primera vez) | App instalada | ✅ Muestra diálogo | "¿Permitir notificaciones?" |
| TC-NTF-002 | Permiso concedido | Usuario acepta | ✅ Registra token | Notificaciones activadas |
| TC-NTF-003 | Permiso denegado | Usuario rechaza | ⚠️ Funciona sin push | "Puedes activar en Configuración" |
| TC-NTF-004 | Permiso revocado después | Usuario desactiva en OS | ⚠️ Continúa con email | - |

### 2.2 Recepción de Push

| ID | Escenario | Condición | Resultado Esperado |
|----|-----------|-----------|-------------------|
| TC-NTF-005 | App en foreground | App abierta | Muestra banner in-app |
| TC-NTF-006 | App en background | App minimizada | Notificación del sistema |
| TC-NTF-007 | App cerrada | App no corriendo | Notificación del sistema |
| TC-NTF-008 | Modo No Molestar | DND activo | Respeta configuración del sistema |

### 2.3 Acciones de Push

| ID | Escenario | Acción | Resultado Esperado |
|----|-----------|--------|-------------------|
| TC-NTF-009 | Tap en notificación | Usuario toca | Abre pantalla relevante |
| TC-NTF-010 | Notificación de partido | Tap | Abre detalle del partido |
| TC-NTF-011 | Notificación de invitación | Tap | Abre pantalla de invitaciones |
| TC-NTF-012 | Dismiss notificación | Usuario descarta | Se marca como leída |

---

## 3. 📧 Notificaciones por Email

### 3.1 Emails Transaccionales

| ID | Escenario | Trigger | Contenido | Tiempo de envío |
|----|-----------|---------|-----------|-----------------|
| TC-EML-001 | Bienvenida | Registro exitoso | Instrucciones, verificación | Inmediato |
| TC-EML-002 | Verificación de email | Registro | Link de verificación | Inmediato |
| TC-EML-003 | Recuperar contraseña | Solicitud usuario | Link de reset | Inmediato |
| TC-EML-004 | Contraseña cambiada | Cambio exitoso | Confirmación | Inmediato |
| TC-EML-005 | Confirmación de pago | Pago exitoso | Recibo | Inmediato |

### 3.2 Emails de Torneo

| ID | Escenario | Trigger | Destinatarios | Tiempo de envío |
|----|-----------|---------|---------------|-----------------|
| TC-EML-006 | Nuevo torneo abierto | Torneo publicado | Todos los usuarios (opt-in) | Inmediato |
| TC-EML-007 | Torneo por iniciar | 3 días antes | Equipos inscritos | Programado |
| TC-EML-008 | Calendario publicado | Org publica | Equipos inscritos | Inmediato |
| TC-EML-009 | Cambio de fecha | Org modifica | Equipos afectados | Inmediato |
| TC-EML-010 | Torneo cancelado | Org cancela | Todos los inscritos | Inmediato |

### 3.3 Validación de Emails

| ID | Escenario | Condición | Resultado Esperado | Mensaje |
|----|-----------|-----------|--------------------| --------|
| TC-EML-011 | Email válido enviado | Dirección correcta | ✅ Enviado | - |
| TC-EML-012 | Email bounce | Dirección inválida | ⚠️ Marca bounce | Actualiza estado |
| TC-EML-013 | Email spam | Marcado como spam | ⚠️ Alerta | Considera desuscribir |
| TC-EML-014 | Unsubscribe | Usuario se desuscribe | ✅ Desactiva | No más emails promocionales |

---

## 4. 🏆 Notificaciones de Torneos

### 4.1 Apertura de Inscripciones

| ID | Escenario | Destinatarios | Canal | Contenido |
|----|-----------|---------------|-------|-----------|
| TC-TOR-001 | Nuevo torneo (categoría usuario) | Usuarios de esa categoría | Push + Email | "¡Nuevo torneo [Nombre]! Inscripciones abiertas" |
| TC-TOR-002 | Nuevo torneo (zona geográfica) | Usuarios cercanos | Push | "Nuevo torneo cerca de ti" |
| TC-TOR-003 | Últimos lugares | Todos los interesados | Push | "¡Últimos 3 lugares para [Torneo]!" |
| TC-TOR-004 | Inscripciones cerradas | Usuarios sin inscribir | Email | "Las inscripciones han cerrado" |

### 4.2 Durante el Torneo

| ID | Escenario | Trigger | Destinatarios | Contenido |
|----|-----------|---------|---------------|-----------|
| TC-TOR-005 | Torneo inicia mañana | 1 día antes | Equipos inscritos | "Tu torneo comienza mañana" |
| TC-TOR-006 | Calendario disponible | Publicación | Equipos inscritos | "El calendario está disponible" |
| TC-TOR-007 | Cambio en calendario | Modificación | Equipos afectados | "Cambio en tu horario de partido" |
| TC-TOR-008 | Resultado publicado | Árbitro registra | Equipos del partido | "Resultado: [Local] vs [Visitante]" |
| TC-TOR-009 | Avance a playoffs | Clasificación | Equipo clasificado | "¡Felicidades! Clasificaste a playoffs" |
| TC-TOR-010 | Eliminado de playoffs | Eliminación | Equipo eliminado | "Tu participación en [Torneo] ha terminado" |
| TC-TOR-011 | Campeón del torneo | Final jugada | Equipo ganador | "🏆 ¡Felicidades Campeones!" |

### 4.3 Cancelaciones y Cambios

| ID | Escenario | Canal | Urgencia | Contenido |
|----|-----------|-------|----------|-----------|
| TC-TOR-012 | Torneo cancelado | Push + Email + SMS | 🔴 Crítica | "IMPORTANTE: [Torneo] ha sido cancelado" |
| TC-TOR-013 | Torneo reprogramado | Push + Email | 🔴 Crítica | "[Torneo] se ha reprogramado al [fecha]" |
| TC-TOR-014 | Cambio de sede | Push + Email | 🔴 Crítica | "Nueva sede: [Dirección]" |
| TC-TOR-015 | Partido suspendido | Push + SMS | 🔴 Crítica | "Tu partido ha sido suspendido" |

---

## 5. ⚽ Notificaciones de Partidos

### 5.1 Recordatorios de Partido

| ID | Escenario | Tiempo Antes | Canal | Contenido |
|----|-----------|--------------|-------|-----------|
| TC-PAR-001 | Recordatorio 24h | 24 horas | Push + Email | "Mañana juegas vs [Rival] a las [hora]" |
| TC-PAR-002 | Recordatorio 3h | 3 horas | Push | "En 3 horas: [Local] vs [Visitante]" |
| TC-PAR-003 | Recordatorio 1h | 1 hora | Push | "Tu partido comienza en 1 hora" |
| TC-PAR-004 | Partido iniciando | 0 minutos | Push | "¡Tu partido está por comenzar!" |

### 5.2 Durante el Partido

| ID | Escenario | Trigger | Destinatarios | Contenido |
|----|-----------|---------|---------------|-----------|
| TC-PAR-005 | Partido iniciado | Árbitro marca inicio | Roster + Seguidores | "El partido ha comenzado" |
| TC-PAR-006 | Gol/Touchdown | Anotación registrada | Roster + Seguidores | "⚡ Touchdown de [Jugador]!" |
| TC-PAR-007 | Medio tiempo | Mitad del partido | Roster | "Medio tiempo: [Marcador]" |
| TC-PAR-008 | Partido finalizado | Árbitro marca fin | Roster + Seguidores | "Final: [Local] [X] - [Y] [Visitante]" |

### 5.3 Cambios de Partido

| ID | Escenario | Canal | Destinatarios | Contenido |
|----|-----------|-------|---------------|-----------|
| TC-PAR-009 | Cambio de horario | Push + Email | Ambos equipos | "Tu partido se movió a [nueva hora]" |
| TC-PAR-010 | Cambio de campo | Push + Email | Ambos equipos | "Nueva ubicación: [Campo]" |
| TC-PAR-011 | Partido pospuesto | Push + Email | Ambos equipos | "Tu partido ha sido pospuesto" |
| TC-PAR-012 | Nueva fecha asignada | Push + Email | Ambos equipos | "Partido reprogramado: [fecha y hora]" |

---

## 6. 📝 Pre-Registro y Apartado de Lugar

### 6.1 Notificación de Apertura de Torneo

| ID | Escenario | Destinatarios | Resultado Esperado |
|----|-----------|---------------|-------------------|
| TC-PRE-001 | Torneo abierto en zona del usuario | Capitanes de equipos en zona | Push + Email con link a bases |
| TC-PRE-002 | Torneo abierto, usuario fuera de zona | Usuario de otra zona | ❌ No recibe notificación |
| TC-PRE-003 | Usuario desactivó notif. de torneos | Usuario con push_torneos=false | ❌ No recibe push |
| TC-PRE-004 | Link a bases en notificación | Usuario tap en notificación | Abre pantalla de bases y condiciones |

### 6.2 Proceso de Pre-Registro

| ID | Escenario | Acción | Resultado Esperado |
|----|-----------|--------|-------------------|
| TC-PRE-005 | Pre-registro exitoso | Capitán aparta lugar | ✅ Lugar reservado 72h |
| TC-PRE-006 | Confirmación de pre-registro | Pre-registro creado | Push + Email de confirmación |
| TC-PRE-007 | Equipo sin requisitos completos | 6 jugadores (min 8) | ⚠️ Permite pre-registro con advertencia |
| TC-PRE-008 | Equipo ya pre-registrado | Intenta de nuevo | ❌ "Ya tienes un pre-registro activo" |
| TC-PRE-009 | Torneo sin cupo | Cupo lleno | ❌ "No hay lugares disponibles" |

### 6.3 Recordatorios de Pago (Pre-Registro)

| ID | Escenario | Tiempo | Canal | Mensaje |
|----|-----------|--------|-------|---------|
| TC-PRE-010 | Recordatorio 48h antes de expirar | 24h después de pre-registro | Push | "Tu lugar expira en 48h, completa tu pago" |
| TC-PRE-011 | Recordatorio 24h antes de expirar | 48h después de pre-registro | Push | "⏰ ¡Últimas 24h! Completa tu inscripción" |
| TC-PRE-012 | Pre-registro expirado | 72h sin pago | Push + Email | "Tu pre-registro ha expirado" |

### 6.4 Conversión de Pre-Registro

| ID | Escenario | Condición | Resultado Esperado |
|----|-----------|-----------|-------------------|
| TC-PRE-013 | Pago completado en tiempo | Pago antes de 72h | ✅ Inscripción confirmada |
| TC-PRE-014 | Pago después de expirar | Después de 72h | ❌ Debe pre-registrar de nuevo |
| TC-PRE-015 | Confirmación de inscripción | Pago exitoso | Push + Email "¡Inscripción confirmada!" |

---

## 7. ⏰ Recordatorios de Partido (48h y 24h)

### 7.1 Recordatorio 48 Horas Antes

| ID | Escenario | Destinatarios | Canal | Contenido |
|----|-----------|---------------|-------|-----------|
| TC-REC-001 | Recordatorio 48h enviado | Todos los jugadores del roster | Push | "⚽ Partido en 2 días vs [Rival]" |
| TC-REC-002 | Incluye sede y horario | Jugadores | Push | "[Fecha] [Hora] • [Campo], [Zona]" |
| TC-REC-003 | Capitán recibe extra | Capitán del equipo | Push + Email | Incluye lista de convocados |
| TC-REC-004 | Árbitro notificado | Árbitro asignado | Push + Email | Detalles del partido a arbitrar |

### 7.2 Recordatorio 24 Horas Antes

| ID | Escenario | Destinatarios | Canal | Contenido |
|----|-----------|---------------|-------|-----------|
| TC-REC-005 | Recordatorio 24h (alta prioridad) | Todos los jugadores | Push (alta) | "⚽ ¡Mañana juegan! vs [Rival]" |
| TC-REC-006 | Link a Google Maps | Jugadores | Push | Acción "Cómo llegar" con coordenadas |
| TC-REC-007 | Botón confirmar asistencia | Jugadores | Push | Acción "Confirmar asistencia" |
| TC-REC-008 | Recordatorio sábado para domingo | Partido domingo 10am | Push sábado 10am | Respetar 24h exactas |

### 7.3 Confirmación de Asistencia

| ID | Escenario | Acción | Resultado Esperado |
|----|-----------|--------|-------------------|
| TC-REC-009 | Jugador confirma asistencia | Tap en "Confirmar" | Estado = "Confirmado ✅" |
| TC-REC-010 | Jugador indica que no asistirá | Tap en "No puedo asistir" | Estado = "No asistirá ❌" |
| TC-REC-011 | Capitán ve resumen | Accede a partido | Ve conteo: 8 confirmados, 2 pendientes |
| TC-REC-012 | Notificar capitán de cambios | Jugador confirma/declina | Capitán recibe actualización |

### 7.4 Casos Especiales de Recordatorios

| ID | Escenario | Condición | Resultado Esperado |
|----|-----------|-----------|-------------------|
| TC-REC-013 | Usuario en horario silencio | Recordatorio a las 23:00 | ⏳ Se encola para las 08:00 |
| TC-REC-014 | Partido reprogramado antes de 48h | Cambio de fecha | Nuevos recordatorios según nueva fecha |
| TC-REC-015 | Jugador agregado después de 48h | Nuevo en roster | Recibe recordatorio inmediato |
| TC-REC-016 | Cambio de sede después de recordatorio | Cambio crítico | Push INMEDIATO "Nueva sede: [dirección]" |

---

## 8. 🚨 Cambios de Último Momento

### 8.1 Cambio de Sede

| ID | Escenario | Tiempo Antes | Canales | Resultado |
|----|-----------|--------------|---------|-----------|
| TC-CRI-001 | Cambio sede <2h | 90 min | Push+SMS+WhatsApp | Ignora horario silencio |
| TC-CRI-002 | Cambio sede 2-6h | 4 horas | Push+Email+SMS | Ignora horario silencio |
| TC-CRI-003 | Cambio sede 6-24h | 12 horas | Push+Email | Ignora horario silencio |
| TC-CRI-004 | Cambio sede >24h | 36 horas | Push+Email | Respeta preferencias |

### 8.2 Cambio de Horario

| ID | Escenario | Tiempo Antes | Contenido | Resultado |
|----|-----------|--------------|-----------|-----------|
| TC-CRI-005 | Cambio horario urgente | 2 horas | Nuevo horario + misma sede | Push crítico |
| TC-CRI-006 | Partido adelantado | 24 horas | Hora anterior → hora nueva | Push + Email |
| TC-CRI-007 | Partido retrasado | 3 horas | Por lluvia | Push + SMS |

### 8.3 Suspensión/Cancelación

| ID | Escenario | Motivo | Notificación | Info Adicional |
|----|-----------|--------|--------------|----------------|
| TC-CRI-008 | Partido suspendido | Clima | Push crítico | "Nueva fecha por confirmar" |
| TC-CRI-009 | Partido cancelado | Campo no disponible | Push + Email | "Inscripción vigente" |
| TC-CRI-010 | Torneo cancelado | Organizador cancela | Push + Email + SMS | Info reembolso |

### 8.4 Confirmación de Lectura

| ID | Escenario | Tiempo Sin Confirmar | Acción Automática |
|----|-----------|---------------------|-------------------|
| TC-CRI-011 | Sin confirmar 15 min | 15 min | Reenviar push alta prioridad |
| TC-CRI-012 | Sin confirmar 30 min | 30 min | Enviar SMS |
| TC-CRI-013 | Sin confirmar 45 min | 45 min | Enviar WhatsApp |
| TC-CRI-014 | Sin confirmar 60 min | 60 min | Notificar capitán |
| TC-CRI-015 | Sin confirmar 90 min | 90 min | Escalar a organizador |

### 8.5 Tracking de Notificaciones

| ID | Escenario | Acción | Resultado Esperado |
|----|-----------|--------|-------------------|
| TC-CRI-016 | Usuario confirma "Entendido" | Tap en acción | Estado = Confirmado ✅ |
| TC-CRI-017 | Organizador ve tracking | Accede a panel | Ve % confirmados en tiempo real |
| TC-CRI-018 | Reenvío a pendientes | Organizador solicita | Reenvía solo a no confirmados |

---

## 9. 👨‍⚖️ Comunicación con Árbitros

### 9.1 Notificación a Árbitros en Cambios

| ID | Escenario | Cambio | Resultado Esperado |
|----|-----------|--------|-------------------|
| TC-ARB-001 | Cambio de sede notifica al árbitro | Nueva sede | Push crítico + Email + SMS |
| TC-ARB-002 | Árbitro confirma que puede asistir | Tap "Puedo asistir" | Estado = Confirmado |
| TC-ARB-003 | Árbitro indica que no puede | Tap "No puedo" | Inicia búsqueda de reemplazo |
| TC-ARB-004 | Partido suspendido | Cancelación | Libera slot + info compensación |

### 9.2 Búsqueda de Reemplazo

| ID | Escenario | Tiempo Antes | Alcance Búsqueda | Bono |
|----|-----------|--------------|------------------|------|
| TC-ARB-005 | Reemplazo normal | 36 horas | Zona del partido | 0% |
| TC-ARB-006 | Reemplazo urgente | 8 horas | Ciudad completa | +15% |
| TC-ARB-007 | Reemplazo emergencia | 2 horas | Ciudad + guardia | +25% |
| TC-ARB-008 | Activar guardia | < 6 horas | Lista de guardia | Llamada automática |

### 9.3 Árbitros de Guardia

| ID | Escenario | Acción | Resultado |
|----|-----------|--------|-----------|
| TC-ARB-009 | Árbitro se registra como guardia | Acepta términos | Recibe bono disponibilidad |
| TC-ARB-010 | Guardia recibe solicitud | Emergencia detectada | Llamada + Push simultáneos |
| TC-ARB-011 | Guardia acepta partido | En 10 min | Asignación confirmada |
| TC-ARB-012 | Guardia no responde | > 10 min | Llamar al siguiente |

### 9.4 Compensación por Cancelación

| ID | Escenario | Tiempo Cancelación | Compensación |
|----|-----------|-------------------|--------------|
| TC-ARB-013 | Cancelación anticipada | 72 horas antes | 0% |
| TC-ARB-014 | Cancelación media | 20 horas antes | 25% |
| TC-ARB-015 | Cancelación tardía | 8 horas antes | 50% |
| TC-ARB-016 | Cancelación muy tardía | 2 horas antes | 75% |
| TC-ARB-017 | Cancelación en camino | 1 hora antes | 100% |

### 9.5 Notificación a Equipos de Cambio de Árbitro

| ID | Escenario | Contenido | Canal |
|----|-----------|-----------|-------|
| TC-ARB-018 | Nuevo árbitro asignado | Nombre, nivel, calificación | Push |
| TC-ARB-019 | Partido sin árbitro | Búsqueda en curso | Push info |
| TC-ARB-020 | Árbitro retrasado | ETA actualizado | Push |

---

## 10. ⚙️ Preferencias de Usuario

### 6.1 Configuración de Notificaciones

| ID | Escenario | Configuración | Resultado Esperado |
|----|-----------|---------------|-------------------|
| TC-PRF-001 | Todas activadas | Default | Recibe todas |
| TC-PRF-002 | Solo críticas | Solo partidos/torneos | No recibe promociones |
| TC-PRF-003 | Sin push | Email only | Solo emails |
| TC-PRF-004 | Sin email | Push only | Solo push |
| TC-PRF-005 | Todas desactivadas | Mute all | No recibe nada (excepto transaccionales) |

### 6.2 Horarios de Notificaciones

| ID | Escenario | Configuración | Resultado Esperado |
|----|-----------|---------------|-------------------|
| TC-PRF-006 | Horario permitido | 9:00-21:00 | Notifica en horario |
| TC-PRF-007 | Fuera de horario | 23:00 | Encola para mañana (excepto críticas) |
| TC-PRF-008 | Notificación crítica | Cualquier hora | Siempre notifica |
| TC-PRF-009 | Zona horaria | Usuario en otra zona | Respeta zona del usuario |

### 6.3 Notificaciones por Categoría

| Categoría | Default | Puede desactivar | Crítica |
|-----------|---------|------------------|---------|
| Partidos | ✅ On | Sí | Cambios = Crítica |
| Torneos | ✅ On | Sí | Cancelación = Crítica |
| Equipo | ✅ On | Sí | - |
| Pagos | ✅ On | No | Siempre activa |
| Seguridad | ✅ On | No | Siempre activa |
| Promociones | ❌ Off | Sí | - |
| Tips/Noticias | ❌ Off | Sí | - |

---

## 11. 📊 Matriz de Cobertura

### 11.1 Resumen de Casos

| Módulo | Positivos | Negativos | Config | Total |
|--------|-----------|-----------|--------|-------|
| Push General | 8 | 4 | 0 | 12 |
| Email | 10 | 4 | 0 | 14 |
| Torneos | 12 | 3 | 0 | 15 |
| Partidos | 10 | 2 | 0 | 12 |
| Pre-Registro | 10 | 5 | 0 | 15 |
| Recordatorios 48h/24h | 12 | 4 | 0 | 16 |
| Cambios Último Momento | 12 | 3 | 3 | 18 |
| Comunicación Árbitros | 15 | 3 | 2 | 20 |
| Preferencias | 5 | 0 | 4 | 9 |
| **TOTAL** | **94** | **28** | **9** | **131** |

---

## Referencias

- [RF-001](../03-requerimientos/RF-001-registro-jugadores.md)
- [RF-005](../03-requerimientos/RF-005-gestion-torneos.md)
- [RF-010](../03-requerimientos/RF-010-sistema-notificaciones.md)

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | TC-004-notificaciones.md |
| **Total de casos** | 131 |
| **Última revisión** | 26/02/2026 |
