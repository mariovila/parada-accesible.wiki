# Documentación de Hardware y Esquemas Electrónicos (Fritzing)

Este documento recopila las tablas maestras de conexión, notas técnicas y diagramas de montaje (*Placa de pruebas*, *Esquemático* y *PCB*) correspondientes a los nodos que integran el sistema IoT de transporte público accesible.

---

## 1. Nodo Parada — Versión FireBeetle 2 ESP32-E

### Tabla maestra de conexiones

| Componente | Pin / Terminal | Conectar a (ESP32-E / Protoboard) | Detalles eléctricos y función |
| :--- | :--- | :--- | :--- |
| **Alimentación Protoboard** | Rail Rojo (`+`) | Pin `VIN` (`5V`) del ESP32-E | Bus común de $5\text{ V}$ para sensores y etapa de audio (alimentado por fuente externa AC/DC de $5\text{ V}$ o USB). |
| **Alimentación Protoboard** | Rail Azul/Negro (`-`) | Pin `GND` del ESP32-E | Masa común ($0\text{ V}$) compartida por toda la placa y periféricos. |
| **HC-SR04** (Ultrasonido) | `VCC` | Rail `+` ($5\text{ V}$) | Alimentación nominal del transductor ultrasónico. |
| **HC-SR04** | `GND` | Rail `-` (`GND`) | Tierra común. |
| **HC-SR04** | `TRIG` | Pin `17` (`GPIO 17`) | Disparo de medición (salida $3.3\text{ V}$ del ESP32-E). |
| **HC-SR04** | `ECHO` | Extremo 1 de Resistencia $1\text{ k}\Omega$ (`R1`) | Extremo 2 de `R1` va al Pin `16` (`GPIO 16`) y a una Resistencia $2\text{ k}\Omega$ (`R2`) hacia `GND` (divisor $5\text{ V} \rightarrow 3.3\text{ V}$ obligatorio). |
| **AMT103** (Encoder) | `5V` (`VDD`) | Rail `+` ($5\text{ V}$) | Alimentación del encoder capacitivo. |
| **AMT103** | `GND` | Rail `-` (`GND`) | Tierra común. |
| **AMT103** | `A` (Canal A) | Pin `14` (`GPIO 14`) | Lectura de pulsos de giro (`INPUT_PULLUP` interno). |
| **AMT103** | `B` (Canal B) | Pin `13` (`GPIO 13`) | Segundo canal desfasado $90^{\circ}$ para sentido de giro (`INPUT_PULLUP` interno). |
| **AMT103** | `X` (Index) | Sin conectar (`NC`) | Pulso de vuelta completa ($360^{\circ}$); no se utiliza. |
| **Pushbutton** (Confirmar) | Patilla 1 | Pin `25` (`GPIO 25`) | Confirma la línea seleccionada y publica en MQTT (`INPUT_PULLUP` interno; lee `LOW` al pulsar). |
| **Pushbutton** | Patilla 2 | Rail `-` (`GND`) | Cierra a masa al presionar. |
| **Speaker + 2N2222A** | Base (Pin 1) del NPN | Extremo 2 de Resistencia $1\text{ k}\Omega$ (`R3`) | Extremo 1 de `R3` va al Pin `26` (`GPIO 26` — salida de tono/audio). |
| **Speaker + 2N2222A** | Emisor (Pin 2) del NPN | Rail `-` (`GND`) | Cierre a masa del transistor. |
| **Speaker + 2N2222A** | Colector (Pin 3) del NPN | Terminal negativo (`-`) del Speaker | Conmuta el negativo del altavoz. |
| **Speaker** | Terminal positivo (`+`) | Rail `+` ($5\text{ V}$) | Alimentación directa de potencia para el altavoz. |

### Notas de diseño (ESP32-E)
* **Divisor de tensión (`R1` y `R2`):** Los sensores y actuadores utilizados precisan $5\text{ V}$, pero los pines GPIO de la placa trabajan a $3.3\text{ V}$, por eso se incorpora un divisor de tensión ($1\text{ k}\Omega$ + $2\text{ k}\Omega$) en la línea `ECHO` del ultrasonido.
* **Encoder y selección:** Pin `14` (`CLK`) y Pin `13` (`DT`) funcionan como entradas de cuadratura del rotary encoder AMT103 con `INPUT_PULLUP` interno para asegurar flancos limpios. Como el encoder AMT103 no incorpora pulsador mecánico, la confirmación se implementa con un pulsador independiente.
* **Etapa de audio:** La resistencia `R3` ($1\text{ k}\Omega$) limita la corriente de base del transistor BJT NPN **2N2222A** (o **PN2222A** en encapsulado TO-92).

### Diagramas Fritzing
* **Placa de pruebas:**  
  ![Placa de pruebas - Nodo Parada ESP32](./img/fritzing/parada_esp32_protoboard.png)
* **Esquemático:**  
  ![Esquemático - Nodo Parada ESP32](./img/fritzing/parada_esp32_esquematico.png)
* **PCB:**  
  ![PCB - Nodo Parada ESP32](./img/fritzing/parada_esp32_pcb.png)

---

## 2. Nodo Parada — Versión Raspberry Pi 5

### Tabla maestra de conexiones

| Componente | Pin / Terminal | Conectar a (Raspberry Pi 5 / Protoboard) | Detalles eléctricos y función |
| :--- | :--- | :--- | :--- |
| **Alimentación Protoboard** | Rail Rojo (`+`) | Pin físico `2` (`5V`) | Bus común de $5\text{ V}$ para sensores y etapa de audio. |
| **Alimentación Protoboard** | Rail Azul/Negro (`-`) | Pin físico `6` (`GND`) | Masa común ($0\text{ V}$) compartida por toda la placa y periféricos. |
| **HC-SR04** (Ultrasonido) | `VCC` | Rail `+` ($5\text{ V}$) | Alimentación del transductor ultrasónico. |
| **HC-SR04** | `GND` | Rail `-` (`GND`) | Tierra común. |
| **HC-SR04** | `TRIG` | Pin físico `16` (`GPIO 23`) | Disparo de medición (salida $3.3\text{ V}$ de la Raspberry Pi 5). |
| **HC-SR04** | `ECHO` | Extremo 1 de Resistencia $1\text{ k}\Omega$ | Extremo 2 de R $1\text{ k}\Omega$ va al Pin físico `18` (`GPIO 24`) y a una Resistencia $2\text{ k}\Omega$ hacia `GND` (divisor $5\text{ V} \rightarrow 3.3\text{ V}$). |
| **AMT103** (Encoder) | `5V` (`VDD`) | Rail `+` ($5\text{ V}$) | Alimentación del encoder capacitivo. |
| **AMT103** | `GND` | Rail `-` (`GND`) | Tierra común. |
| **AMT103** | `A` (Canal A) | Pin físico `11` (`GPIO 17`) | Lectura de pulsos de giro (`PUD_UP` interno). |
| **AMT103** | `B` (Canal B) | Pin físico `13` (`GPIO 27`) | Segundo canal desfasado $90^{\circ}$ para sentido de giro (`PUD_UP` interno). |
| **AMT103** | `X` (Index) | Sin conectar (`NC`) | Señal de vuelta completa ($360^{\circ}$); no se utiliza. |
| **Pushbutton** (Confirmar) | Patilla 1 | Pin físico `15` (`GPIO 22`) | Confirma la línea seleccionada y publica en MQTT (`PUD_UP` interno). |
| **Pushbutton** | Patilla 2 | Rail `-` (`GND`) | Cierra a masa al presionar. |
| **Speaker + 2N2222A** | Base (Pin 1) del NPN | Extremo 2 de Resistencia $1\text{ k}\Omega$ | Extremo 1 de R $1\text{ k}\Omega$ va al Pin físico `12` (`GPIO 18` — `PWM0`). |
| **Speaker + 2N2222A** | Emisor (Pin 2) del NPN | Rail `-` (`GND`) | Cierre a masa del transistor. |
| **Speaker + 2N2222A** | Colector (Pin 3) del NPN | Terminal negativo (`-`) del Speaker | Conmuta el negativo del altavoz. |
| **Speaker** | Terminal positivo (`+`) | Rail `+` ($5\text{ V}$) | Alimentación directa de potencia para el altavoz. |

### Notas de diseño (Raspberry Pi 5)
* **Protección GPIO:** Al igual que en el ESP32, los GPIO de la Raspberry Pi 5 trabajan a $3.3\text{ V}$ y no son tolerantes a $5\text{ V}$, manteniéndose el divisor de tensión en `ECHO` ($1\text{ k}\Omega$ + $2\text{ k}\Omega$).
* **Configuración de software:** Los canales `A` (Pin `11`) y `B` (Pin `13`) del encoder AMT103 se configuran con resistencia pull-up interna (`pull_up_down=GPIO.PUD_UP`).
* **Salida de audio:** En el despliegue real con Raspberry Pi 5 no es imprescindible integrar el circuito discreto de altavoz por GPIO, pudiendo conectarse directamente un altavoz USB (ya que la Raspberry Pi 5 no incorpora conector jack de $3.5\text{ mm}$).

### Diagramas Fritzing
* **Placa de pruebas:**  
  ![Placa de pruebas - Nodo Parada Raspberry Pi 5](./img/fritzing/parada_rpi5_protoboard.png)
* **Esquemático:**  
  ![Esquemático - Nodo Parada Raspberry Pi 5](./img/fritzing/parada_rpi5_esquematico.png)
* **PCB:**  
  ![PCB - Nodo Parada Raspberry Pi 5](./img/fritzing/parada_rpi5_pcb.png)

---

## 3. Nodo Autobús (FireBeetle 2 ESP32-E)

### Tabla maestra de conexiones

| Componente | Pin / Terminal | Conectar a (ESP32-E / Protoboard) | Detalles eléctricos y función |
| :--- | :--- | :--- | :--- |
| **Alimentación Protoboard** | Rail Rojo (`+`) | Pin `3V3` del ESP32-E | Bus común de $3.3\text{ V}$ para la lógica y la pantalla OLED. |
| **Alimentación Protoboard** | Rail Azul/Negro (`-`) | Pin `GND` del ESP32-E | Masa común ($0\text{ V}$) compartida por toda la placa y periféricos. |
| **Pantalla OLED I2C** | `VCC` / `VDD` | Rail `+` ($3.3\text{ V}$) | Alimentación a $3.3\text{ V}$ para mostrar los avisos al conductor. |
| **Pantalla OLED I2C** | `GND` | Rail `-` (`GND`) | Tierra común. |
| **Pantalla OLED I2C** | `SDA` | Pin `SDA` (`GPIO 21`) del ESP32-E | Línea de datos del bus I2C. |
| **Pantalla OLED I2C** | `SCL` | Pin `SCL` (`GPIO 22`) del ESP32-E | Línea de reloj del bus I2C. |
| **Buzzer de puerta** | Terminal positivo (`+`) | Pin `25` (`GPIO 25`) del ESP32-E | Señal de tono PWM para guiado sonoro (`orden: "guiar"`). |
| **Buzzer de puerta** | Terminal negativo (`-`) | Rail `-` (`GND`) | Tierra común. |
| **Servomotor** (Rampa) | `VCC` (Cable Rojo) | Pin `VIN` (`5V`) del ESP32-E | Alimentación directa de $5\text{ V}$ para desplegar la rampa (`orden: "rampa"`), sin cargar el regulador de $3.3\text{ V}$. |
| **Servomotor** (Rampa) | `GND` (Cable Marrón/Negro) | Rail `-` (`GND`) | Tierra común. |
| **Servomotor** (Rampa) | `Signal` (Cable Naranja/Amarillo) | Pin `15` (o `27`) del ESP32-E | Señal de control PWM de $3.3\text{ V}$. |
| **Pushbutton** (Conductor) | Patilla 1 | Pin `4` (`GPIO 4`) del ESP32-E | Confirma la recogida del pasajero y publica en MQTT (`INPUT_PULLUP` interno). |
| **Pushbutton** (Conductor) | Patilla 2 | Rail `-` (`GND`) | Cierra a masa al presionar. |

### Notas de diseño (Autobús)
* **Alimentación del servomotor:** El servomotor debe conectarse directamente a $5\text{ V}$ (`VIN`) para disponer de par suficiente al accionar la rampa sin provocar caídas de tensión en el regulador de $3.3\text{ V}$.
* **Pulsador del conductor:** El Pin `4` actúa como entrada del pulsador de confirmación (`Recogido`), configurado con `INPUT_PULLUP` interno (cierra a `GND` al presionar).

### Diagramas Fritzing
* **Placa de pruebas:**  
  ![Placa de pruebas - Nodo Autobús](./img/fritzing/autobus_protoboard.png)
* **Esquemático:**  
  ![Esquemático - Nodo Autobús](./img/fritzing/autobus_esquematico.png)
* **PCB:**  
  ![PCB - Nodo Autobús](./img/fritzing/autobus_pcb.png)

---

## 4. Nodo Usuario — Baliza BLE (FireBeetle 2 ESP32-E)

### Descripción de hardware
* **Configuración:** El nodo baliza portátil que lleva el usuario consiste exclusivamente en la placa **FireBeetle 2 ESP32-E** alimentada de forma autónoma mediante una batería LiPo de $3.7\text{ V}$ (`110mAh 3.7V`) conectada a su puerto JST integrado, sin periféricos externos cableados a los pines GPIO.

### Diagramas Fritzing
* **Placa de pruebas:**  
  ![Placa de pruebas - Nodo Usuario](./img/fritzing/usuario_protoboard.png)
* **Esquemático:**  
  ![Esquemático - Nodo Usuario](./img/fritzing/usuario_esquematico.png)
* **PCB:**  
  ![PCB - Nodo Usuario](./img/fritzing/usuario_pcb.png)