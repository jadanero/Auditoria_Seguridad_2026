Práctica 3.3 – Configuración y securización de la
red mediante iptables y OpenVPN

1. Introducción

En esta práctica se trabajará con diferentes herramientas de administración y
seguridad de redes, concretamente iptables, SSH, socat y OpenVPN, con
el objetivo de implementar mecanismos de acceso remoto seguro, establecer
túneles de comunicación y controlar el tráfico entre las distintas redes de la
infraestructura de la empresa.

A lo largo de la práctica se configurarán diferentes servidores VPN, se establecerán
reglas de filtrado mediante cortafuegos y se limitará el acceso a los recursos de
la red en función del tipo de usuario y de sus permisos.

2.  Configuración de dos servidores OpenVPN en LinuxRouter1

En primer lugar, se configurarán en el equipo LinuxRouter1 dos servicios
OpenVPN, cada uno escuchando en un puerto diferente, a elección del administrador.

Cada servidor VPN proporcionará acceso a una red independiente:

• Red 192.168.58.0/24: destinada a usuarios considerados de confianza.
• Red 192.168.59.0/24: destinada a usuarios cuyo nivel de confianza
todavía no está determinado.

Estas dos redes simularán conexiones de usuarios externos que acceden a la
infraestructura de la empresa a través de Internet. Su utilización y las diferencias
de acceso entre ambas se desarrollarán en una práctica posterior.

La configuración de los servidores VPN deberá cumplir los siguientes requisitos:

• Utilizar una infraestructura de certificados basada en una Autoridad de
Certificación (CA).
• Exigir que los clientes dispongan de certificados firmados por una CA
válida para poder establecer la conexión.
• Asignar automáticamente direcciones IP a los clientes dentro del rango
correspondiente a cada red VPN.
• Implementar una configuración de tipo Road Warrior, que permita a los
usuarios conectarse de forma remota desde diferentes ubicaciones.

Una vez finalizada la configuración, se realizarán las pruebas necesarias para
comprobar que los clientes pueden conectarse correctamente a ambas VPN,
reciben una dirección IP del rango correspondiente y pueden comunicarse con los
equipos de la infraestructura de red, de acuerdo con las restricciones de acceso
establecidas.

1

---

3. Publicación de los servicios VPN mediante socat

A continuación, se configurará el ordenador host para que actúe como intermediario entre los clientes externos y los servicios VPN instalados en LinuxRouter1.

Para ello, será necesario instalar socat en el ordenador host y utilizarlo para
crear dos túneles de comunicación que redirijan las conexiones entrantes hacia
los correspondientes puertos de los servidores OpenVPN.

Los puertos que deberán quedar disponibles en el host serán:

• Puerto 42000: redirección hacia el primer servidor OpenVPN de Lin-
uxRouter1.
• Puerto 42001: redirección hacia el segundo servidor OpenVPN de Lin-
uxRouter1.

De esta manera, los clientes podrán establecer conexiones VPN utilizando la
dirección IP del ordenador host y los puertos indicados, sin necesidad de acceder
directamente a la dirección IP de LinuxRouter1.

Es importante tener en cuenta que OpenVPN dispone de sus propios mecanismos
de autenticación y cifrado. Por tanto, socat únicamente realizará la redirección
del tráfico, sin intervenir en el proceso de autenticación ni en la seguridad del
túnel VPN.

4. Configuración de los cortafuegos mediante iptables

En este apartado se utilizará iptables para establecer políticas de filtrado que
limiten las comunicaciones entre las distintas redes de la infraestructura.

El objetivo principal será restringir el acceso de los clientes conectados a las VPN
de LinuxRouter1, permitiéndoles acceder únicamente a los servicios autorizados.

En concreto, se deberán aplicar las siguientes restricciones:

4.1. Restricciones de acceso desde las VPN

Los equipos conectados a cualquiera de las dos redes VPN de LinuxRouter1
(192.168.58.0/24 y 192.168.59.0/24) únicamente podrán acceder al servidor
web de LinuxRouter,  utilizando  el puerto correspondiente  al  servicio
HTTP/HTTPS.

Se deberá impedir cualquier otra comunicación desde estas redes hacia el resto
de equipos y servicios de la infraestructura.

4.2. Restricciones sobre la red de empleados

La red 192.168.57.0/24 deberá quedar protegida mediante las siguientes reglas:

• Los equipos pertenecientes a la propia red podrán comunicarse entre sí.

2

---

• Los equipos de la red 192.168.56.0/24 podrán acceder a los equipos de
esta red, con la excepción de LinuxServer.
• LinuxServer únicamente podrá realizar las comunicaciones estrictamente
necesarias para permitir la autenticación de los usuarios contra el servicio
Active Directory (AD).

Estas restricciones deberán implementarse mediante reglas de iptables en los
routers correspondientes, garantizando que únicamente se permita el tráfico
necesario y que el resto de conexiones quede bloqueado.

5. Configuración de un nuevo servidor OpenVPN en LinuxServer

En este apartado se configurará un tercer servidor OpenVPN, esta vez en el
equipo LinuxServer, con el objetivo de proporcionar un acceso remoto más
amplio y controlado a los equipos de la red de empleados.

Este nuevo  servicio VPN  utilizará una red independiente,  por ejemplo,
192.168.60.0/24, aunque se podrá seleccionar otro rango que no entre en
conflicto con las redes existentes.

Los usuarios que se conecten a esta VPN deberán poder acceder mediante el
protocolo SSH a los ordenadores de empleados de la red 192.168.56.0/24.

A diferencia de las VPN configuradas anteriormente en LinuxRouter1, cuyos
usuarios únicamente tendrán acceso al servidor web, esta nueva VPN permitirá
establecer conexiones SSH con los equipos de empleados, siempre dentro de las
restricciones de seguridad definidas.

Esta VPN estará destinada a usuarios que accedan inicialmente a la infraestructura a través de cualquiera de las dos VPN de LinuxRouter1 y necesiten disponer
de permisos adicionales para administrar o acceder remotamente a los equipos
de la red de empleados.

Para garantizar la seguridad del acceso, se deberán cumplir los siguientes requisitos:

• Configurar OpenVPN para que asigne direcciones IP a los clientes dentro
de la nueva red VPN.
• Utilizar certificados digitales firmados por una Autoridad de Certificación
(CA) válida para autenticar a los clientes.
• Configurar el enrutamiento necesario para permitir la comunicación entre
la nueva red VPN y la red de empleados.
• Establecer las reglas de iptables necesarias para permitir las conexiones
SSH hacia los equipos autorizados de la red 192.168.56.0/24.
• Mantener las restricciones de acceso existentes, evitando que esta nueva
VPN proporcione permisos adicionales sobre otros servicios o redes no
autorizados.

3

---

6. Verificación y pruebas de funcionamiento

Una vez completadas todas las configuraciones, se deberán realizar las pruebas
necesarias para comprobar que los servicios funcionan correctamente y que las
políticas de seguridad se aplican según lo previsto.

Se deberán verificar, como mínimo, los siguientes aspectos:

1. Los dos servidores OpenVPN de LinuxRouter1 están correctamente config-
urados y permiten establecer conexiones independientes.
2. Los clientes VPN reciben direcciones IP dentro del rango correspondiente
a cada red.
3. Los clientes pueden conectarse a los servidores VPN utilizando la dirección
IP del ordenador host y los puertos 42000 y 42001.
4. Los certificados digitales son necesarios para establecer las conexiones
VPN.
5. Los usuarios conectados a las VPN de LinuxRouter1 únicamente pueden
acceder al servidor web autorizado.
6. Las reglas de iptables impiden las comunicaciones no permitidas entre las
distintas redes.
7. LinuxServer puede realizar las comunicaciones necesarias para autenticar
a los usuarios contra Active Directory.
8. Los clientes conectados a la nueva VPN de LinuxServer pueden establecer
conexiones SSH con los equipos autorizados de la red 192.168.56.0/24.
9. El resto de comunicaciones no autorizadas quedan correctamente blo-
queadas.

Finalmente, se documentarán las configuraciones realizadas y los resultados
obtenidos en las diferentes pruebas, aportando las evidencias necesarias para
demostrar que la infraestructura cumple con los requisitos de conectividad y
seguridad establecidos en la práctica.

4
