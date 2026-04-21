## Entorno de Simulación

La validación a nivel de simulación se realizó en **CODESYS V3.5**, verificando la lógica Ladder completa y el comportamiento del HMI antes de pasar al prototipo físico con hardware real.

## Lógica Ladder Implementada

La lógica se estructuró en **tres bloques** y **21 rungs** usando una variable entera `ESTADO` (INT, valor inicial 0) para controlar la secuencia del proceso.