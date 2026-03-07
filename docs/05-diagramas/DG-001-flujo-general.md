# DG-001: Diagrama de Flujo General del Sistema

## Documentos Relacionados

| Documento | Descripción | Enlace |
|-----------|-------------|--------|
| Visión General | Alcance del proyecto | [Ver Visión](../01-vision/vision-general.md) |
| Casos de Uso | Índice de CU | [Ver Casos de Uso](../06-casos-uso/README.md) |
| Diagrama ER | Modelo de datos | [Ver DG-003](./DG-003-entidad-relacion.md) |
| Flujo Inscripción | Detalle de inscripción | [Ver DG-002](./DG-002-flujo-inscripcion.md) |
| Glosario | Términos | [Ver Glosario](../02-glosario/glosario.md) |

---

## Flujo Principal del Torneo

```mermaid
flowchart TD
    subgraph CONFIG["⚙️ FASE 0: CONFIGURACIÓN"]
        A0[Admin configura sistema] --> A1[Registra campos]
        A1 --> A2[Define horarios disponibles]
        A2 --> A3[Capacidad calculada]
    end

    subgraph TORNEO["🏟️ FASE 1: CREAR TORNEO"]
        A3 --> B1[Crear torneo]
        B1 --> B2[Configurar categorías]
        B2 --> B3{¿Escenario?}
        B3 -->|Predefinido| B4[Asignar recursos fijos]
        B3 -->|Flexible| B5[Recursos según demanda]
        B4 --> B6[Publicar torneo]
        B5 --> B6
    end

    subgraph REGISTRO["📋 FASE 2: REGISTRO"]
        B6 --> C1[Jugadores se registran]
        C1 --> C2[Crean/unen equipos]
        C2 --> C3[Equipos se inscriben]
        C3 --> C4{¿Cumple requisitos?}
        C4 -->|No| C5[Ajustar roster]
        C5 --> C4
        C4 -->|Sí| C6[Pagar inscripción]
        C6 --> C7[Inscripción confirmada]
    end

    subgraph ARBITROS["👨‍⚖️ ÁRBITROS"]
        AR1[Árbitros se registran]
        AR2[Certificación validada]
        AR3[Rango: Novato]
        AR4[Disponibilidad]
        AR1 --> AR2 --> AR3 --> AR4
    end

    subgraph ARMADO["📅 FASE 3: ARMADO"]
        C7 --> D1[Cierre inscripciones]
        D1 --> D2{¿Equipos suficientes?}
        D2 -->|No| D3[Extender o cancelar]
        D2 -->|Sí| D4[Generar calendario]
        D4 --> D5[Asignar campos/horarios]
        D5 --> D6[Asignar árbitros]
        AR4 -.-> D6
        D6 --> D7[Publicar calendario]
    end

    subgraph COMPETENCIA["🏈 FASE 4: COMPETENCIA"]
        D7 --> E1[Jornada de partidos]
        E1 --> E2[Ejecutar partidos]
        E2 --> E3[Registrar resultados]
        E3 --> E4[Actualizar tabla]
        E4 --> E5{¿Más jornadas?}
        E5 -->|Sí| E1
        E5 -->|No| E6[Fin fase regular]
    end

    subgraph PLAYOFFS["🏆 FASE 5: PLAYOFFS"]
        E6 --> F1[Determinar clasificados]
        F1 --> F2[Generar bracket]
        F2 --> F3[Cuartos de final]
        F3 --> F4[Semifinales]
        F4 --> F5[FINAL]
        F5 --> F6[🥇 CAMPEÓN]
    end

    subgraph CIERRE["📊 FASE 6: CIERRE"]
        F6 --> G1[Premiación]
        G1 --> G2[Estadísticas]
        G2 --> G3[Historial]
    end

    style CONFIG fill:#e3f2fd
    style TORNEO fill:#fff8e1
    style REGISTRO fill:#fff3e0
    style ARBITROS fill:#f3e5f5
    style ARMADO fill:#e8f5e9
    style COMPETENCIA fill:#e1f5fe
    style PLAYOFFS fill:#fffde7
    style CIERRE fill:#fce4ec
    style F6 fill:#ffd700,stroke:#ff8f00,stroke-width:3px
```

## Interacción entre Módulos

```mermaid
flowchart LR
    subgraph USUARIOS["👥 Usuarios"]
        U1[Jugador]
        U2[Capitán]
        U3[Árbitro]
        U4[Admin]
    end

    subgraph MODULOS["📦 Módulos"]
        M1[(Jugadores)]
        M2[(Equipos)]
        M3[(Torneos)]
        M4[(Inscripciones)]
        M5[(Partidos)]
        M6[(Árbitros)]
        M7[(Campos)]
    end

    U1 --> M1
    U2 --> M2
    U2 --> M4
    U3 --> M5
    U3 --> M6
    U4 --> M3
    U4 --> M7

    M1 --> M2
    M2 --> M4
    M4 --> M3
    M3 --> M5
    M6 --> M5
    M7 --> M5
```

## Ciclo de Vida del Torneo

```mermaid
timeline
    title Ciclo de Vida del Torneo
    section Preparación
        Semana -4 : Crear torneo
                  : Configurar categorías
                  : Definir recursos
        Semana -3 : Abrir inscripciones
                  : Promoción
    section Inscripción
        Semana -2 : Equipos se inscriben
                  : Validar requisitos
                  : Procesar pagos
        Semana -1 : Cerrar inscripciones
                  : Generar calendario
                  : Asignar árbitros
    section Competencia
        Semana 1-4 : Fase regular
                   : Registrar resultados
                   : Actualizar tabla
        Semana 5 : Playoffs
                 : Semifinales
                 : Final
    section Cierre
        Semana 6 : Premiación
                 : Estadísticas
                 : Histórico
```
