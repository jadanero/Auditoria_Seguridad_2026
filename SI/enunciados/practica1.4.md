Práctica 1 — Cuarta parte: DNS, backups funcionales, AntiVirus

Recordatorio de la topología de red

Para realizar esta práctica, se utilizará la siguiente topología de red:

Figure 1: Topología de red

1. Configuración de un servidor DNS en LinuxBackup

Instale y configure el servicio dnsmasq en el equipo LinuxBackup para que
funcione como servidor DNS de la red.

Para ello, deberá:

• Configurar los nombres de los equipos en el archivo /etc/hosts.
• Configurar los equipos de la red para que utilicen exclusivamente Lin-
uxBackup como servidor DNS.
• Permitir la resolución de nombres dentro del dominio blue.local.
• Permitir también la resolución de nombres de dominios externos.

Compruebe que la resolución de nombres funciona correctamente tanto para los
equipos de la red local como para los dominios externos.

2. Configuración de directorios personales en el servidor
Samba

Modifique la configuración del servidor Samba para habilitar un recurso compartido que permita a los usuarios acceder a sus respectivos directorios personales
mediante autenticación.

La configuración deberá cumplir los siguientes requisitos:

• Cada usuario tendrá un directorio personal independiente.
• El acceso a los directorios requerirá credenciales de usuario.
• Los usuarios podrán subir archivos a sus respectivos directorios.

1

---

• Los archivos almacenados en el servidor deberán conservar los permisos y
la propiedad correspondientes al usuario que los haya subido.

Compruebe el funcionamiento del servicio utilizando los usuarios alice, bob y
dummyadmin.

3. Configuración de un directorio remoto para copias de
seguridad

Configure el servidor Samba para proporcionar un directorio compartido que
permita almacenar las copias de seguridad de LinuxServer.

En LinuxServer, configure el montaje automático de dicho recurso remoto en la
siguiente ruta:

/opt/backups_remote/

Compruebe que el directorio se monta correctamente y que LinuxServer puede
escribir en él.

4. Automatización de las copias de seguridad de LinuxServer

Desarrolle un script que realice copias de seguridad de forma automática y
periódica utilizando la herramienta rdiff-backup.

El script deberá:

• Realizar una copia de seguridad diaria mediante una tarea programada
con cron.
• Incluir el directorio completo que contiene la página web y los datos
utilizados por esta.
• Almacenar las copias de seguridad en /opt/backups_remote/.

Compruebe que las copias de seguridad se generan correctamente y que es posible
recuperar versiones anteriores de los archivos.

5. Análisis periódico de archivos con ClamAV

Desarrolle un script que permita analizar periódicamente los archivos del directorio utilizado para alojar las páginas web de LinuxServer mediante ClamAV.

El script deberá:

• Realizar análisis automáticos de forma periódica.
• Detectar archivos que contengan malware.
• Trasladar los archivos infectados al directorio de cuarentena /opt/quarantine/.
• Evitar que los archivos detectados como maliciosos permanezcan en el
directorio web.

Además, determine qué archivos y directorios deben incluirse en el análisis y
cuáles pueden excluirse, justificando los criterios utilizados.

2

---

Compruebe el funcionamiento del script utilizando archivos de prueba seguros
para verificar la detección y el traslado a cuarentena.

Actividades adicionales

6. Análisis periódico con Windows Defender

Configure un sistema de análisis periódico del directorio web de WindowsServer
utilizando Windows Defender.

La configuración deberá permitir:

• Analizar automáticamente los archivos del directorio web.
• Detectar posibles amenazas y archivos maliciosos.
• Gestionar los archivos detectados de acuerdo con las opciones de seguridad
de Windows Defender.
• Programar la ejecución periódica del análisis mediante el sistema de tareas
programadas de Windows.

7. Copias de seguridad del servidor WindowsServer

Configure un sistema de copias de seguridad para el contenido web de WindowsServer, almacenándolas en LinuxBackup.

Para ello, deberá:

• Desarrollar un script en PowerShell que ejecute rdiff-backup para realizar
las copias de seguridad.
• Configurar una tarea programada mediante schtasks para ejecutar el
script diariamente.
• Almacenar las copias de seguridad en LinuxBackup.
• Comprobar que las copias se generan correctamente y que es posible
recuperar los datos.

Finalmente, compruebe el funcionamiento de la configuración y documente los
resultados obtenidos.

3
