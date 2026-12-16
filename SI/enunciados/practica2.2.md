Práctica 2 — Segunda parte: SAMBA como servicio de usuarios centralizado

Introducción

En esta práctica se llevará a cabo la instalación, configuración y puesta en funcionamiento de un servidor SAMBA, con el objetivo de centralizar la gestión de
usuarios y grupos de los diferentes equipos Linux y Windows de la infraestructura
(al menos, WindowsClient).

Hasta este momento, cada equipo dispone de sus propios usuarios y grupos
almacenados localmente. Este sistema presenta varios inconvenientes a medida
que aumenta el número de equipos, ya que es necesario crear y mantener las
cuentas de usuario de forma independiente en cada máquina.

Para resolver este problema, se utilizó OpenLDAP (Lightweight Directory Access Protocol) como servicio de directorio centralizado. El servidor
almacenaba la información de los usuarios y grupos, mientras que los equipos
cliente consultaban dicho servidor para realizar la autenticación y obtener la
información de las cuentas.

Sin embargo, esta configuración presentaba una limitación importante: únicamente permitía centralizar la autenticación de los equipos Linux de la infraestructura.

En esta segunda parte, se cambiará el esquema de autenticación a una arquitectura AD/DC, utilizando SAMBA como controlador de dominio
(DC).

El equipo LinuxBackup actuará como servidor, mientras que el resto de los
equipos Linux de la maqueta funcionarán como clientes del servicio. Además, se
incorporará el equipo WindowsClient al mismo dominio, de forma que tanto
los equipos Linux como los Windows puedan utilizar el servidor central para
autenticarse.

Recordatorio de la topología de red

Para realizar la práctica, se utilizará la topología de red definida para la infraestructura del laboratorio:

El equipo LinuxBackup asumirá el papel de servidor central de directorio,
mientras que LinuxClient y el resto de los equipos Linux actuarán como clientes
que consultarán la información almacenada en el servidor SAMBA.

Como principal novedad respecto a la configuración anterior, se integrará también
el equipo WindowsClient en esta infraestructura. De esta manera, el servidor
central proporcionará un punto común de autenticación para los usuarios de
ambos sistemas operativos.

1

---

Figure 1: Topología de red

Así, las cuentas de usuario dejarán de depender exclusivamente de la configuración
local de cada equipo y pasarán a gestionarse desde un único punto centralizado.

1. Configuración de un servidor SAMBA en LinuxBackup

1.1. Dar de baja el servidor anterior

En primer lugar, será necesario deshabilitar los servicios que proporcionaba hasta
ahora el equipo como servidor de carpetas remotas. Para ello, se detendrán los
servicios correspondientes y se revisarán las configuraciones de los clientes que
dependían de ellos.

Además de la configuración anterior de SAMBA, será necesario retirar los
servicios DNS y OpenLDAP, puesto que estas funcionalidades pasarán a ser
gestionadas por el nuevo servidor SAMBA.

No basta con detener los servicios: también debemos evitar que se inicien
automáticamente al arrancar el equipo. Para ello, podemos utilizar el siguiente
comando, sustituyendo servicio por el nombre correspondiente:

systemctl disable --now servicio

1.2.  Instalación del servicio SAMBA con autenticación utilizando
Kerberos

El primer paso consiste en preparar el equipo LinuxBackup para que funcione
como servidor de Active Directory (AD), utilizando Kerberos como mecanismo
de autenticación.

Para ello, instalaremos los paquetes necesarios para que SAMBA pueda actuar
como AD/DC, así como las herramientas de administración y los servicios
auxiliares necesarios. Es posible que algunos de estos paquetes ya estén instalados:

apt install samba-ad-dc samba-ad-provision
apt install samba-common-bin krb5-user dnsutils chrony

2

---

Recordemos que el servidor se llama linuxbackup.blue.local y que el dominio
al que pertenece es blue.local.

El aprovisionamiento permite inicializar las bases de datos y los elementos internos
necesarios para que el dominio de Active Directory funcione correctamente. Para
realizar este proceso, utilizaremos el siguiente comando:

samba-tool domain provision --use-rfc2307 --interactive

Durante el proceso interactivo, se solicitarán varios parámetros. Una configuración de ejemplo podría ser la siguiente:

Realm [BLUE.LOCAL]: BLUE.LOCAL
Domain [linuxsmb]: BLUE
Server Role (dc, member, standalone) [dc]: dc
DNS backend (SAMBA_INTERNAL, BIND9_FLATFILE, BIND9_DLZ, NONE)
[SAMBA_INTERNAL]: SAMBA_INTERNAL
DNS forwarder IP address (write 'none' to disable forwarding)
[192.168.57.10]: 8.8.8.8
Administrator password: patata2026.ABC
Retype password: patata2026:ABC

Este comando generará, entre otros archivos, una configuración de Kerberos
adaptada a los parámetros indicados. Para que el sistema pueda utilizarla,
copiaremos el archivo generado a la ubicación correspondiente:

cp /var/lib/samba/private/krb5.conf /etc/krb5.conf

A continuación, habilitaremos el servicio samba-ad-dc, que permitirá al equipo
actuar como controlador de dominio AD/DC.

También será necesario revisar la configuración de resolv.conf para que el
propio servidor utilice el servicio DNS que proporciona SAMBA. Asimismo,
eliminaremos de /etc/hosts las entradas de los equipos que se utilizaban en
la configuración anterior con dnsmasq, de modo que la resolución de nombres
quede centralizada en el nuevo servicio DNS.

Una vez realizada la configuración, comprobaremos que los registros DNS necesarios apuntan al controlador de dominio.

Por ejemplo, ejecutaremos:

host -t SRV _kerberos._udp.blue.local

El resultado esperado será similar al siguiente:

_kerberos._udp.blue.local has SRV record 0 100 88 linuxbackup.blue.local.

También comprobaremos el registro de LDAP:

host -t SRV _ldap._tcp.blue.local

El resultado debería ser similar a este:

3

---

_ldap._tcp.blue.local has SRV record 0 100 389 linuxbackup.blue.local

A continuación, verificaremos que el servicio de autenticación mediante Kerberos
funciona correctamente y que podemos obtener un ticket válido:

kinit administrator@BLUE.LOCAL

klist

Si la configuración es correcta, klist mostrará la información del ticket obtenido.

Para consultar los usuarios existentes en el dominio y comprobar la creación de
nuevas cuentas, utilizaremos la herramienta samba-tool:

samba-tool user list

samba-tool user create blablabla

Elegiremos un nombre de usuario para realizar las pruebas. Como mínimo,
deberá existir un usuario llamado dummyadmin3, que permita comprobar el
inicio de sesión en los equipos Linux y Windows a través del dominio.

Si necesitamos añadir un registro DNS para uno de los equipos de la infraestructura, podemos hacerlo mediante el siguiente comando de ejemplo:

samba-tool dns add 127.0.0.1 blue.local linuxclient A 192.168.56.101 -U Administrator

En este caso, se añadirá un registro de tipo A para linuxclient, asociado a la
dirección IP indicada.

2.  Configuración de cliente LINUX usando el servidor
SAMBA de LinuxBackup

En primer lugar, comprobaremos que el cliente Linux puede resolver correctamente los nombres necesarios para la autenticación a través del dominio.

Para ello, ejecutaremos los siguientes comandos:

host linuxbackup.blue.local
host -t SRV _ldap._tcp.blue.local

La configuración de Kerberos y del servicio de autenticación es similar a la que
se utilizó anteriormente con OpenLDAP, aunque en este caso se adapta a la
integración con Active Directory.

Comenzaremos instalando los paquetes necesarios para que SSSD pueda comunicarse con el dominio y gestionar la autenticación de los usuarios:

apt install sssd-ad sssd-tools libnss-sss libpam-sss adcli realmd krb5-user

A continuación, configuraremos el archivo sssd.conf. Su contenido será similar
al siguiente:

4

---

[sssd]
services = nss, pam
domains = blue.autentication.smb

[domain/blue.autentication.smb]
id_provider = ad
auth_provider = ad
access_provider = ad

ad_domain = blue.local
krb5_realm = BLUE.LOCAL

cache_credentials = true
use_fully_qualified_names = false
override_homedir = /home/%u
fallback_homedir = /home/%u
default_shell = /bin/bash

Una vez configurado correctamente sssd.conf, podremos incorporar la máquina
al dominio mediante el siguiente comando:

/sbin/adcli join --verbose --domain=blue.local
--domain-controller=192.168.57.10 --login-user=Administrator

Es importante prestar especial atención a los nombres del equipo y a la configuración DNS, ya que este servicio depende de que los nombres de dominio y las
direcciones configuradas coincidan correctamente.

Cuando hayamos completado la configuración, comprobaremos los siguientes
aspectos:

• Que el equipo puede obtener tickets Kerberos válidos.
• Que es posible iniciar sesión utilizando cuentas del dominio.
• Que se puede realizar un cambio de contraseña correctamente.

Si LinuxClient ya está configurado, podemos dejar para más adelante la
incorporación del resto de los equipos Linux al dominio. No obstante, debemos
recordar que también será necesario realizar este proceso en ellos.

3. Configuración de cliente Windows usando el servidor
SAMBA de LinuxBackup

Para realizar esta parte de la práctica, utilizaremos el equipo WindowsClient.

En primer lugar, configuraremos Windows para que utilice el servidor LinuxBackup como servidor DNS:

Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.57.10

5

---

Una vez aplicada la configuración, comprobaremos que los nombres y registros
DNS necesarios para localizar el dominio se resuelven correctamente.

A continuación, incorporaremos el equipo al dominio mediante PowerShell:

Add-Computer -DomainName "blue.local" -Credential $cred -Verbose

El comando utiliza la variable $cred para proporcionar las credenciales necesarias.
Para definirla manualmente y evitar que aparezca una ventana emergente de
autenticación, especialmente si estamos trabajando en modo texto o mediante
SSH, ejecutaremos previamente:

$user = Read-Host "Usuario del dominio"
$pass = Read-Host "Contraseña del dominio" -AsSecureString
$cred = New-Object System.Management.Automation.PSCredential($user, $pass)

Una vez incorporado el equipo al dominio, será necesario reiniciarlo para aplicar
los cambios:

Después del reinicio, el perfil de red de Windows puede cambiar a Domain. Por
este motivo, si accedemos al equipo mediante SSH, es recomendable comprobar
previamente las reglas del firewall y asegurarnos de que el acceso remoto sigue
permitido.

Si fuera necesario, podemos crear una regla como la siguiente, adaptando los
valores a nuestra configuración:

New-NetFirewallRule -DisplayName "Nombre" -Direction Inbound
-Protocol "PROTOCOLO" -LocalPort "PUERTO"
-Action Allow -Profile Domain
-RemoteAddress "RED"

Tras el reinicio, comprobaremos que seguimos pudiendo acceder al equipo mediante SSH utilizando las cuentas locales, según la configuración de acceso
establecida.

Para habilitar la administración remota mediante PowerShell, activaremos
PSRemoting con el siguiente comando:

Enable-PSRemoting -Force

Si queremos que el usuario dummyadmin3 pueda acceder mediante administración remota, tendremos que comprobar que dispone de los permisos necesarios
y añadirlo al grupo de usuarios de administración remota correspondiente.

Finalmente, podremos comprobar el funcionamiento de PowerShell Remoting
desde el propio equipo Windows:

Enter-PSSession -ComputerName localhost -Authentication Negotiate -Credential $cred

Recordemos que es necesario haber asignado previamente un valor a $cred.
De lo contrario, PowerShell solicitará las credenciales mediante una ventana

6

---

emergente, que podría no estar disponible si estamos conectados a través de
SSH.

4. Configuración de psremote en clientes Linux

En esta última parte, configuraremos los clientes Linux para que puedan establecer sesiones remotas de PowerShell con el equipo WindowsClient utilizando una
cuenta del dominio.

En primer lugar, instalaremos PowerShell en aquellos equipos en los que todavía
no esté disponible.

A continuación, iniciaremos la consola de PowerShell:

pwsh

Desde ella, instalaremos el módulo PSWSMan, necesario para habilitar la
compatibilidad con WS-Management y facilitar la autenticación en las conexiones
remotas con Windows:

Install-Module PSWSMan -Scope CurrentUser

Una vez instalado, importaremos el módulo y habilitaremos su configuración:

Import-Module PSWSMan
Enable-PSWSMan -Force

Por último, comprobaremos que podemos iniciar sesión de forma remota desde
los equipos Linux en WindowsClient, utilizando una cuenta del dominio.

Para ello, ejecutaremos:

Enter-PSSession -ComputerName WindowsClient.blue.local -Credential (Get-Credential)

Por ejemplo, durante la solicitud de credenciales, podremos introducir el usuario
de dominio dummyadmin3:

Enter-PSSession -ComputerName WindowsClient.blue.local -Credential (Get-Credential)

PowerShell credential request
Enter your credentials.
User: dummyadmin3@BLUE.LOCAL
Password for user dummyadmin3@BLUE.LOCAL: ********

Si la configuración es correcta y la cuenta dispone de los permisos necesarios, se
establecerá una sesión remota con WindowsClient.

Con esta última comprobación, habremos verificado el funcionamiento de la
autenticación centralizada y la posibilidad de administrar el equipo Windows
desde los clientes Linux mediante las credenciales del dominio.

7
