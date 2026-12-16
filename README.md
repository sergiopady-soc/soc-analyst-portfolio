# Sergio Padilla — Portfolio SOC / Blue Team

Estudiante de ciberseguridad en formación autodidacta desde octubre de 2026, enfocado en Blue Team y en conseguir mi primer puesto como **SOC Analyst Junior (L1) en remoto**.

Actualmente estoy completando el path **Blue Team Level 1 de TryHackMe**. Este portfolio recoge los labs completados, qué he aprendido en cada bloque y cómo lo aplicaría en el triaje de alertas de un SOC.

### Insignias de TryHackMe
- **Phish Hunter** — serie de Phishing Analysis completada
- **100% true positive rate** — escenario de phishing con 100% de verdaderos positivos
- **First alert closed** — primera alerta cerrada
- **First scenario completed** — primer escenario completado
- **Skilled Navigator** — room Eviction
- **SOC Apprentice** — inicio en el path SOC
- **First Step into SOC**
- **Defensive Toolsmith**
- **7 Day Streak** y **3 Day Streak**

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
- **Eviction** — respuesta a incidentes y contención, con racha de 10 días en TryHackMe.
- **Phishing Analysis Tools** — herramientas para investigar correos sospechosos de forma segura, incluyendo ANY.RUN.
- **Phishing Prevention** — análisis SMTP en Wireshark con `traffic.pcap`: códigos de respuesta SMTP, bloqueos por spam y localización de adjuntos.
- **The Greenholt Phish** — análisis completo de un correo de phishing con suplantación de dominio, SPF fail y DMARC en cuarentena. Ver caso práctico abajo.
- **Snapped Phish-ing Line** — investigación completa de un caso de phishing contra SwiftSpend Financial. Varios empleados recibieron un correo sospechoso y algunos enviaron su contraseña y ya no podían entrar.


## En curso / próximos pasos

- Completar el path Blue Team Level 1
- Añadir más casos prácticos documentados: alerta, evidencias revisadas, veredicto y siguiente paso
- Practicar triaje con escenarios SOC y mejorar la calidad de los informes
- Phishing Emails in Action y Phishing Analysis Tools
- Completar el path Blue Team Level 1
- Añadir más casos prácticos documentados: alerta, evidencias revisadas, veredicto y siguiente paso
- Practicar triaje con escenarios SOC y mejorar la calidad de los informes

## Casos prácticos

## Caso Practico: Phishing Unfolding — Simulador SOC

Escenario: Turno como SOC Analyst L1 en TryHatMe, una tienda de sombreros online. La víctima es Michael Ascot, director general, en el equipo win-3450.

Resultado: 24 alertas cerradas, 100% true positive rate y 100% false positive rate. Tiempo medio de resolución: 1 minuto.

Evidencias:

- Alerta 1005: correo de phishing de john@hatmakereurope[.]xyz a michael[.]ascot[@]tryhatme.com, asunto "FINAL NOTICE: Overdue Payment - Account Suspension Imminent", con el adjunto ImportantInvoice-Febrary[.]zip.
- Alerta 1020: PowerShell ejecuta PowerView.ps1 en win-3450.
- Alerta 1022: PowerShell (PID 3728) lanza net.exe y conecta la carpeta de finanzas \FILESRV-01\SSF-FinancialRecords como unidad Z:.
- Alerta 1023: Robocopy copia los archivos de finanzas a C:\Users\michael.ascot\downloads\exfiltration.
- Alerta 1024: net.exe desconecta la unidad Z: con net use Z: /delete, para borrar las huellas.
- Alertas 1025 a 1034: nslookup.exe, lanzado por PowerShell, envía trozos de datos codificados en consultas DNS al dominio haz4rdw4re.io.
- Archivos robados: ClientPortfolioSummary[.]xlsx e InvestorPresentation2023[.]pptx.

Análisis:
El correo de phishing era solo el inicio. Al abrir el adjunto, PowerShell tomó el control del equipo del director. Desde ahí, el atacante accedió a la carpeta de finanzas, copió los documentos a una carpeta local y los sacó fuera por DNS, en trocitos escondidos en las consultas. Para decidir en cada alerta usé tres preguntas: quién lanza el proceso, dónde está y qué dice el comando. Así distinguí los procesos normales de Windows, como TrustedInstaller.exe o taskhostw.exe, de los del ataque, que siempre venían de PowerShell en Descargas.

Veredicto: True Positive. Incidente confirmado de robo de datos.

Acción: Escalado a L2. Aislar win-3450, bloquear haz4rdw4re.io, revocar el acceso de michael.ascot a la carpeta de finanzas y cambiar sus credenciales.

Flag: THM{1497321f4f6f059a52dfb124fb16566e}

Qué aprendí:

- A clasificar alertas de proceso con las tres preguntas, sin memorizar cada proceso de Windows.
- A seguir una cadena de ataque completa, del correo al robo de datos.
- A escribir informes de incidente como un L1, con afectados, motivo, escalado y acciones recomendadas.

## Caso práctico: The Greenholt Phish

- **Alerta / escenario:** un supuesto cliente, Mr. James Jackson, envía una transferencia con referencia 09674321 y un adjunto `SWT_#09674321____PDF__.CAB`.
- **Evidencias revisadas:** cabeceras `Received:`, `From: info@mutawamarine.com`, `Reply-To: info.mutawamarine@mail.com`, IP de origen `192.119.71.157`, registro SPF y registro DMARC.
- **Análisis:** la IP de origen no estaba en `X-Originating-IP`, estaba tapada. Leyendo los `Received:` de abajo hacia arriba, e ignorando la IP privada `10.197.41.148`, la IP pública real era `192.119.71.157`, de HostPapa. El SPF de `mutawamarine.com` es `v=spf1 include:spf.protection.outlook.com -all`, solo autoriza a Outlook, por eso dio `fail`. Su DMARC es `v=DMARC1; p=quarantine; fo=1`.
- **Veredicto:** verdadero positivo — phishing por suplantación de dominio.
- **Acción tomada o recomendada:** bloquear la IP y el adjunto, documentar el SPF fail como indicador y escalar como suplantación.
- **Qué aprendí:** a buscar la IP de origen en los `Received:`, a comprobar SPF y DMARC en el DNS y a no fiarme del `From:` ni del `Reply-To:`.


### Caso práctico: Snapped Phish-ing Line (SwiftSpend Financial)
- **Alerta / escenario:** varios empleados de SwiftSpend Financial recibieron un correo de "Direct Credit Advice". Algunos enviaron su contraseña en una página falsa de Office 365 y ya no podían entrar en su cuenta.
- **Evidencias revisadas:**
  - Remitente del atacante: `Accounts.Payable@groupmarketingonline.icu`
  - Redirección de phishing de Zoe Duncan: `hxxp[://]kennaroads[.]buzz/data/Update365/office365/40e7baa2f826a57fcf04e5202526f8bd/?email=zoe[.]duncan@swiftspend[.]finance&error`
  - Kit de phishing: `Update365[.]zip`, SHA256 `ba3c15267393419eb08c7b2652b8b6b39b406ef300ae8a18fee4d16b19ac9686`, primera vez visto en VirusTotal el 2020-04-08 21:55:50 UTC
  - Correo que envió su contraseña dos veces: `michael.ascot@swiftspend.finance`
  - Correo del atacante para recoger las contraseñas robadas: `m3npat@yandex.com`
  - Otra dirección del atacante en el kit: `jamestanner2299@gmail.com`
- **Análisis:** abrí los correos en Thunderbird dentro de la máquina de TryHackMe, seguí la redirección en el adjunto HTML, descargué el kit de phishing, saqué su hash SHA256 y lo comprobé en VirusTotal, y revisé los logs y la configuración del kit para ver a quién le robaron la contraseña y a dónde la enviaba el atacante. La flag estaba escondida en `flag.txt`, en Base64 y al revés: al descodificarla en CyberChef con From Base64 y Reverse se obtiene `THM{pL4y_w1Th_tH3_URL}`.
- **Veredicto:** verdadero positivo
- **Acción tomada o recomendada:** bloquear el dominio `kennaroads[.]buzz` y el remitente `Accounts.Payable@groupmarketingonline.icu`, resetear las contraseñas de los empleados afectados, sobre todo la de Michael Ascot, y avisar a todos los empleados de la campaña de phishing.
- **Qué aprendí:** a seguir un kit de phishing completo desde el correo hasta la recogida de credenciales, a usar el hash SHA256 en VirusTotal para ver cuándo se vio un archivo por primera vez, y a reconocer un texto en Base64 por su forma y por el `=` del final.
