# DG-003: Diagrama Entidad-Relación

## Documentos Relacionados

| Documento | Descripción | Enlace |
|-----------|-------------|--------|
| RF-001 | Registro de Jugadores | [Ver RF-001](../03-requerimientos/RF-001-registro-jugadores.md) |
| RF-002 | Registro de Equipos | [Ver RF-002](../03-requerimientos/RF-002-registro-equipos.md) |
| RF-003 | Inscripción a Torneos | [Ver RF-003](../03-requerimientos/RF-003-inscripcion-torneos.md) |
| RF-004 | Registro de Árbitros | [Ver RF-004](../03-requerimientos/RF-004-registro-arbitros.md) |
| RF-005 | Gestión de Torneos | [Ver RF-005](../03-requerimientos/RF-005-gestion-torneos.md) |
| RF-006 | Gestión de Partidos | [Ver RF-006](../03-requerimientos/RF-006-gestion-partidos.md) |
| Glosario | Términos y definiciones | [Ver Glosario](../02-glosario/glosario.md) |
| Casos de Uso | Índice de CU | [Ver Casos de Uso](../06-casos-uso/README.md) |

---

## Modelo de Datos Completo

```mermaid
erDiagram
    JUGADOR {
        uuid id PK
        string nombre
        string apellido_paterno
        string apellido_materno
        date fecha_nacimiento
        enum genero
        string email UK
        string telefono
        string password_hash
        string foto_url
        decimal peso
        decimal estatura
        string contacto_emergencia
        string telefono_emergencia
        enum tipo_sangre
        text alergias
        boolean verificado
        datetime created_at
        datetime updated_at
    }

    EQUIPO {
        uuid id PK
        string nombre UK
        uuid capitan_id FK
        enum categoria_principal
        string logo_url
        string colores
        text descripcion
        int año_fundacion
        json redes_sociales
        datetime created_at
    }

    EQUIPO_JUGADOR {
        uuid id PK
        uuid equipo_id FK
        uuid jugador_id FK
        int numero_jersey
        enum posicion
        boolean es_capitan
        date fecha_ingreso
        enum estado
    }

    TORNEO {
        uuid id PK
        string nombre
        text descripcion
        date fecha_inicio
        date fecha_fin
        date fecha_limite_inscripcion
        int cupo_maximo
        int cupo_minimo
        decimal costo_inscripcion
        enum formato
        enum estado
        int duracion_partido
        int tiempo_entre_partidos
        int arbitros_por_partido
        text reglas_especiales
        json premios
        datetime created_at
    }

    CATEGORIA {
        uuid id PK
        string nombre
        text descripcion
        enum tipo_restriccion
        json restricciones
        boolean activa
    }

    TORNEO_CATEGORIA {
        uuid id PK
        uuid torneo_id FK
        uuid categoria_id FK
    }

    CAMPO {
        uuid id PK
        string nombre
        string direccion
        string descripcion
        boolean activo
        json coordenadas
    }

    HORARIO_DISPONIBLE {
        uuid id PK
        uuid campo_id FK
        enum dia_semana
        time hora_inicio
        time hora_fin
    }

    TORNEO_CAMPO {
        uuid id PK
        uuid torneo_id FK
        uuid campo_id FK
    }

    INSCRIPCION {
        uuid id PK
        uuid equipo_id FK
        uuid torneo_id FK
        uuid categoria_id FK
        datetime fecha_inscripcion
        enum estado
        decimal monto_pagado
        enum metodo_pago
        string comprobante_url
        datetime fecha_pago
        text notas
    }

    ROSTER_TORNEO {
        uuid id PK
        uuid inscripcion_id FK
        uuid jugador_id FK
        int numero_jersey
        enum posicion
    }

    ARBITRO {
        uuid id PK
        string nombre
        string apellido_paterno
        string apellido_materno
        date fecha_nacimiento
        string email UK
        string telefono
        enum rango
        string certificacion UK
        date fecha_certificacion
        string foto_url
        string clabe
        json disponibilidad
        int partidos_arbitrados
        decimal calificacion_promedio
        date fecha_ultimo_ascenso
        boolean activo
    }

    PARTIDO {
        uuid id PK
        uuid torneo_id FK
        uuid equipo_local_id FK
        uuid equipo_visitante_id FK
        uuid campo_id FK
        date fecha
        time hora_inicio
        int jornada
        enum fase
        enum estado
        int puntos_local
        int puntos_visitante
        uuid ganador_id FK
        time hora_real_inicio
        time hora_real_fin
        text notas
    }

    PARTIDO_ARBITRO {
        uuid id PK
        uuid partido_id FK
        uuid arbitro_id FK
        enum rol
        decimal calificacion
        text comentarios
    }

    ESTADISTICA_PARTIDO {
        uuid id PK
        uuid partido_id FK
        uuid equipo_id FK
        int touchdowns
        int conversiones
        int intercepciones
        int sacks
        uuid jugador_destacado_id FK
    }

    TABLA_POSICIONES {
        uuid id PK
        uuid torneo_id FK
        uuid categoria_id FK
        uuid equipo_id FK
        int partidos_jugados
        int victorias
        int empates
        int derrotas
        int puntos_favor
        int puntos_contra
        int diferencia
        int puntos_tabla
        int posicion
    }

    %% Relaciones
    JUGADOR ||--o{ EQUIPO_JUGADOR : "pertenece a"
    EQUIPO ||--o{ EQUIPO_JUGADOR : "tiene"
    EQUIPO ||--o| JUGADOR : "capitán"
    
    TORNEO ||--o{ TORNEO_CATEGORIA : "incluye"
    CATEGORIA ||--o{ TORNEO_CATEGORIA : "en"
    
    TORNEO ||--o{ TORNEO_CAMPO : "usa"
    CAMPO ||--o{ TORNEO_CAMPO : "asignado a"
    CAMPO ||--o{ HORARIO_DISPONIBLE : "tiene"
    
    EQUIPO ||--o{ INSCRIPCION : "se inscribe"
    TORNEO ||--o{ INSCRIPCION : "recibe"
    CATEGORIA ||--o{ INSCRIPCION : "en categoría"
    
    INSCRIPCION ||--o{ ROSTER_TORNEO : "incluye"
    JUGADOR ||--o{ ROSTER_TORNEO : "inscrito en"
    
    TORNEO ||--o{ PARTIDO : "tiene"
    EQUIPO ||--o{ PARTIDO : "juega local"
    EQUIPO ||--o{ PARTIDO : "juega visitante"
    CAMPO ||--o{ PARTIDO : "sede"
    
    PARTIDO ||--o{ PARTIDO_ARBITRO : "arbitrado por"
    ARBITRO ||--o{ PARTIDO_ARBITRO : "arbitra"
    
    PARTIDO ||--o{ ESTADISTICA_PARTIDO : "genera"
    EQUIPO ||--o{ ESTADISTICA_PARTIDO : "estadísticas de"
    
    TORNEO ||--o{ TABLA_POSICIONES : "tabla"
    EQUIPO ||--o{ TABLA_POSICIONES : "posición de"
```

## Detalle de Entidades Principales

### Enumeraciones

```mermaid
classDiagram
    class Genero {
        <<enumeration>>
        MASCULINO
        FEMENINO
    }

    class EstadoTorneo {
        <<enumeration>>
        BORRADOR
        ABIERTO
        CERRADO
        EN_CURSO
        FINALIZADO
        CANCELADO
        SUSPENDIDO
    }

    class FormatoTorneo {
        <<enumeration>>
        ROUND_ROBIN
        GRUPOS_PLAYOFFS
        ELIMINACION_DIRECTA
        DOBLE_ELIMINACION
    }

    class EstadoInscripcion {
        <<enumeration>>
        PENDIENTE
        CONFIRMADA
        RECHAZADA
        CANCELADA
        LISTA_ESPERA
    }

    class EstadoPartido {
        <<enumeration>>
        PROGRAMADO
        CONFIRMADO
        EN_CURSO
        FINALIZADO
        SUSPENDIDO
        REPROGRAMADO
        FORFEIT
    }

    class RangoArbitro {
        <<enumeration>>
        NOVATO
        JUNIOR
        SENIOR
        ELITE
        MASTER
    }

    class FasePartido {
        <<enumeration>>
        REGULAR
        CUARTOS
        SEMIFINAL
        TERCER_LUGAR
        FINAL
    }

    class DiaSemana {
        <<enumeration>>
        LUNES
        MARTES
        MIERCOLES
        JUEVES
        VIERNES
        SABADO
        DOMINGO
    }
```

## Modelo Simplificado por Módulo

### Módulo Jugadores y Equipos

```mermaid
erDiagram
    JUGADOR ||--o{ EQUIPO_JUGADOR : pertenece
    EQUIPO ||--o{ EQUIPO_JUGADOR : tiene
    EQUIPO ||--|| JUGADOR : capitan

    JUGADOR {
        uuid id PK
        string nombre
        string email UK
        enum genero
        date fecha_nacimiento
        decimal peso
    }

    EQUIPO {
        uuid id PK
        string nombre UK
        uuid capitan_id FK
    }

    EQUIPO_JUGADOR {
        uuid equipo_id FK
        uuid jugador_id FK
        int numero
        boolean es_capitan
    }
```

### Módulo Torneos e Inscripciones

```mermaid
erDiagram
    TORNEO ||--o{ INSCRIPCION : recibe
    EQUIPO ||--o{ INSCRIPCION : solicita
    CATEGORIA ||--o{ INSCRIPCION : categoriza
    INSCRIPCION ||--o{ ROSTER_TORNEO : incluye
    JUGADOR ||--o{ ROSTER_TORNEO : registra

    TORNEO {
        uuid id PK
        string nombre
        enum estado
        int cupo_maximo
    }

    INSCRIPCION {
        uuid id PK
        uuid torneo_id FK
        uuid equipo_id FK
        uuid categoria_id FK
        enum estado
    }

    ROSTER_TORNEO {
        uuid inscripcion_id FK
        uuid jugador_id FK
    }
```

### Módulo Partidos y Árbitros

```mermaid
erDiagram
    TORNEO ||--o{ PARTIDO : programa
    PARTIDO ||--o{ PARTIDO_ARBITRO : asigna
    ARBITRO ||--o{ PARTIDO_ARBITRO : arbitra
    CAMPO ||--o{ PARTIDO : sede

    PARTIDO {
        uuid id PK
        uuid torneo_id FK
        uuid equipo_local_id FK
        uuid equipo_visitante_id FK
        uuid campo_id FK
        date fecha
        time hora
        enum estado
        int puntos_local
        int puntos_visitante
    }

    ARBITRO {
        uuid id PK
        string nombre
        enum rango
        decimal calificacion
    }

    PARTIDO_ARBITRO {
        uuid partido_id FK
        uuid arbitro_id FK
        enum rol
    }
```

## Índices Recomendados

```sql
-- Jugadores
CREATE INDEX idx_jugador_email ON jugador(email);
CREATE INDEX idx_jugador_verificado ON jugador(verificado);

-- Equipos
CREATE INDEX idx_equipo_nombre ON equipo(nombre);
CREATE INDEX idx_equipo_capitan ON equipo(capitan_id);

-- Inscripciones
CREATE INDEX idx_inscripcion_torneo ON inscripcion(torneo_id);
CREATE INDEX idx_inscripcion_equipo ON inscripcion(equipo_id);
CREATE INDEX idx_inscripcion_estado ON inscripcion(estado);

-- Partidos
CREATE INDEX idx_partido_torneo ON partido(torneo_id);
CREATE INDEX idx_partido_fecha ON partido(fecha);
CREATE INDEX idx_partido_estado ON partido(estado);
CREATE INDEX idx_partido_equipos ON partido(equipo_local_id, equipo_visitante_id);

-- Árbitros
CREATE INDEX idx_arbitro_rango ON arbitro(rango);
CREATE INDEX idx_arbitro_calificacion ON arbitro(calificacion_promedio);
```
