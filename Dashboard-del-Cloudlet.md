# Práctica 3, punto 2: dashboard del Cloudlet para controlar los actuadores

El Node-RED del Cloudlet sirve su propio dashboard (Dashboard 2.0) en `http://<IP del portátil>:1880/dashboard`. Desde él se controlan los actuadores de los nodos IoT sin pasar por Internet: la orden va del navegador a Node-RED, de Node-RED al broker Mosquitto del mismo portátil, y del broker a la placa por la WiFi local.

## Controles

Grupo **Control de actuadores (ESP32-S3)**:

| Control | Actuador | Placa | Mensaje MQTT |
|---|---|---|---|
| Interruptor **Zumbador del autobús** | Zumbador de la puerta | Autobús AUT312 | `autobus/AUT312/control` con `{ "accion": "zumbador", "valor": true }` |
| Interruptor **Rampa del autobús bajada** | Servo de la rampa | Autobús AUT312 | `autobus/AUT312/control` con `{ "accion": "rampa", "valor": true }` |
| Cuadro de texto **Altavoz de la parada** | Altavoz | Parada P101 | `parada/P101/control` con `{ "accion": "decir", "texto": "..." }` |

Los flujos y el código de las placas son los de la práctica 2, explicados en [Control de actuadores](Control-de-actuadores). Aquí cambia por dónde viajan los mensajes: el nodo MQTT out **MQTT hacia los ESP32** publica ahora en el broker del Cloudlet (`localhost:1883`).

## Prueba

Con el nodo Autobús conectado al Cloudlet y en reposo, el dashboard muestra su estado real, que llega por la telemetría:

![Dashboard del Cloudlet con el nodo Autobús conectado y en reposo](img/p3/cloudlet_dashboard_reposo.png)

Al activar los dos interruptores, la placa hace sonar el zumbador y baja la rampa, y el dashboard lo refleja con lo que la propia placa publica (`zumbador SONANDO`, `rampa 90 grados`):

![Dashboard del Cloudlet con el zumbador sonando y la rampa bajada](img/p3/cloudlet_dashboard_control.png)

El monitor serie de la placa durante esa prueba, con las órdenes que le llegan del dashboard y lo que hace con cada una:

```
[AUTOBUS]   [MQTT <] napiot26paradabus7k3/autobus/AUT312/control {"accion":"rampa","valor":true}
[AUTOBUS] [DASHBOARD] rampa: sí
[AUTOBUS] [SERVO] bajando la rampa (hacia 90 grados)
[AUTOBUS]   [MQTT <] napiot26paradabus7k3/autobus/AUT312/control {"accion":"zumbador","valor":true}
[AUTOBUS] [DASHBOARD] zumbador: sí
[AUTOBUS] [ZUMBADOR] SONANDO
[AUTOBUS] [SERVO] 90 grados, rampa desplegada
[AUTOBUS]   [MQTT <] napiot26paradabus7k3/autobus/AUT312/control {"accion":"zumbador","valor":false}
[AUTOBUS] [DASHBOARD] zumbador: no
[AUTOBUS] [ZUMBADOR] apagado
[AUTOBUS]   [MQTT <] napiot26paradabus7k3/autobus/AUT312/control {"accion":"rampa","valor":false}
[AUTOBUS] [DASHBOARD] rampa: no
[AUTOBUS] [SERVO] subiendo la rampa (hacia 0 grados)
[AUTOBUS] [SERVO] 0 grados, rampa recogida
```

Y los mismos mensajes vistos en el broker del Cloudlet: la orden del dashboard y, en la siguiente telemetría, el estado nuevo de los actuadores.

```
napiot26paradabus7k3/autobus/AUT312/control {"accion":"rampa","valor":true}
napiot26paradabus7k3/autobus/AUT312/control {"accion":"zumbador","valor":true}
napiot26paradabus7k3/autobus/AUT312/telemetria {"lcd":["",""],"zumbador":true,"rampa_grados":90,"en_servicio":false,"solicitud":null,"rssi":-47,"uptime_s":50}
```

## Código fuente

| Qué | Fichero |
|---|---|
| Configuración del broker | [`mosquitto/mosquitto.conf`](https://github.com/mariovila/parada-accesible/blob/main/P3_Cloudlet%20%28Manuel%2C%20Pablo%20y%20Mario%29/mosquitto/mosquitto.conf) |
| Flujos y dashboard de Node-RED | [`node-red/datos_nodered/flows.json`](https://github.com/mariovila/parada-accesible/blob/main/P3_Cloudlet%20%28Manuel%2C%20Pablo%20y%20Mario%29/node-red/datos_nodered/flows.json) |
| Firmware del nodo Autobús | [`firmware/autobus_AUT312/autobus_AUT312.ino`](https://github.com/mariovila/parada-accesible/blob/main/P3_Cloudlet%20%28Manuel%2C%20Pablo%20y%20Mario%29/firmware/autobus_AUT312/autobus_AUT312.ino) |
| Firmware del nodo Parada | [`firmware/parada_P101/parada_P101.ino`](https://github.com/mariovila/parada-accesible/blob/main/P3_Cloudlet%20%28Manuel%2C%20Pablo%20y%20Mario%29/firmware/parada_P101/parada_P101.ino) |
| Puesta en marcha paso a paso | [`README.md`](https://github.com/mariovila/parada-accesible/blob/main/P3_Cloudlet%20%28Manuel%2C%20Pablo%20y%20Mario%29/README.md) |
