# Grupo 4 (UVigo): Parada de autobús accesible

| | |
|---|---|
| **Nombre del grupo** | Grupo 4 (Grupos UVigo) |
| **Nombre de la solución IoT** | Parada de autobús accesible |

## Miembros del grupo y roles

| Miembro | Rol |
|---|---|
| Pablo Germán Perera Mouron | CEO. Coordinación del proyecto |
| Mario Vila Comesaña | Arquitectura e integración de servicios |
| Manuel Diz Folgar | Desarrollo de software y hardware |

## Idea del proyecto

Una parada de autobús pensada para personas ciegas o en silla de ruedas. El usuario lleva un dispositivo pequeño en el bastón o en la silla, y la parada lo detecta, le dice por voz qué autobuses vienen y le deja elegir el suyo con un mando giratorio. El sistema avisa a ese autobús, que al llegar hace sonar un zumbador en la puerta o despliega la rampa, según la ayuda que necesite la persona.

## Sensores, actuadores y placas requeridos

Salen del kit Keyestudio 48 en 1, salvo el altavoz.

| Tipo | Componente | Dónde | Para qué |
|---|---|---|---|
| Sensor | Rotary encoder (kit 37) | Parada | El usuario recorre las líneas y pulsa para elegir |
| Sensor | Ultrasonidos HC-SR04 (kit 46) | Parada | Detecta cuándo un vehículo se detiene y cuándo se va |
| Sensor | Pulsador (kit 7) | Autobús | El conductor confirma que la persona ha subido |
| Actuador | LCD 0802 (kit 47) | Autobús | Muestra parada, línea y tipo de asistencia |
| Actuador | Zumbador activo (kit 5) | Autobús | Suena en la puerta para guiar al usuario con bastón |
| Actuador | Servo 9G (kit 45) | Autobús | Despliega y recoge la rampa |
| Actuador | Altavoz (externo) | Parada | Dice los autobuses y los avisos por voz |

Placas a las que se conectan:

| Placa | Cantidad | Dónde | Para qué |
|---|---|---|---|
| Raspberry Pi | 1 | Parada | Hace de gateway: lee el rotary encoder y el ultrasonidos, maneja el altavoz, recibe la baliza BLE del usuario y se comunica con la nube por MQTT |
| ESP32 | 1 | Autobús | Lee el pulsador y maneja el LCD, el zumbador y el servo. Se comunica con la nube por MQTT a través de Wi-Fi |
| ESP32 | 1 | Dispositivo del usuario (bastón o silla) | Emite una baliza BLE con el tipo de asistencia que necesita la persona |

## Práctica 1: arquitectura de Cloud Computing con Node-RED y MQTT

| Punto del ejercicio | Página |
|---|---|
| 1. Diseño de la arquitectura y descripción de las capas | [Diseño de la arquitectura](Diseño-de-la-arquitectura) |
| 2. Implementación: Node-RED, nodos IoT virtuales y MQTT | [Implementación de la arquitectura](Implementación-de-la-arquitectura) |
| 3. Dashboard con Dashboard 2.0 | [Dashboard](Dashboard) |
| 4. Integración de Open Weather Map | [Open Weather Map](Open-Weather-Map) |

### Cómo arrancarlo en GitHub Codespaces

1. En el repositorio, botón Code, pestaña Codespaces, Create codespace on main.
2. En el terminal del codespace:

```bash
npm install -g --unsafe-perm node-red
cd "1_flujos_node-red (Manuel)"
(cd datos_nodered && npm install)
node-red --userDir ./datos_nodered
```

3. En la pestaña Ports, abre en el navegador la dirección del puerto 1880. Es el editor de Node-RED.
4. Añade `/dashboard` al final de esa dirección para ver el dashboard. Desde él se hace toda la prueba con botones.

Los flujos están en `datos_nodered/flows.json` y los pasos de cada prueba en el `README.md` de esa carpeta.

![Dashboard con una solicitud de la línea C15 en curso](img/dashboard_ej3.png)

## Práctica 2: diseño e integración de los nodos IoT en la arquitectura de Cloud Computing basada en Node-RED

| Punto del ejercicio | Página |
|---|---|
| 1. Modelado de los nodos en Fritzing | [Diseño del hardware](hardware-fritzing) |
| 2. Construcción de los nodos IoT | [Construcción de los nodos](Construcción-de-los-nodos) |
| 3. Conexión de cada nodo con Node-RED a través de MQTT | [Conexión por MQTT](Conexión-por-MQTT) |
| 4. Control de los actuadores desde el dashboard | [Control de actuadores](Control-de-actuadores) |
| 5. Fotografías de los nodos y código fuente | [Fotografías y código](Fotografías-y-código) |

## Práctica 3: rediseño de la arquitectura para Edge Computing

| Punto del ejercicio | Página |
|---|---|
| 1. Despliegue de un Cloudlet con Node-RED y un broker MQTT | [Cloudlet](Cloudlet) |
| 2. Dashboard del Cloudlet para controlar los actuadores | [Dashboard del Cloudlet](Dashboard-del-Cloudlet) |

## Práctica 4: rediseño de la arquitectura para Fog Computing

| Punto del ejercicio | Página |
|---|---|
| 1. Despliegue del dispositivo Fog (Raspberry Pi) con Node-RED y Mosquitto | [Dispositivo Fog](Dispositivo-Fog) |
| 2. Dashboard del dispositivo Fog para controlar los actuadores | [Dashboard del Fog](Dashboard-del-Fog) |
| 3. Nodos IoT: primero el Fog y, si no responde, el Cloudlet | [Dispositivo Fog, punto 6](Dispositivo-Fog#6-los-nodos-iot-primero-el-fog-y-si-no-el-cloudlet) |
| Fog activo y Cloudlet en reserva, con los mismos flujos y Open Weather Map | [Dispositivo Fog, punto 4](Dispositivo-Fog#4-fog-activo-y-cloudlet-en-reserva) |
| Prueba: el Fog cae a mitad de una solicitud | [Dispositivo Fog, prueba 2](Dispositivo-Fog#prueba-2-el-fog-cae-a-mitad-de-una-solicitud) |
