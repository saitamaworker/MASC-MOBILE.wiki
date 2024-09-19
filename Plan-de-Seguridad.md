
## Plan de Seguridad: Políticas y Buenas Prácticas

1. **Política de Autenticación Segura**  
   **Descripción**: Implementar autenticación multifactor (MFA) y contraseñas seguras.  
   **Vulnerabilidad/ataques prevenidos**: Previene ataques de **fuerza bruta**, **phishing** y **robo de credenciales**.  
   **Fundamentación**: Utilizando MFA, incluso si un atacante obtiene las credenciales de un usuario, necesitará una segunda forma de autenticación (código, aplicación, etc.) para acceder a la cuenta. Además, las contraseñas deben tener requisitos mínimos de longitud y complejidad para mitigar los ataques de fuerza bruta.

2. **Política de Cifrado de Datos**  
   **Descripción**: Implementar cifrado de extremo a extremo en la comunicación y almacenamiento de datos sensibles.  
   **Vulnerabilidad/ataques prevenidos**: Previene el acceso no autorizado durante la transmisión de datos (ataques **Man-in-the-Middle**) y protege la información en caso de que la base de datos sea comprometida.  
   **Fundamentación**: Utilizar HTTPS (TLS/SSL) para la transmisión de datos y cifrado AES-256 para la información sensible en reposo asegura que los datos no puedan ser leídos en caso de una interceptación o brecha.

3. **Política de Control de Acceso**  
   **Descripción**: Aplicar el principio de **mínimos privilegios** (Least Privilege) y el control de acceso basado en roles (RBAC).  
   **Vulnerabilidad/ataques prevenidos**: Limita la exposición en caso de un **ataque interno** o acceso no autorizado a funciones críticas.  
   **Fundamentación**: Asignar permisos específicos basados en el rol del usuario asegura que solo tengan acceso a las funciones y datos necesarios, reduciendo la superficie de ataque y previniendo el uso indebido de cuentas.

4. **Política de Monitoreo y Auditoría**  
   **Descripción**: Implementar un sistema de monitoreo constante y generación de logs para detectar comportamientos anómalos y posibles violaciones de seguridad.  
   **Vulnerabilidad/ataques prevenidos**: Ayuda a identificar **ataques de día cero**, **escalamiento de privilegios** y comportamientos sospechosos.  
   **Fundamentación**: El monitoreo continuo y el análisis de registros permiten detectar ataques en curso o incidentes antes de que se conviertan en problemas graves. También proporciona un historial en caso de investigaciones.

5. **Política de Gestión de Vulnerabilidades**  
   **Descripción**: Aplicar parches y actualizaciones de seguridad periódicamente.  
   **Vulnerabilidad/ataques prevenidos**: Previene la explotación de **vulnerabilidades conocidas** en el software.  
   **Fundamentación**: Mantener el sistema actualizado y parchear vulnerabilidades asegura que no se puedan explotar fallas conocidas, reduciendo el riesgo de ataques como el **ransomware** y otros ataques a software desactualizado.

6. **Autenticacion con Auth0 o JWT**

   **Descripción**: Implementación de un sistema de autenticación segura basado en tokens utilizando Auth0 o JSON Web Tokens (JWT) para la protección de las credenciales de los usuarios y el control de acceso en la aplicación móvil. Este sistema permite gestionar sesiones de usuario sin la necesidad de almacenar contraseñas en el dispositivo móvil, asegurando que solo usuarios autenticados puedan acceder a los recursos protegidos.

   **Vulnerabilidad/ataques prevenidos:** Previene ataques de suplantación de identidad y secuestro de sesiones. Protege contra accesos no autorizados mediante la verificación de la validez del token antes de otorgar acceso a recursos privados de la API. Además, el uso de tokens con expiración ayuda a mitigar los riesgos asociados con tokens comprometidos.

   **Fundamentación:** La autenticación mediante JWT o Auth0 es una práctica recomendada en el desarrollo de aplicaciones móviles, ya que permite una autenticación sin estado, mejorando la escalabilidad y la seguridad. Al asegurar las comunicaciones entre el frontend (app móvil) y el backend, se reduce el riesgo de que atacantes intercepten o modifiquen datos sensibles. Los tokens firmados y encriptados impiden su falsificación y permiten identificar de forma confiable a los usuarios.
