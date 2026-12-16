Práctica 1 — Segunda parte

Configuración de sistemas Linux

1. Objetivos

En esta segunda parte de la práctica se llevará a cabo la configuración de varios
sistemas Linux con el objetivo de implementar y probar diferentes servicios de
administración de sistemas y red.

Se configurarán dos nuevas máquinas virtuales Linux:

• LinuxBackup: equipo destinado a actuar como servidor de backups y
recepción de logs.
• LinuxClient: equipo cliente desde el que se realizarán las diferentes
pruebas.

Además, se utilizará la máquina LinuxServer configurada en la primera parte
de la práctica.

Durante la práctica se trabajará con los siguientes servicios y tecnologías:

• Configuración de red mediante NAT y Host-Only.
• Gestión de usuarios.
• rsyslog para la centralización de logs.
• NFS para compartir directorios en red.
• Samba para compartir archivos.
• SSH mediante autenticación con claves y claves firmadas por una CA.
• EncFS para crear directorios cifrados.
• rdiff-backup para realizar copias de seguridad.
• ClamAV para analizar archivos y generar registros.

2. Configuración inicial de las máquinas Linux

Se crean dos nuevas máquinas virtuales Linux:

• LinuxBackup
• LinuxClient

Se utilizará el usuario común:

• Usuario: dummyadmin
• Contraseña: palangana2026.ABC

2.1. Configuración de red

Cada una de las máquinas deberá disponer de dos interfaces de red:

1. Interfaz NAT

1

---

• Permite que las máquinas tengan acceso a Internet.

2. Interfaz Host-Only

• Permite la comunicación entre las máquinas virtuales y el equipo
Host.

La máquina LinuxServer, utilizada en la práctica anterior, deberá disponer de
la misma configuración de red.

De esta forma, las máquinas podrán comunicarse entre ellas a través de la red
Host-Only, mientras que utilizarán la interfaz NAT para acceder a Internet.

3. Configuración del servidor LinuxBackup

La máquina LinuxBackup será utilizada como servidor de backups y como
servidor centralizado de logs.

3.1. Creación de usuarios

En LinuxBackup se crean los siguientes usuarios:

• alice
• bob
• trudy

Estos usuarios serán utilizados posteriormente para realizar las pruebas de acceso
mediante SSH y para trabajar con los directorios compartidos y cifrados.

4. Configuración de rsyslog

El servicio rsyslog se instalará en las tres máquinas:

• LinuxBackup
• LinuxClient
• LinuxServer

El objetivo principal será configurar LinuxBackup como servidor central
de logs, de manera que pueda recibir los registros generados por LinuxClient y
LinuxServer.

4.1. Configuración de LinuxBackup

En LinuxBackup se configurará rsyslog para recibir logs mediante TCP.

La configuración se dividirá en dos archivos dentro del directorio:

2

---

/etc/rsyslog.d/

Los archivos serán:

01-nombre.conf
02-nombre2.conf

4.1.1. Carga del módulo TCP

En el primer archivo se deberá cargar el módulo imtcp y configurar rsyslog para
escuchar en el puerto 513/TCP.

/etc/rsyslog.d/01-nombre.conf

La configuración deberá permitir la recepción de mensajes de log enviados desde
las máquinas cliente.

4.1.2. Almacenamiento de los logs

En el segundo archivo se definirá una regla utilizando un template para almacenar los logs recibidos de forma organizada.

La estructura de directorios será:

/var/log/remote/ip_remota/programa

Para construir esta estructura se podrán utilizar las siguientes variables de
rsyslog:

• %HOSTNAME%
• %PROGRAMNAME%
• %FROMHOST-IP%

De esta forma, los registros recibidos quedarán separados según la dirección IP
de la máquina que los envía y el programa que genera el log.

5. Configuración de NFS

En las máquinas LinuxClient y LinuxServer se configurará un recurso compartido mediante NFS.

El directorio compartido deberá estar disponible para las máquinas de la red
local correspondiente.

Para instalar el servidor NFS se utilizará:

apt install nfs-kernel-server

Una vez configurado el recurso compartido, deberá ser accesible desde los equipos
correspondientes.

3

---

5.1. Automontaje

El recurso NFS deberá configurarse para que se monte automáticamente.

Para ello se modificará el archivo:

/etc/fstab

En este archivo se añadirá la configuración necesaria para que el recurso compartido se monte automáticamente durante el arranque del sistema.

6. Configuración de Samba

Se configurará un recurso compartido mediante Samba.

El recurso deberá cumplir las siguientes condiciones:

• No requerirá credenciales para acceder.
• Los usuarios que accedan al recurso no podrán subir ni modificar archivos.
• El comportamiento será similar al recurso Samba utilizado para compartir
las ISOs durante la clase anterior.

El directorio que se compartirá será:

/smbshare/

El nombre del recurso Samba será:

SMBShare

Por tanto, los equipos de la red podrán acceder al recurso compartido de forma
anónima, disponiendo únicamente de permisos de lectura.

7. Configuración de SSH

Se configurará el servicio SSH para permitir el acceso a los usuarios mediante
diferentes mecanismos de autenticación.

7.1. Acceso mediante claves SSH

Los usuarios deberán poder acceder a los equipos utilizando claves SSH en lugar
de autenticarse mediante contraseña.

Para generar un par de claves se utilizará:

ssh-keygen

La clave pública del usuario deberá almacenarse en:

4

---

/home/nombre_usuario/.ssh/authorized_keys

Por ejemplo, para el usuario Alice:

/home/alice/.ssh/authorized_keys

De esta forma, Alice podrá autenticarse mediante su clave privada desde el
equipo cliente.

7.2. Acceso mediante claves firmadas

Además de la autenticación mediante claves SSH convencionales, se configurará el
acceso mediante claves SSH firmadas por una Autoridad de Certificación
(CA) común.

Para ello se utilizará nuevamente:

ssh-keygen

La configuración del servidor SSH se realizará mediante:

/etc/ssh/sshd_config

Los equipos deberán estar configurados para confiar en la misma CA, de forma
que puedan aceptar las claves de usuario que hayan sido firmadas por dicha
autoridad.

8. Configuración de EncFS

Se instalará EncFS tanto en:

• LinuxClient
• LinuxBackup

El objetivo será crear un directorio cifrado que pueda utilizarse para almacenar
información de forma segura.

8.1. Configuración en LinuxClient

En el equipo cliente se deberá crear un directorio cifrado dentro de la unidad
compartida mediante NFS.

El usuario utilizado será:

alice

El directorio cifrado se llamará:

Alice

5

---

La estructura deberá contar con:

• Un directorio almacenado en el recurso NFS que contenga los datos cifrados.
• Un directorio de montaje dentro del home del usuario Alice que permita
acceder a los archivos en texto plano.

Una vez creado y montado el sistema de archivos cifrado, se introducirá en él
algún archivo de texto para comprobar su funcionamiento.

9. Configuración de rdiff-backup

Se instalará rdiff-backup para realizar copias de seguridad.

El objetivo será probar la realización de un backup sobre el recurso NFS.

La copia de seguridad se realizará en:

nfsshare

y se utilizará la carpeta cifrada correspondiente a Alice como destino.

La prueba deberá comprobar que los archivos existentes en el directorio de Alice
pueden ser incluidos correctamente en la copia de seguridad.

10. Configuración de ClamAV

Por último, se instalará ClamAV, utilizado para la detección de malware y
virus.

Una vez instalado, se configurará el sistema para que los eventos y registros
generados por ClamAV sean recogidos por rsyslog.

El objetivo será que los logs generados por ClamAV puedan ser centralizados
junto con el resto de registros del sistema y enviados al servidor LinuxBackup.

De esta manera, LinuxBackup podrá centralizar los registros generados por los
diferentes servicios de las máquinas de la práctica.

11. Comprobaciones finales

Una vez terminada la configuración se deberán realizar diferentes comprobaciones
para verificar el correcto funcionamiento de los servicios.

Entre las pruebas a realizar se encuentran:

6

---

• Comprobar la conectividad entre LinuxBackup, LinuxClient y LinuxServer.
• Verificar el acceso a Internet mediante la interfaz NAT.
• Comprobar la comunicación mediante la interfaz Host-Only.
• Verificar la recepción y almacenamiento de logs mediante rsyslog.
• Comprobar el montaje automático del recurso NFS.
• Verificar el acceso al recurso Samba sin credenciales y con permisos única-
mente de lectura.
• Comprobar el acceso mediante claves SSH.
• Comprobar el acceso mediante claves SSH firmadas por la CA.
• Verificar el funcionamiento del directorio cifrado mediante EncFS.
• Comprobar la realización de una copia de seguridad mediante rdiff-backup.
• Verificar que los logs generados por ClamAV son recogidos por rsyslog.

Con estas comprobaciones se podrá verificar que todos los servicios y mecanismos
de administración configurados durante la práctica funcionan correctamente.

7
