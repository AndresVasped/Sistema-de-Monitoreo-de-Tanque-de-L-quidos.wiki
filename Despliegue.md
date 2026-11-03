## 3. Fase de implementación

### 3.1 Mapa de pines (Arduino Uno)

| Variable | Función | Tipo | Pin Arduino |
| --- | --- | --- | --- |
| B1 | Sensor de fondo | Entrada | 2 |
| B2 | Sensor medio | Entrada | 3 |
| B3 | Sensor de tope | Entrada | 10 |
| H1 | Luz de vacío | Salida | 5 |
| H2 | Luz de nivel bajo | Salida | 6 |
| H3 | Luz de nivel medio | Salida | 7 |
| H4 | Luz de alerta alta | Salida | 8 |
| H5 | Luz de error | Salida | 9 |

### 3.2 Ensamblaje de hardware

- **Entradas:** cada pulsador se conectó entre su pin y GND. Se usa la resistencia pull-up interna del Arduino (`INPUT_PULLUP`), por lo que no se requiere resistencia externa. Un botón presionado se lee como activo.
- **Salidas:** cada LED se conectó con una resistencia de 220 a 330 Ω en serie, con el cátodo a GND.

<img width="900" height="1600" alt="image" src="https://github.com/user-attachments/assets/32dcf2e6-5e94-4a02-8115-c8baa4d99609" />

### 3.3 Firmware del Arduino (esclavo Modbus RTU)

Se usó la librería `modbus-esp8266`, que incluye el módulo `ModbusRTU`.

```cpp
#include <ModbusRTU.h>

#define SLAVE_ID 1

const uint8_t BTN_PINS[3] = {2, 3, 10};       // B1, B2, B3
const uint8_t LED_PINS[5] = {5, 6, 7, 8, 9};  // H1..H5

ModbusRTU mb;

void setup() {
  Serial.begin(9600, SERIAL_8N1);
  mb.begin(&Serial);
  mb.slave(SLAVE_ID);

  for (int i = 0; i < 3; i++) {
    pinMode(BTN_PINS[i], INPUT_PULLUP);
    mb.addIsts(i);
  }
  for (int i = 0; i < 5; i++) {
    pinMode(LED_PINS[i], OUTPUT);
    mb.addCoil(5 + i);
  }
}

void loop() {
  mb.task();
  for (int i = 0; i < 3; i++) mb.Ists(i, !digitalRead(BTN_PINS[i]));
  for (int i = 0; i < 5; i++) digitalWrite(LED_PINS[i], mb.Coil(5 + i));
}
```

### 3.4 Configuración en CODESYS

1. Proyecto estándar con el dispositivo **CODESYS Control Win V3 x64** y programa en Ladder.
2. Árbol de dispositivos: **Modbus COM Port**, **Modbus Client COM Port** y **Modbus Serial Device**.
3. Puerto serie configurado a 9600, paridad NONE, 8 bits, 1 bit de parada.
4. Canal de entradas: Read Discrete Inputs, cíclico a 100 ms, offset 0x0000, longitud 3.
5. Canal de salidas: Write Multiple Coils, cíclico a 100 ms, offset 0x0005, longitud 5.
6. En la asignación E/S se nombraron los bits: HW_B1, HW_B2, HW_B3 y H1 a H5.


### 3.5 Visualización (gemelo digital)

La pantalla contiene tres interruptores virtuales (VB1, VB2, VB3) para simular los sensores y cinco lámparas ligadas a H1 a H5 que reflejan el estado del tanque.

<img width="977" height="560" alt="image" src="https://github.com/user-attachments/assets/2d1cc323-3946-438c-bd76-c2e97f28b6b3" />
<img width="900" height="1600" alt="image" src="https://github.com/user-attachments/assets/93feb10e-2069-4ffc-937c-1c93bb11591a" />
<img width="900" height="1600" alt="image" src="https://github.com/user-attachments/assets/2a72758d-4b2f-4633-a6fe-f56ae17cfe3b" />
<img width="900" height="1600" alt="image" src="https://github.com/user-attachments/assets/62ff8226-79db-4812-bdd5-e54d339979da" />

## 4. Fase de validación

Se verificó que el montaje físico y el gemelo digital producen las mismas salidas para las ocho combinaciones de sensores, usando botones físicos, interruptores virtuales y combinaciones de ambos.


## 5. Problemas encontrados y decisiones de diseño

- **Cambio de microcontrolador:** el diseño original contemplaba un ESP32 con comunicación Modbus TCP por WiFi. Al activar la radio, el ESP32 reiniciaba con el error "Brownout detector was triggered", incluso con la potencia de transmisión mínima y con la memoria flash borrada. Las pruebas descartaron el código, el cable y el firmware, y apuntaron a un fallo de hardware en la alimentación de la radio. La placa sí funcionaba sin WiFi, pero no era confiable para esta aplicación.
- **Modbus RTU en lugar de TCP:** se reemplazó el enlace WiFi por Modbus RTU sobre el puerto serie USB, con un Arduino Uno como esclavo. La lógica y el mapa de direcciones se mantuvieron.
- **Conflicto de nombres en Arduino:** `B1`, `B2`, etc. son constantes binarias predefinidas en Arduino, por lo que no pueden usarse como nombres de variables. En CODESYS no hay conflicto.
- **Entradas virtuales:** las entradas Modbus se sobrescriben en cada ciclo, por lo que no pueden forzarse desde la visualización. Se resolvió con las variables intermedias HW_Bn y VBn.

## 6. Conclusiones

El sistema valida la lógica de monitoreo de nivel tanto en hardware real como en su gemelo digital, usando un protocolo industrial estándar (Modbus) entre un microcontrolador y un PLC virtual. El proyecto mostró la importancia de separar la lógica de control del hardware, que permitió cambiar la plataforma sin rehacer el diseño, y de validar la alimentación y la comunicación antes de depurar el software.

## Referencias

- Material de clase "Interfacing CODESYS & ESP32 using Modbus", Universidad de La Sabana.
- Librería modbus-esp8266: https://github.com/emelianov/modbus-esp8266

## Uso de inteligencia artificial

Durante el desarrollo del proyecto se usó un asistente de inteligencia artificial (Claude, de Anthropic) como herramienta de apoyo. Su uso se limitó a lo siguiente:

- **Diagnóstico de fallas:** análisis del error "Brownout detector was triggered" del ESP32 y de las pruebas que permitieron descartar el código, el cable y el firmware.
- **Adaptación del diseño:** propuesta de migrar de Modbus TCP por WiFi a Modbus RTU por USB con un Arduino Uno.
- **Código:** apoyo en la escritura del firmware del esclavo Modbus RTU y de los sketches de prueba del montaje.
- **Configuración en CODESYS:** guía paso a paso para el árbol de dispositivos Modbus, los canales, la asignación de variables y la visualización.
- **Redacción:** apoyo en la estructura y en el borrador de esta documentación.

Todo el montaje físico, las pruebas y la validación de resultados fueron realizados por el autor, y el contenido generado con apoyo de la IA fue revisado y comprobado en el sistema real.