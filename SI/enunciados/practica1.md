Práctica 1

Instalación de Debian y configuración de LAMP

1. Introducción

Cada grupo dispone de una máquina accesible mediante SSH o RDP (rdesktop) en la dirección IP 10.6.24.X, donde X corresponde al número de
grupo.

Por ejemplo, para el grupo SI01, la máquina asignada será 10.6.24.1.

Esta máquina será el equipo de trabajo principal y en ella se realizarán todas
las instalaciones y configuraciones necesarias para desarrollar la práctica.

Como primera tarea, deberá modificarse la contraseña del usuario si. La
contraseña del usuario root deberá mantenerse sin cambios.

La máquina dispone de VirtualBox, que será la plataforma utilizada para crear
y realizar las pruebas de instalación de la infraestructura solicitada.

Dentro de la misma red se encuentra disponible, en la dirección 10.6.24.100,
un servidor Samba que contiene tres imágenes ISO. Estas imágenes deberán
descargarse, ya que serán necesarias para crear las máquinas virtuales que
compondrán la infraestructura.

En esta primera práctica se crearán tres máquinas virtuales:

• Un servidor Debian Linux.
• Un servidor Windows Server.
• Un equipo Windows 11 Pro.

2. Instalación del servidor Debian

Se deberá crear e instalar una máquina virtual con Debian Server, utilizando
los siguientes parámetros:

• Instalación: servidor sin entorno gráfico.
• Memoria RAM: 1 GB.
• Disco duro: 4 GB.
• Acceso remoto: SSH.
• Nombre del equipo: linuxserver.
• Dominio: blue.local.
• Usuario: dummyadmin.
• Contraseña: palangana2026.ABC.

2.1. Requisitos y restricciones

El servidor deberá cumplir los siguientes requisitos:

1

---

• Deberá disponer de un servidor web Apache.
• Deberá tener instalado y operativo PHP.
• Deberá tener instalado y operativo MariaDB.
• El usuario dummyadmin deberá disponer de permisos para utilizar sudo y
poder ejecutar cualquier comando con privilegios administrativos.
• Deberá instalarse PowerShell en el sistema.

2.2. Configuración de HTTPS

Se deberá configurar Apache para permitir conexiones mediante HTTPS.

Para ello:

• Deberá habilitarse el módulo mod_ssl.
• Se deberá generar una clave y un certificado autofirmado.
• El certificado deberá utilizar como Common Name (CN) el siguiente
nombre:

linuxserver.blue.local

• La clave privada generada deberá utilizarse para configurar correctamente
el servicio HTTPS de Apache.

2.3. Configuración de red

La máquina virtual deberá disponer de dos adaptadores de red:

1. Una red de tipo NAT Network.
2. Una red de tipo Host-Only.

3. Instalación de Windows Server

Se deberá crear una máquina virtual con Windows Server utilizando los
siguientes recursos:

• Memoria RAM: 4 GB.
• Disco duro: 30 GB.
• Procesadores: 2 CPUs.
• Edición: Standard con Experiencia de escritorio.
• Contraseña: palangana2026.ABC.

Aunque la instalación inicial se realizará utilizando la interfaz gráfica, las siguientes configuraciones deberán realizarse posteriormente desde la línea de
comandos utilizando PowerShell.

3.1. Configuración del sistema

Se deberá configurar el sistema con los siguientes parámetros:

2

---

• Nombre del equipo: windowsserver.
• Usuario: dummyadmin.
• El usuario dummyadmin deberá pertenecer al grupo Administradores.
• Deberá habilitarse la administración remota.

3.2. Administración remota

El sistema deberá configurarse para permitir su administración remota mediante:

• PowerShell Remoting (PSRemoting).
• SSH, mediante la instalación y configuración del servicio sshd.

4. Instalación de Windows 11 Pro

Se deberá crear una tercera máquina virtual con Windows 11 Pro utilizando
los siguientes parámetros:

• Edición: Windows 11 Pro.
• Memoria RAM: 4 GB.
• Disco duro: 40 GB.
• Procesadores: 2 CPUs.
• Nombre del equipo: windowsclient1.
• Usuario: dummyadmin.
• Contraseña: palangana2026.ABC.

4.1. Configuración del sistema

Una vez instalado Windows 11 Pro, se deberá configurar el sistema para:

• Utilizar el nombre de equipo windowsient1.
• Uso empresarial.
• Crear el usuario dummyadmin.
• Incluir al usuario dummyadmin en el grupo Administradores.
• Habilitar la administración remota.

5. Resumen de la infraestructura

Al finalizar la práctica, deberá disponerse de tres máquinas virtuales correctamente instaladas y configuradas:

Máquina         Sistema operativo    RAM Disco CPU Nombre

Servidor Linux   Debian Server             1      4 —  linuxserver
GB   GB

3

---

Máquina         Sistema operativo    RAM Disco CPU Nombre

Servidor        Windows Server           4     30    2  windowsserver
Windows        Standard          GB   GB
Cliente         Windows 11 Pro          4     40    2  windowsclient1
Windows                     GB   GB

El objetivo de esta primera práctica es disponer de una infraestructura virtual
funcional sobre VirtualBox, con los servicios y mecanismos de administración
remota indicados correctamente configurados.

6. Entregables

• Pequeño informe en el que se pongan los comandos de consola ejecutados
para realizar las diferentes configuraciones.
• Correo con el password que habéis puesto a la máquina Host, la 10.6.24.X,
a la dirección del profesor.

4
