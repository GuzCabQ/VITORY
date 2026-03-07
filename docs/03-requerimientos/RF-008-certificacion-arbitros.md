# RF-008: Sistema de Certificación y Exámenes de Árbitros

---

## Índice del Documento

- [1. 📋 Información General](#1--información-general)
- [2. 📖 Introducción](#2--introducción)
- [3. 🎯 Objetivo](#3--objetivo)
- [4. 🏆 Sistema de Rangos y Certificaciones](#4--sistema-de-rangos-y-certificaciones)
- [5. 📝 Estructura de Exámenes](#5--estructura-de-exámenes)
- [6. 📚 Banco de Preguntas](#6--banco-de-preguntas)
- [7. 💳 Inscripción y Pagos](#7--inscripción-y-pagos)
- [8. 📊 Proceso de Evaluación](#8--proceso-de-evaluación)
- [9. 🗺️ Clasificación Geográfica de Torneos](#9--clasificación-geográfica-de-torneos)
- [10. 📱 Mockups](#10--mockups)
- [11. ✨ Criterios de Aceptación](#11--criterios-de-aceptación)
- [12. 💾 Especificación Técnica](#12--especificación-técnica)
- [13. 🔗 Trazabilidad](#13--trazabilidad)

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **ID** | RF-008 |
| **Nombre** | Sistema de Certificación y Exámenes de Árbitros |
| **Versión** | v1.0.0 |
| **Fecha** | 26/02/2026 |
| **Prioridad** | Alta |
| **Estado** | Definido |

---

## 2. 📖 Introducción

### 2.1 Descripción General

Este módulo implementa un sistema completo de certificación para árbitros que incluye:
- Exámenes teóricos por nivel de dificultad
- Evaluaciones prácticas
- Sistema de pagos por certificación
- Progresión de rangos basada en resultados
- Acceso a torneos según certificación y zona geográfica

### 2.2 Contexto de Negocio

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🎯 BENEFICIOS DEL SISTEMA DE CERTIFICACIÓN                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  PARA LOS ÁRBITROS:                                                     │
│  ├── Desarrollo profesional estructurado                               │
│  ├── Mayor credibilidad y reconocimiento                               │
│  ├── Acceso a torneos de mayor nivel                                   │
│  └── Mejores pagos por partido                                         │
│                                                                          │
│  PARA LOS ORGANIZADORES:                                                │
│  ├── Garantía de calidad en arbitraje                                  │
│  ├── Árbitros certificados por zona                                    │
│  └── Sistema estandarizado de evaluación                               │
│                                                                          │
│  PARA LA PLATAFORMA:                                                    │
│  ├── Ingresos por certificaciones                                      │
│  ├── Base de datos de árbitros calificados                             │
│  └── Diferenciador competitivo                                         │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. 🎯 Objetivo

### 3.1 Objetivo General

Implementar un sistema de certificación que permita a los árbitros acreditar su conocimiento mediante exámenes, obtener rangos superiores y acceder a torneos de mayor relevancia según su ubicación geográfica.

### 3.2 Objetivos Específicos

1. ✅ Crear banco de preguntas por nivel de dificultad
2. ✅ Implementar sistema de inscripción y pago a exámenes
3. ✅ Evaluar automáticamente exámenes teóricos
4. ✅ Gestionar certificaciones y vigencias
5. ✅ Relacionar certificaciones con acceso a torneos por zona
6. ✅ Generar certificados digitales

---

## 4. 🏆 Sistema de Rangos y Certificaciones

### 4.1 Niveles de Certificación

```mermaid
flowchart TB
    subgraph RANGOS["🏆 SISTEMA DE RANGOS"]
        N1[⚪ NOVATO\nNivel 1]
        N2[🟢 JUNIOR\nNivel 2]
        N3[🔵 SENIOR\nNivel 3]
        N4[🟣 ELITE\nNivel 4]
        N5[🟡 MASTER\nNivel 5]
    end

    N1 -->|"Examen Básico\n$300 MXN"| N2
    N2 -->|"Examen Intermedio\n$500 MXN"| N3
    N3 -->|"Examen Avanzado\n$800 MXN"| N4
    N4 -->|"Examen Master\n$1,200 MXN"| N5

    style N1 fill:#f5f5f5,color:#333
    style N2 fill:#4CAF50,color:#fff
    style N3 fill:#2196F3,color:#fff
    style N4 fill:#9C27B0,color:#fff
    style N5 fill:#FFD700,color:#333
```

### 4.2 Detalle de Cada Nivel

| Rango | Nivel | Requisitos Previos | Examen | Costo MXN | Vigencia |
|-------|-------|-------------------|--------|-----------|----------|
| ⚪ **Novato** | 1 | Ninguno | Inducción (gratis) | $0 | N/A |
| 🟢 **Junior** | 2 | 10 partidos como asistente | Básico | $300 | 2 años |
| 🔵 **Senior** | 3 | 30 partidos, eval ≥4.0 | Intermedio | $500 | 2 años |
| 🟣 **Elite** | 4 | 80 partidos, eval ≥4.3 | Avanzado | $800 | 1 año |
| 🟡 **Master** | 5 | 150 partidos, eval ≥4.6 | Master | $1,200 | 1 año |

### 4.3 Beneficios por Rango

| Rango | Partidos Permitidos | Pago Base/Partido | Zonas Disponibles |
|-------|---------------------|-------------------|-------------------|
| ⚪ Novato | Solo asistencias | $150 | Zona local |
| 🟢 Junior | Fase regular | $250 | Zona local + 1 adyacente |
| 🔵 Senior | Hasta cuartos de final | $400 | Zona regional |
| 🟣 Elite | Semifinales, finales | $600 | Toda la ciudad |
| 🟡 Master | Todo + eventos especiales | $1,000+ | Nacional |

### 4.4 Proceso de Ascenso

```mermaid
flowchart TD
    A[Árbitro cumple requisitos] --> B{¿Requisitos completos?}
    B -->|No| C[Continuar acumulando experiencia]
    B -->|Sí| D[Habilita inscripción a examen]
    D --> E[Pagar inscripción]
    E --> F[Programar fecha de examen]
    F --> G[Presentar examen]
    G --> H{¿Aprobado?}
    H -->|Sí ≥70%| I[Promoción de rango]
    H -->|No <70%| J[Puede reintentar en 30 días]
    I --> K[Certificado digital emitido]
    I --> L[Acceso a nuevas zonas/torneos]
    J --> M[Pago reducido 50% por reintento]
```

---

## 5. 📝 Estructura de Exámenes

### 5.1 Tipos de Exámenes

| Tipo | Descripción | Formato | Duración |
|------|-------------|---------|----------|
| **Teórico** | Preguntas de reglas y situaciones | Online, opción múltiple | 45-90 min |
| **Práctico** | Evaluación en campo | Presencial | 1 partido |
| **Video** | Análisis de jugadas | Online | 30-60 min |

### 5.2 Estructura por Nivel

#### Examen Básico (Novato → Junior)

| Sección | Preguntas | Puntos | Tiempo |
|---------|-----------|--------|--------|
| Reglas básicas | 20 | 40 | 20 min |
| Señalizaciones | 10 | 20 | 10 min |
| Situaciones simples | 10 | 20 | 10 min |
| Ética y conducta | 5 | 10 | 5 min |
| Casos prácticos | 5 | 10 | 10 min |
| **TOTAL** | **50** | **100** | **55 min** |

**Aprobatorio:** 70 puntos (70%)

#### Examen Intermedio (Junior → Senior)

| Sección | Preguntas | Puntos | Tiempo |
|---------|-----------|--------|--------|
| Reglas avanzadas | 20 | 30 | 20 min |
| Interpretación de jugadas | 15 | 25 | 20 min |
| Gestión de conflictos | 10 | 15 | 15 min |
| Análisis de video | 5 | 20 | 20 min |
| Casos complejos | 5 | 10 | 15 min |
| **TOTAL** | **55** | **100** | **90 min** |

**Aprobatorio:** 75 puntos (75%)

#### Examen Avanzado (Senior → Elite)

| Sección | Preguntas | Puntos | Tiempo |
|---------|-----------|--------|--------|
| Reglamento completo | 25 | 25 | 25 min |
| Situaciones límite | 15 | 20 | 20 min |
| Manejo de presión | 10 | 15 | 15 min |
| Análisis de video HD | 10 | 25 | 30 min |
| Ensayo: Caso complejo | 1 | 15 | 20 min |
| **TOTAL** | **61** | **100** | **110 min** |

**Aprobatorio:** 80 puntos (80%)

#### Examen Master (Elite → Master)

| Sección | Preguntas | Puntos | Tiempo |
|---------|-----------|--------|--------|
| Maestría en reglamento | 30 | 20 | 25 min |
| Casos extremos | 20 | 25 | 30 min |
| Análisis de partidos completos | 5 | 25 | 40 min |
| Ensayo: Protocolo de final | 1 | 15 | 20 min |
| Entrevista oral (presencial) | - | 15 | 30 min |
| **TOTAL** | **56+** | **100** | **145 min** |

**Aprobatorio:** 85 puntos (85%)

### 5.3 Tipos de Preguntas

```yaml
Tipos de Preguntas:

opcion_multiple:
  descripcion: "4 opciones, 1 correcta"
  niveles: [basico, intermedio, avanzado, master]
  puntos: 1-2

opcion_multiple_multiple:
  descripcion: "4+ opciones, 2+ correctas"
  niveles: [intermedio, avanzado, master]
  puntos: 2-3

verdadero_falso:
  descripcion: "V/F con justificación"
  niveles: [basico, intermedio]
  puntos: 1

analisis_video:
  descripcion: "Ver clip y responder"
  niveles: [intermedio, avanzado, master]
  puntos: 3-5

caso_practico:
  descripcion: "Situación detallada, múltiples preguntas"
  niveles: [avanzado, master]
  puntos: 5-10

ensayo:
  descripcion: "Respuesta abierta evaluada"
  niveles: [avanzado, master]
  puntos: 10-15
```

---

## 6. 📚 Banco de Preguntas

### 6.1 Categorías de Preguntas

| Categoría | Código | Descripción |
|-----------|--------|-------------|
| Reglas generales | RG | Reglamento básico del juego |
| Faltas y sanciones | FS | Tipos de faltas, tarjetas |
| Señalizaciones | SE | Señales oficiales |
| Pases y recepciones | PR | Reglas de pase |
| Anotaciones | AN | Touchdowns, conversiones |
| Tiempo y cronómetro | TC | Gestión del tiempo |
| Conducta | CD | Ética y fair play |
| Situaciones especiales | ES | Casos límite |
| Video análisis | VA | Interpretación de jugadas |

### 6.2 Ejemplos de Preguntas por Nivel

#### Nivel Básico (Junior)

```markdown
**Pregunta RG-001** (Opción múltiple, 2 pts)
Categoría: Reglas generales
Nivel: Básico

¿Cuántos jugadores por equipo están en el campo durante el juego?

A) 5 jugadores
B) 6 jugadores
C) 7 jugadores ✓
D) 8 jugadores

Explicación: El tocho bandera se juega con 7 jugadores por equipo en el campo.
```

```markdown
**Pregunta FS-015** (Opción múltiple, 2 pts)
Categoría: Faltas y sanciones
Nivel: Básico

¿Qué sanción corresponde cuando un jugador defensivo hace contacto 
ilegal con el receptor antes de que el balón llegue?

A) Repetición de down
B) Pase de interferencia - 10 yardas y primer down ✓
C) Pérdida de down
D) Tarjeta amarilla automática

Explicación: La interferencia de pase defensiva otorga 10 yardas y 
automático primer down al equipo ofensivo.
```

#### Nivel Intermedio (Senior)

```markdown
**Pregunta ES-042** (Caso práctico, 5 pts)
Categoría: Situaciones especiales
Nivel: Intermedio

SITUACIÓN:
Tercera oportunidad y 5 yardas para el primer down.
El quarterback lanza un pase hacia la zona de anotación.
El receptor atrapa el balón en el aire, pero antes de caer 
con ambos pies dentro de la zona de anotación, un defensa 
le arrebata la bandera mientras aún está en el aire.

¿Cuál es la decisión correcta?

A) Touchdown válido - el control del balón es suficiente
B) Pase incompleto - no estableció posesión con ambos pies ✓
C) Intercepción - la defensa tomó control
D) Repetir el down - jugada ambigua

Explicación: Para que una recepción sea válida, el receptor debe:
1) Controlar el balón
2) Tocar con ambos pies (o una rodilla) dentro de límites
3) Mantener control al tocar el suelo
En este caso, no completó el paso 2 antes de perder la bandera.
```

#### Nivel Avanzado (Elite)

```markdown
**Pregunta VA-023** (Análisis de video, 10 pts)
Categoría: Video análisis
Nivel: Avanzado

[VIDEO: Jugada de 15 segundos mostrando posible interferencia]

Después de ver el video, responde:

1. ¿Hubo falta? (2 pts)
   ☐ Sí  ☐ No

2. Si hubo falta, ¿de qué tipo? (3 pts)
   _________________________________

3. ¿A favor de qué equipo? (2 pts)
   ☐ Ofensiva  ☐ Defensiva

4. ¿Cuál es la sanción aplicable? (3 pts)
   _________________________________

Justifica tu respuesta (obligatorio para puntos completos):
_________________________________________________
_________________________________________________
```

#### Nivel Master

```markdown
**Pregunta ENSAYO-005** (Ensayo, 15 pts)
Categoría: Protocolo de final
Nivel: Master

ESCENARIO:
Estás arbitrando la final de un torneo importante.
Faltan 30 segundos, el marcador está 21-20.
El equipo que va perdiendo tiene el balón en su yarda 40.

Durante la última jugada ocurre lo siguiente:
1. El QB lanza un pase largo
2. Hay contacto entre receptor y defensa (ambos reclaman falta)
3. El balón cae al suelo
4. Los jugadores de ambos equipos comienzan a discutir
5. Un entrenador entra al campo reclamando
6. El público abuchea fuertemente

Describe paso a paso cómo manejarías esta situación:
- Decisiones inmediatas
- Comunicación con equipos
- Gestión de conflicto
- Decisión final y justificación

Criterios de evaluación:
- Conocimiento del reglamento (5 pts)
- Manejo de presión (4 pts)
- Comunicación efectiva (3 pts)
- Justificación de decisiones (3 pts)
```

### 6.3 Pool de Preguntas

| Nivel | Preguntas en Pool | Se muestran | Aleatorización |
|-------|-------------------|-------------|----------------|
| Básico | 200+ | 50 | Sí |
| Intermedio | 300+ | 55 | Sí |
| Avanzado | 250+ | 61 | Sí |
| Master | 150+ | 56 | Parcial |

---

## 7. 💳 Inscripción y Pagos

### 7.1 Proceso de Inscripción

```mermaid
flowchart TD
    A[Árbitro accede a Certificaciones] --> B{¿Cumple requisitos?}
    B -->|No| C[Muestra requisitos faltantes]
    B -->|Sí| D[Muestra exámenes disponibles]
    D --> E[Selecciona examen]
    E --> F[Selecciona fecha/horario]
    F --> G[Resumen de inscripción]
    G --> H[Proceso de pago]
    H --> I{¿Pago exitoso?}
    I -->|Sí| J[Confirmación + instrucciones]
    I -->|No| K[Reintentar o cambiar método]
    J --> L[Recordatorios automáticos]
```

### 7.2 Tarifas de Certificación

| Examen | Precio Regular | Precio Reintento | Precio Renovación |
|--------|----------------|------------------|-------------------|
| Básico (Junior) | $300 MXN | $150 MXN | N/A |
| Intermedio (Senior) | $500 MXN | $250 MXN | $300 MXN |
| Avanzado (Elite) | $800 MXN | $400 MXN | $500 MXN |
| Master | $1,200 MXN | $600 MXN | $800 MXN |

### 7.3 Descuentos Aplicables

| Descuento | Porcentaje | Condiciones |
|-----------|------------|-------------|
| Pronto pago | 10% | 30+ días antes del examen |
| Grupo (5+ árbitros) | 15% | Inscripción conjunta |
| Renovación anticipada | 20% | 60+ días antes de vencer |
| Evaluación perfecta | 25% | Promedio ≥4.8 último año |

### 7.4 Métodos de Pago

| Método | Disponibilidad | Confirmación |
|--------|----------------|--------------|
| Tarjeta crédito/débito | ✅ | Inmediata |
| OXXO | ✅ | 1-24 horas |
| SPEI | ✅ | 1-4 horas |
| Saldo GestDeport | ✅ | Inmediata |

### 7.5 Política de Cancelación de Examen

| Tiempo Antes | Reembolso |
|--------------|-----------|
| > 7 días | 100% |
| 3-7 días | 50% |
| < 3 días | 0% (crédito para reprogramar) |
| No se presenta | 0% |

---

## 8. 📊 Proceso de Evaluación

### 8.1 Durante el Examen

```yaml
Reglas del Examen:

ambiente:
  - Cámara web activa (proctoring)
  - Pantalla compartida
  - Sin pestañas adicionales
  - Sin comunicación externa

tiempo:
  - Temporizador visible
  - Advertencia a 10 min del fin
  - Auto-envío al terminar tiempo

navegacion:
  - Puede saltar preguntas
  - Puede marcar para revisar
  - Resumen antes de enviar
  - No puede regresar después de enviar sección

intentos:
  - 1 intento por inscripción
  - Desconexión: 5 min para reconectar
  - 2 desconexiones: examen anulado
```

### 8.2 Calificación

```mermaid
flowchart LR
    A[Examen enviado] --> B[Calificación automática]
    B --> C{¿Tiene ensayos?}
    C -->|No| D[Resultado inmediato]
    C -->|Sí| E[Revisión manual 48h]
    E --> F[Resultado completo]
    D & F --> G{¿Aprobado?}
    G -->|Sí| H[Certificado generado]
    G -->|No| I[Feedback detallado]
    H --> J[Promoción de rango]
```

### 8.3 Resultados

| Resultado | Puntos | Acción |
|-----------|--------|--------|
| **Excelente** | 90-100 | Certificado + Insignia especial |
| **Aprobado** | 70-89 (varía) | Certificado estándar |
| **No aprobado** | <70 | Puede reintentar en 30 días |
| **Descalificado** | N/A | Violación de reglas, 90 días ban |

### 8.4 Certificado Digital

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                          │
│                    🏆 CERTIFICADO DE ARBITRAJE                          │
│                                                                          │
│                          GestDeport                                      │
│                                                                          │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                          │
│                    CERTIFICA QUE                                         │
│                                                                          │
│                 JUAN CARLOS PÉREZ GARCÍA                                │
│                                                                          │
│  Ha aprobado satisfactoriamente el examen de certificación              │
│  para Árbitro de Tocho Bandera                                          │
│                                                                          │
│                    NIVEL: 🔵 SENIOR                                      │
│                                                                          │
│  Calificación: 82/100                                                   │
│  Fecha de emisión: 26 de Febrero de 2026                                │
│  Fecha de expiración: 26 de Febrero de 2028                             │
│                                                                          │
│  Código de verificación: CERT-2026-SR-001234                            │
│  Verificar en: gestdeport.com/verificar                                 │
│                                                                          │
│                    [QR CODE]                                             │
│                                                                          │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                          │
│  _______________________          _______________________                │
│  Director de Arbitraje            Director General                       │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. 🗺️ Clasificación Geográfica de Torneos

### 9.1 Estructura Jerárquica

```mermaid
flowchart TB
    subgraph NACIONAL["🇲🇽 NACIONAL"]
        NAC[Torneos Nacionales]
    end

    subgraph REGIONAL["📍 REGIONAL"]
        R1[Región Norte]
        R2[Región Centro]
        R3[Región Sur]
        R4[Región Occidente]
    end

    subgraph ESTATAL["🏛️ ESTATAL/CDMX"]
        E1[CDMX]
        E2[Estado de México]
        E3[Jalisco]
        E4[Nuevo León]
    end

    subgraph ZONA["📌 ZONA/CIRCUITO"]
        Z1[CDMX Norte]
        Z2[CDMX Sur]
        Z3[CDMX Oriente]
        Z4[CDMX Poniente]
    end

    subgraph LOCAL["🏘️ LOCAL/ALCALDÍA"]
        L1[Coyoacán]
        L2[Tlalpan]
        L3[Benito Juárez]
        L4[Miguel Hidalgo]
    end

    NAC --> R1 & R2 & R3 & R4
    R2 --> E1 & E2
    E1 --> Z1 & Z2 & Z3 & Z4
    Z2 --> L1 & L2 & L3
```

### 9.2 Zonas de CDMX

| Zona | Código | Alcaldías Incluidas |
|------|--------|---------------------|
| **CDMX Norte** | CDMX-N | Gustavo A. Madero, Azcapotzalco, Cuauhtémoc (norte) |
| **CDMX Sur** | CDMX-S | Coyoacán, Tlalpan, Xochimilco, Milpa Alta |
| **CDMX Oriente** | CDMX-O | Iztapalapa, Iztacalco, Tláhuac, Venustiano Carranza |
| **CDMX Poniente** | CDMX-P | Miguel Hidalgo, Cuajimalpa, Álvaro Obregón, Magdalena Contreras |
| **CDMX Centro** | CDMX-C | Cuauhtémoc (centro), Benito Juárez |

### 9.3 Clasificación de Torneos por Nivel

| Nivel Torneo | Ámbito | Rango Mínimo Árbitro | Ejemplo |
|--------------|--------|----------------------|---------|
| **Local** | Alcaldía/Colonia | 🟢 Junior | "Liga Coyoacán Primavera" |
| **Zonal** | Zona/Circuito | 🔵 Senior | "Torneo CDMX Sur" |
| **Ciudad** | Toda la ciudad | 🔵 Senior / 🟣 Elite (finales) | "Copa CDMX" |
| **Estatal** | Estado completo | 🟣 Elite | "Campeonato Estado de México" |
| **Regional** | Varios estados | 🟣 Elite | "Torneo Región Centro" |
| **Nacional** | Todo el país | 🟡 Master | "Liga Nacional de Tocho" |

### 9.4 Acceso de Árbitros por Zona

```mermaid
flowchart LR
    subgraph JUNIOR["🟢 JUNIOR"]
        J1[Zona local]
        J2[1 zona adyacente]
    end

    subgraph SENIOR["🔵 SENIOR"]
        S1[Zona local]
        S2[Zonas adyacentes]
        S3[Mismo estado]
    end

    subgraph ELITE["🟣 ELITE"]
        E1[Toda la ciudad]
        E2[Estados vecinos]
    end

    subgraph MASTER["🟡 MASTER"]
        M1[Nacional]
        M2[Eventos especiales]
    end
```

### 9.5 Configuración de Zona del Árbitro

| Campo | Descripción | Ejemplo |
|-------|-------------|---------|
| `zona_principal` | Zona donde reside/trabaja | CDMX-S |
| `zonas_secundarias` | Zonas adicionales autorizadas | [CDMX-C, CDMX-O] |
| `disponibilidad_viaje` | ¿Puede viajar a otras ciudades? | Sí |
| `distancia_maxima_km` | Radio de desplazamiento | 50 km |

### 9.6 Catálogo de Zonas (México)

```yaml
zonas_mexico:
  cdmx:
    codigo: "CDMX"
    nombre: "Ciudad de México"
    circuitos:
      - codigo: "CDMX-N"
        nombre: "CDMX Norte"
        alcaldias: ["Gustavo A. Madero", "Azcapotzalco", "Cuauhtémoc Norte"]
      - codigo: "CDMX-S"
        nombre: "CDMX Sur"
        alcaldias: ["Coyoacán", "Tlalpan", "Xochimilco", "Milpa Alta"]
      - codigo: "CDMX-O"
        nombre: "CDMX Oriente"
        alcaldias: ["Iztapalapa", "Iztacalco", "Tláhuac", "V. Carranza"]
      - codigo: "CDMX-P"
        nombre: "CDMX Poniente"
        alcaldias: ["Miguel Hidalgo", "Cuajimalpa", "Álvaro Obregón"]
      - codigo: "CDMX-C"
        nombre: "CDMX Centro"
        alcaldias: ["Cuauhtémoc Centro", "Benito Juárez"]

  estado_mexico:
    codigo: "MEX"
    nombre: "Estado de México"
    circuitos:
      - codigo: "MEX-N"
        nombre: "Zona Naucalpan-Tlalnepantla"
      - codigo: "MEX-E"
        nombre: "Zona Texcoco-Ecatepec"
      - codigo: "MEX-S"
        nombre: "Zona Toluca"

  nuevo_leon:
    codigo: "NL"
    nombre: "Nuevo León"
    circuitos:
      - codigo: "NL-MTY"
        nombre: "Monterrey Metropolitano"
      - codigo: "NL-SUR"
        nombre: "Zona Sur NL"

  jalisco:
    codigo: "JAL"
    nombre: "Jalisco"
    circuitos:
      - codigo: "JAL-GDL"
        nombre: "Guadalajara Metropolitano"
      - codigo: "JAL-COS"
        nombre: "Zona Costa"
```

---

## 10. 📱 Mockups

### 10.1 Pantalla de Certificaciones

```
┌─────────────────────────────────────────────────────────────┐
│  ←  Mis Certificaciones                                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  👤 Juan Pérez                                              │
│  🏆 Rango actual: 🔵 SENIOR                                 │
│  📍 Zona: CDMX Sur                                          │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  CERTIFICACIÓN ACTUAL                                        │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  🔵 Certificación SENIOR                            │    │
│  │                                                      │    │
│  │  Obtenida: 15/01/2025                               │    │
│  │  Vence: 15/01/2027                                  │    │
│  │  Calificación: 82/100                               │    │
│  │                                                      │    │
│  │  [Ver certificado]  [Descargar PDF]                 │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  PRÓXIMO NIVEL DISPONIBLE                                    │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  🟣 Certificación ELITE                              │    │
│  │                                                      │    │
│  │  Requisitos:                                        │    │
│  │  ✅ 80+ partidos (tienes 95)                        │    │
│  │  ✅ Evaluación ≥4.3 (tienes 4.5)                    │    │
│  │  ✅ Certificación Senior vigente                    │    │
│  │                                                      │    │
│  │  Costo: $800 MXN                                    │    │
│  │                                                      │    │
│  │          [INSCRIBIRME AL EXAMEN]                    │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  HISTORIAL DE EXÁMENES                                       │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  📝 Examen Junior - 15/06/2023 - ✅ 78/100                  │
│  📝 Examen Senior - 15/01/2025 - ✅ 82/100                  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 10.2 Pantalla de Inscripción a Examen

```
┌─────────────────────────────────────────────────────────────┐
│  ←  Inscripción a Examen                                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  🟣 EXAMEN ELITE                                            │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  DETALLES DEL EXAMEN                                         │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  📊 61 preguntas                                            │
│  ⏱️ 110 minutos                                             │
│  ✅ Aprobatorio: 80%                                        │
│  📹 Incluye análisis de video                               │
│  📝 Incluye ensayo (evaluación manual)                      │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  SELECCIONA FECHA Y HORA                                     │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  Marzo 2026                          < Anterior | Siguiente >│
│  ┌───┬───┬───┬───┬───┬───┬───┐                              │
│  │ L │ M │ M │ J │ V │ S │ D │                              │
│  ├───┼───┼───┼───┼───┼───┼───┤                              │
│  │   │   │   │   │ 1 │ 2 │ 3 │                              │
│  │ 4 │ 5 │ 6 │ 7 │[8]│ 9 │10 │  ← Fechas disponibles       │
│  │11 │12 │13 │14 │[15]│16│17 │                              │
│  │18 │19 │20 │21 │[22]│23│24 │                              │
│  └───┴───┴───┴───┴───┴───┴───┘                              │
│                                                              │
│  Horarios disponibles (8 de Marzo):                         │
│  ○ 09:00 AM    ● 11:00 AM    ○ 04:00 PM                     │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  RESUMEN                                                     │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  Examen: Elite                                              │
│  Fecha: 8 de Marzo, 2026 - 11:00 AM                         │
│  Costo: $800 MXN                                            │
│  Descuento pronto pago (-10%): -$80 MXN                     │
│  ─────────────────────────────────────────                  │
│  TOTAL: $720 MXN                                            │
│                                                              │
│              [CONTINUAR AL PAGO]                             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 10.3 Pantalla Durante el Examen

```
┌─────────────────────────────────────────────────────────────┐
│  🔴 EXAMEN EN PROGRESO              ⏱️ 45:23 restantes      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Pregunta 15 de 61                    [Marcar para revisar] │
│  Sección: Situaciones límite                                │
│                                                              │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  Durante un partido, el equipo ofensivo tiene el balón      │
│  en su propia yarda 5. El quarterback recibe el snap y      │
│  retrocede a su propia zona de anotación. Un defensor       │
│  le arrebata la bandera dentro de la zona de anotación.     │
│                                                              │
│  ¿Cuál es el resultado correcto?                            │
│                                                              │
│  ○ A) Safety - 2 puntos para la defensa                     │
│                                                              │
│  ● B) Safety - 2 puntos para la defensa y cambio            │
│       de posesión con kick                                   │
│                                                              │
│  ○ C) Pérdida de down, el balón se coloca en la             │
│       yarda 5                                                │
│                                                              │
│  ○ D) Touchback - cambio de posesión en la yarda 20         │
│                                                              │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  Progreso: ████████████░░░░░░░░░░░░░░░░ 24%                │
│                                                              │
│  [← Anterior]          [Revisar]          [Siguiente →]     │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  Navegación rápida:                                         │
│  [1][2][3][4][5][6][7][8][9][10]...                         │
│  ✅ = Respondida  🔖 = Marcada  ⬜ = Sin responder           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 11. ✨ Criterios de Aceptación

### 11.1 Inscripción a Examen

```gherkin
Feature: Inscripción a examen de certificación

  Scenario: Árbitro se inscribe a examen cumpliendo requisitos
    Given el árbitro tiene rango "Senior"
    And tiene 95 partidos completados
    And su evaluación promedio es 4.5
    When accede a la sección de certificaciones
    And selecciona el examen "Elite"
    And elige fecha y hora disponible
    And completa el pago de $800 MXN
    Then recibe confirmación de inscripción
    And recibe email con instrucciones
    And el examen aparece en su calendario

  Scenario: Árbitro intenta inscribirse sin cumplir requisitos
    Given el árbitro tiene rango "Junior"
    And tiene solo 25 partidos completados
    When intenta inscribirse al examen "Senior"
    Then el sistema muestra los requisitos faltantes
    And no permite completar la inscripción

  Scenario: Árbitro aplica descuento de pronto pago
    Given hay un examen programado para dentro de 35 días
    When el árbitro se inscribe al examen
    Then el sistema aplica 10% de descuento automáticamente
    And muestra el precio con descuento
```

### 11.2 Presentación de Examen

```gherkin
Feature: Presentación de examen

  Scenario: Árbitro completa examen exitosamente
    Given el árbitro está inscrito al examen "Elite"
    And es la fecha y hora programada
    When inicia el examen
    And responde todas las preguntas
    And envía el examen antes del tiempo límite
    Then el sistema califica las preguntas automáticas
    And muestra resultado parcial inmediato
    And notifica que el ensayo será evaluado en 48h

  Scenario: Árbitro aprueba examen
    Given el árbitro completó el examen "Elite"
    And obtuvo 85/100 puntos
    When el sistema finaliza la evaluación
    Then el árbitro es promovido a rango "Elite"
    And se genera certificado digital
    And se actualizan sus zonas de acceso
    And recibe notificación de aprobación

  Scenario: Árbitro no aprueba examen
    Given el árbitro completó el examen "Senior"
    And obtuvo 68/100 puntos (mínimo 75)
    When el sistema finaliza la evaluación
    Then el árbitro mantiene su rango actual
    And recibe feedback detallado por sección
    And puede reinscribirse en 30 días con 50% descuento
```

### 11.3 Asignación por Zona

```gherkin
Feature: Asignación de árbitros por zona

  Scenario: Árbitro Elite puede arbitrar en toda la ciudad
    Given el árbitro tiene rango "Elite"
    And su zona principal es "CDMX Sur"
    When hay un torneo en "CDMX Norte"
    Then el árbitro puede ver el torneo como disponible
    And puede solicitar asignación

  Scenario: Árbitro Junior solo ve torneos locales
    Given el árbitro tiene rango "Junior"
    And su zona principal es "CDMX Sur"
    When hay un torneo en "CDMX Norte"
    Then el árbitro NO ve el torneo como disponible
    And solo ve torneos de CDMX Sur y CDMX Centro (adyacente)
```

---

## 12. 💾 Especificación Técnica

### 12.1 Esquema de Base de Datos

```sql
-- Catálogo de zonas geográficas
CREATE TABLE zonas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    codigo VARCHAR(20) UNIQUE NOT NULL,
    nombre VARCHAR(100) NOT NULL,
    tipo VARCHAR(20) NOT NULL, -- 'nacional', 'regional', 'estatal', 'ciudad', 'circuito', 'local'
    zona_padre_id UUID REFERENCES zonas(id),
    activa BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Zonas del árbitro
CREATE TABLE arbitro_zonas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    arbitro_id UUID NOT NULL REFERENCES arbitros(id),
    zona_id UUID NOT NULL REFERENCES zonas(id),
    es_principal BOOLEAN DEFAULT FALSE,
    fecha_asignacion TIMESTAMP DEFAULT NOW(),
    UNIQUE(arbitro_id, zona_id)
);

-- Exámenes/Certificaciones disponibles
CREATE TABLE examenes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(100) NOT NULL,
    nivel_destino VARCHAR(20) NOT NULL, -- 'junior', 'senior', 'elite', 'master'
    descripcion TEXT,
    duracion_minutos INT NOT NULL,
    total_preguntas INT NOT NULL,
    puntaje_aprobatorio INT NOT NULL,
    precio_mxn DECIMAL(10,2) NOT NULL,
    precio_reintento_mxn DECIMAL(10,2) NOT NULL,
    vigencia_meses INT NOT NULL,
    activo BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Banco de preguntas
CREATE TABLE preguntas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    categoria VARCHAR(50) NOT NULL,
    nivel VARCHAR(20) NOT NULL, -- 'basico', 'intermedio', 'avanzado', 'master'
    tipo VARCHAR(30) NOT NULL, -- 'opcion_multiple', 'verdadero_falso', 'video', 'ensayo'
    enunciado TEXT NOT NULL,
    opciones JSONB, -- Para opción múltiple
    respuesta_correcta JSONB,
    explicacion TEXT,
    puntos INT NOT NULL,
    video_url VARCHAR(255),
    activa BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Inscripciones a exámenes
CREATE TABLE inscripciones_examen (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    arbitro_id UUID NOT NULL REFERENCES arbitros(id),
    examen_id UUID NOT NULL REFERENCES examenes(id),
    fecha_programada TIMESTAMP NOT NULL,
    estado VARCHAR(20) DEFAULT 'pendiente', -- 'pendiente', 'pagado', 'en_progreso', 'completado', 'cancelado'
    precio_pagado DECIMAL(10,2),
    descuento_aplicado DECIMAL(5,2) DEFAULT 0,
    pago_id UUID REFERENCES pagos(id),
    created_at TIMESTAMP DEFAULT NOW()
);

-- Intentos de examen
CREATE TABLE intentos_examen (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    inscripcion_id UUID NOT NULL REFERENCES inscripciones_examen(id),
    fecha_inicio TIMESTAMP,
    fecha_fin TIMESTAMP,
    estado VARCHAR(20) DEFAULT 'no_iniciado', -- 'no_iniciado', 'en_progreso', 'completado', 'descalificado'
    puntaje_obtenido INT,
    puntaje_automatico INT,
    puntaje_manual INT,
    aprobado BOOLEAN,
    respuestas JSONB,
    feedback JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Certificaciones emitidas
CREATE TABLE certificaciones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    arbitro_id UUID NOT NULL REFERENCES arbitros(id),
    nivel VARCHAR(20) NOT NULL,
    intento_examen_id UUID REFERENCES intentos_examen(id),
    fecha_emision DATE NOT NULL,
    fecha_vencimiento DATE NOT NULL,
    codigo_verificacion VARCHAR(30) UNIQUE NOT NULL,
    puntaje_examen INT,
    certificado_url VARCHAR(255),
    activa BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Torneo - Zona
CREATE TABLE torneo_zonas (
    torneo_id UUID NOT NULL REFERENCES torneos(id),
    zona_id UUID NOT NULL REFERENCES zonas(id),
    PRIMARY KEY (torneo_id, zona_id)
);

-- Índices
CREATE INDEX idx_preguntas_nivel ON preguntas(nivel, categoria);
CREATE INDEX idx_inscripciones_arbitro ON inscripciones_examen(arbitro_id);
CREATE INDEX idx_certificaciones_arbitro ON certificaciones(arbitro_id);
CREATE INDEX idx_certificaciones_vigentes ON certificaciones(arbitro_id, activa, fecha_vencimiento);
CREATE INDEX idx_arbitro_zonas ON arbitro_zonas(arbitro_id);
```

### 12.2 API Endpoints

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/examenes` | Listar exámenes disponibles |
| GET | `/api/v1/examenes/{id}` | Detalle de examen |
| GET | `/api/v1/arbitros/{id}/certificaciones` | Certificaciones del árbitro |
| POST | `/api/v1/inscripciones-examen` | Inscribirse a examen |
| GET | `/api/v1/inscripciones-examen/{id}` | Estado de inscripción |
| POST | `/api/v1/intentos-examen/{id}/iniciar` | Iniciar examen |
| POST | `/api/v1/intentos-examen/{id}/responder` | Guardar respuesta |
| POST | `/api/v1/intentos-examen/{id}/finalizar` | Enviar examen |
| GET | `/api/v1/intentos-examen/{id}/resultado` | Ver resultado |
| GET | `/api/v1/certificaciones/{codigo}/verificar` | Verificar certificado |
| GET | `/api/v1/zonas` | Listar zonas |
| GET | `/api/v1/zonas/{codigo}/torneos` | Torneos por zona |
| GET | `/api/v1/arbitros/{id}/zonas-disponibles` | Zonas según rango |

### 12.3 TypeScript Service

```typescript
// services/certificacion.service.ts
import { Injectable, BadRequestException } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';

@Injectable()
export class CertificacionService {
  constructor(private prisma: PrismaService) {}

  // Verificar si árbitro puede inscribirse a un examen
  async verificarRequisitos(arbitroId: string, examenId: string) {
    const arbitro = await this.prisma.arbitro.findUnique({
      where: { id: arbitroId },
      include: {
        certificaciones: { where: { activa: true } },
        _count: { select: { partidos: true } }
      }
    });

    const examen = await this.prisma.examen.findUnique({
      where: { id: examenId }
    });

    const requisitos = this.getRequisitosNivel(examen.nivel_destino);
    
    return {
      cumple: this.cumpleRequisitos(arbitro, requisitos),
      requisitos,
      estado_actual: {
        partidos: arbitro._count.partidos,
        evaluacion_promedio: arbitro.evaluacion_promedio,
        certificacion_actual: arbitro.nivel
      }
    };
  }

  // Inscribir a examen
  async inscribirExamen(arbitroId: string, data: InscripcionExamenDto) {
    const { cumple } = await this.verificarRequisitos(arbitroId, data.examen_id);
    
    if (!cumple) {
      throw new BadRequestException('No cumples los requisitos para este examen');
    }

    const examen = await this.prisma.examen.findUnique({
      where: { id: data.examen_id }
    });

    // Calcular descuentos
    const diasAnticipacion = this.calcularDiasAnticipacion(data.fecha_programada);
    let descuento = 0;
    if (diasAnticipacion >= 30) descuento = 10;

    const precioFinal = examen.precio_mxn * (1 - descuento / 100);

    return this.prisma.inscripcionExamen.create({
      data: {
        arbitro_id: arbitroId,
        examen_id: data.examen_id,
        fecha_programada: data.fecha_programada,
        precio_pagado: precioFinal,
        descuento_aplicado: descuento
      }
    });
  }

  // Iniciar examen
  async iniciarExamen(inscripcionId: string) {
    const inscripcion = await this.prisma.inscripcionExamen.findUnique({
      where: { id: inscripcionId },
      include: { examen: true }
    });

    if (inscripcion.estado !== 'pagado') {
      throw new BadRequestException('La inscripción no está pagada');
    }

    // Generar preguntas aleatorias
    const preguntas = await this.generarPreguntasExamen(inscripcion.examen);

    return this.prisma.intentoExamen.create({
      data: {
        inscripcion_id: inscripcionId,
        fecha_inicio: new Date(),
        estado: 'en_progreso',
        respuestas: { preguntas: preguntas.map(p => ({ id: p.id, respuesta: null })) }
      }
    });
  }

  // Generar preguntas aleatorias
  private async generarPreguntasExamen(examen: any) {
    const nivel = examen.nivel_destino;
    
    return this.prisma.pregunta.findMany({
      where: { 
        nivel: this.mapNivelPreguntas(nivel),
        activa: true 
      },
      take: examen.total_preguntas,
      orderBy: { id: 'asc' }, // Usar random en producción
    });
  }

  // Calificar examen
  async calificarExamen(intentoId: string) {
    const intento = await this.prisma.intentoExamen.findUnique({
      where: { id: intentoId },
      include: { 
        inscripcion: { include: { examen: true, arbitro: true } }
      }
    });

    const respuestas = intento.respuestas as any;
    let puntajeAutomatico = 0;
    const feedback: any[] = [];

    for (const resp of respuestas.preguntas) {
      const pregunta = await this.prisma.pregunta.findUnique({
        where: { id: resp.id }
      });

      if (pregunta.tipo !== 'ensayo') {
        const esCorrecta = this.verificarRespuesta(pregunta, resp.respuesta);
        if (esCorrecta) {
          puntajeAutomatico += pregunta.puntos;
        }
        feedback.push({
          pregunta_id: pregunta.id,
          correcta: esCorrecta,
          explicacion: pregunta.explicacion
        });
      }
    }

    const aprobatorio = intento.inscripcion.examen.puntaje_aprobatorio;
    const aprobado = puntajeAutomatico >= aprobatorio;

    await this.prisma.intentoExamen.update({
      where: { id: intentoId },
      data: {
        estado: 'completado',
        fecha_fin: new Date(),
        puntaje_automatico: puntajeAutomatico,
        puntaje_obtenido: puntajeAutomatico, // Se actualiza con manual después
        aprobado,
        feedback
      }
    });

    if (aprobado) {
      await this.emitirCertificacion(intento.inscripcion.arbitro_id, intento);
    }

    return { puntaje: puntajeAutomatico, aprobado, feedback };
  }

  // Emitir certificación
  private async emitirCertificacion(arbitroId: string, intento: any) {
    const nivel = intento.inscripcion.examen.nivel_destino;
    const vigenciaMeses = intento.inscripcion.examen.vigencia_meses;
    
    const fechaVencimiento = new Date();
    fechaVencimiento.setMonth(fechaVencimiento.getMonth() + vigenciaMeses);

    const codigoVerificacion = this.generarCodigoVerificacion(nivel);

    // Crear certificación
    const certificacion = await this.prisma.certificacion.create({
      data: {
        arbitro_id: arbitroId,
        nivel,
        intento_examen_id: intento.id,
        fecha_emision: new Date(),
        fecha_vencimiento: fechaVencimiento,
        codigo_verificacion: codigoVerificacion,
        puntaje_examen: intento.puntaje_obtenido
      }
    });

    // Actualizar rango del árbitro
    await this.prisma.arbitro.update({
      where: { id: arbitroId },
      data: { nivel }
    });

    // Actualizar zonas según nuevo nivel
    await this.actualizarZonasArbitro(arbitroId, nivel);

    return certificacion;
  }

  // Actualizar zonas disponibles según rango
  private async actualizarZonasArbitro(arbitroId: string, nivel: string) {
    const arbitro = await this.prisma.arbitro.findUnique({
      where: { id: arbitroId },
      include: { zonas: { where: { es_principal: true } } }
    });

    const zonaPrincipal = arbitro.zonas[0]?.zona_id;
    if (!zonaPrincipal) return;

    // Obtener zonas según nivel
    const zonasPermitidas = await this.getZonasPermitidasPorNivel(zonaPrincipal, nivel);

    // Actualizar zonas del árbitro
    await this.prisma.arbitroZona.deleteMany({
      where: { arbitro_id: arbitroId, es_principal: false }
    });

    for (const zonaId of zonasPermitidas) {
      await this.prisma.arbitroZona.upsert({
        where: { 
          arbitro_id_zona_id: { arbitro_id: arbitroId, zona_id: zonaId }
        },
        create: { arbitro_id: arbitroId, zona_id: zonaId, es_principal: false },
        update: {}
      });
    }
  }

  private generarCodigoVerificacion(nivel: string): string {
    const prefijo = nivel.toUpperCase().substring(0, 2);
    const año = new Date().getFullYear();
    const random = Math.random().toString(36).substring(2, 8).toUpperCase();
    return `CERT-${año}-${prefijo}-${random}`;
  }
}
```

---

## 13. 🔗 Trazabilidad

### 13.1 Documentos Relacionados

| Documento | Relación |
|-----------|----------|
| [RF-004](./RF-004-registro-arbitros.md) | Sistema base de árbitros |
| [CU-004](../06-casos-uso/CU-004-registro-arbitro.md) | Caso de uso registro árbitro |
| [Políticas](../09-politicas/politicas-uso.md) | Sección de árbitros |
| [RF-005](./RF-005-gestion-torneos.md) | Torneos y asignación |

### 13.2 Reglas de Negocio Relacionadas

| ID | Regla |
|----|-------|
| RN-CERT-01 | Solo puede presentar examen si cumple requisitos |
| RN-CERT-02 | Reintento permitido después de 30 días |
| RN-CERT-03 | Certificación tiene vigencia según nivel |
| RN-CERT-04 | Zonas de acceso dependen del nivel certificado |
| RN-CERT-05 | Descuento por pronto pago 30+ días |
| RN-CERT-06 | Árbitros Master pueden arbitrar a nivel nacional |

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | RF-008-certificacion-arbitros.md |
| **Versión** | v1.0.0 |
| **Última revisión** | 26/02/2026 |
