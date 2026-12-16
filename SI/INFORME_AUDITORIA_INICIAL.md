# Informe de auditoría inicial

**Estado general: el proyecto no está listo para considerarse completo.** Hay prácticas con fallos concretos en comandos y configuración, otras que siguen expresamente pendientes y varias listas marcadas como completas sin suficiente evidencia local para respaldarlas.

Revisé el inventario del proyecto, los enunciados disponibles y las memorias, apuntes, checklists y documentos de traspaso. No modifiqué archivos ni ejecuté cambios en las máquinas. La auditoría refleja lo que puede acreditarse con los archivos del proyecto; no puedo confirmar el estado actual de las VM solo a partir de estas memorias.

## Hallazgos que requieren atención primero

### Prioridad inmediata: credenciales expuestas

La memoria de la práctica 1 contiene credenciales de acceso del host y de cuentas del laboratorio en texto claro, incluso dentro de etiquetas visuales de «spoiler». Si alguna sigue vigente, debe tratarse como expuesta. Además, el repositorio conserva hashes LDAP de contraseñas de usuarios; un hash no es texto claro, pero los valores débiles o conocidos del laboratorio pueden ser vulnerables a intentos de recuperación fuera de línea.

Referencia: [Practica1__1SI.md](practicas/Practica1__1SI.md#L1).

### Prioridad alta: deficiencias que pueden impedir el funcionamiento

- **Práctica 1.1:** la guía tiene casillas de Windows Server sin marcar y su sección de Windows 11 es incompleta y reutiliza requisitos de Windows Server. En la configuración Linux, `nano etc/apache2/...` omite la `/` inicial y la prueba HTTPS usa el puerto `433` en vez del `443`. La regla de SSH contiene dos valores contradictorios para `PermitRootLogin`; la ruta de CA escrita no coincide con la ruta configurada.  
  Referencia: [Practica1__1SI.md](practicas/Practica1__1SI.md#L74).

- **Práctica 1.2:** el montaje NFS apunta a `192.168.56.102` —WindowsClient—, no al LinuxServer que la misma memoria presenta como servidor NFS. La carpeta Samba se crea bajo `/srv/samba/smbshare`, pero el archivo de prueba se escribe en `/smbshare`; también se intenta listar el recurso en `192.168.56.102`. La CA de SSH se guarda con un nombre de archivo distinto del configurado en `sshd_config`, y el documento reconoce que las pruebas siguieron autenticándose con claves normales. Pese a ello, las comprobaciones finales están marcadas como completas, incluida la prueba de CA. El destino de `rdiff-backup` es la carpeta de datos cifrados sin montarla mediante EncFS, lo que mezcla el repositorio de backup con los datos del sistema cifrado.  
  Referencia: [Practica1_2_SI.md](practicas/Practica1_2_SI.md#L126).

- **Práctica 1.3:** la configuración de Windows asigna a un host de `192.168.57.0/24` una puerta de enlace de `192.168.56.0/24`, y DNS externos, incompatibles con la integración posterior en AD. `Set-LocalUser` usa la contraseña como nombre de cuenta. La memoria también marca completado IIS/PHP, pero conserva la instalación de PHP 8.5.10 mientras los apuntes posteriores dicen que se actualizó a 8.5.13: hace falta confirmar la versión realmente instalada.  
  Referencias: [Practica1_3_SI.md](practicas/Practica1_3_SI.md#L155) y [Practica1_3_SI.md](practicas/Practica1_3_SI.md#L201).

- **Práctica 1.4:** la documentación reconoce que el DNS solo se configuró en LinuxBackup, LinuxClient y LinuxServer; faltan routers y Windows, y no consta persistencia tras reinicio. El enunciado incluye además análisis periódico con Windows Defender y backups de WindowsServer, pero la memoria local cubre DNS, Samba, backup/ClamAV de LinuxServer. Por tanto, faltan dos bloques obligatorios.  
  Referencia: [Practica1_4_SI.md](practicas/Practica1_4_SI.md#L86).

- **Práctica 2.2:** el documento declara que el aprovisionamiento del controlador de dominio en LinuxBackup quedó iniciado pero sin salida final. El servicio, Kerberos y la unión de clientes seguían sin verificarse; la propia memoria identifica estos puntos como pendientes. No debe contarse como completada.  
  Referencia: [Practica2_2_SI.md](practicas/Practica2_2_SI.md#L185).

- **Práctica 3.3:** la memoria enumera pendientes concretos: SSH a WindowsClient con timeout, pruebas negativas de certificados, bloqueos de tráfico no autorizado y persistencia tras reinicio. El documento es explícito y no presenta la práctica como cerrada.  
  Referencia: [Practica_3_3_OpenVPN_iptables_apuntes.md](practicas/Practica_3_3_OpenVPN_iptables_apuntes.md#L1577).

- **Práctica 3.4:** la memoria más reciente afirma que se migraron logs, backups y firewall, pero deja un límite importante: la salida general de Windows sigue en `Allow`, así que el mínimo privilegio no está completo. También admite que OpenVAS no tiene prueba específica de usuario señuelo. El documento de traspaso, anterior, muestra como pendientes TLS, migración de NFS y cortafuegos; probablemente está desactualizado, pero contradice el estado final y debe reconciliarse. La tabla de evidencias repite la fila de cortafuegos Linux.  
  Referencias: [Practica3_4_SI.md](practicas/Practica3_4_SI.md#L441) y [Traspaso_Practica_3_4_SI.md](practicas/Traspaso_Practica_3_4_SI.md#L591).

## Correspondencia y estado por práctica

| Práctica | Documentación encontrada | Estado según la evidencia local |
|---|---|---|
| 1.1 | `Practica1__1SI.md` | Parcial; errores de comandos, credenciales expuestas y configuración Windows incompleta. |
| 1.2 | `Practica1_2_SI.md` | No acreditada; hay direcciones/rutas incorrectas y una prueba de CA que el propio texto dice que no funcionó. |
| 1.3 | `Practica1_3_SI.md`, `Requisitos practica 1_3_SI.md` | Amplia, pero mezcla requisitos y estados; contiene comandos/configuraciones incorrectos. El checklist secundario marca demasiados elementos como completos sin evidencias adjuntas. |
| 1.4 | `Practica1_4_SI.md` | Parcial; DNS incompleto y faltan las actividades de Windows del enunciado. |
| 2.1 | `Practica2_1_SI.md` | Parcial y técnicamente débil en etapas iniciales: se documenta LDAP sin TLS y después LDAPS; la CA se crea en el propio servidor LDAP y se reutiliza el mismo archivo de configuración. No hay evidencia local suficiente para certificar todas las uniones y claves SSH. |
| 2.2 | `Practica2_2_SI.md` | Incompleta de forma explícita; dominio todavía no confirmado. |
| 2.3 | `README_practica_2_3.md` | Es la memoria más estructurada. Aun así, el perfil móvil solo tiene atributos configurados, no una prueba real de sincronización; tampoco se presentan salidas finales propias de LinuxServer. |
| 2.4 | `apuntes_practica2_4.md` | Cobertura narrativa amplia de los requisitos, pero no incluye los scripts ni salidas adjuntas que permitirían verificar varias afirmaciones sensibles (contraseñas en `pass`, alertas y permisos). |
| 2.5 | Solo `enunciados/practica2.5.md` | Sin memoria o evidencia de resolución. |
| 3.1 | `Apuntes_Practica_3_2_OpenVAS.md` es documentación relacionada, pero se titula 3.2 | No hay una memoria inequívoca de 3.1. Los apuntes incluyen evidencia de OpenVAS, pero también reconocen comparaciones Delta pendientes y una revisión de resultados aún por cerrar. |
| 3.2 | `Apuntes_Practica_3_2_OpenVAS.md` | Complementaria; no se encontró enunciado 3.2 en el directorio. |
| 3.3 | `Practica_3_3_OpenVPN_iptables_apuntes.md` | Parcial, con bloqueos funcionales y pruebas pendientes detallados arriba. |
| 3.4 | `Practica3_4_SI.md`, `Traspaso_Practica_3_4_SI.md` | Avance importante, pero no cerrado; el documento reciente reconoce mínimo privilegio incompleto en Windows y falta de evidencia de señuelo en OpenVAS. |
| 4.1 | `Practica4_1_SI.md`, `Entregas_Practica_4_1.md` | Bien documentada y con pruebas concretas de OSSEC, Suricata y envío TLS. La evidencia está transcrita en Markdown, no hay capturas o artefactos de salida adjuntos en el árbol. |

## Calidad de las explicaciones y evidencia

Las mejores memorias distinguen entre «configurado», «probado» y «pendiente» y documentan resultados observados, en particular las prácticas 2.3, 3.3, 3.4 y 4.1. Sin embargo, la calidad es desigual:

- Algunos documentos dicen “Funciona” o marcan `[x]` sin incluir la salida, el comando de comprobación completo o una captura.
- Las prácticas 1.2 y 1.3 contienen errores ejecutables que invalidan parte de esas marcas.
- Las rutas de evidencia externas de `chatgpt.com/library` no están disponibles como archivos locales y no sirven para verificar este inventario.
- Hay un conjunto de documentos de traspaso con estados anteriores a los informes más recientes. En 3.4, la diferencia de estado es material.
- El enunciado de la práctica 1.1 exige un correo con la contraseña del host; no encontré correo ni evidencia local de ese entregable.

No encontré PDFs en el árbol: los enunciados disponibles son Markdown, aunque algunos documentos hagan referencia a PDF. Tampoco encontré scripts/configuraciones exportados ni capturas independientes; las evidencias están transcritas en las memorias.

## Orden recomendado para corregir

1. **Credenciales:** si siguen vigentes, rotarlas y retirar los secretos de las memorias compartidas.
2. **Práctica 2.2:** confirmar el resultado del aprovisionamiento y el estado del dominio antes de basar el resto del proyecto en esa configuración.
3. **Prácticas 1.2 y 1.3:** corregir primero comandos, direcciones, puertas de enlace, DNS, rutas y pruebas SSH/CA; revisar después las casillas de finalización.
4. **Práctica 1.4:** completar las tareas de Windows y el alcance DNS faltante.
5. **Práctica 3.3:** resolver o documentar los timeouts, las pruebas negativas de seguridad y la persistencia tras reinicio.
6. **Práctica 3.4:** reducir la salida general permitida en Windows o documentar con precisión la excepción; reconciliar el traspaso antiguo y aportar evidencia faltante.
7. **Trazabilidad restante:** completar la práctica 2.5, aclarar la correspondencia 3.1/3.2 y añadir evidencia reproducible para las casillas marcadas como completas.

**Nota de estado del repositorio:** `git status` ya mostraba archivos eliminados en la raíz y documentos nuevos bajo `practicas/`, además de una modificación en `../AS/yone 1.md`. No los alteré; conviene conservar este estado en mente al planificar correcciones.
