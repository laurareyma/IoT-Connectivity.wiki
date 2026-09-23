# Declaración de Uso de Inteligencia Artificial

> Qué IA se consultó, qué instrucciones se le dieron, qué produjo y cómo el equipo validó sus respuestas.

---

## 1. Herramientas de IA consultadas

| Herramienta | Proveedor | Modelo | Forma de uso | Fecha |
|---|---|---|---|---|
| Claude Code (asistente en terminal) | Anthropic | Claude Opus 5.5 | Leyó el borrador de diseño, la rúbrica de RA y la wiki del Challenge; amplió la página de diseño y redactó las páginas de validación, referencias, esta declaración y el Home | 22/09/2026 |
| [PENDIENTE: otras IA usadas, p. ej., para el borrador inicial de la página de diseño] | | | | |

---

## 2. Instrucciones enviadas

La sesión se realizó en Claude Code, que no genera un enlace público. La transcripción puede exportarse con `/export` y guardarse en [PENDIENTE: ruta del archivo].

| # | Instrucción del equipo (textual) |
|---|---|
| 1 | "Ayudame a implementar la wiki del proyecto @02e-Diseno-Conectividad.md teniendo en cuenta @Rubricas_Entrega-RA_IoT_20261.xlsx y" + el texto del enunciado de la documentación (*Design Overview*, *Validation Process*, *Supporting References*) |
| … | [PENDIENTE: instrucciones posteriores] |

---

## 3. Qué produjo la IA y cómo se usó

| Producto | Qué hizo la IA | Cómo se aplicó |
|---|---|---|
| Página de diseño (02e) | Conservó el borrador del equipo y agregó: tabla de tipos de red y pila de protocolos, diagrama del ecosistema con los cinco componentes, módulos de software, coexistencia ESP-NOW/Wi-Fi, jerarquía de tópicos, payload JSON, seguridad y estándares | [PENDIENTE: qué se mantuvo, qué se cambió] |
| Página de validación (03) | Estructura del proceso, correspondencia diseño ↔ Packet Tracer, plan de direccionamiento sugerido, pruebas V-01 a V-09 y retos previstos | Guía para la simulación; los resultados los completa el equipo |
| Referencias (07) | Propuso referencias IEEE | [PENDIENTE: resultado de la verificación] |

**La IA no ejecutó la simulación en Packet Tracer.** Los resultados, capturas y retos observados son del equipo.

---

## 4. Validación por parte del equipo

| Qué se validó | Cómo | Resultado |
|---|---|---|
| Datos técnicos de ESP-NOW (tamaño de trama, canal compartido, cifrado) | Consulta de la documentación de Espressif [1] | [PENDIENTE] |
| Existencia y datos de cada referencia | Búsqueda en IEEE Xplore, ISO, OASIS e IETF | [PENDIENTE] |
| Correspondencia de dispositivos en Packet Tracer | Construcción de la topología en el simulador | [PENDIENTE] |
| Resultados de las pruebas V-01 a V-09 | Ejecución en Packet Tracer | [PENDIENTE] |
| Afirmaciones corregidas o descartadas | | [PENDIENTE] |

---

## Navegación

- ⬅️ [Referencias](07-Referencias)
- 🏠 [Home](Home)
