# Sistema de Gestión de Riesgos de la Aplicación Móvil MASC

## 1. Políticas de Seguridad Detalladas

### 1.1 Política de Autenticación Segura
**Descripción:** Implementar autenticación multifactor (MFA) y contraseñas seguras siguiendo recomendaciones de complejidad y longitud mínimas.

- **Vulnerabilidades/ataques prevenidos:** Ataques de fuerza bruta, phishing, robo de credenciales y suplantación de identidad.
- **Fundamentación:** MFA añade capas adicionales de verificación que dificultan la autenticación no autorizada, asegurando que solo usuarios legítimos accedan al sistema.
- **Controles Adicionales:** Verificación de dispositivos confiables, alertas de inicio de sesión sospechoso y políticas de bloqueo de cuenta.
- **Frecuencia de Revisión:** Semestral.
- **Responsables:** Equipo de Seguridad de la Información y Desarrollo.

### 1.2 Política de Cifrado de Datos
**Descripción:** Implementar cifrado de extremo a extremo en la comunicación y almacenamiento de datos sensibles.

- **Vulnerabilidades/ataques prevenidos:** Ataques de interceptación (Man-in-the-Middle), filtración de datos y acceso no autorizado.
- **Fundamentación:** Utilización de HTTPS (TLS/SSL) para transmitir información de autenticación y datos críticos. En reposo, cifrar con AES-256 para proteger datos almacenados en el dispositivo.
- **Controles Adicionales:** Certificados actualizados y revisiones periódicas de la implementación de TLS para asegurar un cifrado seguro.
- **Frecuencia de Revisión:** Trimestral.
- **Responsables:** Equipo de Desarrollo y Seguridad.

### 1.3 Política de Control de Acceso
**Descripción:** Aplicar el principio de mínimos privilegios (Least Privilege) y control de acceso basado en roles (RBAC) para limitar el acceso a funciones y datos según roles específicos.

- **Vulnerabilidades/ataques prevenidos:** Accesos no autorizados y minimización del impacto de ataques internos.
- **Fundamentación:** Los permisos específicos por rol limitan el acceso a solo lo necesario para cada usuario, minimizando la exposición a riesgos.
- **Controles Adicionales:** Auditorías regulares de roles, eliminación de permisos obsoletos y revisión de accesos.
- **Frecuencia de Revisión:** Anual.
- **Responsables:** Administrador de Seguridad y Desarrollo.

### 1.4 Política de Monitoreo y Auditoría
**Descripción:** Implementar monitoreo constante de actividades y generación de logs para detectar comportamientos anómalos, ataques en tiempo real y posibles intrusiones.

- **Vulnerabilidades/ataques prevenidos:** Identificación y respuesta temprana a ataques de día cero y comportamiento sospechoso de cuentas.
- **Fundamentación:** Los registros de auditoría permiten una visión detallada del comportamiento del sistema y facilitan la detección de incidentes.
- **Controles Adicionales:** Herramientas de análisis de registros, alertas automáticas en tiempo real y revisión mensual de patrones de acceso.
- **Frecuencia de Revisión:** Mensual.
- **Responsables:** Equipo de Operaciones de Seguridad.

### 1.5 Política de Gestión de Vulnerabilidades
**Descripción:** Aplicar parches y actualizaciones de seguridad periódicamente para mitigar vulnerabilidades conocidas.

- **Vulnerabilidades/ataques prevenidos:** Explotación de vulnerabilidades y ataques dirigidos a software desactualizado.
- **Fundamentación:** Mantener el sistema actualizado con parches de seguridad reduce la probabilidad de ataques aprovechando software desactualizado.
- **Controles Adicionales:** Escaneo automatizado de vulnerabilidades, pruebas regulares de penetración y revisiones de código.
- **Frecuencia de Revisión:** Mensual.
- **Responsables:** Equipo de Desarrollo y Seguridad.

## 2. Interrelación Ciberseguridad y Proyecto

### 2.1 Relación de Requerimientos de Usuario con Políticas de Seguridad
- **Requerimiento de Usuario:** Seguridad en autenticación y protección de datos sensibles.
  - **Política de Seguridad Relacionada:** 
    - Política de Autenticación Segura.
    - Política de Cifrado de Datos.

### 2.2 Políticas No Solicitadas pero Necesarias
- **Política de Monitoreo y Auditoría:** Aunque no es solicitada explícitamente, esta política es una práctica recomendada de ciberseguridad para detectar violaciones y comportamientos anómalos.

## 3. Interrelación Ciberseguridad y Programación

### 3.1 Autenticación con Auth0 o JWT
**Descripción:** Implementación de un sistema de autenticación basado en tokens JWT para la autenticación sin estado.

- **Vulnerabilidades/ataques prevenidos:** Secuestro de sesiones, suplantación de identidad y manipulación de tokens.
- **Fundamentación del Uso de JWT:**
  - **Autenticación Sin Estado:** Evita almacenar sesiones en el servidor, facilitando la escalabilidad y reduciendo la carga.
  - **Integridad de Datos:** La firma de JWT asegura la integridad, evitando manipulaciones.
  - **Compatibilidad y Facilidad de Integración:** JWT es compatible con diferentes tecnologías y facilita la interoperabilidad.
  - **Transporte de Información Adicional:** Los claims de JWT permiten incluir datos de usuario, roles y permisos.
  - **Mitigación de Ataques:** Uso de tokens con expiración y rotación de tokens mejora la seguridad.
  - **Reducción de Latencia:** Menor dependencia de verificación en servidor mejora la experiencia de usuario.
- **Frecuencia de Revisión:** Semestral.
- **Responsables:** Equipo de Desarrollo y Seguridad.

### 3.2 Implementación de Autorización Basada en Roles y Permisos de Usuarios
**Descripción:** Implementar un sistema de control de acceso basado en roles (RBAC) para restringir el acceso a funciones según el perfil de usuario.

- **Vulnerabilidades/ataques prevenidos:** Uso indebido de cuentas y acceso no autorizado.
- **Fundamentación:** Limitar el acceso a los permisos necesarios según el rol de usuario mejora la protección de datos.
- **Controles Adicionales:** Revisión regular de asignación de permisos y auditoría de accesos.
- **Frecuencia de Revisión:** Anual.
- **Responsables:** Administrador de Seguridad y Desarrollo.
