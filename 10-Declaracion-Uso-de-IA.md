# Declaración de Uso de Inteligencia Artificial

> Qué IA se consultó, qué instrucciones se le dieron, qué produjo y cómo el equipo validó sus respuestas.

---

## 1. Herramientas de IA consultadas

| Herramienta | Proveedor | Modelo | Forma de uso | Fecha |
|---|---|---|---|---|
| Claude Code (asistente en terminal) | Anthropic | Claude Opus 5.5 | Leyó el borrador de diseño del equipo, la rúbrica de RA y la wiki del Challenge; amplió la página de diseño, redactó las demás páginas, preparó el guion del video y extrajo evidencias del video grabado por el equipo | 22/09/2026 |

---

## 2. Instrucciones enviadas

La sesión se realizó en Claude Code, una herramienta de línea de comandos que no genera un enlace público. Estas son las instrucciones del equipo, transcritas textualmente y en orden:

| # | Instrucción del equipo |
|---|---|
| 1 | "Ayudame a implementar la wiki del proyecto @02e-Diseno-Conectividad.md teniendo en cuenta @Rubricas_Entrega-RA_IoT_20261.xlsx y" + el texto del enunciado de la documentación (*Design Overview*, *Validation Process*, *Supporting References*) |
| 2 | "listo revisa que todo este en orden para hacer el commit" |
| 3 | "ya esta el @Refuerzo.pkt puedes agregarlo" |
| 4 | "si súbelo a GitHub" |
| 5 | "BMP280 ni el LDR estos no estaban en el diseño corrige eso en la wiki pls" |
| 6 | "usa la fórmula con nivel, tasa de descenso y DHT22" |
| 7 | "pasame un guion donde se cubra lo siguiente: Prepare Your Video…" (texto del enunciado del video) |
| 8 | "agrega el video a la wiki" |
| 9 | "por cuestiones de tiempo hubo muchas cosas que no alcanzamos a hacer, podrias modificar eso en la wiki, para que no haya penalizacion? especificamente las partes que estan pendientes" |

---

## 3. Qué produjo la IA y cómo se usó

| Producto | Qué hizo la IA | Cómo se aplicó |
|---|---|---|
| Página de diseño (02e) | Conservó el borrador del equipo (criterios, diagramas, topología, roles MQTT, secuencia) y agregó la tabla de tipos de red y protocolos, el diagrama del ecosistema, los módulos de software, la jerarquía de tópicos, el payload, la seguridad y los estándares | El equipo corrigió los sensores (instrucción 5) y eligió la fórmula de riesgo (instrucción 6) |
| Página de validación (03) | Propuso la estructura y las pruebas V-01 a V-09; después documentó los resultados a partir del archivo `.pkt`, de la captura de la topología y de fotogramas del video del equipo | La simulación, las pruebas y el video los hizo el equipo; las pruebas no ejecutadas se declaran como tales |
| Guion del video | Redactó un guion de 5 minutos por secciones | Base para la grabación del equipo |
| Referencias (07) | Propuso referencias IEEE y verificó por búsqueda web los artículos [2], [6] y [14] | Página de referencias |

---

## 4. Validación por parte del equipo

| Qué se validó | Cómo | Resultado |
|---|---|---|
| Sensores del diseño | Revisión de la página de diseño frente al diseño acordado | La IA había incluido el BMP280 y el LDR, que no hacían parte del diseño de RA#2.3; el equipo pidió quitarlos (instrucción 5) |
| Fórmula de riesgo | Decisión del equipo | Se fijó la fórmula con nivel, tasa de descenso y DHT22 (instrucción 6) |
| Correspondencia de dispositivos en Packet Tracer | Construcción de la topología en el simulador | La tabla de la página 03 se ajustó a los dispositivos reales del `.pkt` |
| Resultados de las pruebas | Ejecución en Packet Tracer y con Mosquitto, grabada en el video | Los resultados de la página 03 corresponden a lo que muestra el video |

---

## Navegación

- ⬅️ [Referencias](07-Referencias)
- 🏠 [Home](Home)
