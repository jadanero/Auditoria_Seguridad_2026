# Práctica 3.4. Endurecimiento de la infraestructura

**Memoria técnica y guía de estudio**

## 1. Introducción y entorno

El objetivo fue reforzar la autenticación y el registro en las VPN, detectar accesos SSH a cuentas señuelo, cifrar el transporte de logs y copias y limitar el tráfico desde cada equipo. Los comandos de esta memoria son ejemplos cortos para reproducir los cambios. En las comprobaciones se indica qué se observó en el laboratorio.

| Equipo | IPv4 en el laboratorio | Función |
|---|---|---|
| SI | 192.168.56.1 y 192.168.57.1 | Puesto desde el que se administra y se hacen las pruebas. |
| LinuxRouter1 | 192.168.56.254 | Router de salida con NAT y servidor de Trusted y Untrusted. |
| LinuxRouter2 | 192.168.56.253 y 192.168.57.254 | Enrutamiento entre las dos LAN. |
| LinuxServer | 192.168.56.10 | Servidor web, origen de la copia y servidor de Employees. |
| LinuxClient | 192.168.56.101 | Cliente Linux del dominio. |
| WindowsClient1 | 192.168.56.102 | Cliente Windows del dominio. |
| LinuxBackup | 192.168.57.10 | Receptor de logs y servidor Samba. |
| WindowsServer | 192.168.57.11 | Controlador de dominio y DNS de blue.local. |
| OpenVAS | 192.168.56.11 | Monitorización. Su web escucha en el bucle local. |

**Antes de replicar.** Sustituye las IP, los nombres de interfaz, el dominio y las rutas por los de la nueva instalación. Comprueba qué IP de origen observa el receptor después de una VPN o del NAT. En Linux, parte de **ip -br -4 addr**, **ip -4 route** y **sudo ss -lntup**. En Windows, usa **Get-NetConnectionProfile**, **Get-NetIPAddress -AddressFamily IPv4** y **Get-NetTCPConnection -State Listen**.

### Qué hizo cada uno

| Apartado | Traspaso del compañero, 2 de diciembre | Trabajo posterior del alumno |
|---|---|---|
| 2. OpenVPN | PAM en Trusted. Scripts y pruebas locales de eventos en LinuxRouter1. Receptor provisional TCP 513. | Revisó PAM, incorporó Employees, recuperó el paso entre redes y verificó los seis eventos en LinuxBackup. |
| 3. Señuelos | Señuelo local y comando forzado en LinuxRouter1. Primera configuración comprobada en WindowsServer. | Extendió las pruebas a siete equipos y ajustó las reglas por grupo del dominio y la denegación de sesiones. |
| 4–6. TLS, copias y cortafuegos | El traspaso identificaba estos puntos como pendientes. | Migró los emisores a TLS, recuperó la copia cifrada por SMB y configuró cortafuegos IPv4 en Linux y Windows. |

## 2. Autenticación y registro de OpenVPN

### 2.1. PAM en Trusted

Trusted, en LinuxRouter1, conserva el certificado de cliente y añade usuario y contraseña mediante PAM. Untrusted y Employees conservan su autenticación anterior. La contraseña del usuario VPN y la frase que protege la clave privada son solicitudes distintas.

**Servidor.** Si la cuenta todavía no existe, créala en el router y asigna la contraseña de forma interactiva:

```bash
sudo useradd -M -s /usr/sbin/nologin vpnuser
sudo passwd vpnuser
```

En **/etc/pam.d/openvpn**:

```text
auth    required pam_unix.so
account required pam_unix.so
```

En **/etc/openvpn/server/trusted.conf**, añade el plugin. Confirma su ruta con **find /usr/lib -name openvpn-plugin-auth-pam.so**:

```text
plugin /usr/lib/x86_64-linux-gnu/openvpn/plugins/openvpn-plugin-auth-pam.so openvpn
username-as-common-name
```

Añade **auth-user-pass** y **auth-nocache** al perfil **trusted.ovpn**. Reinicia y prueba:

```bash
# LinuxRouter1
sudo systemctl restart openvpn-server@trusted
sudo journalctl -u openvpn-server@trusted -n 25

# SI, desde el directorio del perfil
sudo openvpn --config trusted.ovpn
```

**Resultado observado.** Trusted aceptó a **vpnuser**, verificó el certificado **client-trusted** y asignó **192.168.58.2**. La prueba con el usuario **openvpn** devolvió **AUTH_FAILED**. No consta una prueba separada con contraseña incorrecta para **vpnuser**.

### 2.2. Registro de conexiones y desconexiones

Cada instancia llama a un script al conectar y desconectar. El script entrega el evento a **logger** y rsyslog lo envía a LinuxBackup. Se puede validar primero el registro local y después el remoto.

Guarda este patrón como **/usr/local/sbin/openvpn-event.sh**, con propietario root y permiso de ejecución. En LinuxServer el fichero utilizado se llamó **openvpn-employees-event.sh**. El patrón simplifica el formato original y recoge los mismos campos IPv4:

```bash
#!/bin/sh
logger -p authpriv.notice -t OPENVPN -- \
  "fecha=$(date -Is) evento=$script_type usuario=$common_name \
ip_vpn=$ifconfig_pool_remote_ip ip_origen=$trusted_ip"
```

En **trusted.conf**, **untrusted.conf** y **employees.conf** añade las directivas con la ruta correspondiente. Aplica **sudo chmod 755** al script y reinicia cada instancia.

```text
script-security 2
client-connect /usr/local/sbin/openvpn-event.sh
client-disconnect /usr/local/sbin/openvpn-event.sh
```

Trusted y Untrusted escuchan en LinuxRouter1 por UDP **1194** y **1195**. Employees escucha en LinuxServer por UDP **1196** y se inicia después de conectar Trusted o Untrusted. En SI se probó la ruta temporal **--route 192.168.56.10 255.255.255.255 vpn_gateway** en la VPN exterior. Comprueba el camino con **ip -4 route get 192.168.56.10**. Si esa ruta desvía el SSH de administración, usa la consola de LinuxServer.

**Prueba.** Conecta, cierra la VPN y busca ambas marcas. En UDP el registro de desconexión puede aparecer al vencer el temporizador.

```bash
# Servidor VPN, comprobar el registro local
sudo journalctl -t OPENVPN -n 10

# LinuxBackup, comprobar el fichero de cada servidor
cd /var/log/remote
sudo grep -E 'client-connect|client-disconnect' \
  192.168.56.254/linuxrouter1/OPENVPN.log \
  192.168.56.10/linuxserver/OPENVPN.log
```

| VPN | Identidad registrada | IP del túnel | Origen visto por el servidor | Alta y baja del 08/12/2026 |
|---|---|---|---|---|
| Trusted | vpnuser | 192.168.58.2 | 192.168.56.1 | 16:34:13 y 16:39:52 |
| Untrusted | client-untrusted | 192.168.59.2 | 192.168.56.1 | 16:41:16 y 16:45:46 |
| Employees | employees-client | 192.168.60.2 | 192.168.58.2 | 17:37:19 y 17:41:49 |

En Trusted, **common_name** contiene el usuario PAM gracias a **username-as-common-name**. En Untrusted y Employees identifica el certificado. El origen interior observado en Employees era la IP de Trusted. Los seis eventos corresponden al receptor inicial TCP 513. Tras la migración se comprobó que mensajes nuevos con la etiqueta **OPENVPN** llegaban por TLS desde los dos servidores.

## 3. Usuarios señuelo en SSH

**Objetivo.** OpenSSH registra la validación de la credencial junto con la IP de origen y rechaza shell, ejecución de comandos o redirecciones. En la práctica, el registro **Accepted password** seguido de un fallo de canal fue la evidencia habitual. Usa una credencial exclusiva del laboratorio y asígnala de forma interactiva.

1. **Cuenta local Linux.** Si es necesaria, créala con **sudo useradd -M -s /usr/sbin/nologin trampa** y **sudo passwd trampa**. Comprueba su origen con **getent -s files passwd trampa**.
2. **Cuenta del dominio.** Reutiliza `BLUE\trampa` en los hosts que resuelvan Active Directory y añádela a un grupo de seguridad dedicado, **ssh-honeypot-lc** en este laboratorio. Comprueba en Linux con **id 'trampa@blue.local'**. En LinuxServer y LinuxRouter1 coexistían identidades locales y de dominio y se probaron por separado.
3. **Regla OpenSSH.** Usa **Match User trampa** para la cuenta local o **Match Group** con el nombre que resuelve el host para cuentas de dominio. En WindowsServer se usó **Match Group blue\ssh-honeypot-lc**. Revisa también las reglas de admisión, como **AllowGroups**. Si la cuenta y el grupo ya existen, la asociación se hace en el controlador de dominio:

```powershell
Add-ADGroupMember -Identity 'ssh-honeypot-lc' -Members 'trampa'
Get-ADGroupMember -Identity 'ssh-honeypot-lc'
```

```text
Match User trampa
    PasswordAuthentication yes
    AuthenticationMethods password
    MaxSessions 0
    DisableForwarding yes
```

**MaxSessions 0** impide abrir canales de sesión, incluso para ejecutar un comando o acceder a un subsistema. **DisableForwarding yes** bloquea redirecciones. Mantén una sesión administrativa de respaldo al validar la configuración.

**Excepción conservada en LinuxRouter1.** El señuelo local de mi compañero usa **ForceCommand /usr/local/sbin/honeypot-ssh.sh**, **PermitTTY no** y **DisableForwarding yes**. La shell local es **/bin/sh** para que sshd invoque el comando forzado. El script registra usuario e IP y termina. **MaxSessions 0** impediría que se ejecutara ese script, así que las identidades de dominio se trataron en un bloque aparte.

**Evolución en WindowsServer.** El traspaso incluía un comando forzado de PowerShell y un fichero específico de registro. La configuración final se comprobó con el grupo de dominio y la denegación de sesiones. La evidencia está en **OpenSSH/Operational**.

```bash
# Linux, validar y revisar una identidad de ejemplo
sudo /usr/sbin/sshd -t
sudo /usr/sbin/sshd -T -C user=trampa,host=si,addr=192.168.56.1 \
  | grep -E 'maxsessions|disableforwarding|forcecommand'
sudo systemctl reload ssh

# SI, ejemplo contra WindowsServer con la cuenta del dominio
ssh -l 'blue\trampa' 192.168.57.11 whoami
```

En Windows, valida con **sshd -t** y reinicia con **Restart-Service sshd**. En Linux, busca **trampa** en **sudo journalctl -u ssh.service -n 50**. En Windows:

```powershell
Get-WinEvent -LogName 'OpenSSH/Operational' -MaxEvents 30 |
    Where-Object { $_.Message -match 'trampa' } |
    Select-Object -First 5 TimeCreated, Message
```

**Resultado observado.** Se comprobó el señuelo en LinuxRouter1, LinuxRouter2, LinuxServer, LinuxClient, LinuxBackup, WindowsServer y WindowsClient1. En LinuxRouter1 se vio además **HONEYPOT** con origen **192.168.56.1**. WindowsServer registró **Accepted password** para `blue\trampa` desde **192.168.57.1** y rechazó el canal. OpenVAS participó en logs y cortafuegos. No consta una prueba específica de señuelo SSH en esa VM.

## 4. Protección de las comunicaciones de rsyslog

LinuxBackup pasó de recibir logs en **TCP 513 en claro** a **TLS mutuo en TCP 6514**. Cada equipo presenta un certificado propio y conserva su clave privada. Los emisores Linux usan rsyslog con GnuTLS. Los Windows usan NXLog con **om_ssl**. LinuxBackup valida la CA y el nombre del emisor mediante **x509/name**.

### 4.1. CA y certificados

En SI se creó una CA propia con clave cifrada. Para replicarlo, genera una clave y una solicitud CSR por equipo. La CA firma las solicitudes y devuelve el certificado firmado y el certificado público de la CA. Protege las claves con permisos Linux o ACL de Windows y limita el acceso a la cuenta del servicio.

```bash
# En SI, crear la CA una sola vez
umask 077
openssl req -x509 -newkey rsa:3072 -days 3650 -sha256 \
  -keyout ca.key -out ca.crt -subj '/CN=SI Rsyslog Lab CA' \
  -addext 'basicConstraints=critical,CA:TRUE,pathlen:0' \
  -addext 'keyUsage=critical,keyCertSign,cRLSign'
```

```bash
# En cada host, desde un directorio restringido
umask 077
openssl req -new -newkey rsa:3072 -nodes \
  -keyout equipo.key -out equipo.csr -subj '/CN=equipo.blue.local'
```

```bash
# En SI, para cada CSR recibido
openssl req -in equipo.csr -noout -verify -subject
openssl x509 -req -in equipo.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -days 365 -sha256 -extfile equipo.ext -out equipo.crt
openssl verify -CAfile ca.crt equipo.crt
```

El fichero de extensiones de un **emisor** contiene:

```text
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=clientAuth
subjectAltName=DNS:equipo.blue.local
```

Para **LinuxBackup** usa **serverAuth** y **subjectAltName=DNS:linuxbackup.blue.local,IP:192.168.57.10**. En Windows se llevaron a SI solicitudes en DER. OpenSSL puede inspeccionarlas con **openssl req -inform DER -in equipo.csr.der -noout -verify -subject**. Si las quieres firmar con el comando anterior, conviértelas a PEM con **openssl req -inform DER -in equipo.csr.der -out equipo.csr**. Para reproducir la solicitud en Windows puedes generar la clave y la CSR con OpenSSL disponible localmente. Conserva la clave de la CA en SI. En el laboratorio, una firma fallida dejó un certificado vacío. Se repitió la firma y se verificó el certificado antes de copiarlo.

### 4.2. Receptor y emisores

En Linux con Debian, instala **rsyslog-gnutls**. Este ejemplo reúne las piezas del receptor. Los nombres autorizados corresponden a los siete emisores del laboratorio.

```text
global(
  DefaultNetstreamDriverCAFile="/etc/rsyslog.d/tls/ca.crt"
  DefaultNetstreamDriverCertFile="/etc/rsyslog.d/tls/linuxbackup.crt"
  DefaultNetstreamDriverKeyFile="/etc/rsyslog.d/tls/linuxbackup.key"
)
module(load="imtcp" StreamDriver.Name="gtls"
       StreamDriver.Mode="1" StreamDriver.AuthMode="x509/name")
template(name="RutaRemota" type="string"
  string="/var/log/remote/%FROMHOST-IP%/%HOSTNAME%/%PROGRAMNAME%.log")
ruleset(name="remotosTLS") {
  action(type="omfile" dynaFile="RutaRemota")
}
input(type="imtcp" address="192.168.57.10" port="6514"
      ruleset="remotosTLS"
      PermittedPeer=["linuxrouter1.blue.local","linuxrouter2.blue.local",
        "linuxserver.blue.local","linuxclient.blue.local",
        "openvas.blue.local","windowsserver.blue.local",
        "windowsclient1.blue.local"])
```

Durante la migración se probó TLS antes de retirar TCP 513. Si **imtcp** ya está cargado en otro fichero, unifica la carga al retirar el receptor antiguo. En un emisor Linux, define las tres rutas de CA, certificado y clave con el mismo bloque **global**, usando los archivos de ese emisor. El envío se configura así:

```text
action(type="omfwd" target="192.168.57.10" port="6514" protocol="tcp"
       StreamDriver="gtls" StreamDriverMode="1"
       StreamDriverAuthMode="x509/name"
       StreamDriverPermittedPeers="linuxbackup.blue.local")
```

En Windows, edita la salida de `C:\Program Files\nxlog\conf\nxlog.conf`. Conserva el nombre del bloque (**out** o **remoto** en el laboratorio), su ruta y el formato syslog previo. El fragmento muestra los parámetros TLS:

```text
Module om_ssl
Host 192.168.57.10
Port 6514
CAFile C:\Program Files\nxlog\certs-rsyslog\ca.crt
CertFile C:\Program Files\nxlog\certs-rsyslog\windowsclient1.crt
CertKeyFile C:\Program Files\nxlog\certs-rsyslog\windowsclient1.key
AllowUntrusted FALSE
```

La clave privada de NXLog debe ser legible por el servicio, que aquí se ejecuta como LocalSystem. **AllowUntrusted FALSE** mantiene la comprobación de confianza en la CA. Para exigir también el nombre del receptor en NXLog, comprueba que la versión instalada admite esa opción. LinuxBackup sí verificó la identidad del emisor por nombre.

### 4.3. Comprobaciones y recuperación tras el arranque

Valida rsyslog con **sudo rsyslogd -N1** y reinícialo con **sudo systemctl restart rsyslog**. Para validar NXLog, desde PowerShell como administrador:

```powershell
$raiz = 'C:\Program Files\nxlog'
& "$raiz\nxlog.exe" -c "$raiz\conf\nxlog.conf" -v
Restart-Service nxlog
```

```bash
# Emisor Linux
logger -t FW_TEST -- 'prueba-tls-linux'

# LinuxBackup
sudo ss -lntp 'sport = :6514'
sudo grep -RFn 'prueba-tls-linux' /var/log/remote
```

```powershell
# Emisor Windows
$marca = 'prueba-tls-windows'
eventcreate.exe /L APPLICATION /T INFORMATION `
    /ID 101 /SO NXLogTLS /D $marca
```

Busca el texto exacto del evento en **/var/log/remote/<IP-del-emisor>**. Se comprobó la recepción desde los siete emisores. Desde SI, el puerto TCP 513 rechazó la conexión. Un **openssl s_client** sin certificado cliente produjo en LinuxBackup **did not provide a certificate**. En WindowsClient1 quedó registrado el evento **prueba-nxlog-windowsclient1-20261210-084138**.

**Incidencia de arranque.** Rsyslog estaba activo, pero TCP 6514 no escuchaba. **Cannot assign requested address** indicaba que la IP aún no estaba disponible. Se añadió este ajuste a **/etc/systemd/system/rsyslog.service.d/10-networking.conf**:

```ini
[Unit]
Wants=networking.service
After=networking.service
```

Después de **sudo systemctl daemon-reload** y un reinicio de LinuxBackup, se confirmó que la interfaz se configuraba antes de rsyslog y que TCP 6514 abría automáticamente. Adapta la dependencia al servicio que configure la IP en la nueva máquina. También se puso **$MaxMessageSize 32k** al principio de **/etc/rsyslog.conf** tras detectar un mensaje de Windows de 8.786 bytes truncado. Se validó la nueva configuración y la llegada de un evento posterior. No se repitió una prueba de tamaño controlado.

## 5. Sustitución de NFS en las copias

**Qué se encontró.** LinuxServer y LinuxClient aún tenían un montaje NFS en **/etc/fstab**. LinuxBackup conservaba el repositorio histórico de Alice. La tarea activa de copia web ya estaba programada para Samba y fallaba: faltaban el recurso publicado y el fichero de credenciales, y el router bloqueaba TCP 445 hacia LinuxBackup.

**Solución aplicada.** Se recuperó el repositorio incremental de la web sobre SMB 3 cifrado. El recurso Samba se limita a LinuxServer y a la cuenta **backupweb**. Se retiraron los montajes NFS heredados en ambos clientes. En LinuxBackup se conservó la exportación histórica y sus datos. En la prueba del cortafuegos, TCP 2049 quedó bloqueado desde SI.

### Configuración y comprobación

En **LinuxBackup**, adapta el siguiente recurso de **/etc/samba/smb.conf**. La cuenta de Samba **backupweb** debe existir y tener acceso al directorio. En este laboratorio, `LINUXBACKUP\backupweb` identifica la cuenta local de Samba en un servidor miembro de dominio.

```ini
[BackupsLinuxServer]
   path = /srv/samba/backups_linuxserver
   valid users = LINUXBACKUP\backupweb
   hosts allow = 192.168.56.10
   hosts deny = ALL
   browseable = no
   read only = no
   guest ok = no
   create mask = 0600
   directory mask = 0700
   server smb encrypt = required
```

Si la cuenta local existe y falta su contraseña en Samba, usa **sudo smbpasswd -a backupweb** en LinuxBackup. Valida con **sudo testparm -s** y recarga con **sudo systemctl reload smbd**. Permite TCP 445 desde LinuxServer en el trayecto. En **LinuxServer**, crea **/root/.smb-backupweb** con los campos **username**, **password** y **domain** y aplícale **sudo chmod 600 /root/.smb-backupweb**. El montaje usa CIFS, **vers=3.0** y **seal**. Para una prueba manual:

```bash
sudo mkdir -p /opt/backups_remote
sudo mount -t cifs //192.168.57.10/BackupsLinuxServer \
  /opt/backups_remote -o credentials=/root/.smb-backupweb,vers=3.0,seal
findmnt /opt/backups_remote
```

Si haces persistente el montaje, adapta la entrada CIFS existente en **/etc/fstab** y conserva las opciones de montaje de red. El script instalado, **/usr/local/sbin/backup-web.sh**, verifica el montaje CIFS antes de escribir para evitar copiar al disco local por error. La tarea **/etc/cron.d/backup-web** está programada a las **03:00**. El script heredado contiene un ajuste de caché CIFS específico del laboratorio. Para reconstruir la tarea en otro equipo, el comando de copia es el siguiente. Ponlo después de verificar en el script que el destino está montado como CIFS.

```bash
sudo rdiff-backup --api-version 201 backup /var/www/html \
  /opt/backups_remote/web-prueba-sin-cache
```

```bash
# LinuxServer, ejecutar la copia que ya está instalada
sudo /usr/local/sbin/backup-web.sh
repo=/opt/backups_remote/web-prueba-sin-cache
sudo rdiff-backup --api-version 201 list increments "$repo"

# Recuperar un fichero a un directorio temporal
destino=$(mktemp -d)
sudo rdiff-backup --api-version 201 restore --at now \
  "$repo/images/pakemonlogo.png" "$destino/pakemonlogo.png"
sudo cmp /var/www/html/images/pakemonlogo.png "$destino/pakemonlogo.png"
```

**Resultado observado.** En LinuxBackup, **sudo smbstatus --shares** mostró cifrado **AES-128-CCM** y firma **AES-128-CMAC**. La copia del **09/12/2026 a las 10:55** finalizó y apareció un nuevo espejo. La restauración del PNG devolvió el mismo contenido con **cmp** y el mismo SHA-256 en ambos archivos. Se restauró en un directorio temporal, separado de la web activa.

## 6. Cortafuegos locales IPv4

Se identificaron los servicios, sus orígenes y sus destinos antes de aplicar reglas. En Linux se aplicó la política **DROP** en INPUT, OUTPUT y FORWARD. En Windows se usó el perfil **Domain** con entrada por defecto bloqueada y reglas específicas de ámbito IPv4.

| Equipo | Flujos principales que explican sus reglas |
|---|---|
| LinuxClient | SSH desde SI y Employees. Salidas de dominio y TLS. Ruta de retorno a 192.168.60.0/24 por LinuxServer. |
| LinuxServer | SSH de administración y web. Employees entra por UDP 1196 desde Trusted y Untrusted. Desde Employees solo se reenvía SSH hacia los clientes. Salidas de dominio, SMB y TLS. |
| LinuxRouter1 | VPN externas, NAT, rutas entre redes y reenvío permitido hacia web y Employees. DNS específico de OpenVAS y rsync TCP 873 hacia el feed. |
| LinuxRouter2 | Tránsito hacia el dominio y LinuxBackup. Desde LinuxServer, TCP 445 y 6514 a LinuxBackup. Administración desde SI. |
| LinuxBackup | SSH desde SI, TLS desde emisores autorizados y SMB desde LinuxServer y WindowsClient1. Salida de dominio, incluido RPC hacia WindowsServer. |
| OpenVAS | SSH desde SI para el túnel web, DNS hacia 10.0.2.3 y TLS hacia LinuxBackup. El feed TCP 873 queda limitado a gvm y a la IPv4 observada del servidor. |
| WindowsServer | Administración y web acotadas a SI. DNS, Kerberos, LDAP, SMB y RPC limitados a orígenes autorizados según el servicio. NXLog hacia LinuxBackup. |
| WindowsClient1 | SSH desde SI y Employees. Bloqueos IPv4 de entrada en TCP 135 y TCP/UDP 7680. Salidas de dominio, SMB y NXLog comprobadas. |

**Puertos de referencia.** Para el dominio se permitieron DNS (TCP/UDP 53), Kerberos (88 y 464), LDAP (389), SMB (TCP 445) y catálogo global (TCP 3268), según equipo y sentido. En los pares que lo necesitaban se incluyeron el asignador RPC (TCP 135) y los puertos TCP dinámicos de Windows (49152–65535). En otra red, confirma esos rangos antes de autorizarlos. Los logs usan TCP 6514 y el NTP usa UDP 123.

### 6.1. iptables y banderas TCP

Al iniciar una conexión, el cliente envía SYN y el servidor responde SYN+ACK. En el tráfico posterior se permiten las combinaciones necesarias de ACK, FIN y RST en ambos sentidos. La IP, el puerto y la interfaz limitan dónde se acepta cada combinación. El filtro por banderas inspecciona el paquete de forma individual.

El ejemplo es un **fragmento** con la entrada SSH desde SI y su respuesta. En el fichero de cada máquina añade el resto de flujos inventariados antes de aplicar **DROP**, en especial DNS, hora, copias, VPN y logs según su función.

```text
*filter
:INPUT DROP [0:0]
:OUTPUT DROP [0:0]
:FORWARD DROP [0:0]
:INICIO - [0:0]
:RESPUESTA - [0:0]
:DATOS - [0:0]

-A INPUT -i lo -j ACCEPT
-A OUTPUT -o lo -j ACCEPT
-A INPUT -i enp0s3 -s 192.168.56.1 -p tcp --dport 22 -j INICIO
-A OUTPUT -o enp0s3 -d 192.168.56.1 -p tcp --sport 22 -j RESPUESTA

-A INICIO -p tcp --tcp-flags SYN,ACK,FIN,RST SYN -j ACCEPT
-A INICIO -j DATOS
-A RESPUESTA -p tcp --tcp-flags SYN,ACK,FIN,RST SYN,ACK -j ACCEPT
-A RESPUESTA -j DATOS
-A DATOS -p tcp --tcp-flags SYN,ACK,FIN,RST ACK -j ACCEPT
-A DATOS -p tcp --tcp-flags SYN,ACK,FIN,RST FIN,ACK -j ACCEPT
-A DATOS -p tcp --tcp-flags SYN,ACK,FIN,RST RST -j ACCEPT
-A DATOS -p tcp --tcp-flags SYN,ACK,FIN,RST RST,ACK -j ACCEPT
COMMIT
```

Para una conexión saliente, el inicio va en OUTPUT y la respuesta en INPUT. En un router ambas van en FORWARD, intercambiando las interfaces y el sentido. Para UDP usa reglas de ida y vuelta con los puertos correspondientes. Las reglas finales Linux autorizan tráfico sin **-m conntrack**. LinuxRouter1 conserva su tabla NAT.

```bash
# Debian, herramientas de prueba y persistencia
sudo apt install iptables iptables-persistent

# Validar, aplicar y comprobar una sesión nueva antes de confirmar
sudo iptables-restore --test reglas.v4
sudo iptables-apply -t 180 reglas.v4

# Guardar la política activa, incluidas otras tablas como NAT
sudo install -d /etc/iptables
sudo sh -c 'umask 077; iptables-save > /etc/iptables/rules.v4'
sudo systemctl enable netfilter-persistent
```

**Detalles que ahorran tiempo.** En LinuxClient fue necesaria una ruta de retorno a Employees. El comando de prueba fue **sudo ip route replace 192.168.60.0/24 via 192.168.56.10 dev enp0s3**. Se hizo persistente con ifupdown. Si **iptables-restore** falla con **multiport**, usa **--sport** o **--dport** en singular para el rango del otro extremo. Si una regla combina una lista de IP con una condición negada, sepárala en reglas individuales. Antes de guardar el filtro de un router comprueba también su NAT.

### 6.2. Windows y pruebas funcionales

En PowerShell como administrador, exporta la política previa con **netsh advfirewall export firewall-antes.wfw**. Usa **Get-NetFirewallRule -PolicyStore ActiveStore** para localizar todas las reglas de un servicio. Modifica las reglas amplias por su nombre exacto. En WindowsServer había dos reglas SSH. Ejemplo para WindowsClient1:

```powershell
$regla = 'OpenSSH-Server-In-TCP'
$origenes = '192.168.56.1', '192.168.60.0/24'
Set-NetFirewallRule -Name $regla -RemoteAddress $origenes
Get-NetFirewallRule -PolicyStore ActiveStore -Name $regla |
    Get-NetFirewallAddressFilter
```

Ambos Windows tienen bloqueos de salida hacia LinuxBackup para los puertos heredados de syslog y NFS/RPC. El patrón siguiente reproduce un bloqueo IPv4 concreto. Sustituye el destino y el puerto según el servicio retirado:

```powershell
$regla = 'SI-Bloquear-Syslog-Antiguo'
$params = @{
    DisplayName = $regla
    Profile = 'Domain'
    Direction = 'Outbound'
    Action = 'Block'
    Protocol = 'TCP'
    RemoteAddress = '192.168.57.10'
    RemotePort = 513
}
New-NetFirewallRule @params
```

**Límite del despliegue.** En ambos Windows la salida general de Domain quedó en **Allow**. El bloqueo predeterminado del perfil se aplica a ambas familias de direcciones. Para mantener el alcance IPv4 acordado se dejaron restricciones por dirección y servicio. El mínimo privilegio general de salida en Windows queda parcial.

**Cómo probar.** Usa una sesión nueva por el camino autorizado y una prueba desde un origen que deba quedar bloqueado. Comprueba primero la ruta con **ip -4 route get <destino>**. Una conexión TCP solo confirma que responde el puerto. Para acreditar el servicio, inicia sesión, lee el recurso SMB o demuestra la llegada de un evento.

```bash
# SI, ejemplo de prueba directa desde la LAN del cliente
nc -nvz -w 3 192.168.56.102 22
nc -nvz -w 3 192.168.56.102 445
```

## 7. Validación final y evidencias

| Prueba | Evidencia observada |
|---|---|
| VPN y PAM | Trusted aceptó a vpnuser, asignó una IP del túnel y registró PAM. La identidad openvpn fue rechazada. |
| Eventos de VPN | Los seis eventos de alta y baja quedaron registrados en LinuxBackup con fecha, identidad, IP VPN, origen y tipo de evento. |
| Señuelos SSH | En siete equipos se documentó autenticación aceptada y acceso efectivo bloqueado. En LinuxRouter1 quedó la marca HONEYPOT y en Windows se comprobó OpenSSH/Operational. OpenVAS carece de evidencia específica de señuelo. |
| Syslog seguro | Se recibieron mensajes de emisores Linux y Windows. TCP 513 rechazó la conexión y rsyslog rechazó a un cliente sin certificado. Tras reiniciar LinuxBackup, rsyslog abrió TCP 6514 por sí solo. |
| Copia y restauración | SMB mostró cifrado AES-128-CCM. rdiff-backup completó la copia y restauró un PNG con el mismo contenido y la misma suma SHA-256. |
| Cortafuegos Linux | Tras reiniciar LinuxRouter1, Trusted y Untrusted mantuvieron el acceso web y Employees llegó a ambos clientes por TCP 22 sobre las dos VPN. Tras reiniciar LinuxRouter2, DNS, SMB y TLS siguieron accesibles. OpenVAS cargó sus reglas y gvm conservó el acceso al catálogo rsync. |
| Cortafuegos Windows | WindowsServer conservó SSH e IIS desde SI. WindowsClient1 conservó SSH desde SI y Employees. Desde SI, TCP 135, 445 y 7680 del cliente agotaron el tiempo de espera. SYSVOL se pudo listar con `BLUE\dummyadmin`. En ambos Windows hay bloqueos de salida específicos con salida general en Allow. |

### Qué explicar en el examen

1. **Autenticación y autorización.** PAM valida la cuenta en Trusted. OpenSSH puede aceptar la contraseña de un señuelo y luego rechazar su sesión.
2. **Qué demuestra la prueba.** Un puerto abierto indica conectividad. Un mensaje recibido, una sesión autorizada o un fichero restaurado acreditan que el servicio cumple su función.
3. **Qué se adapta a otra red.** Identifica equipos, rutas, interfaces, puertos y orígenes reales. Comprueba las dependencias de arranque y conserva una sesión de administración mientras aplicas el filtro.
4. **Cómo aislar un fallo.** Revisa primero si el equipo está encendido y el servicio escucha, después la ruta y el firewall, y al final la autenticación o el certificado. El error de NXLog se resolvió comprobando el listener de LinuxBackup. Los clientes de Employees inicialmente no respondían en una prueba porque ambas VM estaban apagadas.

### Fuentes

- *Práctica 3.4. Endurecimiento de la seguridad en la infraestructura*, apartados 1 a 7. Enunciado del laboratorio.
- *Traspaso Práctica 3.4 SI*, versión del 2 de diciembre de 2026. Configuración inicial y evidencias del compañero.
- *Práctica 3.4. Punto de reanudación*, 8 de diciembre de 2026, y salidas de terminal del laboratorio del 8 al 10 de diciembre de 2026. Evidencias de la continuación.
- [rsyslog, módulo omfwd](https://docs.rsyslog.com/doc/configuration/modules/omfwd.html) y [directivas globales](https://docs.rsyslog.com/doc/configuration/global/index.html).
- [NXLog Community Edition, manual de referencia](https://docs.nxlog.co/ce/v3.1/index.html).
- [Microsoft Learn, configuración de perfiles del Firewall de Windows](https://learn.microsoft.com/en-us/powershell/module/netsecurity/set-netfirewallprofile).
