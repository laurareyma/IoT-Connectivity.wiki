# Conectividad IoT — Monitoreo Hídrico Sabana Centro (RA#2.3)

Esta wiki documenta el diseño y la validación de la capa de conectividad del sistema de monitoreo hídrico para Sabana Centro. Tres nodos ESP32 forman una red de sensores en estrella con ESP-NOW; uno de ellos actúa como gateway y publica las lecturas por MQTT en una plataforma IoT, donde la comunidad, los acueductos y la CAR las consultan en un dashboard web. La alerta física de cada nodo sigue funcionando sin red. El diseño se valida por simulación en Cisco Packet Tracer.

El diseño del nodo (sensores, lógica de fusión, esquemático y tablero local) está en la [wiki del Challenge](https://github.com/laurareyma/IoT/wiki).

## 🎥 Video

[Video de diseño y validación (5 min)](https://raw.githubusercontent.com/wiki/laurareyma/IoT-Connectivity/videos/video-conectividad-ra23.mp4): componentes del ecosistema y demostración en Cisco Packet Tracer.

## 📂 Índice

1. [Diseño de conectividad](02e-Diseno-Conectividad): criterios, tipos de red y protocolos, ecosistema IoT, diagrama de bloques, topología, MQTT, diagrama de secuencia, seguridad y estándares
2. [Validación en Cisco Packet Tracer](03-Validacion-Packet-Tracer): correspondencia con el simulador, procedimiento, pruebas, retos y limitaciones
3. [Referencias](07-Referencias) (IEEE)
4. [Declaración de uso de IA](10-Declaracion-Uso-de-IA)

## 👥 Equipo

| Integrante | Rol en RA#2.3 |
|---|---|
| Laura Vanesa Reyes Martínez | Diseño |
| Ana María Cordero Escobar | Validación |

*Internet de las Cosas · Facultad de Ingeniería · Universidad de La Sabana · 2026-2*
