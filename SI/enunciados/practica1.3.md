Práctica 1 — Tercera parte

1. Distribución de red

En esta tercera parte de la práctica se configurará una infraestructura de red
basada en una Screened NET, separando los equipos expuestos o destinados a
los usuarios de los servidores internos.

La topología de red será la siguiente:

Figure 1: Imagen de la red

La infraestructura estará formada por dos redes Host-Only, de manera que
los equipos estarán distribuidos entre ambas redes y se utilizarán dos máquinas
Linux adicionales como routers para permitir la comunicación entre las redes y
el acceso a Internet.

1.1. Redes Host-Only

Se deberán crear un total de dos redes Host-Only:

• Host-Only 0: 192.168.56.0/24
• Host-Only 1: 192.168.57.0/24

Los equipos se distribuirán de la siguiente manera.

Equipos conectados a Host-Only 0

• LinuxClient
• WindowsClient
• LinuxServer
• LinuxRouter2
• LinuxRouter1

Equipos conectados a Host-Only 1

• LinuxBackup
• WindowsServer
• LinuxRouter2

1

---

1.2. Routers

Se crearán dos máquinas Linux adicionales que actuarán como routers.

LinuxRouter2  LinuxRouter2 permitirá la comunicación entre las redes HostOnly 0 y Host-Only 1.

Sus direcciones IP serán:

• Host-Only 0: 192.168.56.253
• Host-Only 1: 192.168.57.254

LinuxRouter1  LinuxRouter1 permitirá la comunicación entre la red HostOnly 0 y la interfaz conectada a la red NAT de VirtualBox.

Además, deberá configurarse para realizar NAT (Network Address Translation), permitiendo que todos los equipos de la infraestructura puedan acceder a
Internet.

1.3. Direccionamiento IP

Todos los equipos deberán utilizar una dirección IP fija o estática.

La distribución será la siguiente:

Equipo                       Dirección IP

LinuxBackup               192.168.57.10
WindowsServer             192.168.57.11
LinuxServer                192.168.56.10
LinuxClient                192.168.56.101
WindowsClient             192.168.56.102
LinuxRouter2 (Host-Only 0)  192.168.56.253
LinuxRouter2 (Host-Only 1)  192.168.57.254

Todos los equipos deberán estar correctamente configurados para utilizar como
puerta de enlace el router correspondiente.

1.4. Acceso a Internet mediante NAT

Desde todos los equipos de la infraestructura deberá ser posible acceder a Internet
utilizando la configuración de red implementada.

Para ello, se deberá configurar LinuxRouter1 para realizar NAT mediante
iptables:

iptables -t nat -A POSTROUTING -o "interfaz" -j MASQUERADE

2

---

En "interfaz" se deberá indicar la interfaz de red de LinuxRouter1 que esté
conectada a la red NAT de VirtualBox.

También será necesario habilitar el reenvío de paquetes IP (IP forwarding)
en LinuxRouter1 para permitir el encaminamiento entre las distintas interfaces.

1.5. Reconfiguración de servicios

Una vez modificada la infraestructura de red, será necesario revisar y reconfigurar
los servicios instalados en las diferentes máquinas para adaptarlos al nuevo
direccionamiento.

Por ejemplo, el servicio rsyslog ya no estará necesariamente en la misma red o
utilizará las mismas direcciones IP. Será necesario modificar la configuración de
los clientes para que envíen los registros al servidor de logs utilizando su nueva
dirección IP.

2. Configuración de los sistemas Windows

2.1. OpenSSH

Las máquinas Windows deberán estar configuradas para aceptar conexiones
mediante SSH, tal y como se realizó en la primera parte de la práctica.

En los sistemas Windows deberá existir un usuario denominado:

dummyadmin

Este usuario deberá:

• Tener privilegios de administrador.
• Permitir el acceso mediante SSH.

Además, se deberá configurar la autenticación mediante clave pública SSH.

Como mínimo, desde la máquina host deberá ser posible conectarse mediante
SSH a:

• LinuxClient
• WindowsClient
• LinuxServer
• WindowsServer
• LinuxBackup
• LinuxRouter1
• LinuxRouter2

La misma clave pública del usuario si deberá permitir el acceso al usuario
dummyadmin de las máquinas Windows y al usuario administrador de los sistemas Windows correspondientes.

3

---

3. Envío de logs desde Windows

El equipo WindowsServer deberá configurarse para enviar los registros de
eventos del sistema al servidor centralizado de logs.

Para ello, se instalará el programa libre NXLog Community Edition.

Se recomienda realizar la instalación desde la línea de comandos utilizando el
instalador en modo quiet/silencioso.

Una vez instalado, se deberá revisar y modificar su archivo de configuración:

C:\Program Files\nxlog\conf\nxlog.conf

La configuración deberá permitir que los eventos registrados por Windows sean
enviados correctamente al servidor de eventos.

Como mínimo,  esta  configuración deberá quedar funcionando en WindowsServer.

4. Servicio de actualizaciones mediante línea de
comandos

Se deberá instalar y configurar en los sistemas Windows el servicio necesario
para poder gestionar las actualizaciones desde una terminal.

Una vez instalado, se deberá comprobar que es posible realizar las actualizaciones
mediante una conexión SSH utilizando:

install-windowsupdate -acceptAll

Posteriormente, se deberá ejecutar el mismo comando desde una terminal local
de PowerShell y comprobar su funcionamiento.

4.1. Tarea programada para las actualizaciones

Se deberá estudiar y configurar una tarea programada que permita ejecutar el
servicio de actualización bajo demanda.

La tarea deberá estar configurada de forma que no se ejecute periódicamente,
sino que pueda iniciarse manualmente desde una conexión SSH mediante el
parámetro:

/run

Para realizar esta configuración se utilizará:

4

---

schtask.exe

Servidores

En los equipos destinados a funcionar como servidores, las actualizaciones
deberán configurarse para que no se ejecuten de forma periódica, sino que
se realicen únicamente de manera manual.

Equipos de usuarios

En los equipos destinados a los usuarios, se deberá crear una tarea programada
que ejecute el proceso de actualización automáticamente a una hora determinada,
con una frecuencia de al menos una vez por semana.

5. Instalación y configuración de IIS

Se deberá instalar y configurar IIS (Internet Information Services) en el
servidor Windows para proporcionar un servicio web.

La instalación deberá incluir:

• El servicio IIS.
• El servicio Web-CGI.

La instalación se realizará utilizando:

Windows-InstallFeature

5.1. Instalación de PHP

Se deberá descargar la versión de PHP para Windows desde el siguiente recurso:

https://downloads.php.net/~windows/releases/archives/php-8.5.10-nts-Win32-vs17-x64.zip

Una vez descargado, se descomprimirá PHP en una ubicación adecuada del
sistema.

A continuación, mediante AppCmd u otra herramienta equivalente de configuración de IIS, se deberá configurar:

1. La ruta al ejecutable php-cgi.exe dentro de la configuración FastCGI.
2. Los handlers necesarios para procesar archivos con extensión .php.
3. El módulo utilizado deberá ser:

FastCgiModule

4. El parámetro scriptProcessor deberá apuntar a la ruta del ejecutable:

php-cgi.exe

5

---

5.2. Resolución de errores 500

Si al procesar archivos PHP se obtiene un error HTTP 500, se deberán
comprobar los permisos de acceso al directorio donde se haya instalado PHP.

En particular, se deberán revisar los permisos del grupo:

IIS_IUSRS

Este grupo deberá disponer de los permisos necesarios para acceder a los archivos
utilizados por PHP y ejecutar:

php-cgi.exe

Los permisos podrán configurarse mediante:

icacls.exe

6. Publicación de la página web

En el servidor Samba remoto, disponible en:

10.6.24.100

se encuentra el archivo:

web.zip

Este archivo contiene una aplicación web que deberá ser desplegada tanto en:

• El servidor web Linux.
• El servidor web Windows/IIS.

Una vez desplegada la aplicación, se deberá comprobar desde un navegador que
ambos servidores web son accesibles y funcionan correctamente.

Para realizar las pruebas de acceso podrá utilizarse el ordenador de la red:

10.6.24.X

como equipo pivote, permitiendo acceder a los servidores desde el visor web del
laboratorio o desde el ordenador portátil.

7. Configuración de PHP en Windows

En el servidor Windows se deberá configurar el archivo php.ini para controlar
la visualización y el registro de errores de PHP.

El contenido deberá quedar configurado de la siguiente manera:

6

---

[PHP]
display_errors = Off
log_errors = On
error_log = "c:\windows\temp\php_errors.log"

Con esta configuración:

• Los errores de PHP no se mostrarán directamente al usuario.
• Los errores se registrarán en un archivo de log.
• El archivo de registro será:

C:\Windows\Temp\php_errors.log

Finalmente, se deberá comprobar que la aplicación web funciona correctamente
en ambos servidores y que los errores de PHP se registran en el archivo indicado.

7
