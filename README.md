# Sergio Padilla — Portfolio SOC / Blue Team

Estudiante de ciberseguridad en formación autodidacta desde octubre de 2026, enfocado en Blue Team y en conseguir mi primer puesto como **SOC Analyst Junior (L1) en remoto**.

Actualmente estoy completando el path **Blue Team Level 1 de TryHackMe**. Este portfolio recoge los labs completados, qué he aprendido en cada bloque y cómo lo aplicaría en el triaje de alertas de un SOC.

## Habilidades en desarrollo

- Triaje y reporting de alertas SOC L1
- Análisis de phishing: cabeceras, enlaces externos y clasificación de alertas
- Fundamentos de SIEM, EDR y SOAR
- Investigación básica de logs con Splunk y Elastic Stack (ELK)
- Marcos de análisis: MITRE ATT&CK, Cyber Kill Chain, Unified Kill Chain y Pyramid of Pain
- Vectores de ataque sobre personas y sistemas
- Métricas, SLA y objetivos de un SOC

## Caso práctico destacado: escenario de phishing

Escenario SOC de TryHackMe con 5 alertas: 4 de correo entrante con enlace externo sospechoso y 1 de firewall por acceso a URL en lista negra.

- **Resultado:** escenario superado, 95 puntos
- **Verdaderos positivos identificados:** 100%
- **Falsos positivos identificados:** 100%
- **Tiempo medio de resolución:** 2 minutos
- **Aprendizaje:** en un SOC L1 no basta con detectar lo malicioso; también hay que cerrar lo benigno sin escalar ruido y documentar cada decisión con evidencias: usuario afectado, sistema, indicadores y justificación del veredicto.

## Labs completados en TryHackMe

### Fundamentos del rol SOC
- **Junior Security Analyst Intro** — un día en la vida de un analista de seguridad y sus tareas diarias.
- **SOC Role in Blue Team** — roles de seguridad y progresión profesional desde analista L1.
- **Humans as Attack Vectors** — por qué las personas son objetivo de ataques y cómo el SOC ayuda a defenderlas.
- **Systems as Attack Vectors** — explotación de sistemas vulnerables o mal configurados y medidas de protección.

### Triaje de alertas L1
- **SOC L1 Alert Triage** — enfoque sistemático para clasificar alertas SOC de forma eficiente.
- **SOC L1 Alert Reporting** — cómo reportar, escalar y comunicar alertas de alto riesgo.
- **SOC Workbooks and Lookups** — recursos corporativos para estructurar y simplificar el triaje L1.
- **SOC Metrics and Objectives** — métricas clave, SLA y objetivos que guían el rendimiento de un SOC.

### Herramientas defensivas
- **Introduction to EDR** — fundamentos y funcionamiento de la detección y respuesta en endpoints.
- **Introduction to SIEM** — fundamentos y funcionalidad de un SIEM.
- **Splunk: The Basics** — uso de Splunk por analistas SOC para investigar logs.
- **Elastic Stack: The Basics** — uso de Elastic Stack (ELK) para investigar logs.
- **Introduction to SOAR** — conceptos y metodología de orquestación, automatización y respuesta de seguridad.

### Marcos de análisis de amenazas
- **Pyramid of Pain** — clasificación de indicadores según lo costoso que es para un adversario cambiarlos.
- **Cyber Kill Chain** — identificación y prevención de intrusiones en red.
- **Unified Kill Chain** — fases de un ataque y mitigación del riesgo sobre activos IT.
- **MITRE** — recursos de MITRE para la comunidad de ciberseguridad.
- **Summit** — ejercicio práctico persiguiendo a un adversario simulado por la Pyramid of Pain.
- 
### Phishing y evasión
- **Eviction** — cómo un atacante intenta quedarse en la red sin ser detectado, borrando huellas y mezclándose con la actividad legítima.
- **Phishing Analysis Fundamentals** — análisis de un correo de suplantación: remitente real frente a nombre visible, cabeceras, IP de origen y enlaces.
- **Phishing Emails in Action** — indicadores en correos reales: destino real de los hipervínculos frente al texto visible, píxeles de seguimiento y defang de dominios maliciosos.
- **Phishing Analysis Tools** — herramientas para investigar correos sospechosos de forma segura.

## En curso / próximos pasos

- Completar el path Blue Team Level 1
- Añadir más casos prácticos documentados: alerta, evidencias revisadas, veredicto y siguiente paso
- Practicar triaje con escenarios SOC y mejorar la calidad de los informes
- Phishing Emails in Action y Phishing Analysis Tools
- Completar el path Blue Team Level 1
- Añadir más casos prácticos documentados: alerta, evidencias revisadas, veredicto y siguiente paso
- Practicar triaje con escenarios SOC y mejorar la calidad de los informes

## Plantilla de caso práctico

### [Nombre del caso]
- **Alerta / escenario:**
- **Evidencias revisadas:**
- **Análisis:**
- **Veredicto:** verdadero positivo / falso positivo / benigno
- **Acción tomada o recomendada:**
- **Qué aprendí:**
