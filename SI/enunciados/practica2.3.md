Práctica 2 — Tercera parte: Windows Server
como servicio centralizado de usuarios

Introducción

En esta práctica se llevará a cabo la instalación, configuración y puesta en
funcionamiento de Windows Server como controlador de dominio (AD/DC), con
el objetivo de centralizar la gestión de usuarios y grupos de los distintos equipos
Linux y Windows de la infraestructura.

El equipo WindowsServer actuará como servidor central, mientras que los
equipos LinuxClient, LinuxServer y WindowsClient funcionarán como
clientes del servicio. De esta forma, todos ellos podrán utilizar el controlador de
dominio para autenticar a sus usuarios.

Además, el controlador de dominio desempeñará la función de servidor DNS y
proporcionará los recursos compartidos necesarios para almacenar los directorios
personales (home directories) de los usuarios y los perfiles móviles de Windows.

Recordatorio de la topología de red

Para realizar la práctica, se utilizará la topología de red definida para la infraestructura del laboratorio:

Figure 1: Topología de red

El equipo WindowsServer asumirá el papel de servidor central de directorio,
mientras que LinuxClient, LinuxServer y WindowsClient actuarán como
clientes que consultarán la información almacenada en el controlador de dominio.

Antes de comenzar, compruebe que la configuración de red de los equipos se
corresponde con la topología indicada.

1. Configuración de WindowsServer como AD/DC y servidor DNS

Compruebe que el nombre del equipo es WindowsServer antes de comenzar con
la configuración.

1

---

1.1. Instalación de características y creación del dominio

En primer lugar, se instalarán las características necesarias para que Windows
Server pueda funcionar como controlador de dominio. También se incluirán las
herramientas de administración correspondientes.

Para realizar esta operación, se utilizará el siguiente comando de PowerShell:

Install-WindowsFeature

Consulte la ayuda del comando para identificar la característica que debe instalar
y los parámetros necesarios para completar la operación.

Una vez instaladas las herramientas, se procederá a crear un nuevo bosque de
Active Directory, siguiendo un proceso similar al aprovisionamiento realizado en
la práctica anterior.

Para ello, se utilizará el siguiente comando:

Install-ADDSForest

Configure el dominio con el nombre blue.local e indique que también se instale
el servicio DNS.

Una vez finalizado el proceso, compruebe que el servidor funciona correctamente
como controlador de dominio y que el servicio DNS está disponible.

1.2. Creación del directorio y del recurso compartido para los directorios personales

Se deberá crear en el servidor un directorio destinado a almacenar los directorios
personales de los usuarios:

C:\homes

Este directorio se compartirá mediante SMB con el nombre HOMES$.

Para crear el recurso compartido, se utilizará el siguiente comando:

New-SmbShare

Consulte la ayuda del comando para determinar los parámetros necesarios para
crear el recurso compartido con el nombre indicado y asociarlo al directorio
correspondiente.

Compruebe que el recurso compartido se ha creado correctamente y que los
clientes pueden acceder a él con los permisos adecuados.

1.3. Creación de unidades organizativas y usuarios

Se crearán dos unidades organizativas (Organizational Units u OU) en Active
Directory:

• usuarios, destinada a almacenar las cuentas de usuario.

2

---

• grupos, destinada a almacenar los grupos de la infraestructura.

Para crear las unidades organizativas, se utilizará el comando:

New-ADOrganizationalUnit

Será necesario disponer del módulo de Active Directory. Para importarlo, se
utilizará el siguiente comando:

Import-Module

Una vez creadas las unidades organizativas, compruebe que aparecen correctamente en el directorio mediante el comando:

Get-ADOrganizationalUnit

Utilice el filtro correspondiente para mostrar todas las unidades organizativas
del dominio.

A continuación, cree un nuevo usuario en la unidad organizativa usuarios
mediante el comando:

New-ADUser

La cuenta deberá tener los siguientes atributos:

• Name: dummyadmin4
• SamAccountName: dummyadmin4
• UserPrincipalName: dummyadmin4@blue.local
• Path: OU=usuarios,DC=blue,DC=local
• AccountPassword: (ConvertTo-SecureString “palangana2026.ABC” -
AsPlainText -Force).
• Enabled: $true

Configure también los atributos necesarios para que el directorio personal y el
perfil de usuario apunten a carpetas específicas dentro del recurso compartido
HOMES$.

Para el usuario dummyadmin4, se utilizarán las siguientes carpetas:

• Directorio personal: dummyadmin4
• Perfil de usuario: dummyadmin4_profile
• Unidad asignada al directorio personal: H:

Consulte la ayuda del comando New-ADUser para identificar los parámetros
correspondientes a cada uno de estos atributos.

Una vez creada la cuenta, compruebe que se ha añadido correctamente al
directorio mediante el comando:

Get-ADUser

Utilice el filtro correspondiente para mostrar todas las cuentas de usuario del
dominio y verifique que dummyadmin4 aparece con los atributos esperados.

3

---

2. Configuración de los clientes

Antes de integrar los equipos en el nuevo dominio, compruebe que todos utilizan
como servidor DNS el controlador de dominio Windows Server.

La resolución DNS es necesaria para que los clientes puedan localizar los servicios
de Active Directory y comunicarse correctamente con el controlador de dominio.

2.1. Configuración de los clientes Linux

Los equipos Linux ya están configurados para iniciar sesión utilizando el controlador de dominio anterior. Para adaptarlos a la nueva infraestructura, será
necesario actualizar la configuración de integración con el dominio para que
utilicen el servidor windowsserver.blue.local.

Para realizar esta operación, se utilizará la herramienta:

/sbin/adcli

Consulte la ayuda de la herramienta para identificar la operación y los parámetros
necesarios para actualizar la configuración de los clientes y utilizar el nuevo
controlador de dominio.

Una vez realizada la modificación, compruebe que es posible iniciar sesión desde
Linux con el usuario dummyadmin4.

Configuración del directorio personal  Aunque la autenticación funcione
correctamente, el directorio personal del usuario puede no montarse automáticamente. Para habilitar el montaje del recurso compartido durante el inicio de
sesión, se utilizarán los paquetes libpam-mount y cifs-utils.

La instalación se realizará mediante el gestor de paquetes de la distribución:

apt

A continuación, edite el archivo de configuración:

/etc/security/pam_mount.conf.xml

En la sección volumes, añada una entrada que permita montar el directorio
personal del usuario desde el recurso compartido del servidor.

La configuración deberá tener estos datos:

<volume
fstype="cifs"
server="windowsserver.blue.local"
path="homes$/%(USER)"
mountpoint="~"
options="vers=3.0"
/>

4

---

Por último, inicie sesión en Linux con el usuario dummyadmin4 y compruebe que
su directorio personal se monta correctamente.

Cree un archivo de prueba y verifique que se almacena en la carpeta correspondiente del servidor Windows Server. Compruebe también que el archivo sigue
disponible al acceder al mismo directorio desde otro equipo autorizado.

2.2. Configuración del cliente Windows

El equipo WindowsClient deberá incorporarse al dominio blue.local.

Para realizar esta operación, se utilizará el siguiente comando de PowerShell:

Add-Computer

Consulte la ayuda del comando para identificar los parámetros necesarios
para incorporar el equipo al dominio e indicar que el servidor de referencia
es windowsserver.blue.local.

Utilice el atributo -server para indicar que el servidor de dominio es windowsserver.blue.local.

Si la operación no funciona a lo mejor debe volver a un estado en el que no se
use un contolador de dominio para poder realizarla. Puede utilizar el comando:

remove-computer

Para quitar al equipo del dominio y posteriormente volver a añadirlo mediante
add-computer.

Una vez completada la operación, compruebe que el equipo se ha incorporado
correctamente al dominio. Si es necesario, reinícielo para aplicar los cambios.

Finalmente, inicie sesión con una cuenta del dominio y verifique que la autenticación se realiza correctamente.

Compruebe también que el usuario dispone de la configuración de directorio
personal en h:.

5
