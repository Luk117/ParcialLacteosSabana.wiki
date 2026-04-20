
### Automatización Línea de Llenado y Tapado de Yogur — Lácteos Sabana Centro S.A.

Lácteos Sabana Centro S.A. (Sopó, Cundinamarca) produce yogur en vasos de 200 mL. El proceso manual actual requiere dos operarios: uno acciona la válvula de llenado y otro coloca y sella la tapa con un pistón neumático. La automatización busca alcanzar 1.500 vasos/turno y eliminar errores de llenado incompleto.

Ciclo automatizado: vaso llega por banda → sensor detecta → banda para → llenado → banda avanza → sensor detecta → banda para → tapado → banda avanza → sensor detecta → contador incrementa → siguiente vaso.

# Estándares Aplicados

IEC 61131-3 (lenguaje LADDER) | IEC 61131-1 (requisitos generales PLC) | nomenclatura SNAKE_CASE | diseño por máquina de estados finita (FSM) | separación funcional por rungs.


# Requisitos y Restricciones

Requisitos: automatizar con PLC, sensores y actuadores | inicio/parada desde HMI y pulsadores físicos | luces piloto verde (operación) y roja (emergencia) | HMI en CODESYS con animaciones en tiempo real | programación LADDER | prototipo físico con OpenPLC en Arduino UNO | control por tiempo en CODESYS, control por sensores en OpenPLC.
Restricciones: Arduino UNO con OpenPLC Editor v4 (Baremetal) | actuadores simulados con LEDs | alimentación motor vía L298N con fuente externa | sensores IR FC-51 activos en bajo | botón START con doble función (arranque + confirmación).


## Índice

[Proceso de Simulacion (Nicolas y Santiago)](https://github.com/Luk117/ParcialLacteosSabana/wiki/_new#1-descripci%C3%B3n-del-proceso)

[Simulacion de maqueta fisica (Open PLC)](https://github.com/Luk117/ParcialLacteosSabana/wiki/_new#2-requisitos-del-sistema)

[Simulacion de maqueta fisica (Open PLC)](https://github.com/Luk117/ParcialLacteosSabana/wiki/_new#2-requisitos-del-sistema)

