# Visión General del Proyecto

## 1. Propósito

Desarrollar un sistema integral de gestión de torneos de Tocho Bandera (Flag Football) que permita a organizadores, equipos, jugadores y árbitros participar de manera eficiente en competencias deportivas, con un modelo SaaS que monetiza el acceso de organizaciones y centraliza la operación en tres plataformas diferenciadas.

## 2. Alcance

### 2.1 Incluido en el sistema completo

- Registro y gestión de jugadores, equipos y árbitros
- Creación y administración de torneos y ligas
- Gestión de inscripciones con pago integrado (tarjeta, OXXO, SPEI)
- Programación de partidos (campos, horarios, árbitros)
- Registro de resultados y estadísticas en tiempo real
- Generación automática de calendarios y brackets
- Tabla de posiciones en tiempo real
- Módulo SaaS de membresías (Web Administrador)
- Módulo de pagos: membresía, inscripción, arbitraje
- Sistema de notificaciones segmentado y programable
- Clasificación geográfica de torneos y árbitros
- Certificación y exámenes de árbitros
- APK móvil Android para jugadores, capitanes y árbitros

### 2.2 Fuera del alcance (todas las versiones)

- Transmisión en vivo de partidos
- Venta de boletos para espectadores
- Sistema de apuestas deportivas

### 2.3 Alcance por versión

| Funcionalidad | MVP | V2 | V3 |
|--------------|:---:|:--:|:--:|
| Registro jugadores/equipos | ✅ | | |
| Torneos básicos | ✅ | | |
| Inscripción + pago tarjeta/SPEI | ✅ | | |
| APK Android básica | ✅ | | |
| Web Operación básica | ✅ | | |
| Notificaciones push básicas | ✅ | | |
| Árbitros básico | ✅ | | |
| Información médica | ✅ | | |
| Pagos OXXO | | ✅ | |
| Ligas | | ✅ | |
| Clasificación geográfica | | ✅ | |
| Web Administrador SaaS | | ✅ | |
| Notificaciones segmentadas | | ✅ | |
| Pago de arbitraje | | ✅ | |
| Morosidades automáticas | | ✅ | |
| Certificación árbitros (exámenes) | | | ✅ |
| iOS App | | | ✅ |
| PWA | | | ✅ |
| Estadísticas avanzadas / dashboards | | | ✅ |
| API pública para terceros | | | ✅ |

## 3. Plataformas del Sistema

| Plataforma | Audiencia | MVP |
|-----------|-----------|:---:|
| **Web Administrador** | Super Admin, control SaaS | V2 |
| **Web Operación** | Organizadores, operadores | ✅ MVP |
| **APK Móvil Android** | Jugadores, capitanes, árbitros | ✅ MVP |

## 4. Stakeholders

| Rol | Descripción | Plataforma |
|-----|-------------|-----------|
| **Super Admin** | Dueño del sistema, gestiona organizaciones y membresías | Web Admin |
| **Org Admin** | Administrador de la organización cliente | Web Operación |
| **Org Operador** | Staff operativo de la organización | Web Operación |
| **Org Consultor** | Solo lectura, reportes | Web Operación |
| **Capitán** | Líder del equipo, inscripciones y roster | APK |
| **Jugador** | Participante activo | APK |
| **Árbitro** | Oficial del partido, registra resultados | APK |
| **Público** | Visitante sin sesión, vistas públicas | Web Operación (público) |

## 5. Objetivos del Sistema

1. **Simplificar** el proceso de inscripción de equipos y jugadores
2. **Automatizar** la generación de calendarios de partidos
3. **Optimizar** la asignación de campos, horarios y árbitros
4. **Centralizar** la información de torneos, equipos y resultados
5. **Transparentar** las estadísticas y clasificaciones
6. **Monetizar** mediante modelo SaaS de membresías a organizaciones
7. **Comunicar** proactivamente a participantes con notificaciones segmentadas

## 6. Restricciones

- El sistema debe funcionar en navegadores web modernos
- La APK requiere Android 8.0+ (API 26+)
- Los datos deben estar protegidos según LFPDPPP (México) y GDPR
- El sistema debe soportar múltiples torneos simultáneos
- Los pagos deben cumplir PCI-DSS (via Stripe/Conekta)

## 7. Supuestos

- Los usuarios tienen acceso a internet
- Los equipos tienen un capitán responsable del registro
- Los árbitros son previamente certificados/validados
- Los campos tienen horarios definidos de disponibilidad
- Las organizaciones cuentan con datos fiscales para facturación (V2)

---

| Metadata | Valor |
|----------|-------|
| **Versión** | v2.0.0 |
| **Última actualización** | 07/03/2026 |
| **Cambio** | Actualizado para reflejar arquitectura de 3 plataformas, SaaS y módulos RF-011 a RF-013 |
