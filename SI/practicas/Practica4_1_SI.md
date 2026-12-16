# Memoria de la práctica 4.1 · Suricata y OSSEC

## 1. Objetivo y entorno

Instalamos un IDS de red y un IDS de host, probamos una regla personalizada en cada uno y enviamos sus alertas al colector central de la práctica 3.4.

| Equipo | Dirección o interfaz de la práctica | Función |
|---|---|---|
| linuxrouter1 | 192.168.56.254 · enp0s8 | Suricata 8.0.8 en modo IDS |
| linuxserver | 192.168.56.10 | OSSEC HIDS 4.5.1, Apache con PHP 8.4 y auditd |
| linuxbackup | 192.168.57.10 · TCP 6514 | Colector rsyslog con TLS mutuo |
| SI | 192.168.56.1 hacia linuxrouter1 | Descarga, transferencia y pruebas de red |

**Trabajo contrastado.** Las salidas de terminal acreditan tu ejecución y validación de los puntos 2 a 6. El documento compartido «Entregas_Practica_4_1» recoge el punto 4 con los mismos valores de la prueba de PHP. No identifica qué pasos ejecutó tu compañero por separado, así que la memoria atribuye al grupo el resultado y acredita cada comprobación con el registro disponible.

Para repetir la práctica, adapta las **IP**, la **interfaz de captura**, el **ejecutable de PHP**, el **usuario efectivo del servicio web** y el **nombre del colector en su certificado**. Comprueba recursos con «free -h» y «df -h /». En el laboratorio se amplió la raíz de ambas VMs por falta de espacio. En linuxserver también se resolvió un episodio de memoria agotada antes de continuar. Son ajustes de capacidad de este entorno.

## 2. Instalar Suricata en linuxrouter1

**Descarga.** En el laboratorio usamos SI porque la sesión normal de linuxrouter1 no tenía salida HTTPS. Desde SI:

```bash
wget https://www.openinfosecfoundation.org/download/suricata-8.0.8.tar.gz
scp suricata-8.0.8.tar.gz dummyadmin@192.168.56.254:
```

**Compila e instala.** En linuxrouter1, con el archivo en la carpeta personal:

```bash
sudo apt-get install --no-install-recommends \
  build-essential autoconf automake libtool pkg-config make \
  rustc cargo libjansson-dev libpcap-dev libpcre2-dev \
  libyaml-dev zlib1g-dev

tar -xzf suricata-8.0.8.tar.gz
cd suricata-8.0.8
./configure --disable-gccmarch-native
make -j1
sudo make install-conf
sudo make install
/usr/local/bin/suricata -V
```

«make -j1» limita la compilación a un trabajo, acorde con la VM de una vCPU. Las rutas por defecto de esta compilación quedaron bajo «/usr/local». Ejecutamos «make install» explícitamente porque el binario no apareció tras ejecutar «make install-conf».

**Arranca el sensor.** Crea «/etc/systemd/system/suricata.service»:

```ini
[Unit]
Description=Suricata IDS en enp0s8
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/suricata -c /usr/local/etc/suricata/suricata.yaml --af-packet=enp0s8
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now suricata.service
sudo journalctl -u suricata.service -n 10 --no-pager
```

**Comprueba.** El journal mostró «Engine started». Desde SI generamos tráfico con «ping -4 -I 192.168.56.1 -c 10 192.168.56.254». En linuxrouter1, los contadores siguientes mostraron que los paquetes capturados pasaron de **245 a 307** y los ICMPv4 de **8 a 12**. En otra topología, elige una interfaz por la que pase el tráfico de prueba.

```bash
sudo grep -E 'capture\.kernel_packets|decoder\.icmpv4' \
  /usr/local/var/log/suricata/stats.log | tail -n 8
```

## 3. Instalar OSSEC en linuxserver

Desde SI, descarga el código fuente del enlace del enunciado y cópialo al servidor. El instalador del laboratorio indicó la versión **4.5.1**.

```bash
wget -O ossec-hids-latest.tar.gz \
  https://github.com/ossec/ossec-hids/archive/latest.tar.gz
scp ossec-hids-latest.tar.gz dummyadmin@192.168.56.10:
```

En linuxserver, instala las dependencias, extrae el archivo y ejecuta el instalador:

```bash
sudo apt-get install --no-install-recommends \
  build-essential make zlib1g-dev libpcre2-dev libevent-dev \
  libssl-dev libcurl4-openssl-dev libmagic-dev libsystemd-dev
make --version
tar -xzf ossec-hids-latest.tar.gz
cd ossec-hids-latest
sudo ./install.sh
```

| Opción | Valor aplicado |
|---|---|
| Tipo de instalación | local |
| Directorio | /var/ossec |
| Integridad (syscheck) y rootkits (rootcheck) | Sí |
| Correo y respuesta activa | No |

**Comprueba el arranque y la generación de alertas.** Si el estado muestra OSSEC detenido, usa «sudo /var/ossec/bin/ossec-control start» y repite la comprobación.

```bash
sudo /var/ossec/bin/ossec-control status
sudo tail -n 25 /var/ossec/logs/alerts/alerts.log
```

Observamos «ossec-logcollector», «ossec-analysisd» y «ossec-syscheckd» activos. La regla **502** registró el arranque y la **5403** detectó un uso de sudo en «/var/log/auth.log». Esta segunda alerta demuestra que OSSEC analiza un registro real del servidor.

## 4. Detectar una shell lanzada desde PHP

En linuxserver instalamos y activamos auditd. Antes de adaptar la regla, identifica la cuenta del servicio web con «ps -eo user,comm» y confirma su UID con «id -u www-data». En este laboratorio Apache ejecutaba sus procesos de trabajo como «www-data» (UID 33) y cargaba «php_module».

```bash
sudo apt-get install auditd
sudo systemctl enable --now auditd
id -u www-data
readlink -f /usr/bin/php
```

**Regla persistente.** En «/etc/audit/rules.d/60-web-exec.rules» guarda la siguiente línea. La condición «success=1» conserva las ejecuciones exitosas.

```text
-a always,exit -F arch=b64 -S execve,execveat -F euid=33 -F success=1 -k web_exec
```

```bash
sudo augenrules --load
sudo auditctl -l | grep -F web_exec
```

**Entrada de registros y alerta.** En «/var/ossec/etc/ossec.conf», añade dentro de «<ossec_config>»:

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/audit/audit.log</location>
</localfile>
```

Añade la regla a «/var/ossec/rules/local_rules.xml»:

```xml
<group name="local,auditd,">
  <rule id="100410" level="10">
    <decoded_as>auditd</decoded_as>
    <match>key="web_exec"</match>
    <regex>exe="/usr/bin/dash"|exe="/usr/bin/bash"|exe="/usr/bin/sh"</regex>
    <description>Shell ejecutada por www-data</description>
  </rule>
</group>
```

En esta versión, el formato «audit» agrupaba varios registros y el mensaje resultante coincidía con la regla 1003 por longitud. Con «syslog», OSSEC evalúa por separado la línea «SYSCALL». El archivado temporal utilizado para diagnosticarlo quedó desactivado.

```bash
sudo /var/ossec/bin/ossec-analysisd -t &&
sudo /var/ossec/bin/ossec-control restart
```

**Prueba controlada.** PHP ejecuta un comando fijo en consola:

```bash
sudo -u www-data /usr/bin/php8.4 -r \
  'printf("PID de PHP: %d\n", getmypid()); passthru("/usr/bin/id");'
sudo grep -B 2 -A 1 '^Rule: 100410 ' \
  /var/ossec/logs/alerts/alerts.log | tail -n 4
```

Resultado del 10 de diciembre de 2026 a las 10:45:25. OSSEC registró la alerta **100410, nivel 10**. El evento de auditoría **4076** identificó «/usr/bin/dash» y el PID padre **136519**, igual al PID impreso por PHP. La regla identifica shells ejecutadas bajo «www-data» y la relación de PID permite atribuir el lanzamiento a PHP en este ejemplo.

## 5. Detectar comandos en tráfico con Suricata

En linuxrouter1, guarda esta firma en «/usr/local/var/lib/suricata/rules/practica41.rules»:

```suricata
alert tcp any any -> any any (msg:"P4.1 Comando en texto claro"; flow:established,to_server; pcre:"/(?:^|\n)(?:ls|cat|nc|curl)(?=[ \t\r\n]|$)/"; sid:1000041; rev:1;)
```

La firma busca **ls, cat, nc y curl** al inicio de una línea enviada hacia el servidor. La palabra debe terminar en un espacio, tabulador, salto de línea o fin del texto. La prueba usa tráfico TCP en texto claro. Configura «rule-files» en «/usr/local/etc/suricata/suricata.yaml» para incluir «practica41.rules». En el laboratorio esa entrada sustituyó a «suricata.rules», cuyo fichero faltaba.

```bash
sudo /usr/local/bin/suricata -T -v -c /usr/local/etc/suricata/suricata.yaml &&
sudo systemctl restart suricata.service
```

En la validación apareció **1 regla cargada, 0 fallidas**.

**Prueba controlada.** Usa dos equipos cuya comunicación atraviese la interfaz de captura. En el laboratorio el receptor fue el propio linuxrouter1 y el emisor fue SI. Para reproducir la prueba, permite temporalmente TCP 18080 entre esas dos IP si tu cortafuegos lo requiere. Estas son las dos reglas que usamos con las cadenas existentes de la práctica 3.4:

```bash
sudo iptables -A INPUT -i enp0s8 -s 192.168.56.1 -d 192.168.56.254 \
  -p tcp --dport 18080 -j R1_INICIO
sudo iptables -A OUTPUT -o enp0s8 -s 192.168.56.254 -d 192.168.56.1 \
  -p tcp --sport 18080 -j R1_RESPUESTA
```

En linuxrouter1, inicia el receptor, que imprime el texto recibido:

```bash
timeout 120 python3 -u - <<'PY'
import socket

with socket.socket() as servidor:
    servidor.bind(("192.168.56.254", 18080))
    servidor.listen(1)
    conexion, origen = servidor.accept()
    with conexion, conexion.makefile("r") as entrada:
        print(origen[1], entrada.readline().strip())
PY
```

Desde SI y en una segunda terminal, envía el texto con Bash:

```bash
printf 'ls -l\n' > /dev/tcp/192.168.56.254/18080
```

En linuxrouter1, busca el SID en el registro local:

```bash
sudo grep -F '[1:1000041:1]' /usr/local/var/log/suricata/fast.log | tail -n 4
```

La primera prueba produjo la alerta **1000041** para **192.168.56.1:58342 → 192.168.56.254:18080**. La segunda tanda, con «cat», «nc», «curl» y «catalogo», produjo tres alertas adicionales. Para verificar cada cadena por separado, anota el puerto de origen que imprime el receptor y compáralo con «fast.log». La salida conservada de esa segunda tanda permite acreditar el total, pero no asignar cada puerto a un texto concreto.

Tras la prueba retiramos los permisos temporales repitiendo las mismas dos órdenes de iptables con «-D» en lugar de «-A». La consulta «sudo iptables -S | grep -w 18080» debe quedar sin salida.

## 6. Centralizar las alertas en LinuxBackup

Reutilizamos la acción «omfwd» de «/etc/rsyslog.d/00-prueba-tls.conf» de la práctica 3.4. Envía a **192.168.57.10:6514/TCP** mediante **TLS mutuo** y valida el nombre «linuxbackup.blue.local». En otro entorno, configura previamente el receptor TLS, sus certificados y el reenvío de los emisores. [Memoria de la práctica 3.4](https://chatgpt.com/library?file_id=libfile_273ecdf0d8cc81918104d4bb46090a04&account_id=personal)

En cada emisor se carga «imfile» una vez. Si el módulo ya está cargado en otro fichero del mismo equipo, añade solo el bloque «input».

**linuxrouter1 · /etc/rsyslog.d/20-suricata.conf**

```text
module(load="imfile")

input(type="imfile"
      File="/usr/local/var/log/suricata/fast.log"
      Tag="suricata:"
      PersistStateInterval="1")
```

**linuxserver · /etc/rsyslog.d/20-ossec.conf**

```text
module(load="imfile")

input(type="imfile"
      File="/var/ossec/logs/alerts/alerts.json"
      Tag="ossec:"
      PersistStateInterval="1"
      freshStartTail="on")
```

OSSEC envía una alerta por mensaje en formato JSON. «freshStartTail» empieza al final del fichero en la primera lectura. Valida y reinicia rsyslog en ambos emisores:

```bash
sudo rsyslogd -N1 &&
sudo systemctl restart rsyslog
```

**Comprueba en el colector.** Repite la prueba PHP del punto 4 para generar una alerta nueva. En LinuxBackup:

```bash
sudo grep -RF --include='suricata.log' '[1:1000041:1]' /var/log/remote
sudo grep -RF --include='ossec.log' 'Shell ejecutada por www-data' \
  /var/log/remote | tail -n 1
```

| Alerta | Resultado comprobado en LinuxBackup |
|---|---|
| Suricata 1000041 | Cuatro alertas en «/var/log/remote/192.168.56.254/linuxrouter1/suricata.log» |
| OSSEC 100410 | Alerta JSON de nivel 10 a las 11:18:14, evento de auditoría 4142, en «/var/log/remote/192.168.56.10/linuxserver/ossec.log» |

## Material de referencia

- [Enunciado de la práctica 4.1](https://chatgpt.com/library?file_id=libfile_0908075d03148191aef441d9171fcdde&account_id=personal)
- [Entregas de la práctica 4.1](https://chatgpt.com/library?file_id=libfile_01bd13aac1688191b879250bc1a40226&account_id=personal)
- [Configuración y evidencias de los apartados 4, 5 y 6](https://chatgpt.com/library?file_id=libfile_c98185f2b77481919c1a8b5ec23cce75&account_id=personal)
