# Casos de Uso - Sistema GestDeport

## Diagrama General de Casos de Uso

```mermaid
flowchart LR
    subgraph Actores
        JUG((Jugador))
        CAP((Capitán))
        ARB((Árbitro))
        ADM((Admin))
        SIS((Sistema))
    end

    subgraph UC_Jugadores["Gestión de Jugadores"]
        UC01[Registrarse]
        UC02[Verificar email]
        UC03[Editar perfil]
        UC04[Ver historial]
    end

    subgraph UC_Equipos["Gestión de Equipos"]
        UC10[Crear equipo]
        UC11[Invitar jugador]
        UC12[Aceptar invitación]
        UC13[Gestionar roster]
        UC14[Transferir capitanía]
    end

    subgraph UC_Torneos["Gestión de Torneos"]
        UC20[Crear torneo]
        UC21[Configurar torneo]
        UC22[Publicar torneo]
        UC23[Ver torneos]
        UC24[Inscribir equipo]
        UC25[Generar calendario]
    end

    subgraph UC_Arbitros["Gestión de Árbitros"]
        UC30[Registrar árbitro]
        UC31[Validar certificación]
        UC32[Asignar partido]
        UC33[Evaluar árbitro]
        UC34[Ascender rango]
    end

    subgraph UC_Partidos["Gestión de Partidos"]
        UC40[Ver calendario]
        UC41[Registrar resultado]
        UC42[Ver estadísticas]
        UC43[Reprogramar partido]
    end

    JUG --> UC01
    JUG --> UC02
    JUG --> UC03
    JUG --> UC04
    JUG --> UC12
    JUG --> UC23
    JUG --> UC40
    JUG --> UC42

    CAP --> UC10
    CAP --> UC11
    CAP --> UC13
    CAP --> UC14
    CAP --> UC24

    ARB --> UC30
    ARB --> UC41
    ARB --> UC40

    ADM --> UC20
    ADM --> UC21
    ADM --> UC22
    ADM --> UC25
    ADM --> UC31
    ADM --> UC32
    ADM --> UC33
    ADM --> UC34
    ADM --> UC43

    SIS --> UC25
    SIS --> UC32
```

---

## CU-01: Registrar Jugador

| Campo | Descripción |
|-------|-------------|
| **ID** | CU-01 |
| **Nombre** | Registrar Jugador |
| **Actor Principal** | Jugador |
| **Precondiciones** | Ninguna |
| **Postcondiciones** | Cuenta creada en estado pendiente |

### Flujo Principal

1. El usuario accede a la página de registro
2. El sistema muestra el formulario de registro
3. El usuario ingresa sus datos personales
4. El sistema valida los datos
5. El sistema verifica que el email no exista
6. El sistema crea la cuenta en estado "pendiente"
7. El sistema envía email de verificación
8. El sistema muestra mensaje de confirmación

### Flujos Alternativos

**4a. Datos inválidos**
1. El sistema muestra errores de validación
2. El usuario corrige los datos
3. Continúa en paso 4

**5a. Email ya registrado**
1. El sistema muestra error "Email ya existe"
2. El usuario puede recuperar contraseña
3. Fin del caso de uso

### Diagrama de Secuencia

```mermaid
sequenceDiagram
    actor J as Jugador
    participant W as Web
    participant S as Sistema
    participant DB as Base Datos
    participant E as Email

    J->>W: Accede a registro
    W->>J: Muestra formulario
    J->>W: Ingresa datos
    W->>S: Validar datos
    S->>DB: Verificar email
    DB-->>S: Email disponible
    S->>DB: Crear cuenta (pendiente)
    DB-->>S: OK
    S->>E: Enviar verificación
    E-->>J: Email con link
    S-->>W: Cuenta creada
    W-->>J: Mensaje confirmación
```

---

## CU-10: Crear Equipo

| Campo | Descripción |
|-------|-------------|
| **ID** | CU-10 |
| **Nombre** | Crear Equipo |
| **Actor Principal** | Jugador verificado |
| **Precondiciones** | Usuario con cuenta verificada |
| **Postcondiciones** | Equipo creado, usuario es capitán |

### Flujo Principal

1. El jugador selecciona "Crear equipo"
2. El sistema muestra formulario
3. El jugador ingresa nombre del equipo
4. El sistema verifica disponibilidad del nombre
5. El jugador selecciona categoría principal
6. El jugador sube logo (opcional)
7. El sistema crea el equipo
8. El sistema asigna al jugador como capitán
9. El sistema muestra página del equipo

### Diagrama de Secuencia

```mermaid
sequenceDiagram
    actor C as Capitán
    participant W as Web
    participant S as Sistema
    participant DB as Base Datos

    C->>W: Crear equipo
    W->>C: Formulario
    C->>W: Nombre + categoría
    W->>S: Verificar nombre
    S->>DB: Buscar nombre
    DB-->>S: No existe
    S->>DB: Crear equipo
    S->>DB: Asignar capitán
    DB-->>S: OK
    S-->>W: Equipo creado
    W-->>C: Página del equipo
```

---

## CU-24: Inscribir Equipo a Torneo

| Campo | Descripción |
|-------|-------------|
| **ID** | CU-24 |
| **Nombre** | Inscribir Equipo a Torneo |
| **Actor Principal** | Capitán |
| **Precondiciones** | Torneo abierto, equipo con mín 5 jugadores |
| **Postcondiciones** | Inscripción confirmada o en espera |

### Flujo Principal

1. El capitán accede a torneos disponibles
2. El sistema muestra lista de torneos
3. El capitán selecciona un torneo
4. El sistema muestra detalles y categorías
5. El capitán selecciona categoría
6. El sistema muestra jugadores del equipo
7. El capitán selecciona roster (5-12 jugadores)
8. El sistema valida requisitos de categoría
9. El sistema muestra resumen y costo
10. El capitán selecciona método de pago
11. El capitán completa el pago
12. El sistema confirma inscripción
13. El sistema envía comprobante por email

### Flujos Alternativos

**4a. Torneo sin cupo**
1. El sistema ofrece lista de espera
2. El capitán acepta o rechaza
3. Si acepta, se agrega a lista de espera

**8a. No cumple requisitos de categoría**
1. El sistema muestra jugadores que no cumplen
2. El capitán ajusta el roster
3. Continúa en paso 8

**12a. Jugador ya inscrito con otro equipo**
1. El sistema muestra error
2. El capitán debe remover al jugador
3. Continúa en paso 7

### Diagrama de Secuencia

```mermaid
sequenceDiagram
    actor C as Capitán
    participant W as Web
    participant S as Sistema
    participant DB as Base Datos
    participant P as Pagos
    participant E as Email

    C->>W: Ver torneos
    W->>S: Obtener torneos
    S->>DB: Query torneos abiertos
    DB-->>S: Lista torneos
    S-->>W: Torneos
    W-->>C: Lista torneos
    
    C->>W: Seleccionar torneo
    W->>S: Detalles torneo
    S-->>W: Info torneo
    
    C->>W: Seleccionar categoría
    C->>W: Seleccionar roster
    W->>S: Validar roster
    S->>DB: Verificar requisitos
    S->>DB: Verificar duplicados
    DB-->>S: Validación OK
    
    C->>W: Método de pago
    W->>P: Procesar pago
    P-->>W: Pago OK
    
    W->>S: Confirmar inscripción
    S->>DB: Crear inscripción
    S->>DB: Registrar roster
    S->>DB: Actualizar cupo
    DB-->>S: OK
    
    S->>E: Enviar comprobante
    E-->>C: Email confirmación
    S-->>W: Inscripción exitosa
    W-->>C: Comprobante
```

---

## CU-32: Asignar Árbitro a Partido

| Campo | Descripción |
|-------|-------------|
| **ID** | CU-32 |
| **Nombre** | Asignar Árbitro a Partido |
| **Actor Principal** | Sistema / Admin |
| **Precondiciones** | Partido programado, árbitros disponibles |
| **Postcondiciones** | Árbitro asignado y notificado |

### Flujo Principal (Automático)

1. El sistema identifica partido sin árbitro
2. El sistema determina rango mínimo requerido
3. El sistema busca árbitros disponibles con rango suficiente
4. El sistema ordena por: calificación, carga de trabajo, distancia
5. El sistema selecciona mejor candidato
6. El sistema asigna árbitro al partido
7. El sistema notifica al árbitro
8. El árbitro confirma o rechaza
9. Si rechaza, volver al paso 5

### Flujo Alternativo (Manual)

1. El admin accede a gestión de partidos
2. El admin selecciona partido
3. El sistema muestra árbitros disponibles
4. El admin selecciona árbitro
5. El sistema valida rango
6. El sistema asigna árbitro
7. El sistema notifica al árbitro

### Diagrama de Secuencia

```mermaid
sequenceDiagram
    participant SYS as Sistema
    participant DB as Base Datos
    participant N as Notificaciones
    actor A as Árbitro

    SYS->>DB: Obtener partidos sin árbitro
    DB-->>SYS: Lista partidos
    
    loop Por cada partido
        SYS->>SYS: Determinar rango mínimo
        SYS->>DB: Buscar árbitros disponibles
        DB-->>SYS: Lista árbitros
        SYS->>SYS: Ordenar por criterios
        SYS->>SYS: Seleccionar mejor
        SYS->>DB: Asignar árbitro
        SYS->>N: Notificar árbitro
        N-->>A: Notificación
        A->>SYS: Confirmar/Rechazar
        alt Confirmado
            SYS->>DB: Actualizar estado
        else Rechazado
            SYS->>SYS: Buscar siguiente
        end
    end
```

---

## CU-41: Registrar Resultado de Partido

| Campo | Descripción |
|-------|-------------|
| **ID** | CU-41 |
| **Nombre** | Registrar Resultado de Partido |
| **Actor Principal** | Árbitro asignado |
| **Precondiciones** | Partido finalizado, árbitro asignado |
| **Postcondiciones** | Resultado registrado, tabla actualizada |

### Flujo Principal

1. El árbitro accede a sus partidos asignados
2. El sistema muestra partidos del día
3. El árbitro selecciona partido a registrar
4. El sistema muestra formulario de resultado
5. El árbitro ingresa marcador final
6. El árbitro ingresa estadísticas
7. El árbitro selecciona MVP
8. El árbitro agrega notas (opcional)
9. El árbitro confirma resultado
10. El sistema valida datos
11. El sistema actualiza partido a "Finalizado"
12. El sistema actualiza tabla de posiciones
13. El sistema notifica a equipos

### Diagrama de Secuencia

```mermaid
sequenceDiagram
    actor A as Árbitro
    participant W as Web
    participant S as Sistema
    participant DB as Base Datos
    participant N as Notificaciones

    A->>W: Ver mis partidos
    W->>S: Obtener partidos asignados
    S->>DB: Query partidos árbitro
    DB-->>S: Lista partidos
    S-->>W: Partidos
    
    A->>W: Seleccionar partido
    W->>S: Formulario resultado
    S-->>W: Formulario
    
    A->>W: Ingresar resultado
    A->>W: Estadísticas + MVP
    A->>W: Confirmar
    
    W->>S: Guardar resultado
    S->>DB: Actualizar partido
    S->>S: Calcular puntos tabla
    S->>DB: Actualizar tabla posiciones
    DB-->>S: OK
    
    S->>N: Notificar equipos
    N-->>S: Enviado
    
    S-->>W: Resultado guardado
    W-->>A: Confirmación
```

---

## Matriz de Trazabilidad

| Caso de Uso | Requerimiento | Reglas de Negocio |
|-------------|---------------|-------------------|
| CU-01 | RF-001 | RN-001-01, RN-001-02, RN-001-03 |
| CU-02 | RF-001 | RN-001-03, RN-001-04 |
| CU-10 | RF-002 | RN-002-01, RN-002-02, RN-002-03 |
| CU-11 | RF-002 | RN-002-04, RN-002-05 |
| CU-24 | RF-003 | RN-003-01 a RN-003-12 |
| CU-30 | RF-004 | RN-004-01, RN-004-02 |
| CU-32 | RF-004 | RN-004-06 a RN-004-10 |
| CU-41 | RF-006 | RN-006-04, RN-006-05, RN-006-06 |

---

## Resumen de Actores y Permisos

```mermaid
flowchart TD
    subgraph Permisos["Matriz de Permisos"]
        direction TB
        
        subgraph Jugador["👤 Jugador"]
            JP1[Registrarse]
            JP2[Editar perfil propio]
            JP3[Ver torneos]
            JP4[Ver calendario]
            JP5[Aceptar invitaciones]
        end
        
        subgraph Capitan["⭐ Capitán"]
            CP1[Todo lo de Jugador]
            CP2[Crear equipo]
            CP3[Gestionar roster]
            CP4[Inscribir equipo]
            CP5[Transferir capitanía]
        end
        
        subgraph Arbitro["🏁 Árbitro"]
            AP1[Ver partidos asignados]
            AP2[Registrar resultados]
            AP3[Gestionar disponibilidad]
            AP4[Ver estadísticas propias]
        end
        
        subgraph Admin["👑 Administrador"]
            AD1[Gestionar torneos]
            AD2[Gestionar campos]
            AD3[Validar árbitros]
            AD4[Asignar árbitros]
            AD5[Generar calendarios]
            AD6[Reprogramar partidos]
            AD7[Ver reportes]
        end
    end
```
