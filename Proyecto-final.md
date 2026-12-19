# Proyecto final: parada accesible

La parada accesible ayuda a personas invidentes o en silla de ruedas a coger el autobús. La persona lleva una baliza BLE; la parada la detecta, le dice por voz qué autobuses llegan y, con un mando, la persona elige el suyo. El autobús llega avisado: suena el zumbador de la puerta o despliega la rampa. Si llueve, la parada avisa de que el suelo puede resbalar.

El código está en la carpeta [`Proyecto_Final`](https://github.com/mariovila/parada-accesible/tree/main/Proyecto_Final) del repositorio.

## Arquitectura

```mermaid
flowchart TB
    OWM[API de OpenWeather]
    subgraph Cloud["Cloud: GitHub Codespaces + test.mosquitto.org"]
        NC[Node-RED ROL=cloud] --- SQL[(SQLite)]
    end
    subgraph Cloudlet["Cloudlet: PC"]
        NL[Mosquitto + Node-RED ROL=cloudlet]
    end
    subgraph Fog["Fog: Raspberry Pi 5"]
        NF[Mosquitto + Node-RED ROL=fog]
    end
    OWM --> NC
    NF <-- puente MQTT --> NL
    NL <-- puente MQTT --> NC
    P[Parada P101<br/>Raspberry Pi 3] -- 1.ª opción --> NF
    A[Autobús AUT312<br/>FireBeetle 2 ESP32-S3] -- 1.ª opción --> NF
    B[Baliza del usuario<br/>ESP32 DevKit V1] -. BLE .-> P
```

| Capa | Máquina | Software | Papel |
|---|---|---|---|
| Fog | Raspberry Pi 5 (`raspberry-fog`) | Mosquitto y Node-RED | Broker y lógica principal |
| Cloudlet | PC | Mosquitto y Node-RED | Reserva del Fog |
| Cloud | GitHub Codespaces y `test.mosquitto.org` | Node-RED y SQLite | Último recurso, tiempo e histórico |

| Nodo | Placa | Sensores | Actuadores |
|---|---|---|---|
| Parada | Raspberry Pi 3 (`raspberry-parada`) | Encoder, ultrasonidos HC-SR04, escáner BLE | Altavoz |
| Autobús | FireBeetle 2 ESP32-S3 | Pulsador del conductor | LCD 0802A, zumbador, servo SG90 |
| Baliza | ESP32 DevKit V1 con 4 pilas AA | — | — |

## Relevo entre capas

- **Nodos.** Cada nodo se conecta por prioridad al Fog, al Cloudlet o a la Cloud. Las máquinas locales se buscan por mDNS, sin IP fijas. Si su broker cae, baja al siguiente; vuelve a subir cuando el puente de una capa superior publica `1` y, como respaldo, lo comprueba cada 60 s.
- **Puentes MQTT.** Fog ↔ Cloudlet ↔ Cloud, en cadena: los tres brokers se comportan como uno solo.
- **Node-RED.** Las tres capas ejecutan los mismos flujos, pero solo publica la activa. La activa manda un latido cada 2 s en `nube/activo`; una capa inferior toma el control si deja de oír a las superiores durante 5 s.
- **Estado compartido.** El escenario y las solicitudes viajan retenidos, así que el relevo continúa las solicitudes a medias.
- **Tiempo.** Solo la Cloud consulta OpenWeather. Lo publica retenido en `nube/tiempo` y baja por los puentes.

## Nodos

**Parada.** Programa en Python (`bleak`, `gpiozero`, `paho-mqtt`) que arranca como servicio. La voz es Piper, que funciona sin internet, con `espeak-ng` de reserva. Si deja de oír la baliza 30 s, la parada queda libre.

| Componente | Pin | GPIO | Pin físico |
|---|---|---|---|
| Encoder | CLK / DT / SW | 17 / 27 / 22 | 11 / 13 / 15 |
| HC-SR04 | TRIG / ECHO | 23 / 24 | 16 / 18 |
| Los dos | VCC / GND | 3V3 / GND | 1 / 6 |
| Altavoz | Clavija de 3,5 mm | Jack de la Pi | — |

**Autobús.** Las conexiones están en [Esquema de Conexiones nodo Autobús](Esquema-de-Conexiones-nodo-Autobus).

**Baliza.** Anuncio BLE cada 10 s, y duerme entre anuncios. Lleva datos de fabricante con id `0xFFFF` y 4 bytes: versión (1), tipo de ayuda (1 visual, 2 movilidad) e id de usuario (2 bytes).

## Topics

Todos empiezan por `napiot26paradabus7k3/`.

| Topic | Publica | Retenido | Campos |
|---|---|---|---|
| `parada/P101/deteccion` | Parada | No | `estado`, `distancia_cm` |
| `parada/P101/solicitud` | Parada | No | `solicitud`, `linea`, `asistencia` |
| `parada/P101/altavoz` | Parada | No | `texto` |
| `parada/P101/telemetria` | Parada | No | `distancia_cm`, `vehiculo`, `usuario`, `solicitud`, `broker`, `rssi`, `uptime_s` |
| `parada/P101/proximos` | Node-RED | Sí | `ts`, `buses` |
| `parada/P101/aviso` | Node-RED | No | `tipo`, `solicitud`, `linea` |
| `parada/P101/tiempo` | Node-RED | Sí | `aviso` |
| `parada/P101/control` | Dashboard | No | `accion`, `texto` |
| `autobus/AUT312/asistencia` | Node-RED | Sí | `solicitud`, `parada`, `linea`, `asistencia` |
| `autobus/AUT312/orden` | Node-RED | No | `tipo` (guiar, rampa o fin), `solicitud` |
| `autobus/AUT312/evento` | Autobús | No | `tipo` (recogido), `solicitud` |
| `autobus/AUT312/telemetria` | Autobús | No | `lcd`, `zumbador`, `rampa_grados`, `en_servicio`, `solicitud`, `broker`, `rssi`, `uptime_s` |
| `autobus/AUT312/control` | Dashboard | No | `accion`, `valor` |
| `sim/ble/P101` | Baliza simulada | No | Los 4 bytes de la baliza |
| `nube/escenario`, `nube/solicitudes` | Node-RED activo | Sí | Estado compartido |
| `nube/activo` | Node-RED activo | No | `fog`, `cloudlet` o `cloud` |
| `nube/tiempo` | Cloud | Sí | `estado`, `aviso`, `ts` |

Fuera del prefijo están los estados de los puentes, `napiot26fog/estado` y `napiot26cloudlet/estado`, retenidos: `1` conectado, `0` caído.

## Histórico y dashboards

La Cloud guarda en SQLite las solicitudes, los eventos del sistema y la telemetría (una fila por nodo y minuto). Hay una vista por público:

| Vista | Qué enseña |
|---|---|
| Administradores | Solicitudes por línea, parada, día y hora; reparto entre zumbador y rampa |
| Operarios | Estado de los nodos, caídas y relevos con su duración, despliegues de la rampa |
| Asociaciones | Solicitudes atendidas y fallidas, tiempo hasta subir, avisos de suelo resbaladizo |

## Escenarios probados

`pruebas/escenarios.py` provoca las caídas, hace un viaje completo en cada caso y comprueba el resultado.

| Escenario | Nodos en | Node-RED activo |
|---|---|---|
| Todo funciona | Fog | Fog |
| Cae el Fog | Cloudlet | Cloudlet |
| Caen el Fog y el Cloudlet | Cloud | Cloud |
| Cae solo el Cloudlet | Fog | Fog (la Cloud, aislada, se cree activa) |
| Vuelve el Fog | Fog | Fog |
| Vuelve el Cloudlet con el Fog caído | Cloudlet | Cloudlet |
| Caída a mitad de una solicitud | El siguiente nivel | El siguiente nivel, que la termina |
| Cloud parada | Fog | Fog |

## Limitaciones conocidas

- Si la Cloud queda aislada, no se guarda histórico, y al volver sus retenidos pueden pisar por un momento el estado del Fog.
- El histórico se pierde si se borra el codespace, y el codespace se para tras un rato sin uso.
- Si caen el Fog y el Cloudlet y no hay internet, no hay servicio.
- La parada atiende a un usuario cada vez.
