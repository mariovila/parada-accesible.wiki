# Práctica 2, punto 3: conexión de los nodos con Node-RED por MQTT

Las dos ESP32-S3 se conectan por WiFi al broker público `test.mosquitto.org` (puerto 1883) con la librería PubSubClient, y publican y reciben en los **mismos topics que los nodos virtuales de la práctica 1**. Por eso la nube y el panel de Node-RED siguen funcionando sin cambios: no distinguen si al otro lado hay una pestaña de Node-RED o una placa.

Todos los topics llevan delante el prefijo `napiot26paradabus7k3/`.

## Cliente MQTT de las placas

- **Identificador único**: `napiot-P101-xxxxxx` y `napiot-AUT312-xxxxxx`, donde `xxxxxx` son los 3 últimos bytes de la MAC de la placa.
- **Última voluntad (LWT)**: al conectar, cada placa publica `online` retenido en su topic `conexion` y deja `offline` como última voluntad. Si la placa se apaga o pierde la WiFi, el broker publica `offline` y el dashboard lo muestra.
- **Reconexión**: si se cae la WiFi o el broker, la placa reintenta cada 3 s sin bloquear el resto del programa.
- **Mensajes en JSON** con ArduinoJson. Todo lo que entra y sale se ve también en el monitor serie, con `[MQTT >]` y `[MQTT <]`.

```cpp
bool conectarMqtt() {
  String lwt = base + "conexion";
  if (!mqtt.connect(clientId, nullptr, nullptr, lwt.c_str(), 1, true, "offline")) return false;
  mqtt.publish(lwt.c_str(), "online", true);
  mqtt.subscribe((base + "asistencia").c_str(), 1);
  mqtt.subscribe((base + "orden").c_str(), 1);
  mqtt.subscribe((base + "control").c_str(), 0);
  return true;
}
```

## Qué publica cada nodo

| Topic | Nodo | Cuándo | Payload |
|---|---|---|---|
| `parada/P101/telemetria` | Parada | Cada 5 s | `{ distancia_cm, vehiculo, usuario, solicitud, rssi, uptime_s }` |
| `parada/P101/deteccion` | Parada | Cuando un vehículo se detiene o se va | `{ estado: "detenido" o "libre", distancia_cm }` |
| `parada/P101/solicitud` | Parada | Cuando el usuario pulsa el mando | `{ solicitud, linea, asistencia }` |
| `parada/P101/altavoz` | Parada | Cada frase del altavoz | `{ texto }` |
| `parada/P101/conexion` | Parada | Al conectar y al caerse (LWT), retenido | `online` u `offline` |
| `autobus/AUT312/telemetria` | Autobús | Cada 5 s | `{ lcd: [línea 1, línea 2], zumbador, rampa_grados, en_servicio, solicitud, rssi, uptime_s }` |
| `autobus/AUT312/evento` | Autobús | Cuando el conductor confirma la recogida | `{ tipo: "recogido", solicitud }` |
| `autobus/AUT312/conexion` | Autobús | Al conectar y al caerse (LWT), retenido | `online` u `offline` |

`deteccion`, `solicitud` y `evento` son los de la práctica 1. `telemetria`, `altavoz` y `conexion` son nuevos.

## Qué recibe cada nodo

| Topic | Nodo | Quién lo publica | Para qué |
|---|---|---|---|
| `parada/P101/proximos` | Parada | Nube | Lista de próximos autobuses, que la parada dice por el altavoz |
| `parada/P101/aviso` | Parada | Nube | Solicitud asignada, autobús llegado o solicitud cerrada |
| `parada/P101/tiempo` | Parada | Node-RED (Open Weather Map), retenido | Frase de suelo mojado, o `null` |
| `parada/P101/control` | Parada | Dashboard | Control remoto del altavoz ([punto 4](Control-de-actuadores)) |
| `sim/ble/P101` | Parada | Pestaña Dispositivo D07 | Los 4 bytes de la baliza BLE del usuario |
| `autobus/AUT312/asistencia` | Autobús | Nube, retenido | Solicitud asignada: parada, línea y tipo de asistencia |
| `autobus/AUT312/orden` | Autobús | Nube | `guiar` (zumbador), `rampa` (servo) o `fin` |
| `autobus/AUT312/control` | Autobús | Dashboard | Control remoto del zumbador y de la rampa ([punto 4](Control-de-actuadores)) |

## Flujo de Node-RED

El Node-RED de la práctica 2 es el de la práctica 1 con una pestaña nueva, **ESP32 (P2)**. Las pestañas **Parada P101** y **Autobús AUT312** están desactivadas, porque esos dos nodos son ahora las placas: si siguieran activas habría dos paradas y dos autobuses respondiendo a los mismos topics.

En la pestaña ESP32 (P2), el nodo **Conectar y suscribir** se suscribe al arrancar a los 8 topics que publican las placas, y el nodo MQTT in **Datos de los ESP32** entrega cada mensaje a dos sitios:

- al nodo **Debug «Datos de los ESP32»**, que los muestra en el panel de depuración;
- a la función **Estado de los ESP32**, que los reparte a los textos del dashboard (conexión, ultrasonidos, usuario, altavoz, pantalla y actuadores).

```js
// Nodo "Conectar y suscribir"
const P = env.get("TOPIC_PREFIX");
const PA = `${P}/parada/${env.get("PARADA_ID")}/`;
const BU = `${P}/autobus/${env.get("BUS_ID")}/`;
const temas = [
    PA + "telemetria", PA + "conexion", PA + "deteccion", PA + "solicitud", PA + "altavoz",
    BU + "telemetria", BU + "conexion", BU + "evento"
];
node.send({ action: "subscribe", topic: temas.map(t => ({ topic: t, qos: 1 })) });
```

## Datos en el Debug

En la captura se ve el flujo, con las pestañas virtuales desactivadas y el MQTT in conectado con 8 suscripciones, y a la derecha el panel de depuración con la telemetría que llega de las dos placas: la del autobús (`lcd`, `zumbador`, `rampa_grados`, `en_servicio`, `solicitud`) y la de la parada (`distancia_cm: 391.9`, `vehiculo`, `usuario`, `solicitud`, `rssi: -44`).

![Pestaña ESP32 (P2) de Node-RED con los datos de las dos placas en el panel de depuración](img/p2/debug_esp32.png)

Los flujos están en [`node-red/datos_nodered/flows.json`](https://github.com/mariovila/parada-accesible/blob/main/P2_ESP32%20%28Mario%20y%20Manuel%29/node-red/datos_nodered/flows.json). La pestaña sola, para importarla en otro Node-RED, está en [`node-red/flujo_esp32_p2.json`](https://github.com/mariovila/parada-accesible/blob/main/P2_ESP32%20%28Mario%20y%20Manuel%29/node-red/flujo_esp32_p2.json).
