# Validación en Cisco Packet Tracer

> Proceso de validación del [Diseño de Conectividad](02e-Diseno-Conectividad). Cada prueba se relaciona con un criterio de diseño (CC-xx). Las pruebas que no se ejecutaron en esta entrega se indican como tal, con el motivo y la forma de completarlas.

---

## 1. Objetivo y alcance

**Objetivo:** comprobar que una lectura puede recorrer el ecosistema diseñado (nodos → gateway → broker MQTT → plataforma → dashboard) y que la red que conecta a los nodos con la plataforma funciona.

La validación se hizo en dos partes:

| Parte | Herramienta | Qué valida |
|---|---|---|
| A. Red | Cisco Packet Tracer 9.0.1 [11] | Topología, direccionamiento y alcance IP entre el PC del usuario, el servidor de la plataforma y los dispositivos de la red inalámbrica |
| B. Mensajería y dashboard | Broker Eclipse Mosquitto [12] y un dashboard web en Python, ejecutados en el computador del equipo | Publicación MQTT en el tópico del sistema, recepción en la plataforma y visualización del estado normal y de alerta |

La parte B se hizo fuera de Packet Tracer porque el objetivo era probar el flujo publicar/suscribir con un broker MQTT real, el mismo tipo de broker que propone el diseño (Mosquitto o HiveMQ).

**Qué no se puede validar por simulación:** ESP-NOW, alcance real de radio, consumo de energía, grado IP54 ni la precisión de los sensores. Estos aspectos se sustentan con las hojas de datos y la literatura citada en el diseño.

**Material:**

- Archivo de simulación: [Refuerzo.pkt](https://raw.githubusercontent.com/wiki/laurareyma/IoT-Connectivity/Refuerzo.pkt) (descarga; se abre con Cisco Packet Tracer 9.0.1 o superior)
- Video de la demostración: [video-conectividad-ra23.mp4](https://raw.githubusercontent.com/wiki/laurareyma/IoT-Connectivity/videos/video-conectividad-ra23.mp4) (5 min)

---

## 2. Correspondencia entre el diseño y Packet Tracer

Packet Tracer no incluye el ESP32 ni ESP-NOW, así que cada componente se representa con el dispositivo más cercano:

| Componente del diseño | Dispositivo en Packet Tracer | Papel en la simulación |
|---|---|---|
| Nodo A (ESP32) | MCU-PT `NODO A` | Representa el nodo sensor A y su ubicación en la red |
| Nodo B (ESP32) | MCU-PT `NODO B` | Representa el nodo sensor B |
| Nodo C (gateway) | MCU-PT `NODO C/GATEWAY` | Representa el gateway |
| HC-SR04 (nivel de agua) | *Water Level Monitor*, uno por nodo | Sensor IoT inalámbrico |
| DHT22 (humedad) | *Humidity Monitor*, uno por nodo | Sensor IoT inalámbrico |
| DHT22 (temperatura) | *Temperature Monitor*, uno por nodo | Sensor IoT inalámbrico |
| Alerta local (LED semáforo) | *Light*, una por nodo | Actuador IoT inalámbrico |
| Enlace ESP-NOW + router Wi-Fi del punto | Router inalámbrico Linksys WRT300N (`Wireless Router0`) | Red local inalámbrica del punto; ver reto R-01 |
| Plataforma IoT | Server-PT (`Server1`), cableado al router | Destino de las pruebas de alcance desde el usuario |
| Dashboard (usuario) | PC-PT (`PC0`), cableado al router | Origen de las pruebas de alcance |
| Salida 4G / proveedor e internet | No se modeló | Ver reto R-05 |

### Direccionamiento

Red local 192.168.0.0/24. El router WRT300N usa 192.168.0.1 y asigna por DHCP a partir de 192.168.0.100 (valores por defecto del equipo). Las direcciones probadas desde PC0 fueron:

| Dirección | Dispositivo | Respuesta al `ping` desde PC0 |
|---|---|---|
| 192.168.0.1 | Wireless Router0 | Sí (< 1 ms) |
| 192.168.0.10 | Server1 (dirección estática) | Sí (< 1 ms) |
| 192.168.0.100 | Cliente DHCP de la red inalámbrica | No (100 % de pérdida) |
| 192.168.0.101 | Cliente DHCP de la red inalámbrica | Sí (promedio 16 ms) |
| 192.168.0.102 | Cliente DHCP de la red inalámbrica | Sí (promedio 27 ms) |
| 192.168.0.103 | Cliente DHCP de la red inalámbrica | No (100 % de pérdida) |

### Topología en Packet Tracer

![Topología en Packet Tracer](imagenes/topologia-pt.jpeg)

*Figura 1. Tres MCU-PT (nodos A, B y C/gateway), cada uno con monitor de nivel de agua, humedad, temperatura y una luz de alerta, conectados por Wi-Fi al router WRT300N; el servidor y el PC del dashboard van cableados al router.*

---

## 3. Procedimiento

**Parte A — Red en Packet Tracer**

1. Se construyó la topología de la Figura 1: tres MCU-PT con sus sensores y luces, el router WRT300N, el servidor y el PC.
2. Se conectaron los dispositivos IoT y los MCU a la red inalámbrica del router y se asignaron direcciones (DHCP para los inalámbricos, estática para el servidor).
3. En modo *Realtime* se envió una PDU simple (ICMP) de PC0 a Server1.
4. Desde la consola de PC0 se hizo `ping` al router, al servidor y a las direcciones del rango DHCP.

**Parte B — MQTT y dashboard**

1. Se inició el broker Mosquitto en el computador (`localhost`, puerto 1883).
2. Se inició el dashboard "IoT Sabana Centro", una aplicación web en Python que se suscribe al broker y sirve la página en `http://127.0.0.1:5000`. La página consulta `/api/datos` cada 2 s.
3. Con `mosquitto_pub` se publicaron lecturas en el tópico `sabana/nivel`, en el papel del gateway:

   ```
   mosquitto_pub -h localhost -t "sabana/nivel" -m "{\"nivel\":5,\"temperatura\":30,\"humedad\":35,\"luz\":900}"
   ```

4. Se observó el cambio del dashboard con valores normales y con valores de riesgo.

---

## 4. Pruebas y resultados

| ID | Prueba | Criterio | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| V-01 | Alcance IP desde el usuario (PC0) hacia el router, el servidor y la red inalámbrica | CC-02 | Respuesta de todos los saltos | PDU ICMP PC0 → Server1 exitosa. `ping` exitoso al router (.1), al servidor (.10) y a .101 y .102; sin respuesta de .100 y .103 (ver R-04) | ✅ Superada, con observación |
| V-02 | Lectura de A y de B llega a C | CC-04 | C recibe las lecturas de A y B dentro de la red local | No se programó el envío de lecturas entre los MCU-PT | ⏸️ No ejecutada |
| V-03 | El gateway publica en el broker | CC-05 | Mensaje aceptado por el broker en el tópico del sistema | Seis publicaciones con `mosquitto_pub` en `sabana/nivel`, aceptadas por Mosquitto | ✅ Superada (gateway emulado) |
| V-04 | La plataforma recibe la lectura | CC-02 | El suscriptor recibe el mismo payload publicado | El dashboard mostró los valores publicados (p. ej., 15 cm / 28 °C / 50 % y 5 cm / 30 °C / 35 %) | ✅ Superada |
| V-05 | El dashboard muestra el estado | CC-02 | Estado normal y de alerta visibles para el usuario | Con nivel 15 cm muestra "Nivel de agua normal"; con nivel 5 cm muestra "ALERTA: Riesgo de agotamiento de agua" (Figuras 4 y 5) | ✅ Superada |
| V-06 | Alerta local sin red | CC-01 | Con el router apagado, el nodo sigue encendiendo su alerta | — | ⏸️ No ejecutada |
| V-07 | Caída y recuperación del enlace hacia la plataforma | CC-05 | Sin pérdida de lecturas al volver la conexión | — | ⏸️ No ejecutada |
| V-08 | Falla de un nodo sensor | CC-07 | Los otros nodos siguen reportando | — | ⏸️ No ejecutada |
| V-09 | Escalabilidad a un segundo punto | CC-06 | Nuevo punto sin cambiar broker ni plataforma | — | ⏸️ No ejecutada |

### Evidencias

![Ping desde PC0](imagenes/v01-ping-pc0.png)

*Figura 2. V-01: `ping` desde PC0 en Packet Tracer al rango de la red inalámbrica, al servidor (192.168.0.10) y al router (192.168.0.1).*

![Publicación con mosquitto_pub](imagenes/v03-mosquitto-pub.png)

*Figura 3. V-03: publicación de lecturas en el tópico `sabana/nivel` del broker Mosquitto.*

![Dashboard en estado normal](imagenes/v05-dashboard-normal.png)

*Figura 4. V-05: dashboard con nivel 15 cm, 28 °C y 50 % de humedad → "Nivel de agua normal".*

![Dashboard en alerta](imagenes/v05-dashboard-alerta.png)

*Figura 5. V-05: dashboard con nivel 5 cm, 30 °C y 35 % de humedad → "ALERTA: Riesgo de agotamiento de agua".*

### Resumen

Se ejecutaron 4 de las 9 pruebas y las 4 se superaron: alcance de red (V-01), publicación MQTT (V-03), recepción en la plataforma (V-04) y visualización del estado en el dashboard (V-05). Con esto queda demostrado el tramo gateway → broker → plataforma → dashboard y la conectividad de la red local. Las pruebas V-02 y V-06 a V-09 no se ejecutaron por tiempo; la sección 6 explica cómo completarlas.

**Diferencias entre la prueba y el diseño final:**

- Se usó el tópico inicial `sabana/nivel` y no la jerarquía `sabana/<punto>/<nodo>/lectura` de la sección 7 del diseño. La jerarquía no cambia el mecanismo publicar/suscribir validado; solo agrega el identificador de punto y nodo.
- El payload de prueba es una versión reducida (`nivel`, `temperatura`, `humedad`) e incluye además un campo `luz` que no forma parte del índice de riesgo de RA#2.3 (sección 7.1 del diseño).
- El dashboard se sirvió por HTTP en `localhost`; en producción se usa HTTPS.

---

## 5. Retos y cómo se resolvieron

| ID | Reto | Causa | Resolución |
|---|---|---|---|
| R-01 | ESP-NOW no existe en Packet Tracer | El simulador solo modela Wi-Fi, Ethernet, celular y los protocolos TCP/IP | Los nodos y sensores se conectaron por Wi-Fi al router WRT300N, que hace el papel de red local del punto. Se conserva lo esencial del tramo: el tráfico entre nodos no sale a internet. La diferencia (ESP-NOW no necesita punto de acceso) queda como limitación |
| R-02 | No hay ESP32 en el catálogo | Packet Tracer solo trae placas genéricas | Se usaron MCU-PT, la placa programable del simulador, junto con sensores y actuadores IoT que representan el HC-SR04, el DHT22 y la luz de alerta |
| R-03 | Validar MQTT con un broker real | El servicio MQTT de Packet Tracer es limitado y no permite probar el broker propuesto en el diseño | Se validó la mensajería con Eclipse Mosquitto y un dashboard en Python en el computador del equipo (parte B) |
| R-04 | Dos direcciones del rango DHCP (.100 y .103) no respondieron al `ping` | No se determinó en esta entrega. Una causa posible es que algunos dispositivos IoT del simulador no responden ICMP | El alcance hacia el router, el servidor y dos clientes inalámbricos quedó comprobado. Identificar qué dispositivo tiene cada dirección y repetir la prueba queda como trabajo futuro |
| R-05 | La salida a internet (4G / proveedor) no se modeló | Se priorizó el flujo de datos en una red local | El servidor y el PC se conectan al mismo router que los nodos, y en la parte B el broker corre en `localhost`. Agregar un router ISP y una nube en Packet Tracer queda como trabajo futuro |

---

## 6. Limitaciones y trabajo futuro

**Limitaciones de la validación actual**

- La emulación de ESP-NOW con Wi-Fi valida la topología, no el comportamiento de radio (alcance, interferencia, canal compartido con Wi-Fi).
- El gateway se emuló publicando a mano con `mosquitto_pub`; no hay un script en el MCU-PT que lea los sensores y publique.
- El tramo de internet se simplificó a una red local (R-05): no se valida enrutamiento WAN ni NAT.
- Los tiempos de Packet Tracer no representan latencias reales de una red 4G rural.

**Pasos para completar la validación**

| Prueba | Cómo completarla |
|---|---|
| V-02 | Programar en `NODO A` y `NODO B` un script que lea sus sensores y envíe la lectura a `NODO C/GATEWAY` por la red local |
| V-06 | Programar la luz de cada nodo según su sensor de nivel, apagar el router y comprobar que la luz sigue respondiendo |
| V-07 | Detener el broker, publicar desde el gateway y verificar el reenvío al volver (búfer del diseño, sección 5) |
| V-08 | Apagar `NODO B` y comprobar que la plataforma sigue recibiendo a A y C |
| V-09 | Duplicar el trío de nodos con otro identificador de punto y publicar en la jerarquía `sabana/<punto>/<nodo>/lectura` |
| Internet | Agregar un router ISP y una nube entre el WRT300N y el servidor |
| Campo | Repetir las pruebas con ESP32 reales y ESP-NOW |

---

## Navegación

- ⬅️ [Diseño de Conectividad](02e-Diseno-Conectividad)
- ➡️ [Referencias](07-Referencias)
- 🏠 [Home](Home)
