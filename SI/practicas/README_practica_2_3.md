# Práctica 2.3: Windows Server como servicio centralizado de usuarios

Guía para redactar la memoria con los pasos realizados y las comprobaciones. Los comandos son una referencia del procedimiento: no hay que repetir la promoción o las uniones en las máquinas ya configuradas.

## 0. Objetivo e infraestructura

La práctica solicita utilizar WindowsServer como controlador de dominio y servidor DNS, crear usuarios y recursos compartidos e integrar los clientes Linux y Windows. Los directorios personales se almacenan de forma centralizada en WindowsServer.

| Equipo | Dirección | Función |
|---|---|---|
| WindowsServer | 192.168.57.11 | AD DS, DNS y carpetas compartidas |
| LinuxClient | 192.168.56.101 | Cliente Linux |
| LinuxServer | 192.168.56.10 | Cliente Linux |
| WindowsClient1 | 192.168.56.102 | Cliente Windows |
| LinuxBackup | 192.168.57.10 | Controlador Samba de la práctica anterior |

Dominio nuevo: `blue.local`. Nombre NetBIOS: `BLUE`.

**Importante:** el dominio nuevo tiene el mismo nombre que el antiguo de Samba, pero es independiente. Por eso cambiamos el DNS y volvimos a incorporar los clientes. Las cuentas del dominio anterior no se transfieren automáticamente.

## 1.1. Configuración de WindowsServer como AD/DC y DNS

### Qué pedía

Comprobar el nombre del servidor, instalar Active Directory y sus herramientas, crear un bosque `blue.local` con DNS y verificar su funcionamiento.

### Cómo lo hicimos

Desde PowerShell como administrador comprobamos el nombre y la red:

```powershell
hostname
Get-NetIPConfiguration
```

El servidor tenía el nombre WindowsServer, la IP `192.168.57.11/24` y la puerta de enlace `192.168.57.254`.

Instalamos el rol y las herramientas:

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

La instalación finalizó con `Success=True`, sin necesidad de reinicio en ese momento.

Inicialmente la creación del bosque falló porque el DNS apuntaba a LinuxBackup y detectaba el dominio anterior. Cambiamos el DNS de WindowsServer para que apuntase a su propia IP. Se utiliza el índice real de su interfaz, obtenido con `Get-NetIPConfiguration`:

```powershell
Set-DnsClientServerAddress -InterfaceIndex <indice_de_WindowsServer> -ServerAddresses '192.168.57.11'
Clear-DnsClientCache
```

Creamos el nuevo bosque:

```powershell
Install-ADDSForest -DomainName 'blue.local' -InstallDns
```

Introdujimos una contraseña DSRM para restauración de Active Directory y aceptamos la operación. El servidor se reinició. Apareció una advertencia sobre la delegación DNS, que no bloqueaba la creación del bosque en este laboratorio.

### Comprobaciones realizadas

```powershell
Get-ADDomain | Select-Object DNSRoot, NetBIOSName, PDCEmulator
Get-Service NTDS, DNS, Kdc, Netlogon
Resolve-DnsName -Name '_ldap._tcp.dc._msdcs.blue.local' -Type SRV -Server 192.168.57.11
```

Resultados: dominio `blue.local`, NetBIOS `BLUE`, controlador `WindowsServer.blue.local`, cuatro servicios en `Running` y registro SRV dirigido a WindowsServer con su dirección `192.168.57.11`.

## 1.2. Directorio y recurso compartido para los homes

### Qué pedía

Crear `C:\homes`, compartirlo como `HOMES$` y comprobar el acceso con permisos adecuados.

### Cómo lo hicimos

```powershell
New-Item -Path 'C:\homes' -ItemType Directory

New-SmbShare -Name 'HOMES$' -Path 'C:\homes' -FullAccess 'BUILTIN\Administradores' -ChangeAccess 'NT AUTHORITY\Usuarios autentificados' -FolderEnumerationMode AccessBased

Get-SmbShare -Name 'HOMES$'
Get-SmbShareAccess -Name 'HOMES$'
```

Comprobamos control total SMB para Administradores y permiso de cambio para Usuarios autentificados. El símbolo `$` oculta el recurso al explorar la red; no sustituye a los permisos.

Tras crear el usuario del apartado siguiente, preparamos su directorio:

```powershell
New-Item -Path 'C:\homes\dummyadmin4' -ItemType Directory
icacls 'C:\homes\dummyadmin4' /inheritance:r
icacls 'C:\homes\dummyadmin4' /grant:r 'BLUE\dummyadmin4:(OI)(CI)F' '*S-1-5-32-544:(OI)(CI)F' '*S-1-5-18:(OI)(CI)F'
icacls 'C:\homes\dummyadmin4'
```

La carpeta personal quedó con control total para dummyadmin4, Administradores y SYSTEM. Los permisos se heredan a su contenido. No se modificaron con estos comandos los permisos de toda la raíz `C:\homes`.

El acceso efectivo se comprobó posteriormente escribiendo desde Linux y leyendo desde Windows.

## 1.3. Unidades organizativas y usuario

### Qué pedía

Crear las OU `usuarios` y `grupos`, crear `dummyadmin4` dentro de `usuarios` y configurar su directorio personal, unidad H: y ruta de perfil.

### Cómo lo hicimos

```powershell
Import-Module ActiveDirectory
New-ADOrganizationalUnit -Name 'usuarios' -Path 'DC=blue,DC=local'
New-ADOrganizationalUnit -Name 'grupos' -Path 'DC=blue,DC=local'
Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName
```

Verificamos las dos OU, además de la OU predeterminada Domain Controllers.

Creamos el usuario con los atributos del enunciado:

```powershell
$parametros = @{
    Name              = 'dummyadmin4'
    SamAccountName    = 'dummyadmin4'
    UserPrincipalName = 'dummyadmin4@blue.local'
    Path              = 'OU=usuarios,DC=blue,DC=local'
    AccountPassword   = (ConvertTo-SecureString 'palangana2026.ABC' -AsPlainText -Force)
    Enabled           = $true
    HomeDirectory     = '\\windowsserver.blue.local\HOMES$\dummyadmin4'
    HomeDrive         = 'H:'
    ProfilePath       = '\\windowsserver.blue.local\HOMES$\dummyadmin4_profile'
}
New-ADUser @parametros
```

La contraseña anterior es la indicada por el enunciado para el laboratorio.

### Comprobaciones realizadas

```powershell
Get-ADUser -Filter * | Select-Object SamAccountName, Enabled

Get-ADUser dummyadmin4 -Properties HomeDirectory, HomeDrive, ProfilePath |
    Format-List Name, SamAccountName, UserPrincipalName, DistinguishedName, Enabled, HomeDirectory, HomeDrive, ProfilePath
```

El usuario apareció habilitado en `OU=usuarios,DC=blue,DC=local`, con las rutas y la unidad H: esperadas.

**Perfil móvil:** se verificó la configuración de `ProfilePath`. No consta una prueba de sincronización del perfil al cerrar y volver a iniciar sesión; no debe confundirse con el montaje de H:, que sí se comprobó.

## 2.1. Clientes Linux: LinuxClient y LinuxServer

### Qué pedía

Adaptar la integración al nuevo controlador mediante adcli, iniciar sesión como dummyadmin4 y montar su directorio personal con libpam-mount y cifs-utils. Crear un archivo y comprobar su disponibilidad desde otro equipo.

### DNS e incorporación al nuevo dominio

En cada Linux, como root, configuramos `/etc/resolv.conf` para utilizar el DNS nuevo:

```text
search blue.local
nameserver 192.168.57.11
```

Comprobamos la resolución:

```bash
getent hosts windowsserver.blue.local
host -t SRV _ldap._tcp.dc._msdcs.blue.local
```

Ambas consultas debían identificar WindowsServer. En LinuxServer detectamos que adcli no estaba disponible, por lo que era necesario instalarlo para efectuar la unión:

```bash
apt update
apt install adcli
```

En LinuxClient guardamos copia de la configuración anterior antes de la unión:

```bash
cp -a /etc/krb5.keytab /etc/krb5.keytab.antes-windows
cp -a /etc/sssd/sssd.conf /etc/sssd/sssd.conf.antes-windows
```

Estas copias solo se aplican cuando existen esos archivos.

La incorporación se realiza desde cada equipo:

```bash
adcli join blue.local --domain-controller=windowsserver.blue.local --login-user=Administrador --verbose
```

Se introduce la contraseña del Administrador del nuevo dominio Windows. En LinuxClient comprobamos en la salida la creación de `LINUXCLIENT$` y la actualización de `/etc/krb5.keytab`.

### Configuración de SSSD

La configuración final de referencia utilizada en LinuxClient fue:

```ini
[sssd]
services = nss, pam
domains = blue.autentication.smb

[domain/blue.autentication.smb]
id_provider = ad
auth_provider = ad
access_provider = ad

ad_domain = blue.local
ad_server = windowsserver.blue.local
krb5_realm = BLUE.LOCAL

cache_credentials = true
use_fully_qualified_names = false
override_homedir = /home/%u
fallback_homedir = /home/%u
default_shell = /bin/bash
```

`blue.autentication.smb` es la etiqueta de configuración conservada de la práctica anterior, no el nombre DNS del dominio. Debe coincidir entre `domains` y la sección. Se corrigieron las erratas `acces_provider` y `as_server` para usar `access_provider` y `ad_server`.

```bash
chmod 600 /etc/sssd/sssd.conf
systemctl restart sssd
systemctl is-active sssd
adcli testjoin --domain-controller=windowsserver.blue.local
id dummyadmin4
```

En LinuxClient obtuvimos `active`, validación correcta de la unión y el UID `939001104` de dummyadmin4.

### Inicio de sesión

Desde SI probamos una sesión con contraseña:

```bash
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password,keyboard-interactive dummyadmin4@192.168.56.101
```

Para LinuxServer se utiliza la IP `192.168.56.10`.

Dentro de la sesión:

```bash
whoami
id
pwd
```

En LinuxClient verificamos el usuario dummyadmin4 y el home `/home/dummyadmin4`.

### Montaje automático del directorio personal

Como root:

```bash
apt update
apt install libpam-mount cifs-utils
cp -a /etc/security/pam_mount.conf.xml /etc/security/pam_mount.conf.xml.antes-homes
```

Dentro del elemento `<pam_mount>` de `/etc/security/pam_mount.conf.xml`, antes de su cierre, añadimos:

```xml
<volume
    fstype="cifs"
    server="windowsserver.blue.local"
    path="homes$/%(USER)"
    mountpoint="~"
    options="vers=3.0"
/>
```

Comprobamos la integración en PAM:

```bash
grep -n 'pam_mount' /etc/pam.d/common-auth /etc/pam.d/common-session
```

Aparecieron las entradas `auth optional pam_mount.so` y `session optional pam_mount.so`.

Cerramos la sesión de dummyadmin4 y volvimos a entrar con contraseña. Comprobamos:

```bash
findmnt -T "$HOME" -o TARGET,SOURCE,FSTYPE,OPTIONS
```

LinuxClient mostró `/home/dummyadmin4` montado desde `//windowsserver.blue.local/homes$/dummyadmin4`, tipo `cifs`, con SMB 3.0 y lectura/escritura.

### Prueba de almacenamiento compartido

Como dummyadmin4 en LinuxClient:

```bash
echo 'Prueba de directorio personal compartido desde linuxclient' > ~/prueba-linuxclient.txt
cat ~/prueba-linuxclient.txt
```

En WindowsServer:

```powershell
Get-Content 'C:\homes\dummyadmin4\prueba-linuxclient.txt'
```

Se obtuvo el mismo contenido. Posteriormente se leyó también desde WindowsClient1.

**Alcance de las evidencias:** los resultados detallados anteriores están registrados para LinuxClient. El equipo confirmó que LinuxServer también quedó configurado y completó el punto 2.1, pero en esta conversación no quedaron sus salidas finales. Para la memoria conviene incorporar sus propias capturas de `hostname -f`, `adcli testjoin`, `id dummyadmin4` y `findmnt`, sin presentar las de LinuxClient como si fueran de LinuxServer.

## 2.2. Configuración de WindowsClient1

### Qué pedía

Usar WindowsServer como DNS, incorporar el cliente al dominio con Add-Computer indicando `-Server`, reiniciar y comprobar autenticación y directorio personal H:.

### Estado inicial

```powershell
hostname
Get-CimInstance Win32_ComputerSystem | Select-Object Name, Domain, PartOfDomain
Get-DnsClientServerAddress -AddressFamily IPv4
```

WindowsClient1 seguía unido al dominio de Samba. Su interfaz Ethernet tenía índice `3` y utilizaba el DNS `192.168.57.10`.

### Salida del dominio anterior

Accedimos como Administrador local y conservamos el DNS antiguo durante la salida. Utilizamos credenciales del Administrador del dominio Samba:

```powershell
$credAnterior = Get-Credential 'Administrator@BLUE.LOCAL'
Remove-Computer -UnjoinDomainCredential $credAnterior -WorkgroupName 'WORKGROUP' -PassThru -Restart
```

Tras un primer intento con acceso denegado, la operación con las credenciales del dominio anterior devolvió `HasSucceeded=True`.

Después del reinicio reconectamos con la cuenta local y comprobamos:

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Domain, PartOfDomain
```

Resultado: `WORKGROUP` y `False`.

### DNS y nueva unión

```powershell
Set-DnsClientServerAddress -InterfaceIndex 3 -ServerAddresses '192.168.57.11'
Clear-DnsClientCache
Resolve-DnsName windowsserver.blue.local
Resolve-DnsName -Name '_ldap._tcp.dc._msdcs.blue.local' -Type SRV
```

Verificamos la IP `192.168.57.11` y el registro SRV del nuevo controlador.

```powershell
$credNuevo = Get-Credential 'Administrador@blue.local'
Add-Computer -DomainName 'blue.local' -Server 'windowsserver.blue.local' -Credential $credNuevo -PassThru -Restart
```

Utilizamos la contraseña del Administrador de WindowsServer. La operación devolvió `HasSucceeded=True`.

Tras el reinicio:

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Name, Domain, PartOfDomain
Test-ComputerSecureChannel -Server windowsserver.blue.local
```

Resultados: `WINDOWSCLIENT1`, dominio `blue.local`, `PartOfDomain=True` y canal seguro `True`.

### Inicio gráfico y unidad H:

Desde la consola de VirtualBox iniciamos sesión con `BLUE\dummyadmin4` y comprobamos:

```powershell
whoami
Get-PSDrive H
Get-Content 'H:\prueba-linuxclient.txt'
```

Se confirmó el usuario, la unidad H: y el contenido creado desde Linux.

### Acceso adicional por SSH

Desde SI:

```bash
ssh -l 'dummyadmin4@blue.local' 192.168.56.102
```

Si se abre CMD, se ejecuta `powershell`. Dentro comprobamos:

```powershell
whoami
hostname
Get-Content '\\windowsserver.blue.local\HOMES$\dummyadmin4\prueba-linuxclient.txt'
```

Obtuvimos `blue\dummyadmin4`, `windowsclient1` y el contenido esperado. H: puede no aparecer en una sesión SSH; su asignación se comprobó en el inicio gráfico.

## Anexo. Acceso remoto utilizado para administrar WindowsClient1

Estos pasos facilitaron el trabajo, pero no sustituyen las pruebas de inicio gráfico del usuario.

Desde SI entramos en LinuxClient como dummyadmin4 y abrimos PowerShell:

```bash
ssh dummyadmin4@192.168.56.101
pwsh
```

El módulo PSWSMan estaba instalado para el usuario antiguo y no aparecía en el entorno de dummyadmin4. Lo instalamos para este usuario:

```powershell
Install-Module PSWSMan -Scope CurrentUser -Repository PSGallery
Import-Module PSWSMan
Set-PSWSManAuth -AuthProvider Devolutions
$credLocal = Get-Credential 'WINDOWSCLIENT1\Administrador'
Enter-WinRMSession -ComputerName 192.168.56.102 -Authentication NTLM -Credential $credLocal
```

La selección de Devolutions se aplica a la sesión de PowerShell actual y hubo que repetirla al abrir otra. Resolvió el error de mecanismo NTLM no disponible.

En WindowsClient1 comprobamos desde la consola, con PowerShell como administrador:

```powershell
Enable-PSRemoting -Force
Get-Service WinRM
Get-NetTCPConnection -LocalPort 5985 -State Listen
```

WinRM estaba en Running y escuchaba en 5985. Las credenciales de esta conexión eran las del Administrador local de WindowsClient1.

## Evidencias recomendadas para la memoria

1. Dominio, servicios y DNS de WindowsServer.
2. Recurso HOMES$ y permisos de la carpeta personal.
3. OU y atributos de dummyadmin4.
4. Unión, inicio de sesión y montaje CIFS en cada uno de los dos Linux.
5. Lectura en WindowsServer del archivo creado desde Linux.
6. Pertenencia de WindowsClient1 y canal seguro correcto.
7. Inicio gráfico de dummyadmin4, unidad H: y acceso al archivo.

La configuración de ProfilePath está verificada. Si se quiere documentar también el funcionamiento real del perfil móvil, hay que hacer una prueba adicional de cierre e inicio de sesión y comprobar su almacenamiento en el servidor; esa prueba no consta como realizada.
