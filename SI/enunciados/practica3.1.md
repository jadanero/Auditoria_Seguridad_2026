Práctica 3.1 – Instalación de OpenVAS desde
código fuente

1. Introducción

En esta práctica se llevará a cabo la instalación de OpenVAS (Open Vulnerability Assessment Scanner) sobre un sistema Debian 13 (Trixie), realizando
la compilación e instalación directamente a partir de su código fuente.

Aunque actualmente existen métodos de instalación más sencillos, como el
uso de paquetes precompilados, resulta interesante conocer el procedimiento
de instalación desde las fuentes originales del software. Este proceso permite
comprender mejor las dependencias, los componentes y los pasos necesarios para
desplegar aplicaciones complejas en un sistema Linux.

La instalación de OpenVAS es un proceso relativamente largo y requiere prestar
atención a los distintos pasos, por lo que será importante seguir cuidadosamente
la documentación oficial.

2. Máquina y entorno de trabajo

La instalación se realizará en una máquina virtual nueva que se incorporará a la
red de prácticas.

Las características de la máquina serán las siguientes:

Parámetro           Configuración

Sistema operativo    Debian 13 (Trixie)
Nombre del equipo   openvas
Dirección IP        192.168.56.11
Usuario del sistema  dummyadmin
Contraseña         palangana2026.ABC

Se recomienda realizar una instalación limpia de Debian Trixie para evitar
posibles conflictos con configuraciones o paquetes anteriores.

2.1. Recursos de almacenamiento

OpenVAS necesita una cantidad considerable de espacio en disco para instalar
sus componentes, almacenar las bases de datos de vulnerabilidades y mantener
los resultados de los escaneos.

Se recomienda disponer de al menos 20 GB de espacio libre para completar
la instalación y permitir su funcionamiento.

Si la máquina virtual todavía no dispone de espacio suficiente, puede ampliar el
disco virtual de su máquina 10.6.24.X unos cuantos gigabytes adicionales.

1

---

Antes de realizar la ampliación, compruebe cuánto espacio tiene disponible y
dimensione el disco teniendo en cuenta las necesidades actuales y futuras de la
instalación.

2.2. Configuración de red

La máquina deberá incorporarse a la red de prácticas con la dirección IP indicada
anteriormente.

La topología de red que se utilizará es la siguiente:

Figure 1: Topología de red

En primer lugar, deberá configurar la conectividad de la máquina con Internet
utilizando alguno de los LinuxRouters disponibles en la infraestructura.

No es necesario incorporar esta máquina al Active Directory (AD), ya
que OpenVAS funcionará de manera independiente.

Compruebe que la máquina tiene conectividad tanto con Internet como con el
resto de los equipos de la infraestructura antes de comenzar la instalación.

3. Proceso de instalación

La instalación deberá realizarse siguiendo el procedimiento oficial de compilación
desde las fuentes publicado por Greenbone:

Documentación oficial de Greenbone – Instalación desde código fuente

Este documento describe las dependencias necesarias, la preparación del entorno,
la descarga de los componentes, su compilación y la configuración final del
servicio.

Para acceder posteriormente a la interfaz de administración de OpenVAS se
utilizarán las siguientes credenciales:

Parámetro   Valor

Usuario     admin

2

---

Parámetro   Valor

Contraseña  patata2026.ABC

3.1. Consideraciones durante la instalación

El proceso de instalación es largo y consta de numerosas operaciones. Por ello,
se recomienda seguir estas indicaciones:

• Lea detenidamente la documentación oficial antes de ejecutar cada bloque
de comandos.
• No se limite a copiar y pegar los comandos. Intente comprender qué hace
cada uno y qué resultado se espera obtener.
• Compruebe previamente las rutas y los directorios utilizados en los coman-
dos. Por ejemplo, si una instrucción copia archivos desde una determinada
ubicación, verifique que dicha ubicación existe realmente en su sistema.
• Preste especial atención a los mensajes de error y a las dependencias que
puedan faltar.
• No continúe con el siguiente paso si el anterior ha finalizado con errores
sin haberlos investigado.

Se recomienda especialmente crear un pequeño script o documento
de seguimiento en el que vaya anotando los comandos ejecutados y los pasos
completados. Esto facilitará la identificación de posibles errores y permitirá
repetir el proceso de instalación en caso de que sea necesario.

Aunque la documentación oficial pueda presentar diferencias respecto a la versión
de Debian utilizada, la instalación puede realizarse sobre Debian Trixie. Es
posible que durante el proceso aparezcan algunas dificultades relacionadas con
las dependencias o con las versiones de determinados componentes. Deberá
investigar y resolver estos problemas utilizando la documentación disponible.

El objetivo no es únicamente conseguir que OpenVAS funcione, sino también
comprender el proceso de instalación y ser capaz de resolver los problemas que
puedan aparecer durante el despliegue.

4. Verificación del funcionamiento

Una vez finalizada la instalación, la máquina deberá quedar funcionando como
servidor de OpenVAS, manteniendo disponible su interfaz web de administración
en el puerto TCP 9392.

Para comprobar que la instalación se ha realizado correctamente, deberá realizar
las siguientes verificaciones:

4.1. Acceso a la interfaz web

• Compruebe que los servicios de OpenVAS están correctamente iniciados.

3

---

• Acceda a la interfaz web desde un navegador.
• Verifique que puede autenticarse utilizando las credenciales indicadas ante-
riormente.
• Compruebe que la interfaz está operativa y que los componentes necesarios
se encuentran disponibles.

4.2. Ejecución de escaneos

Una vez comprobado el acceso a la interfaz, deberá realizar al menos dos escaneos
de vulnerabilidades:

1. Un escaneo sobre la máquina 192.168.56.10.
2. Un segundo escaneo sobre otra máquina de la infraestructura interna de
su red.

Configure los escaneos de forma que permitan identificar los servicios disponibles
y las posibles vulnerabilidades de los equipos analizados.

4.3. Generación de informes

Finalmente, compruebe que OpenVAS es capaz de:

• Ejecutar los escaneos sin errores.
• Detectar los servicios y puertos disponibles en los equipos analizados.
• Identificar y clasificar las posibles vulnerabilidades.
• Generar informes con los resultados de los escaneos.
• Consultar y exportar los informes generados.

5. Resultado esperado

Al finalizar la práctica deberá disponer de una máquina Debian Trixie con
OpenVAS instalado y operativo desde sus fuentes originales.

La instalación deberá cumplir las siguientes condiciones:

• La máquina tendrá el nombre openvas y la dirección IP 192.168.56.11.
• El servicio será accesible mediante su interfaz web en el puerto TCP 9392.
• La autenticación en la plataforma funcionará correctamente.
• Se habrán realizado satisfactoriamente al menos dos escaneos sobre equipos
de la infraestructura.
• Se habrán generado y consultado los informes correspondientes a dichos
escaneos.

El objetivo final es disponer de una plataforma funcional de análisis de vulnerabilidades que permita evaluar el estado de seguridad de los equipos de la
infraestructura de prácticas.

4
