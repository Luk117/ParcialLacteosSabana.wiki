<html>
<body>
<!--StartFragment-->


R1 | Automatizar el proceso usando PLC, sensores y actuadores

R2 | Permitir inicio y parada de emergencia desde HMI y pulsadores físicos

R3 | Indicar estado del sistema mediante luces piloto (verde: en operación, roja: anomalía/parado)

R4 | HMI en CODESYS con animaciones en tiempo real de cada etapa

R5 | Programación en lenguaje LADDER con aproximación de proceso controlado por tiempo (CODESYS)

R6 | Prototipo físico con OpenPLC sobre Arduino UNO

R7 | Prototipo físico usa aproximación de proceso controlado por sensores

<!--EndFragment-->
</body>
</html>

Plataforma de control: Arduino UNO con OpenPLC Editor (Autonomy v4), modo Baremetal.

Lenguaje de programación: exclusivamente LADDER.

Número de entradas digitales disponibles: máximo 6 en Arduino UNO bajo OpenPLC (%IX0.0 a %IX0.5).

Número de salidas digitales disponibles: pines D2–D13 mapeables como %QX0.x.

Un solo botón START/STOP: el botón START cumple doble función: arrancar el sistema y confirmar operaciones de llenado y tapado.

Simulación de actuadores: en el prototipo físico, la válvula y el pistón se simulan con LEDs (amarillo y azul respectivamente) por restricciones de costo y seguridad.

Alimentación del motor: el módulo L298N se alimenta con fuente externa de 5V para no sobrecargar el Arduino.

Sensores IR FC-51: la señal de detección es activa en bajo (LOW = objeto detectado), por lo que se usan contactos NC en el Ladder.

Sin pantalla física: el contador de producción y el estado del sistema se monitorean mediante debug en OpenPLC Editor conectado por USB.