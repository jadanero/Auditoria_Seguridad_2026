# Práctica 2.4 — Apuntes básicos

## Parte 1. Lo que pide la práctica

### 1. Ampliación del disco de Host

**Se pedía:** aprovechar los 20 GB añadidos y obtener unos 146G de capacidad.

**Cómo lo hicimos:** el disco `/dev/sda` tenía 148G, pero la partición raíz `/dev/sda2` solo ocupaba 128G.

En Host, como `si`:

```bash
sudo parted /dev/sda unit GiB print free
sudo growpart /dev/sda 2
sudo resize2fs /dev/sda2
```

En `parted` aceptamos `Fix` para ajustar la GPT.

- `growpart` amplía la partición.
- `resize2fs` amplía el sistema de archivos ext4.

**Comprobación:**

```bash
lsblk
df -hT /
```

La partición pasó a ocupar 148G y el sistema de archivos mostró **146G**.

### 2. Integración de los equipos con el AD

**Se pedía:** incorporar LinuxClient, LinuxServer, LinuxBackup, WindowsClient y ambos routers al dominio de WindowsServer.

**Nuestro sistema:**

| Elemento | Valor |
|---|---|
| Dominio | `blue.local` |
| Nombre corto | `BLUE` |
| Controlador de dominio y DNS | `192.168.57.11` |
| Nombre del servidor | `windowsserver.blue.local` |

En Linux configuramos el DNS hacia WindowsServer y comprobamos la sincronización horaria. Usamos **realmd, adcli y SSSD**:

```bash
sudo /usr/sbin/realm discover blue.local

sudo /usr/sbin/realm join --client-software=sssd \
    --membership-software=adcli --user=Administrador blue.local
```

**Comprobaciones:**

```bash
sudo adcli testjoin
id 'dummyadmin@blue.local'
```

La unión se validó y los usuarios del AD se reconocieron. También probamos el acceso por SSH.

En WindowsClient comprobamos su pertenencia al dominio:

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain
```

Resultado: `blue.local` y `PartOfDomain = True`.

En ambos routers comprobamos después de reiniciar que se conservaban el DNS, la unión, las rutas y el reenvío IPv4:

```bash
cat /etc/resolv.conf
sudo adcli testjoin
ip route
sudo /usr/sbin/sysctl net.ipv4.ip_forward
```

El reenvío devolvió `1`.

### 3. Gestión de contraseñas con pass

**Se pedía:** guardar las credenciales en Host y generar contraseñas distintas y seguras para las cuentas locales de mantenimiento.

**Cómo lo hicimos:** como usuario `si`, instalamos `pass`, creamos una clave GPG protegida con la contraseña indicada en el enunciado e inicializamos el almacén.

```bash
gpg --full-generate-key
pass init IDENTIFICADOR_CLAVE_GPG
pass generate infraestructura/linuxbackup/mantenimiento 24
```

Cada entrada contiene:

```text
contraseña
usuario: localdummyadmin
equipo: linuxbackup
```

Guardamos las cuentas del AD y las cuentas locales de mantenimiento de las seis máquinas miembro.

**Comprobación:**

```bash
pass ls infraestructura
pass show RUTA_DE_LA_ENTRADA
```

Comprobamos que las entradas existen y permiten recuperar las credenciales. La contraseña protectora del almacén no se reutiliza para las cuentas.

### 4. Administradores locales y del dominio

**Se pedía:** una cuenta local `localdummyadmin` para mantenimiento si falla el AD y un usuario `dummyadmin` del AD con privilegios administrativos.

**Cómo lo hicimos en Linux:**

```bash
sudo adduser localdummyadmin
sudo usermod -aG sudo localdummyadmin
```

Para `dummyadmin` del AD creamos una regla en `/etc/sudoers.d/dummyadmin-ad`, con permisos `440`.

| Equipos | Regla |
|---|---|
| LinuxClient, LinuxServer y LinuxRouter1 | `dummyadmin ALL=(ALL:ALL) ALL` |
| LinuxBackup y LinuxRouter2 | `dummyadmin@blue.local ALL=(ALL:ALL) ALL` |

Validamos las reglas:

```bash
sudo /usr/sbin/visudo -cf /etc/sudoers
```

En WindowsClient creamos `localdummyadmin` y lo añadimos a Administradores. Añadimos también `BLUE\dummyadmin`. En WindowsServer, el usuario del AD ya pertenecía a Administradores.

**Comprobaciones:** entramos con las cuentas por SSH y ejecutamos:

```bash
whoami
id
sudo whoami
```

`sudo whoami` devolvió `root`. También comprobamos escritura en la carpeta personal.

En Windows:

```powershell
whoami
whoami /groups
```

Se mostró la identidad correcta, Administradores habilitado y nivel de integridad alto.

**Excepción:** WindowsServer es controlador de dominio y no admite una cuenta local normal `localdummyadmin`. Su recuperación DSRM quedó pendiente. Host queda fuera de la creación de esta cuenta.

### 5. Usuarios y grupos del AD

**Se pedía:** crear estos grupos y usuarios:

| Grupo | Usuarios |
|---|---|
| Developers | dev1–dev4 |
| Employees | emp1–emp4 |
| BackupAdmins | bak1–bak2 |
| NetAdmins | net1–net2 |

**Cómo lo hicimos:** desde PowerShell de WindowsServer usamos:

```powershell
New-ADGroup
New-ADUser
Add-ADGroupMember
```

Generamos y guardamos sus contraseñas con `pass`.

**Comprobación:** consultamos los miembros de los cuatro grupos:

```powershell
Get-ADGroupMember Developers
```

Repetimos la consulta para los demás grupos y aparecieron los usuarios correctos.

También retiramos las cuentas locales antiguas innecesarias, conservando sus archivos:

- LinuxBackup: `alice`, `bob`, `trudy` y el `dummyadmin` local.
- WindowsClient: el `dummyadmin` local.

Conservamos las cuentas integradas y `dummyadmin4` del AD, que seguíamos utilizando.

### 6. Avisos de contraseñas con más de 90 días

**Se pedía:** comprobar la antigüedad de las contraseñas desde LinuxBackup y avisar por correo a `si` diariamente a las 19:00.

**Cómo lo hicimos:** instalamos `mailutils` y Postfix. LinuxBackup envía a `si@[192.168.57.1]` y Host recibe el correo.

Creamos:

```text
/usr/local/sbin/comprobar-claves-ad.py
```

El script:

1. Se autentica con la cuenta de máquina y `/etc/krb5.keytab`.
2. Consulta mediante LDAP las cuentas habilitadas y `pwdLastSet`.
3. Calcula la antigüedad.
4. Envía un aviso si supera 90 días.

No guarda una contraseña de administrador. Usa `ldapsearch -N` para evitar cambios del nombre del servidor por DNS inverso.

Programamos en `/etc/cron.d/comprobar-claves-ad`:

```cron
0 19 * * * root /usr/local/sbin/comprobar-claves-ad.py
```

La zona horaria es `Europe/Madrid`.

**Comprobaciones:**

```bash
sudo /usr/local/sbin/comprobar-claves-ad.py
sudo /usr/local/sbin/comprobar-claves-ad.py --prueba
```

La ejecución normal revisó las 15 cuentas habilitadas. La prueba simuló una contraseña de 91 días y recibimos el correo con `mail` en Host.

Probamos temporalmente cron cada minuto y retiramos después esa programación, dejando las 19:00.

### 7. Recurso compartido de copias

**Se pedía:** autenticar con el AD, permitir acceder a la raíz y trabajar únicamente en la carpeta propia.

**Cómo lo hicimos:** configuramos Samba en LinuxBackup como miembro del dominio, con Winbind e identificación `sss`, para utilizar los mismos UID que SSSD.

Parámetros principales:

```ini
[global]
    realm = BLUE.LOCAL
    workgroup = BLUE
    security = ADS
    server role = member server
    idmap config BLUE : backend = sss
    idmap config BLUE : range = 100000-2000000000
    idmap config * : backend = tdb
    idmap config * : range = 3000-7999

[copias]
    path = /srv/copias
    read only = no
    guest ok = no
    valid users = @"BLUE\Usuarios del dominio"
    create mask = 0600
    directory mask = 0700
```

- La raíz pertenece a `root`, con permisos `755`.
- Cada carpeta personal pertenece a su usuario del AD, con permisos `700`.
- No creamos cuentas locales duplicadas.

**Comprobaciones:**

```bash
sudo testparm -s
sudo net ads testjoin
sudo wbinfo -t
```

Desde Linux con `smbclient` y desde Windows con `net use`, `dev1` pudo listar la raíz y crear, modificar y recuperar archivos propios. Escribir en la raíz o en `dev2` devolvió **acceso denegado**.

### 8. Centralización y rotación de logs

**Se pedía:** centralizar los registros, identificar equipo y aplicación y adaptar su organización y rotación.

**Cómo lo hicimos:** LinuxBackup recibe por **TCP 513** y guarda:

```text
/var/log/remote/IP_ORIGEN/EQUIPO/APLICACION.log
```

Los Linux envían con rsyslog:

```text
*.* @@192.168.57.10:513
```

El receptor termina el procesamiento de los mensajes remotos con `stop`, evitando duplicarlos en los logs locales.

En Windows usamos NXLog con:

- `im_msvistalog`.
- `ReadFromLast TRUE` y `SavePos TRUE`.
- Salida TCP y `to_syslog_ietf()`.
- `OutputType Syslog_TLS` para delimitar eventos completos, incluidos los de varias líneas. En esta configuración no activa cifrado TLS.

Configuramos la rotación remota: diaria, siete copias, compresión y `maxsize 50M`. Este tamaño se comprueba al ejecutar logrotate, no continuamente.

**Comprobaciones:** generamos mensajes con `logger -t PracticaSI` en Linux y `eventcreate` en Windows. Encontramos los eventos nuevos de los seis equipos remotos, identificados por equipo y aplicación. Los propios de LinuxBackup se comprobaron en el journal y `syslog`.

Aplicamos la rotación, comprobamos los `.gz` y verificamos que seguían llegando eventos al nuevo `.log`.

## Parte 2. Pendientes anteriores resueltos para completar esta práctica

### 1. LinuxBackup tenía otro dominio Samba

**Problema:** estaba configurado como controlador de un `blue.local` independiente, con otro SID.

**Solución:** respaldamos configuración y datos, deshabilitamos `samba-ad-dc`, corregimos DNS y lo incorporamos al dominio de WindowsServer.

**Comprobación:** unión válida, acceso del AD y autenticación del recurso de copias.

### 2. Configuraciones incompletas de los routers

**Problema:** faltaban las cuentas locales de mantenimiento y había intentos anteriores de integración incompletos.

**Solución:**

- Creamos `localdummyadmin` y su acceso SSH.
- En LinuxRouter1 corregimos la coincidencia entre `domains = blue.local` y `[domain/blue.local]`, y fijamos el DNS del AD en `dhclient.conf`.
- En LinuxRouter2 apartamos la configuración LDAP antigua antes de unirlo con realmd.

**Comprobación:** administración local y del AD, conservando DNS, unión, rutas y reenvío tras reiniciar.

### 3. Carpetas personales con propietarios antiguos

**Problema:** en LinuxClient, LinuxServer y LinuxRouter1, `/home/dummyadmin` pertenecía a un UID antiguo. El usuario del AD utiliza `939001000`: mismo nombre no implica misma identidad.

**Solución:** conservamos las carpetas antiguas como `/home/dummyadmin-anterior-…` y creamos nuevas con el propietario correcto y los archivos de `/etc/skel`.

**Comprobación:** entrada en la carpeta correcta y escritura con `touch` sin errores.

### 4. Conflicto de SSSD, Winbind y credenciales en LinuxBackup

**Problema:** Winbind se consultaba antes que SSSD y devolvía `/bin/false`. También falló la confianza de máquina.

**Solución:** priorizamos SSSD después de `files` en `nsswitch.conf`, reparamos la unión de Samba y regeneramos el keytab.

Configuramos SSSD para renovar las credenciales y actualizar también Samba:

```ini
ad_maximum_machine_account_password_age = 30
ad_update_samba_machine_account_password = true
```

En Samba dejamos `machine password timeout = 0` y `kerberos method = secrets only` para evitar renovaciones independientes.

**Comprobación:** `net ads testjoin`, `adcli testjoin`, `wbinfo -t` y el script volvieron a funcionar.

### 5. Envío de eventos de Windows

**Problema:** WindowsClient no tenía NXLog. WindowsServer enviaba fragmentos y llevaba retraso leyendo eventos históricos.

**Solución:** instalamos NXLog en WindowsClient, delimitamos correctamente los eventos e iniciamos una posición nueva de lectura en WindowsServer, conservando el histórico en Windows.

**Comprobación:** llegaron eventos nuevos de ambos equipos y una prueba de varias líneas completa.

### 6. Espacio insuficiente

Estas ampliaciones fueron ajustes adicionales; el enunciado solo pedía expresamente ampliar Host.

| Máquina | Cambio | Comprobación |
|---|---|---|
| LinuxBackup | Disco de 4 a 6 GB, raíz ampliada y swap recreada al final | Raíz de unos 5,3G y swap activa |
| WindowsClient | Disco de 40 a 42 GB, C: ampliado 2 GB y recuperación recreada al final | Unos 2,8 GB libres y Windows RE habilitado |

Antes de modificar WindowsClient guardamos su imagen de recuperación en Host y verificamos el SHA256.

También corregimos duplicaciones y rotamos los logs de LinuxBackup, recuperando espacio.
