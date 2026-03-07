# RF-007: Información Médica y Contacto de Emergencia

---

## Índice del Documento

- [1. 📋 Información General](#1--información-general)
- [2. 📖 Introducción](#2--introducción)
- [3. 🎯 Objetivo](#3--objetivo)
- [4. 📊 Diagrama de Datos](#4--diagrama-de-datos)
- [5. 📝 Especificación de Datos](#5--especificación-de-datos)
- [6. ✅ Validaciones](#6--validaciones)
- [7. 🔐 Seguridad y Privacidad](#7--seguridad-y-privacidad)
- [8. 📱 Mockups](#8--mockups)
- [9. ✨ Criterios de Aceptación](#9--criterios-de-aceptación)
- [10. 💾 Especificación Técnica](#10--especificación-técnica)
- [11. 🔗 Trazabilidad](#11--trazabilidad)

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **ID** | RF-007 |
| **Nombre** | Información Médica y Contacto de Emergencia |
| **Versión** | v1.0.0 |
| **Fecha** | 26/02/2026 |
| **Prioridad** | Alta |
| **Estado** | Definido |

---

## 2. 📖 Introducción

### 2.1 Descripción General

Este requerimiento define la captura, almacenamiento y gestión de información médica y contactos de emergencia para todos los jugadores registrados en la plataforma.

### 2.2 Contexto de Negocio

La práctica deportiva conlleva riesgos inherentes de lesiones. Contar con información médica actualizada y contactos de emergencia permite:

- Respuesta rápida ante emergencias
- Atención médica informada
- Comunicación efectiva con familiares
- Cumplimiento de normativas de seguridad

### 2.3 Problema que Resuelve

| Problema | Solución |
|----------|----------|
| Desconocer alergias en emergencia | Registro de alergias visible |
| No poder contactar familiares | Contacto de emergencia obligatorio |
| Desconocer condiciones previas | Historial médico básico |
| Tipo de sangre desconocido | Registro obligatorio |

---

## 3. 🎯 Objetivo

### 3.1 Objetivo General

Capturar y mantener actualizada la información médica y de emergencia de cada jugador para garantizar una respuesta efectiva ante situaciones de emergencia.

### 3.2 Objetivos Específicos

1. ✅ Registrar información médica básica de cada jugador
2. ✅ Almacenar al menos un contacto de emergencia
3. ✅ Permitir actualización de datos en cualquier momento
4. ✅ Hacer accesible la información a organizadores y árbitros en emergencias
5. ✅ Proteger la privacidad de datos sensibles

---

## 4. 📊 Diagrama de Datos

### 4.1 Modelo de Datos

```mermaid
erDiagram
    JUGADOR ||--|| INFO_MEDICA : tiene
    JUGADOR ||--|{ CONTACTO_EMERGENCIA : tiene
    JUGADOR ||--o{ ALERGIA : registra
    JUGADOR ||--o{ CONDICION_MEDICA : declara

    JUGADOR {
        uuid id PK
        string nombre
        date fecha_nacimiento
    }

    INFO_MEDICA {
        uuid id PK
        uuid jugador_id FK
        enum tipo_sangre
        string medicamentos_actuales
        string lesiones_previas
        string notas_medicas
        boolean tiene_seguro
        string poliza_seguro
        datetime ultima_actualizacion
    }

    CONTACTO_EMERGENCIA {
        uuid id PK
        uuid jugador_id FK
        string nombre_completo
        enum parentesco
        string telefono_principal
        string telefono_alternativo
        boolean vive_con_jugador
        boolean es_principal
        int orden
    }

    ALERGIA {
        uuid id PK
        uuid jugador_id FK
        enum tipo
        string descripcion
        enum severidad
    }

    CONDICION_MEDICA {
        uuid id PK
        uuid jugador_id FK
        enum tipo
        string descripcion
        boolean controlada
        string tratamiento
    }
```

---

## 5. 📝 Especificación de Datos

### 5.1 Información Médica Básica

| Campo | Tipo | Obligatorio | Descripción |
|-------|------|-------------|-------------|
| `tipo_sangre` | Enum | ✅ Sí | Tipo sanguíneo del jugador |
| `medicamentos_actuales` | Text | ❌ No | Medicamentos que toma actualmente |
| `lesiones_previas` | Text | ❌ No | Lesiones relevantes previas |
| `notas_medicas` | Text | ❌ No | Notas adicionales |
| `tiene_seguro` | Boolean | ❌ No | ¿Tiene seguro médico? |
| `poliza_seguro` | String | ❌ No | Número de póliza |

### 5.2 Tipos de Sangre (Enum)

```typescript
enum TipoSangre {
  A_POSITIVO = 'A+',
  A_NEGATIVO = 'A-',
  B_POSITIVO = 'B+',
  B_NEGATIVO = 'B-',
  AB_POSITIVO = 'AB+',
  AB_NEGATIVO = 'AB-',
  O_POSITIVO = 'O+',
  O_NEGATIVO = 'O-',
  NO_SABE = 'NS'  // Debe actualizar antes de primer partido
}
```

### 5.3 Contacto de Emergencia

| Campo | Tipo | Obligatorio | Descripción |
|-------|------|-------------|-------------|
| `nombre_completo` | String(100) | ✅ Sí | Nombre del contacto |
| `parentesco` | Enum | ✅ Sí | Relación con el jugador |
| `telefono_principal` | String(15) | ✅ Sí | Teléfono principal |
| `telefono_alternativo` | String(15) | ❌ No | Teléfono secundario |
| `vive_con_jugador` | Boolean | ❌ No | ¿Vive en el mismo domicilio? |
| `es_principal` | Boolean | ✅ Sí | ¿Es el contacto principal? |

### 5.4 Tipos de Parentesco (Enum)

```typescript
enum Parentesco {
  PADRE = 'Padre',
  MADRE = 'Madre',
  ESPOSO_A = 'Esposo(a)',
  HIJO_A = 'Hijo(a)',
  HERMANO_A = 'Hermano(a)',
  TIO_A = 'Tío(a)',
  ABUELO_A = 'Abuelo(a)',
  PRIMO_A = 'Primo(a)',
  AMIGO = 'Amigo(a)',
  OTRO = 'Otro'
}
```

### 5.5 Alergias

| Campo | Tipo | Obligatorio | Descripción |
|-------|------|-------------|-------------|
| `tipo` | Enum | ✅ Sí | Categoría de alergia |
| `descripcion` | String(200) | ✅ Sí | Detalle de la alergia |
| `severidad` | Enum | ✅ Sí | Nivel de severidad |

### 5.6 Tipos de Alergia (Enum)

```typescript
enum TipoAlergia {
  MEDICAMENTO = 'Medicamento',
  ALIMENTO = 'Alimento',
  AMBIENTAL = 'Ambiental',
  INSECTOS = 'Picadura de insectos',
  LATEX = 'Látex',
  OTRO = 'Otro'
}

enum Severidad {
  LEVE = 'Leve',
  MODERADA = 'Moderada',
  SEVERA = 'Severa',
  ANAFILAXIA = 'Riesgo de anafilaxia'
}
```

### 5.7 Condiciones Médicas

| Campo | Tipo | Obligatorio | Descripción |
|-------|------|-------------|-------------|
| `tipo` | Enum | ✅ Sí | Tipo de condición |
| `descripcion` | String(200) | ❌ No | Detalles adicionales |
| `controlada` | Boolean | ✅ Sí | ¿Está bajo control? |
| `tratamiento` | String(200) | ❌ No | Tratamiento actual |

### 5.8 Tipos de Condición Médica (Enum)

```typescript
enum TipoCondicion {
  ASMA = 'Asma',
  DIABETES_1 = 'Diabetes tipo 1',
  DIABETES_2 = 'Diabetes tipo 2',
  HIPERTENSION = 'Hipertensión',
  CARDIACA = 'Condición cardíaca',
  EPILEPSIA = 'Epilepsia',
  ARTRITIS = 'Artritis',
  LESION_RODILLA = 'Lesión de rodilla previa',
  LESION_TOBILLO = 'Lesión de tobillo previa',
  LESION_HOMBRO = 'Lesión de hombro previa',
  OTRA = 'Otra'
}
```

---

## 6. ✅ Validaciones

### 6.1 Validaciones de Entrada

| Campo | Validación | Mensaje de Error |
|-------|------------|------------------|
| `tipo_sangre` | Requerido, enum válido | "Selecciona tu tipo de sangre" |
| `nombre_contacto` | Mín 3 caracteres | "Ingresa el nombre completo del contacto" |
| `telefono_principal` | 10 dígitos | "El teléfono debe tener 10 dígitos" |
| `parentesco` | Requerido, enum válido | "Selecciona el parentesco" |

### 6.2 Validaciones de Negocio

| Regla | Validación | Mensaje |
|-------|------------|---------|
| RN-MED-01 | Mínimo 1 contacto de emergencia | "Debes registrar al menos un contacto de emergencia" |
| RN-MED-02 | Tipo de sangre antes del primer partido | "Actualiza tu tipo de sangre antes de jugar" |
| RN-MED-03 | Si tiene alergia severa, descripción obligatoria | "Describe la alergia severa" |
| RN-MED-04 | Máximo 5 contactos de emergencia | "Máximo 5 contactos permitidos" |
| RN-MED-05 | Teléfono formato válido MX | "Ingresa un teléfono válido" |

---

## 7. 🔐 Seguridad y Privacidad

### 7.1 Clasificación de Datos

| Dato | Clasificación | Acceso |
|------|---------------|--------|
| Tipo de sangre | Sensible | Árbitros, Organizadores |
| Alergias | Muy sensible | Emergencias solamente |
| Condiciones médicas | Muy sensible | Emergencias solamente |
| Contacto emergencia | Confidencial | Emergencias, Organizadores |
| Número de póliza | Confidencial | Solo el usuario |

### 7.2 Control de Acceso

```yaml
Acceso a información médica:

Jugador:
  - Ver y editar toda su información
  - Descargar su información
  - Eliminar (con confirmación)

Capitán de equipo:
  - Ver nombre del contacto de emergencia
  - Ver teléfono de emergencia
  - NO ver condiciones médicas detalladas

Árbitro (durante partido):
  - Ver tipo de sangre
  - Ver alergias (solo en emergencia)
  - Ver contacto de emergencia

Organizador:
  - Ver contacto de emergencia
  - Ver alergias severas
  - Acceso de emergencia a todo

Administrador:
  - Acceso completo con auditoría
```

### 7.3 Auditoría de Acceso

```typescript
interface AccesoMedico {
  usuario_id: string;      // Quién accedió
  jugador_id: string;      // De quién es la información
  tipo_acceso: 'consulta' | 'emergencia' | 'administrativo';
  campos_accedidos: string[];
  motivo: string;          // Obligatorio si es emergencia
  fecha_hora: Date;
  ip_address: string;
}
```

---

## 8. 📱 Mockups

### 8.1 Pantalla de Registro Médico

```
┌─────────────────────────────────────────────────────────────┐
│  ←  Información Médica                              💾 Guardar │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  INFORMACIÓN BÁSICA                                          │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  Tipo de sangre *                                            │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  O+                                              ▼  │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ¿Tienes seguro médico?                                      │
│  ○ Sí   ● No                                                │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  ALERGIAS                                                    │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ☐ No tengo alergias conocidas                              │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ 🔴 Penicilina (Severa)                          ✕   │    │
│  │    Medicamento - Riesgo de anafilaxia               │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  [+ Agregar alergia]                                         │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  CONDICIONES MÉDICAS                                         │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ☐ No tengo condiciones médicas relevantes                  │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ 🟡 Asma (Controlada)                            ✕   │    │
│  │    Usa inhalador de rescate                         │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  [+ Agregar condición]                                       │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  NOTAS ADICIONALES                                           │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Información adicional que el personal médico       │    │
│  │ deba conocer en caso de emergencia...              │    │
│  │                                                     │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 Pantalla de Contactos de Emergencia

```
┌─────────────────────────────────────────────────────────────┐
│  ←  Contactos de Emergencia                         💾 Guardar │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ⚠️ Debes tener al menos un contacto de emergencia          │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  CONTACTO PRINCIPAL                                    ⭐    │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  👤 María García López                              │    │
│  │     Madre                                           │    │
│  │     📱 55 1234 5678                                │    │
│  │     📱 55 8765 4321 (alternativo)                  │    │
│  │     🏠 Vive con el jugador                         │    │
│  │                                         [Editar] [✕]│    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  CONTACTO SECUNDARIO                                         │
│  ─────────────────────────────────────────────────          │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  👤 Juan Pérez García                               │    │
│  │     Hermano                                         │    │
│  │     📱 55 2222 3333                                │    │
│  │                                         [Editar] [✕]│    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  [+ Agregar contacto]                                        │
│                                                              │
│  ─────────────────────────────────────────────────          │
│  ℹ️ Estos contactos serán notificados en caso de            │
│     emergencia durante un partido o evento.                  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 8.3 Modal Agregar Contacto

```
┌─────────────────────────────────────────────────────────────┐
│                  Agregar Contacto de Emergencia              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Nombre completo *                                           │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                                                     │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Parentesco *                                                │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Seleccionar...                                 ▼  │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Teléfono principal *                                        │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ +52  │                                             │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Teléfono alternativo                                        │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ +52  │                                             │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  ☐ Vive conmigo                                             │
│  ☐ Establecer como contacto principal                       │
│                                                              │
│              [Cancelar]            [Guardar]                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 9. ✨ Criterios de Aceptación

### 9.1 Escenario: Registrar información médica

```gherkin
Feature: Registro de información médica

  Scenario: Usuario registra tipo de sangre
    Given el usuario está en la pantalla de información médica
    When selecciona "O+" como tipo de sangre
    And guarda los cambios
    Then el sistema almacena el tipo de sangre
    And muestra mensaje "Información actualizada"

  Scenario: Usuario registra alergia severa
    Given el usuario está agregando una alergia
    When selecciona severidad "Riesgo de anafilaxia"
    And no ingresa descripción detallada
    Then el sistema muestra error "Describe la alergia severa"
    And no permite guardar

  Scenario: Usuario intenta jugar sin tipo de sangre
    Given el usuario no ha registrado tipo de sangre
    When intenta confirmar asistencia a un partido
    Then el sistema muestra advertencia
    And solicita completar información médica
```

### 9.2 Escenario: Gestión de contactos de emergencia

```gherkin
Feature: Contactos de emergencia

  Scenario: Usuario agrega primer contacto
    Given el usuario no tiene contactos de emergencia
    When agrega un contacto con datos válidos
    Then el sistema lo marca como contacto principal
    And muestra confirmación de guardado

  Scenario: Usuario intenta eliminar único contacto
    Given el usuario tiene solo un contacto de emergencia
    When intenta eliminarlo
    Then el sistema muestra error "Debes tener al menos un contacto"
    And no permite la eliminación

  Scenario: Usuario agrega sexto contacto
    Given el usuario tiene 5 contactos de emergencia
    When intenta agregar otro
    Then el sistema muestra error "Máximo 5 contactos permitidos"
```

### 9.3 Escenario: Acceso en emergencia

```gherkin
Feature: Acceso de emergencia

  Scenario: Árbitro accede en emergencia
    Given hay una emergencia médica en el partido
    When el árbitro solicita acceso a información médica
    And proporciona motivo de emergencia
    Then el sistema muestra tipo de sangre, alergias y contacto
    And registra el acceso en auditoría

  Scenario: Organizador contacta familiar
    Given hay una emergencia con un jugador
    When el organizador busca contacto de emergencia
    Then el sistema muestra nombre y teléfono del contacto principal
    And no muestra información médica detallada
```

---

## 10. 💾 Especificación Técnica

### 10.1 Esquema de Base de Datos

```sql
-- Información médica del jugador
CREATE TABLE info_medica (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jugador_id UUID NOT NULL REFERENCES jugadores(id) ON DELETE CASCADE,
    tipo_sangre VARCHAR(5) NOT NULL,
    medicamentos_actuales TEXT,
    lesiones_previas TEXT,
    notas_medicas TEXT,
    tiene_seguro BOOLEAN DEFAULT FALSE,
    poliza_seguro VARCHAR(50),
    ultima_actualizacion TIMESTAMP DEFAULT NOW(),
    created_at TIMESTAMP DEFAULT NOW(),
    UNIQUE(jugador_id)
);

-- Contactos de emergencia
CREATE TABLE contactos_emergencia (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jugador_id UUID NOT NULL REFERENCES jugadores(id) ON DELETE CASCADE,
    nombre_completo VARCHAR(100) NOT NULL,
    parentesco VARCHAR(20) NOT NULL,
    telefono_principal VARCHAR(15) NOT NULL,
    telefono_alternativo VARCHAR(15),
    vive_con_jugador BOOLEAN DEFAULT FALSE,
    es_principal BOOLEAN DEFAULT FALSE,
    orden INT DEFAULT 1,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Alergias
CREATE TABLE alergias (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jugador_id UUID NOT NULL REFERENCES jugadores(id) ON DELETE CASCADE,
    tipo VARCHAR(30) NOT NULL,
    descripcion VARCHAR(200) NOT NULL,
    severidad VARCHAR(20) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Condiciones médicas
CREATE TABLE condiciones_medicas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jugador_id UUID NOT NULL REFERENCES jugadores(id) ON DELETE CASCADE,
    tipo VARCHAR(50) NOT NULL,
    descripcion VARCHAR(200),
    controlada BOOLEAN DEFAULT TRUE,
    tratamiento VARCHAR(200),
    created_at TIMESTAMP DEFAULT NOW()
);

-- Auditoría de acceso médico
CREATE TABLE auditoria_acceso_medico (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    usuario_id UUID NOT NULL REFERENCES usuarios(id),
    jugador_id UUID NOT NULL REFERENCES jugadores(id),
    tipo_acceso VARCHAR(20) NOT NULL,
    campos_accedidos TEXT[],
    motivo TEXT,
    ip_address INET,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Índices
CREATE INDEX idx_contactos_jugador ON contactos_emergencia(jugador_id);
CREATE INDEX idx_alergias_jugador ON alergias(jugador_id);
CREATE INDEX idx_condiciones_jugador ON condiciones_medicas(jugador_id);
CREATE INDEX idx_auditoria_jugador ON auditoria_acceso_medico(jugador_id);
CREATE INDEX idx_auditoria_fecha ON auditoria_acceso_medico(created_at);
```

### 10.2 API Endpoints

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/jugadores/{id}/medico` | Obtener info médica |
| PUT | `/api/v1/jugadores/{id}/medico` | Actualizar info médica |
| GET | `/api/v1/jugadores/{id}/contactos-emergencia` | Listar contactos |
| POST | `/api/v1/jugadores/{id}/contactos-emergencia` | Agregar contacto |
| PUT | `/api/v1/jugadores/{id}/contactos-emergencia/{cid}` | Actualizar contacto |
| DELETE | `/api/v1/jugadores/{id}/contactos-emergencia/{cid}` | Eliminar contacto |
| GET | `/api/v1/jugadores/{id}/alergias` | Listar alergias |
| POST | `/api/v1/jugadores/{id}/alergias` | Agregar alergia |
| DELETE | `/api/v1/jugadores/{id}/alergias/{aid}` | Eliminar alergia |
| POST | `/api/v1/emergencia/{jugador_id}` | Acceso de emergencia |

### 10.3 TypeScript Service

```typescript
// services/medico.service.ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';

@Injectable()
export class MedicoService {
  constructor(private prisma: PrismaService) {}

  async getInfoMedica(jugadorId: string) {
    return this.prisma.infoMedica.findUnique({
      where: { jugador_id: jugadorId },
      include: {
        jugador: {
          select: { id: true, nombre: true }
        }
      }
    });
  }

  async updateInfoMedica(jugadorId: string, data: UpdateInfoMedicaDto) {
    return this.prisma.infoMedica.upsert({
      where: { jugador_id: jugadorId },
      update: {
        ...data,
        ultima_actualizacion: new Date()
      },
      create: {
        jugador_id: jugadorId,
        ...data
      }
    });
  }

  async getContactosEmergencia(jugadorId: string) {
    return this.prisma.contactoEmergencia.findMany({
      where: { jugador_id: jugadorId },
      orderBy: [
        { es_principal: 'desc' },
        { orden: 'asc' }
      ]
    });
  }

  async addContactoEmergencia(jugadorId: string, data: CreateContactoDto) {
    const count = await this.prisma.contactoEmergencia.count({
      where: { jugador_id: jugadorId }
    });

    if (count >= 5) {
      throw new BadRequestException('Máximo 5 contactos permitidos');
    }

    // Si es el primero o se marca como principal
    if (count === 0 || data.es_principal) {
      await this.prisma.contactoEmergencia.updateMany({
        where: { jugador_id: jugadorId },
        data: { es_principal: false }
      });
      data.es_principal = true;
    }

    return this.prisma.contactoEmergencia.create({
      data: {
        jugador_id: jugadorId,
        ...data,
        orden: count + 1
      }
    });
  }

  async deleteContactoEmergencia(jugadorId: string, contactoId: string) {
    const count = await this.prisma.contactoEmergencia.count({
      where: { jugador_id: jugadorId }
    });

    if (count <= 1) {
      throw new BadRequestException('Debes tener al menos un contacto');
    }

    return this.prisma.contactoEmergencia.delete({
      where: { id: contactoId }
    });
  }

  // Acceso de emergencia con auditoría
  async accesoEmergencia(
    usuarioId: string,
    jugadorId: string,
    motivo: string,
    ip: string
  ) {
    // Registrar acceso
    await this.prisma.auditoriaAccesoMedico.create({
      data: {
        usuario_id: usuarioId,
        jugador_id: jugadorId,
        tipo_acceso: 'emergencia',
        campos_accedidos: ['tipo_sangre', 'alergias', 'contactos'],
        motivo,
        ip_address: ip
      }
    });

    // Retornar información de emergencia
    const [infoMedica, alergias, contactoPrincipal] = await Promise.all([
      this.prisma.infoMedica.findUnique({
        where: { jugador_id: jugadorId },
        select: { tipo_sangre: true }
      }),
      this.prisma.alergia.findMany({
        where: { jugador_id: jugadorId }
      }),
      this.prisma.contactoEmergencia.findFirst({
        where: { jugador_id: jugadorId, es_principal: true }
      })
    ]);

    return {
      tipo_sangre: infoMedica?.tipo_sangre,
      alergias,
      contacto_emergencia: contactoPrincipal
    };
  }
}
```

---

## 11. 🔗 Trazabilidad

### 11.1 Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| [RF-001](./RF-001-registro-jugadores.md) | Extensión de datos del jugador |
| [CU-001](../06-casos-uso/CU-001-registro-jugador.md) | Flujo de registro incluye médico |
| [Políticas](../09-politicas/politicas-uso.md) | Sección 10: Información Médica |
| [TC-001](../08-casos-prueba/TC-001-autenticacion.md) | Casos de prueba de validación |

### 11.2 Reglas de Negocio Relacionadas

| ID | Regla |
|----|-------|
| RN-MED-01 | Mínimo 1 contacto de emergencia |
| RN-MED-02 | Tipo de sangre obligatorio para jugar |
| RN-MED-03 | Alergias severas requieren descripción |
| RN-MED-04 | Máximo 5 contactos de emergencia |
| RN-MED-05 | Acceso médico requiere auditoría |

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | RF-007-informacion-medica.md |
| **Versión** | v1.0.0 |
| **Última revisión** | 26/02/2026 |
