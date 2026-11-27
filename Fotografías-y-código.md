# Práctica 2, punto 5: nodos construidos y código fuente

## Los nodos construidos

Los dos nodos (las dos ESP32-S3 conectadas, con su monitor serie) y el dashboard de Node-RED controlándolos se ven en el vídeo de la demostración:

[Vídeo con las dos placas funcionando con Node-RED](https://universidadevigo-my.sharepoint.com/:v:/g/personal/mario_vila_alumnado_uvigo_gal/IQCfA4NhqTrMT7SevIVnwnITAU9W6mJ73DiS2GUrrnrh87g?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=HKYrTe)

## Código fuente

Todo está en la carpeta [`P2_ESP32 (Mario y Manuel)`](https://github.com/mariovila/parada-accesible/tree/main/P2_ESP32%20%28Mario%20y%20Manuel%29) del repositorio.

| Qué | Fichero | Puntos |
|---|---|---|
| Firmware del nodo Parada P101 | [`parada_P101/parada_P101.ino`](https://github.com/mariovila/parada-accesible/blob/main/P2_ESP32%20%28Mario%20y%20Manuel%29/parada_P101/parada_P101.ino) | 3 y 4 |
| Firmware del nodo Autobús AUT312 | [`autobus_AUT312/autobus_AUT312.ino`](https://github.com/mariovila/parada-accesible/blob/main/P2_ESP32%20%28Mario%20y%20Manuel%29/autobus_AUT312/autobus_AUT312.ino) | 3 y 4 |
| Node-RED completo de la práctica 2 | [`node-red/datos_nodered/flows.json`](https://github.com/mariovila/parada-accesible/blob/main/P2_ESP32%20%28Mario%20y%20Manuel%29/node-red/datos_nodered/flows.json) | 3 y 4 |
| Solo la pestaña ESP32 (P2), para importar | [`node-red/flujo_esp32_p2.json`](https://github.com/mariovila/parada-accesible/blob/main/P2_ESP32%20%28Mario%20y%20Manuel%29/node-red/flujo_esp32_p2.json) | 3 y 4 |
| Puesta en marcha y pruebas | [`README.md`](https://github.com/mariovila/parada-accesible/blob/main/P2_ESP32%20%28Mario%20y%20Manuel%29/README.md) | |
| Diseños de Fritzing | [`P2_Fritzing (Pablo)`](https://github.com/mariovila/parada-accesible/tree/main/P2_Fritzing%20%28Pablo%29) | 1 |

La WiFi de cada placa va en un fichero `secretos.h` que no se sube al repositorio. En la carpeta de cada sketch hay un `secretos.h.ejemplo` para copiarlo.
