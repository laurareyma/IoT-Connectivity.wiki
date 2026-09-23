# Validación en Cisco Packet Tracer

> Proceso de validación del [Diseño de Conectividad](02e-Diseno-Conectividad) a nivel de simulación. Cada prueba se relaciona con un criterio de diseño (CC-xx) para mostrar que el diseño cumple los requisitos mínimos y las restricciones identificadas.

---

## 1. Objetivo y alcance

**Objetivo:** comprobar en Cisco Packet Tracer [11] que una lectura generada en un nodo sensor recorre todo el ecosistema (nodo → gateway → internet → broker MQTT → plataforma → dashboard) y que el diseño se comporta como se espera ante fallas de red.

**Qué se valida en el simulador:** direccionamiento y enrutamiento, alcance extremo a extremo, flujo publicar/suscribir de MQTT, visualización en el dashboard, independencia de la alerta local y tolerancia a la caída del enlace WAN o de un nodo.

**Qué no se puede validar en el simulador:** ESP-NOW, alcance real de radio, consumo de energía, grado IP54 ni la precisión de los sensores. Estos aspectos se sustentan con las hojas de datos y la literatura citada en el diseño.

- Versión de Packet Tracer: [PENDIENTE: p. ej., 8.2.2]
- Archivo de simulación: [PENDIENTE: enlace al `.pkt` en el repositorio]

---

## 2. Correspondencia entre el diseño y Packet Tracer

Packet Tracer no incluye el ESP32 ni ESP-NOW, así que cada componente se representa con el dispositivo más cercano:

| Componente del diseño | Dispositivo en Packet Tracer | Configuración |
|---|---|---|
| Nodos A y B (ESP32 + sensores) | Placa programable MCU-PT o SBC-PT con sensores y actuadores de la sección *Components* [PENDIENTE: confirmar los usados] | Script que genera la lectura, calcula el riesgo, enciende LED / sirena y envía la lectura al gateway |
| Nodo C (gateway) | MCU-PT / SBC-PT | Script que recibe las lecturas de A y B, las agrega y las publica por MQTT |
| Enlace ESP-NOW | Red Wi-Fi local de un punto de acceso dedicado (SSID `WSN-Sabana`) con datagramas UDP de A y B hacia C | Ver reto R-01 en la sección 5 |
| Router Wi-Fi del punto | Home Gateway / router inalámbrico | WPA2, DHCP para los nodos, NAT hacia la WAN |
| Salida 4G / proveedor | Torre celular + servidor de oficina central, o router ISP enlazado por serial / cobre | [PENDIENTE: indicar cuál se usó] |
| Internet | Router(s) de núcleo con enrutamiento estático u OSPF | |
| Broker MQTT | Server-PT con el servicio de broker MQTT | Puerto 1883 (en el simulador no se configura TLS) |
| Plataforma IoT | Server-PT con el servicio IoT (*Registration Server*) y un suscriptor MQTT | Registra los nodos y guarda el último valor |
| Servidor DNS | Server-PT con DNS | `broker.sabana.iot` y `plataforma.sabana.iot` |
| Dashboard | PC / Smartphone con navegador | Accede a la plataforma por HTTP |

### Plan de direccionamiento

| Red | Prefijo | Dispositivos |
|---|---|---|
| WSN del punto (Wi-Fi local) | 192.168.10.0/24 | Router del punto `.1`; nodos A, B, C por DHCP [PENDIENTE: o IP fija para C] |
| Enlace router del punto ↔ ISP | 10.0.0.0/30 | |
| Enlace ISP ↔ núcleo | 10.0.0.4/30 | |
| Granja de servidores (nube) | 172.16.0.0/24 | Broker `.10`, plataforma `.20`, DNS `.2` |
| Red del usuario | 192.168.20.0/24 | PC / celular del operador o de la CAR |

[PENDIENTE: ajustar a lo configurado en el `.pkt`]

### Topología en Packet Tracer

[PENDIENTE: insertar captura de la topología lógica, por ejemplo `![Topología](imagenes/topologia-pt.png)`]

---

## 3. Procedimiento

1. Construir la topología de la sección 2 y configurar el plan de direccionamiento.
2. Configurar DHCP y NAT en el router del punto, enrutamiento en el ISP y el núcleo, y DNS en la nube.
3. Activar el broker MQTT y el servicio IoT en los servidores.
4. Cargar los scripts de los nodos A, B y C (el gateway se suscribe como cliente del broker con el nombre `gw-<punto>`).
5. Verificar alcance con `ping` salto a salto (modo *Realtime*).
6. Pasar a modo *Simulation*, filtrar por los protocolos usados y seguir cada PDU desde el nodo A hasta el dashboard.
7. Ejecutar las pruebas V-01 a V-09 y guardar una captura por prueba.

---

## 4. Pruebas y resultados

| ID | Prueba | Criterio | Resultado esperado | Resultado obtenido | Evidencia |
|---|---|---|---|---|---|
| V-01 | Conectividad IP de cada salto (`ping` nodo C → router → ISP → broker; PC → plataforma) | CC-02 | Todas las respuestas exitosas | [PENDIENTE] | [captura] |
| V-02 | Lectura de A y de B llega a C | CC-04 | C recibe los datagramas de A y B en la red local, sin pasar por la WAN | [PENDIENTE] | [captura] |
| V-03 | C publica en el broker | CC-05 | PDU MQTT PUBLISH en `sabana/<punto>/<nodo>/lectura` visible en modo *Simulation* | [PENDIENTE] | [captura] |
| V-04 | La plataforma recibe la lectura | CC-02 | El suscriptor recibe el mismo payload publicado por C | [PENDIENTE] | [captura] |
| V-05 | El dashboard muestra el estado | CC-02 | El PC abre la plataforma por nombre DNS y ve el valor y el estado de cada nodo | [PENDIENTE] | [captura] |
| V-06 | Alerta local sin red | CC-01 | Con el enlace WAN y el AP apagados, el nodo en riesgo sigue encendiendo LED y sirena | [PENDIENTE] | [captura] |
| V-07 | Caída y recuperación del enlace WAN | CC-05 | Durante la caída C no pierde las lecturas; al volver, las publica y la plataforma las recibe | [PENDIENTE] | [captura] |
| V-08 | Falla de un nodo sensor | CC-07 | Al apagar B, A y C siguen publicando; la plataforma deja de recibir solo a B | [PENDIENTE] | [captura] |
| V-09 | Escalabilidad | CC-06 | Un segundo punto (A', B', C') se agrega cambiando solo el identificador de punto; el broker y la plataforma no se modifican | [PENDIENTE] | [captura] |

### Resumen

[PENDIENTE: número de pruebas superadas, por ejemplo "8 de 9 pruebas superadas", y comentario sobre la que no se superó o se superó parcialmente.]

---

## 5. Retos y cómo se resolvieron

Los retos R-01 a R-04 se identificaron al pasar el diseño al simulador. [PENDIENTE: confirmar cada uno y agregar los que aparecieron durante la simulación.]

| ID | Reto | Causa | Resolución |
|---|---|---|---|
| R-01 | ESP-NOW no existe en Packet Tracer | El simulador solo modela Wi-Fi, Ethernet, celular y los protocolos TCP/IP | Se emuló con datagramas UDP de A y B hacia C por una red Wi-Fi local. UDP conserva lo esencial de ESP-NOW: mensajes sin conexión, de un solo paquete y sin salir a internet. La diferencia (ESP-NOW no necesita punto de acceso) se documenta como limitación |
| R-02 | No hay ESP32 en el catálogo | Packet Tracer solo trae placas genéricas | Se usaron MCU-PT / SBC-PT, que se programan con scripts y conectan sensores y actuadores, igual que el ESP32 del diseño |
| R-03 | TLS no se puede configurar en el broker del simulador | Limitación del servicio MQTT de Packet Tracer | Se validó MQTT en el puerto 1883; TLS en el 8883 se mantiene en el diseño de producción (sección 9 del diseño) |
| R-04 | El gateway no alcanzaba el broker por nombre | [PENDIENTE: confirmar; causa típica: DNS no configurado en DHCP o ruta de regreso faltante en el ISP] | [PENDIENTE: p. ej., servidor DNS entregado por DHCP y ruta estática hacia 192.168.10.0/24] |
| R-05 | [PENDIENTE] | | |

---

## 6. Limitaciones de la validación

- La emulación de ESP-NOW con UDP valida el flujo lógico de los datos, no el comportamiento de radio (alcance, interferencia, canal compartido con Wi-Fi).
- Los tiempos que muestra Packet Tracer no representan latencias reales de una red 4G rural.
- La validación de campo con ESP32 reales queda como trabajo futuro.

---

## Navegación

- ⬅️ [Diseño de Conectividad](02e-Diseno-Conectividad)
- ➡️ [Referencias](07-Referencias)
- 🏠 [Home](Home)
