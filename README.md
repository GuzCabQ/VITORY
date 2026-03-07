# GestDeport - Sistema de Gestión de Torneos de Tocho Bandera

## Descripción

Sistema integral para la gestión de torneos de Tocho Bandera (Flag Football), que permite administrar equipos, jugadores, árbitros, campos, horarios y competencias.

---

## Estructura del Proyecto

```
GestDeport/
├── docs/
│   ├── 01-vision/
│   │   └── vision-general.md              # Visión, alcance y objetivos
│   │
│   ├── 02-glosario/
│   │   └── glosario.md                    # Términos, definiciones, acrónimos
│   │
│   ├── 03-requerimientos/
│   │   ├── RF-001-registro-jugadores.md   # Datos, validaciones, criterios
│   │   ├── RF-002-registro-equipos.md     # Roster, invitaciones
│   │   ├── RF-003-inscripcion-torneos.md  # Flujo de inscripción
│   │   ├── RF-004-registro-arbitros.md    # Rangos, asignación
│   │   ├── RF-005-gestion-torneos.md      # Escenarios, formatos
│   │   ├── RF-006-gestion-partidos.md     # Calendario, resultados
│   │   ├── RF-007-informacion-medica.md   # Datos médicos y emergencia
│   │   ├── RF-008-certificacion-arbitros.md # Exámenes, certificaciones
│   │   ├── RF-009-clasificacion-geografica.md # Zonas, circuitos
│   │   └── RF-010-sistema-notificaciones.md # Pre-registro, recordatorios
│   │
│   ├── 04-reglas-negocio/
│   │   └── reglas-negocio.md              # 100+ reglas consolidadas
│   │
│   ├── 05-diagramas/
│   │   ├── DG-000-original.md             # Diagrama inicial
│   │   ├── DG-001-flujo-general.md        # Proceso completo
│   │   ├── DG-002-flujo-inscripcion.md    # Inscripción detallada
│   │   └── DG-003-entidad-relacion.md     # Modelo de BD
│   │
│   ├── 06-casos-uso/
│   │   ├── README.md                      # Índice de casos de uso
│   │   ├── CU-001-registro-jugador.md     # Caso de uso completo
│   │   ├── CU-002-registro-equipo.md      # Caso de uso completo
│   │   ├── CU-003-inscripcion-torneo.md   # Caso de uso completo
│   │   ├── CU-004-registro-arbitro.md     # Caso de uso completo
│   │   └── CU-005-registro-resultado.md   # Caso de uso completo
│   │
│   ├── 07-especificaciones-tecnicas/
│   │   ├── README.md                      # Índice técnico
│   │   ├── ET-001-arquitectura-general.md # Stack y arquitectura
│   │   ├── ET-002-publicacion-android.md  # Guía Google Play
│   │   ├── ET-003-despliegue-web.md       # Hosting y CI/CD
│   │   ├── ET-004-publicacion-ios.md      # Guía App Store
│   │   ├── ET-005-consideraciones-legales.md # LFPDPPP, privacidad
│   │   └── ET-006-stack-tecnologico.md    # Tecnologías por fase
│   │
│   ├── 08-casos-prueba/
│   │   ├── README.md                      # Índice de test cases
│   │   ├── TC-001-autenticacion.md        # 91 casos login/registro
│   │   ├── TC-002-equipos-roster.md       # 60 casos equipos
│   │   ├── TC-003-pagos-reembolsos.md     # 86 casos pagos
│   │   ├── TC-004-notificaciones.md       # 131 casos notificaciones
│   │   └── TC-005-certificacion-arbitros.md # 94 casos certificación
│   │
│   └── 09-politicas/
│       ├── README.md                      # Índice de políticas
│       └── politicas-uso.md               # Términos, multas, reglamento
│
├── database/                              # 🆕 Base de datos PostgreSQL
│   ├── README.md                          # Documentación completa
│   ├── migrations/                        # Scripts de migración
│   │   ├── 001_extensions_types.sql       # Extensiones y tipos ENUM
│   │   ├── 002_usuarios_auth.sql          # Usuarios y autenticación
│   │   ├── 003_jugadores_equipos.sql      # Jugadores, equipos, roster
│   │   ├── 004_torneos_zonas.sql          # Torneos y zonas geográficas
│   │   ├── 005_partidos_resultados.sql    # Partidos y estadísticas
│   │   ├── 006_arbitros_certificaciones.sql # Árbitros y exámenes
│   │   ├── 007_pagos_transacciones.sql    # Pagos y facturación
│   │   ├── 008_notificaciones.sql         # Sistema de notificaciones
│   │   └── 009_informacion_medica.sql     # Datos médicos
│   ├── seeds/                             # Datos iniciales
│   │   ├── 001_roles_permisos.sql         # Permisos del sistema
│   │   ├── 002_categorias.sql             # Exámenes, plantillas
│   │   └── 003_zonas_geograficas.sql      # Zonas de México
│   ├── indexes/                           # Índices de performance
│   │   └── performance_indexes.sql
│   └── backups/                           # Scripts de respaldo
│       ├── backup.sh                      # Script de backup
│       ├── restore.sh                     # Script de restauración
│       └── backup_schedule.md             # Programación de backups
│
├── diagrama.md                            # Diagrama principal (legacy)
└── README.md                              # Este archivo
```

---

## Documentación Incluida

### Por cada Caso de Uso:
- Precondiciones y Post-condiciones
- Actores involucrados (principal, secundarios, stakeholders)
- Flujo de eventos (principal, alternativos, excepciones)
- Requerimientos especiales (seguridad, rendimiento, usabilidad)
- Validaciones (campo y negocio)
- Criterios de aceptación (formato Gherkin)
- Diagramas de secuencia (Mermaid)
- Mockups de interfaz
- Trazabilidad a RF y RN

### Por cada Requerimiento Funcional:
- Datos obligatorios y opcionales
- Reglas de negocio aplicables
- Diagramas de flujo
- Criterios de aceptación
- Mockups de interfaz

---

## Módulos del Sistema

| Módulo | Descripción | Casos de Uso |
|--------|-------------|--------------|
| **Jugadores** | Registro y gestión de jugadores | CU-001 |
| **Equipos** | Creación y administración de equipos | CU-002 |
| **Árbitros** | Registro, rangos y asignación de árbitros | CU-004 |
| **Torneos** | Creación y configuración de torneos | RF-005 |
| **Inscripciones** | Proceso de inscripción de equipos | CU-003 |
| **Partidos** | Programación y registro de resultados | CU-005 |
| **Campos** | Gestión de canchas y horarios | RF-005 |

---

## Sistema de Rangos y Certificaciones de Árbitros

> Ver [RF-008](./docs/03-requerimientos/RF-008-certificacion-arbitros.md) para detalle completo.

| Rango | Nivel | Requisitos | Examen | Zonas |
|-------|-------|------------|--------|-------|
| ⚪ Novato | 1 | Ninguno | Inducción (gratis) | Local (asistente) |
| 🟢 Junior | 2 | 10 partidos | Básico $300 MXN | Local + 1 adyacente |
| 🔵 Senior | 3 | 30 partidos, eval ≥4.0 | Intermedio $500 MXN | Circuito completo |
| 🟣 Elite | 4 | 80 partidos, eval ≥4.3 | Avanzado $800 MXN | Toda la ciudad |
| 🟡 Master | 5 | 150 partidos, eval ≥4.6 | Master $1,200 MXN | Nacional |

### Beneficios por Certificación

| Rango | Pago/Partido | Partidos Permitidos |
|-------|--------------|---------------------|
| ⚪ Novato | $150 MXN | Solo asistencias |
| 🟢 Junior | $250 MXN | Fase regular local |
| 🔵 Senior | $400 MXN | Hasta cuartos de final |
| 🟣 Elite | $600 MXN | Semifinales, finales |
| 🟡 Master | $1,000+ MXN | Todo + eventos especiales |

---

## Clasificación Geográfica de Torneos

> Ver [RF-009](./docs/03-requerimientos/RF-009-clasificacion-geografica.md) para detalle completo.

| Nivel | Ámbito | Ejemplo | Árbitro Mínimo |
|-------|--------|---------|----------------|
| **Local** | Alcaldía/Municipio | "Liga Coyoacán" | 🟢 Junior |
| **Zonal** | Circuito/Sector | "Copa CDMX Sur" | 🔵 Senior |
| **Ciudad** | Zona Metropolitana | "Copa CDMX" | 🔵 Senior / 🟣 Elite (finales) |
| **Estatal** | Estado completo | "Campeonato CDMX" | 🟣 Elite |
| **Regional** | Varios estados | "Torneo Región Centro" | 🟣 Elite |
| **Nacional** | Todo el país | "Liga Nacional" | 🟡 Master |

### Zonas CDMX Disponibles

| Código | Zona | Alcaldías Incluidas |
|--------|------|---------------------|
| CDMX-N | Norte | Gustavo A. Madero, Azcapotzalco |
| CDMX-S | Sur | Coyoacán, Tlalpan, Xochimilco, Milpa Alta |
| CDMX-O | Oriente | Iztapalapa, Iztacalco, Tláhuac, V. Carranza |
| CDMX-P | Poniente | Miguel Hidalgo, Cuajimalpa, Álvaro Obregón |
| CDMX-C | Centro | Cuauhtémoc, Benito Juárez |

---

## Categorías Soportadas

| Categoría | Restricción |
|-----------|-------------|
| Varonil | Solo jugadores masculinos |
| Femenil | Solo jugadoras femeninas |
| Mixto | Mínimo 2 mujeres en cancha |
| Infantil | Edad 8-12 años |
| Juvenil | Edad 13-17 años |
| Veteranos | Edad 35+ años |
| +90kg | Peso mínimo 90 kg |

---

## Métricas del Proyecto

| Elemento | Cantidad |
|----------|----------|
| Requerimientos Funcionales | 10 |
| Casos de Uso Detallados | 5 |
| Reglas de Negocio | 100+ |
| Criterios de Aceptación | 70+ |
| Diagramas Mermaid | 80+ |
| Casos de Prueba | 462 |
| Especificaciones Técnicas | 6 |
| Actores Identificados | 5 |
| Zonas Geográficas Catalogadas | 50+ |
| **Tablas de Base de Datos** | **45+** |
| **Migraciones SQL** | **9** |
| **Funciones PostgreSQL** | **25+** |
| **Triggers** | **15+** |

---

## 🗄️ Base de Datos

Ver [database/README.md](./database/README.md) para documentación completa.

### Inicio Rápido

```bash
# 1. Crear base de datos
sudo -u postgres createdb gestdeport

# 2. Ejecutar migraciones
cd database
for f in migrations/*.sql; do psql -d gestdeport -f "$f"; done

# 3. Cargar datos iniciales
for f in seeds/*.sql; do psql -d gestdeport -f "$f"; done
```

### Estructura de Migraciones

| # | Archivo | Tablas |
|---|---------|--------|
| 001 | extensions_types | Extensiones, ENUMs base |
| 002 | usuarios_auth | usuarios, sesiones, permisos |
| 003 | jugadores_equipos | jugadores, equipos, roster |
| 004 | torneos_zonas | torneos, zonas, inscripciones |
| 005 | partidos_resultados | partidos, estadísticas |
| 006 | arbitros_certificaciones | arbitros, examenes, certificaciones |
| 007 | pagos_transacciones | pagos, reembolsos, sanciones |
| 008 | notificaciones | notificaciones, preferencias |
| 009 | informacion_medica | info_medica, contactos_emergencia |

### Backups

```bash
# Backup completo comprimido
./database/backups/backup.sh full --compress

# Restaurar
./database/backups/restore.sh backup.sql.gz --clean
```

---

## Cómo Usar Esta Documentación

### Para Desarrolladores:
1. Revisar [Visión General](./docs/01-vision/vision-general.md)
2. Consultar [Glosario](./docs/02-glosario/glosario.md) para términos
3. **Configurar BD según [database/README.md](./database/README.md)** 🆕
4. Implementar según [Casos de Uso](./docs/06-casos-uso/README.md)
5. Validar contra [Reglas de Negocio](./docs/04-reglas-negocio/reglas-negocio.md)

### Para QA/Testers:
1. Revisar [Casos de Prueba](./docs/08-casos-prueba/README.md)
2. Usar Criterios de Aceptación (formato Gherkin) para pruebas
3. Validar flujos principales y alternativos
4. Verificar reglas de negocio

### Para Product Owners:
1. Revisar alcance en Visión General
2. Priorizar según casos de uso
3. Validar mockups de interfaz

---

## Visualización de Diagramas

Los diagramas están en formato **Mermaid**. Para visualizarlos:

1. **VS Code/Cursor**: Instalar extensión "Markdown Preview Mermaid Support"
2. **Online**: Copiar código en [mermaid.live](https://mermaid.live)
3. **GitHub/GitLab**: Se renderizan automáticamente

---

## Estado del Proyecto

- [x] Análisis de requerimientos (10 RFs)
- [x] Glosario de términos
- [x] Casos de uso detallados (5 CUs)
- [x] Reglas de negocio (100+)
- [x] Diagramas de flujo (80+)
- [x] Diagrama entidad-relación
- [x] Criterios de aceptación (70+)
- [x] Especificaciones técnicas (6 ETs)
- [x] Casos de prueba (462)
- [x] Políticas de uso y reglamento
- [x] Información médica/emergencia
- [x] Sistema de certificación de árbitros
- [x] Clasificación geográfica de torneos
- [x] Sistema de notificaciones y pre-registro
- [x] **Diseño de base de datos (PostgreSQL)** ✅
- [ ] Desarrollo de backend
- [ ] Desarrollo de frontend
- [ ] Pruebas de integración
- [ ] Despliegue

---

## Tecnologías (Recomendadas)

Ver [ET-006 Stack Tecnológico](./docs/07-especificaciones-tecnicas/ET-006-stack-tecnologico.md) para detalle completo.

| Capa | MVP | Producción |
|------|-----|------------|
| **Mobile** | Expo (React Native) | React Native CLI |
| **Web** | Next.js 14 | Next.js 14 |
| **Backend** | Supabase | NestJS |
| **Base de datos** | PostgreSQL (Supabase) | PostgreSQL (Railway/AWS) |
| **Hosting** | Vercel Free | Vercel Pro + Railway |

### Costos Estimados (MXN/mes)
- **MVP:** ~$50-200
- **Producción:** ~$1,500-2,500
- **Escala:** ~$8,000-15,000

---

**Versión:** 1.0.0  
**Última actualización:** Febrero 2026
