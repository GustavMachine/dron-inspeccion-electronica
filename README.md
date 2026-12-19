# Electrónica de un dron para inspeccionar túneles mineros

Dos placas diseñadas en KiCad 10 para un dron que mide gases e ilumina y fotografía las paredes de túneles mineros.

> **Estado: diseño.** Ninguna placa está fabricada ni probada físicamente. Es un rediseño de diciembre de 2026, hecho con ayuda de IA, posterior a la tesis original.

## Ver en el navegador

| Placa | Ver PCB y esquemático | Documentos |
|---|---|---|
| **Integrada**: energía, luces y microcontrolador STM32G474 | [Abrir en KiCanvas](https://kicanvas.org/?repo=https://github.com/GustavMachine/dron-inspeccion-electronica/tree/main/placa_integrada) | [Esquemático](placa_integrada/Esquematico.pdf) · [PCB, cara superior](placa_integrada/PCB_cara_superior.pdf) · [PCB, cara inferior](placa_integrada/PCB_cara_inferior.pdf) |
| **Gases**: CO, H₂S, CH₄, CO₂, temperatura y humedad | [Abrir en KiCanvas](https://kicanvas.org/?repo=https://github.com/GustavMachine/dron-inspeccion-electronica/tree/main/placa_gases) | [Esquemático](placa_gases/Esquematico.pdf) · [PCB, cara superior](placa_gases/PCB_cara_superior.pdf) · [PCB, cara inferior](placa_gases/PCB_cara_inferior.pdf) |

En KiCanvas se abre primero el PCB. El icono de carpeta muestra las hojas del esquemático; en la placa integrada, la hoja 1 es un mapa de todas las demás. Para ver los datos de una pieza en el esquemático, hacer doble clic sobre ella.

KiCanvas todavía no muestra la lista de redes de los archivos de KiCad 10.

## Placa integrada

116 × 92 mm, 4 capas. El esquemático tiene una hoja por función, con una explicación corta en cada una. En el PCB, las zonas y los conectores llevan rótulos que son solo una guía y no se fabrican.

![Placa integrada](placa_integrada/PCB_vista_3D.png)

## Placa de gases

74 × 54 mm, 4 capas. Los sensores van arriba y la electrónica, abajo.

![Placa de gases](placa_gases/PCB_vista_3D.png)

## Abrir en KiCad

Se necesita KiCad 10.

- **Integrada:** `placa_integrada/placa_integrada.kicad_pro`.
- **Gases, PCB:** `placa_gases/placa_gases.kicad_pro`.
- **Gases, esquemático:** `placa_gases/placa_gases_redibujada.kicad_pro`. Es el mismo circuito del PCB, redibujado para que se entienda. No usarlo para actualizar el PCB, porque los nombres de sus conexiones internas son distintos.

Los archivos `.step` son los modelos 3D de cada placa y se pueden abrir en Autodesk Viewer.

## Revisión

- KiCad: 0 errores de reglas y 0 pistas sin conectar en las dos placas. Eso indica que se cumplen las reglas de diseño, **no que el circuito funcione**.
- Antes de fabricar la de gases: elegir los zócalos de los sensores y corregir su taladro, que hoy es estimado.
- Placa integrada: el esquemático y el PCB tienen las mismas 236 piezas y las mismas conexiones. Quedan 2 avisos en KiCad: las señales ADS1_RDY y ADS2_RDY llegan al microcontrolador, pero el cable de la placa de gases no las lleva.
- Falta una revisión manual completa de las dos placas.
