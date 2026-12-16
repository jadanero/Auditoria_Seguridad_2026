Práctica 3.4 – Endurecimiento de la seguridad en
la infraestructura: cortafuegos en hosts, autenticación en OpenVPN, usuarios señuelo y protección
de rsyslog

1. Introducción

En esta práctica se abordará el endurecimiento de la seguridad de la infraestructura empresarial virtualizada que se ha ido construyendo a lo largo de las sesiones
anteriores.

Hasta el momento se han desplegado y configurado diferentes servicios y mecanismos de seguridad. No obstante, algunas configuraciones requieren mejoras
adicionales para proporcionar un nivel de protección adecuado, mientras que
otras funcionalidades deben explorarse y complementarse para conseguir una
infraestructura más robusta.

El objetivo de esta práctica es revisar y reforzar la seguridad de los servicios
desplegados, aplicando mecanismos de autenticación, monitorización, protección
de las comunicaciones y filtrado del tráfico de red.

Se trabajará sobre los siguientes aspectos:

• Integración de OpenVPN con el sistema de autenticación local mediante
PAM.
• Registro centralizado de eventos relacionados con las conexiones VPN.
• Creación de usuarios señuelo (honeypot users) para detectar intentos de
acceso no autorizado.
• Protección de las comunicaciones de registro mediante mecanismos de
cifrado.
• Sustitución de servicios de transferencia de archivos que no proporcionan
garantías de autenticación y confidencialidad.
• Implementación de políticas de filtrado mediante cortafuegos locales en
todos los hosts.

Todas las modificaciones deberán integrarse en la infraestructura existente,
evitando introducir incompatibilidades con los servicios y configuraciones previamente desplegados.

2. Autenticación y registro de eventos en OpenVPN

2.1. Integración de OpenVPN con la autenticación del sistema mediante PAM

En el equipo LinuxRouter1 se encuentra desplegado un servidor OpenVPN
cuya autenticación se basa actualmente en el uso de certificados y claves.

En este apartado se modificará el mecanismo de autenticación de dicho servidor

1

---

para utilizar las cuentas de usuario locales del sistema Linux, delegando la
validación de credenciales en PAM (Pluggable Authentication Modules).

Se deberán investigar e implementar los mecanismos necesarios para que los
usuarios puedan autenticarse en la VPN mediante sus credenciales del sistema
operativo (nombre de usuario y contraseña).

La configuración deberá quedar operativa y permitir el establecimiento de conexiones VPN utilizando cuentas locales válidas, aplicando los controles de autenticación correspondientes.

Nota: Esta modificación deberá realizarse exclusivamente sobre LinuxRouter1.
El resto de los servidores OpenVPN mantendrán su configuración actual.

2.2. Registro de eventos de conexión y desconexión

Se ampliará la configuración de los servidores OpenVPN para registrar de forma
centralizada los eventos relacionados con el establecimiento y la finalización de
las conexiones de los usuarios.

Para ello, se configurarán los mecanismos de ejecución de scripts que proporciona
OpenVPN, de manera que se invoque un script tanto cuando un usuario establezca
una conexión como cuando la finalice.

El script deberá recopilar, como mínimo, la siguiente información:

• Fecha y hora del evento.
• Nombre del usuario autenticado.
• Dirección IP asignada al cliente dentro de la VPN.
• Dirección IP de origen desde la que se establece la conexión.
• Tipo de evento registrado: conexión o desconexión.

La información recopilada deberá enviarse mediante la utilidad logger al sistema
de registro centralizado de la infraestructura.

Esta funcionalidad deberá implementarse en los dos servidores OpenVPN existentes:

• LinuxRouter1.
• LinuxServer.

Se deberá comprobar que tanto los eventos de conexión como los de desconexión
quedan correctamente registrados en el servidor centralizado, independientemente
del servidor VPN utilizado.

3. Creación de usuarios señuelo (Honeypot Users)

En este apartado se implementarán mecanismos básicos de detección de intentos
de acceso no autorizado mediante la creación de usuarios señuelo.

Se deberán crear cuentas específicas en los sistemas Linux y Windows que puedan
ser identificadas como posibles objetivos por un atacante. Para ello, se utilizarán

2

---

nombres de usuario y contraseñas deliberadamente poco robustos, simulando
credenciales que podrían encontrarse en una infraestructura vulnerable.

Estos usuarios deberán estar configurados de manera que:

• Los intentos de autenticación puedan llegar a producirse no tienen que ser
registrados por los mecanismos de auditoría del sistema.
• No se permita el acceso efectivo al sistema mediante dichas cuentas.
• Cualquier intento de autenticación satisfactorio a nivel de credenciales,
debe quedar reflejado en los registros correspondientes.
• Se pueda identificar claramente que el intento de acceso se ha realizado
utilizando una de las cuentas señuelo.
• Se idenfique la dirección IP desde la que se ha realizado la conexión y la
cuenta señuelo vulnerada.

La configuración deberá contemplar los servicios SSH de los equipos Linux y
Windows que formen parte de la infraestructura.

El propósito de este mecanismo es disponer de cuentas de monitorización que
permitan detectar y analizar posibles intentos de acceso indebido, sin proporcionar
al atacante acceso real a los sistemas.

Importante: Se deberá prestar especial atención a la diferencia entre permitir
que el mecanismo de autenticación valide unas credenciales y conceder posteriormente una sesión interactiva. El usuario señuelo nunca deberá disponer de
acceso efectivo al sistema.

4. Protección de las comunicaciones de rsyslog

Actualmente, la infraestructura dispone de un sistema de centralización de
registros que permite enviar eventos desde los distintos equipos hacia un servidor
central.

Sin embargo, las comunicaciones utilizadas para transportar estos registros no
proporcionan, en su configuración actual, garantías suficientes de confidencialidad
ni protección frente a la interceptación del tráfico.

En este apartado se deberá reforzar la seguridad del servicio de registro centralizado, configurando mecanismos que permitan proteger las comunicaciones entre
los equipos emisores y el servidor receptor.

El objetivo es que el servidor central acepte únicamente conexiones de registro
que utilicen un canal de comunicación seguro y cifrado, tanto desde los sistemas
Linux como desde los sistemas Windows que participen en la infraestructura.

Se deberán realizar las modificaciones necesarias en los clientes y en el servidor
para garantizar la compatibilidad entre ambos extremos y evitar que los registros
puedan transmitirse en texto claro.

Una vez completada la configuración, se deberá verificar que:

3

---

• Los equipos Linux pueden seguir enviando registros al servidor centralizado.
• Los equipos Windows pueden seguir enviando registros al servidor central-
izado.
• Las comunicaciones utilizan mecanismos de cifrado y autenticación ade-
cuados.
• El servidor central no acepta conexiones de registro mediante los mecanis-
mos de transporte inseguros que se hayan sustituido.

5. Sustitución del servicio NFS para el almacenamiento de
copias de seguridad

Durante el desarrollo de las prácticas anteriores se ha utilizado NFS como
mecanismo para compartir almacenamiento entre los diferentes equipos de la
infraestructura.

No obstante, NFS, en su configuración habitual, no proporciona por sí mismo
garantías suficientes de autenticación y protección de las comunicaciones. El
acceso a los recursos compartidos puede depender fundamentalmente de la
configuración de red y de los permisos establecidos en los sistemas implicados.

En este apartado se deberá revisar el uso que se está haciendo de NFS, prestando
especial atención a los sistemas que almacenan copias de seguridad en los recursos
compartidos.

Si existen procesos de copia de seguridad que utilizan actualmente NFS, deberán migrarse a una alternativa que proporcione mecanismos adecuados de
autenticación y protección de las comunicaciones.

La solución elegida deberá permitir mantener la funcionalidad de las copias de
seguridad, garantizando que el acceso al almacenamiento esté restringido a los
sistemas y usuarios autorizados.

Se deberá documentar la solución adoptada, justificando su elección desde
el punto de vista de la seguridad, y comprobar que los procesos de copia y
recuperación continúan funcionando correctamente.

6. Implementación de cortafuegos locales en los hosts

Hasta el momento, la seguridad perimetral de la infraestructura se ha gestionado
mediante los mecanismos de filtrado configurados en los dispositivos de red
correspondientes.

Sin embargo, la protección de una infraestructura no debe depender exclusivamente de los cortafuegos perimetrales. Cada equipo debe disponer de sus
propias políticas de filtrado, limitando las comunicaciones a aquellas que sean
estrictamente necesarias para su funcionamiento.

En este apartado se deberán configurar cortafuegos locales en todos los hosts
de la infraestructura, tanto Linux como Windows.

4

---

Las políticas implementadas deberán aplicar el principio de mínimo privilegio
a las comunicaciones de red, permitiendo únicamente el tráfico necesario en
función de los servicios que proporciona cada equipo y de los sistemas que deben
acceder a ellos.

Para ello, se deberán tener en cuenta los siguientes aspectos:

• Identificar los servicios que ofrece cada host y los equipos autorizados a
utilizarlos.
• Determinar las comunicaciones entrantes y salientes necesarias para el
funcionamiento de cada servicio.
• Restringir el tráfico de red que no esté expresamente justificado.
• Evitar que los hosts acepten conexiones procedentes de equipos que no
deban utilizar sus servicios.
• Garantizar que las políticas de filtrado no interfieran con el funcionamiento
de los servicios legítimos de la infraestructura.

6.1. Consideraciones específicas para iptables

En los sistemas Linux donde se utilice iptables, las reglas deberán configurarse
sin recurrir al seguimiento de estado de las conexiones (connection tracking o
conntrack).

En su lugar, se utilizará el filtrado básico de paquetes, prestando especial atención
a las banderas TCP (TCP flags) para distinguir el sentido y la naturaleza de las
conexiones.

Se deberán diseñar las reglas necesarias para permitir el establecimiento de
conexiones TCP únicamente en la dirección correspondiente, evitando que un
equipo pueda aceptar conexiones iniciadas desde sistemas no autorizados.

Por tanto, será necesario analizar el comportamiento de los paquetes TCP durante
el establecimiento y la finalización de las conexiones, utilizando adecuadamente
las banderas SYN, ACK, RST y FIN.

Las reglas deberán contemplar tanto los servicios ofrecidos por cada equipo como
las comunicaciones que estos necesitan iniciar hacia otros sistemas.

6.2. Validación de las políticas de filtrado

Una vez configurados los cortafuegos locales, se deberá comprobar que las
políticas implementadas cumplen los requisitos establecidos.

Se realizarán pruebas desde diferentes equipos de la infraestructura para verificar
que:

• Los servicios autorizados siguen siendo accesibles.
• Las conexiones procedentes de equipos no autorizados son bloqueadas.
• Los hosts únicamente aceptan las comunicaciones previstas en su política
de seguridad.

5

---

• Las comunicaciones legítimas iniciadas por los propios equipos continúan
funcionando correctamente.
• No existen reglas innecesarias que permitan tráfico adicional al requerido.

7. Verificación y validación final

Una vez completados todos los apartados de la práctica, se deberá realizar
una batería de pruebas que permita verificar el correcto funcionamiento de las
configuraciones implementadas.

No será suficiente con comprobar que los servicios se encuentran activos: será
necesario demostrar que los mecanismos de seguridad funcionan de acuerdo con
los objetivos establecidos.

Se deberán realizar, como mínimo, las siguientes comprobaciones:

1. OpenVPN: verificar la autenticación mediante usuarios y contraseñas
locales en LinuxRouter1.
2. Registro de eventos: comprobar que los eventos de conexión y desconex-
ión de ambos servidores OpenVPN llegan correctamente al sistema de logs
centralizado y contienen toda la información solicitada.
3. Usuarios señuelo: realizar intentos de autenticación mediante las cuentas
creadas y verificar que quedan registrados sin permitir el acceso efectivo al
sistema.
4. Rsyslog: comprobar que las comunicaciones de registro se realizan me-
diante un canal seguro y que no se aceptan conexiones mediante los
mecanismos inseguros sustituidos.
5. Almacenamiento de copias de seguridad: verificar que la solución
alternativa a NFS permite realizar y recuperar copias de seguridad correc-
tamente.
6. Cortafuegos locales: comprobar que las comunicaciones autorizadas
funcionan y que el tráfico no permitido queda bloqueado según las políticas
definidas.

Se deberán documentar las pruebas realizadas, indicando los procedimientos
utilizados, los resultados obtenidos y las evidencias que permitan verificar el
cumplimiento de los requisitos.

Asimismo, cualquier modificación que afecte a la arquitectura o a la configuración
de los servicios existentes deberá quedar documentada.

El resultado final deberá ser una infraestructura funcional en la que se
hayan reforzado los mecanismos de autenticación, monitorización, protección de las comunicaciones y filtrado de tráfico, aplicando criterios
de seguridad en profundidad y mínimo privilegio.

6
