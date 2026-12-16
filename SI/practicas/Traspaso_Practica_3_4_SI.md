# Práctica 3.4 --- Estado, configuración y continuidad

> **Documento de traspaso para continuar la práctica en otro chat o con
> otro compañero.**\
> Última actualización: 2 de diciembre de 2026.\
> Entorno: infraestructura virtualizada en VirtualBox.\
> Fuente de requisitos: `practica3.4.pdf`.

------------------------------------------------------------------------

## 1. Objetivo de este documento

Este documento recoge:

-   La infraestructura y las direcciones IP conocidas.
-   Los apartados de la práctica 3.4 que se han trabajado.
-   Los cambios realizados, indicando en qué máquina se hicieron.
-   Las pruebas que han funcionado y sus evidencias.
-   Los problemas encontrados y cómo se resolvieron.
-   Los apartados pendientes y el punto exacto desde el que continuar.

**Importante para quien continúe:** no dar por terminado un apartado
solo porque un servicio esté activo. La práctica exige demostrar el
comportamiento mediante pruebas y registros. Antes de cambiar
configuraciones existentes, comprobar el estado real de la máquina y
conservar la conectividad.

------------------------------------------------------------------------

## 2. Infraestructura conocida

La infraestructura se ejecuta en máquinas virtuales de VirtualBox. El
equipo físico desde el que se administran las máquinas se llama `SI`; no
forma parte de las máquinas Linux de la infraestructura.

  ------------------------------------------------------------------------
  Equipo                       Dirección IP conocida Función / notas
  --------------------- ---------------------------- ---------------------
  `LinuxRouter1`                    `192.168.56.254` Router y servidor
                                                     OpenVPN. También
                                                     tiene las VPN
                                                     `192.168.58.0/24` y
                                                     `192.168.59.0/24`.

  `LinuxRouter2`                  `192.168.56.253` y Router entre las
                                    `192.168.57.254` redes 56 y 57.

  `LinuxServer`                      `192.168.56.10` Servidor Linux. Es el
                                                     segundo servidor
                                                     OpenVPN mencionado en
                                                     el apartado 2.2.

  `LinuxClient`                     `192.168.56.101` Cliente Linux.

  `LinuxBackup`                      `192.168.57.10` Servidor central de
                                                     logs y almacenamiento
                                                     de copias de
                                                     seguridad.

  `WindowsServer`                    `192.168.57.11` Servidor Windows; SSH
                                                     habilitado.

  `WindowsClient`                   `192.168.56.102` Cliente Windows.

  `SI` (host físico)            Según red / conexión Desde aquí se han
                                                     realizado pruebas SSH
                                                     y conexiones VPN. En
                                                     las pruebas de
                                                     WindowsServer, el
                                                     origen observado fue
                                                     `192.168.57.1`.
  ------------------------------------------------------------------------

Las IP son las conocidas durante el trabajo; conviene verificarlas con
`ip -br a` en Linux o `Get-NetIPAddress` en Windows si algo no responde.

### Convenciones usadas

-   Los comandos Linux se ejecutan en la máquina que se indica,
    normalmente con `sudo`.
-   Los comandos Windows se ejecutan en PowerShell como administrador,
    salvo que se indique lo contrario.
-   Las pruebas que dicen «desde SI» se ejecutan en la terminal Linux
    del equipo físico, no dentro de `LinuxClient`.
-   No confundir `LinuxRouter1` (`192.168.56.254`) con `WindowsServer`
    (`192.168.57.11`).

------------------------------------------------------------------------

## 3. Requisitos de la práctica 3.4

La práctica pide reforzar la infraestructura mediante:

1.  Integración de OpenVPN con PAM en `LinuxRouter1`.
2.  Registro centralizado de conexión y desconexión de los dos
    servidores OpenVPN (`LinuxRouter1` y `LinuxServer`).
3.  Usuarios señuelo en sistemas Linux y Windows, aplicados a los
    servicios SSH de los equipos de la infraestructura. Las credenciales
    deben poder validarse, pero nunca debe concederse una sesión
    interactiva; hay que registrar cuenta e IP de origen.
4.  Protección cifrada y autenticada de las comunicaciones de rsyslog.
    El servidor central debe aceptar únicamente el transporte seguro,
    tanto desde Linux como desde Windows.
5.  Sustitución de NFS en los procesos de copia de seguridad por una
    alternativa con autenticación y protección de comunicaciones. Hay
    que documentar y probar copia y restauración.
6.  Cortafuegos locales en todos los hosts Linux y Windows, con política
    de mínimo privilegio.
    -   En Linux con `iptables`, no utilizar conntrack.
    -   Utilizar las banderas TCP `SYN`, `ACK`, `RST` y `FIN`.
7.  Pruebas finales de todos los mecanismos y documentación de
    evidencias.

------------------------------------------------------------------------

## 4. Apartado 2.1 --- OpenVPN con PAM en LinuxRouter1

**Estado: configurado y probado.**

El requisito indica expresamente que esta modificación se realiza
exclusivamente en `LinuxRouter1`. Los demás servidores OpenVPN mantienen
su autenticación anterior.

### 4.1. Servicios OpenVPN existentes en LinuxRouter1

Se encontraron dos instancias:

  Servicio                       Puerto UDP Interfaz   Red VPN
  ---------------------------- ------------ ---------- -------------------
  `openvpn-server@trusted`           `1194` `tun0`     `192.168.58.0/24`
  `openvpn-server@untrusted`         `1195` `tun1`     `192.168.59.0/24`

OpenVPN observado: versión `2.6.14`.

### 4.2. Cuenta local para autenticación VPN

En `LinuxRouter1` se creó el usuario local `vpnuser`, con shell
`/usr/sbin/nologin` y contraseña establecida. La cuenta tiene contraseña
válida, pero no se usa para proporcionar una shell local.

### 4.3. PAM

En `LinuxRouter1`, el fichero `/etc/pam.d/openvpn` quedó así:

``` pam
auth required pam_unix.so
account required pam_unix.so
```

### 4.4. Plugin PAM de OpenVPN

En `/etc/openvpn/server/trusted.conf` se añadieron:

``` conf
plugin /usr/lib/x86_64-linux-gnu/openvpn/plugins/openvpn-plugin-auth-pam.so openvpn
username-as-common-name
```

El perfil de cliente usado desde `SI` (`~/vpn/trusted/trusted.ovpn`) se
modificó para incluir:

``` conf
auth-user-pass
auth-nocache
```

Se reinició `openvpn-server@trusted` y se verificó que el servicio
quedaba activo y que el plugin PAM se inicializaba.

### 4.5. Prueba realizada

Desde el host físico `SI` se conectó el perfil `trusted` usando
`vpnuser`. La autenticación fue satisfactoria.

En los registros de `LinuxRouter1` se observó la autenticación correcta,
con:

-   Usuario: `vpnuser`.
-   IP de origen: `192.168.56.1`.
-   IP asignada en la VPN: `192.168.58.2`.

**Resultado:** apartado 2.1 completado. No modificar la autenticación de
los otros servidores OpenVPN por este requisito.

------------------------------------------------------------------------

## 5. Apartado 2.2 --- Registro de eventos OpenVPN

**Estado: parcialmente completado. LinuxRouter1 configurado; LinuxServer
pendiente. También falta comprobar de forma explícita la llegada de los
eventos de ambos servidores al servidor central.**

El PDF exige que el script registre, como mínimo:

-   Fecha y hora.
-   Usuario autenticado.
-   IP asignada dentro de la VPN.
-   IP de origen.
-   Tipo de evento (conexión o desconexión).

La información se envía mediante `logger` al sistema centralizado. Debe
implementarse en `LinuxRouter1` y `LinuxServer`.

### 5.1. Servidor central de logs

El servidor central es `LinuxBackup` (`192.168.57.10`).

En `LinuxBackup` se configuró el receptor rsyslog TCP en el puerto
`513`. Fichero `/etc/rsyslog.d/01-receptor.conf`:

``` conf
module(load="imtcp")
input(type="imtcp" port="513")
```

Se comprobó que rsyslog escuchaba en TCP `0.0.0.0:513` y `[::]:513`.

En `LinuxRouter1`, el forwarding actual se configuró en
`/etc/rsyslog.d/01-remoto.conf`:

``` conf
*.* @@192.168.57.10:513
```

`@@` indica transporte TCP. En esta fase es TCP sin TLS: **es una
configuración provisional y debe sustituirse en el apartado 4**.

En `LinuxBackup` se preparó almacenamiento de logs remotos en:

``` text
/var/log/remote/<IP>/<hostname>/rsyslogd.log
```

Ruta identificada para LinuxRouter1:

``` text
/var/log/remote/192.168.56.254/linuxrouter1/rsyslogd.log
```

Se probó el envío de un mensaje con `logger` y se resolvieron problemas
iniciales de conectividad al puerto 513. El usuario confirmó que el
forwarding volvió a funcionar. Aun así, hay que comprobar la llegada de
los eventos OpenVPN concretos al fichero remoto.

### 5.2. Script de eventos en LinuxRouter1

Se creó `/usr/local/sbin/openvpn-event.sh`:

``` bash
#!/bin/bash

EVENTO="${script_type:-desconocido}"
FECHA=$(date '+%Y-%m-%d %H:%M:%S')
USUARIO="${common_name:-desconocido}"
IP_VPN="${ifconfig_pool_remote_ip:-desconocida}"
IP_ORIGEN="${trusted_ip:-desconocida}"

logger -p authpriv.notice -t OPENVPN \
"fecha='$FECHA' evento='$EVENTO' usuario='$USUARIO' ip_vpn='$IP_VPN' ip_origen='$IP_ORIGEN'"
```

Se aplicó:

``` bash
sudo chmod 755 /usr/local/sbin/openvpn-event.sh
```

En los ficheros `/etc/openvpn/server/trusted.conf` y
`/etc/openvpn/server/untrusted.conf` se añadieron:

``` conf
# Registro centralizado de eventos
script-security 2
client-connect /usr/local/sbin/openvpn-event.sh
client-disconnect /usr/local/sbin/openvpn-event.sh
```

Se reiniciaron:

``` bash
sudo systemctl restart openvpn-server@trusted
sudo systemctl restart openvpn-server@untrusted
```

Ambos servicios quedaron activos.

### 5.3. Evidencia local obtenida en LinuxRouter1

Se observó en los logs de `LinuxRouter1`:

``` text
Dec 02 18:45:25 linuxrouter1 OPENVPN[2522]: fecha='2026-12-02 18:45:25' evento='client-connect' usuario='vpnuser' ip_vpn='192.168.58.2' ip_origen='192.168.56.1'
Dec 02 18:48:14 linuxrouter1 OPENVPN[2557]: fecha='2026-12-02 18:48:14' evento='client-disconnect' usuario='vpnuser' ip_vpn='192.168.58.2' ip_origen='192.168.56.1'
Dec 02 18:48:14 linuxrouter1 OPENVPN[2560]: fecha='2026-12-02 18:48:14' evento='client-connect' usuario='vpnuser' ip_vpn='192.168.58.2' ip_origen='192.168.56.1'
```

Esto demuestra que el script se invoca y obtiene los datos requeridos
localmente. La llegada de esos eventos al fichero remoto debe
verificarse.

### 5.4. Trabajo pendiente: LinuxServer

No se ha configurado todavía el script equivalente en `LinuxServer`
(`192.168.56.10`).

El siguiente trabajo de este apartado es:

1.  Revisar la configuración OpenVPN real de `LinuxServer` antes de
    modificarla.
2.  Identificar las instancias y sus ficheros `.conf`.
3.  Crear el script de eventos equivalente y habilitar
    `script-security 2`, `client-connect` y `client-disconnect` en las
    configuraciones que correspondan.
4.  Asegurar que rsyslog en `LinuxServer` envía los mensajes al central
    `LinuxBackup`.
5.  Probar conexión y desconexión en ese servidor.
6.  Verificar los cuatro tipos de evidencia (connect/disconnect de ambos
    servidores) en el sistema central.

No asumir que los nombres de servicios, puertos o rutas de configuración
de LinuxServer son iguales a los de LinuxRouter1: primero
inspeccionarlos.

------------------------------------------------------------------------

## 6. Apartado 3 --- Usuarios señuelo (honeypot users)

**Estado: LinuxRouter1 configurado y probado. WindowsServer configurado
y probado. LinuxServer, LinuxClient, LinuxRouter2, LinuxBackup y
WindowsClient pendientes de revisar/configurar según los servicios SSH
que formen parte de la infraestructura.**

El requisito más importante del apartado es separar dos cosas:

-   La autenticación debe poder validar unas credenciales correctas.
-   Después de autenticar, el usuario señuelo no debe recibir acceso
    efectivo ni una sesión interactiva.

Además, los registros deben identificar claramente la cuenta señuelo y
la IP de origen.

### 6.1. LinuxRouter1

Se configuró el usuario señuelo `trampa`.

Datos comprobados:

-   `getent passwd trampa` devolvió una cuenta local con UID `1003`.
-   `passwd -S trampa` indicó contraseña válida (`P`).
-   La cuenta se probó desde `SI` por SSH contra `192.168.56.254`.
-   Se observó el registro de `HONEYPOT` con usuario `trampa` e IP de
    origen `192.168.56.1`.

Configuración SSH en `/etc/ssh/sshd_config`:

``` conf
PasswordAuthentication yes
KbdInteractiveAuthentication no
UsePAM yes
```

Fichero `/etc/ssh/sshd_config.d/99-honeypot.conf`:

``` sshconfig
Match User trampa
    PasswordAuthentication yes
    AuthenticationMethods password
    DisableForwarding yes
    PermitTTY no
    ForceCommand /usr/local/sbin/honeypot-ssh.sh
```

Script `/usr/local/sbin/honeypot-ssh.sh`:

``` bash
#!/bin/bash

USUARIO="$USER"
IP_ORIGEN=$(echo "$SSH_CONNECTION" | awk '{print $1}')

logger -p authpriv.warning -t HONEYPOT \
"Autenticacion correcta: usuario=$USUARIO ip_origen=$IP_ORIGEN"

exit 0
```

Se aplicó:

``` bash
sudo chmod 755 /usr/local/sbin/honeypot-ssh.sh
```

Durante las pruebas, la shell `/usr/sbin/nologin` impedía que se
ejecutara el `ForceCommand`. Para conseguir que OpenSSH ejecutase el
comando forzado, se cambió la shell de `trampa` a `/bin/sh`; el control
de acceso se realiza mediante `ForceCommand`, `PermitTTY no` y
`DisableForwarding yes`.

**Precaución para quien continúe:** no afirmar que `/usr/sbin/nologin`
está configurado actualmente para `trampa` en LinuxRouter1. La shell se
cambió a `/bin/sh` para que se ejecutase el comando forzado. Verificar
el comportamiento y las restricciones efectivas antes de dar el equipo
por terminado. No cambiarlo sin volver a probar que el registro se
ejecuta y que no se concede una shell.

También existía una cuenta de sistema `backup` (UID 34, home
`/var/backups`, shell `/usr/sbin/nologin`). Se restauró/bloqueó para no
utilizarla como señuelo. El usuario señuelo elegido finalmente en
LinuxRouter1 es `trampa`, no `backup`.

### 6.2. WindowsServer

**Estado: autenticación correcta, terminal bloqueada y registro
funcionando.**

Dirección del servidor: `192.168.57.11`.

La administración se realizó desde el host físico `SI` mediante SSH,
entrando como administrador y ejecutando PowerShell. No se utilizó
Notepad ni interfaz gráfica; los cambios se hicieron desde la terminal.

#### Cuenta local

Se eliminó la cuenta `trampa` anterior y se volvió a crear. La creación
correcta fue:

``` powershell
$Password = ConvertTo-SecureString "<CONTRASEÑA_DE_LABORATORIO>" -AsPlainText -Force
New-LocalUser -Name "trampa" -Password $Password -Description "Usuario señuelo SSH"
```

**No copiar contraseñas en documentación compartida.** La contraseña
usada en el laboratorio se introdujo durante la sesión de trabajo; el
compañero debe recibirla por un canal privado o establecer una nueva.

El SID de la cuenta recreada que se comprobó fue:

``` text
S-1-5-21-934040710-780791626-3044790150-1133
```

La cuenta está habilitada. La consulta de `Win32_UserProfile` no
devolvió perfil para ese SID en ese momento.

#### Grupos locales

Windows está en español y algunos comandos PowerShell no resolvieron los
nombres de grupos que se habían probado. `net localgroup` permitió
identificar los grupos.

El grupo `OpenSSH Users` existe y la cuenta `trampa` se añadió
correctamente:

``` powershell
net localgroup "OpenSSH Users" trampa /add
```

Comprobación:

``` powershell
net localgroup "Administradores"
net localgroup "OpenSSH Users"
```

La salida confirmó que `trampa` está en `OpenSSH Users` y no aparece en
`Administradores`. Los miembros del grupo `Administradores` observados
eran `Administrador`, `Administradores de empresas`,
`Admins. del dominio` y `dummyadmin`.

#### Configuración OpenSSH

En `C:\ProgramData\ssh\sshd_config` existe esta directiva:

``` sshconfig
AllowGroups administrators "openssh users"
```

Al final del fichero se dejó el bloque:

``` sshconfig
Match Group "OpenSSH Users"
    ForceCommand powershell.exe -NoProfile -ExecutionPolicy Bypass -File C:/ProgramData/ssh/honeypot.ps1
    PermitTTY no
    AllowTcpForwarding no
    X11Forwarding no
```

Se utilizó `Match Group` en lugar de `Match User` porque el diagnóstico
`sshd -T -C user=trampa,...` devolvía
`ga_init, unable to resolve user blue\\trampa`. La configuración por
grupo se probó correctamente.

Cada vez que se modifica el fichero, validar y reiniciar:

``` powershell
sshd -t
Restart-Service sshd
```

`sshd -t` no muestra salida si la configuración es válida.

#### Script de registro

Se creó `C:\ProgramData\ssh\honeypot.ps1` con este contenido:

``` powershell
$ip = ($env:SSH_CONNECTION -split ' ')[0]
$usuario = $env:USERNAME
$fecha = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

Add-Content -Path "C:\ProgramData\ssh\honeypot.log" -Value "$fecha | usuario=$usuario | ip_origen=$ip"

exit 0
```

También se creó el fichero:

``` powershell
New-Item C:\ProgramData\ssh\honeypot.log -ItemType File -Force
```

Inicialmente el usuario no podía escribir en el log. Se corrigieron los
permisos para conceder modificación a la cuenta `BLUE\trampa`:

``` powershell
icacls "C:\ProgramData\ssh\honeypot.log" /grant "BLUE\trampa:(M)"
```

#### Prueba final satisfactoria

Desde el host `SI`:

``` bash
ssh trampa@192.168.57.11
```

Resultado observado:

``` text
trampa@192.168.57.11's password:
PTY allocation request failed on channel 0
Connection to 192.168.57.11 closed.
```

No se abrió CMD ni PowerShell.

En WindowsServer se comprobó el fichero:

``` powershell
Get-Content C:\ProgramData\ssh\honeypot.log
```

Evidencia obtenida:

``` text
2026-12-02 20:04:32 | usuario=trampa | ip_origen=192.168.57.1
```

Esto demuestra que las credenciales se validan, el acceso interactivo
está bloqueado y el script registra usuario e IP.

**Nota sobre pruebas anteriores:** hubo una prueba confusa contra
`192.168.56.254` que mostró una consola Windows. No usar esa prueba como
evidencia de WindowsServer: la prueba final válida fue contra
`192.168.57.11`. La IP `192.168.56.254` corresponde a LinuxRouter1 según
la topología conocida.

### 6.3. Máquinas pendientes del apartado 3

Todavía hay que revisar los servicios SSH y configurar los usuarios
señuelo correspondientes en:

-   `LinuxServer` (`192.168.56.10`).
-   `LinuxClient` (`192.168.56.101`).
-   `LinuxRouter2` (`192.168.56.253` / `192.168.57.254`).
-   `LinuxBackup` (`192.168.57.10`).
-   `WindowsClient` (`192.168.56.102`).

El PDF habla de los servicios SSH de los equipos Linux y Windows de la
infraestructura. Antes de asumir que todos tienen SSH habilitado,
comprobarlo. Si SSH está desplegado en un host, incluirlo en el alcance
y probarlo.

Para cada equipo Linux, adaptar el procedimiento de LinuxRouter1
comprobando primero el estado del servicio, la cuenta, PAM y la
configuración efectiva de `sshd`. No reutilizar a ciegas UID, grupos o
rutas de otra máquina.

------------------------------------------------------------------------

## 7. Apartado 4 --- Protección de las comunicaciones rsyslog

**Estado: pendiente.**

En este momento existe una configuración de forwarding TCP sin TLS entre
`LinuxRouter1` y `LinuxBackup`:

``` conf
*.* @@192.168.57.10:513
```

El servidor `LinuxBackup` escucha en TCP `513` mediante `imtcp`.

Esta configuración se usó para validar la centralización de logs durante
el apartado 2.2, pero **no cumple el requisito de seguridad del apartado
4**, porque no cifra ni autentica el transporte.

El apartado 4 exige:

-   Que Linux pueda seguir enviando logs al servidor central.
-   Que Windows pueda seguir enviando logs al servidor central.
-   Que se utilicen cifrado y autenticación adecuados.
-   Que el servidor central deje de aceptar el transporte inseguro
    sustituido.

### Trabajo pendiente

1.  Diseñar y configurar TLS en el receptor `LinuxBackup`.
2.  Configurar certificados/CA y autenticación entre emisor y receptor.
3.  Migrar los emisores Linux a TLS.
4.  Configurar el envío desde los equipos Windows que participen en la
    centralización.
5.  Verificar que los registros siguen llegando.
6.  Deshabilitar el listener TCP en claro del puerto `513` una vez
    migrados los emisores.
7.  Probar que el servidor central ya no acepta el transporte inseguro.

No cerrar el puerto o eliminar el receptor actual antes de tener el
transporte TLS probado desde todos los emisores, para no perder la
centralización de logs.

------------------------------------------------------------------------

## 8. Apartado 5 --- Sustitución de NFS para backups

**Estado: pendiente.**

El PDF pide revisar dónde se utiliza NFS, especialmente en los procesos
de copia de seguridad. Si los backups dependen de NFS, deben migrarse a
una alternativa con autenticación y protección de las comunicaciones.

`LinuxBackup` (`192.168.57.10`) es el servidor identificado para copias
de seguridad y logs.

### Trabajo pendiente

1.  Inspeccionar los montajes NFS activos y los ficheros `/etc/fstab` de
    los equipos.
2.  Localizar scripts, timers, cron jobs o servicios que hagan backups
    sobre NFS.
3.  Identificar qué máquinas escriben en el almacenamiento de
    `LinuxBackup`.
4.  Elegir una alternativa segura (por ejemplo, transferencia mediante
    SSH/SFTP/rsync sobre SSH, si encaja con los procesos existentes).
5.  Restringir el acceso a los usuarios y máquinas autorizados.
6.  Migrar los procesos sin perder los backups existentes.
7.  Realizar una copia de prueba y una restauración real.
8.  Documentar la solución y justificarla desde el punto de vista de
    autenticación y confidencialidad.

No asumir que NFS está montado en todos los hosts; comprobarlo equipo
por equipo.

------------------------------------------------------------------------

## 9. Apartado 6 --- Cortafuegos locales

**Estado: pendiente. No se han aplicado reglas de firewall como parte de
esta práctica.**

Hay que configurar cortafuegos locales en todos los hosts Linux y
Windows, aplicando mínimo privilegio.

Antes de escribir reglas:

1.  Inventariar servicios y puertos de cada host.
2.  Identificar quién debe iniciar conexiones hacia cada servicio.
3.  Identificar las conexiones salientes necesarias.
4.  Tener en cuenta VPN, DNS, SSH, rsyslog, backups y tráfico entre
    routers.
5.  Preparar las reglas y un método de recuperación antes de aplicar
    políticas restrictivas.

### Requisito especial para Linux

En los sistemas Linux donde se utilice `iptables`:

-   No utilizar conntrack.
-   Filtrar paquetes con reglas basadas en banderas TCP.
-   Tratar correctamente `SYN`, `ACK`, `RST` y `FIN`.
-   Permitir únicamente el sentido de conexión previsto para cada
    servicio.

Hay que probar que los servicios autorizados siguen funcionando, que los
equipos no autorizados no pueden conectar y que las conexiones salientes
legítimas no se rompen.

**Precaución:** no aplicar una política por defecto `DROP` sin haber
construido y revisado antes todas las reglas. Un error puede cortar SSH
y dejar la VM inaccesible.

------------------------------------------------------------------------

## 10. Apartado 7 --- Verificación final

**Estado: pendiente.**

La práctica exige pruebas y evidencias, no solo comprobar que los
servicios están activos.

Lista de comprobación final:

-   [ ] OpenVPN: autenticación mediante usuario y contraseña local en
    LinuxRouter1.
-   [ ] OpenVPN: eventos de conexión y desconexión de LinuxRouter1
    llegan al servidor central.
-   [ ] OpenVPN: eventos de conexión y desconexión de LinuxServer llegan
    al servidor central.
-   [ ] Eventos: cada registro contiene fecha/hora, usuario, IP VPN, IP
    origen y tipo de evento.
-   [ ] Usuarios señuelo: las credenciales se validan, pero no se
    obtiene sesión interactiva.
-   [ ] Usuarios señuelo: se registra la cuenta y la IP de origen en
    Linux y Windows.
-   [ ] Rsyslog: emisores Linux transmiten mediante canal cifrado y
    autenticado.
-   [ ] Rsyslog: emisores Windows transmiten mediante canal cifrado y
    autenticado.
-   [ ] Rsyslog: el servidor central rechaza el transporte inseguro
    antiguo.
-   [ ] Backups: copia de seguridad realizada mediante la alternativa
    segura.
-   [ ] Backups: restauración comprobada.
-   [ ] Firewall: servicios autorizados accesibles.
-   [ ] Firewall: tráfico no autorizado bloqueado.
-   [ ] Firewall: comunicaciones legítimas iniciadas por los hosts
    siguen funcionando.
-   [ ] Documentadas las pruebas, procedimientos, resultados y
    evidencias.

------------------------------------------------------------------------

## 11. Punto exacto para continuar

La última tarea completada fue el usuario señuelo en `WindowsServer`.

**Última evidencia confirmada (2 de diciembre de 2026):**

``` text
2026-12-02 20:04:32 | usuario=trampa | ip_origen=192.168.57.1
```

Prueba desde `SI`:

``` bash
ssh trampa@192.168.57.11
```

La contraseña se aceptó, SSH rechazó la asignación de PTY y cerró la
conexión. No se abrió CMD ni PowerShell.

### Siguiente paso recomendado

Continuar con el apartado 3 en `LinuxServer`:

1.  Entrar en `LinuxServer` y comprobar si `sshd` está activo.
2.  Revisar si existe ya un usuario `trampa` y si hay alguna cuenta
    `backup` del sistema que no deba tocarse.
3.  Crear el usuario señuelo con contraseña válida y shell
    `/usr/sbin/nologin` si el método de SSH utilizado permite registrar
    el evento sin conceder sesión.
4.  Configurar el registro de usuario e IP de origen.
5.  Probar desde `SI` y comprobar que la autenticación se registra sin
    conceder shell.
6.  Continuar con el resto de hosts Linux/Windows que tengan SSH.

Después, terminar el registro OpenVPN en `LinuxServer` (apartado 2.2), y
abordar los apartados 4, 5 y 6.

**Importante:** en LinuxRouter1 se comprobó que usar `/usr/sbin/nologin`
puede impedir que se ejecute `ForceCommand`. No copiar automáticamente
esa combinación en LinuxServer: estudiar el comportamiento de OpenSSH en
esa máquina y probar la solución antes de darla por válida.

------------------------------------------------------------------------

## 12. Recomendaciones para el siguiente chat / compañero

Puedes proporcionar este documento junto con `practica3.4.pdf` al
siguiente ChatGPT y pedirle que continúe desde el punto exacto indicado.

Instrucciones de trabajo recomendadas:

-   Responder en español, de forma breve y directa.
-   Dar un bloque de comandos cada vez.
-   Indicar siempre en qué máquina se ejecuta cada comando.
-   Esperar la salida antes de pasar al siguiente paso.
-   No asumir IP, nombre de servicio, ruta o configuración: comprobarlos
    primero.
-   No cambiar configuraciones de otros servicios sin necesidad.
-   Mantener una sesión administrativa de respaldo al modificar SSH o
    firewall.
-   No copiar credenciales reales a la documentación compartida.
-   Diferenciar claramente entre «configurado», «probado» y «verificado
    en el servidor central».
-   Seguir el PDF de la práctica como fuente de requisitos.
