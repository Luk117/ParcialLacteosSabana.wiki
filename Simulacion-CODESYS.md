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

#### Variables internas y timers
| Variable | Tipo | Valor inicial | Descripción |
|----------|------|---------------|-------------|
| `PROCESO_ON` | BOOL | FALSE | Relay interno — proceso habilitado |
| `EMERGENCIA` | BOOL | FALSE | Relay interno — estado de emergencia |
| `ESTADO` | INT | 0 | Variable de secuencia (rango 0–5) |
| `T_LLENADO` | TON | T#Xs | Timer de llenado (definir según proceso) |
| `T_PISTON` | TON | T#3S | Timer de acción del pistón |
| `T_SALIDA` | TON | T#2S | Timer de salida del vaso |

***
### Bloque 1 — Control General

**Rung 1 — Arranque del proceso**
```
|--[ START ]--[ /STOP_E ]--[ /EMERGENCIA ]--( SET PROCESO_ON )--|
```
Activa `PROCESO_ON` cuando se presiona START y no hay emergencia ni paro activo.

**Rung 2 — Paro de emergencia**
```
|--[ STOP_E ]--( RESET PROCESO_ON )--|
|--[ EMERGENCIA ]--|
```
Desactiva `PROCESO_ON` inmediatamente ante cualquier paro.

**Rung 3 — Estado inicial al arrancar**
```
|--[ START ↑ ]--[ MOVE IN=0 ]--> ESTADO--|
```
En el flanco positivo de START, fuerza `ESTADO := 0`.

**Rung 4 — Luz RUN**
```
|--[ PROCESO_ON ]--( LUZ_RUN )--|
```

**Rung 5 — Luz ALARMA**
```
|--[ EMERGENCIA ]--( LUZ_ALARM )--|
```

***

### Bloque 2 — Secuencia de Estados

La secuencia sigue el flujo: **E0 → E1 → E2 → E3 → E4 → E5 → E1** (ciclo automático).

**Rung 6 — Transición E0 → E1**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=0 ]--[ S_LLENADO ]--[ MOVE IN=1 ]--> ESTADO--|
```
Cuando el sensor detecta un vaso, la secuencia arranca.

**Rung 7 — Estado 1: BANDA activa**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=1 ]--( BANDA )--|
```

**Rung 8 — Transición E1 → E2**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=1 ]--[ S_NIVEL ]--[ MOVE IN=2 ]--> ESTADO--|
```

**Rung 9 — Estado 2: VÁLVULA activa**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=2 ]--( VALVULA )--|
```

**Rung 10 — Timer T_LLENADO + Transición E2 → E3**
```
|--[ EQ: ESTADO=2 ]--[ TON T_LLENADO PT=T#Xs ]--|
                            Q ---[ MOVE IN=3 ]--> ESTADO
```
La salida `Q` del TON activa el MOVE cuando se cumple el tiempo de llenado.

**Rung 11 — Estado 3: BANDA activa**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=3 ]--( BANDA )--|
```

**Rung 12 — Transición E3 → E4**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=3 ]--[ S_TAPADO ]--[ MOVE IN=4 ]--> ESTADO--|
```

**Rung 13 — Estado 4: PISTÓN activo**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=4 ]--( PISTON )--|
```

**Rung 14 — Timer T_PISTON + Transición E4 → E5**
```
|--[ EQ: ESTADO=4 ]--[ TON T_PISTON PT=T#3S ]--|
                            Q ---[ MOVE IN=5 ]--> ESTADO
```
El pistón actúa durante 3 segundos. Al cumplirse, `ESTADO` avanza a 5.

**Rung 15 — Timer T_SALIDA + Transición E5 → E1 (ciclo automático)**
```
|--[ EQ: ESTADO=5 ]--[ TON T_SALIDA PT=T#2S ]--|
                            Q ---[ MOVE IN=1 ]--> ESTADO
```
La banda extrae el vaso durante 2 segundos y el ciclo reinicia automáticamente.

***