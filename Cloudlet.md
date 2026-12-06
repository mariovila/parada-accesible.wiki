# Práctica 3, punto 1: despliegue del Cloudlet

En las prácticas anteriores el sistema dependía de la nube: el broker MQTT era el público `test.mosquitto.org` y Node-RED corría en GitHub Codespaces. En esta práctica los dos servicios pasan a un **portátil de la red local, que hace de Cloudlet**, y los nodos IoT se conectan a él. Es el paso del Cloud Computing al Edge Computing.

Todo está en la carpeta [`P3_Cloudlet (Manuel, Pablo y Mario)`](https://github.com/mariovila/parada-accesible/tree/main/P3_Cloudlet%20%28Manuel%2C%20Pablo%20y%20Mario%29) del repositorio.

## Arquitectura

```mermaid
flowchart TB
    subgraph nube["Cloud (ya no hace falta para funcionar)"]
        owm["Open Weather Map"]
    end
    subgraph edge["Capa de Edge Computing: red WiFi local"]
        subgraph cloudlet["Cloudlet (portátil)"]
            mosq["Mosquitto, puerto 1883"]
            nr["Node-RED: lógica y dashboard"]
            nr <--> mosq
        end
        router["Punto de acceso WiFi"]
    end
    subgraph nodos["Capa de dispositivos IoT"]
        parada["Parada P101 (ESP32-S3)"]
        bus["Autobús AUT312 (ESP32-S3)"]
    end
    parada <-- MQTT --> router
    bus <-- MQTT --> router
    router <--> mosq
    nr -. "aviso de suelo mojado (opcional)" .-> owm
```

| | Prácticas 1 y 2 (Cloud) | Práctica 3 (Edge) |
|---|---|---|
| Broker MQTT | `test.mosquitto.org`, público y en Internet | Mosquitto en el portátil, privado y en la red local |
| Node-RED | GitHub Codespaces | En el portátil |
| Los nodos se conectan a | Un nombre de Internet | La IP del portátil en la WiFi |
| Si se cae Internet | El sistema deja de funcionar | Sigue funcionando; solo se pierde el aviso de Open Weather Map |
| Los mensajes | Los ve cualquiera que conozca el prefijo de los topics | No salen de la red local |

Los topics, los mensajes y los flujos son los mismos de la práctica 2. Solo cambia a dónde se conecta cada parte.

## 1. Broker MQTT en el Cloudlet

Mosquitto 2.0.18, instalado con `sudo apt install -y mosquitto mosquitto-clients`. Por defecto solo acepta conexiones del propio equipo, así que se arranca con un fichero de configuración que abre el puerto a la red, [`mosquitto/mosquitto.conf`](https://github.com/mariovila/parada-accesible/blob/main/P3_Cloudlet%20%28Manuel%2C%20Pablo%20y%20Mario%29/mosquitto/mosquitto.conf):

```
listener 1883
allow_anonymous true
```

```bash
sudo systemctl stop mosquitto                # libera el puerto si el servicio estaba activo
mosquitto -c mosquitto/mosquitto.conf -v
```

Comprobación con los clientes de Mosquitto, en dos terminales:

```bash
mosquitto_sub -t "test/topic" -v
mosquitto_pub -t "test/topic" -m "Hola MQTT"
```

### El Cloudlet es Windows 10 con WSL2

Mosquitto y Node-RED corren en Ubuntu dentro de WSL2, que tiene una red interna (`172.21.x.x`) que no se ve desde la WiFi. Para que las placas lleguen al broker hay que reenviar el puerto 1883 de Windows a WSL y abrirlo en el cortafuegos, desde PowerShell como administrador:

```powershell
$ipWsl = (wsl hostname -I).Trim().Split(" ")[0]
netsh interface portproxy add v4tov4 listenport=1883 listenaddress=0.0.0.0 connectport=1883 connectaddress=$ipWsl
New-NetFirewallRule -DisplayName "MQTT Cloudlet 1883" -Direction Inbound -Protocol TCP -LocalPort 1883 -Action Allow
```

## 2. Node-RED en el Cloudlet

Node-RED 5.0.10 instalado en local con `npm install -g --unsafe-perm node-red`. Se arranca con los flujos del proyecto:

```bash
cd node-red
(cd datos_nodered && npm install)
node-red --userDir ./datos_nodered
```

Los flujos son los de la práctica 2. El broker es una variable de entorno de los flujos, `MQTT_BROKER`, y lo único que cambia es su valor: de `test.mosquitto.org` a `localhost`. Al arrancar, la consola de Node-RED muestra sus cuatro clientes conectados al broker local:

```
[info] [mqtt-broker:MQTT nube] Connected to broker: mqtt://localhost:1883
[info] [mqtt-broker:Aire BLE simulado] Connected to broker: mqtt://localhost:1883
[info] [mqtt-broker:MQTT panel] Connected to broker: mqtt://localhost:1883
[info] [mqtt-broker:MQTT ESP32] Connected to broker: mqtt://localhost:1883
```

## 3. Los nodos IoT se conectan al Cloudlet

En el firmware de las dos placas ([`firmware/`](https://github.com/mariovila/parada-accesible/tree/main/P3_Cloudlet%20%28Manuel%2C%20Pablo%20y%20Mario%29/firmware)) el broker deja de ser un nombre fijo y pasa a ser la IP del Cloudlet, que va en `secretos.h` junto a la WiFi, porque depende de la red:

```cpp
// secretos.h (no se sube al repositorio)
#define WIFI_SSID     "..."
#define WIFI_PASSWORD "..."
#define CLOUDLET_IP   "10.10.99.198"   // IP del portátil en esa WiFi
```

```cpp
const char* MQTT_BROKER = CLOUDLET_IP;   // antes: "test.mosquitto.org"
```

Al conectar la placa del autobús, su monitor serie muestra:

```
[AUTOBUS] === Nodo Autobús AUT312 (ESP32-S3) ===
[AUTOBUS] Conectando a la WiFi ATRG-MOB....
[AUTOBUS] WiFi conectada. IP: 10.10.99.174
[AUTOBUS] Conectando al broker 10.10.99.198 como napiot-AUT312-188534... conectado
```

### Un fallo que apareció al quitar el monitor serie

Con la placa alimentada pero sin el monitor serie abierto, el nodo se quedaba casi parado: una telemetría cada 20 s en vez de cada 5 s, y sin atender órdenes. La causa es que en la ESP32-S3 cada escritura por el puerto USB espera a que alguien la lea. Se arregla con una línea en `setup()`, y un nodo desplegado ya no depende de tener un ordenador escuchando:

```cpp
Serial.begin(115200);
Serial.setTxTimeoutMs(0);
```

## 4. Datos de los nodos en el Cloudlet

Un cliente suscrito al broker local ve lo que publica la placa: su estado de conexión (retenido, con última voluntad) y la telemetría cada 5 s.

```
$ mosquitto_sub -h localhost -t 'napiot26paradabus7k3/#' -v
napiot26paradabus7k3/autobus/AUT312/conexion online
napiot26paradabus7k3/autobus/AUT312/telemetria {"lcd":["",""],"zumbador":false,"rampa_grados":0,"en_servicio":false,"solicitud":null,"rssi":-45,"uptime_s":35}
napiot26paradabus7k3/autobus/AUT312/telemetria {"lcd":["",""],"zumbador":false,"rampa_grados":0,"en_servicio":false,"solicitud":null,"rssi":-46,"uptime_s":40}
```

En el Node-RED del Cloudlet, la pestaña **ESP32 (P2)** recoge esos mismos datos con el nodo MQTT in **Datos de los ESP32** (conectado al broker local, 8 suscripciones) y los muestra en el panel de depuración:

![Node-RED del Cloudlet con los datos del nodo Autobús en el panel de depuración](img/p3/cloudlet_debug.png)

Las pruebas de esta página están hechas con el nodo Autobús AUT312. El nodo Parada P101 lleva el mismo cambio en su firmware.

El control de los actuadores desde el dashboard del Cloudlet está en [Dashboard del Cloudlet](Dashboard-del-Cloudlet).
