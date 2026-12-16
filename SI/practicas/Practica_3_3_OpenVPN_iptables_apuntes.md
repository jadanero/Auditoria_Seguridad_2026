# Práctica 3.3 --- Configuración y securización de la red mediante iptables y OpenVPN

**Apuntes de configuración, operación y estudio para el examen**\
**Entorno:** laboratorio SI con máquinas virtuales Linux y Windows\
**Estado de referencia:** configuraciones y pruebas compartidas hasta el
28/11/2026

> **Criterio de lectura:** este documento distingue entre lo que se ha
> configurado y probado, lo que está configurado pero aún requiere una
> prueba final y lo que sigue pendiente. Los comandos de consulta se
> pueden ejecutar tal cual; los comandos de modificación deben
> ejecutarse únicamente en la máquina indicada y después de guardar una
> copia de las reglas.

------------------------------------------------------------------------

## Índice

1.  [Análisis de la práctica](#1-análisis-de-la-práctica)
2.  [Configuración realizada en cada
    punto](#2-configuración-realizada-en-cada-punto)
    -   [Punto 2. Dos servidores OpenVPN en
        LinuxRouter1](#21-punto-2-dos-servidores-openvpn-en-linuxrouter1)
    -   [Punto 3. Publicación con
        socat](#22-punto-3-publicación-de-los-servicios-vpn-mediante-socat)
    -   [Punto 4. Cortafuegos
        iptables](#23-punto-4-configuración-de-los-cortafuegos-mediante-iptables)
    -   [Punto 5. OpenVPN Employees en
        LinuxServer](#24-punto-5-nuevo-servidor-openvpn-en-linuxserver)
    -   [Punto 6. Verificación](#25-punto-6-verificación-y-pruebas)
3.  [Comandos y ficheros](#3-comandos-y-ficheros)
4.  [Conceptos para estudiar el
    examen](#4-conceptos-para-estudiar-el-examen)
5.  [Dónde y cómo comprobar cada
    funcionamiento](#5-dónde-y-cómo-comprobar-los-funcionamientos)
6.  [Pendiente y problemas actuales](#6-pendiente-y-problemas-actuales)
7.  [Chuleta rápida de examen](#7-chuleta-rápida-de-examen)

------------------------------------------------------------------------

# 1. Análisis de la práctica

## 1.1. Objetivo

La práctica combina **OpenVPN, certificados digitales, socat,
enrutamiento, SSH e iptables** para construir un acceso remoto
segmentado por niveles de confianza.

No se busca que cualquier usuario conectado a una VPN tenga acceso a
toda la red. Cada tipo de conexión debe tener únicamente los permisos
necesarios:

-   Los usuarios Trusted y Untrusted entran por dos VPN distintas y
    tienen acceso muy limitado.
-   Los equipos de la red de empleados se protegen mediante reglas de
    filtrado.
-   LinuxServer puede comunicarse con Active Directory solo mediante los
    servicios necesarios para autenticar usuarios.
-   Una tercera VPN, Employees, proporciona acceso SSH controlado a los
    equipos autorizados de la red de empleados.

La idea de seguridad principal es el **mínimo privilegio**: permitir
expresamente los servicios necesarios y descartar el resto del tráfico
que atraviesa la zona protegida.

## 1.2. Topología y direccionamiento utilizado

Las direcciones siguientes son las que aparecen en las configuraciones y
pruebas del laboratorio.

  -----------------------------------------------------------------------
  Máquina / elemento      Dirección o red         Función
  ----------------------- ----------------------- -----------------------
  Host SI, `vboxnet0`     `192.168.56.1/24`       Red de laboratorio
                                                  192.168.56.0/24 y
                                                  publicación de VPN

  Host SI, `vboxnet1`     `192.168.57.1/24`       Conexión del host a la
                                                  red 192.168.57.0/24

  LinuxRouter1            `192.168.56.254`        Router y servidores VPN
                                                  Trusted/Untrusted

  LinuxRouter2            `192.168.56.253` y      Enrutamiento y filtrado
                          `192.168.57.254`        hacia la red de
                                                  empleados

  LinuxServer             `192.168.56.10`         Servidor web,
                                                  autenticación de
                                                  dominio y servidor
                                                  OpenVPN Employees

  LinuxClient             `192.168.56.101`        Equipo de empleado
                                                  Linux

  WindowsClient           `192.168.56.102`        Equipo de empleado
                                                  Windows

  WindowsServer / AD      `192.168.57.11`         Controlador de dominio
                                                  `BLUE.LOCAL`

  LinuxBackup             `192.168.57.10`         Equipo de la red
                                                  192.168.57.0/24
  -----------------------------------------------------------------------

### Redes VPN

  -------------------------------------------------------------------------
  VPN               Red de túnel        Servidor / puerto Cliente SI
                                                          observado
  ----------------- ------------------- ----------------- -----------------
  Trusted           `192.168.58.0/24`   LinuxRouter1, UDP `192.168.58.2`
                                        1194              (`tun0`)

  Untrusted         `192.168.59.0/24`   LinuxRouter1, UDP `192.168.59.2`
                                        1195              (`tun1`)

  Employees         `192.168.60.0/24`   LinuxServer, UDP  `192.168.60.2`
                                        1196              (`tun2`)
  -------------------------------------------------------------------------

En LinuxServer, la interfaz de servidor de Employees es `tun0`, con
dirección `192.168.60.1/24`. El nombre `tun0` puede repetirse en
máquinas distintas: las interfaces pertenecen a espacios de red
diferentes.

### Recorrido general de las conexiones

**Trusted / Untrusted:**

1.  El cliente se conecta a la dirección del host SI y al puerto
    publicado 42000 o 42001.
2.  `socat` redirige el tráfico al puerto correspondiente de
    LinuxRouter1.
3.  OpenVPN autentica al cliente mediante certificados y establece el
    túnel.
4.  Las reglas `VPN_ACCESS` limitan los destinos y servicios permitidos.

**Employees:**

1.  SI utiliza una conexión inicial a través de Trusted o Untrusted para
    alcanzar el servicio OpenVPN de LinuxServer.
2.  LinuxRouter1 permite el tráfico UDP hacia `192.168.56.10:1196` para
    establecer la VPN Employees.
3.  OpenVPN Employees crea un túnel independiente `192.168.60.0/24`.
4.  LinuxServer enruta el tráfico de ese túnel hacia `192.168.56.0/24`.
5.  `EMPLOYEES_ACCESS` permite SSH (TCP/22) hacia los equipos
    autorizados y descarta el resto del tráfico reenviado.

**LinuxServer y Active Directory:**

1.  LinuxServer necesita llegar a WindowsServer (`192.168.57.11`) para
    DNS, Kerberos, LDAP y otros servicios de dominio.
2.  El tráfico pasa por LinuxRouter2.
3.  `AD_ACCESS` permite únicamente los puertos definidos para el
    controlador de dominio y descarta el resto del tráfico de
    LinuxServer hacia `192.168.57.0/24`.

------------------------------------------------------------------------

# 2. Configuración realizada en cada punto

## 2.1. Punto 2. Dos servidores OpenVPN en LinuxRouter1

### Objetivo

Configurar dos instancias independientes de OpenVPN en LinuxRouter1:

-   **Trusted:** red `192.168.58.0/24`.
-   **Untrusted:** red `192.168.59.0/24`.

Cada servidor utiliza un puerto UDP diferente y dispone de su propia
configuración de red. La autenticación se basa en certificados digitales
emitidos por una Autoridad de Certificación (CA).

### Qué se configuró

1.  Se preparó una infraestructura PKI con una CA y certificados para
    servidor y clientes.
2.  Se configuraron dos instancias de OpenVPN en LinuxRouter1.
3.  Se asignaron las redes independientes `192.168.58.0/24` y
    `192.168.59.0/24`.
4.  Se configuró la escucha en UDP 1194 y UDP 1195, respectivamente.
5.  Se prepararon perfiles de cliente para Trusted y Untrusted.
6.  Se estableció el acceso remoto tipo **Road Warrior**: el cliente
    puede conectarse desde otra ubicación y recibe una IP del rango VPN.

### Conceptos importantes

-   **CA:** entidad que firma certificados y permite verificar su
    autenticidad.
-   **Certificado de servidor:** identifica al servidor OpenVPN.
-   **Certificado de cliente:** identifica al cliente autorizado.
-   **Clave privada:** debe permanecer protegida y no debe compartirse.
-   **Road Warrior:** acceso remoto de clientes individuales a una red
    corporativa.
-   **TUN:** interfaz virtual de capa 3 por la que circula el tráfico IP
    del túnel.

La conexión no depende únicamente de conocer el puerto del servidor: el
cliente debe presentar credenciales criptográficas aceptadas por la CA
configurada.

### Pruebas que se realizaron

-   Conexión independiente a Trusted y Untrusted.
-   Asignación de direcciones `192.168.58.2` y `192.168.59.2` al cliente
    SI.
-   Creación de las interfaces `tun0` y `tun1` en SI.
-   Comprobación de rutas y conectividad mediante `ip -br -4 addr`,
    `ip route` y `ping`.

> Los nombres y rutas exactas de todos los ficheros PKI de LinuxRouter1
> no aparecen en el registro de comandos conservado. Para localizarlos
> en la máquina se puede utilizar
> `sudo find /etc/openvpn -maxdepth 4 -type f -print`.

------------------------------------------------------------------------

## 2.2. Punto 3. Publicación de los servicios VPN mediante socat

### Objetivo

Utilizar el ordenador host como intermediario para que los clientes se
conecten a los servicios VPN de LinuxRouter1 sin tener que acceder
directamente a la dirección del router.

Los puertos publicados en el host son:

  Puerto del host   Destino en LinuxRouter1
  ----------------- -------------------------
  UDP 42000         UDP 1194 --- Trusted
  UDP 42001         UDP 1195 --- Untrusted

### Qué se configuró

Se utilizó `socat` para redirigir el tráfico entrante de cada puerto del
host al puerto correspondiente de OpenVPN en LinuxRouter1.

`socat` actúa como intermediario de transporte. **No sustituye a
OpenVPN, no firma certificados, no autentica usuarios y no cifra el
túnel VPN.** La autenticación y el cifrado siguen siendo responsabilidad
de OpenVPN.

Modelo conceptual de una redirección UDP con socat (la sintaxis concreta
debe coincidir con el comando o servicio instalado en el host):

``` bash
socat -d -d UDP4-LISTEN:42000,reuseaddr,fork UDP4:192.168.56.254:1194
socat -d -d UDP4-LISTEN:42001,reuseaddr,fork UDP4:192.168.56.254:1195
```

### Qué se comprobó

En SI se observaron las dos conexiones VPN activas y las interfaces
correspondientes:

``` bash
ip -br -4 addr
ip route
```

Resultado esperado en SI:

-   `tun0`: `192.168.58.2/24` (Trusted).
-   `tun1`: `192.168.59.2/24` (Untrusted).

Para revisar el estado de los procesos y puertos en el host:

``` bash
pgrep -a socat
sudo ss -lunp | grep -E '42000|42001'
```

### Importancia para el examen

Diferenciar las funciones:

-   `socat`: redirige el tráfico entre puertos.
-   OpenVPN: crea el túnel, cifra la comunicación y autentica los
    extremos.
-   CA/certificados: permiten verificar la identidad criptográfica de
    servidor y cliente.

------------------------------------------------------------------------

## 2.3. Punto 4. Configuración de los cortafuegos mediante iptables

`iptables` permite filtrar paquetes según dirección IP, protocolo,
puertos, interfaz y estado de conexión. En esta práctica se utilizaron
cadenas específicas para separar las políticas de cada zona.

### 2.3.1. Restricciones desde Trusted y Untrusted --- LinuxRouter1

#### Objetivo

Los clientes conectados a cualquiera de las dos VPN de LinuxRouter1
deben tener un acceso muy limitado. La práctica establece que solo
puedan acceder al servidor web autorizado mediante HTTP/HTTPS.

En las reglas aplicadas en el laboratorio, el destino autorizado aparece
como `192.168.56.10` (LinuxServer), con TCP 80 y 443.

Además, se incorporó una excepción UDP 1196 hacia LinuxServer para
permitir el establecimiento de la VPN Employees desde las VPN iniciales.

#### Cadena `VPN_ACCESS`

Se creó una cadena personalizada:

``` bash
sudo iptables -N VPN_ACCESS
```

Las interfaces VPN se asociaron a esa cadena desde `FORWARD`:

``` bash
sudo iptables -A FORWARD -i tun0 -j VPN_ACCESS
sudo iptables -A FORWARD -i tun1 -j VPN_ACCESS
```

Las reglas permiten el acceso web al servidor autorizado:

``` bash
sudo iptables -A VPN_ACCESS \
  -d 192.168.56.10 \
  -p tcp -m multiport --dports 80,443 \
  -m conntrack --ctstate NEW,ESTABLISHED \
  -j ACCEPT
```

Se añadió la excepción para iniciar la VPN Employees:

``` bash
sudo iptables -I VPN_ACCESS 2 \
  -d 192.168.56.10 \
  -p udp --dport 1196 \
  -m conntrack --ctstate NEW,ESTABLISHED \
  -j ACCEPT
```

Finalmente, el resto del tráfico que llega a la cadena se descarta:

``` bash
sudo iptables -A VPN_ACCESS -j DROP
```

Para que las respuestas web y UDP del servidor puedan volver a los
clientes, se añadieron reglas de tráfico de retorno en `FORWARD`. En el
caso web se permitió el tráfico TCP establecido cuyo origen es el
servidor y cuyo puerto de origen es 80 o 443. Para Employees se
añadieron reglas de retorno UDP 1196 hacia las redes VPN.

También se aplicaron reglas `INPUT` para impedir que los clientes VPN
accedieran directamente a los servicios del propio LinuxRouter1:

``` bash
sudo iptables -A INPUT -i tun0 -j DROP
sudo iptables -A INPUT -i tun1 -j DROP
```

#### Por qué se utilizan cadenas personalizadas

Una cadena propia permite agrupar reglas relacionadas con una zona o
función. En este caso, todo el tráfico reenviado que entra por `tun0` o
`tun1` pasa por `VPN_ACCESS`, donde se decide qué está permitido.

El orden es importante: las reglas ACCEPT específicas deben aparecer
antes del DROP general.

### 2.3.2. Restricciones sobre la red de empleados --- LinuxRouter2

#### Objetivo

Proteger la red `192.168.57.0/24` y limitar especialmente las
comunicaciones que LinuxServer (`192.168.56.10`) puede iniciar hacia
ella.

La política aplicada a LinuxServer permite los servicios necesarios para
la autenticación contra Active Directory en `192.168.57.11`.

#### Cadena `AD_ACCESS`

Se creó la cadena:

``` bash
sudo iptables -N AD_ACCESS
```

Se vinculó el tráfico de LinuxServer que va desde `192.168.56.0/24`
hacia la red `192.168.57.0/24`, entrando por `enp0s3` y saliendo por
`enp0s8`:

``` bash
sudo iptables -A FORWARD \
  -s 192.168.56.10/32 \
  -d 192.168.57.0/24 \
  -i enp0s3 -o enp0s8 \
  -j AD_ACCESS
```

Se permitieron los puertos TCP necesarios:

``` bash
sudo iptables -A AD_ACCESS \
  -d 192.168.57.11 \
  -p tcp -m multiport --dports 53,88,389,445,3268 \
  -m conntrack --ctstate NEW,ESTABLISHED \
  -j ACCEPT
```

Y los puertos UDP necesarios:

``` bash
sudo iptables -A AD_ACCESS \
  -d 192.168.57.11 \
  -p udp -m multiport --dports 53,88,389 \
  -m conntrack --ctstate NEW,ESTABLISHED \
  -j ACCEPT
```

El resto se descarta:

``` bash
sudo iptables -A AD_ACCESS -j DROP
```

#### Puertos de Active Directory utilizados

  Servicio         Protocolo     Puerto Función
  ---------------- ----------- -------- ---------------------------------
  DNS              TCP/UDP           53 Resolver nombres del dominio
  Kerberos         TCP/UDP           88 Autenticación del dominio
  LDAP             TCP/UDP          389 Consultas al directorio
  SMB              TCP              445 Servicios y recursos de dominio
  Global Catalog   TCP             3268 Consultas al catálogo global

La regla de salto hacia `AD_ACCESS` limita el filtrado especial al
tráfico cuyo origen es LinuxServer. Los equipos de la red
`192.168.56.0/24` distintos de LinuxServer no entran en esa cadena por
esa regla concreta.

#### Comprobación de la autenticación

Desde LinuxServer se realizaron las siguientes operaciones:

``` bash
getent hosts windowsserver.blue.local
```

Resuelve el nombre del controlador de dominio.

``` bash
kinit dummyadmin@BLUE.LOCAL
klist
```

`kinit` solicita un ticket Kerberos y `klist` muestra el ticket
obtenido.

``` bash
sudo systemctl restart sssd
getent passwd dummyadmin@blue.local
id dummyadmin@blue.local
```

SSSD consulta el dominio y permite resolver la cuenta y sus grupos desde
Linux.

------------------------------------------------------------------------

## 2.4. Punto 5. Nuevo servidor OpenVPN en LinuxServer

Este es el último bloque de configuración de la práctica. La mayor parte
está implementada; queda pendiente completar la conectividad SSH hacia
WindowsClient y cerrar algunas pruebas.

### Objetivo

Crear una tercera VPN, independiente de Trusted y Untrusted, para
proporcionar acceso SSH controlado a los equipos autorizados de la red
de empleados `192.168.56.0/24`.

### Parámetros utilizados

  Parámetro                     Valor
  ----------------------------- -------------------
  Servidor OpenVPN              LinuxServer
  IP del servidor en LAN        `192.168.56.10`
  Transporte                    UDP
  Puerto                        1196
  Interfaz VPN del servidor     `tun0`
  Red VPN                       `192.168.60.0/24`
  IP del servidor en el túnel   `192.168.60.1`
  IP del cliente SI             `192.168.60.2`
  Cliente autorizado Linux      `192.168.56.101`
  Cliente autorizado Windows    `192.168.56.102`

### 2.4.1. PKI y certificados

Se preparó una infraestructura Easy-RSA en:

``` text
/etc/openvpn/easy-rsa-employees/
```

Los elementos comprobados fueron:

``` text
/etc/openvpn/easy-rsa-employees/pki/ca.crt
/etc/openvpn/easy-rsa-employees/pki/private/ca.key
/etc/openvpn/easy-rsa-employees/pki/issued/employees-server.crt
/etc/openvpn/easy-rsa-employees/pki/issued/employees-client.crt
/etc/openvpn/easy-rsa-employees/pki/private/employees-server.key
/etc/openvpn/easy-rsa-employees/pki/private/employees-client.key
```

La CA se identificó como `Employees-CA`. El certificado de CA era
autofirmado y tenía una validez de diez años, según la inspección
realizada.

Se verificó el certificado de cliente:

``` bash
openssl verify \
  -CAfile pki/ca.crt \
  pki/issued/employees-client.crt
```

Resultado obtenido:

``` text
pki/issued/employees-client.crt: OK
```

También se verificó el certificado de servidor para el propósito SSL de
servidor:

``` bash
openssl verify -purpose sslserver \
  -CAfile pki/ca.crt \
  pki/issued/employees-server.crt
```

Resultado obtenido:

``` text
pki/issued/employees-server.crt: OK
```

**Seguridad:** `ca.key`, `employees-server.key` y `employees-client.key`
son claves privadas. No deben copiarse a informes, capturas ni
repositorios. En las evidencias se muestran únicamente nombres, permisos
y resultados de verificación, nunca el contenido de las claves.

### 2.4.2. Servicio OpenVPN

Se instaló OpenVPN en LinuxServer y se arrancó la instancia:

``` bash
sudo systemctl start openvpn-server@employees
sudo systemctl status openvpn-server@employees --no-pager
```

Se comprobó que el servicio quedaba activo y que el registro mostraba:

``` text
Initialization Sequence Completed
```

Esto indica que OpenVPN terminó la inicialización y creó la interfaz
TUN.

La interfaz del servidor se comprobó con:

``` bash
ip -br -4 addr
```

Resultado observado:

``` text
enp0s3  UP       192.168.56.10/24
tun0    UNKNOWN  192.168.60.1/24
```

El puerto UDP 1196 se comprobó con:

``` bash
sudo ss -lunp | grep 1196
```

La unidad systemd utilizada es:

``` text
openvpn-server@employees.service
```

La ruta exacta del fichero de configuración del servidor no quedó
registrada en los comandos compartidos. En Debian con esta plantilla
suele ser `/etc/openvpn/server/employees.conf`, pero debe confirmarse en
el equipo antes de tratarlo como ruta definitiva:

``` bash
sudo systemctl cat openvpn-server@employees
sudo systemctl show -p ExecStart openvpn-server@employees
sudo find /etc/openvpn -maxdepth 3 -type f -print
```

### 2.4.3. Reenvío IPv4 y rutas

LinuxServer debe actuar como router entre la red VPN Employees y la LAN
de empleados.

Se activó el reenvío IPv4:

``` bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Para que persista después de reiniciar se creó:

``` text
/etc/sysctl.d/99-employees-vpn.conf
```

Con el contenido:

``` text
net.ipv4.ip_forward=1
```

Se comprobó el valor efectivo:

``` bash
cat /proc/sys/net/ipv4/ip_forward
```

Resultado esperado:

``` text
1
```

La tabla de rutas de LinuxServer mostró:

``` text
192.168.56.0/24 dev enp0s3
192.168.60.0/24 dev tun0
```

El cliente SI, una vez conectado a Employees, debía enviar el tráfico
destinado a `192.168.56.0/24` a través de `192.168.60.1`. Se comprobó
mediante:

``` bash
ip route get 192.168.56.101
```

En LinuxClient se añadió una ruta de retorno para alcanzar la red VPN:

``` bash
sudo ip route add 192.168.60.0/24 via 192.168.56.10 dev enp0s3
```

Se verificó con:

``` bash
ip route get 192.168.60.2
```

La ruta de retorno es fundamental: el equipo de destino debe saber cómo
devolver el tráfico a la red VPN `192.168.60.0/24`.

### 2.4.4. Reglas iptables de Employees en LinuxServer

Se creó la cadena:

``` bash
sudo iptables -N EMPLOYEES_ACCESS
```

El tráfico que entra desde la VPN y se dirige a la LAN de empleados se
envía a esa cadena:

``` bash
sudo iptables -A FORWARD \
  -s 192.168.60.0/24 \
  -d 192.168.56.0/24 \
  -i tun0 -o enp0s3 \
  -j EMPLOYEES_ACCESS
```

Se permitió SSH a LinuxClient:

``` bash
sudo iptables -A EMPLOYEES_ACCESS \
  -d 192.168.56.101 \
  -p tcp --dport 22 \
  -m conntrack --ctstate NEW,ESTABLISHED \
  -j ACCEPT
```

Y SSH a WindowsClient:

``` bash
sudo iptables -A EMPLOYEES_ACCESS \
  -d 192.168.56.102 \
  -p tcp --dport 22 \
  -m conntrack --ctstate NEW,ESTABLISHED \
  -j ACCEPT
```

El resto del tráfico que alcanza la cadena se descarta:

``` bash
sudo iptables -A EMPLOYEES_ACCESS -j DROP
```

Para permitir el retorno de las sesiones SSH establecidas se añadieron
reglas en `FORWARD`:

``` bash
sudo iptables -A FORWARD \
  -s 192.168.56.101 \
  -d 192.168.60.0/24 \
  -i enp0s3 -o tun0 \
  -p tcp --sport 22 \
  -m conntrack --ctstate ESTABLISHED \
  -j ACCEPT
```

``` bash
sudo iptables -A FORWARD \
  -s 192.168.56.102 \
  -d 192.168.60.0/24 \
  -i enp0s3 -o tun0 \
  -p tcp --sport 22 \
  -m conntrack --ctstate ESTABLISHED \
  -j ACCEPT
```

Se añadieron descartes para impedir que el resto del tráfico reenviado
entrase o saliese por la interfaz VPN:

``` bash
sudo iptables -A FORWARD -i tun0 -j DROP
sudo iptables -A FORWARD -o tun0 -j DROP
```

Y se impidió que el cliente VPN accediese directamente a los servicios
del propio LinuxServer:

``` bash
sudo iptables -A INPUT -i tun0 -j DROP
```

**Interpretación:** el cliente VPN puede iniciar conexiones SSH hacia
los destinos autorizados. Las respuestas pertenecientes a sesiones
establecidas se permiten de vuelta. Los demás paquetes reenviados desde
la VPN se descartan.

### 2.4.5. Persistencia

Se instaló el mecanismo de persistencia:

``` bash
sudo apt update
sudo apt install iptables-persistent
```

Se guardaron las reglas:

``` bash
sudo netfilter-persistent save
```

El fichero generado es:

``` text
/etc/iptables/rules.v4
```

Se habilitó el servicio de reglas:

``` bash
sudo systemctl enable netfilter-persistent
```

También se habilitó el arranque automático de OpenVPN:

``` bash
sudo systemctl enable openvpn-server@employees
```

Se comprobó el estado:

``` bash
sudo systemctl is-enabled netfilter-persistent
sudo systemctl is-active netfilter-persistent

sudo systemctl is-enabled openvpn-server@employees
sudo systemctl is-active openvpn-server@employees
```

Los resultados observados fueron `enabled` y `active` para ambos
servicios.

### 2.4.6. Conexión del cliente SI

El perfil del cliente se encuentra en:

``` text
/home/si/vpn/employees/employees.ovpn
```

La conexión se inició desde SI con:

``` bash
sudo openvpn --cd ~/vpn/employees --config employees.ovpn
```

Se introdujo la contraseña de la clave privada cuando el cliente la
solicitó.

Una vez conectado, SI mostró la interfaz `tun2` con dirección
`192.168.60.2/24`.

Se verificó el camino hacia LinuxClient:

``` bash
ip route get 192.168.56.101
```

Resultado observado:

``` text
192.168.56.101 via 192.168.60.1 dev tun2 src 192.168.60.2
```

Se comprobó el puerto SSH:

``` bash
nc -nvz -w 5 192.168.56.101 22
```

Y se accedió:

``` bash
ssh -b 192.168.60.2 dummyadmin@192.168.56.101
```

Dentro de LinuxClient se comprobó el origen de la sesión:

``` bash
echo "$SSH_CONNECTION"
```

El origen observado fue `192.168.60.2`, confirmando que el SSH se
estableció a través de Employees.

------------------------------------------------------------------------

## 2.5. Punto 6. Verificación y pruebas

El enunciado pide comprobar nueve aspectos. La matriz de estado
detallada aparece en el apartado 6 de estos apuntes. Las verificaciones
ya realizadas incluyen:

-   Dos VPN independientes en LinuxRouter1.
-   Asignación de direcciones de las redes VPN.
-   Publicación mediante puertos 42000 y 42001 del host.
-   Acceso HTTP/HTTPS y bloqueo de otros servicios desde
    Trusted/Untrusted.
-   Reglas de filtrado para Active Directory.
-   Autenticación de LinuxServer contra `BLUE.LOCAL`.
-   Conexión de SI a Employees.
-   SSH desde Employees a LinuxClient.

Quedan verificaciones concretas pendientes, especialmente la conexión
SSH a WindowsClient y la demostración final de algunos bloqueos y de la
autenticación negativa por certificado.

------------------------------------------------------------------------

# 3. Comandos y ficheros

## 3.1. Comandos de iptables

  ------------------------------------------------------------------------
  Comando / opción                     Significado
  ------------------------------------ -----------------------------------
  `iptables -N CADENA`                 Crea una cadena personalizada

  `iptables -A CADENA ...`             Añade una regla al final

  `iptables -I CADENA N ...`           Inserta una regla en la posición N

  `iptables -D CADENA N`               Elimina la regla número N

  `iptables -S`                        Muestra las reglas en formato de
                                       comandos

  `iptables -L -n -v --line-numbers`   Lista reglas, contadores y números
                                       de línea

  `iptables-save`                      Exporta las reglas actuales

  `iptables-restore`                   Restaura reglas desde un fichero

  `-s`                                 Dirección IP o red de origen

  `-d`                                 Dirección IP o red de destino

  `-i`                                 Interfaz por la que entra el
                                       paquete

  `-o`                                 Interfaz por la que sale el paquete

  `-p tcp` / `-p udp`                  Selecciona protocolo

  `--dport`                            Puerto de destino

  `--sport`                            Puerto de origen

  `-m multiport --dports`              Permite indicar varios puertos de
                                       destino

  `-m conntrack`                       Permite filtrar por estado de
                                       conexión

  `--ctstate NEW`                      Primeros paquetes de una conexión
                                       nueva

  `--ctstate ESTABLISHED`              Paquetes de una conexión ya
                                       establecida

  `-j ACCEPT`                          Acepta el paquete

  `-j DROP`                            Descarta el paquete sin responder
  ------------------------------------------------------------------------

### Cadenas principales

-   **INPUT:** tráfico destinado al propio equipo.
-   **OUTPUT:** tráfico generado por el propio equipo.
-   **FORWARD:** tráfico que atraviesa el equipo porque este actúa como
    router.

Una regla en `FORWARD` no controla las conexiones destinadas al propio
router. Para eso se utiliza `INPUT`.

### Contadores

``` bash
sudo iptables -L EMPLOYEES_ACCESS -n -v --line-numbers
```

Los contadores `pkts` y `bytes` permiten saber qué reglas están
recibiendo tráfico. Son útiles para demostrar que una regla ACCEPT o
DROP se está aplicando.

### Cuidado con el orden

iptables evalúa las reglas de arriba abajo. Cuando una regla coincide y
ejecuta un destino terminal como ACCEPT o DROP, el recorrido de esa
cadena termina.

Por eso se colocan primero los permisos específicos y después el DROP
general.

## 3.2. Estados de conexión

  -----------------------------------------------------------------------
  Estado                              Significado práctico
  ----------------------------------- -----------------------------------
  `NEW`                               Paquete que inicia una conexión

  `ESTABLISHED`                       Tráfico de una conexión que ya
                                      tiene estado registrado

  `RELATED`                           Tráfico relacionado con una
                                      conexión existente

  `INVALID`                           Paquete que no encaja en una
                                      conexión válida
  -----------------------------------------------------------------------

En esta práctica se utilizó especialmente `NEW,ESTABLISHED` para
permitir el inicio de SSH y `ESTABLISHED` para permitir las respuestas.

## 3.3. Comandos de red y diagnóstico

  ---------------------------------------------------------------------------------
  Comando                                       Para qué sirve
  --------------------------------------------- -----------------------------------
  `ip -br -4 addr`                              Muestra interfaces e IP IPv4 de
                                                forma resumida

  `ip route`                                    Muestra la tabla de rutas

  `ip route get IP`                             Indica la interfaz, gateway e IP
                                                origen que se usarán para llegar a
                                                un destino

  `ip route add RED via GATEWAY dev INTERFAZ`   Añade una ruta

  `ip neigh`                                    Muestra la caché ARP/vecinos

  `ping -c 4 IP`                                Comprueba conectividad ICMP

  `nc -nvz -w 5 IP PUERTO`                      Comprueba si se puede abrir una
                                                conexión TCP al puerto

  `ss -tulnp`                                   Muestra puertos TCP/UDP y procesos
                                                que escuchan

  `tcpdump -ni INTERFAZ filtro`                 Captura paquetes en una interfaz

  `hostname`                                    Identifica la máquina en la que se
                                                ejecuta el comando
  ---------------------------------------------------------------------------------

### Interpretación de resultados de conectividad

-   **`succeeded` / `open`:** se ha establecido la conexión TCP.
-   **`Connection refused`:** el destino responde, pero rechaza la
    conexión; normalmente no hay un servicio escuchando o el sistema
    envía un RST.
-   **`Connection timed out`:** no se recibió respuesta dentro del
    tiempo de espera. Puede deberse a un DROP de firewall, un filtro
    intermedio o un problema de retorno.
-   **`No route to host`:** no existe una ruta válida o se ha recibido
    un rechazo de red/host.
-   **Ping correcto:** demuestra conectividad ICMP, pero no garantiza
    que TCP/22 esté permitido.

Un `Connection refused` no demuestra por sí solo que una regla DROP esté
funcionando. Para demostrar un bloqueo por firewall conviene combinar el
resultado del cliente con los contadores de iptables o una captura de
paquetes.

## 3.4. Comandos OpenVPN, systemd y certificados

  -------------------------------------------------------------------------------------------------------
  Comando                                                             Para qué sirve
  ------------------------------------------------------------------- -----------------------------------
  `openvpn --version`                                                 Muestra la versión instalada

  `systemctl start openvpn-server@employees`                          Arranca la instancia Employees

  `systemctl status openvpn-server@employees`                         Consulta su estado

  `systemctl enable openvpn-server@employees`                         Habilita su arranque automático

  `journalctl -u openvpn-server@employees -n 25`                      Consulta los últimos registros del
                                                                      servicio

  `openssl x509 -in certificado.crt -noout -subject -issuer -dates`   Muestra identidad, emisor y validez
                                                                      del certificado

  `openssl verify -CAfile ca.crt certificado.crt`                     Verifica la cadena del certificado
                                                                      contra la CA

  `openssl verify -purpose sslserver ...`                             Verifica también el propósito de
                                                                      servidor TLS

  `kinit usuario@REALM`                                               Solicita un ticket Kerberos

  `klist`                                                             Muestra tickets Kerberos

  `getent hosts nombre`                                               Resuelve un nombre mediante las
                                                                      fuentes configuradas

  `getent passwd usuario`                                             Resuelve una cuenta de usuario

  `id usuario`                                                        Muestra UID, GID y grupos
  -------------------------------------------------------------------------------------------------------

## 3.5. Ficheros importantes

  --------------------------------------------------------------------------------------------------------
  Máquina                 Fichero / directorio                                   Función
  ----------------------- ------------------------------------------------------ -------------------------
  LinuxServer             `/etc/openvpn/easy-rsa-employees/`                     Directorio de trabajo de
                                                                                 la PKI Employees

  LinuxServer             `pki/ca.crt`                                           Certificado público de la
                                                                                 CA

  LinuxServer             `pki/private/ca.key`                                   Clave privada de la CA;
                                                                                 secreto crítico

  LinuxServer             `pki/issued/employees-server.crt`                      Certificado del servidor

  LinuxServer             `pki/private/employees-server.key`                     Clave privada del
                                                                                 servidor

  LinuxServer             `pki/issued/employees-client.crt`                      Certificado del cliente

  LinuxServer             `pki/private/employees-client.key`                     Clave privada del cliente

  LinuxServer             `/etc/sysctl.d/99-employees-vpn.conf`                  Persistencia de
                                                                                 `net.ipv4.ip_forward=1`

  LinuxServer             `/etc/iptables/rules.v4`                               Reglas IPv4 guardadas

  SI                      `/home/si/vpn/employees/employees.ovpn`                Perfil de conexión del
                                                                                 cliente Employees

  LinuxRouter2            `/root/firewall-backups/filter-pre-practica33.rules`   Copia de reglas anterior
                                                                                 a los cambios de
                                                                                 AD_ACCESS
  --------------------------------------------------------------------------------------------------------

### Ficheros o rutas que conviene localizar antes de modificar

-   Configuración exacta del servidor Employees: consultar
    `systemctl cat openvpn-server@employees` y
    `find /etc/openvpn -maxdepth 3 -type f`.
-   Configuraciones y certificados de Trusted/Untrusted: localizar bajo
    `/etc/openvpn` en LinuxRouter1.
-   Servicios o scripts de socat: consultar `pgrep -a socat`,
    `systemctl list-units --type=service | grep -i socat` y `ss -lunp`.

No se deben inventar nombres de ficheros ni sobrescribir una
configuración sin comprobar primero cuál está usando el servicio.

## 3.6. Persistencia: qué sobrevive a un reinicio

Hay tres mecanismos distintos:

1.  **OpenVPN:** `systemctl enable openvpn-server@employees` habilita el
    arranque automático del servicio.
2.  **iptables:** `netfilter-persistent save` guarda las reglas en
    `/etc/iptables/rules.v4`; el servicio `netfilter-persistent` las
    restaura al arrancar.
3.  **Reenvío IPv4:** `/etc/sysctl.d/99-employees-vpn.conf` conserva
    `net.ipv4.ip_forward=1`.

Guardar reglas, habilitar un servicio y activar una opción de kernel son
operaciones distintas. Para que la configuración sea persistente hay que
tratar cada una.

------------------------------------------------------------------------

# 4. Conceptos para estudiar el examen

## 4.1. ¿Qué diferencia hay entre una VPN y un firewall?

-   Una **VPN** crea un canal lógico protegido entre dos extremos.
    OpenVPN autentica los extremos y cifra el tráfico del túnel.
-   Un **firewall** decide qué paquetes pueden entrar, salir o atravesar
    un equipo.
-   Tener una VPN no significa que el usuario deba tener acceso a toda
    la red. Las reglas de firewall aplican el control de acceso después
    de establecer el túnel.

En esta práctica, OpenVPN proporciona conectividad remota y `iptables`
limita qué puede hacer cada tipo de usuario.

## 4.2. ¿Por qué se utilizan certificados?

Los certificados permiten asociar una identidad a una clave pública y
comprobar que esa identidad ha sido firmada por una CA de confianza.

Elementos:

-   **CA:** firma los certificados.
-   **Certificado:** contiene identidad y clave pública, entre otros
    datos.
-   **Clave privada:** demuestra que el titular controla la identidad
    asociada; nunca debe divulgarse.
-   **Certificado de servidor:** permite al cliente verificar la
    identidad del servidor.
-   **Certificado de cliente:** permite al servidor autenticar al
    cliente.

La CA privada es especialmente sensible. Si se compromete, un atacante
podría emitir certificados fraudulentos.

## 4.3. ¿Qué hace OpenVPN?

OpenVPN crea un túnel sobre UDP o TCP. En esta práctica se utiliza UDP.

-   El servidor escucha en un puerto.
-   El cliente contacta con la dirección y puerto del servidor.
-   Se negocia el canal seguro.
-   Se autentican los certificados.
-   Se crea una interfaz virtual TUN.
-   Se asignan direcciones de la red VPN.
-   Las rutas determinan qué tráfico circula por el túnel.

`tun0` no es una tarjeta física: es una interfaz virtual por la que se
transportan paquetes IP.

## 4.4. ¿Qué diferencia hay entre TUN y TAP?

-   **TUN:** trabaja con paquetes IP de capa 3. Es apropiado para
    enrutar redes IP.
-   **TAP:** trabaja con tramas Ethernet de capa 2. Puede transportar
    tráfico de nivel Ethernet, como broadcast.

En este laboratorio se utiliza TUN porque se conectan redes IP
distintas.

## 4.5. ¿Qué hace socat?

`socat` conecta dos flujos o sockets. En esta práctica se usa como relay
para publicar los puertos VPN del router a través del host.

No debe confundirse con un servidor VPN:

-   No asigna direcciones del túnel.
-   No autentica certificados.
-   No cifra el contenido de OpenVPN.
-   No sustituye a las reglas de firewall.
-   Solo transporta/redirige los datos entre los extremos configurados.

## 4.6. ¿Qué diferencia hay entre INPUT, OUTPUT y FORWARD?

Es una de las preguntas más importantes de iptables:

-   **INPUT:** el paquete termina en el propio equipo.
-   **OUTPUT:** el paquete lo genera el propio equipo.
-   **FORWARD:** el paquete atraviesa el equipo, que actúa como router.

Ejemplo:

-   Un SSH dirigido a LinuxServer afecta a INPUT.
-   Un `curl` iniciado por LinuxServer afecta a OUTPUT.
-   Un cliente VPN que accede a LinuxClient atraviesa FORWARD en
    LinuxServer.

Antes de escribir una regla hay que responder: **¿el paquete va dirigido
al firewall, lo genera el firewall o atraviesa el firewall?**

## 4.7. ¿Por qué usar una cadena personalizada?

Permite agrupar reglas de una política concreta.

Ejemplos de la práctica:

-   `VPN_ACCESS`: política para clientes de Trusted y Untrusted.
-   `AD_ACCESS`: política de LinuxServer hacia Active Directory.
-   `EMPLOYEES_ACCESS`: política de clientes conectados a Employees.

La cadena principal (`FORWARD`) envía el tráfico relevante a la cadena
personalizada. La cadena aplica los permisos y termina con un DROP
general.

## 4.8. ¿Qué significa `NEW,ESTABLISHED`?

Una conexión TCP comienza con el establecimiento de sesión. El primer
paquete que inicia la comunicación se clasifica como `NEW`. Una vez
establecida, los paquetes posteriores se clasifican como `ESTABLISHED`.

En esta práctica:

-   Se permite `NEW` para iniciar SSH hacia los equipos autorizados.
-   Se permite `ESTABLISHED` para que las respuestas de esa sesión
    vuelvan al cliente.
-   No se permite abrir cualquier conexión nueva desde la LAN hacia el
    cliente VPN.

La inspección de estado evita tener que abrir indiscriminadamente todo
el tráfico de retorno.

## 4.9. ¿Por qué importa la ruta de retorno?

Una conexión requiere ida y vuelta.

Ejemplo:

1.  SI (`192.168.60.2`) envía un SYN a LinuxClient (`192.168.56.101`) a
    través de Employees.
2.  LinuxServer reenvía el paquete a LinuxClient.
3.  LinuxClient recibe el SYN.
4.  LinuxClient debe saber que `192.168.60.0/24` se alcanza a través de
    LinuxServer (`192.168.56.10`).
5.  La respuesta vuelve por LinuxServer y entra en el túnel.

Si el destino responde por otro gateway, puede producirse enrutamiento
asimétrico y la sesión no se completa.

Por eso se añadió en LinuxClient:

``` bash
sudo ip route add 192.168.60.0/24 via 192.168.56.10 dev enp0s3
```

## 4.10. ¿Qué es el reenvío IPv4?

El kernel Linux no reenvía necesariamente paquetes entre interfaces por
defecto. Para que LinuxServer actúe como router se activa:

``` bash
sudo sysctl -w net.ipv4.ip_forward=1
```

-   Valor `0`: no reenvía tráfico IPv4 entre interfaces.
-   Valor `1`: permite el reenvío IPv4, sujeto a las reglas de firewall
    y a las rutas.

Activar forwarding no significa permitir todo: iptables sigue
controlando qué tráfico se reenvía.

## 4.11. ¿Qué diferencia hay entre enrutamiento y NAT?

-   **Enrutamiento:** decide por qué interfaz/gateway se envía un
    paquete hacia otra red. Las direcciones IP de origen y destino se
    mantienen.
-   **NAT:** modifica direcciones o puertos del paquete, normalmente en
    PREROUTING o POSTROUTING.

En Employees se configuró enrutamiento entre `192.168.60.0/24` y
`192.168.56.0/24`; no aparece una regla NAT en la configuración
compartida de LinuxServer.

## 4.12. ¿Cómo funciona la integración Linux con Active Directory?

En el laboratorio:

-   DNS permite localizar el dominio y sus servicios.
-   Kerberos proporciona autenticación mediante tickets.
-   LDAP permite consultar objetos del directorio.
-   SSSD integra las identidades del dominio con el sistema Linux.
-   `getent` consulta las fuentes de identidad configuradas.
-   `id` muestra UID, GID y grupos del usuario.

Secuencia de comprobación:

``` bash
getent hosts windowsserver.blue.local
kinit dummyadmin@BLUE.LOCAL
klist
getent passwd dummyadmin@blue.local
id dummyadmin@blue.local
```

## 4.13. ¿Cómo se diagnostica un fallo de conectividad?

Orden recomendado:

1.  Confirmar la máquina: `hostname`.
2.  Revisar IP e interfaz: `ip -br -4 addr`.
3.  Consultar la ruta: `ip route get IP_DESTINO`.
4.  Comprobar conectividad IP: `ping`.
5.  Comprobar el puerto: `nc -nvz -w 5 IP PUERTO`.
6.  Comprobar si el servicio escucha en destino: `ss -tulnp`.
7.  Revisar firewall y contadores: `iptables -S` y `iptables -L -n -v`.
8.  Capturar paquetes si sigue sin estar claro: `tcpdump`.
9.  Revisar logs del servicio: `journalctl -u servicio`.

No hay que modificar rutas o reglas sin saber primero qué camino sigue
el paquete.

------------------------------------------------------------------------

# 5. Dónde y cómo comprobar los funcionamientos

Esta sección sirve como guía de laboratorio y como lista de comprobación
para el examen.

## 5.1. Host SI --- socat y conexiones VPN

### Comprobar interfaces VPN

En SI:

``` bash
ip -br -4 addr
```

Esperado cuando están conectadas las VPN:

-   `tun0`: `192.168.58.2/24` (Trusted).
-   `tun1`: `192.168.59.2/24` (Untrusted).
-   `tun2`: `192.168.60.2/24` (Employees).

### Comprobar socat

En el host:

``` bash
pgrep -a socat
sudo ss -lunp | grep -E '42000|42001'
```

Deben aparecer los procesos o sockets asociados a los puertos
publicados.

### Comprobar las rutas

``` bash
ip route
ip route get 192.168.56.10
ip route get 192.168.56.101
```

La ruta seleccionada debe corresponder al túnel o interfaz que se
pretende probar.

## 5.2. LinuxRouter1 --- VPN y reglas de acceso

### Estado de OpenVPN

``` bash
sudo systemctl status openvpn-server@trusted --no-pager
sudo systemctl status openvpn-server@untrusted --no-pager
```

Los nombres concretos de las instancias deben confirmarse en la máquina;
se muestran como ejemplo de consulta si las instancias se llamaron
`trusted` y `untrusted`.

### Ver reglas y contadores

``` bash
sudo iptables -S
sudo iptables -L VPN_ACCESS -n -v --line-numbers
sudo iptables -L FORWARD -n -v --line-numbers
sudo iptables -L INPUT -n -v --line-numbers
```

### Probar los permisos desde cada VPN

Desde un cliente conectado a Trusted o Untrusted:

``` bash
curl -I http://192.168.56.10
curl -kI https://192.168.56.10
nc -nvz -w 5 192.168.56.10 22
```

Los accesos web deben funcionar si el servicio está activo. SSH debe
quedar bloqueado por la política aplicada a la VPN.

La excepción UDP 1196 hacia LinuxServer se prueba iniciando el perfil
Employees desde el cliente que tenga la ruta y acceso inicial
necesarios.

## 5.3. LinuxRouter2 --- restricciones de Active Directory

### Ver reglas

``` bash
sudo iptables -S
sudo iptables -L AD_ACCESS -n -v --line-numbers
sudo iptables -L FORWARD -n -v --line-numbers
```

### Comprobar servicios desde LinuxServer

``` bash
nc -nvz -w 5 192.168.57.11 53
nc -nvz -w 5 192.168.57.11 88
nc -nvz -w 5 192.168.57.11 389
nc -nvz -w 5 192.168.57.11 445
nc -nvz -w 5 192.168.57.11 3268
```

`nc` comprueba conectividad TCP. Para los puertos UDP, la ausencia de
respuesta no siempre significa que estén cerrados; hay que
complementarlo con logs, contadores o una herramienta específica del
protocolo.

### Comprobar autenticación desde LinuxServer

``` bash
getent hosts windowsserver.blue.local
kinit dummyadmin@BLUE.LOCAL
klist
sudo systemctl restart sssd
getent passwd dummyadmin@blue.local
id dummyadmin@blue.local
```

Una resolución correcta, un ticket Kerberos válido y la resolución del
usuario/grupos demuestran que los componentes de identidad están
funcionando.

## 5.4. LinuxServer --- VPN Employees

### Estado del servicio y puerto

``` bash
sudo systemctl is-enabled openvpn-server@employees
sudo systemctl is-active openvpn-server@employees
sudo systemctl status openvpn-server@employees --no-pager
sudo ss -lunp | grep 1196
```

### Estado del túnel y forwarding

``` bash
ip -br -4 addr
ip route
cat /proc/sys/net/ipv4/ip_forward
```

Esperado:

-   `tun0`: `192.168.60.1/24`.
-   Ruta conectada a `192.168.60.0/24`.
-   `ip_forward`: `1`.

### Ver reglas y contadores

``` bash
sudo iptables -S
sudo iptables -L EMPLOYEES_ACCESS -n -v --line-numbers
sudo iptables -L FORWARD -n -v --line-numbers
sudo iptables -L INPUT -n -v --line-numbers
```

La regla ACCEPT de TCP/22 debe incrementar sus contadores al probar SSH.
El DROP general debe incrementar cuando se intenta tráfico no autorizado
que atraviesa esa cadena.

### Comprobar persistencia

``` bash
sudo systemctl is-enabled netfilter-persistent
sudo systemctl is-active netfilter-persistent
sudo cat /etc/iptables/rules.v4
cat /etc/sysctl.d/99-employees-vpn.conf
```

No basta con que las reglas estén en memoria: deben estar guardadas en
el fichero y el servicio de persistencia debe estar habilitado.

## 5.5. SI conectado a Employees --- acceso a equipos autorizados

### Comprobar la dirección y ruta

``` bash
ip -br -4 addr
ip route get 192.168.56.101
```

La ruta observada hacia LinuxClient debe utilizar `tun2`, con origen
`192.168.60.2` y siguiente salto `192.168.60.1`.

### Comprobar SSH a LinuxClient

``` bash
nc -nvz -w 5 192.168.56.101 22
ssh -b 192.168.60.2 dummyadmin@192.168.56.101
```

Dentro de LinuxClient:

``` bash
echo "$SSH_CONNECTION"
```

La IP de origen debe ser `192.168.60.2`.

### Comprobar tráfico no autorizado

Ejemplos:

``` bash
nc -nvz -w 5 192.168.56.101 80
nc -nvz -w 5 192.168.56.101 443
nc -nvz -w 5 192.168.56.101 445
```

Para demostrar que el firewall lo bloquea, consultar inmediatamente los
contadores de `EMPLOYEES_ACCESS` en LinuxServer. Un puerto cerrado en el
equipo destino puede devolver `Connection refused` sin que el DROP de la
cadena haya sido el responsable.

------------------------------------------------------------------------

# 6. Pendiente y problemas actuales

## 6.1. Estado general del trabajo

  -----------------------------------------------------------------------
  Apartado / requisito                Estado según las pruebas
                                      compartidas
  ----------------------------------- -----------------------------------
  Dos servidores OpenVPN en           Configurados y conectados
  LinuxRouter1                        

  Direccionamiento Trusted y          Comprobado
  Untrusted                           

  Publicación 42000/42001 con socat   Configurada y utilizada

  Certificados para Trusted/Untrusted Configurados; conviene conservar
                                      evidencia de rechazo sin
                                      certificado válido

  Acceso web limitado desde           Probado
  Trusted/Untrusted                   

  Reglas de red de empleados en       Configuradas y con contadores
  LinuxRouter2                        

  Autenticación LinuxServer contra AD Comprobada con Kerberos y SSSD

  OpenVPN Employees en LinuxServer    Configurado y activo

  Certificados de Employees           CA y certificados creados y
                                      verificados con OpenSSL

  Reenvío IPv4 y rutas de Employees   Configurados

  Persistencia de OpenVPN y firewall  Servicios habilitados; falta
  Employees                           validar tras un reinicio controlado

  SSH Employees → LinuxClient         Funciona
  (`192.168.56.101`)                  

  SSH Employees → WindowsClient       Pendiente: timeout
  (`192.168.56.102`)                  

  Bloqueo de todo el tráfico no       Reglas configuradas; falta cerrar
  autorizado de Employees             pruebas y evidencias negativas

  Documentación final y capturas      Pendiente de recopilar y ordenar
  -----------------------------------------------------------------------

## 6.2. Problema pendiente: SSH hacia WindowsClient

WindowsClient tiene la dirección `192.168.56.102`.

Pruebas realizadas:

-   Desde LinuxServer, `ping 192.168.56.102` respondió.
-   Desde LinuxServer, `nc -nvz -w 5 192.168.56.102 22` terminó en
    timeout.
-   Desde LinuxClient (`192.168.56.101`), el ping a WindowsClient
    respondió.
-   Desde LinuxClient, la conexión TCP/22 también terminó en timeout.
-   En WindowsClient se comprobó que SSH escucha localmente y que las
    pruebas locales contra el puerto 22 funcionan.
-   La regla de firewall de OpenSSH aparecía habilitada en la consulta
    realizada, pero aún no se ha demostrado que no exista otra política
    o filtro que bloquee el tráfico entrante.

### Qué significa

El fallo no se explica por la regla `EMPLOYEES_ACCESS` de LinuxServer
cuando se prueba directamente desde LinuxClient: ambos equipos están en
la misma subred `192.168.56.0/24`, por lo que esa conexión no atraviesa
la VPN ni el firewall FORWARD de LinuxServer.

El problema debe seguir investigándose en WindowsClient o en el camino
de red local entre los equipos. No se debe afirmar todavía que la causa
sea exclusivamente Windows Defender Firewall.

### Qué debe hacer el compañero

1.  Revisar las políticas efectivas de Windows Defender Firewall,
    incluidas reglas de bloqueo y perfiles activos.
2.  Confirmar que `sshd` escucha en `192.168.56.102:22` o en todas las
    interfaces, no solo en loopback.
3.  Comprobar si Windows recibe los SYN desde LinuxClient y LinuxServer,
    por ejemplo con `pktmon`.
4.  Revisar rutas y gateway de WindowsClient, así como su perfil de red.
5.  Repetir primero la conexión directa LinuxClient → WindowsClient.
6.  Cuando funcione directamente, repetir SI → WindowsClient a través de
    Employees.
7.  Confirmar que el contador ACCEPT de `EMPLOYEES_ACCESS` y la regla de
    retorno correspondiente aumentan durante la conexión.

No se recomienda desactivar completamente el firewall de Windows ni
añadir reglas generales ANY/ANY. La solución debe mantener el mínimo
privilegio.

## 6.3. Verificación negativa de certificados Employees

Los certificados de cliente y servidor se verificaron correctamente
contra la CA. Falta conservar una prueba explícita de que el servidor
rechaza un cliente sin certificado válido o con certificado revocado.

La prueba debe realizarse con un perfil de laboratorio controlado, sin
borrar ni modificar las claves privadas válidas. Si se utiliza una CRL,
hay que comprobar que el servidor la tiene configurada y que rechaza el
certificado revocado.

También quedó pendiente revisar la discrepancia de identidad del
certificado que se observó durante las pruebas. Antes de regenerar
certificados, comparar:

``` bash
openssl x509 -in pki/issued/employees-server.crt -noout -subject -issuer -dates
```

y la identidad que espera el cliente en su configuración. La
verificación de CA y la coincidencia del nombre del servidor son
controles relacionados, pero no equivalentes.

## 6.4. Verificación final de tráfico bloqueado desde Employees

Las reglas de `EMPLOYEES_ACCESS` están configuradas con permisos TCP/22
a `.101` y `.102`, seguidos de DROP general.

Falta completar una batería de pruebas que demuestre:

-   SSH a LinuxClient permitido.
-   SSH a WindowsClient permitido cuando se resuelva su problema.
-   HTTP/HTTPS bloqueados desde Employees.
-   Otros puertos no autorizados bloqueados.
-   Acceso a redes no autorizadas bloqueado.
-   Acceso de los clientes VPN a servicios del propio LinuxServer
    restringido.

En cada prueba se deben guardar los contadores antes y después para
demostrar qué regla procesa los paquetes.

## 6.5. Comprobación de persistencia tras reinicio

En LinuxServer se confirmó que `netfilter-persistent` y
`openvpn-server@employees` estaban `enabled` y `active`, y que las
reglas estaban guardadas en `/etc/iptables/rules.v4`.

Para cerrar la prueba falta un reinicio controlado y comprobar después:

``` bash
cat /proc/sys/net/ipv4/ip_forward
sudo systemctl is-active netfilter-persistent
sudo systemctl is-active openvpn-server@employees
sudo iptables -S
ip -br -4 addr
sudo ss -lunp | grep 1196
```

El reinicio debe hacerse cuando no haya otras prácticas o máquinas que
dependan de LinuxServer.

------------------------------------------------------------------------

# 7. Chuleta rápida de examen

## 7.1. Si me piden crear una VPN OpenVPN

1.  Elegir un rango de túnel que no se solape con las redes existentes.
2.  Crear CA, certificado de servidor y certificados de cliente.
3.  Configurar puerto, protocolo y dispositivo TUN.
4.  Definir el pool de direcciones VPN.
5.  Arrancar el servicio.
6.  Configurar rutas hacia las redes necesarias.
7.  Activar forwarding en el router si debe reenviar tráfico.
8.  Configurar firewall con permisos mínimos.
9.  Probar autenticación, IP asignada, rutas y servicios.
10. Guardar configuración y habilitar persistencia.

## 7.2. Si me piden permitir solo SSH hacia dos equipos

Ejemplo para una cadena de tráfico reenviado desde una VPN:

``` bash
iptables -N VPN_SSH

iptables -A FORWARD -s 10.10.10.0/24 -d 192.168.1.0/24 -j VPN_SSH

iptables -A VPN_SSH -d 192.168.1.20 -p tcp --dport 22 \
  -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT

iptables -A VPN_SSH -d 192.168.1.21 -p tcp --dport 22 \
  -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT

iptables -A VPN_SSH -j DROP
```

Hay que añadir las reglas necesarias para permitir el tráfico de retorno
de las sesiones establecidas, respetando las interfaces y el sentido
real del tráfico.

## 7.3. Si me piden permitir DNS, Kerberos y LDAP contra AD

Puertos habituales utilizados en esta práctica:

``` text
DNS       TCP/UDP 53
Kerberos  TCP/UDP 88
LDAP      TCP/UDP 389
SMB       TCP 445
GC        TCP 3268
```

Ejemplo:

``` bash
iptables -A AD_ACCESS -d 192.168.57.11 -p tcp \
  -m multiport --dports 53,88,389,445,3268 -j ACCEPT

iptables -A AD_ACCESS -d 192.168.57.11 -p udp \
  -m multiport --dports 53,88,389 -j ACCEPT

iptables -A AD_ACCESS -j DROP
```

El salto desde FORWARD debe restringir qué origen y destino pasan por
esta cadena.

## 7.4. Si me piden que Linux enrute tráfico de una VPN

``` bash
sysctl -w net.ipv4.ip_forward=1
```

Persistencia:

``` bash
echo 'net.ipv4.ip_forward=1' > /etc/sysctl.d/99-vpn.conf
```

Después:

-   Comprobar rutas en el servidor VPN.
-   Comprobar rutas de retorno en los destinos.
-   Aplicar reglas FORWARD.
-   Verificar contadores y conectividad en ambos sentidos.

## 7.5. Comandos que conviene memorizar

``` bash
# Interfaces y rutas
ip -br -4 addr
ip route
ip route get IP

# Puertos y servicios
ss -tulnp
systemctl status SERVICIO
journalctl -u SERVICIO -n 30 --no-pager

# Firewall
iptables -S
iptables -L -n -v --line-numbers
iptables-save
netfilter-persistent save

# OpenVPN y certificados
openvpn --version
openssl x509 -in certificado.crt -noout -subject -issuer -dates
openssl verify -CAfile ca.crt certificado.crt

# Conectividad
ping -c 4 IP
nc -nvz -w 5 IP PUERTO
tcpdump -ni INTERFAZ 'host IP'
```

## 7.6. Ideas que hay que saber explicar oralmente

-   Una VPN cifra y autentica el túnel; el firewall limita los recursos
    accesibles.
-   Una CA firma certificados; la clave privada de la CA debe permanecer
    secreta.
-   TUN transporta paquetes IP; TAP transporta tramas Ethernet.
-   `socat` redirige tráfico, pero no sustituye a OpenVPN.
-   INPUT es tráfico destinado al firewall; OUTPUT lo genera el
    firewall; FORWARD lo atraviesa.
-   Las reglas se evalúan en orden.
-   `NEW` permite iniciar una conexión; `ESTABLISHED` permite tráfico de
    una sesión existente.
-   Un router necesita forwarding IPv4 y rutas de ida y vuelta.
-   Una ruta de retorno incorrecta puede romper una conexión aunque la
    ida llegue al destino.
-   Los contadores de iptables ayudan a demostrar qué regla ha actuado.
-   `Connection refused` y `Connection timed out` no significan lo
    mismo.
-   La persistencia de OpenVPN, sysctl e iptables se configura por
    mecanismos diferentes.

------------------------------------------------------------------------

**Fin de los apuntes.**\
La práctica debe considerarse técnicamente casi terminada, pero no
completamente cerrada hasta resolver el acceso SSH a WindowsClient,
completar las verificaciones pendientes y recopilar las evidencias
finales.
