## Entorno de Simulación

La validación a nivel de simulación se realizó en **CODESYS V3.5**, verificando la lógica Ladder completa y el comportamiento del HMI antes de pasar al prototipo físico con hardware real.

## Lógica Ladder Implementada

La lógica se estructuró en **tres bloques** y **21 rungs** usando una variable entera `ESTADO` (INT, valor inicial 0) para controlar la secuencia del proceso.

### Variables utilizadas

#### Entradas
| Variable | Tipo | Descripción |
|----------|------|-------------|
| `START` | BOOL | Pulsador de inicio |
| `STOP_E` | BOOL | Pulsador de paro de emergencia |
| `S_LLENADO` | BOOL | Sensor infrarrojo — vaso en estación de llenado |
| `S_NIVEL` | BOOL | Sensor infrarrojo — vaso en posición de llenado |
| `S_TAPADO` | BOOL | Sensor infrarrojo — vaso en estación de tapado |

#### Salidas
| Variable | Tipo | Descripción |
|----------|------|-------------|
| `BANDA` | BOOL | Motorreductor de la banda transportadora |
| `VALVULA` | BOOL | Válvula de dosificación de yogur |
| `PISTON` | BOOL | Pistón neumático de sellado |
| `LUZ_RUN` | BOOL | Luz piloto verde — proceso activo |
| `LUZ_ALARM` | BOOL | Luz piloto roja — emergencia |
| `IND_E0`–`IND_E5` | BOOL | Indicadores luminosos de estado activo |
