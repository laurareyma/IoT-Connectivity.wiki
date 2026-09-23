# Diseño de Conectividad — RA#2.3

> Página de diseño de la actividad RA#2.3. Complementa la sección *Solución Propuesta* de la wiki del Challenge: [Problema y Restricciones](https://github.com/laurareyma/IoT/wiki/02a-Problema-y-Restricciones), [Selección de Sensores](https://github.com/laurareyma/IoT/wiki/02b-Seleccion-de-Sensores), [Arquitectura y Lógica de Fusión](https://github.com/laurareyma/IoT/wiki/02c-Arquitectura-y-Logica-de-Fusion), [Esquemático ESP32](https://github.com/laurareyma/IoT/wiki/02d-Esquematico-ESP32). La validación está en [Validación en Cisco Packet Tracer](03-Validacion-Packet-Tracer).

---

## 1. Relación con el Challenge original

El Challenge del curso exige que la alerta in situ (LCD + LED semáforo + buzzer) funcione **de forma 100 % autónoma, sin depender de ninguna red de comunicaciones**. Esa restricción se mantiene intacta y no se modifica en esta actividad.

RA#2.3 pide una capa adicional: un ecosistema IoT completo (red de nodos sensores, gateway, conectividad a internet, plataforma IoT y dashboard) para monitoreo remoto. Esta capa se diseña como **aditiva**, nunca como reemplazo ni como punto único de falla de la función de seguridad local.

> **Nota sobre MQTT.** El enunciado del Challenge 2 prohíbe MQTT para el tablero embebido en el ESP32, que solo opera dentro de la WLAN de la alcaldía. RA#2.3 es un ejercicio de diseño distinto: extiende el sistema a varios puntos de Sabana Centro y a una plataforma en internet, y ahí MQTT sí es la opción adecuada (sección 7). Los dos diseños conviven: el tablero local del Challenge 2 sigue sirviendo a la alcaldía y esta capa agrega el monitoreo regional.

---

## 2. Criterios de diseño

| # | Criterio | Justificación | Verificación en Packet Tracer |
|---|---|---|---|
| CC-01 | La alerta local debe seguir operando sin depender de la red | Restricción heredada, no negociable, del Challenge original | V-06 |
| CC-02 | La red debe cubrir el ecosistema IoT completo: nodos, gateway, internet/MQTT, plataforma, dashboard | Requisito explícito de RA#2.3 | V-01 a V-05 |
| CC-03 | Microcontrolador ESP32, presupuesto bajo, autonomía de varios días, IP54+ | Restricciones técnicas y económicas heredadas del Challenge | Fuera del alcance del simulador (diseño) |
| CC-04 | Enlace nodo↔gateway sin depender de infraestructura de red externa | En zona rural (Sabana Centro) no hay garantía de cobertura Wi-Fi/celular en cada punto de medición → se usa **ESP-NOW** | V-02 |
| CC-05 | Enlace gateway↔plataforma liviano y tolerante a conexiones intermitentes | Zona rural con conectividad inestable → se usa **MQTT** en vez de HTTP polling constante | V-03, V-07 |
| CC-06 | Arquitectura replicable en múltiples puntos críticos sin rediseño | Requisito de escalabilidad ya definido en el Challenge | V-09 |
| CC-07 | La falla de un nodo sensor no debe afectar a los demás | Disponibilidad del monitoreo | V-08 |

---

## 3. Tipo de red y pila de protocolos

La solución combina tres tipos de red, uno por tramo:

| Tramo | Tipo de red | Tecnología / protocolo | Alcance | Por qué |
|---|---|---|---|---|
| Nodo sensor ↔ gateway | **WSN** (red de sensores inalámbrica), topología en estrella | **ESP-NOW** sobre la radio 802.11 de 2.4 GHz del ESP32 [1] | Decenas a ~200 m con línea de vista, según antena y entorno [2] | No necesita punto de acceso ni router; sin conexión previa (sin asociación ni DHCP), latencia baja y menor consumo que Wi-Fi en modo estación [2]. La combinación ESP-NOW entre nodos + MQTT hacia la plataforma ya se ha usado con ESP32 de bajo costo, con latencia promedio de 75 ms [14] |
| Gateway ↔ internet | **WLAN** + acceso WAN | Wi-Fi IEEE 802.11 b/g/n [3] hacia un router con salida por red celular 4G o enlace fijo del acueducto | Local (router) + WAN del proveedor | El ESP32 ya integra Wi-Fi; el router concentra la única salida a internet del punto |
| Internet ↔ plataforma | Internet (TCP/IP) | **MQTT** 3.1.1 / 5.0 sobre TCP [4], [5]; TLS en el puerto 8883 en producción | Global | Publicación/suscripción liviana, tolerante a desconexiones (sesión persistente, QoS 1, *Last Will*) [6] |
| Plataforma ↔ usuario | Internet / web | **HTTP(S)** [7] + JSON [8] | Global | El usuario solo necesita un navegador |

Vista por capas del modelo TCP/IP:

| Capa | Nodo sensor (A, B) | Gateway (C) | Broker / plataforma | Usuario |
|---|---|---|---|---|
| Aplicación | Trama ESP-NOW con estructura binaria de lectura | Agregador + cliente MQTT | Broker MQTT + backend + servidor web | Navegador (dashboard) |
| Transporte | — (ESP-NOW no usa TCP/IP) | TCP | TCP | TCP |
| Red | — | IPv4 | IPv4 | IPv4 |
| Enlace / física | 802.11 (tramas de acción específicas de fabricante) | 802.11 (ESP-NOW + modo estación) | Ethernet | 802.11 / celular / Ethernet |

---

## 4. Ecosistema IoT — diagrama general

El diagrama muestra los cinco componentes que pide la actividad y cómo se conectan:

```mermaid
flowchart LR
    subgraph WSN["① Red de nodos sensores (WSN, estrella)"]
        A["Nodo A (ESP32)<br/>sensores + alerta local"]
        B["Nodo B (ESP32)<br/>sensores + alerta local"]
    end
    subgraph GWBOX["② Gateway"]
        C["Nodo C (ESP32)<br/>sensores + alerta local<br/>+ rol gateway"]
    end
    subgraph NET["③ Conectividad a internet"]
        R["Router Wi-Fi del punto<br/>(salida 4G / fija)"]
        ISP["Proveedor de internet"]
    end
    subgraph CLOUD["④ Plataforma IoT"]
        BR["Broker MQTT<br/>(Mosquitto / HiveMQ)"]
        P["Backend de la plataforma<br/>suscriptor + base de datos<br/>+ reglas de alerta"]
    end
    subgraph USR["⑤ Usuario final"]
        D["Dashboard web<br/>JAC · acueductos · CAR"]
    end
    A -- "ESP-NOW" --> C
    B -- "ESP-NOW" --> C
    C -- "Wi-Fi 802.11" --> R
    R -- "WAN" --> ISP
    ISP -- "MQTT / TCP (TLS 8883)" --> BR
    BR -- "subscribe (todos los tópicos sabana)" --> P
    P -- "HTTPS + JSON" --> D
```

**Nota de diseño:** la alerta local (LCD, LED, buzzer) en cada nodo funciona de forma autónoma y no depende de esta capa de conectividad (CC-01).

---

## 5. Diagrama de bloques — arquitectura hardware/software

Los tres nodos (A, B, C) comparten el mismo hardware y firmware base. Solo el nodo configurado como gateway (C) activa un bloque de software adicional.

```mermaid
flowchart TB
    subgraph BASE["Nodo base (hardware común, ×3: A, B, C)"]
        S1[HC-SR04<br/>nivel de agua]
        S2[DHT22<br/>temp. y humedad]
        MCU["ESP32<br/>lógica de fusión + control de alerta<br/>RTC · score de riesgo ponderado"]
        OUT1[LCD 16x2 I2C]
        OUT2["LEDs (x3) semáforo"]
        OUT3[Buzzer]
        TX["Emisor ESP-NOW<br/>(solo si rol = sensor)"]
        S1 --> MCU
        S2 --> MCU
        MCU --> OUT1
        MCU --> OUT2
        MCU --> OUT3
        MCU --> TX
    end
    subgraph GW["Bloque adicional — solo activo si rol = gateway (nodo C)"]
        RX["Receptor ESP-NOW<br/>recibe datos de A y B"]
        AGG["Agregador de datos<br/>consolida A + B + C"]
        BUF["Búfer circular<br/>lecturas sin enviar"]
        MQTTC["Cliente MQTT (publisher)<br/>Wi-Fi -> broker"]
        RX --> AGG
        AGG --> BUF
        BUF --> MQTTC
    end
    MCU -.-> RX
```

### Módulos de software de la capa de conectividad

| Módulo | Nodo | Responsabilidad |
|---|---|---|
| `enlace_espnow` | A, B, C | Registrar el *peer* (MAC del gateway), serializar la lectura en una estructura fija y enviarla; en C, recibirla en el *callback* de recepción y encolarla |
| `agregador` | C | Validar origen y número de secuencia, descartar duplicados, añadir marca de tiempo y armar el JSON de cada nodo |
| `bufer_offline` | C | Guardar hasta N lecturas cuando no hay conexión con el broker y reenviarlas al reconectar (CC-05) |
| `cliente_mqtt` | C | Conectarse al broker con sesión persistente, *Last Will* y QoS 1; reconectar con espera exponencial |
| Lógica de fusión y alerta | A, B, C | Sin cambios frente al Challenge; nunca espera a la red (CC-01) |

### Justificación de hardware idéntico en los 3 nodos

Se optó por replicar el mismo BOM completo (HC-SR04, DHT22, LCD, LEDs, buzzer) en los tres nodos, en vez de simplificar el nodo-gateway:

- **Escalabilidad**: mantiene el patrón "una red distribuida de captura en distintos puntos" que exige la actividad, en vez de degradar a 2 nodos de medición + 1 concentrador puro.
- **Redundancia**: si un nodo falla, los otros dos siguen midiendo; cualquier nodo puede asumir el rol de gateway.
- **Simplicidad de firmware**: un solo `.ino` base con una bandera `ROL_GATEWAY = true/false` que activa el bloque de software extra solo en el nodo C.

### Coexistencia de ESP-NOW y Wi-Fi en el gateway

El ESP32 tiene una sola radio. Para que el nodo C reciba por ESP-NOW y a la vez esté conectado al router en modo estación, **todos los nodos deben usar el mismo canal Wi-Fi que el router** [1]. Por eso el canal del router se fija (por ejemplo, canal 6) en lugar de dejarlo en automático, y los nodos A y B se configuran en ese mismo canal.

---

## 6. Topología de red

- **Estrella** entre los nodos sensores y el gateway (enlace ESP-NOW): A y B no se comunican entre sí, solo con C. Minimiza latencia y consumo, y concentra la única conexión a internet en un solo punto.
- **Árbol/jerárquica** al extender la cadena hacia la nube (gateway → broker MQTT → plataforma → dashboard): desacopla capas de transporte, persistencia y presentación, permitiendo escalar replicando el mismo patrón estrella + árbol en otros puntos críticos de Sabana Centro.

```mermaid
flowchart LR
    subgraph P1["Punto crítico 1 (p. ej., Tabio)"]
        A[Nodo A] -->|ESP-NOW| C[Nodo C<br/>gateway]
        B[Nodo B] -->|ESP-NOW| C
    end
    subgraph P2["Punto crítico 2 (réplica)"]
        A2[Nodo A'] -->|ESP-NOW| C2[Nodo C'<br/>gateway]
        B2[Nodo B'] -->|ESP-NOW| C2
    end
    C -->|Wi-Fi / MQTT| BR[Broker MQTT]
    C2 -->|Wi-Fi / MQTT| BR
    BR --> P[Plataforma IoT]
    P --> D[Dashboard]
```

Agregar un punto nuevo solo requiere otro trío de nodos con un identificador de punto distinto en los tópicos (sección 7); el broker, la plataforma y el dashboard no cambian (CC-06).

---

## 7. MQTT — roles, tópicos y payload

| Rol | Componente |
|---|---|
| Publisher | Nodo C (gateway) |
| Broker | Mosquitto o HiveMQ |
| Subscriber | Backend de la plataforma IoT |

**Por qué MQTT**: protocolo liviano, diseñado para conexiones intermitentes típicas de zona rural, con patrón publish/subscribe que desacopla el gateway de la plataforma (no necesitan estar activos al mismo tiempo) [4], [6].

### Jerarquía de tópicos

El tópico inicial `sabana/nivel` no distinguía nodos ni puntos. Se reemplaza por una jerarquía que escala a varios puntos:

| Tópico | Contenido | QoS | Retenido |
|---|---|---|---|
| `sabana/<punto>/<nodo>/lectura` | Lectura completa del nodo (JSON) | 1 | No |
| `sabana/<punto>/<nodo>/estado` | Solo el estado de alerta (`NORMAL`, `PRECAUCION`, `ALERTA`) | 1 | Sí |
| `sabana/<punto>/gateway/conexion` | `online` / `offline` (este último enviado por el broker como *Last Will*) | 1 | Sí |

Ejemplo: `sabana/tabio-vereda-rio-frio/A/lectura`. La plataforma se suscribe a `sabana/#`.

- **QoS 1** garantiza que cada lectura llegue al menos una vez; los duplicados se descartan con el campo `seq`.
- **Retenido** en `estado` y `conexion` permite que un dashboard que se conecta tarde vea el último estado sin esperar a la siguiente medición.
- **Last Will** avisa a la plataforma si el gateway se desconecta sin cerrar la sesión.

### Payload JSON de lectura

```json
{
  "punto": "tabio-vereda-rio-frio",
  "nodo": "A",
  "seq": 1284,
  "ts": "2026-09-22T14:05:00-05:00",
  "nivel_cm": 42.3,
  "temp_c": 23.1,
  "hr_pct": 48.0,
  "evap_idx": 0.52,
  "riesgo": 0.58,
  "estado": "PRECAUCION"
}
```

Los campos corresponden a las variables que mide cada nodo (nivel de agua con el HC-SR04, temperatura y humedad con el DHT22) y a los índices de evaporación y de riesgo de la sección 7.1. Un sensor sin dato válido se envía como `null` (JSON no admite `NaN`) [8]. El payload pesa ~190 bytes sin espacios. La estructura binaria que viaja por ESP-NOW lleva los mismos campos numéricos sin nombres y cabe en el máximo de 250 bytes de una trama ESP-NOW [1]; el gateway la convierte a JSON.


### 7.1 Índice de riesgo con los sensores de RA#2.3

Cada nodo calcula el riesgo antes de enviarlo, con la misma estructura de la [lógica de fusión del Challenge](https://github.com/laurareyma/IoT/wiki/02c-Arquitectura-y-Logica-de-Fusion#3-lógica-de-fusión) pero solo con el HC-SR04 y el DHT22. En el Challenge el índice de evaporación también usaba el LDR; aquí ese factor se retira y el índice se calcula solo con temperatura y humedad:

```
riesgo = 0.5·(1 − n) + 0.3·t + 0.2·e

n  = nivel_cm / TANQUE_ALTURA_CM                      (HC-SR04, 0 = vacío, 1 = lleno)
t  = tasa de descenso en la ventana móvil, en [0, 1]  (HC-SR04)
fT = clamp((T − 10) / 25, 0, 1)                       (DHT22, temperatura)
fH = clamp((100 − HR) / 100, 0, 1)                    (DHT22, humedad)
e  = (fT + fH) / 2
```

Los pesos, umbrales y la persistencia no cambian: PRECAUCION con riesgo > 0.40 y ALERTA con riesgo > 0.65 durante 3 muestras seguidas, con histéresis de 0.05. Como sin el término de nivel el riesgo máximo es 0.3 + 0.2 = 0.50, el clima por sí solo sigue sin disparar la alerta.

**Ejemplo (el payload anterior):** nivel 42.3 cm en un tanque de 100 cm → n = 0.42; T = 23.1 °C → fT = 0.52; HR = 48 % → fH = 0.52; e = 0.52; con una tasa de descenso t = 0.62 → riesgo = 0.29 + 0.19 + 0.10 = **0.58** → PRECAUCION.

---

## 8. Flujo de un mensaje — diagrama de secuencia UML

```mermaid
sequenceDiagram
    participant A as Nodo A (sensor)
    participant C as Nodo C (gateway)
    participant B as Broker MQTT
    participant P as Plataforma IoT
    participant D as Dashboard (usuario)

    A->>A: Lee sensores y calcula score de riesgo
    A->>A: Muestra alerta local (LCD, LED, buzzer)
    A->>C: Envía lectura vía ESP-NOW
    C->>C: Agrega datos de A, B y propios
    alt Hay conexión con el broker
        C->>B: publish QoS 1 (sabana/punto/A/lectura, JSON)
        B-->>C: PUBACK
        B->>P: entrega mensaje al subscriber
        P->>P: Guarda lectura y evalúa umbral
    else Sin conexión
        C->>C: Guarda en búfer y reintenta
    end
    D->>P: solicita datos vía HTTPS
    P->>D: responde con estado actual
```

---

## 9. Seguridad de la capa de conectividad

| Tramo | Amenaza | Medida |
|---|---|---|
| ESP-NOW | Un dispositivo ajeno envía lecturas falsas | *Peers* registrados por MAC y cifrado ESP-NOW con clave local (LMK) [1] |
| Wi-Fi | Acceso no autorizado a la red del punto | WPA2-PSK en el router, SSID dedicado a los nodos |
| MQTT | Suplantación del gateway o lectura de datos | Usuario y contraseña por gateway, TLS (puerto 8883) y ACL: cada gateway solo publica en `sabana/<su punto>/#` |
| Dashboard | Acceso de terceros | HTTPS y cuentas por rol (JAC, operador, CAR) |

---

## 10. Estándares aplicados

| Estándar | Uso en el diseño |
|---|---|
| ISO/IEC 30141:2024 — Arquitectura de referencia IoT [9] | Organización del ecosistema en dominios: entidades físicas (tanque), sensado y actuación (nodos), gateway, plataforma y usuario |
| ISO/IEC 20922:2016 (MQTT 3.1.1) [4] y OASIS MQTT 5.0 [5] | Protocolo gateway ↔ plataforma |
| IEEE 802.11 [3] | Radio de los nodos y enlace gateway ↔ router |
| IETF RFC 9110 (HTTP) [7] y RFC 8259 (JSON) [8] | Dashboard y formato del payload |
| OMG UML 2.5.1 [10] | Diagrama de secuencia (sección 8) |

---

## Navegación

- 🏠 [Home](Home)
- ➡️ [Validación en Cisco Packet Tracer](03-Validacion-Packet-Tracer)
- 📚 [Referencias](07-Referencias)
