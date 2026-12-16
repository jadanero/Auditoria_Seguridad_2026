Práctica 4.1 - Despliegue y Configuración de Suricata y OSSEC

1. Objetivos

El objetivo de esta práctica es familiarizarse con el despliegue y la configuración
de dos herramientas ampliamente utilizadas en entornos de monitorización y
detección de incidentes de seguridad:

• Suricata, sistema de detección y prevención de intrusiones en red
(IDS/IPS).
• OSSEC, sistema de detección de intrusiones basado en host (HIDS).

Durante la práctica se realizará la instalación, puesta en funcionamiento y
configuración básica de ambas herramientas, así como la integración de sus
registros con el sistema de centralización de logs empleado en prácticas anteriores.

Entorno de trabajo

• LinuxRouter1: instalación de Suricata.
• LinuxServer: instalación de OSSEC.

2. Instalación de Suricata

Descargue el código fuente de Suricata desde:

https://www.openinfosecfoundation.org/download/suricata-8.0.8.tar.gz

Realice la instalación y configuración básica en la máquina LinuxRouter1.

Nota: Debido a los requisitos de compilación y ejecución, es posible
que sea necesario aumentar la memoria RAM y el tamaño del disco
virtual asignados a la máquina.

Tareas

1. Descargar el paquete de instalación.
2. Compilar e instalar Suricata.
3. Verificar que el servicio funciona correctamente.
4. Comprobar que Suricata es capaz de capturar tráfico en la interfaz de red
correspondiente.

3. Instalación de OSSEC

Descargue OSSEC desde:

https://github.com/ossec/ossec-hids/archive/latest.tar.gz

Realice la instalación en la máquina LinuxServer.

1

---

Tareas

1. Descargar el código fuente.
2. Instalar y configurar OSSEC.
3. Verificar el correcto arranque del servicio.
4. Comprobar que el sistema genera eventos y alertas de forma adecuada.

4. Configuración de una alerta personalizada en OSSEC

Configure OSSEC para que genere una alerta cuando se detecte que un proceso
PHP ejecuta una shell o un comando del sistema operativo.

El objetivo es identificar posibles intentos de explotación de aplicaciones web
vulnerables que permitan la ejecución remota de comandos.

Para ello puede hacer uso de auditd para generar los datos que necesita OSSEC
para generar la alerta.

Entregable

• Configuración realizada.
• Evidencias de la generación de la alerta.
• Explicación breve del mecanismo utilizado para su detección.

5. Configuración de una alerta personalizada en Suricata

Uno de los objetivos habituales de un IDS de red es detectar comportamientos
asociados a accesos remotos no autorizados.

Configure una regla personalizada en Suricata que genere una alerta cuando, en
una conexión monitorizada por el sensor, se detecte el envío de alguno de los
siguientes comandos:

• ls
• cat
• nc
• curl

La alerta deberá incluir información suficiente para identificar la comunicación
en la que se ha producido la detección.

Entregable

• Regla o reglas creadas.
• Evidencia de funcionamiento mediante capturas de pantalla o registros de
alerta generados.

2

---

6. Envío de registros al sistema central de logs

Configure tanto Suricata como OSSEC para que sus registros se envíen al servidor
de centralización de logs empleado en prácticas anteriores mediante rsyslog.

Tareas

1. Configurar el envío remoto de eventos.
2. Verificar la recepción de los registros en el servidor central.
3. Comprobar que las alertas generadas en los apartados anteriores aparecen
correctamente registradas.

Entregable

• Configuración realizada.

3
