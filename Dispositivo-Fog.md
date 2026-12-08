# Práctica 4, punto 1: despliegue del dispositivo Fog

En la práctica 3 los nodos IoT se conectaban a un portátil de la red local, el **Cloudlet**. En esta práctica se añade una **Raspberry Pi** como **dispositivo Fog**, con su propio broker Mosquitto y su propio Node-RED. Los nodos se conectan primero a ella.

El Fog y el Cloudlet ejecutan **los mismos flujos**: lógica de las solicitudes, Open Weather Map, Debug y dashboard. Normalmente trabaja la Raspberry y el portátil está **en reserva**: si la Raspberry cae, el portátil sigue exactamente donde lo dejó, incluso a mitad de una solicitud.

Encaja con el diseño de la práctica 1, en el que la parada ya tenía una Raspberry Pi como gateway.

Todo está en la carpeta [`P4_Fog (Manuel, Pablo y Mario)`](https://github.com/mariovila/parada-accesible/tree/main/P4_Fog%20(Manuel,%20Pablo%20y%20Mario)) del repositorio.

## Arquitectura

```mermaid
flowchart LR
    subgraph nodos["Capa de dispositivos IoT"]
        parada["Parada P101<br>(ESP32-S3)"]
        bus["Autobús AUT312<br>(ESP32)"]
    end
    subgraph fog["Dispositivo Fog: Raspberry Pi (activo)"]
        mosqF["Mosquitto"] <--> nrF["Node-RED<br>ROL=fog"]
    end
    subgraph cloudlet["Cloudlet: portátil (en reserva)"]
        mosqC["Mosquitto"] <--> nrC["Node-RED<br>ROL=cloudlet"]
    end
    owm["Open Weather Map<br>(Cloud)"]
    parada & bus -- "1.º Fog" --> mosqF
    parada & bus -. "2.º Cloudlet, si el Fog no responde" .-> mosqC
    mosqF <== "puente MQTT" ==> mosqC
    nrF -- "suelo mojado" --> owm
    nrC -. "suelo mojado" .-> owm
```

|                          | Práctica 3 (Cloudlet)        | Práctica 4 (Fog)                                                                        |
|--------------------------|------------------------------|-----------------------------------------------------------------------------------------|
| Broker de los nodos      | El del portátil              | Primero el de la Raspberry; si no responde, el del portátil                             |
| Node-RED                 | En el portátil               | El mismo en los dos: el de la Raspberry activo y el del portátil en reserva             |
| Si se apaga el portátil  | El sistema deja de funcionar | No pasa nada: la Raspberry hace todo                                                    |
| Si se apaga la Raspberry | —                            | Las placas se pasan al portátil y su Node-RED toma el relevo, con la solicitud en curso |

## 1. La Raspberry Pi

La placa disponible es una **Raspberry Pi 3 Model B+** (1 GB de RAM) con Raspberry Pi OS de 64 bits, en vez de la Pi 5 del enunciado. Los pasos son los mismos.

|                  |                                                   |
|------------------|---------------------------------------------------|
| Nombre en la red | `parada-accesible.local` (mDNS, lo anuncia Avahi) |
| IP               | `172.21.144.56`, fija (ver abajo)                 |
| Acceso           | `ssh parada@parada-accesible.local`               |

**IP fija.** El enunciado deja suponer que la Raspberry tiene una IP fija. La WiFi es el punto de acceso de un móvil Android, que no permite reservar direcciones, así que la IP se fija en la propia Raspberry, en el perfil de esa WiFi:

```bash
sudo nmcli con mod "<nombre de la WiFi>" ipv4.method manual ipv4.addresses 172.21.144.56/24 \
     ipv4.gateway 172.21.144.254 ipv4.dns "172.21.144.254 1.1.1.1"
```

## 2. Broker MQTT en la Raspberry

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y mosquitto mosquitto-clients
sudo systemctl enable mosquitto
sudo systemctl start mosquitto
```

Como en el Cloudlet, Mosquitto 2 solo acepta por defecto conexiones del propio equipo. Se abre a la red con [`/etc/mosquitto/conf.d/fog.conf`](https://github.com/mariovila/parada-accesible/blob/main/P4_Fog%20(Manuel,%20Pablo%20y%20Mario)/mosquitto/fog.conf):

    listener 1883 0.0.0.0
    allow_anonymous true

Comprobación con los clientes de Mosquitto:

```bash
mosquitto_sub -t "test/topic" -v
mosquitto_pub -t "test/topic" -m "Ola MQTT"
```

### Puente con el Cloudlet

Los brokers de la Raspberry y del portátil son independientes: lo que se publica en uno no llega al otro. Si la parada acaba en la Raspberry y el autobús en el portátil, ningún Node-RED vería a las dos placas, aunque las dos digan «conectado».

Para que los dos brokers se comporten como uno, el de la Raspberry tiene un **puente** ([`puente-cloudlet.conf`](https://github.com/mariovila/parada-accesible/blob/main/P4_Fog%20(Manuel,%20Pablo%20y%20Mario)/mosquitto/puente-cloudlet.conf)). Se conecta al Mosquitto del portátil como un cliente más y reenvía los topics del proyecto en los dos sentidos:

    connection cloudlet
    address 172.21.144.48:1883
    remote_clientid fog-parada-accesible
    topic napiot26paradabus7k3/# both 1
    keepalive_interval 10

    notifications true
    notification_topic napiot26fog/estado

- `topic ... both`: todo lo que se publica en un broker llega al otro. Por eso los dos Node-RED ven los mismos mensajes, estén donde estén las placas.
- `notifications`: Mosquitto publica el estado del puente, retenido, en `napiot26fog/estado`: `1` al conectar y `0` al caer. El `0` lo publica el portátil como última voluntad si la Raspberry desaparece sin avisar. Lo usan las placas, para volver a la Raspberry en cuanto se levanta, y el Node-RED del portátil, para saber si le toca trabajar.

En el log del Mosquitto de la Raspberry se ve el puente al arrancar:

    Connecting bridge (step 1) cloudlet (172.21.144.48:1883)
    Connecting bridge (step 2) cloudlet (172.21.144.48:1883)

Y en el del portátil, el puente se conecta como un cliente más, que Mosquitto identifica como puente:

    New bridge connected from 172.21.144.56:51830 as fog-parada-accesible (p2, c1, k10).

## 3. Node-RED en la Raspberry

Instalado con el script oficial, que instala Node.js 22, Node-RED 5.0.10 y el servicio `nodered`:

```bash
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered) --confirm-install --confirm-pi
sudo systemctl enable --now nodered
```

El servicio arranca Node-RED con `node-red-pi`, que limita la memoria de Node.js, igual que el `node-red-pi --max-old-space-size=256` del enunciado. Además, al ser un servicio, Node-RED arranca solo al encender la Raspberry.

En `~/.node-red` van los mismos flujos, `package.json` y `settings.js` que en el portátil ([`P4_Fog (Manuel, Pablo y Mario)/node-red/datos_nodered`](https://github.com/mariovila/parada-accesible/tree/main/P4_Fog%20(Manuel,%20Pablo%20y%20Mario)/node-red/datos_nodered)). Lo único que cambia entre las dos máquinas son dos variables de entorno, que en la Raspberry van en `~/.node-red/environment` (fuera del repositorio):

    ROL=fog
    OPENWEATHER_API_KEY=<clave>

En el portátil se arranca igual que en la práctica 3, pero con esas variables:

```bash
ROL=cloudlet OPENWEATHER_API_KEY=<clave> node-red --userDir ./datos_nodered
```

## 4. Fog activo y Cloudlet en reserva

Gracias al puente, los dos Node-RED reciben los mismos mensajes y los procesan igual, así que tienen el mismo estado: escenario, solicitudes y próximos autobuses. Pero si los dos publicaran, la parada recibiría cada aviso dos veces. Por eso, antes de los nodos MQTT out de la lógica (pestaña **Nube**) y del aviso de Open Weather Map (pestaña **ESP32 (P2)**), hay un filtro, **¿Este Node-RED es el activo?**:

```js
if (global.get("activo") === false) return null;   // en reserva: procesa, pero no publica
return msg;
```

Quién es el activo lo decide la pestaña nueva **Fog y Cloudlet**:

![Pestaña Fog y Cloudlet en el editor de Node-RED de la Raspberry](img/p4/fog_editor_coordinacion.png)

| Node-RED                  | Es el activo cuando                                                                                                                                                                               |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Raspberry (`ROL=fog`)     | Está conectado a su broker                                                                                                                                                                        |
| Portátil (`ROL=cloudlet`) | Está conectado a su broker y no ve a la Raspberry trabajando: el puente está caído (`napiot26fog/estado` distinto de `1`) o no le llega el **latido** del Node-RED de la Raspberry desde hace 5 s |

Para que el relevo no pierda nada, hay cuatro mecanismos:

- **Latido.** El Node-RED de la Raspberry publica `fog` en `napiot26paradabus7k3/nube/activo` cada 2 s mientras está activo. El portátil no se pone en reserva cuando vuelve el broker de la Raspberry, sino cuando vuelve su Node-RED. Por eso no queda ningún momento sin nadie activo. Si se cae solo el Node-RED de la Raspberry, el portátil también toma el control a los 5 s.
- **El mismo escenario en los dos.** Al pulsar **Cargar E1** en cualquiera de los dos dashboards, el nodo **Horarios** publica el escenario, retenido y con la hora de carga, en `napiot26paradabus7k3/nube/escenario`. Los dos gestores lo cargan desde ahí con la misma hora de inicio y llevan el mismo reloj.
- **El mismo estado de las solicitudes.** El gestor publica, retenido, el estado de las solicitudes en `napiot26paradabus7k3/nube/solicitudes`, con la hora del último cambio. El otro Node-RED lo adopta solo si es más reciente que el suyo. Así, el que estuvo sin broker recupera lo que se perdió, y el broker de la Raspberry no puede colar un estado viejo que recupera de disco al volver.
- **Retenidos al día.** Al pasar a activo, el gestor vuelve a publicar los mensajes retenidos con su estado real: asignación de cada autobús, próximos autobuses y estado de las solicitudes.

**Open Weather Map** también está en los dos, cada uno con la clave de su entorno. Los dos consultan el tiempo, pero solo el activo manda a la parada el aviso de suelo mojado. Con la clave configurada, el Node-RED de la Raspberry publica `{"aviso":null}` en `parada/P101/tiempo`: no hay aviso, porque en Vigo el cielo está despejado.

El grupo **Fog y Cloudlet** del dashboard dice qué hace cada uno. A la izquierda, el de la Raspberry; a la derecha, el del portátil:

![Grupo Fog y Cloudlet: la Raspberry activa y el portátil en reserva](img/p4/rol_fog_cloudlet.png)

Los cambios de rol salen también en el log de cada Node-RED, con el Debug **Cambios de rol**:

    [debug:Cambios de rol] Cloudlet (portátil): ACTIVO, publica (Fog: caído o sin puente con el Cloudlet)
    [debug:Cambios de rol] Cloudlet (portátil): en reserva (Fog: levantado y trabajando (puente conectado, latido de su Node-RED))

Los flujos se generan a partir de los de la práctica 3 con [`generador/gen_p4.py`](https://github.com/mariovila/parada-accesible/blob/main/P4_Fog%20(Manuel,%20Pablo%20y%20Mario)/node-red/generador/gen_p4.py). El código del rol está en [`rol.js`](https://github.com/mariovila/parada-accesible/blob/main/P4_Fog%20(Manuel,%20Pablo%20y%20Mario)/node-red/generador/rol.js).

## 5. Datos de los nodos en el Debug

Este es el punto 1 del ejercicio. Con las dos placas conectadas a la Raspberry, el nodo Debug **Datos de los ESP32**, de la pestaña **ESP32 (P2)**, muestra la telemetría de la parada y del autobús cada 5 s. Su campo `broker: "fog"` indica que han entrado por el broker de la Raspberry:

![Node-RED de la Raspberry con la telemetría de las dos placas en el panel de depuración](img/p4/fog_debug.png)

El nodo Debug tiene activado también **System console**, así que los mismos datos salen en el log del servicio (`sudo journalctl -u nodered -f`):

    [info] [mqtt-broker:MQTT ESP32] Connected to broker: mqtt://localhost:1883
    [info] [debug:Datos de los ESP32]
    {
      distancia_cm: 394.2,
      vehiculo: false,
      usuario: null,
      solicitud: null,
      broker: 'fog',
      rssi: -42,
      uptime_s: 400
    }

Gracias al puente, esa misma telemetría llega también al broker del Cloudlet, aunque las placas estén conectadas a la Raspberry:

    $ mosquitto_sub -h localhost -t 'napiot26paradabus7k3/+/+/telemetria' -v      # en el portátil
    napiot26paradabus7k3/parada/P101/telemetria {"distancia_cm":393.7,...,"broker":"fog","rssi":-46,"uptime_s":25}
    napiot26paradabus7k3/autobus/AUT312/telemetria {"lcd":["",""],...,"broker":"fog","rssi":-25,"uptime_s":10}

## 6. Los nodos IoT: primero el Fog y, si no, el Cloudlet

Este es el punto 3 del ejercicio. El código está en [`P4_Fog (Manuel, Pablo y Mario)/firmware`](https://github.com/mariovila/parada-accesible/tree/main/P4_Fog%20(Manuel,%20Pablo%20y%20Mario)/firmware). Los dos sketches eligen el broker así:

1.  Buscan la Raspberry por su nombre mDNS (`parada-accesible`) y, si no contesta en 1 s, usan su IP fija.
2.  Si la Raspberry no acepta la conexión en 1,5 s, se conectan al Cloudlet.
3.  Si estando en la Raspberry pierden la conexión, se pasan al Cloudlet. Si el broker se para lo notan al momento; si la Raspberry se apaga de golpe, por el keepalive de 10 s.
4.  Estando en el Cloudlet, escuchan `napiot26fog/estado`. Cuando el puente publica `1`, **todas las placas vuelven a la Raspberry a la vez**. Por si el aviso no llegara, cada 60 s comprueban además si la Raspberry acepta conexiones.

```cpp
// secretos.h (no se sube al repositorio)
#define FOG_HOST      "parada-accesible"
#define FOG_IP        "172.21.144.56"
#define CLOUDLET_IP   "172.21.144.48"
```

```cpp
// Primero el Fog y, si no responde, el Cloudlet
bool conectarMqtt() {
  brokerActual = NINGUNO;
  if (conectarA(FOG, ipFog())) return true;
  IPAddress ipCloudlet;
  ipCloudlet.fromString(CLOUDLET_IP);
  if (conectarA(CLOUDLET, ipCloudlet)) {
    ultimaComprobacionFog = millis();
    return true;
  }
  return false;
}

// IP del dispositivo Fog: por su nombre mDNS y, si no contesta, la IP fija de secretos.h
IPAddress ipFog() {
  IPAddress ip = MDNS.queryHost(FOG_HOST, T_MDNS_MS);
  if (ip != IPAddress(0, 0, 0, 0)) return ip;
  ip.fromString(FOG_IP);
  return ip;
}
```

Al conectar al Cloudlet, la placa se suscribe al estado del puente. Cuando llega un `1`, comprueba que la Raspberry acepta conexiones y se cambia:

```cpp
if (cual == CLOUDLET) mqtt.subscribe(TOPIC_ESTADO_FOG, 1);   // "napiot26fog/estado"
```

La telemetría lleva un campo nuevo, `broker` (`"fog"` o `"cloudlet"`), que el dashboard muestra. El sketch del autobús compila además para la **ESP32 clásica**, con los pines del [diseño en Fritzing](hardware-fritzing).

### Prueba 1: caída y vuelta del Fog

Las dos placas se siguen a la vez en una terminal dividida en cuatro paneles:

- **Arriba a la izquierda:** monitor serie de la parada.
- **Abajo a la izquierda:** monitor serie del autobús.
- **Arriba a la derecha:** broker del Cloudlet, con la conexión de cada placa y el estado del Fog (`napiot26fog/estado`).
- **Abajo a la derecha:** los comandos de la prueba.

En los monitores serie, cada telemetría se resume en el broker al que la ha mandado la placa.

**1. Al empezar**, las dos placas están conectadas a la Raspberry (`broker = fog`) y el puente está activo (`napiot26fog/estado 1`):

![Las dos placas conectadas al Fog y el puente activo](img/p4/fog_prueba_1_inicio.png)

**2. Se para el broker de la Raspberry** (`sudo systemctl stop mosquitto`, a las 18:12:34). En ese mismo segundo:

- Las dos placas fallan al conectar con el Fog (`error -2`) y se conectan al Cloudlet.
- El Cloudlet publica `napiot26fog/estado 0`.
- La telemetría sigue llegando, ahora con `broker = cloudlet`.

![El Fog caído: las dos placas se pasan al Cloudlet en el mismo segundo](img/p4/fog_prueba_2_caido.png)

**3. Se vuelve a arrancar el broker de la Raspberry** (a las 18:12:53):

- Al segundo siguiente se reconecta el puente y el Cloudlet publica `napiot26fog/estado 1`.
- Las dos placas reciben el aviso a la vez (18:12:54), dejan el Cloudlet y se conectan al Fog (18:12:55).

![El Fog vuelve: las dos placas reciben el aviso del puente y vuelven a la vez](img/p4/fog_prueba_3_vuelta.png)

En el panel del Cloudlet aparecen varios `offline` seguidos de `online` al volver. Cada placa publica `offline` al dejar el Cloudlet, el puente sincroniza los mensajes retenidos al reconectarse y, por último, llega por el puente el `online` que publica cada placa al conectarse al Fog. El estado final de las dos es `online`.

| Paso                                                   | Tiempo                                                   |
|--------------------------------------------------------|----------------------------------------------------------|
| Del Fog al Cloudlet al parar el broker de la Raspberry | Inmediato                                                |
| Del Cloudlet al Fog al volver la Raspberry             | 1 s desde que arranca su broker, las dos placas a la vez |

### Prueba 2: el Fog cae a mitad de una solicitud

Esta prueba usa todo el sistema con las placas reales. Un usuario con bastón pide el C15 mientras trabaja la Raspberry. Antes de que llegue el autobús, se para el broker de la Raspberry. El portátil tiene que terminar la solicitud: avisar de la llegada, hacer sonar el zumbador del autobús y cerrarla.

La prueba la hace un script, cuyos pasos aparecen en el panel de abajo a la derecha:

- Pulsa los botones del dashboard de la Raspberry: **Cargar E1** y **Llega con bastón**.
- Manda a la parada las teclas del monitor serie: `+` gira el mando, `p` lo pulsa y `v` simula el autobús que llega o se va.
- Para y arranca el broker de la Raspberry.

Con el escenario E1 y el tiempo ×6, el C15 del AUT312 llega 40 s después de cargarlo.

**1. Solicitud atendida por la Raspberry** (18:50:37). La parada manda la solicitud `S-fcc3` y el Node-RED de la Raspberry la asigna. La parada dice «Línea C15 avisada» y el autobús muestra `[P101 C15][VISUAL]` en la pantalla. Las dos placas están en el Fog.

![La Raspberry asigna la solicitud del C15 al autobús AUT312](img/p4/e2e_1_solicitud_fog.png)

**2. Cae el Fog y llega el autobús** (18:50:43). Las dos placas se pasan al Cloudlet en 1 s, y el Node-RED del portátil pasa a activo. Como ya tenía la solicitud, vuelve a publicar la asignación del autobús (18:50:47). A las 18:51:04 el autobús se detiene ante la parada. El portátil comprueba que es el que tocaba y entonces:

- avisa a la parada, que dice «Su autobús de la línea C15 ha llegado»;
- manda la orden `guiar` al autobús, cuyo zumbador suena.

![Con el Fog caído, el Cloudlet atiende la llegada del autobús: aviso a la parada y zumbador](img/p4/e2e_2_llegada_cloudlet.png)

**3. El autobús se va** (18:51:11). El portátil cierra la solicitud: apaga el zumbador, borra la pantalla del autobús y avisa a la parada.

![El Cloudlet cierra la solicitud cuando el autobús se va](img/p4/e2e_3_cierre_cloudlet.png)

**4. Vuelve el Fog** (18:51:17). Las placas vuelven a la Raspberry (18:51:20). Su Node-RED adopta del portátil el estado de las solicitudes, en el que ya no queda ninguna activa, y pasa a activo. El portátil se pone en reserva 2 s después, al recibir el latido. El autobús recibe la asignación borrada, no la vieja que el broker de la Raspberry tenía guardada en disco.

![El Fog vuelve con el estado al día: el autobús sigue sin asignación](img/p4/e2e_4_vuelta_fog.png)

Así se vio en el log de los dos Node-RED:

| Hora     | Raspberry (`ROL=fog`)                                             | Portátil (`ROL=cloudlet`)                         |
|----------|-------------------------------------------------------------------|---------------------------------------------------|
| 18:50:37 | Activo: asigna `S-fcc3`                                           | En reserva: adopta el estado (1 solicitud activa) |
| 18:50:44 | Sin conexión con su broker                                        | **Activo**                                        |
| 18:50:46 |                                                                   | Retenidos reafirmados                             |
| 18:51:05 |                                                                   | Llegada: aviso a la parada y orden `guiar`        |
| 18:51:12 |                                                                   | Solicitud cerrada                                 |
| 18:51:20 | **Activo**: adopta el estado del portátil (0 solicitudes activas) |                                                   |
| 18:51:22 |                                                                   | En reserva (latido del Node-RED de la Raspberry)  |

El control de los actuadores desde el dashboard de la Raspberry está en [Dashboard del Fog](Dashboard-del-Fog).
