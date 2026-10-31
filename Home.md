## Introducción

Este proyecto consiste en el diseño, implementación y validación de un gemelo digital para el monitoreo de niveles en un tanque de almacenamiento de líquidos. Mediante lógica combinacional, el sistema evalúa el estado de tres sensores (B1, B2 y B3) para identificar cinco condiciones operativas (H1 a H5), desde un tanque vacío hasta una alerta de sobrecapacidad, incluyendo una lógica de protección que detecta combinaciones imposibles de sensores.

El desarrollo se divide en tres fases:

1. **Diseño:** definición de la lógica de estados y programación en diagrama Ladder en CODESYS.
2. **Implementación:** montaje del hardware con un Arduino Uno como esclavo Modbus RTU, comunicación con el PLC virtual de CODESYS y construcción de la visualización (gemelo digital).
3. **Validación:** comparación del comportamiento del sistema físico y de su gemelo digital para todas las combinaciones de sensores.
