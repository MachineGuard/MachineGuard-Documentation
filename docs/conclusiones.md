# Conclusiones

## Conclusiones y recomendaciones

### Conclusiones

El avance del proyecto hasta el AV1 confirma que la problemática que originó MachineGuard tiene un primer respaldo en evidencia de campo, no solo en supuestos de equipo; la validación sigue abierta, con dos entrevistas por segmento. En las entrevistas al segmento Jefe de Almacén, el 100% de los dos entrevistados del segmento reportó pérdida efectiva de mercadería por detección tardía de desviaciones ambientales, y el 50% opera con termohigrómetros averiados o sin calibrar. Esto sostiene la decisión de diseño central del producto: el valor no está en medir temperatura y humedad, sino en detectar y notificar una desviación sin necesidad de presencia humana, que es exactamente el problema que ninguna ronda manual resuelve.

El Capítulo III tradujo esa validación en compromisos medibles. Los cuatro Business Goals —atención de alertas en menos de cinco minutos (BG01), reducción del 70% en el tiempo de preparación de trazabilidad (BG02), reducción del 20% en mermas por desviaciones (BG03) y cinco solicitudes de piloto en ocho semanas (BG04)— establecieron los criterios cuantitativos para evaluar el producto. Al cierre de AV1, aún no se habían medido los cuatro objetivos.

El Capítulo IV mostró que el diseño estratégico no puede darse por cerrado solo porque el Big Picture EventStorming del Capítulo II ya identificó los flujos del dominio. El Bounded Context IAM no apareció en el diseño inicial, y solo se hizo visible al preguntar explícitamente quién era dueño de la decisión de negocio de acceso multi-tenant, una pregunta distinta a "qué eventos ocurren en el dominio". Esa misma lógica —revisar decisiones de negocio sin dueño, no solo eventos sin agrupar— es la que debe aplicarse antes de dar por cerrado el diseño táctico de cada contexto en las siguientes entregas.

Mantener el mismo Ubiquitous Language desde el glosario del Capítulo II hasta los diagramas de clases del Capítulo IV fue determinante para que el informe se lea como un solo sistema documentado por siete personas, y no como siete documentos independientes. Los BC Canvases funcionaron como fuente de verdad: escribirlos antes del tablero de EventStorming en Miro evitó que el tablero visual y el texto del informe divergieran en el nombre de un evento o un comando.

#### Avance AV2

Al cierre del Sprint 3, el recorrido central del producto funciona de extremo a extremo con datos sintéticos: una lectura fuera de rango genera un incidente con su alerta, el operador la reconoce desde la Web o desde la aplicación móvil, registra una acción correctiva y solo puede resolverla cuando la lectura vuelve al rango. Esto respalda la parte del Problem Statement referida a detectar y atender una desviación sin rondas manuales. La Hipótesis 3 (respuesta en menos de cinco minutos) todavía no puede evaluarse: la notificación al celular por SMS o WhatsApp y el escalamiento quedaron fuera de AV2, y sin ellos el tiempo de atención depende de que alguien tenga abierta la aplicación.

Las cuatro entrevistas de validación, dos por segmento, aportaron evidencia inicial sobre los supuestos de usuario. Los dos Jefes de Almacén identificaron de inmediato la zona fuera de rango y ambos pidieron que la alerta llegue al celular o a otras personas, lo que coincide con su preferencia por notificaciones automáticas frente a la revisión manual. Uno prefiere revisar desde la computadora y otro desde el celular, lo que justifica mantener la Web y la aplicación móvil sobre la misma API. Los dos Encargados de Control de Calidad consideraron que el historial y las acciones correctivas servirían como evidencia ante una auditoría y estimaron un ahorro de un día al mes y de varias horas a la semana, respectivamente, en la preparación de registros. Ese ahorro apoya la dirección de BG02, aunque la reducción del 70% aún no se ha medido.

Las entrevistas también corrigieron supuestos del equipo. La evidencia de auditoría no basta con registrar la acción: los entrevistados pidieron ver quién la registró y a qué hora, el nombre de quien aprueba una liberación y reportes por lote. El término "excursión", tomado del modelo de dominio, confundió a un usuario que en su trabajo dice "desviación", lo que muestra que el Ubiquitous Language debe contrastarse con el vocabulario del usuario y no solo con el del equipo. Ningún entrevistado mencionó la integración con un ERP, por lo que el supuesto de que la API pública es el diferenciador clave (Hipótesis 4) sigue sin evidencia.

En cuanto al hardware, el núcleo de un nodo (ESP32 DevKit V1 y DHT22) costó S/ 42,50, dentro del rango de S/ 35 a 50 por punto que asumía el modelo de negocio; el resto de la compra corresponde a componentes de montaje del prototipo. El firmware está probado en simulación y Edge conserva y reenvía las lecturas sin duplicarlas cuando se pierde la confirmación de Core, lo que sostiene la Hipótesis 2 en software. La calibración y la confiabilidad con el sensor físico siguen pendientes de la prueba con el hardware, que llegó el 11 de noviembre de 2026.

En el proceso de trabajo, los Sprints 2 y 3 mostraron el mismo patrón: las entregas paralelas solo encajaron después de acordar los contratos. En el Sprint 2, las entregas de alertas e incidentes tenían modelos duplicados y no arrancaban juntas; en el Sprint 3, la capa de datos de Mobile publicó primero sus interfaces y las pantallas se integraron sobre ellas, aunque algunas llegaron con datos simulados que hubo que reemplazar.

#### Resultados y alcance de la validación para TB2

Se verificó el funcionamiento de la aplicación Web publicada en GitHub Pages con la API de Core en Render. La distribución del APK en GitHub Releases permite instalar la aplicación móvil. La versión de Mobile publicada para TB2 conserva 114 pruebas automatizadas en la suite unitaria. En AV2 se mostró el recorrido funcional en un emulador Android conectado a Core con datos sintéticos. En producción se comprobó la recepción de una solicitud de prueba enviada desde la Landing. Para evaluar el valor de la integración con ERP (Hipótesis 4) y la adquisición de pilotos (BG04), se requieren observaciones de usuarios y un registro de solicitudes recibidas. [Evidencia de despliegue](chapter6-product-implementation-validation-deployment.md#6238-software-deployment-evidence-for-sprint-review)

Los resultados del Sensor Node corresponden a pruebas de simulación en Wokwi. Se comprobó el arranque, la sincronización NTP y la persistencia tras reiniciar. El montaje físico se encuentra en curso. Quedan pendientes la validación con lecturas reales (TS10) y el registro del nodo en Edge (TS11). Actualización al 26/11/2026: el nodo físico ya mide con el DHT22, está registrado en Edge y le envía sus lecturas por Wi-Fi; falta que lleguen a Core. En TS12 queda pendiente automatizar el recorrido de interfaz desde el inicio de sesión hasta la lista de alertas.

Se entrevistó a dos participantes por segmento. Para alcanzar el mínimo de tres, se requiere una entrevista adicional con un Jefe de Almacén y otra con un Encargado de Control de Calidad. Los [Anexos](bibliografia-anexos.md#anexos) consignan los consentimientos y videos pendientes de incorporación.

#### Conclusiones del Trabajo Final (TB2)

**Frente al Problem Statement.** Al cierre del Sprint 4, MachineGuard cubre el recorrido completo que planteamos: una lectura fuera de rango genera una alerta, el operador la reconoce desde la Web Application o la Mobile Application, registra la acción correctiva y solo puede resolver el incidente cuando la zona vuelve al rango seguro. Esto responde al problema de las rondas manuales y de la reacción tardía. El criterio de éxito del Problem Statement (atender alertas en menos de 5 minutos y renovar la suscripción) todavía no se puede afirmar: los Business Goals BG01 a BG04 no se midieron con usuarios reales, y el ahorro que estimaron los entrevistados y el de la calculadora de la Landing Page siguen siendo supuestos, no resultados medidos.

**Frente a las Hypotheses.** H1 (Nodos IoT) quedó validada en banco: el nodo ESP32 + DHT22 mide cada 10 segundos y sus lecturas llegan a Core, con un costo del núcleo de S/ 42,50, dentro del rango de S/ 35 a 50 del modelo de negocio. H2 (Edge) quedó validada: calibra, guarda en buffer y reenvía sin duplicar lecturas. H3 (Alertas) es parcial: las alertas se consultan en Web y Mobile, pero la notificación al celular y el escalamiento (US06) no se implementaron porque el equipo no definió destinatarios, canal, tiempo de escalamiento ni costo del proveedor. H4 (API para ERP) sigue pendiente: la API con JWT está disponible, pero no se probó con un ERP real y ningún entrevistado mencionó esa necesidad.

**Frente a la validación.** Las cuatro entrevistas (dos por segmento) permitieron corregir el diseño: se agregó la línea de tiempo con autor, fecha y hora, y el motivo visible cuando un incidente no se puede resolver. También mostraron que el Ubiquitous Language debe contrastarse con el vocabulario del usuario (por ejemplo, «excursión» frente a «desviación»). No se alcanzó el mínimo de tres entrevistas por segmento, y esto queda declarado en la sección 6.3.2.

**Frente al proceso.** Landing Page, Web Application y Core API quedaron desplegados públicamente, y el APK v0.3.0 está publicado en GitHub Releases, con lo que se atendieron las observaciones de AV2. La calidad se sostuvo con GitFlow, ramas protegidas, tags SemVer y CI en cada Pull Request (116 pruebas en Web, 114 en Mobile, BDD en Core y Edge y pruebas nativas del firmware). La lección del equipo se repite desde el Sprint 2: las entregas en paralelo solo encajan cuando los contratos se acuerdan primero, y declarar por escrito lo que no se probó da más credibilidad que presentarlo como completo.

#### Recomendaciones para el roadmap

- **Notificación y escalamiento (US06):** definir destinatarios por zona, canal (SMS o WhatsApp), tiempo máximo antes de escalar y costo, y recién entonces medir BG01.
- **Sensor Node:** completar TLS, NTP y memoria NVS en el hardware, y contrastar la calibración del DHT22 con un termómetro de referencia.
- **Validación:** realizar una tercera entrevista por segmento, incluir tareas sobre la Mobile Application y preguntar explícitamente por la integración con ERP antes de invertir más en la API pública.
- **Piloto real:** registrar solicitudes de piloto de usuarios reales y medir BG01 a BG04, excluyendo las solicitudes sintéticas de verificación.

### Recomendaciones para el Trabajo Final

- **Acordar con el equipo el alcance de la notificación externa y del escalamiento (US06)** antes de implementarlos. Medir el tiempo entre la alerta y su reconocimiento cuando exista el flujo acordado para evaluar la Hipótesis 3 y BG01.
- **Registrar las solicitudes de piloto recibidas de usuarios reales** para medir BG04. Las solicitudes sintéticas de verificación se excluyen del conteo.
- **Completar la validación del Sensor Node físico:** entregar sus lecturas hasta Core, probar TLS, NTP y la persistencia en NVS sobre el hardware, y contrastar la calibración con un termómetro de referencia.
- **Atender los hallazgos de la evaluación heurística.** El detalle Web ya muestra el identificador de quien registró la acción correctiva, la fecha y la hora, el tiempo transcurrido y el motivo por el que el incidente aún no se puede resolver. Queda por evaluar si se muestra el nombre del responsable, si se priorizan las zonas críticas y si se incorporan reportes por lote. También se propuso usar «desviación» como etiqueta visible, incluir un ejemplo del código del sensor y ofrecer acciones correctivas frecuentes.
- **Completar la validación** con un tercer usuario por segmento y con tareas sobre la aplicación móvil.
- **Grabar los videos About-the-Product y About-the-Team** y publicar el primero en la Landing Page.
- **Documentar el proceso del sprint final** con el acta de planificación, la retrospectiva, las horas registradas durante el trabajo, evidencia del tablero de Jira y los aportes verificables de cada integrante.
- **Preguntar explícitamente por la integración con ERP** en las siguientes entrevistas antes de invertir más en la API pública.

### Recomendaciones del AV1

Las recomendaciones siguientes corresponden a la versión AV1 y se mantienen como referencia histórica; la primera ya se refleja en el Capítulo II.

- **Cerrar el segmento 2 de entrevistas** (Encargados de Control de Calidad) en el Capítulo II. En AV1 solo se habían registrado y analizado las entrevistas del segmento Jefe de Almacén.
- **Completar los perfiles de integrantes pendientes** en el Capítulo I con la información de conocimientos y habilidades de cada miembro.
- **Iniciar el Capítulo V (Solution UI/UX Design)** partiendo de los BC Canvases y Read Models ya definidos en el Capítulo IV, ya que estos ya identifican qué necesita ver cada actor antes de ejecutar un comando, insumo directo para las pantallas.
- **Validar BG04 (adquisición de pilotos) tempranamente**, dado que depende del Landing Page y no del desarrollo del producto de monitoreo, por lo que puede publicarse y empezar a medirse en paralelo al resto del trabajo técnico.
- **Auditar la sección 4.2 (diseño táctico)** contra los Bounded Context Canvases de la sección 4.1 antes del TB1, verificando que los comandos y eventos usados en las cuatro capas de cada contexto coincidan exactamente con los definidos en el canvas correspondiente.

## Video About-the-Team

El video About-the-Team presenta al equipo MachineGuard y reúne el testimonio ante cámara de cada integrante, quien describe las actividades que realizó en el proyecto, el logro del Student Outcome y las competencias que desarrolló, tanto en el trabajo técnico (Core, Edge, Web, Mobile y Sensor Node) como en la colaboración con GitFlow, Jira y CI en GitHub. El video abre con una carátula y continúa con los siete testimonios en el orden indicado en la pauta de secuencias.

| | |
|---|---|
| **Duración** | 08:55 |
| **Microsoft Stream/Clipchamp** | [Ver video](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20221c769_upc_edu_pe/IQAIa6uzU4qjTY38M9ahEznJAfdc_ERuKYI_FTgQ0Rrlm04?e=o66adz&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) |
| **YouTube (incrustado en la Landing Page)** | [Ver video](https://youtu.be/EZKFaaHq1M0) |

[![Captura del video About-the-Team](../assets/img/chapter-6/about-the-team.png)](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20221c769_upc_edu_pe/IQAIa6uzU4qjTY38M9ahEznJAfdc_ERuKYI_FTgQ0Rrlm04?e=o66adz&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

*Figura. Captura del video About-the-Team en Microsoft Stream/Clipchamp. Haga clic en la imagen para reproducirlo.*

**Pauta de secuencias**

| Inicio | Fin | Sección |
|---|---|---|
| 00:00:00 | 00:00:05 | Carátula |
| 00:00:06 | 00:01:10 | Testimonio: Espinoza Vivas, Camilla Leonor |
| 00:01:11 | 00:02:15 | Testimonio: Lecca Villalobos, Pedro Omar |
| 00:02:16 | 00:03:14 | Testimonio: Seijas Vasquez, Diego |
| 00:03:15 | 00:04:45 | Testimonio: Janampa Gutierrez, Jhoan Darner |
| 00:04:46 | 00:05:41 | Testimonio: Dinklange Arevalo, Sandro Ernesto |
| 00:05:42 | 00:07:55 | Testimonio: Medina Chocce, Karito Dianeth |
| 00:07:56 | 00:08:55 | Testimonio: Bautista Rivera, Jose Diego |
