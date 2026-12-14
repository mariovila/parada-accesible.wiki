### Esquema de Conexiones (FireBeetle 2 ESP32-S3 V1.0)

#### Alimentación General (Protoboard)
| Riel Protoboard | Pin en FireBeetle 2 ESP32-S3 | Voltaje / Función |
| :--- | :--- | :--- |
| **Riel Positivo (+)** | `VCC` | 5V (alimentación USB-C) |
| **Riel Negativo (-)** | `GND` | Tierra común (0V) |

#### Periféricos y Actuadores
| Componente | Pin del Componente | Conexión / Etiqueta en Placa | GPIO (Código) | Notas |
| :--- | :--- | :--- | :--- | :--- |
| **LCD 0802A (14 pines)** | Pin 1 (`VSS`) | Riel `GND (-)` | — | Masa (abajo derecha) |
| **LCD 0802A (14 pines)** | Pin 2 (`VDD`) | Riel `VCC 5V (+)` | — | Alimentación 5V (abajo izquierda) |
| **LCD 0802A (14 pines)** | Pin 3 (`V0`) | Riel `GND (-)` | — | Contraste máximo directo (sin potenciómetro) |
| **LCD 0802A (14 pines)** | Pin 4 (`RS`) | `A1` | `GPIO 5` | Selección de registro |
| **LCD 0802A (14 pines)** | Pin 5 (`RW`) | Riel `GND (-)` | — | Modo escritura fijo |
| **LCD 0802A (14 pines)** | Pin 6 (`E`) | `A2` | `GPIO 6` | Habilitación (Enable) |
| **LCD 0802A (14 pines)** | Pines 7–10 (`D0`–`D3`) | *Sin conectar* | — | No utilizados (bus de 4 bits) |
| **LCD 0802A (14 pines)** | Pin 11 (`D4`) | `A3` | `GPIO 8` | Bus de datos bit 4 |
| **LCD 0802A (14 pines)** | Pin 12 (`D5`) | `A4` | `GPIO 10` | Bus de datos bit 5 |
| **LCD 0802A (14 pines)** | Pin 13 (`D6`) | `D7` | `GPIO 9` | Bus de datos bit 6 (arriba derecha) |
| **LCD 0802A (14 pines)** | Pin 14 (`D7`) | `D6` | `GPIO 18` | Bus de datos bit 7 (arriba izquierda) |
| **Servo Motor 9G (SG90)** | Cable Marrón/Negro | Riel `GND (-)` | — | Tierra |
| **Servo Motor 9G (SG90)** | Cable Rojo | Riel `VCC 5V (+)` | — | Alimentación 5V |
| **Servo Motor 9G (SG90)** | Cable Naranja/Amarillo | `D2` | `GPIO 3` | Señal PWM (50 Hz, 12 bits) |
| **Buzzer Activo** | Pin `-` (`GND`) | Riel `GND (-)` | — | Tierra |
| **Buzzer Activo** | Pin `+` (`VCC`) | Riel `VCC 5V (+)` | — | Alimentación 5V |
| **Buzzer Activo** | Pin `S` / `I/O` | `D3` | `GPIO 38` | Señal de activación digital |
| **Pulsador (4 pines)** | Pata 1 | `D5` | `GPIO 7` | Entrada digital (`INPUT_PULLUP`) |
| **Pulsador (4 pines)** | Pata opuesta (diagonal) | Riel `GND (-)` | — | Cierre a masa al presionar |