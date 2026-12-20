# SDA — Tema 06. Pruebas de seguridad

Las pruebas de seguridad detectan y permiten corregir fallos antes de su explotación. El tema combina técnicas sobre código, aplicación en ejecución, dependencias, secretos, personas y procesos de auditoría.

## 1. AST: SAST, DAST e IAST

### SAST — Static Application Security Testing

Analiza el código sin ejecutar la aplicación; es **caja blanca**, porque necesita acceso al código y estructura interna. Puede ejecutarse continuamente en IDE o pipeline por commit/PR, por lo que descubre fallos temprano y también malas prácticas de calidad. Limitaciones: falsos positivos, no ve problemas exclusivos de ejecución/configuración y puede tener menor precisión en sistemas complejos.

Herramientas citadas: SonarQube (calidad y seguridad), FindSecBugs (Java/Kotlin, extensión de SpotBugs), Kiuwan (SAST y cumplimiento), Veracode SAST (nube; requiere conexión), Snyk Code, Checkmarx SAST (análisis de flujo de datos) y Fortify/OpenText (enfoque empresarial).

SonarQube separa reglas de fiabilidad (*bugs*), seguridad (vulnerabilidades y *hotspots* que requieren revisión manual) y mantenibilidad (*code smells*). Presenta severidad y calificaciones A–E; deuda técnica basada en SQALE, duplicación, tamaño, cobertura, complejidad ciclomática y cognitiva. El *quality gate* (umbral de calidad) permite aprobar o fallar análisis y bloquear etapas del pipeline. Puede imponer criterios más estrictos al código nuevo que al heredado. Para definir código nuevo: versión anterior, número de días, análisis específico o rama de referencia.

Fuente: `SDA_-_Tema_06_-_Apuntes.md`, pp. 1–9.

### DAST — Dynamic Application Security Testing

Prueba la aplicación desplegada desde el exterior, sin código fuente; es **caja negra**. Simula interacciones y busca fallos observables en ejecución: inyección, exposición de datos, problemas de autenticación o configuración. Útil cuando el código no está disponible y para detectar comportamiento real. Requiere aplicación funcional, puede ser lento y su cobertura depende de que se exploren escenarios representativos; no analiza lógica interna ni algunas malas prácticas o errores criptográficos que no se manifiestan externamente.

Herramientas: OWASP ZAP (escaneo activo/pasivo, proxy e informes), Burp Suite (proxy; Community y Pro), HCL AppScan, Checkmarx CxDAST y WebInspect.

Fuente: pp. 10–12.

### IAST — Interactive Application Security Testing

Combina análisis interno y pruebas interactivas durante la ejecución. Agentes/sensores instrumentados en el servidor observan el comportamiento y pueden enlazar un hallazgo con el código y rutas de ejecución. Reduce falsos positivos por disponer de contexto, ofrece cobertura complementaria y puede integrarse con QA/CI. Depende de instrumentación y entorno, puede ralentizar la aplicación, requiere experiencia y tiene soporte de tecnologías más limitado; suele aplicarse en etapas posteriores del pipeline.

Herramientas: Contrast Security, Synopsys Seeker y HCL AppScan IAST.

Fuente: pp. 12–14.

| Criterio | SAST | DAST | IAST |
|---|---|---|---|
| Momento | Código, etapas tempranas | Aplicación desplegada | Aplicación en ejecución durante pruebas |
| Acceso al código | Sí | No | Agente y contexto interno |
| Enfoque | Caja blanca/estático | Caja negra/dinámico | Híbrido e instrumentado |
| Ventaja principal | Retroalimentación temprana | Observa comportamiento y configuración reales | Hallazgo vinculado al código con contexto |
| Límite principal | Falsos positivos; no ve ejecución | Requiere despliegue y cobertura de escenarios | Instrumentación, rendimiento y soporte |

## 2. Otros tipos de pruebas

### SCA — Software Composition Analysis

Analiza dependencias externas y sus versiones para detectar vulnerabilidades conocidas, licencias incompatibles y componentes desactualizados. Su valor depende de conocer el inventario real, incluidas dependencias transitivas. El Tema 08 amplía herramientas y gestión.

Fuente: pp. 14–15.

### Escaneo de secretos

Busca credenciales de BD, API keys, tokens, claves privadas, credenciales cloud y cadenas de conexión en ficheros, repositorios y su historial. Técnicas: patrones/regex, entropía, reglas de proveedores y, en ocasiones autorizadas, validación de credenciales. Se integra en hooks pre-commit, PR/MR, CI/CD y análisis periódico del historial. Si el secreto es real: revocar/rotar primero, retirar del código, determinar exposición, limpiar historial si corresponde e impedir reincidencia. Herramientas: Gitleaks, TruffleHog y GitHub Secret Scanning.

Fuente: pp. 15–17.

### Pentesting

Simulación controlada y ética de un ataque real para encontrar vulnerabilidades explotables y evaluar defensas. Herramientas citadas: Kali Linux, Metasploit, Nmap, Burp Suite y OWASP ZAP.

Fuente: pp. 17–18.

### Pruebas de rendimiento

También informan sobre disponibilidad y exposición a sobrecarga. **Carga** mide respuesta con carga prevista; **capacidad** encuentra el límite estable; **estrés** somete a condiciones extremas/fallo; **escalabilidad** mide aumento progresivo de carga; **eficiencia** observa consumo de CPU, memoria y ancho de banda.

Fuente: pp. 18–19.

### Pruebas de seguridad de usuarios

Evalúan comportamiento y conocimiento: simulaciones de phishing, ingeniería social, gestión de contraseñas, conocimiento de políticas, respuesta a incidentes, intentos de acceso no autorizado y uso seguro de dispositivos/BYOD. Los resultados permiten orientar formación, políticas y controles técnicos.

Fuente: pp. 19–21.

## 3. Auditorías de seguridad

Una auditoría evalúa de forma amplia sistemas, aplicaciones, infraestructura, políticas, controles de acceso, protección de datos y riesgos. Tipos descritos:

- **Cumplimiento y políticas:** verifica controles y documentación frente a requisitos como PCI-DSS, RGPD o HIPAA, citados en los apuntes.
- **Revisión de código:** inspección manual o automatizada para hallar inyección, exposición de datos, fallos de autenticación, errores de validación/excepciones y desviaciones de estándares internos.
- **Auditoría de aplicaciones:** revisa arquitectura, diseño y código; contrasta OWASP Top 10, ciclo de desarrollo, errores, autenticación y autorización. Puede combinar SAST, DAST, IAST y pruebas manuales.
- **Infraestructura y redes:** revisa redes, servidores, segmentación, firewalls, VPN, IPS y configuraciones de conexión.

Fuente: pp. 21–23.

## 4. Relación entre técnicas

SAST examina antes y dentro del código; DAST comprueba el comportamiento externo de un sistema activo; IAST enlaza interacciones de prueba con el contexto interno. Ninguna técnica cubre por sí sola todas las capas. SCA y escaneo de secretos buscan riesgos que pueden pasar inadvertidos en el análisis del código propio. Pentesting explora rutas explotables; pruebas de carga/estrés examinan disponibilidad; auditorías agregan evaluación de controles, proceso y cumplimiento.

## 5. Términos para memorizar

AST, SAST, DAST, IAST, caja blanca/negra, *hotspot*, *code smell*, SQALE, *quality gate*, SCA, SBOM, secreto, *pentesting*, carga/capacidad/estrés/escalabilidad/eficiencia, PR/MR, BYOD, PCI-DSS, RGPD, HIPAA.

## Observaciones

El texto atribuye algunas capacidades generales a herramientas comerciales y menciona ediciones/condiciones de producto; se resumen como aparecen en el material, sin verificación externa. La cobertura de páginas 1–23 está disponible. Fuente principal: `SDA_-_Tema_06_-_Apuntes.md`.
