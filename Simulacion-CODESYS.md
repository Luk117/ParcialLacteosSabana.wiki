## Entorno de Simulación

La validación a nivel de simulación se realizó en **CODESYS V3.5**, verificando la lógica Ladder completa y el comportamiento del HMI antes de pasar al prototipo físico con hardware real.

## Lógica Ladder Implementada

La lógica se estructuró en **tres bloques** y **27 rungs** usando una variable entera `ESTADO` (INT, valor inicial 0) para controlar la secuencia del proceso.

### Variables utilizadas

#### Entradas
| Variable | Tipo | Descripción |
|----------|------|-------------|
| `START` | BOOL | Pulsador de inicio del proceso |
| `STOP_E` | BOOL | Pulsador de paro de emergencia |
| `S_LLENADO` | BOOL | Sensor infrarrojo — detecta vaso en estación de llenado |
| `S_NIVEL` | BOOL | Sensor infrarrojo — confirma posición de llenado |
| `S_TAPADO` | BOOL | Sensor infrarrojo — detecta vaso en estación de tapado |

#### Salidas — Actuadores
| Variable | Tipo | Descripción |
|----------|------|-------------|
| `BANDA` | BOOL | Motorreductor de la banda transportadora |
| `VALVULA` | BOOL | Válvula de dosificación de yogur |
| `PISTON` | BOOL | Pistón neumático de sellado |

#### Salidas — Indicadores
| Variable | Tipo | Descripción |
|----------|------|-------------|
| `LUZ_RUN` | BOOL | Luz piloto verde — proceso activo |
| `LUZ_ALARM` | BOOL | Luz piloto roja — emergencia activa |
| `IND_E0`–`IND_E5` | BOOL | Indicadores luminosos del estado activo (E0 a E5) |

#### Variables internas y timers
| Variable | Tipo | Valor inicial | Descripción |
|----------|------|---------------|-------------|
| `PROCESO_ON` | BOOL | FALSE | Relay interno — proceso habilitado |
| `EMERGENCIA` | BOOL | FALSE | Relay interno — estado de emergencia |
| `ESTADO` | INT | 0 | Variable de secuencia (rango 0–5) |
| `T_LLENADO` | TON | T#5S | Timer de llenado — 5 segundos |
| `T_PISTON` | TON | T#3S | Timer de acción del pistón — 3 segundos |
| `T_SALIDA` | TON | T#2S | Timer de salida del vaso — 2 segundos |

***

### Bloque 1 — Control General (Rungs 1–6)

**Rung 1 — Arranque del proceso (SET PROCESO_ON)**
```
|--[ START ]--[ /EMERGENCIA ]--( SET PROCESO_ON )--|
```
Activa `PROCESO_ON` cuando se presiona START y no hay emergencia activa.

**Rung 2 — Paro del proceso (RESET PROCESO_ON)**
```
|--[ STOP_E ]--( RESET PROCESO_ON )--|
```
Desactiva `PROCESO_ON` inmediatamente al presionar STOP_E.

**Rung 3 — Activar emergencia (SET EMERGENCIA)**
```
|--[ STOP_E ]--( SET EMERGENCIA )--|
```
Al presionar STOP_E, se activa la variable `EMERGENCIA`.

**Rung 4 — Resetear emergencia (RESET EMERGENCIA)**
```
|--[ START ]--( RESET EMERGENCIA )--|
```
Al presionar START nuevamente, se limpia la emergencia y el sistema puede arrancar.

**Rung 5 — Luz RUN**
```
|--[ PROCESO_ON ]--( LUZ_RUN )--|
```

**Rung 6 — Luz ALARMA**
```
|--[ EMERGENCIA ]--( LUZ_ALARM )--|
```

***
