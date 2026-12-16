Práctica 2 — Primera parte: OpenLDAP como
servicio de usuarios centralizado

Introducción

En esta práctica se llevará a cabo la instalación, configuración y puesta en
funcionamiento de un servidor OpenLDAP con el objetivo de centralizar la
gestión de usuarios y grupos de los diferentes equipos Linux de la infraestructura.

Hasta este momento, cada equipo puede disponer de sus propios usuarios y
grupos almacenados localmente. Este sistema presenta varios inconvenientes
cuando el número de equipos aumenta, ya que es necesario crear y mantener las
cuentas de usuario de manera independiente en cada máquina.

Para solucionar este problema se utilizará OpenLDAP (Lightweight Directory Access Protocol) como servicio centralizado de directorio. El servidor
almacenará la información de los usuarios y grupos, mientras que los equipos
cliente consultarán dicho servidor para realizar la autenticación y obtener la
información de las cuentas.

Como servidor LDAP se utilizará el equipo LinuxBackup, mientras que el resto
de equipos Linux de la maqueta actuarán como clientes del servicio.

Recordatorio de la topología de red

Para realizar la práctica se utilizará la topología de red definida en la infraestructura de laboratorio:

Figure 1: Topología de red

En esta primera parte de la práctica nos centraremos exclusivamente en los
equipos Linux, puesto que el servicio OpenLDAP que se va a configurar estará
destinado a proporcionar autenticación centralizada a dichos equipos.

Por este motivo, las máquinas Windows de la maqueta no serán necesarias durante
el desarrollo de esta parte de la práctica y pueden apagarse para simplificar el
entorno de trabajo.

1

---

El equipo LinuxBackup tendrá el papel de servidor central de directorio,
mientras que LinuxClient y el resto de equipos Linux actuarán como clientes
que consultarán la información almacenada en LDAP.

De esta manera, las cuentas de usuario dejarán de depender exclusivamente de
la configuración local de cada equipo y pasarán a estar gestionadas desde un
único punto central.

1.   Configuración de un servidor OpenLDAP en LinuxBackup

1.1. Instalación del servicio OpenLDAP

El primer paso consiste en preparar el equipo LinuxBackup para que funcione
como servidor de directorio.

Para ello se instalarán los paquetes necesarios para disponer del servicio slapd
y de las herramientas de administración de LDAP:

apt install slapd ldap-utils

El paquete slapd proporciona el servidor OpenLDAP, mientras que ldap-utils
contiene diferentes herramientas que permiten consultar y modificar el directorio,
entre ellas ldapsearch, ldapadd y slapcat.

Durante la instalación se establecerá la contraseña del administrador de OpenLDAP:

Password de administración de OpenLDAP: patata2026.ABC

Una vez instalado el servicio, será necesario configurar la estructura inicial del
directorio de acuerdo con el dominio utilizado en la infraestructura.

En esta práctica se utilizará el dominio:

blue.local

Por tanto, la base del árbol LDAP será:

dc=blue,dc=local

1.2. Configuración del dominio LDAP

El directorio LDAP debe disponer de una entrada raíz que represente el dominio
utilizado.

La configuración deberá generar una estructura equivalente a la siguiente:

dn: dc=blue,dc=local
objectClass: top
objectClass: dcObject
objectClass: organization

2

---

o: blue.local
dc: blue

Esta entrada constituye la raíz del árbol LDAP. A partir de ella se crearán
posteriormente las diferentes unidades organizativas y objetos que contendrán la
información de los usuarios y grupos.

Para comprobar la estructura almacenada en el directorio se puede utilizar la
herramienta slapcat, que permite obtener una representación del contenido de
la base de datos LDAP.

slapcat

El resultado deberá mostrar una entrada similar a:

dn: dc=blue,dc=local
objectClass: top
objectClass: dcObject
objectClass: organization
o: blue.local
dc: blue

1.3. Creación de la estructura organizativa del directorio

Una vez creada la raíz del directorio, se procederá a organizar la información
mediante diferentes unidades organizativas (OU).

Esta organización permite separar los diferentes tipos de objetos almacenados en
LDAP y facilita posteriormente las búsquedas y la administración del directorio.

En este caso se crearán dos unidades organizativas principales:

• People, destinada a almacenar los usuarios.
• Groups, destinada a almacenar los grupos.

Ambas unidades utilizarán la clase de objeto:

organizationalUnit

1.4. Unidad organizativa People

La unidad People será utilizada para almacenar las cuentas de usuario que
posteriormente podrán autenticarse en los equipos Linux.

La entrada correspondiente deberá tener una estructura similar a:

dn: ou=People,dc=blue,dc=local
objectClass: organizationalUnit
ou: People

Por tanto, todos los usuarios que se creen posteriormente se encontrarán bajo:

ou=People,dc=blue,dc=local

3

---

1.5. Unidad organizativa Groups

De manera similar, se creará una segunda unidad organizativa denominada
Groups.

Esta unidad estará destinada a almacenar los grupos utilizados por los usuarios
del sistema.

La estructura será similar a:

dn: ou=Groups,dc=blue,dc=local
objectClass: organizationalUnit
ou: Groups

Los grupos LDAP quedarán, por tanto, almacenados bajo:

ou=Groups,dc=blue,dc=local

1.6. Creación del usuario dummyadmin

Una vez preparada la estructura del directorio, se procederá a crear el primer
usuario LDAP. Para comprobar posteriormente el funcionamiento de la autenticación centralizada se utilizará una cuenta denominada dummyadmin.

La información de este usuario se almacenará mediante un fichero LDIF (LDAP
Data Interchange Format). Este formato permite representar los objetos que
se quieren introducir en el directorio LDAP.

El usuario deberá contener la información necesaria para que pueda ser utilizado
tanto como objeto LDAP como cuenta de usuario Linux.

Para ello se utilizarán principalmente las siguientes clases:

• inetOrgPerson
• posixAccount
• shadowAccount

La clase inetOrgPerson proporciona atributos habituales de una persona dentro de un directorio LDAP, mientras que posixAccount permite almacenar la
información necesaria para representar una cuenta de usuario compatible con
sistemas Unix/Linux.

Por su parte, shadowAccount proporciona atributos relacionados con la información de contraseñas y políticas de expiración.

1.7. Consulta de los schemas

Para conocer los atributos disponibles en cada clase se pueden consultar los
schemas proporcionados por OpenLDAP.

En concreto, se revisarán los siguientes archivos:

4

---

/etc/ldap/schema/inetorgperson.schema
/etc/ldap/schema/nis.schema

El  archivo  inetorgperson.schema  contiene  la  definición  de  la  clase
inetOrgPerson y sus correspondientes atributos.

El archivo nis.schema contiene, entre otras, las definiciones de las clases:

posixAccount
shadowAccount
posixGroup

La consulta de estos archivos permite identificar qué atributos son necesarios
para construir correctamente el objeto de usuario.

1.8. Generación de la contraseña

La contraseña del usuario dummyadmin será:

palangana2026.ABC

Sin embargo, no se almacenará directamente la contraseña en texto plano. LDAP
permite almacenar una representación hash de la misma.

Para generar el hash se utilizará la herramienta slappasswd.

Por ejemplo:

slappasswd -s palangana

que produce una salida similar a:

{SSHA}S1iphTJ5g6O7FmPP10ETEhYO0zLFAPi/

En el fichero LDIF se utilizará el hash correspondiente a la contraseña real:

palangana2026.ABC

De esta manera, la contraseña no se almacenará directamente en el directorio.

1.9. Creación del fichero LDIF

Se creará un fichero LDIF que contenga todos los atributos necesarios para el
usuario dummyadmin.

El objeto deberá encontrarse dentro de la unidad organizativa People:

ou=People,dc=blue,dc=local

El DN del usuario será, por tanto, de la forma:

dn: uid=dummyadmin,ou=People,dc=blue,dc=local

El objeto deberá incluir los atributos necesarios para las clases inetOrgPerson,
posixAccount y shadowAccount.

5

---

Entre ellos se encontrarán los atributos relacionados con:

• Identificación del usuario.
• Nombre y apellidos.
• UID.
• GID.
• Directorio personal.
• Shell de inicio de sesión.
• Información de la contraseña.

Una vez creado el fichero LDIF, se introducirá el usuario en el directorio mediante
las herramientas de administración de LDAP.

Finalmente, se utilizará slapcat para comprobar que el objeto ha sido almacenado correctamente.

2. Configuración de un cliente OpenLDAP en LinuxClient

Una vez configurado el servidor, el siguiente objetivo será configurar un equipo
cliente para que pueda utilizar las cuentas almacenadas en el servidor LDAP.

En este caso se utilizará el equipo LinuxClient.

El objetivo será que LinuxClient pueda consultar el servidor OpenLDAP para
obtener la información de los usuarios y realizar la autenticación de los mismos.

De esta forma, un usuario que no exista localmente en LinuxClient podrá iniciar
sesión utilizando las credenciales almacenadas en LinuxBackup.

2.1. Instalación de los paquetes necesarios

En primer lugar, se instalarán los paquetes necesarios para integrar Linux con
LDAP mediante SSSD (System Security Services Daemon):

apt install sssd-ldap ldap-utils

SSSD actuará como intermediario entre el sistema Linux y el servidor LDAP.

Cuando el sistema necesite obtener información sobre un usuario o autenticarlo,
SSSD realizará las consultas correspondientes contra el directorio.

2.2. Configuración de SSSD

La configuración de SSSD se realizará mediante el archivo:

/etc/sssd/sssd.conf

Este archivo definirá el dominio LDAP utilizado y especificará cómo debe
obtenerse la información de usuarios y grupos.

La configuración tendrá una estructura similar a:

6

---

[sssd]
services = nss, pam
domains = ponloquequieras

[domain/ponloquequieras]
id_provider = ldap
auth_provider = ldap

# Configuración de nuestro OpenLDAP
ldap_uri =
ldap_search_base =

# Mapeo para usuarios
ldap_user_search_base =
ldap_user_object_class = posixAccount

ldap_user_name =
ldap_user_uid_number =
ldap_user_gid_number =
ldap_user_home_directory =
ldap_user_shell =

# Mapeo para grupos
ldap_group_search_base =
ldap_group_object_class = posixGroup

ldap_group_name =
ldap_group_gid_number =

Cada una de estas opciones tiene una función concreta dentro de la integración.

La opción:

id_provider = ldap

indica que la fuente de información de las identidades será LDAP.

Por otro lado:

auth_provider = ldap

indica que LDAP también será utilizado para realizar la autenticación.

La dirección del servidor LDAP se establecerá mediante:

ldap_uri =

y la raíz desde la que se realizarán las búsquedas mediante:

ldap_search_base =

En este caso se utilizará como base del directorio:

7

---

dc=blue,dc=local

2.3. Configuración de usuarios

Para que SSSD pueda localizar los usuarios almacenados en LDAP se especificará
la unidad organizativa People como base de búsqueda:

ldap_user_search_base =

Además, se indicará que los objetos de usuario utilizan la clase:

ldap_user_object_class = posixAccount

Los atributos LDAP deberán asociarse con los campos utilizados por Linux para
representar una cuenta.

Por ejemplo:

ldap_user_name =
ldap_user_uid_number =
ldap_user_gid_number =
ldap_user_home_directory =
ldap_user_shell =

Estas opciones permiten establecer la correspondencia entre los atributos LDAP
y la información que necesita el sistema operativo.

2.4. Configuración de grupos

El mismo procedimiento se realizará para los grupos.

Los grupos estarán almacenados dentro de:

ou=Groups,dc=blue,dc=local

y utilizarán la clase:

ldap_group_object_class = posixGroup

También será necesario realizar el mapeo de los atributos correspondientes:

ldap_group_name =
ldap_group_gid_number =

De esta manera, Linux podrá tratar los grupos LDAP de forma equivalente a los
grupos locales.

2.5. Prueba de autenticación centralizada

Una vez configurado SSSD, se comprobará que LinuxClient puede obtener
correctamente la información del usuario desde el servidor LDAP.

8

---

Para comprobar que realmente se está utilizando el directorio centralizado, se
eliminará de LinuxClient el usuario local dummyadmin.

El usuario deberá mantenerse únicamente en el servidor OpenLDAP.

Posteriormente se intentará iniciar sesión en LinuxClient utilizando:

Usuario: dummyadmin
Contraseña: palangana2026.ABC

Si la configuración es correcta, LinuxClient podrá obtener la información de
dummyadmin desde LinuxBackup y permitirá iniciar sesión aunque la cuenta no
exista de manera local.

Esta prueba permite comprobar que la autenticación ya no depende exclusivamente de la base de usuarios local del equipo.

3. Generación de usuarios y grupos en OpenLDAP

Una vez comprobado el funcionamiento con el usuario de prueba, se procederá a
completar el directorio LDAP con los usuarios definitivos de la infraestructura.

Se crearán las cuentas correspondientes a:

• Alice
• Bob
• Trudy

Además de los usuarios, se crearán los grupos necesarios para organizar las
cuentas.

Los usuarios y grupos locales correspondientes en LinuxClient serán eliminados
para comprobar que la información utilizada por el sistema procede realmente
del servidor LDAP.

El usuario root se mantendrá localmente, ya que es necesario conservar una
cuenta administrativa local que permita acceder al sistema incluso en caso de
que el servidor LDAP no esté disponible.

3.1. Extensión de la autenticación al resto de equipos Linux

Una vez verificado el funcionamiento de la autenticación centralizada en LinuxClient, se repetirá el proceso en el resto de equipos Linux de la maqueta.

Cada equipo deberá configurarse como cliente LDAP y utilizar LinuxBackup
como servidor central de usuarios.

El objetivo final es que todos los equipos Linux utilicen la misma fuente de
información para los usuarios y grupos.

De esta manera, un usuario creado en OpenLDAP podrá autenticarse desde
cualquiera de los equipos configurados como clientes, sin necesidad de crear
manualmente la cuenta en cada máquina.

9

---

La infraestructura pasará así de un modelo basado en cuentas locales independientes a un modelo centralizado.

4. Configuración de LDAPS

Hasta este punto, la comunicación entre los clientes y el servidor LDAP se ha
realizado sin utilizar cifrado TLS.

Esto implica que la información intercambiada entre cliente y servidor podría
viajar sin protección por la red.

Para solucionar este problema se configurará LDAPS, permitiendo que las
comunicaciones con el servidor LDAP se realicen mediante una conexión cifrada.

Para ello será necesario generar una Autoridad de Certificación (CA) y
utilizarla para firmar un certificado destinado al servidor LDAP.

El certificado deberá identificar al servidor como:

linuxbackup.blue.local

4.1. Configuración del certificado

Para la generación del certificado se utilizará un archivo de configuración similar
al siguiente:

[req]
distinguished_name = dn
req_extensions = ext
prompt = no

[dn]
CN = linuxbackup.blue.local

[ext]
subjectAltName = DNS:linuxbackup.blue.local

El Common Name (CN) identifica el servidor, mientras que subjectAltName permite especificar el nombre DNS con el que los clientes identificarán al servidor.

En este caso se utilizará:

linuxbackup.blue.local

4.2. Generación de la clave privada

En primer lugar se generará la clave privada del servidor:

openssl genrsa -out archivo.key 2048

10

---

Esta clave deberá mantenerse protegida, ya que será utilizada posteriormente
para las operaciones criptográficas relacionadas con el certificado del servidor
LDAP.

4.3. Generación de la solicitud de certificado

A continuación se generará una solicitud de firma de certificado (CSR):

openssl req -new -key archivo.key -out archivo.csr -config schema.conf

La CSR contendrá la información necesaria para que la Autoridad de Certificación
pueda firmar el certificado del servidor.

4.4. Firma del certificado mediante la CA

Finalmente, la solicitud será firmada utilizando la clave de la Autoridad de
Certificación:

openssl x509 -req \
-in archivo.csr \
-CA archivoCA.crt \
-CAkey archivoCA.key \
-CAcreateserial \
-out archivo.crt \
-days 36500 \
-sha256 \
-extensions ext \
-extfile schema.conf

El resultado será el certificado que utilizará el servidor LDAP para proporcionar
conexiones seguras.

Una vez configurado LDAPS en LinuxBackup, los clientes deberán modificar su
configuración para utilizar el protocolo seguro en lugar de conexiones LDAP sin
cifrar.

5. Creación de un schema propio para almacenar claves
SSH

Como ampliación de la configuración del directorio, se creará un schema personalizado de OpenLDAP que permita almacenar las claves públicas SSH de
los usuarios directamente dentro del directorio LDAP.

La finalidad de esta configuración es poder consultar desde LDAP la clave
pública asociada a cada usuario y utilizarla posteriormente para la autenticación
mediante SSH.

El schema deberá crearse dentro de:

cn=schema,cn=config

11

---

y tendrá como DN:

dn: cn=blueSSH,cn=schema,cn=config

Para este schema se utilizará el OID:

1.3.6.1.4.1.42.1

5.1. Creación del atributo ssh_authorized_key

El nuevo schema deberá definir un atributo denominado:

ssh_authorized_key

Este atributo almacenará la clave pública SSH del usuario.

Para el tipo de dato se utilizará la sintaxis LDAP destinada a almacenar una
secuencia de octetos:

1.3.6.1.4.1.1466.115.121.1.40

La idea es que cada usuario LDAP pueda disponer de un atributo similar a:

ssh_authorized_key: <clave-publica-ssh>

De esta forma, la clave pública deja de tener que almacenarse exclusivamente en
el archivo local:

~/.ssh/authorized_keys

y pasa a estar disponible dentro del directorio centralizado.

El schema deberá definir tanto el atributo como la clase de objeto necesaria para
poder utilizar dicho atributo dentro de las entradas LDAP de los usuarios.

5.2 Configuracion de sssd

A los atributos de usuarios y grupos que antes hemos relacionado con variables
obtenidas del LDAP, falta poner agregar el atributo de la clave ssh.

ldap_user_ssh_public_key =

Deberá realizar el respectivo cambio con su valor correcto en sssd.conf*.

5.3 Configuración sshd

Para la realización del proceso de obtención de claves el sistema ya no utilizará
un fichero, por lo que se deberá decir al servidor ssh que para la verificación de
dichas claves debe ejecutar un comando de la suite sssd.

sss_ssh_authorizedkeys

Para su configuración dentro de sshd existen las variables:

AuthorizedKeysCommand ruta_completa_al_sss_ssh_authorizedkeys
AuthorizedKeysCommandUser nobody

12

---

La idea es descomentarlas y poner el valor apropiado para que sshd pueda realizar
el proceso de autenticación mediante keys obteniéndolas desde el servidor de
usuarios.

6. Schema para almacenar el certificado CA (Opcional)

Como ampliación opcional de la práctica, se puede crear un segundo schema
destinado a almacenar en LDAP el certificado de la Autoridad de Certificación
que se utilizará para verificar a los usuarios.

Para este schema se utilizará el OID:

1.3.6.1.4.1.42.2

El atributo se denominará:

ssh_trustedCA

y utilizará igualmente la sintaxis:

1.3.6.1.4.1.1466.115.121.1.40

Este atributo permitirá almacenar el certificado de confianza utilizado por SSH.

A diferencia de la clave pública del usuario, el certificado de la CA no es un
dato específico de cada usuario. Se trata de un certificado general que puede
utilizarse para verificar diferentes usuarios.

Por este motivo, el certificado podrá almacenarse en una unidad organizativa
independiente dentro del árbol LDAP.

La ubicación concreta dentro del árbol podrá elegirse en función de la organización
final del directorio.

6.1. Actualización automática de las claves SSH

Finalmente, para evitar que los sistemas clientes tengan que actualizar manualmente sus archivos de claves cada vez que se produzca un cambio en LDAP, se
utilizará cron para automatizar el proceso.

El objetivo será disponer de un mecanismo que consulte periódicamente el
directorio LDAP, genere o actualice el archivo de claves correspondiente y
provoque la recarga de la configuración necesaria para que SSH utilice los nuevos
valores.

De esta manera, si se modifica una clave pública o la información relacionada con
la autenticación SSH en LDAP, los equipos clientes podrán detectar el cambio y
actualizar su configuración automáticamente.

13

---

Con esta última configuración se consigue extender el uso del directorio LDAP
más allá de la autenticación tradicional del sistema, utilizando OpenLDAP como
repositorio central también para la información necesaria en la autenticación
SSH.

14
