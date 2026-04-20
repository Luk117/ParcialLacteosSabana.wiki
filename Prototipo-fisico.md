# 8. Diagrama de Circuito Eléctrico

### Conexiones Arduino UNO

| Pin | Componente | Detalle |
|-----|------------|---------|
| D2 | START_BTN | Pulsador + pull-down 10kΩ |
| D3 | STOP_BTN | Pulsador + pull-down 10kΩ |
| D4 | SEN_LLENADO | OUT sensor IR FC-51 |
| D5 | SEN_TAPADO | OUT sensor IR FC-51 |
| D6 | SEN_SALIDA | OUT sensor IR FC-51 |
| D7 | MOTOR_BANDA | IN1 del L298N |
| D8 | VALVULA | LED amarillo + 330Ω |
| D9 | LUZ_ROJA | LED rojo + 330Ω |
| D12 | PISTON | LED azul + 330Ω |
| D13 | LUZ_VERDE | LED verde + 330Ω |

### Esquemas de Conexión

**Pulsador:**
```
5V ──[PULSADOR]──┬── Pin Dx
                [10kΩ]
                 GND
```

**LED:**
```
Pin Dx ──[330Ω]──[LED]── GND
```

**Motor (L298N):**
```
D7 ── IN1    |  5V ext ── VIN y 12V
GND ── IN2   |  GND ext ── GND (compartido con Arduino)
Motor ── OUT1, OUT2
```

**Sensor FC-51:**
```
5V ── VCC  |  GND ── GND  |  Dx ── OUT
```

---

## 9. Implementación Física

### Materiales

Arduino UNO | 3× sensor IR FC-51 | motorreductor DC 3-9V con llanta | módulo L298N | 2× pulsador momentáneo | LEDs (verde, rojo, amarillo, azul) | resistencias 330Ω (×4) y 10kΩ (×2) | protoboard | cables dupont | cartón kraft | fuente 5V externa.

### Estructura de la Maqueta

Pista lineal de ~60cm × 12cm en cartón kraft con paredes guía laterales. Tres estaciones separadas ~15cm entre sí. Motor con llanta en un extremo como sistema de transporte. Panel de control vertical con botones y LEDs indicadores.

### Pruebas Realizadas

| Prueba | Resultado |
|--------|-----------|
| Arranque con START | ✅ Motor gira, luz verde ON |
| Detección llenado (sensor 1) | ✅ Motor para, LED válvula ON |
| Confirmación llenado (START) | ✅ Motor arranca, válvula OFF |
| Detección tapado (sensor 2) | ✅ Motor para, LED pistón ON |
| Confirmación tapado (START) | ✅ Motor arranca, pistón OFF |
| Detección salida (sensor 3) | ✅ Contador +1, ciclo reinicia |
| Parada de emergencia (STOP) | ✅ Todo OFF, luz roja ON |
| Ciclo completo 3 vasos | ✅ Contador = 3 |

---

## 10. Contribuciones del Equipo

| Miembro | Rol |
|---------|-----|
| Lukas Nieto | Programación Ladder OpenPLC, conexión hardware, pruebas físicas, depuración, wiki (openplc y prototipo) |
| Nicolas Alonso Torres  | Simulación CODESYS, diseño HMI con animaciones, control por tiempo |
| Santiago Contreras| Documentación Wiki, diagramas, validación, edición video |

---

## 11. Uso de Inteligencia Artificial

**IA utilizada:** Claude (Anthropic) — claude.ai

**Temas consultados:** diseño de máquina de estados | estructura Ladder en OpenPLC | depuración de cascada de estados y bobinas SET/RESET | mapeo de pines Arduino UNO en OpenPLC v4 Baremetal | conexión de sensores IR, pulsadores, motor DC con L298N | diseño de maqueta física.


**Validación:** cada respuesta fue verificada mediante pruebas incrementales: primero en simulación (OpenPLC Editor debug), luego en hardware real. Se detectaron y corrigieron errores en el mapeo de pines (glueVars vacío), cascada de estados (EQ al final), y comportamiento de bobinas SET vs normales.

https://claude.ai/share/2da8b42d-265c-448d-aaa0-c10061243a29



*Automatización y Control de Procesos 2026-1 — Universidad de La Sabana*
