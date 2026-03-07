# Sistema de Gestión de Torneos - Tocho Bandera (Flag Football)

## Diagrama de Flujo del Proceso del Torneo (Corregido)

```mermaid
flowchart TD
    subgraph CONFIG["⚙️ FASE 0: CONFIGURACIÓN INICIAL"]
        A0[Administrador accede al sistema] --> A1[Registra campos disponibles]
        A1 --> A2[Define horarios por campo]
        A2 --> A3[Calcula capacidad total]
        A3 --> A4["Capacidad = Campos × Horarios × Días"]
    end

    subgraph CREAR_TORNEO["🏟️ FASE 1: CREACIÓN DEL TORNEO"]
        A4 --> B1[Crear nuevo torneo]
        B1 --> B2[Definir nombre y descripción]
        B2 --> B3[Seleccionar categoría]
        B3 --> B4{¿Horario predefinido?}
        
        B4 -->|Sí - Escenario A| B5A[Asignar días específicos]
        B5A --> B6A[Asignar horarios fijos]
        B6A --> B7A[Calcular cupo máximo de equipos]
        B7A --> B8[Definir fecha límite inscripción]
        
        B4 -->|No - Escenario B| B5B[Definir rango de fechas posibles]
        B5B --> B6B[Cupo abierto/flexible]
        B6B --> B8
        
        B8 --> B9[Definir costo de inscripción]
        B9 --> B10[Publicar torneo - ABIERTO]
    end

    subgraph CATEGORIAS["🏷️ CATEGORÍAS"]
        CAT1[Varonil]
        CAT2[Femenil]
        CAT3[Mixto]
        CAT4[Infantil]
        CAT5[Juvenil]
        CAT6[Veteranos +35]
        CAT7[Especial +90kg]
    end

    subgraph INSCRIPCION["📝 FASE 2: INSCRIPCIÓN DE EQUIPOS"]
        B10 --> C1[Equipo solicita inscripción]
        C1 --> C2{¿Equipo registrado?}
        C2 -->|No| C3[Registrar equipo y jugadores]
        C3 --> C4
        C2 -->|Sí| C4{¿Cumple requisitos categoría?}
        C4 -->|No| C5[Rechazado]
        C4 -->|Sí| C6{¿Hay cupo disponible?}
        C6 -->|No - Escenario A| C7[Lista de espera]
        C6 -->|Sí| C8[Procesar pago]
        C8 --> C9{¿Pago confirmado?}
        C9 -->|No| C10[Pendiente - Reserva temporal]
        C9 -->|Sí| C11[✅ Inscripción confirmada]
        C11 --> C12{¿Más equipos?}
        C12 -->|Sí| C1
        C12 -->|No| C13[Cierre de inscripciones]
    end

    subgraph ARMADO["📅 FASE 3: ARMADO DEL TORNEO"]
        C13 --> D1[Contar equipos inscritos]
        D1 --> D2{¿Suficientes equipos?}
        D2 -->|No| D3[Extender plazo o cancelar]
        D3 --> C1
        D2 -->|Sí| D4[Determinar formato]
        
        D4 --> D5{¿Cantidad de equipos?}
        D5 -->|4-6| D6[Todos contra todos]
        D5 -->|7-12| D7[Grupos + Playoffs]
        D5 -->|13+| D8[Múltiples grupos + Playoffs]
        
        D6 --> D9[Generar rol de partidos]
        D7 --> D9
        D8 --> D9
        
        D9 --> D10{¿Escenario?}
        D10 -->|A - Predefinido| D11A[Asignar partidos a slots fijos]
        D10 -->|B - Flexible| D11B[Calcular horarios necesarios]
        D11B --> D12B[Asignar campos y horarios]
        D11A --> D13[Asignar árbitros]
        D12B --> D13
        D13 --> D14[Publicar calendario oficial]
    end

    subgraph RECURSOS["🏟️ SLOTS DISPONIBLES"]
        direction TB
        R1["📍 Campo 1"]
        R2["📍 Campo 2"]
        R3["📍 Campo 3"]
        
        R1 --> RS1["🕐 Slot 1: 08:00"]
        R1 --> RS2["🕐 Slot 2: 09:30"]
        R1 --> RS3["🕐 Slot 3: 11:00"]
        R1 --> RS4["🕐 ...más slots"]
    end

    subgraph COMPETENCIA["🏈 FASE 4: COMPETENCIA"]
        D14 --> E1[Inicio de jornada]
        E1 --> E2[Ejecutar partidos programados]
        E2 --> E3[Registrar resultados]
        E3 --> E4[Actualizar tabla posiciones]
        E4 --> E5{¿Más jornadas fase regular?}
        E5 -->|Sí| E1
        E5 -->|No| E6[Fin fase regular]
    end

    subgraph PLAYOFFS["🏆 FASE 5: PLAYOFFS"]
        E6 --> F1[Determinar clasificados]
        F1 --> F2[Generar bracket eliminación]
        F2 --> F3[Cuartos de final]
        F3 --> F4[Semifinales]
        F4 --> F5[FINAL]
        F5 --> F6[🥇 CAMPEÓN]
    end

    subgraph CIERRE["📊 FASE 6: CIERRE"]
        F6 --> G1[Premiación]
        G1 --> G2[Estadísticas finales]
        G2 --> G3[Registro histórico]
        G3 --> G4[Torneo finalizado]
    end

    B3 -.-> CATEGORIAS
    D11A -.-> RECURSOS
    D12B -.-> RECURSOS

    style CONFIG fill:#e3f2fd
    style CREAR_TORNEO fill:#fff8e1
    style INSCRIPCION fill:#fff3e0
    style ARMADO fill:#f3e5f5
    style COMPETENCIA fill:#e8f5e9
    style PLAYOFFS fill:#fffde7
    style CIERRE fill:#fce4ec
    style F6 fill:#ffd700,stroke:#ff8f00,stroke-width:3px
```

---

## Explicación de los Escenarios

### 🅰️ Escenario A: Horario PREDEFINIDO

```mermaid
flowchart LR
    subgraph PREDEFINIDO["Escenario A: Horario Fijo"]
        direction TB
        PA1["1. Admin define:\n- Viernes 20:00-23:00\n- Sábado 08:00-14:00"] 
        PA2["2. Campos: 3 disponibles"]
        PA3["3. Slots por día:\n- Viernes: 3 horarios\n- Sábado: 6 horarios"]
        PA4["4. Capacidad:\n3 campos × 9 slots = 27 partidos/semana"]
        PA5["5. Cupo máximo:\nSe calcula según formato"]
        
        PA1 --> PA2 --> PA3 --> PA4 --> PA5
    end
    
    style PREDEFINIDO fill:#e8f5e9
```

**Ventajas:**
- Control total de recursos
- Previsibilidad para jugadores
- Fácil coordinación de árbitros

**Uso típico:** Torneos establecidos, ligas regulares

---

### 🅱️ Escenario B: Horario FLEXIBLE

```mermaid
flowchart LR
    subgraph FLEXIBLE["Escenario B: Horario Flexible"]
        direction TB
        PB1["1. Admin abre torneo\nsin horario fijo"]
        PB2["2. Equipos se inscriben\n(20 equipos registrados)"]
        PB3["3. Calcular partidos:\n20 equipos = X partidos"]
        PB4["4. Asignar recursos\nsegún demanda"]
        PB5["5. Publicar calendario\ncuando cierra inscripción"]
        
        PB1 --> PB2 --> PB3 --> PB4 --> PB5
    end
    
    style FLEXIBLE fill:#fff3e0
```

**Ventajas:**
- Adaptable a la demanda
- No limita inscripciones
- Optimiza uso de canchas

**Uso típico:** Torneos nuevos, eventos especiales

---

## Cálculo de Capacidad (Escenario A)

```mermaid
flowchart TD
    subgraph CALCULO["📊 Cálculo de Capacidad"]
        CC1["Campos disponibles: 3"]
        CC2["Días de juego: Sáb, Dom"]
        CC3["Duración partido: 50 min"]
        CC4["Tiempo entre partidos: 10 min"]
        CC5["Horario: 08:00 - 14:00 = 6 horas"]
        
        CC1 --> CC6
        CC2 --> CC6
        CC3 --> CC6
        CC4 --> CC6
        CC5 --> CC6
        
        CC6["Slots por campo/día:\n6 hrs ÷ 1 hr = 6 partidos"]
        CC6 --> CC7["Total por día:\n3 campos × 6 slots = 18 partidos"]
        CC7 --> CC8["Total fin de semana:\n18 × 2 días = 36 partidos"]
        CC8 --> CC9["Equipos máximo (todos vs todos):\n~9 equipos = 36 partidos"]
    end
    
    style CALCULO fill:#e1f5fe
```

---

## Tabla de Formatos según Equipos Inscritos

| Equipos | Formato | Partidos Fase Regular | Partidos Playoffs | Total |
|---------|---------|----------------------|-------------------|-------|
| 4 | Todos vs todos | 6 | 2 (semi + final) | 8 |
| 6 | Todos vs todos | 15 | 2 | 17 |
| 8 | 2 grupos de 4 | 12 | 4 | 16 |
| 10 | 2 grupos de 5 | 20 | 4 | 24 |
| 12 | 3 grupos de 4 | 18 | 6 | 24 |
| 16 | 4 grupos de 4 | 24 | 8 | 32 |

---

## Flujo de Decisión: ¿Qué Escenario Usar?

```mermaid
flowchart TD
    Q1{¿Tienes recursos fijos\npara el torneo?}
    Q1 -->|Sí| Q2{¿Conoces la demanda\napróximada?}
    Q1 -->|No| RB[Usar Escenario B\nFlexible]
    
    Q2 -->|Sí| RA[Usar Escenario A\nPredefinido]
    Q2 -->|No| Q3{¿Prefieres limitar\ncupo?}
    
    Q3 -->|Sí| RA
    Q3 -->|No| RB
    
    style RA fill:#e8f5e9
    style RB fill:#fff3e0
```

---

## Resumen del Orden Correcto

1. **⚙️ Configurar recursos** → Campos, horarios disponibles
2. **🏟️ Crear torneo** → Decidir escenario A o B
3. **📝 Abrir inscripciones** → Equipos se registran
4. **📅 Armar calendario** → Según equipos inscritos
5. **🏈 Ejecutar competencia** → Jornadas y resultados
6. **🏆 Playoffs y cierre** → Campeón y estadísticas
