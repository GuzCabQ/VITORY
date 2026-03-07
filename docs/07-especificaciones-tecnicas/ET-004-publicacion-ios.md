# ET-004: Publicación de Aplicación iOS (App Store)

---

## Índice del Documento

- [1. 📋 Información General](#1--información-general)
- [2. 📝 Requisitos Previos](#2--requisitos-previos)
- [3. 🍎 Cuenta de Desarrollador Apple](#3--cuenta-de-desarrollador-apple)
- [4. 📦 Preparación del Build](#4--preparación-del-build)
- [5. 🔑 Certificados y Provisioning](#5--certificados-y-provisioning)
- [6. 📤 Proceso de Publicación](#6--proceso-de-publicación)
- [7. 📋 Checklist de App Store](#7--checklist-de-app-store)
- [8. ⚠️ App Store Review Guidelines](#8--app-store-review-guidelines)
- [9. 🔄 TestFlight](#9--testflight)
- [10. 💰 Costos y Timeline](#10--costos-y-timeline)

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **Documento** | ET-004 |
| **Nombre** | Guía de Publicación iOS |
| **Versión** | v1.0.0 |
| **Fecha** | 26/02/2026 |
| **Plataforma** | Apple App Store |

### 1.1 Diferencias Clave con Android

| Aspecto | Android | iOS |
|---------|---------|-----|
| **Costo cuenta** | $25 (único) | $99/año |
| **Tiempo revisión** | 1-7 días | 1-3 días |
| **Herramienta** | Android Studio | Xcode |
| **Firma** | Keystore | Certificates + Profiles |
| **Testing** | Firebase Distribution | TestFlight |
| **Hardware requerido** | Cualquiera | Mac (obligatorio) |

---

## 2. 📝 Requisitos Previos

### 2.1 Hardware y Software

| Requisito | Especificación | Obligatorio |
|-----------|----------------|-------------|
| **Mac** | macOS 13+ (Ventura) | ✅ Sí |
| **Xcode** | 15.0+ | ✅ Sí |
| **Apple ID** | Cuenta personal o empresa | ✅ Sí |
| **iPhone/iPad** | Para testing físico | Recomendado |

```
┌─────────────────────────────────────────────────────────────────────────┐
│  ⚠️ IMPORTANTE: REQUIERE MAC                                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Para publicar en App Store NECESITAS acceso a una Mac:                │
│                                                                          │
│  Opciones:                                                              │
│  1. Mac físico (MacBook, iMac, Mac Mini)                               │
│  2. Mac en la nube (MacStadium, AWS EC2 Mac)                           │
│  3. GitHub Actions con macOS runner                                     │
│                                                                          │
│  NO es posible compilar apps iOS sin macOS/Xcode                       │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Requisitos de la App

| Requisito | Valor |
|-----------|-------|
| Deployment Target | iOS 15.0+ |
| Arquitecturas | arm64 |
| Swift Version | 5.9+ |
| Formato | .ipa (via App Store Connect) |

---

## 3. 🍎 Cuenta de Desarrollador Apple

### 3.1 Tipos de Cuenta

| Tipo | Costo (MXN/año) | Uso | Características |
|------|-----------------|-----|-----------------|
| **Individual** | ~$1,730 | Desarrollador solo | 100 dispositivos test |
| **Organization** | ~$1,730 | Empresa | 100 dispositivos, equipo |
| **Enterprise** | ~$5,230 | Distribución interna | Sin App Store |

### 3.2 Proceso de Registro

```mermaid
flowchart TD
    A[Crear Apple ID] --> B[developer.apple.com]
    B --> C[Enroll in Program]
    C --> D{¿Tipo de cuenta?}
    D -->|Individual| E[Verificar identidad]
    D -->|Organization| F[Proporcionar D-U-N-S]
    E --> G[Pagar $99 USD/año]
    F --> H[Verificación empresa 1-2 semanas]
    H --> G
    G --> I[Cuenta activa]
```

### 3.3 Documentación para Organization

```yaml
Información Empresa:
  nombre_legal: "GestDeport S.A. de C.V."
  numero_duns: "123456789"  # Obligatorio
  sitio_web: "https://gestdeport.com"
  
Representante Legal:
  nombre: "Juan Pérez"
  cargo: "Director General"
  email: "juan@gestdeport.com"
  telefono: "+52 55 1234 5678"

Documentación Requerida:
  - Número D-U-N-S (gratuito en dnb.com)
  - Dominio corporativo verificado
  - Autoridad legal para firmar
```

### 3.4 Obtener Número D-U-N-S (Gratis)

1. Ir a https://www.dnb.com/duns-number/get-a-duns.html
2. Completar formulario con datos de empresa
3. Esperar 5-7 días hábiles
4. Recibirás el número por email

---

## 4. 📦 Preparación del Build

### 4.1 Configuración de Xcode (React Native)

```ruby
# ios/Podfile
platform :ios, '15.0'

target 'GestDeport' do
  config = use_native_modules!
  
  use_react_native!(
    :path => config[:reactNativePath],
    :hermes_enabled => true,
    :fabric_enabled => false,
  )

  target 'GestDeportTests' do
    inherit! :complete
  end

  post_install do |installer|
    react_native_post_install(installer)
    
    installer.pods_project.targets.each do |target|
      target.build_configurations.each do |config|
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
      end
    end
  end
end
```

### 4.2 Info.plist Configuración

```xml
<!-- ios/GestDeport/Info.plist -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>CFBundleDisplayName</key>
    <string>GestDeport</string>
    
    <key>CFBundleIdentifier</key>
    <string>$(PRODUCT_BUNDLE_IDENTIFIER)</string>
    
    <key>CFBundleShortVersionString</key>
    <string>1.0.0</string>
    
    <key>CFBundleVersion</key>
    <string>1</string>
    
    <key>LSRequiresIPhoneOS</key>
    <true/>
    
    <key>UIRequiredDeviceCapabilities</key>
    <array>
        <string>arm64</string>
    </array>
    
    <key>UISupportedInterfaceOrientations</key>
    <array>
        <string>UIInterfaceOrientationPortrait</string>
    </array>
    
    <!-- Permisos -->
    <key>NSCameraUsageDescription</key>
    <string>Necesitamos acceso a la cámara para tomar fotos de perfil</string>
    
    <key>NSPhotoLibraryUsageDescription</key>
    <string>Necesitamos acceso a tus fotos para seleccionar imagen de perfil</string>
    
    <key>NSLocationWhenInUseUsageDescription</key>
    <string>Necesitamos tu ubicación para mostrarte campos cercanos</string>
    
    <key>NSUserNotificationsUsageDescription</key>
    <string>Te enviaremos notificaciones sobre tus partidos</string>
    
    <!-- App Transport Security -->
    <key>NSAppTransportSecurity</key>
    <dict>
        <key>NSAllowsArbitraryLoads</key>
        <false/>
    </dict>
    
    <!-- Deep Linking -->
    <key>CFBundleURLTypes</key>
    <array>
        <dict>
            <key>CFBundleURLSchemes</key>
            <array>
                <string>gestdeport</string>
            </array>
        </dict>
    </array>
</dict>
</plist>
```

### 4.3 Build Settings en Xcode

| Setting | Development | Release |
|---------|-------------|---------|
| Code Signing | Development | Distribution |
| Optimization | None | Fastest, Smallest |
| Debug Info | DWARF with dSYM | DWARF with dSYM |
| Enable Bitcode | No | No |
| Strip Debug Symbols | No | Yes |

---

## 5. 🔑 Certificados y Provisioning

### 5.1 Tipos de Certificados

| Certificado | Uso | Duración |
|-------------|-----|----------|
| **Development** | Testing en dispositivo | 1 año |
| **Distribution** | App Store / Ad Hoc | 1 año |
| **Push Notification** | Notificaciones push | 1 año |

### 5.2 Tipos de Provisioning Profiles

| Profile | Uso | Dispositivos |
|---------|-----|--------------|
| **Development** | Testing | Específicos (100 max) |
| **Ad Hoc** | Testing externo | Específicos (100 max) |
| **App Store** | Publicación | Todos |

### 5.3 Crear Certificados (Xcode)

```mermaid
flowchart TD
    A[Xcode > Preferences] --> B[Accounts]
    B --> C[Seleccionar Apple ID]
    C --> D[Manage Certificates]
    D --> E[+ Create Certificate]
    E --> F{¿Tipo?}
    F -->|Development| G[Apple Development]
    F -->|Distribution| H[Apple Distribution]
    G & H --> I[Certificado creado en Keychain]
```

### 5.4 Crear Provisioning Profiles

```mermaid
flowchart TD
    A[developer.apple.com] --> B[Certificates, IDs & Profiles]
    B --> C[Profiles > +]
    C --> D{¿Tipo?}
    D -->|Development| E[iOS App Development]
    D -->|Release| F[App Store]
    E & F --> G[Seleccionar App ID]
    G --> H[Seleccionar Certificate]
    H --> I[Nombre del Profile]
    I --> J[Generate]
    J --> K[Download]
    K --> L[Doble click para instalar]
```

### 5.5 App ID Configuration

```
Bundle ID: com.gestdeport.app

Capabilities habilitadas:
☑️ Push Notifications
☑️ Associated Domains (para deep links)
☑️ Sign in with Apple (opcional)
☑️ In-App Purchase (si aplica)
```

---

## 6. 📤 Proceso de Publicación

### 6.1 Crear App en App Store Connect

```mermaid
flowchart TD
    A[appstoreconnect.apple.com] --> B[My Apps]
    B --> C[+ New App]
    C --> D[Platforms: iOS]
    D --> E[Name: GestDeport]
    E --> F[Primary Language: Spanish]
    F --> G[Bundle ID: com.gestdeport.app]
    G --> H[SKU: gestdeport-ios-001]
    H --> I[Create]
```

### 6.2 Build y Upload con Xcode

```bash
# 1. Seleccionar esquema Release
# Product > Scheme > Edit Scheme > Run > Release

# 2. Seleccionar destino genérico
# Product > Destination > Any iOS Device

# 3. Archivar
# Product > Archive
# (Esperar que complete)

# 4. Distribuir
# Window > Organizer
# Seleccionar archive > Distribute App
# App Store Connect > Upload
# Seguir wizard
```

### 6.3 Upload con Xcode Command Line

```bash
# Crear archive
xcodebuild -workspace GestDeport.xcworkspace \
  -scheme GestDeport \
  -configuration Release \
  -archivePath build/GestDeport.xcarchive \
  archive

# Exportar IPA
xcodebuild -exportArchive \
  -archivePath build/GestDeport.xcarchive \
  -exportPath build/export \
  -exportOptionsPlist ExportOptions.plist

# Upload usando altool (deprecated) o xcrun
xcrun altool --upload-app \
  -f build/export/GestDeport.ipa \
  -t ios \
  -u "developer@gestdeport.com" \
  -p "@keychain:AC_PASSWORD"
```

### 6.4 ExportOptions.plist

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>method</key>
    <string>app-store</string>
    <key>teamID</key>
    <string>ABC123XYZ</string>
    <key>uploadBitcode</key>
    <false/>
    <key>uploadSymbols</key>
    <true/>
</dict>
</plist>
```

---

## 7. 📋 Checklist de App Store

### 7.1 Información de la App

| Campo | Valor | Requerido |
|-------|-------|-----------|
| **Nombre** | GestDeport | ✅ |
| **Subtítulo** | Torneos de Tocho Bandera | ✅ |
| **Categoría** | Sports | ✅ |
| **Categoría secundaria** | Social Networking | Opcional |
| **Content Rating** | 4+ | ✅ |
| **Copyright** | © 2026 GestDeport | ✅ |

### 7.2 Assets Gráficos Requeridos

| Asset | Dimensiones | Formato | Cantidad |
|-------|-------------|---------|----------|
| **App Icon** | 1024 x 1024 px | PNG (sin alpha) | 1 |
| **iPhone 6.7"** | 1290 x 2796 px | PNG/JPG | 3-10 |
| **iPhone 6.5"** | 1284 x 2778 px | PNG/JPG | 3-10 |
| **iPhone 5.5"** | 1242 x 2208 px | PNG/JPG | 3-10 |
| **iPad Pro 12.9"** | 2048 x 2732 px | PNG/JPG | Opcional |
| **App Preview Video** | 1080p o 4K | MOV/MP4 | Opcional |

### 7.3 Descripción y Keywords

```
DESCRIPCIÓN (máx 4000 caracteres):
───────────────────────────────────
🏈 GestDeport - Torneos de Tocho Bandera

La app definitiva para jugadores, capitanes y árbitros de 
Tocho Bandera (Flag Football).

CARACTERÍSTICAS:
• Crea y gestiona tu perfil de jugador
• Únete o crea equipos
• Inscríbete a torneos
• Consulta calendario y resultados
• Recibe notificaciones de partidos
• Ve estadísticas en tiempo real

Para ÁRBITROS:
• Gestiona tus asignaciones
• Registra resultados oficiales
• Progresa en el sistema de rangos

Descarga GestDeport y lleva tu experiencia de Tocho al 
siguiente nivel.

📧 soporte@gestdeport.com
🌐 gestdeport.com

KEYWORDS (máx 100 caracteres):
───────────────────────────────────
tocho,bandera,flag,football,torneos,deportes,equipos,arbitros
```

### 7.4 URL de Soporte y Privacidad

| URL | Valor | Requerido |
|-----|-------|-----------|
| **Support URL** | https://gestdeport.com/soporte | ✅ |
| **Marketing URL** | https://gestdeport.com | Opcional |
| **Privacy Policy URL** | https://gestdeport.com/privacidad | ✅ |

### 7.5 App Privacy (Nutrition Labels)

```
DATOS RECOPILADOS:
───────────────────────────────────
Datos vinculados al usuario:
├── Información de contacto
│   ├── Nombre
│   └── Email
├── Contenido del usuario
│   └── Fotos
├── Identificadores
│   └── ID de usuario
└── Ubicación
    └── Ubicación aproximada

Datos NO vinculados al usuario:
├── Datos de uso
│   └── Interacción con el producto
└── Diagnósticos
    ├── Datos de fallos
    └── Datos de rendimiento
```

---

## 8. ⚠️ App Store Review Guidelines

### 8.1 Razones Comunes de Rechazo

| Razón | Descripción | Solución |
|-------|-------------|----------|
| **4.2 Minimum Functionality** | App muy simple | Agregar más features |
| **2.1 Performance** | Crashes, bugs | Testing exhaustivo |
| **2.3 Accurate Metadata** | Descripción engañosa | Revisar textos |
| **3.1.1 In-App Purchase** | Pagos fuera de IAP | Usar IAP para contenido digital |
| **5.1.1 Privacy** | Falta política | Agregar URL privacidad |
| **4.0 Design** | UI pobre | Mejorar diseño |

### 8.2 Sobre Pagos

```
┌─────────────────────────────────────────────────────────────────────────┐
│  💰 POLÍTICA DE PAGOS DE APPLE                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  REQUIERE In-App Purchase (30% comisión):                              │
│  ✗ Contenido digital (monedas, premium features)                       │
│  ✗ Suscripciones a contenido                                           │
│  ✗ Desbloqueo de features                                              │
│                                                                          │
│  PERMITE pagos externos (Stripe, etc.):                                │
│  ✓ Bienes físicos (mercancía)                                          │
│  ✓ Servicios fuera de la app (inscripción a torneo real)              │
│  ✓ Servicios profesionales                                             │
│                                                                          │
│  Para GestDeport:                                                       │
│  ✓ Inscripción a torneos → Stripe permitido (evento físico)           │
│  ✗ Cuenta premium → Requeriría IAP                                     │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 8.3 Preparar para Review

```
NOTAS PARA EL REVIEWER:
───────────────────────────────────
Demo Account:
  Email: demo@gestdeport.com
  Password: DemoReview2026!

Notas:
- La app requiere cuenta para funcionar
- Los pagos de inscripción son para eventos físicos reales
- Push notifications requieren permiso del usuario

Funcionalidades principales:
1. Registro y login
2. Crear/unirse a equipos
3. Ver torneos disponibles
4. Consultar calendario de partidos
```

---

## 9. 🔄 TestFlight

### 9.1 TestFlight Overview

| Tipo | Limite | Revisión | Uso |
|------|--------|----------|-----|
| **Internal** | 100 usuarios | No | Equipo desarrollo |
| **External** | 10,000 usuarios | Sí (24-48h) | Beta testers |

### 9.2 Configurar Internal Testing

```mermaid
flowchart TD
    A[App Store Connect] --> B[TestFlight]
    B --> C[Internal Testing]
    C --> D[+ Add Testers]
    D --> E[Seleccionar usuarios de App Store Connect]
    E --> F[Build disponible automáticamente]
```

### 9.3 Configurar External Testing

```mermaid
flowchart TD
    A[App Store Connect] --> B[TestFlight]
    B --> C[External Testing]
    C --> D[Create Group]
    D --> E[Add Testers by Email]
    E --> F[Add Build to Group]
    F --> G{Review de Apple}
    G -->|Aprobado| H[Testers reciben invitación]
    G -->|Rechazado| I[Corregir issues]
```

### 9.4 Public Link

```
Para testing masivo sin recopilar emails:

1. TestFlight > External Testing > Group
2. Enable Public Link
3. Set tester limit (ej: 1000)
4. Share URL: https://testflight.apple.com/join/XXXXXX
```

---

## 10. 💰 Costos y Timeline

> **Nota:** Costos en MXN. Tipo de cambio referencia: 1 USD ≈ $17.50 MXN

### 10.1 Costos

| Concepto | Costo MXN | Frecuencia |
|----------|-----------|------------|
| Apple Developer Program | ~$1,730 | Anual |
| Mac Mini (opción económica) | ~$10,480 | Único |
| MacStadium (cloud Mac) | ~$1,380/mes | Mensual |
| GitHub Actions macOS | ~$1.40/min | Por uso |

### 10.2 Timeline de Publicación

```mermaid
gantt
    title Proceso de Publicación iOS
    dateFormat  YYYY-MM-DD
    
    section Preparación
    Cuenta Apple Developer     :a1, 2026-03-01, 2d
    Verificación (si Org)      :a2, after a1, 14d
    Preparar assets            :a3, 2026-03-01, 5d
    
    section Desarrollo
    Configurar Xcode           :b1, 2026-03-15, 2d
    Certificados y Profiles    :b2, after b1, 1d
    Build Release              :b3, after b2, 2d
    
    section Testing
    TestFlight Internal        :c1, after b3, 3d
    TestFlight External        :c2, after c1, 7d
    Corrección bugs            :c3, after c2, 3d
    
    section Publicación
    Submit to App Store        :d1, 2026-04-01, 1d
    Review Apple               :d2, after d1, 3d
    Release (si aprobado)      :d3, after d2, 1d
```

### 10.3 Tiempos de Revisión

| Tipo | Tiempo Esperado |
|------|-----------------|
| Primera publicación | 24-48 horas |
| Actualización menor | 24 horas |
| Actualización con nuevos permisos | 24-72 horas |
| Apelación de rechazo | 1-2 semanas |
| Expedited Review (emergencia) | 24 horas |

---

## Resumen de Pasos

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🍎 PASOS PARA PUBLICAR EN APP STORE                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  1. CUENTA DE DESARROLLADOR                                             │
│     ☐ Crear Apple ID (si no existe)                                    │
│     ☐ Registrar en developer.apple.com                                 │
│     ☐ Obtener D-U-N-S (si es Organization)                             │
│     ☐ Pagar ~$1,730 MXN/año (~$99 USD)                                 │
│     ☐ Esperar verificación                                             │
│                                                                          │
│  2. CONFIGURAR PROYECTO                                                 │
│     ☐ Bundle ID único (com.gestdeport.app)                             │
│     ☐ Info.plist con permisos y descripciones                          │
│     ☐ App Icons en todos los tamaños                                   │
│     ☐ Launch screen                                                    │
│                                                                          │
│  3. CERTIFICADOS Y PROFILES                                             │
│     ☐ Crear App ID en Apple Developer Portal                           │
│     ☐ Generar certificado Distribution                                 │
│     ☐ Crear Provisioning Profile App Store                             │
│     ☐ Configurar en Xcode                                              │
│                                                                          │
│  4. BUILD Y UPLOAD                                                      │
│     ☐ Archive en Xcode (Product > Archive)                             │
│     ☐ Validate App                                                     │
│     ☐ Upload to App Store Connect                                      │
│                                                                          │
│  5. APP STORE CONNECT                                                   │
│     ☐ Crear app en App Store Connect                                   │
│     ☐ Completar información y metadata                                 │
│     ☐ Subir screenshots                                                │
│     ☐ Configurar precios (Gratis)                                      │
│     ☐ Configurar App Privacy                                           │
│                                                                          │
│  6. TESTING                                                             │
│     ☐ TestFlight interno                                               │
│     ☐ TestFlight externo (opcional)                                    │
│     ☐ Corregir bugs encontrados                                        │
│                                                                          │
│  7. SUBMIT                                                              │
│     ☐ Agregar notas para reviewer                                      │
│     ☐ Submit for Review                                                │
│     ☐ Esperar aprobación (24-48 horas)                                 │
│     ☐ Release automático o manual                                      │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referencias

- [Apple Developer Documentation](https://developer.apple.com/documentation/)
- [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- [App Store Connect Help](https://help.apple.com/app-store-connect/)
- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | ET-004-publicacion-ios.md |
| **Versión** | v1.0.0 |
| **Última revisión** | 26/02/2026 |
