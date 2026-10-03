## 1. Arquitectura del Sistema y Lógica de Estados

El sistema evalúa el estado de tres sensores de nivel (B1, B2, B3) para determinar cinco posibles estados de salida (H1 a H5). La lógica incluye protección contra errores físicos (combinaciones imposibles de sensores).

| Estado del Tanque | Entradas Activas | Salida Activa | Descripción Lógica |
| --- | --- | --- | --- |
| **Vacío** | Ninguna (0-0-0) | **H1** | El tanque no contiene líquido. |
| **Nivel Bajo** | B1 (1-0-0) | **H2** | El líquido cubre únicamente el sensor de fondo. |
| **Nivel Medio (Óptimo)** | B1, B2 (1-1-0) | **H3** | El líquido alcanza el nivel operativo de trabajo. |
| **Sobrecapacidad** | B1, B2, B3 (1-1-1) | **H4** | Riesgo de desborde; todos los sensores cubiertos. |
| **Error Físico** | Ej: B2 o B3 sin B1 | **H5** | Falla de hardware. Líquido detectado arriba sin detección en el fondo. |

---

## 2. Direccionamiento y Mapa de Pines (OpenPLC / ESP32)


| Variable | Función | Tipo | Localización (OpenPLC) | Pin Físico ESP32 |
| --- | --- | --- | --- | --- |
| **B1** | Sensor Fondo | Entrada | `%IX0.0` | **13** |
| **B2** | Sensor Medio | Entrada | `%IX0.1` | **14** |
| **B3** | Sensor Tope | Entrada | `%IX0.2` | **27** |
| **H1** | Luz Vacío | Salida | `%QX0.0` | **15** |
| **H2** | Luz Nivel Bajo | Salida | `%QX0.1` | **2*** |
| **H3** | Luz Nivel Medio | Salida | `%QX0.2` | **4** |
| **H4** | Luz Alerta Alta | Salida | `%QX0.3` | **16** |
| **H5** | Luz Error | Salida | `%QX0.4` | **17** |

*> Nota: El GPIO 2 está enlazado internamente al LED azul (D2) del ESP32. Este LED se encenderá simultáneamente con la salida H2, sirviendo como indicador de depuración.*
