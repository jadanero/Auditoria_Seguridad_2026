# SDA — Tema 08. Seguridad en la gestión de dependencias de software

Una dependencia es cualquier componente externo necesario para que una aplicación o su proceso de desarrollo funcione. Incluye librerías, frameworks, recursos, APIs, infraestructura, IDEs, plugins, herramientas de construcción y asistentes de IA. Cada dependencia amplía la superficie de riesgo y puede introducir vulnerabilidades, obligaciones de licencia, incompatibilidad o interrupciones aunque el código propio sea correcto.

## 1. Evaluación de proveedores y terceros

Los riesgos se agrupan en ciberseguridad, cumplimiento normativo, reputación, finanzas, operación (incumplimiento del nivel de servicio) y estrategia (desalineación de objetivos). El material relaciona la evolución de OWASP Top 10: 2021 A06 *Vulnerable and Outdated Components* y 2025 A03 *Software Supply Chain Failures*, de alcance más amplio.

### Selección y seguimiento de proveedores

El proceso debe ajustarse a la criticidad del proveedor. Entre las certificaciones y marcos que los apuntes citan están ISO 27001 (seguridad general), ENS (sector público), ISO 22301 (continuidad/disponibilidad), ISO 20000 (servicios TI), PCI DSS (pagos), IEC 62443-2-1 (entornos industriales) y garantías RGPD cuando se tratan datos personales.

El contrato debe fijar normas y medidas, responsabilidades de ambas partes, gestión de cambios, niveles de servicio de seguridad y cómo medirlos, comunicación y resolución de incidentes, tiempos por criticidad, supervisión/auditoría y penalizaciones. La exigencia se calibra en el análisis de riesgos. El seguimiento puede incluir reuniones, evidencias periódicas, auditoría de segunda parte por la organización, auditoría de tercera parte y planes conjuntos de corrección.

Fuente: `SDA_-_Tema_08_-_Apuntes.md`, pp. 1–6.

### Selección de componentes de terceros

Revisar licencia y obligaciones; compatibilidad técnica; reputación e historial de corrección; soporte del proveedor/comunidad; popularidad como señal auxiliar (no decisiva); dependencias transitivas; vulnerabilidades; y frecuencia y horizonte de soporte. Los ejemplos subrayan que AutoMapper cambió a licencia comercial según el material; Log4Shell en Log4j afectó versiones antiguas de Solr por dependencia transitiva; Angular requiere planificar actualizaciones según su ciclo de soporte descrito.

Fuente: pp. 6–9.

## 2. Inventario, catálogos y SBOM

El inventario da visibilidad, facilita evaluar vulnerabilidades y licencias, planificar actualizaciones y cumplir requisitos. Un repositorio de dependencias almacena/distribuye paquetes disponibles; un **SBOM** (Software Bill of Materials) enumera los componentes realmente presentes en una aplicación, con versiones, licencias y dependencias directas e indirectas.

Estándares: **SPDX** (Linux Foundation; componentes, licencias y metadatos para intercambio/auditoría) y **CycloneDX** (OWASP; XML/JSON/YAML, orientado a seguridad). Comando de ejemplo: `mvn org.cyclonedx:cyclonedx-maven-plugin:makeAggregateBom`. Herramientas: OWASP Dependency-Track (consume CycloneDX, inventario y seguimiento de vulnerabilidades vía API, CI/CD) y Syft (genera SBOM, incluidos contenedores, en CycloneDX/SPDX). Repositorios citados: Sonatype Nexus y JFrog Artifactory.

Fuente: pp. 9–14.

## 3. Paquetes y gestores

Un paquete puede incluir bibliotecas, recursos y metadatos/manifiesto (`package.json`, `pom.xml`, `.nuspec`); el gestor descarga, instala, resuelve versiones y dependencias transitivas y se conecta a repositorios.

- **NuGet/.NET:** `.nupkg`; referencias modernas en `.csproj`, versiones antiguas en `packages.config`; Visual Studio y NuGet Gallery; pueden existir repositorios privados/proxy.
- **Maven/Java:** `pom.xml` describe el proyecto, dependencias, plugins y build; repositorios: Maven Central, Google Maven, JBoss y privados. Artefactos: JAR (biblioteca/aplicación), WAR (aplicación web), EAR (módulos empresariales). Maven puede incluir metadatos en `META-INF/maven`.
- **NPM/Node:** `package.json` separa `dependencies`, `devDependencies` y scripts; `package-lock.json` fija el árbol exacto para instalaciones coherentes. `npm install`, `npm update`, `npm uninstall`. SemVer: versión sin prefijo fija exacta; `^1.2.3` admite versiones compatibles dentro de 1.x; `~1.2.3` admite parches 1.2.x.

Fuente: pp. 14–22.

## 4. APIs como dependencias

Una API puede ser de terceros (pagos, mapas) o un servicio interno de microservicios. Su consumo implica confianza, cambios de contrato y disponibilidad. RapidAPI y Postman Public API Network se citan como catálogos para descubrir/probar APIs. **Version pinning** consiste en fijar la versión para evitar que un cambio incompatible rompa al consumidor y actualizar tras pruebas (ejemplo `/v1/payments` frente a `/latest/payments`).

Fuente: pp. 22–24.

## 5. SCA — Software Composition Analysis

SCA identifica componentes y versiones (incluidos transitivos), compara con fuentes de vulnerabilidades como NVD, evalúa licencias, recomienda actualizaciones, genera informes y puede fallar el pipeline ante vulnerabilidades críticas. Herramientas citadas: Snyk, OWASP Dependency-Check, Sonatype Nexus Lifecycle, Black Duck, GitLab Dependency Scanning/Continuous Vulnerability Scanning, Trivy (dependencias, contenedores, repositorios e IaC) y Aikido.

Fuente: pp. 24–26.

## 6. Otras dependencias del desarrollo

### IDEs y extensiones

Pueden leer todo el código, acceder a credenciales y ejecutar código local. Riesgos: plugins maliciosos/comprometidos o abandonados. Restringir a fuentes verificadas, evaluar reputación/actualizaciones, aplicar listas permitidas corporativas y mantenerlos actualizados.

### Herramientas de construcción

Maven/Gradle y otras herramientas compilan, resuelven dependencias, prueban y empaquetan; también ejecutan lógica de terceros en la estación local. Fijar versiones, evitar scripts dinámicos no verificados, verificar hashes/firmas, usar repositorios controlados y auditar configuraciones.

### Utilidades y plugins

Analizadores, formateadores, generadores y herramientas de testing pueden acceder a código/configuración. Inventariar, evaluar mantenimiento/comunidad, incluirlas en revisión de dependencias y aislar su ejecución cuando sea posible.

### IA generativa

Riesgos: código inseguro o repetición de malas prácticas, fuga de código/secretos por prompts, falta de trazabilidad, incertidumbre de licencias/propiedad intelectual y pérdida de criterio por aceptación automática. Mitigaciones: política de uso y clasificación por criticidad, no enviar secretos ni datos sensibles, formación, revisión humana con responsables definidos, controles SAST/DAST/SCA y documentación del uso en componentes críticos. La IA es apoyo, no fuente de verdad: “trust but verify”.

Fuente: pp. 26–31.

## 7. Relaciones y distinciones

- Evaluar al proveedor y evaluar su componente son tareas relacionadas, pero la primera incluye contrato, continuidad, cumplimiento y seguimiento; la segunda añade código, licencia, compatibilidad, versión y transitivas.
- El repositorio es catálogo/almacén de paquetes; el SBOM describe qué quedó dentro del producto; SCA analiza esos componentes y señala riesgos.
- El gestor resuelve versiones declaradas; el archivo lock conserva resolución exacta; el version pinning de API fija el contrato externo.
- El riesgo de dependencias enlaza con Tema 07: paquetes pueden entrar por estaciones de desarrollo, pipeline, repositorio o artefacto publicado. La firma/integridad del Tema 07 complementa SCA, pero no sustituye el análisis de vulnerabilidades o licencias.

## Observaciones

Los ciclos de soporte, estado de licencias y nombres/propietarios de herramientas son datos potencialmente cambiantes; aquí se reproducen como ejemplos de los apuntes, sin actualización externa. Las páginas 12–13 incluyen un SBOM de ejemplo con hashes de varios algoritmos, sin que eso implique que sean mecanismos recomendados para contraseñas. Fuente principal: `SDA_-_Tema_08_-_Apuntes.md`.
