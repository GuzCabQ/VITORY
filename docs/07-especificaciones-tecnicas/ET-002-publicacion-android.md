# ET-002: Publicación de Aplicación Android (APK/AAB)

---

## Índice del Documento

- [1. 📋 Información General](#1--información-general)
- [2. 📝 Requisitos Previos](#2--requisitos-previos)
- [3. 🔐 Cuenta de Desarrollador Google Play](#3--cuenta-de-desarrollador-google-play)
- [4. 📦 Preparación del APK/AAB](#4--preparación-del-apkaab)
- [5. 🔑 Firma de la Aplicación](#5--firma-de-la-aplicación)
- [6. 📤 Proceso de Publicación](#6--proceso-de-publicación)
- [7. 📋 Checklist de Play Store](#7--checklist-de-play-store)
- [8. 🔄 Actualizaciones y Versiones](#8--actualizaciones-y-versiones)
- [9. ⚠️ Políticas y Cumplimiento](#9--políticas-y-cumplimiento)
- [10. 🛠️ Troubleshooting](#10--troubleshooting)
- [11. 📊 Cronograma de Publicación](#11--cronograma-de-publicación)

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **Documento** | ET-002 |
| **Nombre** | Guía de Publicación Android |
| **Versión** | v1.0.0 |
| **Fecha** | 26/02/2026 |
| **Plataforma** | Google Play Store |

### 1.1 Opciones de Distribución

| Método | Descripción | Uso Recomendado |
|--------|-------------|-----------------|
| **Google Play Store** | Tienda oficial de Google | Distribución pública |
| **APK Directo** | Instalación manual | Testing interno |
| **Firebase App Distribution** | Testing beta | QA y beta testers |
| **Amazon Appstore** | Tienda alternativa | Mercado adicional |

---

## 2. 📝 Requisitos Previos

### 2.1 Requisitos Técnicos

| Requisito | Especificación | Estado |
|-----------|----------------|--------|
| Android Studio | Versión 2023.x o superior | ☐ |
| JDK | Java 17+ | ☐ |
| SDK Android | API 26-34 | ☐ |
| Gradle | 8.x | ☐ |
| Node.js | 20 LTS (para React Native) | ☐ |

### 2.2 Requisitos de la App

| Requisito | Especificación |
|-----------|----------------|
| `minSdkVersion` | 26 (Android 8.0) |
| `targetSdkVersion` | 34 (Android 14) |
| `compileSdkVersion` | 34 |
| Arquitecturas | arm64-v8a, armeabi-v7a, x86_64 |
| Formato | AAB (App Bundle) recomendado |

### 2.3 Checklist Pre-Desarrollo

```
☐ Definir nombre de la app (verificar disponibilidad)
☐ Diseñar ícono (512x512 px)
☐ Crear cuenta de desarrollador Google
☐ Definir política de privacidad
☐ Configurar Firebase (analytics, crash reporting)
☐ Preparar screenshots y assets de marketing
```

---

## 3. 🔐 Cuenta de Desarrollador Google Play

### 3.1 Registro de Cuenta

| Paso | Acción | Detalles |
|------|--------|----------|
| 1 | Acceder a Play Console | https://play.google.com/console |
| 2 | Crear cuenta | Usar cuenta Google empresarial |
| 3 | Aceptar términos | Acuerdo de distribución |
| 4 | Pagar tarifa | **$440 MXN** (~$25 USD, pago único) |
| 5 | Verificar identidad | Documento de identidad |
| 6 | Esperar aprobación | 24-48 horas |

### 3.2 Tipos de Cuenta

| Tipo | Descripción | Requisitos |
|------|-------------|------------|
| **Personal** | Desarrollador individual | ID personal |
| **Organización** | Empresa/Organización | DUNS, documentos legales |

### 3.3 Información Requerida para Cuenta Organización

```yaml
Información Empresa:
  nombre_legal: "GestDeport S.A. de C.V."
  direccion: "Calle Principal #123, CDMX"
  pais: "México"
  telefono: "+52 55 1234 5678"
  email_contacto: "dev@gestdeport.com"
  sitio_web: "https://gestdeport.com"

Documentación:
  - RFC o documento fiscal
  - Comprobante de domicilio
  - Identificación del representante legal
  - Número DUNS (opcional pero recomendado)
```

### 3.4 Verificación de Desarrollador (2023+ Requerido)

Google ahora requiere verificación adicional:

```
┌─────────────────────────────────────────────────────────────────────────┐
│  ⚠️ VERIFICACIÓN DE IDENTIDAD REQUERIDA (desde 2023)                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Para cuentas PERSONALES:                                               │
│  ├── Identificación oficial (INE, pasaporte)                           │
│  ├── Verificación de número telefónico                                 │
│  └── Dirección de contacto                                             │
│                                                                          │
│  Para cuentas ORGANIZACIÓN:                                             │
│  ├── Todo lo anterior, más:                                            │
│  ├── Número DUNS (Dun & Bradstreet)                                    │
│  ├── Documento de constitución de empresa                              │
│  └── Comprobante de dirección comercial                                │
│                                                                          │
│  Tiempo de verificación: 3-7 días hábiles                              │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. 📦 Preparación del APK/AAB

### 4.1 Configuración de build.gradle (App Level)

```groovy
// android/app/build.gradle

android {
    namespace "com.gestdeport.app"
    compileSdk 34

    defaultConfig {
        applicationId "com.gestdeport.app"
        minSdk 26
        targetSdk 34
        versionCode 1
        versionName "1.0.0"
        
        // Arquitecturas soportadas
        ndk {
            abiFilters "armeabi-v7a", "arm64-v8a", "x86_64"
        }
    }

    buildTypes {
        release {
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 
                          'proguard-rules.pro'
            
            // Firma (ver sección 5)
            signingConfig signingConfigs.release
        }
    }

    bundle {
        language {
            enableSplit = true
        }
        density {
            enableSplit = true
        }
        abi {
            enableSplit = true
        }
    }
}
```

### 4.2 Configuración de AndroidManifest.xml

```xml
<!-- android/app/src/main/AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.gestdeport.app">

    <!-- Permisos necesarios -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" 
                     android:maxSdkVersion="32" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" 
                     android:maxSdkVersion="28" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission android:name="android.permission.VIBRATE" />
    
    <!-- Para ubicación de campos -->
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

    <application
        android:name=".MainApplication"
        android:label="@string/app_name"
        android:icon="@mipmap/ic_launcher"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:allowBackup="false"
        android:theme="@style/AppTheme"
        android:usesCleartextTraffic="false"
        android:networkSecurityConfig="@xml/network_security_config">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:launchMode="singleTask"
            android:windowSoftInputMode="adjustResize">
            
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

            <!-- Deep linking -->
            <intent-filter android:autoVerify="true">
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
                <data android:scheme="https" 
                      android:host="gestdeport.com" 
                      android:pathPrefix="/app" />
            </intent-filter>
        </activity>

        <!-- Firebase Messaging -->
        <service
            android:name=".services.MyFirebaseMessagingService"
            android:exported="false">
            <intent-filter>
                <action android:name="com.google.firebase.MESSAGING_EVENT" />
            </intent-filter>
        </service>

        <!-- Metadata -->
        <meta-data
            android:name="com.google.firebase.messaging.default_notification_icon"
            android:resource="@drawable/ic_notification" />
        <meta-data
            android:name="com.google.firebase.messaging.default_notification_color"
            android:resource="@color/primary" />

    </application>
</manifest>
```

### 4.3 Generar App Bundle (AAB)

```bash
# Desde el directorio del proyecto

# 1. Limpiar build anterior
cd android
./gradlew clean

# 2. Generar AAB para release
./gradlew bundleRelease

# El AAB se genera en:
# android/app/build/outputs/bundle/release/app-release.aab
```

### 4.4 Generar APK (para testing)

```bash
# APK para testing directo
./gradlew assembleRelease

# El APK se genera en:
# android/app/build/outputs/apk/release/app-release.apk
```

---

## 5. 🔑 Firma de la Aplicación

### 5.1 Generar Keystore

```bash
# Generar keystore para firma
keytool -genkeypair \
  -v \
  -storetype PKCS12 \
  -keystore gestdeport-release-key.keystore \
  -alias gestdeport-key \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000

# Te pedirá:
# - Contraseña del keystore
# - Nombre y apellido
# - Unidad organizativa
# - Organización
# - Ciudad
# - Estado/Provincia
# - Código de país (MX)
```

### 5.2 Configurar Firma en Gradle

```groovy
// android/app/build.gradle

android {
    signingConfigs {
        release {
            storeFile file('../keystores/gestdeport-release-key.keystore')
            storePassword System.getenv("KEYSTORE_PASSWORD") ?: ""
            keyAlias "gestdeport-key"
            keyPassword System.getenv("KEY_PASSWORD") ?: ""
        }
    }

    buildTypes {
        release {
            signingConfig signingConfigs.release
            // ... resto de configuración
        }
    }
}
```

### 5.3 Variables de Entorno para CI/CD

```bash
# .env.local (NO subir a git)
KEYSTORE_PASSWORD=tu_contraseña_segura
KEY_PASSWORD=tu_contraseña_key

# En CI/CD (GitHub Actions, etc.)
# Configurar como secrets
```

### 5.4 Google Play App Signing (Recomendado)

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🔐 PLAY APP SIGNING                                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Google Play App Signing es RECOMENDADO porque:                        │
│                                                                          │
│  ✓ Google gestiona la clave de firma de forma segura                   │
│  ✓ Si pierdes tu keystore, Google puede regenerar                      │
│  ✓ Permite actualizar la clave de firma sin relanzar                   │
│  ✓ Optimiza el tamaño del AAB para cada dispositivo                    │
│                                                                          │
│  Proceso:                                                               │
│  1. Generas una "upload key" para subir a Play Console                 │
│  2. Google firma la app con su "app signing key"                       │
│  3. Los usuarios reciben la app firmada por Google                     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. 📤 Proceso de Publicación

### 6.1 Crear la Aplicación en Play Console

```mermaid
flowchart TD
    A[Acceder a Play Console] --> B[Crear aplicación]
    B --> C[Nombre: GestDeport]
    C --> D[Idioma: Español]
    D --> E[Tipo: App]
    E --> F[Gratis/Pago: Gratis]
    F --> G[Declaraciones iniciales]
    G --> H[Crear]
```

### 6.2 Configurar Ficha de Play Store

#### 6.2.1 Información Básica

| Campo | Valor | Requisitos |
|-------|-------|------------|
| **Nombre de la app** | GestDeport | Máx 30 caracteres |
| **Descripción breve** | Gestión de torneos de Tocho Bandera | Máx 80 caracteres |
| **Descripción completa** | (Ver abajo) | Máx 4000 caracteres |
| **Categoría** | Deportes | - |
| **Etiquetas** | flag football, torneos, deportes | Máx 5 |

#### 6.2.2 Descripción Completa (Ejemplo)

```
🏈 GestDeport - Tu app para torneos de Tocho Bandera

GestDeport es la plataforma definitiva para organizar y participar en 
torneos de Tocho Bandera (Flag Football). Ya seas jugador, capitán de 
equipo o árbitro, nuestra app te mantiene conectado con la acción.

⭐ CARACTERÍSTICAS PRINCIPALES

Para JUGADORES:
• Crea tu perfil y únete a equipos
• Consulta el calendario de partidos
• Ve tus estadísticas personales
• Recibe notificaciones de tus partidos

Para CAPITANES:
• Crea y administra tu equipo
• Invita jugadores al roster
• Inscribe tu equipo a torneos
• Gestiona la alineación por partido

Para ÁRBITROS:
• Registra resultados de partidos
• Consulta tus asignaciones
• Progresa en el sistema de rangos
• Recibe pagos por partido

📊 ESTADÍSTICAS EN TIEMPO REAL
• Tabla de posiciones actualizada
• Estadísticas individuales
• Histórico de partidos

🔔 NOTIFICACIONES
• Recordatorios de partidos
• Invitaciones a equipos
• Resultados oficiales

Descarga GestDeport y lleva tu experiencia de Tocho Bandera al 
siguiente nivel.

📧 Soporte: soporte@gestdeport.com
🌐 Web: https://gestdeport.com
```

### 6.3 Assets Gráficos Requeridos

| Asset | Dimensiones | Formato | Cantidad |
|-------|-------------|---------|----------|
| **Ícono de alta resolución** | 512 x 512 px | PNG (32-bit) | 1 |
| **Gráfico de funciones** | 1024 x 500 px | PNG/JPG | 1 |
| **Screenshots teléfono** | 1080 x 1920 px | PNG/JPG | Mín 2, Máx 8 |
| **Screenshots tablet 7"** | 1200 x 1920 px | PNG/JPG | Opcional |
| **Screenshots tablet 10"** | 1920 x 1200 px | PNG/JPG | Opcional |
| **Video promocional** | YouTube URL | - | Opcional |

### 6.4 Subir el AAB

```mermaid
flowchart TD
    A[Play Console] --> B[Versión > Producción]
    B --> C[Crear nueva versión]
    C --> D[Subir app-release.aab]
    D --> E{¿Usar Play App Signing?}
    E -->|Sí| F[Aceptar términos]
    E -->|No| G[Subir tu keystore]
    F --> H[AAB procesándose...]
    G --> H
    H --> I[Agregar notas de versión]
    I --> J[Guardar]
    J --> K[Revisar y publicar]
```

### 6.5 Notas de Versión (Release Notes)

```markdown
# Versión 1.0.0 - Lanzamiento inicial 🎉

¡Bienvenido a GestDeport!

## Nuevas funcionalidades:
• Registro y verificación de cuenta
• Creación y gestión de equipos
• Inscripción a torneos
• Calendario de partidos
• Notificaciones push
• Estadísticas básicas

## Próximamente:
• Modo offline
• Chat de equipo
• Más estadísticas

¿Problemas? Escríbenos: soporte@gestdeport.com
```

---

## 7. 📋 Checklist de Play Store

### 7.1 Contenido de la Aplicación

```
CONFIGURACIÓN DE LA APP
☐ Categoría de la app seleccionada
☐ Email de contacto configurado
☐ Política de privacidad URL
☐ Instrucciones de acceso (si requiere cuenta)

CLASIFICACIÓN DEL CONTENIDO
☐ Cuestionario de clasificación completado
☐ Clasificación ESRB/PEGI asignada (esperada: Everyone)

PÚBLICO OBJETIVO
☐ Rango de edad definido (13+, 16+, 18+)
☐ Confirmación de que NO es para niños (<13)

SEGURIDAD DE LOS DATOS
☐ Declaración de datos recopilados
☐ Declaración de datos compartidos
☐ Prácticas de seguridad descritas
```

### 7.2 Declaración de Seguridad de Datos

```yaml
Datos Recopilados:
  personales:
    - Nombre
    - Email
    - Número telefónico (opcional)
    - Fecha de nacimiento
    - Fotos de perfil

  ubicacion:
    - Ubicación aproximada (para campos cercanos)

  actividad:
    - Historial de partidos
    - Estadísticas de juego

Propósito:
  - Funcionalidad de la app
  - Personalización
  - Comunicaciones (notificaciones)
  - Análisis (anónimo)

Seguridad:
  - Datos encriptados en tránsito (HTTPS)
  - Datos encriptados en reposo
  - Usuarios pueden solicitar eliminación
```

### 7.3 Política de Privacidad (Requerida)

Debes crear y hospedar una política de privacidad. Ejemplo de estructura:

```
URL: https://gestdeport.com/privacidad

CONTENIDO MÍNIMO:
1. Qué datos recopilamos
2. Cómo usamos los datos
3. Con quién compartimos los datos
4. Cómo protegemos los datos
5. Derechos del usuario
6. Contacto para consultas
7. Cambios a la política
```

---

## 8. 🔄 Actualizaciones y Versiones

### 8.1 Versionado Semántico

```
FORMATO: MAJOR.MINOR.PATCH (versionName)
         + versionCode (entero incremental)

Ejemplo:
  versionName: "1.2.3"
  versionCode: 10203

REGLAS:
  MAJOR: Cambios incompatibles (rediseño completo)
  MINOR: Nueva funcionalidad compatible
  PATCH: Corrección de bugs

VERSIONCODE SUGERIDO:
  versionCode = MAJOR * 10000 + MINOR * 100 + PATCH
  
  1.0.0 → 10000
  1.0.1 → 10001
  1.1.0 → 10100
  2.0.0 → 20000
```

### 8.2 Tracks de Publicación

| Track | Descripción | Usuarios |
|-------|-------------|----------|
| **Internal testing** | Testing interno | Hasta 100 testers |
| **Closed testing** | Beta cerrada | Testers por email/grupos |
| **Open testing** | Beta abierta | Cualquiera puede unirse |
| **Production** | Producción | Todos los usuarios |

### 8.3 Rollout Gradual

```mermaid
flowchart LR
    A[Nueva versión] --> B[5% usuarios]
    B --> C{¿Errores?}
    C -->|Sí| D[Pausar/Revertir]
    C -->|No| E[20% usuarios]
    E --> F{¿Errores?}
    F -->|Sí| D
    F -->|No| G[50% usuarios]
    G --> H[100% usuarios]
```

---

## 9. ⚠️ Políticas y Cumplimiento

### 9.1 Políticas Clave de Google Play

| Política | Requisito | Impacto en GestDeport |
|----------|-----------|----------------------|
| **Privacidad** | Declaración de datos | Configurar en Play Console |
| **Familias** | No para <13 años | Declarar 13+ |
| **Pagos** | Usar Google Play Billing para in-app | Usar Stripe para pagos de inscripción (permitido) |
| **Permisos** | Solo los necesarios | Justificar cada permiso |
| **Contenido** | Sin contenido prohibido | N/A |

### 9.2 Permisos que Requieren Justificación

| Permiso | Justificación |
|---------|---------------|
| `CAMERA` | Foto de perfil, logo de equipo |
| `LOCATION` | Mostrar campos cercanos |
| `POST_NOTIFICATIONS` | Alertas de partidos |

### 9.3 Declaración de Uso de Permisos (Play Console)

```
CÁMARA:
"La app requiere acceso a la cámara para que los usuarios puedan 
tomar fotos de perfil y subir logos de equipo directamente."

UBICACIÓN:
"La app usa ubicación aproximada para mostrar campos de juego 
cercanos al usuario y facilitar la navegación a los partidos."

NOTIFICACIONES:
"Las notificaciones se usan para alertar a jugadores sobre 
partidos programados, cambios de horario y resultados."
```

---

## 10. 🛠️ Troubleshooting

### 10.1 Errores Comunes

| Error | Causa | Solución |
|-------|-------|----------|
| "App not signed" | Falta firma release | Configurar signingConfig |
| "Version code already used" | versionCode repetido | Incrementar versionCode |
| "Target API too low" | targetSdk < 33 | Actualizar a targetSdk 34 |
| "64-bit requirement" | Falta arm64-v8a | Agregar en abiFilters |
| "Deceptive behavior" | Permisos sin uso | Remover permisos innecesarios |

### 10.2 Verificar AAB

```bash
# Usar bundletool para verificar el AAB
bundletool validate --bundle=app-release.aab

# Ver contenido del AAB
bundletool build-apks --bundle=app-release.aab --output=app.apks

# Instalar en dispositivo conectado
bundletool install-apks --apks=app.apks
```

---

## 11. 📊 Cronograma de Publicación

### 11.1 Timeline Típico

```mermaid
gantt
    title Proceso de Publicación Android
    dateFormat  YYYY-MM-DD
    section Preparación
    Crear cuenta Google Play     :a1, 2026-03-01, 3d
    Verificación de identidad    :a2, after a1, 7d
    Preparar assets gráficos     :a3, 2026-03-01, 5d
    
    section Desarrollo
    Build release                :b1, 2026-03-08, 2d
    Testing interno              :b2, after b1, 5d
    Corrección de bugs           :b3, after b2, 3d
    
    section Publicación
    Subir a Play Console         :c1, 2026-03-18, 1d
    Revisión de Google           :c2, after c1, 3d
    Publicación (si aprobado)    :c3, after c2, 1d
```

### 11.2 Tiempos de Revisión

| Tipo | Tiempo Estimado |
|------|-----------------|
| Primera publicación | 3-7 días |
| Actualización menor | 1-3 días |
| Actualización con nuevos permisos | 3-5 días |
| Apelación de rechazo | 7-14 días |

---

## Resumen de Pasos

```
┌─────────────────────────────────────────────────────────────────────────┐
│  📱 PASOS PARA PUBLICAR EN GOOGLE PLAY                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  1. CUENTA DE DESARROLLADOR                                             │
│     ☐ Crear cuenta en play.google.com/console                          │
│     ☐ Pagar $440 MXN (~$25 USD, único)                                 │
│     ☐ Completar verificación de identidad                              │
│                                                                          │
│  2. PREPARAR LA APP                                                     │
│     ☐ Configurar build.gradle (versionCode, versionName)               │
│     ☐ Generar keystore para firma                                      │
│     ☐ Crear AAB de release                                             │
│     ☐ Probar en dispositivos reales                                    │
│                                                                          │
│  3. CONFIGURAR EN PLAY CONSOLE                                          │
│     ☐ Crear nueva aplicación                                           │
│     ☐ Completar ficha de Play Store                                    │
│     ☐ Subir screenshots e ícono                                        │
│     ☐ Configurar clasificación de contenido                            │
│     ☐ Declarar seguridad de datos                                      │
│     ☐ Agregar política de privacidad                                   │
│                                                                          │
│  4. PUBLICAR                                                            │
│     ☐ Subir AAB                                                        │
│     ☐ Agregar notas de versión                                         │
│     ☐ Enviar a revisión                                                │
│     ☐ Esperar aprobación (3-7 días)                                    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referencias

- [Google Play Console](https://play.google.com/console)
- [Políticas de Google Play](https://play.google.com/about/developer-content-policy/)
- [Guía de publicación oficial](https://developer.android.com/studio/publish)
- [Play App Signing](https://support.google.com/googleplay/android-developer/answer/9842756)

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | ET-002-publicacion-android.md |
| **Versión** | v1.0.0 |
| **Última revisión** | 26/02/2026 |
