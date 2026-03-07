# DG-002: Diagrama de Flujo de Inscripción

## Documentos Relacionados

| Documento | Descripción | Enlace |
|-----------|-------------|--------|
| CU-001 | Registro de Jugador | [Ver CU-001](../06-casos-uso/CU-001-registro-jugador.md) |
| CU-002 | Registro de Equipo | [Ver CU-002](../06-casos-uso/CU-002-registro-equipo.md) |
| CU-003 | Inscripción a Torneo | [Ver CU-003](../06-casos-uso/CU-003-inscripcion-torneo.md) |
| RF-001 | Registro de Jugadores | [Ver RF-001](../03-requerimientos/RF-001-registro-jugadores.md) |
| RF-002 | Registro de Equipos | [Ver RF-002](../03-requerimientos/RF-002-registro-equipos.md) |
| RF-003 | Inscripción a Torneos | [Ver RF-003](../03-requerimientos/RF-003-inscripcion-torneos.md) |
| Glosario | Términos de Inscripción | [Ver Glosario](../02-glosario/glosario.md#4-términos-de-inscripción) |

---

## Flujo Completo de Inscripción

```mermaid
flowchart TD
    subgraph JUGADOR["👤 REGISTRO DE JUGADOR"]
        J1[Nuevo usuario] --> J2[Formulario registro]
        J2 --> J3[Datos personales]
        J3 --> J4[Validar email único]
        J4 --> J5{¿Email existe?}
        J5 -->|Sí| J6[Error: ya registrado]
        J5 -->|No| J7[Crear cuenta pendiente]
        J7 --> J8[Enviar verificación]
        J8 --> J9{¿Verificó?}
        J9 -->|No| J10[Cuenta inactiva]
        J9 -->|Sí| J11[✅ Cuenta activa]
    end

    subgraph EQUIPO["🏈 REGISTRO DE EQUIPO"]
        J11 --> E1{¿Tiene equipo?}
        E1 -->|Sí| E2[Ir a inscripción]
        E1 -->|No| E3{¿Crear o unirse?}
        E3 -->|Crear| E4[Nombre único]
        E4 --> E5{¿Disponible?}
        E5 -->|No| E4
        E5 -->|Sí| E6[Seleccionar categoría]
        E6 --> E7[Subir logo]
        E7 --> E8[Equipo creado]
        E8 --> E9[Usuario es capitán]
        
        E3 -->|Unirse| E10[Buscar equipos]
        E10 --> E11[Solicitar unión]
        E11 --> E12{¿Capitán acepta?}
        E12 -->|No| E10
        E12 -->|Sí| E13[Agregado al roster]
        
        E9 --> E14[Invitar jugadores]
        E14 --> E15{¿Roster ≥5?}
        E15 -->|No| E14
        E15 -->|Sí| E2
        E13 --> E16[Esperar inscripción]
    end

    subgraph INSCRIPCION["📝 INSCRIPCIÓN A TORNEO"]
        E2 --> I1[Ver torneos disponibles]
        I1 --> I2[Seleccionar torneo]
        I2 --> I3{¿Torneo abierto?}
        I3 -->|No| I4[No disponible]
        I3 -->|Sí| I5{¿Hay cupo?}
        I5 -->|No| I6{¿Lista espera?}
        I6 -->|Sí| I7[Agregar a espera]
        I6 -->|No| I8[Torneo lleno]
        I5 -->|Sí| I9[Seleccionar categoría]
    end

    subgraph VALIDACION["✅ VALIDACIÓN DE CATEGORÍA"]
        I9 --> V1[Mostrar jugadores]
        V1 --> V2[Seleccionar roster torneo]
        V2 --> V3{¿Mín 5 jugadores?}
        V3 -->|No| V4[Agregar jugadores]
        V4 --> V2
        V3 -->|Sí| V5{¿Máx 12 jugadores?}
        V5 -->|No| V6[Reducir roster]
        V6 --> V2
        V5 -->|Sí| V7[Validar por categoría]
        
        V7 --> V8{¿Categoría?}
        V8 -->|Varonil| V9{¿Todos M?}
        V8 -->|Femenil| V10{¿Todas F?}
        V8 -->|Mixto| V11{¿≥2 F?}
        V8 -->|Infantil| V12{¿8-12 años?}
        V8 -->|Juvenil| V13{¿13-17 años?}
        V8 -->|Veteranos| V14{¿≥35 años?}
        V8 -->|+90kg| V15{¿≥90kg?}
        
        V9 -->|No| V16[❌ Error género]
        V10 -->|No| V16
        V11 -->|No| V17[❌ Faltan mujeres]
        V12 -->|No| V18[❌ Error edad]
        V13 -->|No| V18
        V14 -->|No| V18
        V15 -->|No| V19[❌ Error peso]
        
        V9 -->|Sí| V20[✅ Categoría OK]
        V10 -->|Sí| V20
        V11 -->|Sí| V20
        V12 -->|Sí| V20
        V13 -->|Sí| V20
        V14 -->|Sí| V20
        V15 -->|Sí| V20
        
        V16 --> V2
        V17 --> V2
        V18 --> V2
        V19 --> V2
    end

    subgraph PAGO["💰 PROCESO DE PAGO"]
        V20 --> P1{¿Jugador duplicado?}
        P1 -->|Sí| P2[❌ Ya inscrito]
        P2 --> V2
        P1 -->|No| P3[Mostrar resumen]
        P3 --> P4[Seleccionar método pago]
        P4 --> P5{¿Método?}
        P5 -->|Transferencia| P6[Datos bancarios]
        P6 --> P7[Subir comprobante]
        P7 --> P8[Esperar validación]
        P5 -->|Efectivo| P9[Generar referencia]
        P9 --> P10[Pagar en punto]
        P10 --> P8
        P5 -->|En línea| P11[Procesar pago]
        P11 --> P12{¿Exitoso?}
        P12 -->|No| P4
        P12 -->|Sí| P13[Pago confirmado]
        P8 --> P13
    end

    subgraph CONFIRMACION["✅ CONFIRMACIÓN"]
        P13 --> C1[Inscripción confirmada]
        C1 --> C2[Generar comprobante]
        C2 --> C3[Enviar email]
        C3 --> C4[Actualizar cupo]
        C4 --> C5[🎉 Inscrito]
    end

    style J11 fill:#90EE90
    style E9 fill:#87CEEB
    style V20 fill:#90EE90
    style C5 fill:#FFD700
```

## Datos Requeridos por Entidad

### Jugador (Registro)

```mermaid
flowchart LR
    subgraph OBLIGATORIOS["📋 Datos Obligatorios"]
        O1[Nombre]
        O2[Apellido Paterno]
        O3[Apellido Materno]
        O4[Fecha Nacimiento]
        O5[Género]
        O6[Email]
        O7[Teléfono]
        O8[Contraseña]
    end

    subgraph OPCIONALES["📝 Datos Opcionales"]
        OP1[Foto]
        OP2[Peso]
        OP3[Estatura]
        OP4[Posición]
        OP5[Número preferido]
        OP6[Contacto emergencia]
        OP7[Tipo sangre]
        OP8[Alergias]
    end

    subgraph CALCULADOS["🔢 Calculados"]
        C1[Edad]
        C2[Categoría edad]
    end

    O4 --> C1
    C1 --> C2
```

### Equipo (Registro)

```mermaid
flowchart LR
    subgraph EQUIPO_OBL["📋 Obligatorios"]
        EO1[Nombre único]
        EO2[Capitán]
        EO3[Categoría principal]
    end

    subgraph EQUIPO_OPC["📝 Opcionales"]
        EOP1[Logo]
        EOP2[Colores]
        EOP3[Descripción]
        EOP4[Año fundación]
        EOP5[Redes sociales]
    end

    subgraph ROSTER["👥 Roster"]
        R1[Jugador ID]
        R2[Número jersey]
        R3[Posición]
        R4[Es capitán]
        R5[Estado]
    end
```

### Inscripción (Torneo)

```mermaid
flowchart LR
    subgraph INSCRIPCION_DATA["📋 Datos Inscripción"]
        ID1[Equipo]
        ID2[Torneo]
        ID3[Categoría]
        ID4[Roster torneo]
        ID5[Fecha inscripción]
        ID6[Estado]
        ID7[Monto pagado]
        ID8[Comprobante]
    end
```

## Validaciones por Categoría

```mermaid
flowchart TD
    subgraph MATRIZ["📊 Matriz de Validación"]
        CAT[Categoría seleccionada]
        
        CAT --> VAR[Varonil]
        CAT --> FEM[Femenil]
        CAT --> MIX[Mixto]
        CAT --> INF[Infantil]
        CAT --> JUV[Juvenil]
        CAT --> VET[Veteranos]
        CAT --> ESP[+90kg]
        
        VAR --> VAR_V["✓ Género = M\n✓ Sin límite edad\n✓ Sin límite peso"]
        FEM --> FEM_V["✓ Género = F\n✓ Sin límite edad\n✓ Sin límite peso"]
        MIX --> MIX_V["✓ Mín 2 mujeres\n✓ Sin límite edad\n✓ Sin límite peso"]
        INF --> INF_V["✓ Cualquier género\n✓ Edad 8-12\n✓ Sin límite peso"]
        JUV --> JUV_V["✓ Cualquier género\n✓ Edad 13-17\n✓ Sin límite peso"]
        VET --> VET_V["✓ Cualquier género\n✓ Edad ≥35\n✓ Sin límite peso"]
        ESP --> ESP_V["✓ Cualquier género\n✓ Sin límite edad\n✓ Peso ≥90kg"]
    end
```

## Estados de Inscripción

```mermaid
stateDiagram-v2
    [*] --> Iniciada: Capitán inicia inscripción
    Iniciada --> RosterValidado: Roster cumple requisitos
    Iniciada --> Rechazada: No cumple requisitos
    RosterValidado --> PendientePago: Esperar pago
    PendientePago --> Confirmada: Pago verificado
    PendientePago --> Cancelada: Tiempo expirado
    Confirmada --> Modificada: Cambio de roster
    Modificada --> Confirmada: Cambio válido
    Confirmada --> [*]: Torneo inicia
    Rechazada --> [*]
    Cancelada --> [*]
```
