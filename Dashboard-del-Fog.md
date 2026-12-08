# Práctica 4, punto 2: dashboard del dispositivo Fog para controlar los actuadores

El Node-RED de la Raspberry Pi sirve su propio dashboard (Dashboard 2.0) en `http://parada-accesible.local:1880/dashboard/parada`. Es el mismo dashboard de la práctica 3, con los grupos de las placas reales y un grupo nuevo, **Fog y Cloudlet**.

Desde él se controlan los actuadores de los nodos IoT sin pasar por el Cloudlet ni por Internet. La orden va del navegador al Node-RED de la Raspberry, de ahí a su broker y del broker a la placa. Si alguna placa está en ese momento en el Cloudlet, porque la Raspberry estuvo caída, la orden le llega igual a través del [puente MQTT](Dispositivo-Fog#puente-con-el-cloudlet).

![Parte de arriba del dashboard de la Raspberry: Fog y Cloudlet, operador de pruebas, simulación y estado de la parada](img/p4/fog_dashboard_arriba.png)

## Controles

Grupo **Control de actuadores**:

| Control                                  | Actuador              | Placa          | Mensaje MQTT                                                           |
|------------------------------------------|-----------------------|----------------|------------------------------------------------------------------------|
| Interruptor **Zumbador del autobús**     | Zumbador de la puerta | Autobús AUT312 | `autobus/AUT312/control` con `{ "accion": "zumbador", "valor": true }` |
| Interruptor **Rampa del autobús bajada** | Servo de la rampa     | Autobús AUT312 | `autobus/AUT312/control` con `{ "accion": "rampa", "valor": true }`    |
| Cuadro de texto **Altavoz de la parada** | Altavoz               | Parada P101    | `parada/P101/control` con `{ "accion": "decir", "texto": "..." }`      |

Los mensajes y el código de las placas son los de la práctica 2, explicados en [Control de actuadores](Control-de-actuadores). Lo que cambia es dónde corre Node-RED y a qué broker publica: el nodo MQTT out **MQTT hacia los ESP32** publica en el broker de la Raspberry (`localhost:1883`).

Estos controles no pasan por el filtro del [Node-RED activo](Dispositivo-Fog#4-fog-activo-y-cloudlet-en-reserva): son órdenes de una persona, así que funcionan desde el dashboard de la Raspberry y desde el del portátil.

Los demás grupos muestran lo que las placas dicen que han hecho, no lo que se les ha mandado:

| Grupo                           | Qué muestra                                                                                                  |
|---------------------------------|--------------------------------------------------------------------------------------------------------------|
| **Fog y Cloudlet**              | Si este Node-RED es el activo o está en reserva, y cómo ve al Fog                                            |
| **Nodo Parada P101 (ESP32-S3)** | Conexión y a qué broker está conectada, medida del ultrasonidos, usuario y última frase del altavoz          |
| **Nodo Autobús AUT312 (ESP32)** | Conexión y a qué broker está conectada, las dos líneas de la pantalla y el estado del zumbador y de la rampa |

La conexión sale del campo `broker` de la telemetría: `conectado vía Fog (Raspberry Pi)` o `conectado vía Cloudlet (portátil)`.

## Prueba

Con las dos placas conectadas a la Raspberry y en reposo:

![Grupos de las dos placas y del control de actuadores, con las placas conectadas a la Raspberry y en reposo](img/p4/fog_dashboard_reposo.png)

Se activan los dos interruptores y se escribe una frase para el altavoz. El autobús hace sonar el zumbador y baja la rampa, y la parada dice la frase. El dashboard lo refleja con lo que publican las propias placas: `zumbador SONANDO | rampa 90 grados` y la frase en **Altavoz**.

![El zumbador sonando, la rampa bajada y la frase dicha por el altavoz de la parada](img/p4/fog_dashboard_control.png)

Los mensajes de esa prueba, vistos en el broker de la Raspberry, son las órdenes del dashboard y la frase que publica la parada al decirla:

    $ mosquitto_sub -h parada-accesible.local -v -t 'napiot26paradabus7k3/+/+/control' -t 'napiot26paradabus7k3/parada/P101/altavoz'
    napiot26paradabus7k3/autobus/AUT312/control {"accion":"zumbador","valor":true}
    napiot26paradabus7k3/autobus/AUT312/control {"accion":"rampa","valor":true}
    napiot26paradabus7k3/parada/P101/control {"accion":"decir","texto":"Hola desde el dashboard del dispositivo Fog"}
    napiot26paradabus7k3/parada/P101/altavoz {"texto":"Hola desde el dashboard del dispositivo Fog"}
    napiot26paradabus7k3/autobus/AUT312/control {"accion":"zumbador","valor":false}
    napiot26paradabus7k3/autobus/AUT312/control {"accion":"rampa","valor":false}

## Código fuente

| Qué                                                                   | Fichero                                                                                                                                                                                   |
|-----------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Configuración del broker y del puente                                 | [`mosquitto/`](https://github.com/mariovila/parada-accesible/tree/main/P4_Fog%20(Manuel,%20Pablo%20y%20Mario)/mosquitto)                                                                  |
| Flujos y dashboard de Node-RED, los mismos en el Fog y en el Cloudlet | [`node-red/datos_nodered/flows.json`](https://github.com/mariovila/parada-accesible/blob/main/P4_Fog%20(Manuel,%20Pablo%20y%20Mario)/node-red/datos_nodered/flows.json)                   |
| Generador de los flujos a partir de los de la práctica 3              | [`node-red/generador/`](https://github.com/mariovila/parada-accesible/tree/main/P4_Fog%20(Manuel,%20Pablo%20y%20Mario)/node-red/generador)                                                |
| Firmware del nodo Parada                                              | [`firmware/parada_P101/parada_P101.ino`](https://github.com/mariovila/parada-accesible/blob/main/P4_Fog%20(Manuel,%20Pablo%20y%20Mario)/firmware/parada_P101/parada_P101.ino)             |
| Firmware del nodo Autobús                                             | [`firmware/autobus_AUT312/autobus_AUT312.ino`](https://github.com/mariovila/parada-accesible/blob/main/P4_Fog%20(Manuel,%20Pablo%20y%20Mario)/firmware/autobus_AUT312/autobus_AUT312.ino) |
| Puesta en marcha paso a paso                                          | [`README.md`](https://github.com/mariovila/parada-accesible/blob/main/P4_Fog%20(Manuel,%20Pablo%20y%20Mario)/README.md)                                                                   |
