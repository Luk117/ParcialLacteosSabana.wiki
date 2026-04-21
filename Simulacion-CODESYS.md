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
### Bloque 2 — Secuencia de Estados (Rungs 7–21)

La secuencia sigue el flujo: **E0 → E1 → E2 → E3 → E4 → E5 → E1** (ciclo automático continuo).

**Rung 7 — Transición E0 → E1**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=0 ]--[ MOVE IN=1 ]--> ESTADO--|
```
Al arrancar con `PROCESO_ON=TRUE` y `ESTADO=0`, avanza inmediatamente al Estado 1.

**Rung 8 — Estado 1: BANDA activa**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=1 ]--( BANDA )--|
```
La banda transportadora se activa para llevar el vaso hacia la estación de llenado.

**Rung 9 — Transición E1 → E2**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=1 ]--[ S_LLENADO ]--[ MOVE IN=2 ]--> ESTADO--|
```
Cuando el sensor infrarrojo `S_LLENADO` detecta el vaso → avanza al Estado 2.

**Rung 10 — Estado 2: VÁLVULA activa**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=2 ]--( VALVULA )--|
```
La válvula se abre para dosificar el yogur en el vaso.

**Rung 11 — Timer T_LLENADO (PT = T#5S)**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=2 ]--[ TON T_LLENADO PT=T#5S ]--|
```
El timer de llenado corre durante 5 segundos mientras el proceso está en Estado 2.

**Rung 12 — Transición E2 → E3**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=2 ]--[ S_NIVEL ]--|
                                  --[ T_LLENADO.Q ]--[ MOVE IN=3 ]--> ESTADO
```
La transición ocurre cuando `S_NIVEL` detecta nivel correcto **Y** `T_LLENADO.Q` confirma que se cumplió el tiempo de llenado.

**Rung 13 — Estado 3: BANDA activa**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=3 ]--( BANDA )--|
```
La banda lleva el vaso lleno desde la estación de llenado hacia la estación de tapado.

**Rung 14 — Transición E3 → E4**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=3 ]--[ S_TAPADO ]--[ MOVE IN=4 ]--> ESTADO--|
```
Cuando `S_TAPADO` detecta el vaso en posición → avanza al Estado 4.

**Rung 15 — Estado 4: PISTÓN activo**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=4 ]--( PISTON )--|
```
El pistón neumático se extiende para sellar la tapa de aluminio sobre el vaso.

**Rung 16 — Timer T_PISTON (PT = T#3S)**
```
|--[ EQ: ESTADO=4 ]--[ TON T_PISTON PT=T#3S ]--|
```
El timer del pistón corre durante 3 segundos mientras el proceso está en Estado 4.

**Rung 17 — Transición E4 → E5**
```
|--[ T_PISTON.Q ]--[ MOVE IN=5 ]--> ESTADO--|
```
Cuando el timer del pistón cumple los 3 segundos → avanza al Estado 5.

**Rung 18 — Estado 5: BANDA activa**
```
|--[ PROCESO_ON ]--[ EQ: ESTADO=5 ]--( BANDA )--|
```
La banda extrae el vaso sellado de la estación de tapado.

**Rung 19 — Timer T_SALIDA (PT = T#2S)**
```
|--[ EQ: ESTADO=5 ]--[ TON T_SALIDA PT=T#2S ]--|
```
El timer de salida corre durante 2 segundos mientras el proceso está en Estado 5.

**Rung 20 — Transición E5 → E1 (ciclo automático)**
```
|--[ T_SALIDA.Q ]--[ MOVE IN=1 ]--> ESTADO--|
```
Cuando el timer de salida cumple los 2 segundos → regresa al Estado 1 para iniciar el siguiente ciclo automáticamente.

**Rung 21 — Paro de emergencia fuerza ESTADO = 0**
```
|--[ STOP_E ]--[ MOVE IN=0 ]--> ESTADO--|
```
Al presionar STOP_E, el estado se resetea a 0 inmediatamente, deteniendo cualquier actuador activo.

***
### Bloque 3 — Indicadores de Estado (Rungs 22–27)

| Rung | Condición | Bobina activada | Descripción |
|------|-----------|-----------------|-------------|
| 22 | EQ(ESTADO=0) | `IND_E0` | Proceso en espera |
| 23 | EQ(ESTADO=1) | `IND_E1` | Banda hacia llenado activa |
| 24 | EQ(ESTADO=2) | `IND_E2` | Llenado en curso |
| 25 | EQ(ESTADO=3) | `IND_E3` | Banda hacia tapado activa |
| 26 | EQ(ESTADO=4) | `IND_E4` | Pistón sellando |
| 27 | EQ(ESTADO=5) | `IND_E5` | Salida del vaso |

***

## HMI en CODESYS Visualization

El HMI muestra en tiempo real el estado completo del proceso automatizado.

### Componentes del HMI

**Panel de control**
- Botón virtual **START** — inicia el proceso y resetea la emergencia
- Botón virtual **STOP EMERGENCIA** — detiene el proceso desde cualquier estado

**Indicadores del proceso**
- Indicadores **E0 a E5** — se ilumina el correspondiente al estado activo
### Indicadores del HMI

| Lámpara | Variable | Color ON | Etiqueta |
|---------|----------|----------|----------|
| 💡 | `IND_E0` | 🔵 Azul | REPOSO |
| 💡 | `IND_E1` | 🟡 Amarillo | BANDA→LLENANDO |
| 💡 | `IND_E2` | 🟢 Verde | LLENANDO |
| 💡 | `IND_E3` | 🟡 Amarillo | BANDA→SELLADO |
| 💡 | `IND_E4` | 🟠 Naranja | SELLANDO |
| 💡 | `IND_E5` | 🟣 Morado | SALIDA |

**Animaciones del proceso**
- Banda transportadora en movimiento durante Estados 1, 3 y 5
- Válvula con animación de apertura/cierre durante Estado 2
- Pistón con animación de extensión/retracción durante Estado 4
- Vaso desplazándose entre la estación de llenado y tapado

**Indicadores de sensores y actuadores en tiempo real**
- Estado de `S_LLENADO`, `S_NIVEL`, `S_TAPADO`
- Estado de `BANDA`, `VALVULA`, `PISTON`

<img width="605" height="536" alt="image" src="https://github.com/user-attachments/assets/fcb3e4ff-2e9c-43f6-bdff-f5742c89defd" />
