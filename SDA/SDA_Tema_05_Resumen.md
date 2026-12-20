# SDA — Tema 05. Programación segura: técnicas y herramientas avanzadas

El tema reúne cinco bloques: calidad del código, seguridad web, servicios SOAP y REST, bases de datos y gestión segura de recursos. La idea transversal es que la seguridad depende de decisiones de diseño e implementación, del tratamiento de los datos y de controlar el consumo y acceso a los recursos.

## Parte 01 — Calidad del código

### Calidad y seguridad

El código de calidad es **legible, mantenible, eficiente y seguro**. Es más fácil de revisar, auditar, modificar y probar. El código desorganizado oculta vulnerabilidades (por ejemplo, fallos de validación o desbordamientos), dificulta corregirlas, acumula deuda técnica y aumenta los errores humanos. Fuente: `SDA_-_Tema_05__Parte_01__-_Apuntes.md`, pp. 1–2.

### Principios para limitar complejidad

- **YAGNI** (*You Aren’t Gonna Need It*): implementar lo que exigen los requisitos actuales, dejando futuras funciones para cuando sean necesarias. Evita código innecesario, reduce complejidad y concentra el esfuerzo. El ejemplo del procesamiento de números contrasta una función genérica con suma, promedio, máximo y mínimo con otra que solo suma. Fuente: mismo archivo, pp. 2–5.
- **KISS** (*Keep It Simple, Stupid*): resolver cada problema de la manera más sencilla que lo satisfaga. El ejemplo de par/impar muestra que una función directa es más fácil de entender, mantener y probar que una estructura anidada. Fuente: pp. 5–6.
- **DRY** (*Don’t Repeat Yourself*): cada pieza de lógica o conocimiento debería tener una representación única. Extraer la impresión repetida de productos en una función común evita divergencias y cambios duplicados. Fuente: pp. 6–8.

### Código limpio

El **código limpio** cumple su función y resulta fácil de leer, entender y modificar. Entre las prácticas presentadas están: nombres que expresen propósito; funciones cortas y centradas en una tarea; evitar anidamiento excesivo o «código flecha»; aplicar *guard clauses* a errores y salidas tempranas; extraer métodos; reducir parámetros agrupándolos en un objeto de dominio; clases cohesivas; formato consistente; comentarios solo cuando añaden contexto; gestionar errores sin ocultarlos y en el nivel que puede decidir cómo actuar; probar los comportamientos esperados e inesperados; refactorizar manteniendo la funcionalidad y apoyándose en pruebas. La regla del *boy scout* recomienda dejar el código más limpio que como se encontró. Fuente: pp. 8–15.

### SOLID y seguridad

- **S — Responsabilidad única:** una clase o módulo tiene una responsabilidad y una razón para cambiar. Facilita auditoría, aislamiento de fallos y aplicación localizada de controles. Ejemplo: separar catálogo y reservas de la gestión de usuarios y sus datos personales.
- **O — Abierto/cerrado:** extender el comportamiento sin modificar código existente que funciona. El ejemplo `IShape` permite incorporar triángulos o círculos sin editar el cálculo general de áreas. Preserva la estabilidad del núcleo.
- **L — Sustitución de Liskov:** una clase derivada debe poder sustituir a su base sin cambiar el comportamiento correcto. Una subclase que no puede cumplir el contrato (el ejemplo del pingüino y `volar()`) indica una abstracción inadecuada.
- **I — Segregación de interfaces:** interfaces pequeñas y específicas evitan obligar a una clase a depender de operaciones que no usa; reducen exposición y dependencias innecesarias.
- **D — Inversión de dependencias:** los módulos dependen de abstracciones y no de detalles concretos. La **inyección de dependencias** permite suministrar implementaciones por constructor, reduce acoplamiento y hace posible probar con *mocks*. El ejemplo `NotificationService` deja de crear directamente sus servicios de correo y base de datos.

La aplicación conjunta de SOLID busca sistemas mantenibles y extensibles. Fuente: pp. 15–25.

### Otros enfoques e IA generativa

El **diseño simple** de Kent Beck prioriza corrección, claridad, ausencia de duplicación y el menor número de elementos necesarios. **CUPID** propone componentes *Composable*, de filosofía Unix, *Predictable*, *Idiomatic* y *Domain-based*. La IA generativa puede producir código innecesariamente complejo, vulnerabilidades sutiles (concatenación SQL, criptografía inadecuada, validación insuficiente) y código que el equipo no comprende. El desarrollador conserva la responsabilidad: entender y revisar las sugerencias y someterlas a revisión, pruebas, SAST y, cuando proceda, análisis de dependencias y pruebas de seguridad. Fuente: pp. 25–27.

## Parte 02 — Prácticas de seguridad web

### Autenticación, autorización y sesiones

**Autenticación** identifica al usuario; **autorización** decide qué puede hacer. La gestión de credenciales debe excluir valores predeterminados y contraseñas débiles, usar respuestas genéricas en recuperación para evitar enumeración, habilitar MFA cuando corresponda, limitar intentos y gestionar sesiones con identificadores aleatorios de alta entropía que no aparezcan en URL y se invaliden al cerrar sesión o tras inactividad. Fuente: `SDA_-_Tema_05__Parte_02__-_Apuntes.md`, pp. 1–2, 32–34.

En el modelo de **tokens**, un proveedor de identidad (IdP) valida la identidad y emite tokens con *claims*; los servicios validan el token y pueden autorizar sin consultar directamente una sesión central.

- **OAuth 2.0** delega acceso a recursos en nombre del usuario. Participan cliente, propietario del recurso, servidor de autorización y servidor de recursos. Los *scopes* limitan permisos (por ejemplo, `read:users`). El *access token* se presenta normalmente como `Authorization: Bearer ...`; el *refresh token* permite obtener otro token de acceso.
- **OpenID Connect (OIDC)** extiende OAuth 2.0 para autenticación: añade ID Token, el *scope* `openid`, endpoint UserInfo y descubrimiento de endpoints.
- **JWT (RFC 7519)** representa información en un token compacto con `header`, `payload` y `signature`. El encabezado identifica tipo y algoritmo; el cuerpo contiene claims como `iss`, `sub`, `exp`, `iat` y claims propios; la firma protege integridad. El contenido Base64 es legible: no incluir datos sensibles sin cifrado. Puede ser grande y su expiración fija dificulta invalidarlo antes de tiempo si se roba. Se usa en APIs, SPA, móviles, microservicios y SSO. Para SPA y móvil los apuntes recomiendan Authorization Code con PKCE; mencionan BFF y cookies protegidas cuando la arquitectura lo permita, así como Keychain/Keystore para móvil. Fuente: pp. 2–9.

### Tránsito, almacenamiento y exposición

Usar **HTTPS** protege credenciales y tokens en tránsito; servicios sensibles pueden considerar certificados de cliente mutuamente autenticados. Para hash/cifrado, los apuntes recomiendan SHA-256/SHA-3 para funciones hash; Argon2id y, como alternativas, scrypt o bcrypt para contraseñas; AES con modo autenticado como AES-GCM; ECC, X25519 para establecer secretos compartidos, Ed25519 para firmas y RSA con claves de al menos 2048 bits según el material. MD5/SHA-1 para resistencia a colisiones y DES se presentan como obsoletos. La **sal** es aleatoria y única por valor; el **pepper** es secreto y compartido, almacenado separado de la base de datos. Fuente: pp. 9–12.

No incluir secretos, identificadores de sesión ni datos personales en URL, historial, logs o respuestas. Enviar datos sensibles en el cuerpo o cabeceras protegidas y devolver solo los campos necesarios mediante DTOs. En navegador, evitar `localStorage` para secretos; cookies de sesión con `HttpOnly`, `Secure`, `SameSite`; borrar datos temporales y evitar cachés compartidas con información privada. Fuente: pp. 12–14.

Las cabeceras de caché cumplen funciones diferentes: `Cache-Control: no-store` impide almacenar; `private` limita almacenamiento a cachés privadas; `no-cache` obliga a revalidar; `max-age` fija vigencia; `must-revalidate` exige revalidación expirada; `Pragma` es legado; `Vary` distingue respuestas según cabeceras como `Authorization`; `Expires` fija fecha absoluta; `Last-Modified`/`If-Modified-Since` permiten validación condicional. Para datos sensibles se da como ejemplo `Cache-Control: no-store, no-cache, must-revalidate, private`, `Pragma: no-cache`, `Expires: 0`. Fuente: pp. 14–18.

### Deserialización e inyección

Deserializar datos no confiables puede construir objetos inválidos o ejecutar comportamiento peligroso. Evitar formatos inseguros, limitar tipos con *allowlist*, verificar firma HMAC si se confía en payloads de cliente y usar APIs seguras. Los apuntes citan Java `ObjectInputStream`, .NET `BinaryFormatter`, PHP `unserialize`; recomiendan evitar `BinaryFormatter`, deshabilitar `enableDefaultTyping` en Jackson y minimizar efectos secundarios en constructores. Fuente: pp. 18–19.

La **inyección** surge al mezclar datos no confiables con instrucciones. Incluye SQL, NoSQL, comandos y LDAP. La defensa principal frente a SQL es parametrizar o usar ORM seguro; complementar con validación en servidor, listas permitidas, límites de tamaño (HTTP 413), tipo de contenido (415), codificación contextual y límites/paginación de resultados. El saneamiento no sustituye parametrización ni validación. Evitar detalles de base de datos en errores. Fuente: pp. 19–22.

### Otros ataques web

- **XSS** ejecuta script no confiable en navegador: reflejado, almacenado o basado en DOM. Codificar la salida según contexto, usar autoescape, evitar `eval`/JavaScript inline, CSP, saneamiento de HTML permitido y cookies `HttpOnly`. CSP reduce impacto pero no sustituye codificación.
- **CSRF** induce acciones desde una sesión autenticada que envía cookies automáticamente. Contrarrestar con token anti-CSRF, `SameSite`, verificación de `Origin`/`Referer` y tokens Bearer en cabecera cuando proceda.
- **Clickjacking** engaña al usuario mediante iframe y capas: `X-Frame-Options` o CSP `frame-ancestors`; confirmación adicional para operaciones críticas complementa, no sustituye cabeceras.
- **DoS/fuerza bruta:** rate limiting, bloqueo temporal por IP o token y detección de patrones de tráfico.

Fuente: pp. 22–25.

### OWASP Top 10:2025 según los apuntes

El material enumera: A01 control de acceso roto (IDOR, elevación, CORS, SSRF); A02 configuración de seguridad incorrecta; A03 fallos de cadena de suministro; A04 fallos criptográficos; A05 inyección (incluye XSS); A06 diseño inseguro; A07 fallos de autenticación; A08 fallos de integridad de software o datos; A09 fallos de logging y alertas; A10 manejo inadecuado de condiciones excepcionales. Las defensas destacan mínimo privilegio y denegar por defecto, hardening, inventario y verificación de dependencias/artefactos, criptografía adecuada, parametrización/codificación, requisitos y modelado de amenazas, MFA y sesiones seguras, firmas/integridad, registros protegidos y respuesta segura ante fallos (*fail-closed*). Fuente: pp. 26–38.

## Parte 03 — Servicios SOAP y REST

Los servicios web permiten comunicación entre sistemas heterogéneos; exponen datos y operaciones, por lo que afrontan MITM, inyección, acceso no autorizado y DoS. Fuente: `SDA_-_Tema_05__Parte_03__-_Apuntes.md`, p. 1.

**SOAP** es un protocolo de mensajes XML transportable, entre otros, por HTTP o SMTP. Su contrato WSDL describe operaciones, mensajes, tipos, *bindings* y *endpoint*. La autenticación puede usar Basic HTTP (Base64 no cifra; requiere HTTPS) o WS-Security, que admite UsernameToken, SAML, Kerberos y certificados. WS-Security también aporta *timestamps* contra repetición, firma digital/XML Signature para integridad y XML Encryption para cifrar cuerpo o secciones. Fuente: pp. 2–4.

**REST** es un estilo arquitectónico basado en recursos identificados por URI, representaciones como JSON/XML, interfaz uniforme mediante métodos HTTP y comunicación *stateless*. HATEOAS añade enlaces navegables en respuestas. El modelo Richardson describe niveles 0 (un endpoint y acciones), 1 (recursos/URI), 2 (métodos HTTP) y 3 (hipermedia; RESTful completo según los apuntes). Definir métodos permitidos y rechazar otros con 405. OAuth 2.0/OIDC y tokens ayudan a distribuir autenticación/autorización. Usar estados HTTP específicos: 401 identidad no autenticada; 403 usuario autenticado sin permiso; 404 recurso ausente. **Problem Details (RFC 9457)** normaliza errores con `type`, `title`, `status`, `detail`, `instance` y extensiones; ASP.NET Core y Spring (desde las versiones señaladas en el material) ofrecen soporte. Las API keys pueden identificar/limitar uso y facturación, pero no deben ser la única defensa de recursos sensibles; considerar 429. Fuente: pp. 4–12.

## Parte 04 — Seguridad en bases de datos

El cifrado en reposo puede aplicarse:

- **Por columna/campo:** protege datos seleccionados; eficiente, pero requiere adaptar consultas y administrar claves. TDE de Oracle ofrece cifrado transparente y claves maestras en wallet/Key Vault; se muestran `ENCRYPT` y `AES256`.
- **Toda la base/tablespace:** cobertura transparente a la aplicación; puede afectar rendimiento y complica pruebas/restauración; no protege frente a accesos directos autorizados a la base.
- **En aplicación:** cifra antes de persistir, puede proteger frente a acceso directo a la BD si las claves están separadas; aumenta complejidad, exige gestión de claves y dificulta búsquedas/ordenaciones. Ejemplo Java AES-GCM, IV aleatorio de 12 bytes almacenado con el texto cifrado, etiqueta de autenticación de 128 bits.

Fuente: `SDA_-_Tema_05__Parte_04__-_Apuntes.md`, pp. 1–7.

Aplicar **mínimo privilegio**: el usuario de aplicación no requiere privilegios administrativos y debe limitarse a tablas, funciones y operaciones necesarias; los desarrolladores tienen menos permisos en producción; administradores deben quedar sujetos a auditoría. Asignar permisos por roles, revisar roles/cuentas, desactivar cuentas inactivas, evitar cuentas compartidas y separar cuentas de aplicación y servicio. Fuente: pp. 8–9.

**SQL estático** está definido en el código y favorece caché/optimización; **SQL dinámico** se construye en ejecución y ofrece flexibilidad, pero eleva riesgo de inyección, mantenimiento, rendimiento y complejidad de permisos. Preferir consultas estáticas y parámetros, procedimientos almacenados u ORM (Entity Framework, Hibernate). Si es imprescindible dinámico, evitar concatenación y validar; los fragmentos de consulta recuperados de tablas también pueden ser alterados y ejecutarse. Fuente: pp. 10–16.

La infraestructura debe asegurar copias cifradas y restauraciones probadas, separar servidores de aplicación y BD, controlar acceso de red y físico, cifrar conexiones y almacenamiento, segregar redes, considerar clústeres/almacenamiento distribuido y monitorizar rendimiento, disponibilidad, accesos y cambios. Fuente: pp. 16–18.

## Parte 05 — Gestión segura de recursos

El control de CPU, memoria, disco y red protege la estabilidad y disponibilidad. El agotamiento puede ser accidental o malicioso (DoS/DDoS). El material organiza debilidades con CWE:

- **CWE-770:** asignación sin límites; limitar tamaño, conexiones, hilos y colas; ejemplo `ThreadPoolExecutor` con máximos y rechazos.
- **CWE-404:** recursos no liberados; fugas de conexiones/archivos agotan pools. Usar `finally`, Java *try-with-resources*/`AutoCloseable` o .NET `using`/`IDisposable`.
- **CWE-409:** amplificación de datos comprimidos; ejemplos ZIP bomb `42.zip` y XML Billion Laughs. Limitar tamaño/profundidad y deshabilitar DTD/entidades externas (`DtdProcessing.Prohibit`, `defusedxml`).
- **CWE-410:** pool insuficiente puede rechazar solicitudes; dimensionar y gestionar colas conforme a capacidad.

Fuente: `SDA_-_Tema_05__Parte_05__-_Apuntes.md`, pp. 1–7.

Un **buffer overflow** escribe más datos de los que caben, sobrescribe memoria y puede causar fallos, fuga de información o ejecución remota. Java, C# y Python suelen comprobar límites y gestionar memoria, pero el código nativo/interoperabilidad, punteros y referencias nulas siguen siendo riesgos. En C, `strcpy()` y `memcpy()` no verifican tamaños, por lo que el programador debe controlar límites. Fuente: pp. 7–9.

La concurrencia no coordinada puede producir **race conditions**, TOCTOU (estado cambia entre verificación y uso), deadlocks y bloqueos incorrectos. El ejemplo bancario muestra una carrera en lectura-modificación-escritura; `synchronized` se plantea como mitigación. Deadlock: espera cíclica entre recursos; CWE-667: liberación incorrecta de lock; `finally` y cierre automático corrigen ejemplo de log. CWE-412 advierte sobre locks externos accesibles; CWE-413, sobre bloqueo de recursos que no protege bien. Fuente: pp. 9–13.

## Conceptos que conviene distinguir

- Autenticación establece identidad; autorización concede acciones.
- OAuth 2.0 delega autorización; OIDC añade capa de autenticación; JWT es formato de token.
- Validación limita valores admisibles; saneamiento/escape transforma datos según contexto; parametrización separa datos e instrucciones.
- Cifrado protege confidencialidad y requiere clave; hash es función unidireccional; sal es pública/única por valor y pepper es secreto/global.
- SOAP es protocolo con contrato WSDL y WS-Security; REST es estilo con recursos, métodos HTTP y, en nivel 3, HATEOAS.
- SQL estático predefinido; SQL dinámico se construye en ejecución.

## Observaciones

El apartado de cifrado por columna describe TDE simultáneamente como cifrado de columnas y como cifrado de archivos de base de datos, y después distingue tablespace; se conserva esta presentación sin resolverla. En los fragmentos de SQL de ejemplo se mezclan dialectos (por ejemplo, el encabezado dice SQL Server y el DDL usa tipos `NUMBER`/`VARCHAR2` propios de otros entornos); conviene interpretarlos como ilustrativos. La entrada A10 del OWASP Top 10 aparece en una parte como “Mishandling of exception al conditions” y luego como “Mishandling of Exceptional Conditions”. Los apuntes nombran OWASP Top 10:2025; no se ha contrastado esa versión externamente. Fuente: partes 02, pp. 26–38; parte 04, pp. 2–3 y 10.
