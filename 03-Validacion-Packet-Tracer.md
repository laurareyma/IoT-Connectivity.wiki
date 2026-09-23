# Validación en Cisco Packet Tracer

> Proceso de validación del [Diseño de Conectividad](02e-Diseno-Conectividad) a nivel de simulación. Cada prueba se relaciona con un criterio de diseño (CC-xx) para mostrar que el diseño cumple los requisitos mínimos y las restricciones identificadas.

---

## 1. Objetivo y alcance

**Objetivo:** comprobar en Cisco Packet Tracer [11] que una lectura generada en un nodo sensor recorre todo el ecosistema (nodo → gateway → internet → broker MQTT → plataforma → dashboard) y que el diseño se comporta como se espera ante fallas de red.

**Qué se valida en el simulador:** direccionamiento y enrutamiento, alcance extremo a extremo, flujo publicar/suscribir de MQTT, visualización en el dashboard, independencia de la alerta local y tolerancia a la caída del enlace WAN o de un nodo.

**Qué no se puede validar en el simulador:** ESP-NOW, alcance real de radio, consumo de energía, grado IP54 ni la precisión de los sensores. Estos aspectos se sustentan con las hojas de datos y la literatura citada en el diseño.

- Versión de Packet Tracer: [PENDIENTE: p. ej., 8.2.2]
- Archivo de simulación: [Refuerzo.pkt](https://raw.githubusercontent.com/wiki/laurareyma/IoT-Connectivity/Refuerzo.pkt) (descarga; se abre con Cisco Packet Tracer)

---

## 2. Correspondencia entre el diseño y Packet Tracer

Packet Tracer no incluye el ESP32 ni ESP-NOW, así que cada componente se representa con el dispositivo más cercano. La tabla describe lo que contiene [Refuerzo.pkt](https://raw.githubusercontent.com/wiki/laurareyma/IoT-Connectivity/Refuerzo.pkt):

| Componente del diseño | Dispositivo en Packet Tracer | Configuración |
|---|---|---|
| Nodo A (ESP32) | MCU-PT `NODO A` | [PENDIENTE: qué hace su script] |
| Nodo B (ESP32) | MCU-PT `NODO B` | [PENDIENTE: qué hace su script] |
| Nodo C (gateway) | MCU-PT `NODO C/GATEWAY` | [PENDIENTE: qué hace su script] |
| HC-SR04 (nivel de agua) | *Water Level Monitor*, uno por nodo | Dispositivo IoT inalámbrico |
| DHT22 (humedad) | *Humidity Monitor*, uno por nodo | Dispositivo IoT inalámbrico |
| DHT22 (temperatura) | *Temperature Monitor*, uno por nodo | Dispositivo IoT inalámbrico |
| Alerta local (LED semáforo) | *Light*, una por nodo | Dispositivo IoT inalámbrico |
| Enlace ESP-NOW + router Wi-Fi del punto | Router inalámbrico Linksys WRT300N (`Wireless Router0`) | Todos los nodos, sensores y luces se conectan por Wi-Fi; ver reto R-01 |
| Plataforma IoT / broker | Server-PT (`Server1`), cableado al router | [PENDIENTE: servicios activos, p. ej., IoT *Registration Server*, broker MQTT] |
| Dashboard | PC-PT (`PC0`), cableado al router | Navegador hacia el servidor |
| Salida 4G / proveedor e internet | No se modeló | Ver reto R-05 |

El BMP280 (presión) y el LDR (radiación) no se representan: el catálogo de Packet Tracer no tiene equivalentes directos y la validación se centra en el flujo de datos, no en cada sensor. [PENDIENTE: confirmar]

### Direccionamiento

| Dispositivo | Dirección IP | Obtención |
|---|---|---|
| Wireless Router0 (LAN) | [PENDIENTE] | Estática |
| NODO A, NODO B, NODO C/GATEWAY | [PENDIENTE] | [PENDIENTE: DHCP o estática] |
| Sensores y luces | [PENDIENTE] | [PENDIENTE] |
| Server1 | [PENDIENTE] | Estática |
| PC0 | [PENDIENTE] | [PENDIENTE] |

SSID y seguridad Wi-Fi: [PENDIENTE: p. ej., SSID y WPA2-PSK]

### Topología en Packet Tracer

![Topología en Packet Tracer](imagenes/topologia-pt.jpeg)

*Figura 1. Tres MCU-PT (nodos A, B y C/gateway), cada uno con monitor de nivel de agua, humedad, temperatura y una luz de alerta, conectados por Wi-Fi al router WRT300N; el servidor y el PC del dashboard van cableados al router.*

---

## 3. Procedimiento

1. Construir la topología de la sección 2: tres MCU-PT con sus sensores y luces, el router WRT300N, el servidor y el PC.
2. Configurar la red inalámbrica del router (SSID, seguridad y DHCP) y conectar a ella los MCU, los sensores y las luces.
3. Activar los servicios del servidor (plataforma IoT y broker) y registrar los dispositivos. [PENDIENTE: confirmar]
4. Cargar los scripts de los nodos A, B y C.
5. Verificar alcance con `ping` desde los nodos y el PC hacia el servidor (modo *Realtime*).
6. Pasar a modo *Simulation*, filtrar por los protocolos usados y seguir cada PDU desde el nodo A hasta el dashboard.
7. Ejecutar las pruebas V-01 a V-09 y guardar una captura por prueba.

---

## 4. Pruebas y resultados

| ID | Prueba | Criterio | Resultado esperado | Resultado obtenido | Evidencia |
|---|---|---|---|---|---|
| V-01 | Conectividad IP de cada salto (`ping` de cada nodo y del PC hacia el router y el servidor) | CC-02 | Todas las respuestas exitosas | [PENDIENTE] | [captura] |
| V-02 | Lectura de A y de B llega a C | CC-04 | C recibe las lecturas de A y B dentro de la red local | [PENDIENTE] | [captura] |
| V-03 | C publica en el broker | CC-05 | PDU MQTT PUBLISH en `sabana/<punto>/<nodo>/lectura` visible en modo *Simulation* | [PENDIENTE] | [captura] |
| V-04 | La plataforma recibe la lectura | CC-02 | El suscriptor recibe el mismo payload publicado por C | [PENDIENTE] | [captura] |
| V-05 | El dashboard muestra el estado | CC-02 | El PC abre la plataforma en el servidor y ve el valor y el estado de cada nodo | [PENDIENTE] | [captura] |
| V-06 | Alerta local sin red | CC-01 | Con el router apagado, el nodo en riesgo sigue encendiendo su luz de alerta | [PENDIENTE] | [captura] |
| V-07 | Caída y recuperación del enlace hacia el servidor (se desconecta el cable router ↔ Server1, que representa la salida a internet) | CC-05 | Durante la caída C no pierde las lecturas; al volver, las publica y la plataforma las recibe | [PENDIENTE] | [captura] |
| V-08 | Falla de un nodo sensor | CC-07 | Al apagar B, A y C siguen publicando; la plataforma deja de recibir solo a B | [PENDIENTE] | [captura] |
| V-09 | Escalabilidad | CC-06 | Un segundo punto (A', B', C') se agrega cambiando solo el identificador de punto; el broker y la plataforma no se modifican | [PENDIENTE] | [captura] |

### Resumen

[PENDIENTE: número de pruebas superadas, por ejemplo "8 de 9 pruebas superadas", y comentario sobre la que no se superó o se superó parcialmente.]

---

## 5. Retos y cómo se resolvieron

Los retos R-01 a R-03 y R-05 se deducen de las diferencias entre el diseño y el simulador. [PENDIENTE: confirmar cada uno y agregar los que aparecieron durante la simulación.]

| ID | Reto | Causa | Resolución |
|---|---|---|---|
| R-01 | ESP-NOW no existe en Packet Tracer | El simulador solo modela Wi-Fi, Ethernet, celular y los protocolos TCP/IP | Los nodos y sensores se conectan por Wi-Fi al router WRT300N, que hace el papel de red local del punto. Se conserva lo esencial del tramo: el tráfico entre nodos no sale a internet. La diferencia (ESP-NOW no necesita punto de acceso) se documenta como limitación. [PENDIENTE: indicar cómo envían A y B sus lecturas a C, p. ej., UDP o TCP desde el script] |
| R-02 | No hay ESP32 en el catálogo | Packet Tracer solo trae placas genéricas | Se usaron MCU-PT, que se programan con scripts y conectan sensores y actuadores, igual que el ESP32 del diseño |
| R-03 | TLS no se puede configurar en el broker del simulador | Limitación del servicio MQTT de Packet Tracer | Se validó MQTT en el puerto 1883; TLS en el 8883 se mantiene en el diseño de producción (sección 9 del diseño) |
| R-04 | [PENDIENTE: reto encontrado al configurar o probar] | | |
| R-05 | Salida a internet (4G / proveedor) no modelada | Se priorizó el flujo nodo → gateway → plataforma → dashboard en una sola red local | El servidor y el PC se conectan al mismo router que los nodos; el cable router ↔ servidor representa el tramo de internet. Agregar un router ISP y una nube es una mejora posible de la simulación |

---

## 6. Limitaciones de la validación

- La emulación de ESP-NOW con Wi-Fi valida el flujo lógico de los datos, no el comportamiento de radio (alcance, interferencia, canal compartido con Wi-Fi).
- El tramo de internet se simplificó a un enlace directo router ↔ servidor (R-05): no se valida enrutamiento WAN ni NAT.
- Los tiempos que muestra Packet Tracer no representan latencias reales de una red 4G rural.
- La validación de campo con ESP32 reales queda como trabajo futuro.

---

## Navegación

- ⬅️ [Diseño de Conectividad](02e-Diseno-Conectividad)
- ➡️ [Referencias](07-Referencias)
- 🏠 [Home](Home)
