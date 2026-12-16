Práctica Final Bloque — Emulación de examen
práctico.

Introducción

En esta práctica se realizará un simulacro de examen práctico que se hará en
este caso en parejas. Utilizando solo como fuente los apuntes que ha tomado a lo
largo del curso completará una configuración de equipos para una infraestructura
que se describe a continuación.

La práctica se realizará en los equipos locales con el virtual box instalado en
los propios equipos.

Dispone de uno archivo de tipo OVA en el directorio /VB/si/OVAs/ que contiene 2 máquinas ya instaladas de windows server y linux trixie. Impórtelas
y generé a partir de ellas las máquinas que pueda necesitar para realizar este
ejercicio.

Para la realización del ejercicio NO se permitirá utilización de otra fuente que
no sean sus propios apuntes de clase. NO se usará ningun tipo de LLM, ni
Internet, de forma consultiva para su realización. En el examen práctico real se
dejarán solo apuntes analógicos pero en este si los apuntes están en cualquier
otro formato se podrán utilizar.

Como es un examen de prueba, podrá incorporar o anotar las partes que le falten,
pero sería recomendable que se tratase de realizar el examen sin anotaciones o
busquedas adicionales para probar si realmente los apuntes que ha tomado son o
no realmente útiles de cara al examen.

Disposicion de los grupos

• 10.1.1.14 SI01
• 10.1.1.16 SI02
• 10.1.1.24 SI03
• 10.1.1.26 SI04
• 10.1.1.34 SI05
• 10.1.1.36 SI06
• 10.1.1.44 SI07
• 10.1.1.46 SI08
• 10.1.1.54 SI09
• 10.1.1.56 SI10
• 10.1.1.64 SI11
• 10.1.1.66 SI12

Topología de red

Para realizar la práctica, se utilizará la siguiente topología de red:

1

---

Figure 1: Topología de red

• Linux1
• Linux2
• Linux3
• bluead
• LinuxRouter1

1. Creación de la topología marcada

En la topología que se muestra, tendremos un equipo Linux haciendo las veces
de router. Tendrá una interfaz en la red HostOnly y la otra interfaz será una
interfaz de tipo NAT.

El resto de equipos tendrán su unica interfaz en modo HostOnly por lo que la
única manera de acceder a la red será a través de LinuxRouter1. Este equipo
hará las veces de NAT para toda la infraestructura.

Todos los equipos deben tener conectividad entre si así como conectividad con el
exterior.

2. Configuración del AD en el equipo Windows

El dominio a configurar será el blue.local y el equipo windows bluead será el
DC que proveerá de credenciales al resto de la infraestructura.

Los equipos linux1,linux2 y linux3 deberán integrarse dentro de dicho dominio.

3. Creacion de OU y usuarios

Se generará una Unidad organizativa llamada usuarios dentro de blue.local
donde se almacenarán los usuarios del dominio.

2

---

Se crearán un total de 4 usuarios:

• usurio: user1 password: 2026ABC.patata
• usurio: user2 password: 2026ABC.patata2
• usurio: user3 password: 2026ABC.patata3
• usurio: user4 password: 2026ABC.patata4

4. Crear shared Folder para Homes y Profiles

Se creara el directorio c:\share\ en el equipo bluead donde tendremos los
directorios:

• homes
• profiles

Y se compartirán via SMB para que los homes y profiles de los usuarios se
almacenen en el equipo windows.

3
