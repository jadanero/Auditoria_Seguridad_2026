Práctica 2 — Cuarta parte: Configuración del
sistema utilizando el AD de Windows

Introducción

En esta parte de la práctica se completará la configuración de los equipos de
la infraestructura del laboratorio para que trabajen de forma integrada con el
Directorio Activo (AD) de Windows.

Se configurarán los usuarios y los grupos del dominio, así como la gestión de
contraseñas. También se retomarán las tareas relacionadas con los servicios de
copias de seguridad que quedaron pendientes en prácticas anteriores. Por último,
se centralizarán los registros (logs) de los equipos en el servidor LinuxBackup.

Seguid las indicaciones de cada apartado y comprobad que la configuración
funciona antes de continuar con el siguiente.

Recordatorio de la topología de red

Para realizar la práctica, se utilizará la topología de red definida para la infraestructura del laboratorio:

Figure 1: Topología de red

Recordad que el equipo WindowsServer ya desempeña la función de servidor
central de directorio. Por tanto, el resto de los equipos de la infraestructura
deberán configurarse para trabajar con este servidor:

• LinuxClient
• LinuxServer
• LinuxBackup
• WindowsClient
• LinuxRouter1
• LinuxRouter2

1

---

1. Expansión del disco duro

El disco duro de la máquina Host se ha ampliado en 20 GB. Debéis aprovechar
el espacio adicional para ampliar el almacenamiento disponible en el sistema.

Comprobad primero cómo están distribuidos los discos y las particiones. Después,
realizad las operaciones necesarias para ampliar la partición y el sistema de
archivos, según corresponda a la configuración de vuestra máquina.

Comandos útiles para la operación:

df
fdisk
growpart
resize2fs

Al terminar, el disco duro debería tener una capacidad total de 146G. Verificad
que el sistema reconoce correctamente el espacio ampliado.

2. Unificación de estaciones

2.1. Incorporación al AD y gestión de contraseñas con pass

Todos los equipos de la infraestructura deberán estar incorporados al dominio
de Windows y configurados para trabajar con el Directorio Activo.

En el equipo Host, al que se accede con el usuario si, instalad la aplicación
pass, que se utilizará para almacenar y gestionar las contraseñas de los equipos.

Como  contraseña  para  proteger  el  almacén  de  pass,  utilizad palangana2026.ABC. Esta contraseña debe utilizarse únicamente para proteger
dicho almacén: no la reutilicéis para ninguna cuenta ni para ningún otro servicio.

Aprended a utilizar pass para generar contraseñas seguras y almacenarlas. Todas
las contraseñas de los equipos deberán quedar guardadas en este almacén.

Organizad las entradas de forma que se pueda identificar a qué equipo corresponde cada contraseña. Al mismo tiempo, evitad incluir nombres de usuario
en los nombres de las entradas si eso puede revelar información innecesaria.
La información guardada debe permitir recuperar tanto el usuario como su
contraseña cuando sea necesario.

2.2. Creación de usuarios y grupos

En cada equipo, cread una cuenta local con privilegios de administrador para
poder acceder al sistema y realizar tareas de mantenimiento en caso de que haya
problemas con el AD. Esta cuenta deberá llamarse localdummyadmin.

Asignad a cada una de estas cuentas una contraseña distinta y segura, generada
con pass. Guardad las credenciales en el almacén de contraseñas siguiendo las
indicaciones del apartado anterior.

2

---

Además, el usuario dummyadmin, con privilegios de administrador, deberá
almacenarse en el AD. Eliminad el resto de los usuarios que se hubieran creado
anteriormente y que ya no deban mantenerse, teniendo cuidado de no eliminar
las cuentas necesarias para la administración local de los equipos.

En el AD, cread los siguientes cuatro grupos:

• Developers
• Employees
• BackupAdmins
• NetAdmins

A continuación, cread los usuarios indicados y asignad cada uno al grupo que
corresponda:

• dev1 a dev4: cuatro usuarios de tipo desarrollador.
• emp1 a emp4: cuatro usuarios de tipo empleado.
• bak1 a bak2: dos usuarios con funciones de administración de copias de
seguridad.
• net1 a net2: dos usuarios con funciones de administración de red.

Comprobad que las cuentas se han creado correctamente en el AD y que cada
usuario pertenece al grupo adecuado.

2.3. Detección de contraseñas que deben cambiarse

En el equipo LinuxBackup, instalad el paquete mailutils. Después, cread un
script que compruebe si alguna contraseña de usuario ha superado los 90 días de
antigüedad.

Cuando se detecte una contraseña que haya superado ese límite, el script deberá
enviar automáticamente un correo electrónico al usuario si para informar de la
situación.

Configurad la ejecución periódica del script mediante crond, de forma que se
ejecute todos los días a las 19:00. Verificad tanto que la tarea programada se
ejecuta como que el envío del correo funciona correctamente.

3. Copias de seguridad

LinuxBackup volverá a desempeñar la función de servidor para compartir un
directorio en el que los usuarios puedan depositar sus copias de seguridad.

Configurad un directorio compartido que contenga un directorio independiente
para cada usuario del sistema. Todos los usuarios podrán acceder a la raíz del
recurso compartido, pero cada uno tendrá permisos únicamente para añadir y
modificar archivos dentro de su propio directorio de copias de seguridad. No
deberán poder modificar los archivos de los directorios de otros usuarios.

Recordad que las cuentas de usuario se encuentran en el AD de Windows. Por
tanto, la autenticación para acceder al recurso compartido deberá funcionar con

3

---

las credenciales de los usuarios del dominio, sin depender de cuentas locales
duplicadas en LinuxBackup.

La configuración de la sección [global] debería incluir los siguientes campos
para trabajar con el AD. No se muestran todos los parámetros que puede necesitar
la configuración:

[global]
realm = BLUE.LOCAL
security = ADS
server role = member server
workgroup = BLUE
idmap config blue : range = 100000-2000000000
idmap config blue : backend = sss
idmap config * : range = 3000-7999
idmap config * : backend = tdb

El siguiente comando permite unir el servidor al dominio de Active Directory:

net ads join -U 'Administrador'

Una vez realizada la configuración, verificad que LinuxBackup está unido al
dominio y que los usuarios del AD pueden autenticarse en el recurso compartido.
Comprobad también que los permisos de acceso se aplican correctamente: cada
usuario debe poder trabajar en su propio directorio, pero no modificar los
directorios de los demás.

4. Centralización de logs

Los registros de todos los equipos deberán centralizarse en LinuxBackup, que
actuará como servidor de copias de seguridad y de logs.

Revisad los directorios y la organización de los logs que genera cada sistema. A
partir de esa revisión, ajustad la configuración para que el almacenamiento de
los registros resulte adecuado para la infraestructura del laboratorio.

Tened en cuenta que la configuración utilizada inicialmente puede no ser la
más apropiada para la cantidad y variedad de archivos que generan los equipos,
especialmente Windows, que se incorporó en prácticas anteriores. Adaptad la
organización y la rotación de los registros según las necesidades observadas.

La configuración final debe permitir identificar, en cada registro, tanto la aplicación que lo ha generado como el equipo de origen. Comprobad que los logs de
todos los equipos llegan a LinuxBackup y que es posible distinguir su procedencia.

Tened en cuenta que en futuras practicas se configurarán programas que recapitularán estos archivos de logs para integrarlos en un sistema central.

4
