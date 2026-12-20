# SDA — Tema 07. Gestión segura de la entrega de software

La entrega segura comprende todas las etapas que convierten el código en software utilizable: repositorio, compilación, dependencias, empaquetado, almacenamiento y despliegue en desarrollo, pruebas y producción. Un fallo en cualquier eslabón puede alterar el producto final o exponer datos y credenciales.

## 1. Amenazas a lo largo de la entrega

Los apuntes describen ocho escenarios:

1. **Bad code:** código vulnerable o malicioso introducido en el repositorio. Consecuencias: puertas traseras y pérdida de confianza en las revisiones. Mitigar con revisión, permisos, protección de ramas, SAST y formación. Se cita la prueba de concepto de commits hipócritas en Linux.
2. **Compromise source control:** plataforma de control de versiones comprometida, con robo o alteración del código. Mitigar con MFA, monitorización de Git y firma de commits. Se cita el incidente de PHP.
3. **Modify code:** el proceso de build usa código ajeno al control de versiones; el binario difiere del fuente. Compilaciones reproducibles, integridad de build y auditorías; ejemplo Webmin.
4. **Compromise build platform:** infraestructura de compilación manipulada; puede propagar malware a escala. Monitorización, segmentación y detección de alteraciones en binarios; ejemplo SolarWinds.
5. **Use bad dependency:** dependencia que se introduce aparentemente legítima y luego se compromete, o queda vulnerable/obsoleta. SCA, revisión manual de altas y actualizaciones críticas y control de actualizaciones automáticas; ejemplo event-stream.
6. **Bypass CI/CD:** publicar artefactos que no pasaron por los controles automatizados. Firmas, protección de credenciales y monitorización de almacenes; ejemplo Codecoy.
7. **Compromise package repository:** repositorio o mirror comprometido distribuye paquetes falsos. Verificar firma, usar fuentes confiables y auditar paquetes.
8. **Use bad package:** engaño al instalar paquete malicioso, incluido *typosquatting*. Revisar nombre/origen, alertas de similitud y proteger entornos críticos; ejemplo Browserify/web-browserify.

Fuente: `SDA_-_Tema_07_-_Apuntes.md`, pp. 1–7.

## 2. Gestión del código fuente

Un VCS/SCM conserva historial, ramas, fusiones, resolución de conflictos, etiquetas y restauración, permisos, automatización CI/CD y revisión. Git es distribuido; SVN centralizado; Mercurial distribuido; Unity Version Control híbrido. GitHub, GitLab, Bitbucket y Azure DevOps Repos son plataformas de hosting que añaden colaboración e integración.

Buenas prácticas: commits pequeños, frecuentes y descriptivos; excluir archivos locales/temporales con `.gitignore`; convención **Conventional Commits** (`tipo[ámbito]: descripción`, p. ej., `feat`, `fix`, `docs`, `test`, `refactor`; marcar cambios incompatibles). Revisar mediante PR/MR con descripción, revisores, conversación, correcciones, aprobación y verificaciones antes de fusionar. Mantener solicitudes acotadas y feedback constructivo.

Aplicar mínimo privilegio a lectura/escritura/administración, MFA/SSO/LDAP cuando corresponda y revisar/revocar accesos. Separar secretos del código; usar gestores (AWS Secrets Manager/CloudHSM, GCP Secret Manager, Azure Key Vault, HashiCorp Vault, KeePass, CyberArk Conjur). En contenedores: volúmenes montados, sidecars o Kubernetes Secrets con configuración cuidadosa. Rotar y revocar credenciales; escanear secretos con GitGuardian, TruffleHog, Gitleaks/BetterLeaks. Minimizar tiempo de secretos en memoria.

Las ramas protegidas limitan operaciones que reescriben historial publicado (`commit --amend`, `rebase`, `reset --hard`, `filter-branch`/`filter-repo`). La firma de commits/tags con GPG acredita origen e integridad verificable; comandos citados: `git commit -S`, `git tag -s`, `git log --show-signature`, `git tag -v`, `git merge --verify-signatures`.

Fuente: pp. 7–21.

## 3. CI/CD y sus riesgos

**CI** integra cambios y automatiza build, pruebas y análisis. **Entrega continua** prepara el software para estar listo para producción; el pipeline organiza triggers, stages, steps, artefactos, entornos y aprobaciones. Triggers: push, PR, agenda o manual. Stages comunes: build, test, deploy, release. Un artefacto puede ser ejecutable, paquete, imagen Docker o informe. Entornos pueden ser desarrollo, staging y producción, con promociones condicionadas.

OWASP Top 10 CI/CD (primera versión citada, 2022):

| Riesgo | Qué permite | Mitigación que indican los apuntes |
|---|---|---|
| CICD-SEC-1 Control de flujo insuficiente | Introducir cambios/artefactos sin aprobación | Ramas protegidas, revisión obligatoria, aprobaciones de producción, comprobar consistencia |
| SEC-2 Gestión deficiente de identidad/acceso | Movimiento lateral y despliegue/robo de datos | Mínimo privilegio, IdP central, auditorías, caducidad |
| SEC-3 Abuso de cadena de dependencias | Confusión, typosquatting, secuestro de paquetes | Proxy interno, firmas/hashes, auditorías |
| SEC-4 PPE, pipeline envenenado | Scripts alterados roban secretos o cambian artefactos | Proteger configuración, aislar builds no revisados, limitar secretos, revisar cambios |
| SEC-5 PBAC insuficiente | Nodo de ejecución abusa permisos del pipeline | Segregar nodos, limpiar estado tras ejecución, mínimo privilegio, limitar Internet |
| SEC-6 Higiene de credenciales insuficiente | Secretos expuestos en código/logs/imágenes | Escaneo, credenciales temporales/rotación, acceso limitado, limpiar artefactos |
| SEC-7 Configuración insegura | Versiones viejas, credenciales por defecto, controles débiles | Inventario, parches, red y configuración revisadas, restringir depuración |
| SEC-8 Uso no gobernado de terceros | Plugins/integraciones con permisos excesivos | Aprobación, mínimo privilegio, monitorizar y retirar obsoletos |
| SEC-9 Validación incorrecta de integridad | Artefacto manipulado llega a producción | Firmas, Sigstore, comparar hashes, detectar inconsistencias |
| SEC-10 Logging/visibilidad insuficientes | Actividad maliciosa pasa inadvertida | Inventario, SIEM, alertas y auditorías periódicas |

Fuente: pp. 21–28.

## 4. Paquetización y despliegue

La firma digital da evidencia de autenticidad e integridad: calcular hash (p. ej. SHA-256), firmarlo con clave privada asociada a certificado confiable y adjuntar firma. Herramientas/comandos: GPG (`gpg --sign --detach-sign artefacto`), OpenSSL, Cosign para contenedores, `jarsigner` para JAR, SignTool para ejecutables Windows y `nuget sign`. Verificar antes de uso/despliegue; ejemplo `nuget verify -Signatures ...`. Sigstore aparece como herramienta de verificación para artefactos/código. Proxies intermedios pueden inspeccionar origen, firmas y metadatos, registrar descargas y bloquear artefactos no confiables.

Fuente: pp. 29–32.

## 5. Entornos de desarrollo y pruebas

Separar estrictamente desarrollo, pruebas y producción. Evitar datos personales/sensibles reales; usar **pseudonimización** (reversible con información adicional; aún son datos personales), **anonimización** (irreversible según el texto) o datos sintéticos (nuevos, con estructura/estadística similar). Usar máquinas virtuales/contenedores Docker para aislamiento y reproducibilidad; proteger con firewalls, cifrado y acceso restringido.

Mantener configuración, credenciales y recursos distintos por entorno. Ansible, Puppet y Chef permiten automatizar configuraciones consistentes. Aplicar MFA, RBAC, mínimo privilegio, auditoría de accesos y restringir acceso a producción.

Fuente: pp. 33–36.

## 6. Relación de riesgos

Los ataques progresan entre etapas: credencial de repositorio comprometida puede cambiar fuente; pipeline alterado puede robar secretos o generar un binario distinto; artefactos sin firma o repositorios comprometidos pueden entregar ese binario; una dependencia manipulada puede introducirse tanto en estación como en build. Por eso las revisiones, identidades, inventario, segregación, reproducibilidad, firmas, verificación y monitorización se complementan.

## Observaciones

El material distingue CI y entrega continua pero no desarrolla con detalle la diferencia entre entrega continua y despliegue continuo. En protección de memoria se citan `SecureString` y `GuardedString` junto a alternativas; se conserva como ejemplo del material. La etiqueta de rama `main/master` aparece como alternativa y la política concreta depende del flujo del proyecto. Fuente: `SDA_-_Tema_07_-_Apuntes.md`.
