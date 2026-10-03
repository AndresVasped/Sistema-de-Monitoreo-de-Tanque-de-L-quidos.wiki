### 3. Ensamblaje de Hardware (Protoboard)

**Módulo de Salidas (LEDs H1, H3, H4, H5)**
Conecté cada uno de los 4 LEDs externos con su propia resistencia a tierra. Para la salida del nivel bajo (H2) el LED estaba dañado por lo que aproveché el LED azul que viene integrado directamente en la placa del microcontrolador ESP32.

**Módulo de Entradas (Sensores B1, B2, B3)**
A falta de botones o interruptores físicos, tuve que improvisar utilizando cables simples para simular el comportamiento de los sensores del tanque.

La conexión la hice sacando los cables desde los tres pines de entrada (B1, B2 y B3) y conectándolos a tierra (GND) a través de una resistencia. Para simular el llenado del tanque y activar cada acción, el método fue muy manual:

* Para activar un estado, la resistencia de ese pin debía estar conectada a GND.
* Para quitar un estado, simplemente desconectaba esa resistencia de GND.
* Por ejemplo: si quería probar el nivel bajo (para que se encendiera H2), dejaba la resistencia de B1 conectada a GND y desconectaba físicamente las resistencias de B2 y B3. Así iba alternando los cables según la combinación que necesitaba probar.