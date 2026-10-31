## 1. Arquitectura del sistema y lógica de estados

El sistema evalúa tres sensores de nivel (B1, B2, B3) para determinar cinco estados de salida (H1 a H5). La lógica incluye protección contra errores físicos.

| Estado del tanque | Entradas activas (B1-B2-B3) | Salida | Descripción |
| --- | --- | --- | --- |
| Vacío | 0-0-0 | H1 | El tanque no contiene líquido. |
| Nivel bajo | 1-0-0 | H2 | El líquido cubre solo el sensor de fondo. |
| Nivel medio (óptimo) | 1-1-0 | H3 | El líquido alcanza el nivel operativo. |
| Sobrecapacidad | 1-1-1 | H4 | Riesgo de desborde. |
| Error de sensores | 0-1-0, 0-0-1, 1-0-1, 0-1-1 | H5 | Líquido detectado arriba sin detección en niveles inferiores. |

### Arquitectura de comunicación

```
Pulsadores (B1, B2, B3) → Arduino Uno ⇄ Modbus RTU (USB, 9600 8N1) ⇄ PLC virtual CODESYS ⇄ Visualización (gemelo digital)
                          LEDs (H1 a H5) ←──────────────────────────┘
```

El Arduino actúa como esclavo Modbus (dirección 1) y CODESYS como maestro. El Arduino reporta el estado de los botones y recibe el estado de los LEDs calculado por la lógica Ladder.

## 2. Fase de diseño

### 2.1 Lógica en Ladder

La lógica se programó en CODESYS con cinco redes, una por salida:

- **H1:** B1 negado, B2 negado, B3 negado.
- **H2:** B1 normal, B2 negado, B3 negado.
- **H3:** B1 normal, B2 normal, B3 negado.
- **H4:** B1, B2 y B3 normales.
- **H5:** tres ramas en paralelo: (B3 y B2 negado), (B2 y B1 negado), (B3 y B1 negado).

<img width="1558" height="585" alt="image" src="https://github.com/user-attachments/assets/d80e028b-2194-4b51-afe6-3669313d9983" />


### 2.2 Variables del gemelo digital

Para controlar el sistema desde el hardware y desde la pantalla, cada sensor tiene dos fuentes:

| Variable | Origen |
| --- | --- |
| HW_B1, HW_B2, HW_B3 | Botones físicos (leídos por Modbus) |
| VB1, VB2, VB3 | Interruptores virtuales de la visualización |
| B1, B2, B3 | Resultado efectivo: HW_Bn OR VBn |

Tres redes iniciales combinan ambas fuentes, y el resto de la lógica usa B1, B2 y B3.


### 2.3 Mapa Modbus

| Elemento | Tipo | Dirección Modbus | Función Modbus |
| --- | --- | --- | --- |
| B1, B2, B3 | Entradas discretas | 0, 1, 2 | 2 (Read Discrete Inputs) |
| H1 a H5 | Coils | 5, 6, 7, 8, 9 | 15 (Write Multiple Coils) |


