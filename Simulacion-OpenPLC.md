## 4. Máquina de Estados

| Estado | Nombre | Salidas | Transición |
|--------|--------|---------|------------|
| 0 | IDLE | LUZ_ROJA | START → 1 |
| 1 | TRANSPORTE A LLENADO | MOTOR, LUZ_VERDE | Sensor llenado detecta → 2 |
| 2 | LLENANDO | VALVULA, LUZ_VERDE | START confirma → 3 |
| 3 | TRANSPORTE A TAPADO | MOTOR, LUZ_VERDE | Sensor tapado detecta → 4 |
| 4 | TAPANDO | PISTON, LUZ_VERDE | START confirma → 5 |
| 5 | TRANSPORTE A SALIDA | MOTOR, LUZ_VERDE | Sensor salida detecta → CONTADOR++, → 1 |
| ANY | EMERGENCIA | Todo OFF, LUZ_ROJA | STOP → 0 |

---

## 5. Variables

| Nombre | Tipo | Dirección | Descripción |
|--------|------|-----------|-------------|
| START_BTN | Entrada | %IX0.0 (D2) | Pulsador inicio/confirmación |
| STOP_BTN | Entrada | %IX0.1 (D3) | Pulsador emergencia |
| SEN_LLENADO | Entrada | %IX0.2 (D4) | Sensor IR estación llenado |
| SEN_TAPADO | Entrada | %IX0.3 (D5) | Sensor IR estación tapado |
| SEN_SALIDA | Entrada | %IX0.4 (D6) | Sensor IR zona salida |
| MOTOR_BANDA | Salida | %QX0.0 (D7) | Motor DC banda transportadora |
| VALVULA | Salida | %QX0.1 (D8) | LED amarillo (válvula) |
| PISTON | Salida | %QX0.2 (D12) | LED azul (pistón) |
| LUZ_VERDE | Salida | %QX0.3 (D13) | LED verde (sistema ON) |
| LUZ_ROJA | Salida | %QX0.9 (D9) | LED rojo (emergencia) |
| SISTEMA_ON | Interno | — | Flag sistema encendido |
| ESTADO | Interno | — | Estado actual (INT, 0-5) |
| CONTADOR | Interno | — | Vasos procesados (INT) |
| EST_EQ_0..5 | Interno | — | Comparadores de estado |
