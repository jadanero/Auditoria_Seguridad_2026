# Práctica 4.1 
## Punto 4. Alerta personalizada en OSSEC

### Configuración realizada

En `linuxserver`, guardamos en `/etc/audit/rules.d/60-web-exec.rules` una regla para registrar las ejecuciones de `www-data` (UID 33) con la etiqueta `web_exec`:

```text
-a always,exit -F arch=b64 -S execve,execveat -F euid=33 -F success=1 -k web_exec
```

En `/var/ossec/etc/ossec.conf`, configuramos OSSEC para leer `/var/log/audit/audit.log` línea a línea con el formato `syslog`. En `/var/ossec/rules/local_rules.xml`, añadimos la regla **100410, nivel 10**, que busca eventos `auditd` con la etiqueta `web_exec` y una shell como ejecutable (`dash`, `bash` o `sh`).

### Evidencias de la generación de la alerta

Ejecutamos PHP como `www-data` y le pedimos que lanzara `id`:

```bash
sudo -u www-data /usr/bin/php8.4 -r 'printf("PID de PHP: %d\n", getmypid()); passthru("/usr/bin/id");'
```

La prueba devolvió el **PID 136519** para PHP y `uid=33(www-data)`. En `/var/ossec/logs/alerts/alerts.log` apareció:

```text
2026 Dec 10 10:45:25 linuxserver->/var/log/audit/audit.log
Rule: 100410 (level 10) -> 'Shell ejecutada por www-data'
```

En el evento de auditoría **4076**, la shell era `/usr/bin/dash` y su PID padre era **136519**, el mismo PID que imprimió PHP.

### Explicación breve del mecanismo de detección

PHP lanzó `dash` para ejecutar `id`. `auditd` registró la ejecución de la shell y OSSEC generó la alerta al encontrar la etiqueta `web_exec` y el ejecutable `dash`. La regla detecta shells de `www-data`. En este ejemplo, el PID padre permitió comprobar que la lanzó PHP.

## Punto 5. Alerta personalizada en Suricata

### Regla creada

En `linuxrouter1`, guardamos la regla **1000041** en `/usr/local/var/lib/suricata/rules/practica41.rules` y la cargamos desde `rule-files` en `/usr/local/etc/suricata/suricata.yaml`.

```suricata
alert tcp any any -> any any (msg:"P4.1 Comando en texto claro"; flow:established,to_server; pcre:"/(?:^|\n)(?:ls|cat|nc|curl)(?=[ \t\r\n]|$)/"; sid:1000041; rev:1;)
```

La regla busca `ls`, `cat`, `nc` o `curl` al inicio de una línea enviada al servidor en una conexión TCP establecida.

### Evidencia de funcionamiento

Desde `SI` (`192.168.56.1`), enviamos `ls -l` como texto a un receptor temporal en `linuxrouter1` (`192.168.56.254:18080`):

```bash
printf 'ls -l\n' > /dev/tcp/192.168.56.254/18080
```

Suricata generó una alerta durante esa prueba y tres en la segunda tanda, en la que enviamos `cat`, `nc`, `curl` y `catalogo`. Los registros de `/usr/local/var/log/suricata/fast.log` muestran la firma y los extremos de cada conexión:

```text
12/10/2026-11:07:22.158873  [**] [1:1000041:1] P4.1 Comando en texto claro [**] [Classification: (null)] [Priority: 3] {TCP} 192.168.56.1:58342 -> 192.168.56.254:18080
12/10/2026-11:08:16.015099  [**] [1:1000041:1] P4.1 Comando en texto claro [**] [Classification: (null)] [Priority: 3] {TCP} 192.168.56.1:35442 -> 192.168.56.254:18080
12/10/2026-11:08:16.015886  [**] [1:1000041:1] P4.1 Comando en texto claro [**] [Classification: (null)] [Priority: 3] {TCP} 192.168.56.1:35456 -> 192.168.56.254:18080
12/10/2026-11:08:16.016436  [**] [1:1000041:1] P4.1 Comando en texto claro [**] [Classification: (null)] [Priority: 3] {TCP} 192.168.56.1:35468 -> 192.168.56.254:18080
```

## Punto 6. Envío de alertas a LinuxBackup

### Configuración realizada

Los dos emisores usan el reenvío de rsyslog de la práctica 3.4, configurado en `/etc/rsyslog.d/00-prueba-tls.conf`. El destino es `LinuxBackup` (`192.168.57.10:6514/TCP`) y la conexión usa TLS mutuo con validación del nombre `linuxbackup.blue.local`.

**Suricata en `linuxrouter1`**. En `/etc/rsyslog.d/20-suricata.conf` se añadió:

```text
module(load="imfile")

input(type="imfile"
      File="/usr/local/var/log/suricata/fast.log"
      Tag="suricata:"
      PersistStateInterval="1")
```

**OSSEC en `linuxserver`**. En `/etc/rsyslog.d/20-ossec.conf` se añadió:

```text
module(load="imfile")

input(type="imfile"
      File="/var/ossec/logs/alerts/alerts.json"
      Tag="ossec:"
      PersistStateInterval="1"
      freshStartTail="on")
```

Se usó la salida JSON de OSSEC para enviar cada alerta en un solo mensaje. `freshStartTail="on"` inicia la primera lectura al final del fichero.

En ambos emisores se validó la configuración y se reinició rsyslog:

```bash
sudo rsyslogd -N1 &&
sudo systemctl restart rsyslog
```