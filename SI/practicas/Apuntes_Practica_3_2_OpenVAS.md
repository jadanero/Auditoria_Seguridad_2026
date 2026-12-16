# Práctica 3.2 · OpenVAS y monitorización activa

Apuntes de laboratorio y repaso para el examen  
Estado de la práctica al 26 de noviembre de 2026

## 1. Análisis de la práctica

El objetivo es centralizar información útil para el SOC. OpenVAS busca vulnerabilidades en los equipos agrupados por función. Cada equipo Linux recoge además sus propias métricas, revisa el estado de sus cuentas locales y comprueba la integridad del sistema. `linuxbackup` recibe y almacena los eventos de las dos vías.

| Equipo o grupo | Dirección en el laboratorio | Función |
| --- | --- | --- |
| `openvas` | `192.168.56.11` | Greenbone, escaneos, informes y publicación de resúmenes |
| Servidores | `192.168.56.10`, `192.168.57.10`, `192.168.57.11` | LinuxServer, LinuxBackup y WindowsServer |
| Trabajadores | `192.168.56.101`, `192.168.56.102` | LinuxClient y WindowsClient1 |
| Routers | `192.168.56.254`, `192.168.57.254` | LinuxRouter1 y LinuxRouter2 como objetivos del escaneo |
| `linuxbackup` | `192.168.57.10:513/TCP` | Receptor central de rsyslog |

Para administrar LinuxRouter2 por SSH se usó `192.168.56.253`. El receptor registra sus eventos por `192.168.57.254`, la interfaz por la que salen hacia `linuxbackup`.

**Flujo de trabajo.** Greenbone ejecuta las tareas y genera informes. El publicador y los scripts Linux escriben eventos con `logger`. El rsyslog de origen los reenvía por TCP al rsyslog central, que los guarda por IP, nombre de equipo y etiqueta.

## 2. Uso básico de OpenVAS

### Configuración y primera evidencia

Accedimos al portal Greenbone por el túnel SSH del puerto `9392`. Configuramos tres tareas independientes con perfil `Full and fast`, objetivos separados y lista de puertos `All IANA TCP`. Los objetivos TCP documentados se ejecutaron con los campos de credenciales vacíos.

| Concepto | Significado en Greenbone |
| --- | --- |
| **Target** | Equipos, lista de puertos y, cuando se configuran, credenciales de acceso. |
| **Scan Config** | Perfil que determina las comprobaciones del escáner. |
| **Task** | Configuración ejecutable que reúne el objetivo, el perfil, el escáner y la programación. |
| **Report** | Resultado de una ejecución concreta. Una tarea puede tener varios informes. |
| **CVSS y QoD** | CVSS expresa severidad. QoD expresa la confianza en la detección. El filtro de publicación usa QoD mínimo de 70. |

Estos son los resultados observados en los resúmenes recibidos en `linuxbackup`.

| Tarea | Informe de referencia | Severidad | Críticas | Altas | Medias | Bajas |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Escaneos Servidores - TCP | `6c5302f6-25f3-464a-a24a-5b63b786cfd3` | 5,3 | 0 | 0 | 8 | 8 |
| Escaneo Trabajadores - TCP | `72f9c877-81b5-4d4f-a3f0-78ed0605fadd` | 2,6 | 0 | 0 | 0 | 5 |
| Escaneo Routers - TCP | `793ec9a1-3f3b-4787-9c02-1fa9ce9fd681` | 2,6 | 0 | 0 | 0 | 6 |

### Reescaneo y comparación Delta

El caso de actualización fue **PHP en WindowsServer** (`192.168.57.11`, `80/tcp`). El informe inicial detectó PHP `8.5.10`, con un hallazgo crítico de CVSS **9,8** y solución `VendorFix`. Para la rama 8.5 se indicaba `8.5.12` o posterior. Se actualizó a `8.5.13`, se comprobó que IIS servía la aplicación con HTTP 200 y se reescaneó la misma tarea.

El informe Delta de servidores compara las pasadas del **25 de noviembre**, que empezaron a las **09:43:16 UTC** y **14:15:16 UTC**. El hallazgo de PHP quedó como `Gone` y el resumen de la pasada posterior registró **0 críticas**. El PDF Delta conserva el detalle del hallazgo de la pasada anterior. [Informe Delta de servidores](https://chatgpt.com/library?file_id=libfile_3d0ddcd19f008191bc7b49c0409237e2&account_id=personal)

Para repetir la comparación en el examen:

1. En Greenbone, abre **Scans → Tasks** y entra en los informes de una misma tarea.
2. Selecciona para comparar primero el informe reciente y después el antiguo.
3. Lee la columna **Delta**. `New (+)` es un hallazgo nuevo, `Gone (−)` ha desaparecido, `Same (=)` sigue igual y `Changed (~)` ha cambiado.
4. Para demostrar una corrección, guarda los dos informes y el Delta con el hallazgo, el equipo y el puerto. Si la primera pasada carece de hallazgos que exijan actualizar paquetes, el enunciado pide una segunda pasada con la misma configuración.

**Evidencia por completar.** El PDF Delta de servidores está disponible. Queda confirmar y guardar la comparación equivalente de trabajadores y routers.

## 3. Gestión de OpenVAS mediante socket

En `openvas`, usamos `gvm-cli` para enviar peticiones XML del protocolo GMP a `gvmd` por el socket Unix `/run/gvmd/gvmd.sock`. `gvmd` gestiona las tareas y los informes, el escáner realiza las comprobaciones y `gsad` sirve la interfaz web. La cuenta de Greenbone usada fue `admin`. La sesión del sistema necesita acceso al socket y las peticiones GMP se autentican por separado.

| Petición GMP | Para qué sirve | Dato que hay que comprobar |
| --- | --- | --- |
| `<get_version/>` | Probar que el gestor responde y consultar la versión GMP. | Versión y respuesta XML. |
| `<get_tasks details="1" ignore_pagination="1"/>` | Listar tareas con detalles y omitir la paginación de esa consulta. | `task/@id`, estado, objetivo, perfil e informes. |
| `<start_task task_id="UUID"/>` | Iniciar una tarea que ya existe. | `report_id` de la nueva ejecución. |
| `<get_tasks task_id="UUID"/>` | Consultar estado y progreso de una tarea concreta. | `Done` y coincidencia del ID con el informe iniciado. |
| `<get_reports report_id="UUID" details="1" ignore_pagination="1"/>` | Recuperar el informe de esa ejecución. | ID, fecha de fin, equipos, resultados y solución. |

Ejemplo de consulta de solo lectura desde la VM `openvas`.

```bash
gvm-cli --gmp-username admin socket --socketpath /run/gvmd/gvmd.sock \
  --xml '<get_tasks details="1" ignore_pagination="1"/>'
```

### Scripts y XML que se guardaron

Los scripts Bash quedaron en `/home/dummyadmin/scripts-gmv/` y guardan los XML en `~/openvas-informes/`.

| Archivo | Qué hace | Salida principal |
| --- | --- | --- |
| `01-consultar-tareas.sh` | Consulta todas las tareas y presenta un resumen con `xmlstarlet sel`. | `tareas.xml` |
| `02-escanear-routers.sh` | Acepta `iniciar`, `estado` e `informe REPORT_ID`. Al iniciar consulta el estado cada 10 segundos hasta que la ejecución indicada termina. | `routers-inicio.xml`, `routers-estado.xml`, `routers-<report_id>.xml` |
| `03-escanear-trabajadores.sh` | Separa el inicio, la consulta del estado y la descarga del informe. | `trabajadores-inicio.xml`, `trabajadores-estado.xml`, `trabajadores-<report_id>.xml` |
| `04-escanear-servidores.sh` | Aplica las mismas operaciones a la tarea de servidores. | `servidores-inicio.xml`, `servidores-estado.xml`, `servidores-<report_id>.xml` |
| `ordenar-xml.sh` | Presenta un XML con sangría usando `xmlstarlet fo -s 2`. Una ruta absoluta permite localizar el informe desde cualquier directorio. | XML formateado por la salida estándar |

La demostración completa se hizo con routers. Se lanzó la tarea por GMP, se observó `Requested → Queued → Running → Done` y se recuperó el informe final por su ID. El script pide la contraseña de forma interactiva para el seguimiento, usa un fichero temporal privado y lo borra al terminar.

```bash
cd ~/scripts-gmv
bash 01-consultar-tareas.sh
bash 02-escanear-routers.sh estado
```

Para repetir la demostración en el laboratorio, `bash 02-escanear-routers.sh iniciar` muestra el ID de la nueva ejecución. Tras `Done`, se pasa ese ID a `bash 02-escanear-routers.sh informe REPORT_ID`, sustituyendo `REPORT_ID` por el valor devuelto.

**Lectura para priorizar actualizaciones.** En el XML, buscamos el equipo (`host`), el puerto, el nombre del hallazgo y la solución del fabricante (`VendorFix`). La versión instalada y la mínima que corrige el problema pueden aparecer como texto en el resultado o en la solución. El ejemplo extraído fue **WindowsServer → PHP → actualizar la rama 8.5 a 8.5.12 o posterior**. Para una vista rápida del fichero:

```bash
bash ~/scripts-gmv/ordenar-xml.sh "$HOME/openvas-informes/INFORME.xml" |
  grep -nEi 'VendorFix|Installed version|Fixed version|PHP'
```

Sustituye `INFORME.xml` por el fichero real. `xmlstarlet sel` permite seleccionar nodos por XPath, `xmlstarlet fo` cambia su presentación, `>` guarda la salida y `tee` permite mostrarla y guardarla a la vez.

## 4. Programación de OpenVAS y envío por rsyslog

### Escaneo y publicación

Las tareas de Greenbone se programaron como **Daily**, con arranques escalonados entre la **01:00** y las **02:30**, en hora local del laboratorio. El crontab del usuario `dummyadmin` de la VM `openvas` ejecuta el publicador a las **05:00**.

```cron
0 5 * * * PATH=/usr/local/bin:/usr/bin:/bin /bin/bash /home/dummyadmin/scripts-gmv/publicar-resultados.sh
```

`publicar-resultados.sh` consulta por GMP el último informe de cada una de las tres tareas, exige que tenga `scan_end` y compara su ID con el último emitido para esa tarea. Si ha cambiado, escribe la etiqueta `OpenVAS` y guarda el nuevo ID. Publica el nombre de la tarea, UUID del informe, fin en UTC, severidad y recuentos por nivel. Los tres grupos pueden generar un evento en una misma ejecución. Si una tarea produce varios informes entre dos consultas, el script solo evalúa el último.

| Archivo o directorio | Función |
| --- | --- |
| `~/scripts-gmv/publicar-resultados.sh` | Consulta, filtra y registra resultados. `min_qod=70` aplica el umbral de confianza y `apply_overrides=0` usa la clasificación original. |
| `~/.config/openvas-monitor/gvm.conf` | Autenticación GMP de la tarea desatendida. Guardar en el usuario de cron con permisos privados. |
| `~/.local/state/openvas-monitor/<UUID-tarea>` | Guarda el último ID emitido para cada tarea. |
| `~/.local/state/openvas-monitor/publicar.lock` | `flock -n` evita que dos ejecuciones del publicador se solapen. |
| Crontab de `dummyadmin` | Programa el publicador. `crontab -l` lo consulta y `crontab -e` lo edita. |

### Transporte y recepción

En `openvas`, la regla de `/etc/rsyslog.d/centralizado.conf` reenvía al receptor central:

```text
*.* @@192.168.57.10:513
```

`*.*` abarca todas las categorías y prioridades de syslog. `@@` indica transporte TCP. En `linuxbackup` se reutilizaron la entrada TCP del puerto `513` y la plantilla que organiza los mensajes como `/var/log/remote/IP_ORIGEN/HOSTNAME/ETIQUETA.log`. En los apuntes de la instalación del receptor figuran como `/etc/rsyslog.d/01-receptor.conf` y `/etc/rsyslog.d/02-almacenamiento.conf`. Para los cuatro Linux del apartado 5 se comprobó el reenvío existente con un mensaje de prueba por equipo.

```bash
logger -t MonitorRecursos -- "equipo=$(hostname -s) evento=prueba_envio"
```

`logger -t` fija la etiqueta, `hostname -s` devuelve el nombre corto y `--` cierra las opciones antes del mensaje. `logger` entrega al sistema de registro local. La línea en `linuxbackup` confirma que llegó al receptor y se guardó.

## 5. Monitorización local de los equipos Linux

Instalamos los scripts en `/usr/local/sbin/` de **linuxserver, linuxclient, linuxrouter1 y linuxrouter2**. `scp` permitió reutilizar los scripts desde `linuxserver` en los otros equipos. `sudo install -o root -g root -m 0755 ORIGEN DESTINO` copia el script, fija el propietario y lo deja ejecutable. Antes de programar cada script se ejecutó manualmente y se comprobó el registro remoto.

### 5.1. CPU, RAM y disco

`/usr/local/sbin/monitorizar-recursos.sh` usa la etiqueta `MonitorRecursos` y se ejecuta como `nobody`. [Script de recursos](https://chatgpt.com/library?file_id=libfile_c8f36078eb0081918d00d274a2fa42fc&account_id=personal)

| Métrica | Comando o fuente | Interpretación |
| --- | --- | --- |
| CPU | `awk` sobre la línea agregada `cpu` de `/proc/stat`, dos veces con `sleep 1`. | Calcula `100 × (Δtotal − Δinactivo) / Δtotal`. El script suma `idle` e `iowait` al tiempo inactivo. |
| RAM | `free -m` y la fila `Mem:`. | Guarda total, usada, libre y disponible en MiB. Libre es memoria sin uso. Disponible aproxima cuánto puede usar una aplicación contando memoria recuperable. |
| Disco | `df -P -m /` y `df -P -m -l -x tmpfs -x devtmpfs -x squashfs`. | Registra siempre la raíz y añade los demás montajes locales incluidos. Muestra ocupado, disponible y porcentaje de uso. |

Cada línea incluye `equipo` y `metrica`. Para probar con la cuenta de cron se usó `sudo -u nobody /usr/local/sbin/monitorizar-recursos.sh`. En `linuxbackup` aparecieron las tres métricas de los cuatro equipos.

### 5.2. Contraseñas locales

En `linuxserver` se instaló John the Ripper y se localizaron los ficheros del paquete `/usr/share/john/cronjob` y `/etc/cron.d/john`. El segundo contenía ejemplos de programación comentados. Se hicieron estas comprobaciones:

| Comprobación | Comando o script | Evidencia |
| --- | --- | --- |
| Autoprueba de John | `/usr/sbin/john --test=1` | El binario completó sus pruebas internas y se recibió `evento=autoprueba_john resultado=ok`. |
| Política de calidad con una muestra ficticia | `printf '%s\n' '123456' \| pwscore demo_local` | `libpwquality-tools` proporcionó `pwscore`. La muestra se rechazó por tener menos de ocho caracteres. Se registró el alias y el motivo. |
| Estado de las cuentas | `/usr/local/sbin/auditar-estado-cuentas.sh` | Los cuatro equipos enviaron `cuentas_sin_contrasena=0`. |

El script de estado ejecuta `LC_ALL=C passwd -S -a`. Lee el usuario y el segundo campo. Para cada `NP` escribe un evento con el equipo y la cuenta, y al final registra el total, incluido cero. La etiqueta es `AuditoriaContrasenas`. `NP` significa sin contraseña configurada, `L` indica contraseña bloqueada y `P` indica que hay contraseña utilizable.

**Alcance pendiente del enunciado.** Queda por acreditar la comprobación periódica de fortaleza de las contraseñas existentes con John y la recepción de sus resultados. La comprobación de estado de cuentas es la que quedó programada.

### 5.3. Integridad con rkhunter

Se comprobó la instalación del paquete y su configuración con `sudo rkhunter --config-check`. La prueba de análisis y envío se hizo con:

```bash
sudo rkhunter --check --skip-keypress --nocolors --report-warnings-only
```

`--check` ejecuta el análisis, `--skip-keypress` elimina las pausas, `--nocolors` da texto adecuado para registros y `--report-warnings-only` muestra los avisos. El envoltorio `/usr/local/sbin/monitorizar-integridad.sh` guarda la salida y el código de retorno. Envía cada detalle con la etiqueta `RKHunter` y emite un resumen final con `resultado` y `codigo`. Conserva la ruta de cada archivo mencionado.

En los cuatro Linux se recibió el aviso de archivo oculto `/etc/.updated` y el resumen `resultado=revisar codigo=1`. En `linuxserver`, `stat` y la lectura del contenido mostraron un archivo regular de `root:root`, modo `644`, con la cabecera y la marca de tiempo de `systemd-update-done`. La prueba de envío utilizó ese aviso.

Rkhunter usa propiedades guardadas de los archivos como referencia. `--propupd` sustituye las propiedades almacenadas por las actuales. Para el examen, el orden tras una actualización legítima es **comprobar el origen del cambio, revisar el archivo afectado y actualizar la referencia cuando corresponda**. El script programado ejecuta el análisis.

### Ficheros de cron de los cuatro equipos

Los tres ficheros en `/etc/cron.d/` llevan modo `0644` y un `PATH` explícito con los directorios habituales. Estas son las entradas definitivas:

| Archivo | Línea de cron | Etiqueta |
| --- | --- | --- |
| `/etc/cron.d/monitor-recursos` | `0 8 * * * nobody /usr/local/sbin/monitorizar-recursos.sh` | `MonitorRecursos` |
| `/etc/cron.d/auditar-estado-cuentas` | `10 8 * * * root /usr/local/sbin/auditar-estado-cuentas.sh` | `AuditoriaContrasenas` |
| `/etc/cron.d/monitor-integridad` | `30 8 * * * root /usr/local/sbin/monitorizar-integridad.sh` | `RKHunter` |

Los primeros cinco campos son **minuto, hora, día del mes, mes y día de la semana**. En `/etc/cron.d/` se añade el **usuario** delante del comando. En el crontab personal, como el de OpenVAS, el usuario es el propietario del crontab y el comando va justo después de los cinco campos de tiempo. `systemctl is-active cron` comprueba el servicio. La marca de tiempo del evento confirma la ejecución de la tarea.

### Preguntas de repaso para el examen

| Pregunta | Respuesta corta |
| --- | --- |
| ¿Qué UUID uso en `start_task` y cuál en `get_reports`? | El UUID de tarea para iniciar. El UUID de informe que devuelve esa ejecución para descargar el resultado. |
| ¿Cómo demuestro que corregí un hallazgo? | Actualizo el componente, verifico el servicio, repito la misma tarea y compruebo en Delta que el hallazgo pasó a `Gone`. |
| ¿Cómo demuestro el recorrido de un log? | Genero un mensaje con etiqueta en origen y localizo la misma línea, con equipo y hora, en el receptor. |
| ¿Por qué CPU se toma dos veces? | `/proc/stat` contiene contadores acumulados. La diferencia entre lecturas da el uso durante ese intervalo. |
| ¿Qué significa el cero de `passwd`? | Cero cuentas con estado `NP` en esa revisión. Las cuentas con contraseña se evalúan con una comprobación de fortaleza. |
| ¿Qué hago con un aviso de integridad? | Reviso el mensaje y la ruta, compruebo la procedencia del cambio y decido si corresponde actualizar la referencia. |

### Referencias de consulta

- [Enunciado de la práctica de OpenVAS y monitorización activa](https://chatgpt.com/library?file_id=libfile_28c5161d43588191a1303ab9e0096f8a&account_id=personal)
- [Greenbone · Informes, Delta y QoD](https://docs.greenbone.net/GSM-Manual/gos-22.04/en/reports.html) y [especificación GMP](https://docs.greenbone.net/API/GMP/gmp-22.7.html)
- [rsyslog · Reenvío de registros](https://docs.rsyslog.com/doc/getting_started/forwarding_logs.html)
- [Debian · passwd(1)](https://manpages.debian.org/trixie/passwd/passwd.1.en.html), [pwscore(1)](https://manpages.debian.org/trixie/libpwquality-tools/pwscore.1.en.html) y [rkhunter(8)](https://manpages.debian.org/trixie/rkhunter/rkhunter.8.en.html)
- [systemd · Marca de actualización de /etc y /var](https://www.freedesktop.org/software/systemd/man/latest/systemd-update-done.service.html)

## 6. Verificación final · Dónde y cómo comprobar cada función

| Función | Dónde comprobarla | Qué debe verse |
| --- | --- | --- |
| Tareas, objetivos y Delta | Greenbone, **Scans → Tasks**, informes de la misma tarea | Objetivo y perfil correctos, informe en `Done` y comparación anterior/posterior. |
| Gestión por socket | VM `openvas`, `~/scripts-gmv/` y `~/openvas-informes/` | Respuesta GMP, estado y XML del informe correspondiente al `report_id`. |
| Publicación de OpenVAS | `linuxbackup`, archivo `/var/log/remote/192.168.56.11/openvas/OpenVAS.log` | `evento=escaneo_finalizado`, tarea, informe, fin y severidades. A partir de las **05:00** cuando haya un informe nuevo. |
| Métricas Linux | `MonitorRecursos.log` de cada equipo en `linuxbackup` | CPU, RAM y disco en una nueva muestra de las **08:00**. |
| Revisión de cuentas | `AuditoriaContrasenas.log` de cada equipo en `linuxbackup` | `evento=revision_cuentas` y total a las **08:10**. En LinuxServer también están la autoprueba y la prueba ficticia. |
| Integridad | `RKHunter.log` de cada equipo en `linuxbackup` | Resumen al terminar el análisis iniciado a las **08:30**. Si hay avisos, también se recibe el detalle. |

**En la VM `openvas`**, como `dummyadmin`, lista las tareas y comprueba el horario de publicación:

```bash
bash ~/scripts-gmv/01-consultar-tareas.sh
crontab -l | grep -F publicar-resultados.sh
```

**En cada Linux monitorizado**, comprueba las entradas y la actividad de cron:

```bash
sudo systemctl is-active cron
sudo grep -H -E '^[0-9]' \
  /etc/cron.d/monitor-recursos \
  /etc/cron.d/auditar-estado-cuentas \
  /etc/cron.d/monitor-integridad
sudo journalctl -u cron --since today --no-pager |
  grep -E 'monitorizar-recursos|auditar-estado-cuentas|monitorizar-integridad'
```

**En `linuxbackup`**, comprueba el receptor y lee las últimas entradas de cada archivo:

```bash
sudo systemctl is-active rsyslog
sudo ss -lnt '( sport = :513 )'
sudo find /var/log/remote -type f \
  \( -name OpenVAS.log -o -name MonitorRecursos.log \
     -o -name AuditoriaContrasenas.log -o -name RKHunter.log \) \
  -exec tail -v -n 3 {} +
```

La salida del **26 de noviembre** acredita que el receptor guarda los tres grupos de OpenVAS y las tres clases de eventos de cada uno de los cuatro Linux. Para cerrar la verificación de los horarios definitivos, repetir la consulta el **27 de noviembre** después de que termine `rkhunter` y comprobar las nuevas marcas de tiempo. En OpenVAS, contrastar la hora del evento con `fin_utc` y el UUID de la ejecución, teniendo en cuenta que el publicador solo emite informes nuevos.
