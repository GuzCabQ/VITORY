# RF-009: Clasificación Geográfica de Torneos

---

## Índice del Documento

- [1. 📋 Información General](#1--información-general)
- [2. 📖 Introducción](#2--introducción)
- [3. 🎯 Objetivo](#3--objetivo)
- [4. 🗺️ Estructura Jerárquica](#4--estructura-jerárquica)
- [5. 📍 Catálogo de Zonas](#5--catálogo-de-zonas)
- [6. 🏆 Clasificación de Torneos](#6--clasificación-de-torneos)
- [7. 🔍 Filtros y Búsqueda](#7--filtros-y-búsqueda)
- [8. 📱 Mockups](#8--mockups)
- [9. ✨ Criterios de Aceptación](#9--criterios-de-aceptación)
- [10. 💾 Especificación Técnica](#10--especificación-técnica)
- [11. 🔗 Trazabilidad](#11--trazabilidad)

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **ID** | RF-009 |
| **Nombre** | Clasificación Geográfica de Torneos |
| **Versión** | v1.0.0 |
| **Fecha** | 26/02/2026 |
| **Prioridad** | Alta |
| **Estado** | Definido |

---

## 2. 📖 Introducción

### 2.1 Descripción General

Este módulo implementa un sistema de clasificación geográfica jerárquica que permite:
- Organizar torneos por ubicación (país, región, estado, ciudad, zona, alcaldía)
- Filtrar torneos cercanos a la ubicación del usuario
- Asignar árbitros según sus zonas autorizadas
- Crear circuitos y ligas regionales

### 2.2 Problema que Resuelve

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🎯 NECESIDADES IDENTIFICADAS                                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  JUGADORES Y EQUIPOS:                                                   │
│  ├── "¿Qué torneos hay cerca de mi zona?"                              │
│  ├── "Quiero ver solo torneos de mi alcaldía"                          │
│  └── "¿Hay ligas en el sur de la ciudad?"                              │
│                                                                          │
│  ORGANIZADORES:                                                         │
│  ├── "Necesito árbitros de la zona norte"                              │
│  ├── "Quiero crear un circuito de alcaldías"                           │
│  └── "¿Cómo organizo un torneo inter-zonas?"                           │
│                                                                          │
│  ÁRBITROS:                                                              │
│  ├── "¿Qué torneos puedo arbitrar con mi nivel?"                       │
│  ├── "¿En qué zonas estoy autorizado?"                                 │
│  └── "¿Cómo amplío mi área de cobertura?"                              │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. 🎯 Objetivo

### 3.1 Objetivo General

Implementar un sistema de clasificación geográfica que permita organizar, filtrar y asignar torneos según ubicación, facilitando la gestión de eventos locales, regionales y nacionales.

### 3.2 Objetivos Específicos

1. ✅ Definir estructura jerárquica de zonas geográficas
2. ✅ Crear catálogo de zonas para México (inicial: CDMX y área metropolitana)
3. ✅ Implementar filtros de búsqueda por ubicación
4. ✅ Relacionar zonas con árbitros certificados
5. ✅ Permitir torneos multi-zona (circuitos)
6. ✅ Soportar geolocalización para sugerencias

---

## 4. 🗺️ Estructura Jerárquica

### 4.1 Niveles de Clasificación

```mermaid
flowchart TB
    subgraph L1["🌎 NIVEL 1: PAÍS"]
        MEXICO[México]
    end

    subgraph L2["📍 NIVEL 2: REGIÓN"]
        R_NORTE[Región Norte]
        R_CENTRO[Región Centro]
        R_SUR[Región Sur]
        R_OCCIDENTE[Región Occidente]
        R_SURESTE[Región Sureste]
    end

    subgraph L3["🏛️ NIVEL 3: ESTADO/ENTIDAD"]
        CDMX[Ciudad de México]
        EDOMEX[Estado de México]
        NL[Nuevo León]
        JAL[Jalisco]
    end

    subgraph L4["🏙️ NIVEL 4: CIUDAD/ZONA METROPOLITANA"]
        CDMX_METRO[CDMX Metropolitano]
        MTY_METRO[Monterrey Metropolitano]
        GDL_METRO[Guadalajara Metropolitano]
    end

    subgraph L5["📌 NIVEL 5: CIRCUITO/SECTOR"]
        CDMX_N[CDMX Norte]
        CDMX_S[CDMX Sur]
        CDMX_O[CDMX Oriente]
        CDMX_P[CDMX Poniente]
        CDMX_C[CDMX Centro]
    end

    subgraph L6["🏘️ NIVEL 6: LOCAL/ALCALDÍA/MUNICIPIO"]
        COY[Coyoacán]
        TLP[Tlalpan]
        BJ[Benito Juárez]
        MH[Miguel Hidalgo]
    end

    MEXICO --> R_NORTE & R_CENTRO & R_SUR & R_OCCIDENTE & R_SURESTE
    R_CENTRO --> CDMX & EDOMEX
    R_NORTE --> NL
    R_OCCIDENTE --> JAL
    
    CDMX --> CDMX_METRO
    CDMX_METRO --> CDMX_N & CDMX_S & CDMX_O & CDMX_P & CDMX_C
    CDMX_S --> COY & TLP
    CDMX_C --> BJ
    CDMX_P --> MH

    style MEXICO fill:#1E88E5,color:#fff
    style R_CENTRO fill:#43A047,color:#fff
    style CDMX fill:#FB8C00,color:#fff
    style CDMX_METRO fill:#8E24AA,color:#fff
    style CDMX_S fill:#E53935,color:#fff
    style COY fill:#00ACC1,color:#fff
```

### 4.2 Propiedades de Cada Nivel

| Nivel | Código | Descripción | Ejemplo | Usos |
|-------|--------|-------------|---------|------|
| 1 | `pais` | País | México | Filtro máximo |
| 2 | `region` | Región geográfica | Centro | Torneos inter-estatales |
| 3 | `estado` | Estado/Entidad | CDMX | Campeonatos estatales |
| 4 | `ciudad` | Zona metropolitana | CDMX Metro | Copas de ciudad |
| 5 | `circuito` | Sector/Zona | CDMX Sur | Ligas zonales |
| 6 | `local` | Alcaldía/Municipio | Coyoacán | Torneos locales |

---

## 5. 📍 Catálogo de Zonas

### 5.1 Región Centro

#### CDMX - Ciudad de México

```yaml
entidad:
  codigo: "MX-CDMX"
  nombre: "Ciudad de México"
  region: "Centro"
  
  circuitos:
    - codigo: "CDMX-N"
      nombre: "CDMX Norte"
      descripcion: "Zona norte de la Ciudad de México"
      alcaldias:
        - codigo: "GAM"
          nombre: "Gustavo A. Madero"
          cp_referencia: ["07000", "07010", "07020"]
          coordenadas: { lat: 19.4878, lng: -99.1139 }
          
        - codigo: "AZC"
          nombre: "Azcapotzalco"
          cp_referencia: ["02000", "02010", "02020"]
          coordenadas: { lat: 19.4869, lng: -99.1837 }

    - codigo: "CDMX-S"
      nombre: "CDMX Sur"
      descripcion: "Zona sur de la Ciudad de México"
      alcaldias:
        - codigo: "COY"
          nombre: "Coyoacán"
          cp_referencia: ["04000", "04100", "04200", "04300"]
          coordenadas: { lat: 19.3467, lng: -99.1617 }
          campos_registrados: 8
          
        - codigo: "TLP"
          nombre: "Tlalpan"
          cp_referencia: ["14000", "14100", "14200"]
          coordenadas: { lat: 19.2925, lng: -99.1661 }
          
        - codigo: "XOC"
          nombre: "Xochimilco"
          cp_referencia: ["16000", "16010", "16020"]
          coordenadas: { lat: 19.2536, lng: -99.1036 }
          
        - codigo: "MIL"
          nombre: "Milpa Alta"
          cp_referencia: ["12000"]
          coordenadas: { lat: 19.1925, lng: -99.0233 }

    - codigo: "CDMX-O"
      nombre: "CDMX Oriente"
      descripcion: "Zona oriente de la Ciudad de México"
      alcaldias:
        - codigo: "IZP"
          nombre: "Iztapalapa"
          cp_referencia: ["09000", "09100", "09200"]
          coordenadas: { lat: 19.3553, lng: -99.0572 }
          
        - codigo: "IZC"
          nombre: "Iztacalco"
          cp_referencia: ["08000", "08100"]
          coordenadas: { lat: 19.3953, lng: -99.0972 }
          
        - codigo: "TLH"
          nombre: "Tláhuac"
          cp_referencia: ["13000", "13100"]
          coordenadas: { lat: 19.2869, lng: -99.0061 }
          
        - codigo: "VC"
          nombre: "Venustiano Carranza"
          cp_referencia: ["15000", "15010"]
          coordenadas: { lat: 19.4261, lng: -99.1028 }

    - codigo: "CDMX-P"
      nombre: "CDMX Poniente"
      descripcion: "Zona poniente de la Ciudad de México"
      alcaldias:
        - codigo: "MH"
          nombre: "Miguel Hidalgo"
          cp_referencia: ["11000", "11200", "11400", "11500"]
          coordenadas: { lat: 19.4347, lng: -99.2011 }
          
        - codigo: "CUA"
          nombre: "Cuajimalpa de Morelos"
          cp_referencia: ["05000", "05100"]
          coordenadas: { lat: 19.3594, lng: -99.2994 }
          
        - codigo: "AO"
          nombre: "Álvaro Obregón"
          cp_referencia: ["01000", "01100", "01200"]
          coordenadas: { lat: 19.3594, lng: -99.2339 }
          
        - codigo: "MC"
          nombre: "La Magdalena Contreras"
          cp_referencia: ["10000", "10100"]
          coordenadas: { lat: 19.3192, lng: -99.2336 }

    - codigo: "CDMX-C"
      nombre: "CDMX Centro"
      descripcion: "Zona centro de la Ciudad de México"
      alcaldias:
        - codigo: "CUAU"
          nombre: "Cuauhtémoc"
          cp_referencia: ["06000", "06010", "06020", "06600"]
          coordenadas: { lat: 19.4269, lng: -99.1478 }
          
        - codigo: "BJ"
          nombre: "Benito Juárez"
          cp_referencia: ["03100", "03200", "03300", "03400"]
          coordenadas: { lat: 19.3983, lng: -99.1586 }
```

#### Estado de México (Zona Metropolitana)

```yaml
entidad:
  codigo: "MX-MEX"
  nombre: "Estado de México"
  region: "Centro"
  
  circuitos:
    - codigo: "MEX-N"
      nombre: "Zona Norte EDOMEX"
      descripcion: "Municipios norte del área metropolitana"
      municipios:
        - codigo: "NAUC"
          nombre: "Naucalpan de Juárez"
          coordenadas: { lat: 19.4757, lng: -99.2394 }
          
        - codigo: "TLAN"
          nombre: "Tlalnepantla de Baz"
          coordenadas: { lat: 19.5369, lng: -99.1950 }
          
        - codigo: "ATIZ"
          nombre: "Atizapán de Zaragoza"
          coordenadas: { lat: 19.5600, lng: -99.2753 }

    - codigo: "MEX-E"
      nombre: "Zona Oriente EDOMEX"
      descripcion: "Municipios oriente del área metropolitana"
      municipios:
        - codigo: "ECATEC"
          nombre: "Ecatepec de Morelos"
          coordenadas: { lat: 19.6010, lng: -99.0600 }
          
        - codigo: "NEZA"
          nombre: "Nezahualcóyotl"
          coordenadas: { lat: 19.4104, lng: -99.0078 }
          
        - codigo: "TEXC"
          nombre: "Texcoco"
          coordenadas: { lat: 19.5150, lng: -98.8817 }

    - codigo: "MEX-S"
      nombre: "Zona Sur EDOMEX"
      descripcion: "Zona Toluca y sur"
      municipios:
        - codigo: "TOL"
          nombre: "Toluca"
          coordenadas: { lat: 19.2925, lng: -99.6569 }
          
        - codigo: "MET"
          nombre: "Metepec"
          coordenadas: { lat: 19.2525, lng: -99.6050 }
```

### 5.2 Otras Regiones (Expandibles)

```yaml
# Nuevo León
entidad:
  codigo: "MX-NL"
  nombre: "Nuevo León"
  region: "Norte"
  circuitos:
    - codigo: "NL-MTY"
      nombre: "Monterrey Metropolitano"
      municipios: ["Monterrey", "San Nicolás", "Guadalupe", "San Pedro Garza García"]
    - codigo: "NL-SUR"
      nombre: "Zona Sur NL"

# Jalisco
entidad:
  codigo: "MX-JAL"
  nombre: "Jalisco"
  region: "Occidente"
  circuitos:
    - codigo: "JAL-GDL"
      nombre: "Guadalajara Metropolitano"
      municipios: ["Guadalajara", "Zapopan", "Tlaquepaque", "Tonalá"]
    - codigo: "JAL-COS"
      nombre: "Zona Costa"
```

---

## 6. 🏆 Clasificación de Torneos

### 6.1 Niveles de Torneo

```mermaid
flowchart LR
    subgraph LOCAL["🏘️ LOCAL"]
        L1[Torneo de Alcaldía]
        L2[Liga de Colonia]
    end

    subgraph ZONAL["📌 ZONAL"]
        Z1[Torneo de Circuito]
        Z2[Copa Zona Sur]
    end

    subgraph CIUDAD["🏙️ CIUDAD"]
        C1[Copa CDMX]
        C2[Liga Metropolitana]
    end

    subgraph ESTATAL["🏛️ ESTATAL"]
        E1[Campeonato Estatal]
    end

    subgraph REGIONAL["📍 REGIONAL"]
        R1[Torneo Región Centro]
    end

    subgraph NACIONAL["🇲🇽 NACIONAL"]
        N1[Liga Nacional]
        N2[Copa México]
    end

    LOCAL -->|Equipos ganadores| ZONAL
    ZONAL -->|Clasificados| CIUDAD
    CIUDAD -->|Campeones| ESTATAL
    ESTATAL -->|Representantes| REGIONAL
    REGIONAL -->|Finalistas| NACIONAL
```

### 6.2 Características por Nivel

| Nivel | Equipos | Inscripción | Árbitro Mín. | Premio Típico |
|-------|---------|-------------|--------------|---------------|
| **Local** | 4-8 | $500-1,000 MXN | Junior | Trofeo + merch |
| **Zonal** | 8-16 | $1,000-2,000 MXN | Senior | $5,000-15,000 MXN |
| **Ciudad** | 16-32 | $2,000-4,000 MXN | Senior/Elite | $20,000-50,000 MXN |
| **Estatal** | 8-16 | $3,000-5,000 MXN | Elite | $50,000-100,000 MXN |
| **Regional** | 8-12 | Por invitación | Elite | $100,000+ MXN |
| **Nacional** | 8-16 | Por clasificación | Master | $200,000+ MXN |

### 6.3 Restricciones de Participación

| Nivel Torneo | Restricción Equipos | Restricción Jugadores |
|--------------|---------------------|----------------------|
| Local | Equipos de la zona | Jugadores residentes en zona |
| Zonal | Equipos de circuitos incluidos | Sin restricción de residencia |
| Ciudad | Equipos de la ciudad | Sin restricción |
| Estatal+ | Equipos del estado+ | Sin restricción |

### 6.4 Tipos Especiales de Torneos

#### Torneo Inter-Zonas

```yaml
tipo: "inter-zonas"
nombre: "Copa Rivalidades CDMX"
descripcion: "Enfrentamiento entre representantes de cada zona"
zonas_participantes:
  - "CDMX-N"
  - "CDMX-S"
  - "CDMX-O"
  - "CDMX-P"
  - "CDMX-C"
formato: "Cada zona envía su campeón"
```

#### Circuito de Torneos

```yaml
tipo: "circuito"
nombre: "Circuito Sur 2026"
descripcion: "Serie de torneos en zona sur con puntuación acumulada"
torneos_incluidos:
  - "Copa Coyoacán Primavera"
  - "Torneo Tlalpan"
  - "Liga Xochimilco"
  - "Copa Sur Final"
puntuacion:
  campeon: 100
  subcampeon: 70
  tercer_lugar: 50
  participacion: 20
```

---

## 7. 🔍 Filtros y Búsqueda

### 7.1 Filtros Disponibles

| Filtro | Tipo | Valores | Descripción |
|--------|------|---------|-------------|
| `zona` | Dropdown jerárquico | Árbol de zonas | Filtrar por ubicación |
| `nivel` | Multi-select | local, zonal, ciudad... | Nivel del torneo |
| `distancia` | Slider | 5-100 km | Radio desde ubicación |
| `fecha_inicio` | Date range | - | Período del torneo |
| `categoria` | Multi-select | Varonil, Femenil, Mixto | Categoría |
| `precio_max` | Slider | $0-$10,000 | Costo máximo inscripción |

### 7.2 Búsqueda por Geolocalización

```yaml
busqueda_cercana:
  parametros:
    - ubicacion_usuario: { lat: 19.3467, lng: -99.1617 }
    - radio_km: 10
    - ordenar_por: "distancia"
    
  resultado:
    - torneo: "Liga Coyoacán Primavera"
      distancia: 2.3 km
      zona: "Coyoacán"
      
    - torneo: "Copa Sur"
      distancia: 5.1 km
      zona: "CDMX-S"
      
    - torneo: "Torneo Tlalpan"
      distancia: 7.8 km
      zona: "Tlalpan"
```

### 7.3 Sugerencias Inteligentes

```yaml
sugerencias:
  basado_en_historial:
    - "Has jugado en CDMX Sur, hay 3 torneos nuevos"
    
  basado_en_equipo:
    - "Tu equipo está registrado en Coyoacán"
    - "Torneos locales disponibles: 2"
    
  basado_en_nivel:
    - "Con tu ranking podrías participar en Copa Ciudad"
```

---

## 8. 📱 Mockups

### 8.1 Búsqueda de Torneos por Zona

```
┌─────────────────────────────────────────────────────────────┐
│  🔍 Buscar Torneos                                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  📍 Ubicación: Coyoacán, CDMX Sur                [Cambiar]  │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  FILTROS                                                     │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  Zona:                                                       │
│  ┌─────────────────────────────────────────────┐            │
│  │  📍 Seleccionar zona                      ▼ │            │
│  │  ├─ 🇲🇽 México                              │            │
│  │  │   ├─ 📍 Región Centro                   │            │
│  │  │   │   ├─ 🏛️ CDMX                        │            │
│  │  │   │   │   ├─ 📌 CDMX Norte              │            │
│  │  │   │   │   ├─ 📌 CDMX Sur  ✓             │            │
│  │  │   │   │   ├─ 📌 CDMX Oriente            │            │
│  │  │   │   │   └─ 📌 CDMX Poniente           │            │
│  │  │   │   └─ 🏛️ Estado de México            │            │
│  └─────────────────────────────────────────────┘            │
│                                                              │
│  Nivel: [○ Local] [● Zonal] [○ Ciudad] [○ Todos]           │
│                                                              │
│  Distancia: ●────────────○ 15 km                            │
│                                                              │
│  Categoría: [✓ Varonil] [✓ Mixto] [○ Femenil]              │
│                                                              │
│                    [BUSCAR]                                  │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  RESULTADOS (12 torneos)                                    │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ 🏆 Copa Coyoacán Primavera 2026                      │    │
│  │ 📍 Coyoacán • 2.1 km • Local                        │    │
│  │ 📅 15 Mar - 30 Abr • 8 equipos                      │    │
│  │ 💰 $800 MXN                                         │    │
│  │ [Ver detalles]                                      │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ 🏆 Liga Sur CDMX                                     │    │
│  │ 📍 CDMX Sur • 4.5 km • Zonal                        │    │
│  │ 📅 1 Abr - 30 Jun • 16 equipos                      │    │
│  │ 💰 $1,500 MXN                                       │    │
│  │ [Ver detalles]                                      │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 Mapa de Torneos

```
┌─────────────────────────────────────────────────────────────┐
│  🗺️ Mapa de Torneos                              [Lista]    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                                                      │    │
│  │         🏆                                          │    │
│  │                     CDMX Norte                      │    │
│  │     🏆                                              │    │
│  │                                                      │    │
│  │  CDMX Poniente      🏆🏆   CDMX Centro              │    │
│  │                                                      │    │
│  │              📍 Tu ubicación                        │    │
│  │                                                      │    │
│  │     🏆🏆🏆          CDMX Sur                        │    │
│  │                                                      │    │
│  │         🏆                   CDMX Oriente           │    │
│  │                                                      │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  🏆 = Torneo activo    📍 = Tu ubicación                    │
│                                                              │
│  Leyenda de colores:                                        │
│  🟢 Local  🔵 Zonal  🟣 Ciudad  🟡 Estatal+                 │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  TORNEO SELECCIONADO                                        │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  🏆 Copa Sur 2026                                           │
│  📍 Campo Azteca, Coyoacán                                  │
│  📅 Inicio: 15 de Marzo                                     │
│  💰 $1,200 MXN por equipo                                   │
│                                                              │
│  [Ver torneo]  [Cómo llegar]  [Inscribir equipo]           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 8.3 Crear Torneo - Selección de Zona

```
┌─────────────────────────────────────────────────────────────┐
│  ←  Crear Torneo (3/7)                                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  📍 UBICACIÓN Y CLASIFICACIÓN                               │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  NIVEL DEL TORNEO                                           │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ● Local (alcaldía/municipio)                               │
│    Solo equipos de la zona pueden participar                │
│                                                              │
│  ○ Zonal (circuito)                                         │
│    Equipos de varias alcaldías/municipios                   │
│                                                              │
│  ○ Ciudad (metropolitano)                                   │
│    Abierto a toda la ciudad                                 │
│                                                              │
│  ○ Estatal                                                  │
│    Requiere aprobación de la plataforma                     │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  ZONA DEL TORNEO                                            │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  Alcaldía/Municipio: [Coyoacán                         ▼]  │
│                                                              │
│  Circuito automático: CDMX Sur                              │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  UBICACIÓN DEL CAMPO                                         │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  Campo: [Campo Deportivo Azteca                        ▼]  │
│                                                              │
│  O agregar nuevo campo:                                     │
│  Dirección: [                                           ]   │
│  [📍 Usar mi ubicación actual]                              │
│                                                              │
│                                                              │
│  [← Anterior]                            [Siguiente →]      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 9. ✨ Criterios de Aceptación

### 9.1 Búsqueda por Zona

```gherkin
Feature: Búsqueda de torneos por zona geográfica

  Scenario: Usuario filtra torneos por alcaldía
    Given el usuario está en la pantalla de búsqueda
    When selecciona la zona "Coyoacán"
    Then solo ve torneos ubicados en Coyoacán
    And los resultados muestran la distancia desde su ubicación

  Scenario: Usuario usa geolocalización
    Given el usuario permite acceso a ubicación
    When activa "Torneos cerca de mí"
    And establece radio de 10 km
    Then ve torneos ordenados por distancia
    And solo aparecen torneos dentro del radio

  Scenario: Usuario navega estructura jerárquica
    Given el usuario está en el filtro de zonas
    When expande "CDMX"
    Then ve los 5 circuitos disponibles
    When selecciona "CDMX Sur"
    Then ve las alcaldías incluidas
    And puede seleccionar una específica
```

### 9.2 Creación de Torneo con Zona

```gherkin
Feature: Crear torneo con clasificación geográfica

  Scenario: Organizador crea torneo local
    Given el organizador está creando un torneo
    When selecciona nivel "Local"
    And elige alcaldía "Tlalpan"
    Then el torneo se clasifica como "Local - Tlalpan"
    And solo equipos de Tlalpan pueden inscribirse

  Scenario: Organizador crea torneo zonal
    Given el organizador está creando un torneo
    When selecciona nivel "Zonal"
    And elige circuito "CDMX Sur"
    Then el torneo permite equipos de Coyoacán, Tlalpan, Xochimilco, Milpa Alta
    And requiere árbitros nivel Senior mínimo
```

### 9.3 Asignación de Árbitros

```gherkin
Feature: Árbitros ven torneos según sus zonas autorizadas

  Scenario: Árbitro Junior ve solo torneos locales
    Given el árbitro tiene rango "Junior"
    And su zona principal es "Coyoacán"
    When busca torneos disponibles
    Then ve torneos de Coyoacán y Benito Juárez (adyacente)
    And no ve torneos de CDMX Norte

  Scenario: Árbitro Elite ve torneos de toda la ciudad
    Given el árbitro tiene rango "Elite"
    And su zona principal es "Coyoacán"
    When busca torneos disponibles
    Then ve todos los torneos de CDMX
    And puede solicitar asignación en cualquier zona
```

---

## 10. 💾 Especificación Técnica

### 10.1 Esquema de Base de Datos

```sql
-- Catálogo de zonas geográficas
CREATE TABLE zonas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    codigo VARCHAR(20) UNIQUE NOT NULL,
    nombre VARCHAR(100) NOT NULL,
    tipo VARCHAR(20) NOT NULL CHECK (tipo IN ('pais', 'region', 'estado', 'ciudad', 'circuito', 'local')),
    zona_padre_id UUID REFERENCES zonas(id),
    descripcion TEXT,
    coordenadas_centro POINT,
    poligono POLYGON, -- Límites geográficos
    codigos_postales TEXT[], -- Array de CPs incluidos
    activa BOOLEAN DEFAULT TRUE,
    orden INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Zonas adyacentes (para determinar acceso de árbitros Junior)
CREATE TABLE zonas_adyacentes (
    zona_id UUID NOT NULL REFERENCES zonas(id),
    zona_adyacente_id UUID NOT NULL REFERENCES zonas(id),
    PRIMARY KEY (zona_id, zona_adyacente_id)
);

-- Configuración de nivel de torneo
CREATE TABLE niveles_torneo (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    codigo VARCHAR(20) UNIQUE NOT NULL,
    nombre VARCHAR(50) NOT NULL,
    descripcion TEXT,
    nivel_arbitro_minimo VARCHAR(20),
    nivel_arbitro_finales VARCHAR(20),
    restriccion_equipos TEXT,
    orden INT DEFAULT 0
);

-- Zonas del torneo (un torneo puede estar en múltiples zonas)
CREATE TABLE torneo_zonas (
    torneo_id UUID NOT NULL REFERENCES torneos(id),
    zona_id UUID NOT NULL REFERENCES zonas(id),
    es_principal BOOLEAN DEFAULT FALSE,
    PRIMARY KEY (torneo_id, zona_id)
);

-- Campos deportivos con ubicación
CREATE TABLE campos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(100) NOT NULL,
    direccion TEXT NOT NULL,
    zona_id UUID NOT NULL REFERENCES zonas(id),
    coordenadas POINT NOT NULL,
    capacidad INT,
    amenidades TEXT[],
    fotos TEXT[],
    activo BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Índices para búsqueda geográfica
CREATE INDEX idx_zonas_tipo ON zonas(tipo);
CREATE INDEX idx_zonas_padre ON zonas(zona_padre_id);
CREATE INDEX idx_campos_coordenadas ON campos USING GIST(coordenadas);
CREATE INDEX idx_zonas_poligono ON zonas USING GIST(poligono);

-- Datos iniciales de niveles de torneo
INSERT INTO niveles_torneo (codigo, nombre, nivel_arbitro_minimo, nivel_arbitro_finales, orden) VALUES
('local', 'Local', 'junior', 'junior', 1),
('zonal', 'Zonal', 'senior', 'senior', 2),
('ciudad', 'Ciudad', 'senior', 'elite', 3),
('estatal', 'Estatal', 'elite', 'elite', 4),
('regional', 'Regional', 'elite', 'master', 5),
('nacional', 'Nacional', 'master', 'master', 6);
```

### 10.2 API Endpoints

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/zonas` | Listar todas las zonas |
| GET | `/api/v1/zonas/arbol` | Árbol jerárquico de zonas |
| GET | `/api/v1/zonas/{codigo}` | Detalle de una zona |
| GET | `/api/v1/zonas/{codigo}/hijos` | Zonas hijas |
| GET | `/api/v1/zonas/{codigo}/torneos` | Torneos en la zona |
| GET | `/api/v1/zonas/{codigo}/campos` | Campos en la zona |
| GET | `/api/v1/zonas/cercanas` | Zonas cerca de coordenadas |
| GET | `/api/v1/torneos/buscar` | Búsqueda con filtros geográficos |
| GET | `/api/v1/torneos/mapa` | Torneos para vista de mapa |
| POST | `/api/v1/campos` | Registrar nuevo campo |

### 10.3 TypeScript Service

```typescript
// services/zona.service.ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';

interface CoordenadaDto {
  lat: number;
  lng: number;
}

interface FiltroTorneoDto {
  zona_id?: string;
  nivel?: string[];
  radio_km?: number;
  ubicacion?: CoordenadaDto;
  fecha_desde?: Date;
  fecha_hasta?: Date;
  categoria?: string[];
  precio_max?: number;
}

@Injectable()
export class ZonaService {
  constructor(private prisma: PrismaService) {}

  // Obtener árbol de zonas
  async getArbolZonas() {
    const zonas = await this.prisma.zona.findMany({
      where: { activa: true },
      orderBy: [{ tipo: 'asc' }, { orden: 'asc' }]
    });

    return this.construirArbol(zonas, null);
  }

  private construirArbol(zonas: any[], padreId: string | null): any[] {
    return zonas
      .filter(z => z.zona_padre_id === padreId)
      .map(zona => ({
        ...zona,
        hijos: this.construirArbol(zonas, zona.id)
      }));
  }

  // Buscar torneos con filtros geográficos
  async buscarTorneos(filtros: FiltroTorneoDto) {
    const where: any = { activo: true };

    // Filtro por zona
    if (filtros.zona_id) {
      const zonasIncluidas = await this.getZonasDescendientes(filtros.zona_id);
      where.torneo_zonas = {
        some: { zona_id: { in: zonasIncluidas } }
      };
    }

    // Filtro por nivel
    if (filtros.nivel?.length) {
      where.nivel = { in: filtros.nivel };
    }

    // Filtro por fecha
    if (filtros.fecha_desde) {
      where.fecha_inicio = { gte: filtros.fecha_desde };
    }

    // Filtro por categoría
    if (filtros.categoria?.length) {
      where.categoria = { in: filtros.categoria };
    }

    // Filtro por precio
    if (filtros.precio_max) {
      where.costo_inscripcion = { lte: filtros.precio_max };
    }

    let torneos = await this.prisma.torneo.findMany({
      where,
      include: {
        torneo_zonas: { include: { zona: true } },
        campo: true
      },
      orderBy: { fecha_inicio: 'asc' }
    });

    // Filtro por distancia (post-query)
    if (filtros.ubicacion && filtros.radio_km) {
      torneos = torneos.filter(t => {
        if (!t.campo?.coordenadas) return false;
        const distancia = this.calcularDistancia(
          filtros.ubicacion!,
          t.campo.coordenadas
        );
        return distancia <= filtros.radio_km!;
      });

      // Ordenar por distancia
      torneos.sort((a, b) => {
        const distA = this.calcularDistancia(filtros.ubicacion!, a.campo.coordenadas);
        const distB = this.calcularDistancia(filtros.ubicacion!, b.campo.coordenadas);
        return distA - distB;
      });
    }

    // Agregar distancia a cada torneo
    return torneos.map(t => ({
      ...t,
      distancia_km: filtros.ubicacion && t.campo?.coordenadas
        ? this.calcularDistancia(filtros.ubicacion, t.campo.coordenadas)
        : null
    }));
  }

  // Obtener zonas descendientes (para filtros inclusivos)
  private async getZonasDescendientes(zonaId: string): Promise<string[]> {
    const resultado: string[] = [zonaId];
    
    const hijos = await this.prisma.zona.findMany({
      where: { zona_padre_id: zonaId, activa: true }
    });

    for (const hijo of hijos) {
      const descendientes = await this.getZonasDescendientes(hijo.id);
      resultado.push(...descendientes);
    }

    return resultado;
  }

  // Obtener zonas disponibles para un árbitro según su nivel
  async getZonasDisponiblesArbitro(arbitroId: string) {
    const arbitro = await this.prisma.arbitro.findUnique({
      where: { id: arbitroId },
      include: {
        zonas: { include: { zona: true } },
        certificacion_actual: true
      }
    });

    const zonaPrincipal = arbitro.zonas.find(z => z.es_principal)?.zona;
    if (!zonaPrincipal) return [];

    const nivel = arbitro.nivel;

    switch (nivel) {
      case 'novato':
        return [zonaPrincipal];

      case 'junior':
        // Zona principal + adyacentes
        const adyacentes = await this.prisma.zonasAdyacentes.findMany({
          where: { zona_id: zonaPrincipal.id },
          include: { zona_adyacente: true }
        });
        return [zonaPrincipal, ...adyacentes.map(a => a.zona_adyacente)];

      case 'senior':
        // Todo el circuito (zona padre)
        if (zonaPrincipal.zona_padre_id) {
          const hermanas = await this.prisma.zona.findMany({
            where: { 
              zona_padre_id: zonaPrincipal.zona_padre_id,
              activa: true
            }
          });
          return hermanas;
        }
        return [zonaPrincipal];

      case 'elite':
        // Toda la ciudad + estados vecinos
        const ciudad = await this.getZonaAncestro(zonaPrincipal.id, 'ciudad');
        if (ciudad) {
          return this.prisma.zona.findMany({
            where: { 
              OR: [
                { zona_padre_id: ciudad.id },
                { id: ciudad.id }
              ],
              activa: true
            }
          });
        }
        return [zonaPrincipal];

      case 'master':
        // Nacional
        return this.prisma.zona.findMany({
          where: { tipo: { not: 'pais' }, activa: true }
        });

      default:
        return [zonaPrincipal];
    }
  }

  private async getZonaAncestro(zonaId: string, tipo: string): Promise<any> {
    const zona = await this.prisma.zona.findUnique({
      where: { id: zonaId }
    });

    if (!zona) return null;
    if (zona.tipo === tipo) return zona;
    if (!zona.zona_padre_id) return null;

    return this.getZonaAncestro(zona.zona_padre_id, tipo);
  }

  // Fórmula Haversine para calcular distancia
  private calcularDistancia(punto1: CoordenadaDto, punto2: any): number {
    const R = 6371; // Radio de la Tierra en km
    const lat1 = punto1.lat * Math.PI / 180;
    const lat2 = punto2.y * Math.PI / 180;
    const dLat = (punto2.y - punto1.lat) * Math.PI / 180;
    const dLng = (punto2.x - punto1.lng) * Math.PI / 180;

    const a = Math.sin(dLat/2) * Math.sin(dLat/2) +
              Math.cos(lat1) * Math.cos(lat2) *
              Math.sin(dLng/2) * Math.sin(dLng/2);
    
    const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
    
    return Math.round(R * c * 10) / 10; // Redondear a 1 decimal
  }
}
```

---

## 11. 🔗 Trazabilidad

### 11.1 Documentos Relacionados

| Documento | Relación |
|-----------|----------|
| [RF-005](./RF-005-gestion-torneos.md) | Gestión de torneos |
| [RF-008](./RF-008-certificacion-arbitros.md) | Certificación y zonas de árbitros |
| [RF-004](./RF-004-registro-arbitros.md) | Registro de árbitros |
| [CU-003](../06-casos-uso/CU-003-inscripcion-torneo.md) | Inscripción a torneos |

### 11.2 Reglas de Negocio Relacionadas

| ID | Regla |
|----|-------|
| RN-ZON-01 | Torneos locales solo aceptan equipos de la zona |
| RN-ZON-02 | Árbitros Junior solo pueden arbitrar en zona local + 1 adyacente |
| RN-ZON-03 | Torneos zonales requieren árbitros Senior mínimo |
| RN-ZON-04 | Finales de ciudad requieren árbitros Elite |
| RN-ZON-05 | Torneos nacionales requieren árbitros Master |

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | RF-009-clasificacion-geografica.md |
| **Versión** | v1.0.0 |
| **Última revisión** | 26/02/2026 |
