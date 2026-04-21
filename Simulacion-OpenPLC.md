## 4. Estados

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


### 7.1 Estructura del Programa

El programa se ejecuta en Arduino UNO mediante OpenPLC Editor v4 (Autonomy) en modo Baremetal. Implementa una FSM de 6 estados controlada exclusivamente por sensores IR físicos. Los bloques EQ se ubican al final del programa para evitar cascada de estados en un solo ciclo de scan.

### 7.2 Orden de Rungs

**Rungs 1-5 — Parada de emergencia (prioridad máxima):**
```
STOP_BTN ──────────────────────( R )── SISTEMA_ON
STOP_BTN ──────────────────────[MOVE 0 → ESTADO]
STOP_BTN ──────────────────────( R )── MOTOR_BANDA
STOP_BTN ──────────────────────( R )── VALVULA
STOP_BTN ──────────────────────( R )── PISTON

```
<img width="1700" height="600" alt="image" src="https://github.com/user-attachments/assets/1298821c-a474-40ac-821e-453ff2db41a5" />

**Rung 6 — Arranque:**
```
START_BTN ── EST_EQ_0 ── /SISTEMA_ON ──( S )── SISTEMA_ON
```

**Rung 7 — ESTADO a 1:**
```
START_BTN ── EST_EQ_0 ──[MOVE 1 → ESTADO]
```

**Rung 8 — Luz verde:**
```
SISTEMA_ON ──( )── LUZ_VERDE
```

**Rung 9 — Motor banda (3 ramas en paralelo):**
```
SISTEMA_ON ── EST_EQ_1 ── SEN_LLENADO ──┐
SISTEMA_ON ── EST_EQ_3 ── SEN_TAPADO  ──┼──( )── MOTOR_BANDA
SISTEMA_ON ── EST_EQ_5 ── SEN_SALIDA  ──┘
```
> Contactos NA de sensores: motor gira mientras sensor = TRUE (sin vaso). Al detectar vaso (FALSE), rama se corta y motor para.

<img width="826" height="969" alt="image" src="https://github.com/user-attachments/assets/7bc3f9ff-5a28-40c0-a8cc-68125cf29663" />


**Rung 10 — Estado 1→2 (vaso llega a llenado):**
```
SISTEMA_ON ── EST_EQ_1 ── /SEN_LLENADO ──[MOVE 2 → ESTADO]
```

**Rung 11 — Válvula ON:**
```
SISTEMA_ON ── EST_EQ_2 ──( )── VALVULA
```

**Rung 12 — Estado 2→3 (confirmar llenado):**
```
SISTEMA_ON ── EST_EQ_2 ── START_BTN ──[MOVE 3 → ESTADO]
```

**Rung 13 — Estado 3→4 (vaso llega a tapado):**
```
SISTEMA_ON ── EST_EQ_3 ── /SEN_TAPADO ──[MOVE 4 → ESTADO]
```

**Rung 14 — Pistón ON:**
```
SISTEMA_ON ── EST_EQ_4 ──( )── PISTON
```
<img width="909" height="906" alt="image" src="https://github.com/user-attachments/assets/de927108-a81d-4d5b-aa15-c305c2e50045" />


**Rung 15 — Estado 4→5 (confirmar tapado):**
```
SISTEMA_ON ── EST_EQ_4 ── START_BTN ──[MOVE 5 → ESTADO]
```

**Rung 16 — Contador:**
```
SISTEMA_ON ── EST_EQ_5 ── /SEN_SALIDA ──[ADD CONTADOR+1 → CONTADOR]
```

**Rung 17 — Estado 5→1 (reinicio ciclo):**
```
SISTEMA_ON ── EST_EQ_5 ── /SEN_SALIDA ──[MOVE 1 → ESTADO]
```

<img width="983" height="625" alt="image" src="https://github.com/user-attachments/assets/a7c8321d-5c89-404a-87e2-d5fcb860b215" />


**Rung 18 — Luz roja:**
```
/SISTEMA_ON ──( )── LUZ_ROJA
```

**Rungs 19-21 — Seguridad (reset al apagar):**
```
/SISTEMA_ON ──( R )── MOTOR_BANDA
/SISTEMA_ON ──( R )── VALVULA
/SISTEMA_ON ──( R )── PISTON
```

**Rungs 22-27 — Bloques EQ (al final para evitar cascada):**
```
[EQ] ESTADO, 0 → EST_EQ_0
[EQ] ESTADO, 1 → EST_EQ_1
[EQ] ESTADO, 2 → EST_EQ_2
[EQ] ESTADO, 3 → EST_EQ_3
[EQ] ESTADO, 4 → EST_EQ_4
[EQ] ESTADO, 5 → EST_EQ_5
```

<img width="1028" height="1009" alt="image" src="https://github.com/user-attachments/assets/0d4f36c4-4f87-4d54-8ef9-069cc26b98ac" />

<img width="1079" height="934" alt="image" src="https://github.com/user-attachments/assets/65a1bf62-81da-4ae0-9302-baec37bbf9c9" />


### 7.3 Decisiones de Diseño

- **EQ al final:** los bloques de comparación se ubicaron como últimos rungs para que el valor de EST_EQ_x se actualice al cierre del scan, evitando que múltiples transiciones ocurran en un mismo ciclo (cascada de estados).
- **Bobina SET en arranque:** SISTEMA_ON usa (S) para mantener el estado encendido al soltar el pulsador START. Se resetea con (R) mediante STOP_BTN.
- **Contactos NC en sensores:** los sensores FC-51 entregan LOW al detectar objeto, por lo que se usan contactos negados (/SEN_x) para representar "vaso presente".
- **START doble función:** el mismo pulsador arranca el sistema (estado 0→1) y confirma operaciones de llenado (2→3) y tapado (4→5), simulando un sensor de nivel y un sensor de fin de carrera respectivamente.

### 7.4 Maqueta

Lo primero fue montar todo el cableado a los pines respectivos de sensores, leds, entradas y salidas. Para este prototipo se uso el driver L298N que recibe la senal del arduino y se extiende a dos out para los motores conectados a unas llantas

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/2a34c1d0-aa0b-41b1-94ef-9cd6ed9b8398" />

Las llantas estan conectadas a los motores y se activan al usar el pulsador de start inicando un led verde. Con el pulsador de stop se detiene el proceso y se prende el led rojo

<img width="1280" height="716" alt="image" src="https://github.com/user-attachments/assets/3c35098f-ffbd-498a-8005-73933143242d" />


El prototipo esta montado con tablas de MDF juntandas al motor y los sensores con silicona, ademas de incluir un sticker de la empresa Lacteos Sabana Centro S.A

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/8ab9c976-3522-4226-892d-f954e002ba3e" />
