# ET-005: Consideraciones Legales y Cumplimiento

---

## Índice del Documento

- [1. 📋 Información General](#1--información-general)
- [2. 🔐 Protección de Datos Personales](#2--protección-de-datos-personales)
- [3. 📜 Política de Privacidad](#3--política-de-privacidad)
- [4. 📝 Términos y Condiciones](#4--términos-y-condiciones)
- [5. 💳 Cumplimiento de Pagos](#5--cumplimiento-de-pagos)
- [6. 🍪 Política de Cookies](#6--política-de-cookies)
- [7. ⚖️ Propiedad Intelectual](#7--propiedad-intelectual)
- [8. 📱 Políticas de Tiendas de Apps](#8--políticas-de-tiendas-de-apps)
- [9. 🔒 Seguridad de la Información](#9--seguridad-de-la-información)
- [10. 📋 Checklist de Cumplimiento](#10--checklist-de-cumplimiento)

---

## 1. 📋 Información General

| Campo | Valor |
|-------|-------|
| **Documento** | ET-005 |
| **Nombre** | Consideraciones Legales y Cumplimiento |
| **Versión** | v1.0.0 |
| **Fecha** | 26/02/2026 |
| **Jurisdicción principal** | México |

### 1.1 Marco Legal Aplicable

| Ley/Regulación | Jurisdicción | Aplicabilidad |
|----------------|--------------|---------------|
| **LFPDPPP** | México | Datos personales |
| **GDPR** | UE | Si hay usuarios europeos |
| **CCPA** | California, USA | Si hay usuarios de CA |
| **Ley Federal de Protección al Consumidor** | México | Comercio electrónico |
| **Código de Comercio** | México | Contratos electrónicos |

---

## 2. 🔐 Protección de Datos Personales

### 2.1 LFPDPPP (México)

La **Ley Federal de Protección de Datos Personales en Posesión de Particulares** establece los principios para el tratamiento de datos personales.

#### Principios ARCO (Derechos del Titular)

| Derecho | Descripción | Implementación |
|---------|-------------|----------------|
| **Acceso** | Ver sus datos | Perfil de usuario |
| **Rectificación** | Corregir datos | Editar perfil |
| **Cancelación** | Eliminar datos | Eliminar cuenta |
| **Oposición** | Negarse a tratamiento | Configuración de privacidad |

### 2.2 Datos Personales Recopilados

```yaml
Datos de Identificación:
  - Nombre completo
  - Fecha de nacimiento
  - Fotografía
  - Género (para categorías)

Datos de Contacto:
  - Email
  - Teléfono (opcional)
  - Dirección (opcional)

Datos de Ubicación:
  - Ubicación aproximada (campos cercanos)
  - No se almacena historial

Datos de Uso:
  - Historial de partidos
  - Estadísticas de juego
  - Equipos a los que pertenece

Datos Sensibles:
  - NO se recopilan datos sensibles
  - NO se recopilan datos de salud
  - NO se recopilan datos biométricos
```

### 2.3 Aviso de Privacidad (Requerido por LFPDPPP)

```markdown
# Aviso de Privacidad - GestDeport

## Responsable del Tratamiento
GestDeport S.A. de C.V.
Domicilio: [Dirección completa]
Email: privacidad@gestdeport.com

## Datos Personales Recabados
Recabamos los siguientes datos personales:
- Nombre completo
- Fecha de nacimiento
- Email
- Teléfono (opcional)
- Fotografía de perfil

## Finalidades del Tratamiento
Sus datos personales serán utilizados para:

Finalidades primarias (necesarias):
1. Crear y gestionar su cuenta de usuario
2. Inscribir equipos a torneos
3. Gestionar calendarios de partidos
4. Enviar notificaciones sobre partidos
5. Generar estadísticas deportivas

Finalidades secundarias (opcionales):
1. Enviar promociones y ofertas
2. Realizar encuestas de satisfacción
3. Análisis estadístico anónimo

## Transferencias de Datos
No compartimos sus datos con terceros, excepto:
- Proveedores de servicios tecnológicos (hosting, email)
- Autoridades cuando sea legalmente requerido

## Derechos ARCO
Puede ejercer sus derechos de Acceso, Rectificación, 
Cancelación y Oposición enviando un correo a:
privacidad@gestdeport.com

## Medidas de Seguridad
Implementamos medidas de seguridad administrativas, 
técnicas y físicas para proteger sus datos personales.

## Cambios al Aviso
Cualquier modificación será publicada en nuestra 
plataforma y notificada por email.

Última actualización: [Fecha]
```

### 2.4 Consentimiento

```typescript
// Implementación de consentimiento
interface ConsentimientoUsuario {
  acepta_terminos: boolean;           // Obligatorio
  acepta_privacidad: boolean;         // Obligatorio
  acepta_notificaciones: boolean;     // Opcional
  acepta_marketing: boolean;          // Opcional
  fecha_consentimiento: Date;
  ip_consentimiento: string;
  version_terminos: string;
}

// Almacenar evidencia de consentimiento
async function registrarConsentimiento(
  userId: string, 
  consent: ConsentimientoUsuario
): Promise<void> {
  await db.consentimientos.create({
    data: {
      usuario_id: userId,
      ...consent,
      hash_documento: calcularHash(consent)
    }
  });
}
```

---

## 3. 📜 Política de Privacidad

### 3.1 Estructura Recomendada

```markdown
# Política de Privacidad

## 1. Introducción
Quiénes somos, qué hacemos, compromiso con la privacidad.

## 2. Datos que Recopilamos
- Datos proporcionados por el usuario
- Datos recopilados automáticamente
- Datos de terceros

## 3. Cómo Usamos los Datos
- Proveer el servicio
- Mejorar la experiencia
- Comunicaciones
- Seguridad

## 4. Base Legal del Tratamiento
- Consentimiento
- Ejecución de contrato
- Interés legítimo
- Obligación legal

## 5. Compartir Datos
- Proveedores de servicios
- Requerimientos legales
- NO vendemos datos

## 6. Retención de Datos
- Mientras la cuenta esté activa
- Requisitos legales (fiscal: 5 años)

## 7. Seguridad
- Encriptación
- Acceso restringido
- Auditorías

## 8. Derechos del Usuario
- Acceder a sus datos
- Corregir datos incorrectos
- Eliminar su cuenta
- Portabilidad de datos
- Oposición al tratamiento

## 9. Menores de Edad
- Servicio para mayores de 13 años
- Consentimiento parental para menores

## 10. Cookies
- Referencia a política de cookies

## 11. Cambios a esta Política
- Notificación de cambios
- Fecha de última actualización

## 12. Contacto
- Email de privacidad
- Dirección física
- Oficial de privacidad (si aplica)
```

### 3.2 URLs Requeridas

| Documento | URL | Requerido por |
|-----------|-----|---------------|
| Política de Privacidad | /privacidad | App Store, Play Store, LFPDPPP |
| Términos de Servicio | /terminos | App Store, Play Store |
| Política de Cookies | /cookies | GDPR (si hay usuarios UE) |
| Aviso de Privacidad | /aviso-privacidad | LFPDPPP |

---

## 4. 📝 Términos y Condiciones

### 4.1 Estructura Recomendada

```markdown
# Términos y Condiciones de Uso

## 1. Aceptación de Términos
Al usar GestDeport, aceptas estos términos.

## 2. Descripción del Servicio
Plataforma para gestión de torneos de Tocho Bandera.

## 3. Registro y Cuenta
- Requisitos de edad (13+)
- Información veraz
- Seguridad de credenciales
- Una cuenta por persona

## 4. Uso Aceptable
Prohibido:
- Información falsa
- Suplantación de identidad
- Contenido ofensivo
- Uso comercial no autorizado
- Manipulación de resultados

## 5. Contenido del Usuario
- Responsabilidad del usuario
- Licencia otorgada a GestDeport
- Derecho a moderar contenido

## 6. Propiedad Intelectual
- Marca GestDeport
- Software y contenido
- Licencia de uso

## 7. Pagos y Reembolsos
- Precios e inscripciones
- Métodos de pago
- Política de reembolsos

## 8. Cancelación y Suspensión
- Derecho a cancelar cuenta
- Suspensión por incumplimiento
- Efectos de la cancelación

## 9. Limitación de Responsabilidad
- Servicio "tal cual"
- No garantías
- Límite de daños

## 10. Indemnización
Responsabilidad del usuario por mal uso.

## 11. Ley Aplicable
Leyes de México, jurisdicción CDMX.

## 12. Resolución de Disputas
- Contacto inicial
- Mediación
- Arbitraje (si aplica)

## 13. Modificaciones
Derecho a modificar términos con aviso.

## 14. Contacto
soporte@gestdeport.com
```

### 4.2 Cláusulas Críticas

```
┌─────────────────────────────────────────────────────────────────────────┐
│  ⚠️ CLÁUSULAS QUE REQUIEREN REVISIÓN LEGAL                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  1. Limitación de responsabilidad                                       │
│     - Debe ser razonable y no abusiva                                  │
│     - No puede excluir responsabilidad por dolo                        │
│                                                                          │
│  2. Propiedad intelectual                                               │
│     - Licencia de contenido del usuario                                │
│     - Protección de marca                                              │
│                                                                          │
│  3. Política de reembolsos                                              │
│     - Debe cumplir Ley del Consumidor                                  │
│     - Derecho de retracto (si aplica)                                  │
│                                                                          │
│  4. Arbitraje                                                           │
│     - Verificar validez en México                                      │
│                                                                          │
│  RECOMENDACIÓN: Consultar con abogado antes de publicar                │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. 💳 Cumplimiento de Pagos

### 5.1 PCI DSS Compliance

| Nivel | Transacciones/año | Requisitos |
|-------|-------------------|------------|
| **4** | < 20,000 | SAQ básico |
| **3** | 20,000 - 1M | SAQ + scan |
| **2** | 1M - 6M | SAQ + scan + audit |
| **1** | > 6M | Audit anual on-site |

### 5.2 Usar Stripe (Recomendado)

```typescript
// Stripe maneja PCI compliance por ti
// Solo necesitas:

// 1. NO almacenar datos de tarjeta
// 2. Usar Stripe Elements o Checkout
// 3. Transmitir sobre HTTPS

// ✅ CORRECTO: Usar Stripe Checkout
const session = await stripe.checkout.sessions.create({
  payment_method_types: ['card'],
  line_items: [{
    price: 'price_inscripcion_torneo',
    quantity: 1,
  }],
  mode: 'payment',
  success_url: 'https://gestdeport.com/pago-exitoso',
  cancel_url: 'https://gestdeport.com/pago-cancelado',
});

// ❌ INCORRECTO: Manejar datos de tarjeta directamente
// const cardNumber = req.body.cardNumber; // NUNCA hacer esto
```

### 5.3 Facturación Electrónica (México)

```yaml
CFDI (Comprobante Fiscal Digital):
  obligatorio: Si se factura
  proveedor_sugerido: 
    - Facturama
    - PAC autorizado por SAT
  
Información requerida:
  - RFC del cliente
  - Razón social
  - Código postal fiscal
  - Uso del CFDI (G03 - Gastos en general)
  - Régimen fiscal
```

---

## 6. 🍪 Política de Cookies

### 6.1 Tipos de Cookies Usadas

| Tipo | Propósito | Consentimiento |
|------|-----------|----------------|
| **Esenciales** | Funcionamiento básico | No requerido |
| **Funcionales** | Preferencias usuario | Recomendado |
| **Analíticas** | Métricas de uso | Requerido (GDPR) |
| **Marketing** | Publicidad | Requerido |

### 6.2 Cookies en GestDeport

```yaml
Cookies Esenciales:
  - session_id: Mantener sesión activa
  - csrf_token: Seguridad de formularios
  - auth_token: Autenticación JWT

Cookies Funcionales:
  - theme: Preferencia claro/oscuro
  - language: Idioma seleccionado

Cookies Analíticas:
  - _ga: Google Analytics
  - _plausible: Plausible Analytics

No usamos:
  - Cookies de marketing
  - Cookies de terceros para publicidad
```

### 6.3 Banner de Cookies (GDPR)

```typescript
// Componente de consentimiento de cookies
const CookieBanner = () => {
  const [consent, setConsent] = useState<CookieConsent | null>(null);

  const handleAcceptAll = () => {
    setConsent({
      essential: true,
      functional: true,
      analytics: true,
      marketing: false,
    });
    saveCookieConsent(consent);
  };

  const handleAcceptEssential = () => {
    setConsent({
      essential: true,
      functional: false,
      analytics: false,
      marketing: false,
    });
    saveCookieConsent(consent);
  };

  return (
    <div className="cookie-banner">
      <p>Usamos cookies para mejorar tu experiencia...</p>
      <button onClick={handleAcceptAll}>Aceptar todas</button>
      <button onClick={handleAcceptEssential}>Solo esenciales</button>
      <a href="/cookies">Más información</a>
    </div>
  );
};
```

---

## 7. ⚖️ Propiedad Intelectual

### 7.1 Protección de Marca

| Elemento | Protección | Acción |
|----------|------------|--------|
| **Nombre "GestDeport"** | Marca registrada | Registrar en IMPI |
| **Logo** | Derechos de autor + marca | Registrar en IMPI |
| **Software** | Derechos de autor | Automático |
| **Contenido web** | Derechos de autor | Automático |

### 7.2 Registro de Marca en México (IMPI)

```yaml
Proceso:
  1. Búsqueda de anterioridades
  2. Solicitud de registro
  3. Examen de forma
  4. Publicación en Gaceta
  5. Registro (si no hay oposición)

Costo aproximado:
  - Solicitud: ~$2,500 MXN
  - Título: ~$1,000 MXN
  - Total: ~$3,500 MXN

Duración: 4-6 meses
Vigencia: 10 años (renovable)

Clases Nice sugeridas:
  - Clase 9: Software
  - Clase 41: Servicios deportivos
  - Clase 42: Servicios tecnológicos
```

### 7.3 Licencia de Contenido del Usuario

```markdown
## Licencia de Contenido

Al subir contenido (fotos, logos, nombres de equipo) a 
GestDeport, el usuario otorga a GestDeport una licencia:

- No exclusiva
- Mundial
- Libre de regalías
- Sublicenciable
- Transferible

Para los fines de:
- Operar y promover el servicio
- Mostrar en la plataforma
- Uso en materiales promocionales

El usuario mantiene sus derechos de propiedad sobre 
el contenido original.
```

---

## 8. 📱 Políticas de Tiendas de Apps

### 8.1 Requisitos de Google Play

| Requisito | Detalle | Acción |
|-----------|---------|--------|
| **Política de Privacidad** | URL pública | Crear y publicar |
| **Seguridad de Datos** | Declaración | Completar en Play Console |
| **Clasificación de Contenido** | Cuestionario | Completar |
| **Ads Policy** | Si hay anuncios | Declarar |
| **Permisos** | Justificar cada uno | Documentar |

### 8.2 Requisitos de App Store

| Requisito | Detalle | Acción |
|-----------|---------|--------|
| **Privacy Policy URL** | Obligatorio | Crear y publicar |
| **App Privacy Labels** | Declaración detallada | Completar en ASC |
| **Data Collection** | Qué datos y por qué | Declarar |
| **Sign in with Apple** | Si hay login social | Implementar |
| **In-App Purchase** | Si hay pagos digitales | Usar IAP |

### 8.3 Requisitos Compartidos

```
┌─────────────────────────────────────────────────────────────────────────┐
│  📋 DOCUMENTOS REQUERIDOS POR AMBAS TIENDAS                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  OBLIGATORIOS:                                                          │
│  ✅ Política de Privacidad (URL pública)                               │
│  ✅ Declaración de datos recopilados                                   │
│  ✅ Información de contacto de soporte                                 │
│                                                                          │
│  RECOMENDADOS:                                                          │
│  ✅ Términos de Servicio                                               │
│  ✅ Página de soporte/FAQ                                              │
│  ✅ Política de reembolsos                                             │
│                                                                          │
│  URLS SUGERIDAS:                                                        │
│  - https://gestdeport.com/privacidad                                   │
│  - https://gestdeport.com/terminos                                     │
│  - https://gestdeport.com/soporte                                      │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. 🔒 Seguridad de la Información

### 9.1 Medidas Técnicas

| Medida | Implementación | Prioridad |
|--------|----------------|-----------|
| **HTTPS** | TLS 1.3 obligatorio | 🔴 Crítica |
| **Hashing passwords** | bcrypt (cost 12+) | 🔴 Crítica |
| **Encryption at rest** | AES-256 | 🔴 Crítica |
| **Input validation** | Zod/class-validator | 🔴 Crítica |
| **SQL Injection** | Prepared statements | 🔴 Crítica |
| **XSS Prevention** | Sanitización, CSP | 🔴 Crítica |
| **CSRF Protection** | Tokens | 🟡 Alta |
| **Rate Limiting** | Por IP y usuario | 🟡 Alta |
| **2FA** | TOTP opcional | 🟢 Media |

### 9.2 Medidas Organizacionales

| Medida | Descripción |
|--------|-------------|
| **Acceso mínimo** | Solo acceso necesario |
| **Logs de acceso** | Registrar quién accede a qué |
| **Backups** | Automáticos, encriptados |
| **Plan de respuesta** | Procedimiento ante incidentes |
| **Capacitación** | Equipo entrenado en seguridad |

### 9.3 Notificación de Brechas

```yaml
En caso de brecha de seguridad:

México (LFPDPPP):
  - Notificar a usuarios afectados
  - Informar qué datos fueron comprometidos
  - Indicar acciones tomadas
  - No hay plazo legal específico, pero "inmediatamente"

GDPR (si aplica):
  - Notificar autoridad en 72 horas
  - Notificar usuarios si hay alto riesgo
  - Documentar el incidente

Proceso interno:
  1. Detectar y contener
  2. Evaluar alcance
  3. Notificar según ley
  4. Remediar
  5. Documentar lecciones aprendidas
```

---

## 10. 📋 Checklist de Cumplimiento

### 10.1 Antes del Lanzamiento

```
DOCUMENTOS LEGALES
☐ Política de Privacidad redactada
☐ Términos y Condiciones redactados
☐ Aviso de Privacidad (LFPDPPP)
☐ Política de Cookies (si hay usuarios UE)
☐ Política de Reembolsos

IMPLEMENTACIÓN
☐ Flujo de registro con consentimientos
☐ Almacenar evidencia de consentimiento
☐ Funcionalidad ARCO implementada
☐ Opción de eliminar cuenta
☐ Exportar datos del usuario

SEGURIDAD
☐ HTTPS en todos los endpoints
☐ Passwords hasheados
☐ Datos sensibles encriptados
☐ Input validation
☐ Rate limiting
☐ Logs de seguridad

TIENDAS DE APPS
☐ URLs de privacidad y términos publicadas
☐ Declaraciones de datos completadas
☐ Permisos justificados
```

### 10.2 Mantenimiento Continuo

```
MENSUAL
☐ Revisar logs de seguridad
☐ Verificar que backups funcionan
☐ Monitorear accesos anormales

TRIMESTRAL
☐ Revisar y actualizar dependencias
☐ Auditoría de accesos
☐ Revisar consentimientos vigentes

ANUAL
☐ Revisar políticas de privacidad
☐ Actualizar términos si es necesario
☐ Renovar certificados (si no son automáticos)
☐ Renovar cuenta de desarrollador Apple
☐ Capacitación de seguridad al equipo
```

---

## Recursos Adicionales

### Plantillas y Generadores

| Recurso | URL | Uso |
|---------|-----|-----|
| **Termly** | termly.io | Generador de políticas |
| **Iubenda** | iubenda.com | Políticas completas |
| **Privacy Policies** | privacypolicies.com | Templates gratuitos |

### Consultoría Legal

```
RECOMENDACIÓN:
Aunque las plantillas son útiles para empezar, 
se recomienda SIEMPRE revisar documentos legales 
con un abogado especializado en:

- Derecho digital
- Protección de datos
- Comercio electrónico

Especialmente para:
- Limitación de responsabilidad
- Términos de pagos y reembolsos
- Propiedad intelectual
```

---

## Fin del Documento

| Metadata | Valor |
|----------|-------|
| **Documento** | ET-005-consideraciones-legales.md |
| **Versión** | v1.0.0 |
| **Última revisión** | 26/02/2026 |
