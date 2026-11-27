# Práctica 2, punto 4: control de los actuadores desde el dashboard

Los tres actuadores del proyecto se controlan a distancia desde el dashboard de Node-RED, en el grupo **Control de actuadores (ESP32-S3)**:

| Control del dashboard | Actuador | Placa | Mensaje MQTT |
|---|---|---|---|
| Interruptor **Zumbador del autobús** | Zumbador de la puerta | Autobús AUT312 | `autobus/AUT312/control` con `{ "accion": "zumbador", "valor": true }` |
| Interruptor **Rampa del autobús bajada** | Servo de la rampa | Autobús AUT312 | `autobus/AUT312/control` con `{ "accion": "rampa", "valor": true }` |
| Cuadro de texto **Altavoz de la parada** | Altavoz | Parada P101 | `parada/P101/control` con `{ "accion": "decir", "texto": "..." }` |

## En Node-RED

Los tres controles van a la función **Control de actuadores**, que monta el topic y el payload, y de ahí al nodo MQTT out **MQTT hacia los ESP32** y a un Debug (**Órdenes del dashboard**).

```js
// Nodo "Control de actuadores". msg.topic dice qué actuador y msg.payload el valor.
const P = env.get("TOPIC_PREFIX");
if (msg.topic === "decir") {
    const texto = String(msg.payload || "").trim();
    if (!texto) return null;
    return { topic: `${P}/parada/${env.get("PARADA_ID")}/control`,
             payload: { accion: "decir", texto } };
}
return { topic: `${P}/autobus/${env.get("BUS_ID")}/control`,
         payload: { accion: msg.topic, valor: msg.payload === true } };
```

## En las placas

Cada placa está suscrita a su topic `control`. El autobús enciende o apaga el zumbador y baja o sube la rampa:

```cpp
void alRecibirControl(JsonDocument& doc) {
  const char* accion = doc["accion"] | "";
  bool valor = doc["valor"] | false;
  if (!strcmp(accion, "zumbador")) ponerZumbador(valor);
  else if (!strcmp(accion, "rampa")) ponerRampa(valor);
}
```

- **Zumbador**: mientras está activo, pitidos de 2,3 kHz en su pin, 0,4 s sí y 0,4 s no.
- **Rampa**: el servo recibe un PWM de 50 Hz y se mueve 1,5 grados cada 50 ms, así que tarda 3 s en bajar a 90 grados o en volver a 0.

```cpp
void escribirServo(float grados) {
  // 50 Hz: 0 grados = 0,5 ms, 180 grados = 2,5 ms. Resolución de 14 bits (16384 = 20 ms)
  float us = 500 + grados * 2000.0f / 180.0f;
  ledcWrite(PIN_SERVO, (uint32_t)(us * 16384.0f / 20000.0f));
}
```

La parada dice por el altavoz el texto que llega: pitido de aviso en el pin, la frase en el monitor serie y su publicación en `parada/P101/altavoz`.

## Confirmación en el dashboard

El dashboard no da la orden por cumplida: muestra lo que la placa dice que ha hecho. Cada placa publica su estado real en la telemetría cada 5 s, y la pestaña ESP32 (P2) lo lleva a dos grupos del dashboard:

| Grupo | Qué muestra |
|---|---|
| **Nodo Parada P101 (ESP32-S3)** | Conexión, medida del ultrasonidos, usuario y solicitud, y última frase del altavoz |
| **Nodo Autobús AUT312 (ESP32-S3)** | Conexión, las dos líneas de la pantalla y los actuadores, por ejemplo `zumbador SONANDO, rampa 90 grados` |

Así, al mover el interruptor de la rampa se ve cómo `rampa_grados` sube hasta 90 según se mueve el servo, y en el monitor serie de la placa aparece:

```
[AUTOBUS]   [MQTT <] napiot26paradabus7k3/autobus/AUT312/control {"accion":"rampa","valor":true}
[AUTOBUS] [DASHBOARD] rampa: sí
[AUTOBUS] [SERVO] bajando la rampa (hacia 90 grados)
[AUTOBUS] [SERVO] 90 grados, rampa desplegada
```

El dashboard con estos grupos y las placas reaccionando se ve en el vídeo de la demostración, en [Fotografías y código](Fotografías-y-código).

## Los actuadores dentro del sistema

Además del control manual, los actuadores siguen respondiendo a la nube como en la práctica 1, ahora sobre el hardware:

- Cuando el autobús solicitado se detiene en la parada, la nube manda la orden `guiar` (usuario con bastón) o `rampa` (usuario en silla) por `autobus/AUT312/orden`, y la placa hace sonar el zumbador o baja la rampa. La orden `fin`, o el pulsador del conductor, los paran.
- El altavoz de la parada dice los próximos autobuses y los avisos de la nube. El aviso de suelo mojado de Open Weather Map le llega ahora por el topic retenido `parada/P101/tiempo`.
