# Práctica 2, punto 2: construcción de los nodos IoT

Los nodos de la parada y del autobús, que en la práctica 1 eran pestañas de Node-RED, se ejecutan ahora en **dos placas ESP32-S3 reales**, conectadas por WiFi al broker MQTT. El código está en la carpeta [`P2_ESP32 (Mario y Manuel)`](https://github.com/mariovila/parada-accesible/tree/main/P2_ESP32%20%28Mario%20y%20Manuel%29) del repositorio.

| Nodo | Placa | Sketch | Quién |
|---|---|---|---|
| Parada P101 | ESP32-S3 | [`parada_P101.ino`](https://github.com/mariovila/parada-accesible/blob/main/P2_ESP32%20%28Mario%20y%20Manuel%29/parada_P101/parada_P101.ino) | Mario |
| Autobús AUT312 | ESP32-S3 | [`autobus_AUT312.ino`](https://github.com/mariovila/parada-accesible/blob/main/P2_ESP32%20%28Mario%20y%20Manuel%29/autobus_AUT312/autobus_AUT312.ino) | Manuel |
| Dispositivo del usuario D07 (baliza BLE) | Sigue virtual, en Node-RED | Pestaña Dispositivo D07 | |

## Sensores emulados y actuadores con señal real

No recibimos los sensores del material solicitado, así que **cada ESP32 emula los suyos**. Los datos los genera el firmware con el mismo comportamiento que tendría el sensor, y las acciones de las personas (girar el mando, pulsar, que llegue un autobús) se dan desde el monitor serie. El resto del nodo es real: la conexión WiFi, el cliente MQTT, la lógica y los mensajes son los definitivos, de modo que al conectar los sensores solo hay que cambiar la función que hoy devuelve el dato emulado por la lectura del pin.

Los actuadores sí están implementados sobre los pines: el firmware saca la señal real (tono en el altavoz y en el zumbador, PWM de 50 Hz en el servo) y además escribe su estado en el monitor serie.

### Nodo Parada P101

| Elemento | Tipo | Cómo está hecho |
|---|---|---|
| Ultrasonidos HC-SR04 | Sensor emulado | Una medida cada 0,5 s. Calzada libre: unos 395 cm con ruido. Autobús detenido: entre 50 y 85 cm, distinto cada vez. De vez en cuando pasa un peatón (menos de 1 s) y 1 de cada 60 medidas pierde el eco y da 400 cm. El autobús llega o se va escribiendo `v` |
| Filtro de detección | Lógica real | Por debajo de 150 cm durante 1 s seguido se publica `detenido`; al volver a quedar libre, `libre`. Los peatones y los ecos perdidos no pasan el filtro |
| Rotary encoder | Sensor emulado | Se gira con `+` y `-` y se pulsa con `p` |
| Baliza BLE del usuario | Emulada en Node-RED | La pestaña Dispositivo D07 publica en `sim/ble/P101` los mismos 4 bytes del anuncio BLE real (versión, tipo de asistencia e identificador). La parada los valida igual |
| Altavoz | Actuador | Pitido de 880 Hz en su pin antes de cada frase. La frase sale por el monitor serie y se publica en `parada/P101/altavoz` |
| LED de la placa | Actuador | Indica el estado: hablando, autobús detenido, usuario presente, reposo o sin conexión |

### Nodo Autobús AUT312

| Elemento | Tipo | Cómo está hecho |
|---|---|---|
| Pulsador del conductor | Sensor emulado | `p` en el monitor serie, cuando la persona ha subido |
| Zumbador | Actuador | Pitidos intermitentes de 2,3 kHz en su pin (0,4 s sí y 0,4 s no) |
| Servo de la rampa | Actuador | PWM de 50 Hz en su pin. La rampa baja y sube poco a poco: 90 grados en 3 s |
| Pantalla | Actuador | Sus dos líneas de 8 caracteres se escriben en el monitor serie, por ejemplo `[P101 C15][VISUAL  ]` |
| LED de la placa | Actuador | Indica el estado: asignación, zumbador sonando, rampa bajada, reposo o sin conexión |

## Pines

El [diseño en Fritzing](hardware-fritzing) está hecho para la FireBeetle 2 ESP32-E. Las placas que tenemos son ESP32-S3, donde no existen los GPIO 22 a 25 y el 26 y el 27 los usa la memoria flash, así que los pines cambian:

| Nodo | Componente | ESP32-S3 | Fritzing (FireBeetle 2 ESP32-E) |
|---|---|---|---|
| Parada | Encoder, canal A | GPIO4 | GPIO14 |
| Parada | Encoder, canal B | GPIO5 | GPIO13 |
| Parada | Pulsador de confirmar | GPIO6 | GPIO25 |
| Parada | HC-SR04 Trig | GPIO7 | GPIO17 |
| Parada | HC-SR04 Echo (con divisor de tensión) | GPIO15 | GPIO16 |
| Parada | Altavoz (base del transistor, con 1 kΩ) | GPIO16 | GPIO26 |
| Autobús | Pulsador del conductor | GPIO4 | GPIO4 |
| Autobús | Zumbador | GPIO5 | GPIO25 |
| Autobús | Servo (señal; alimentación a 5 V) | GPIO6 | GPIO15 |
| Autobús | Pantalla I2C, SDA y SCL | GPIO8 y GPIO9 | GPIO21 y GPIO22 |
| Los dos | LED de la placa | GPIO48 o GPIO38 (RGB) y GPIO21 (verde) | |

De momento el firmware usa los pines de los actuadores y el LED. Los de los sensores quedan reservados.

## LED de estado

El firmware escribe a la vez en el LED RGB y en el LED verde, porque según el modelo de ESP32-S3 la placa trae uno u otro.

| Nodo | Estado | LED RGB | LED verde (GPIO21) |
|---|---|---|---|
| Parada | El altavoz está hablando | Blanco | Parpadeo rápido |
| Parada | Autobús detenido | Azul | Parpadeo lento |
| Parada | Usuario presente | Verde | Fijo |
| Autobús | Zumbador sonando | Azul intermitente | Parpadeo rápido |
| Autobús | Rampa bajada | Verde | Fijo |
| Autobús | Tiene una solicitud asignada | Amarillo | Parpadeo lento |
| Los dos | Reposo | Cian tenue | Apagado |
| Los dos | Sin WiFi o sin broker | Rojo | Parpadeo muy rápido |

## Manejo desde el monitor serie

A 115200 baudios. Cada línea lleva delante `[PARADA]` o `[AUTOBUS]`, para distinguir las dos placas cuando se ven los dos monitores a la vez.

| Placa | Comando | Qué hace |
|---|---|---|
| Parada | `+` y `-` | Gira el mando |
| Parada | `p` | Pulsa el mando |
| Parada | `v` | Un autobús se detiene delante, o se va |
| Autobús | `p` | Pulsa el botón del conductor |
| Autobús | `z` | Zumbador sí o no |
| Autobús | `r` | Rampa abajo o arriba |
| Las dos | `e` | Muestra el estado |
| Las dos | `h` | Ayuda |

## Cómo cargar el código

1. En Arduino IDE, instala el paquete **esp32 de Espressif** (Boards Manager) y las librerías **PubSubClient** (Nick O'Leary) y **ArduinoJson** (Benoit Blanchon, versión 7).
2. En la carpeta del sketch, copia `secretos.h.ejemplo` como `secretos.h` y pon el nombre y la contraseña de la WiFi (de 2,4 GHz). Ese fichero no se sube al repositorio.
3. Elige la placa **ESP32S3 Dev Module** y pon **USB CDC On Boot: Enabled** en el menú Tools.
4. Sube el sketch y abre el monitor serie. Debe salir `WiFi conectada` y `Conectando al broker... conectado`.

Los pasos completos y las pruebas con una o dos placas están en el [`README.md`](https://github.com/mariovila/parada-accesible/blob/main/P2_ESP32%20%28Mario%20y%20Manuel%29/README.md) de la carpeta.

Los nodos construidos se ven en el vídeo de la demostración, en [Fotografías y código](Fotografías-y-código).
