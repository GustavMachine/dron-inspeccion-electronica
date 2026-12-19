# Electrónica de un dron para inspeccionar túneles mineros

Dos placas diseñadas en KiCad 10 para un dron que mide gases e ilumina y fotografía las paredes de túneles mineros.

> **Estado: diseño.** Ninguna placa está fabricada ni probada físicamente. Es un rediseño de diciembre de 2026, hecho con ayuda de IA, posterior a la tesis original.

## Ver en el navegador

| Placa | Ver PCB y esquemático | Documentos |
|---|---|---|
| **Integrada**: energía, luces y microcontrolador STM32G474 | [Abrir en KiCanvas](https://kicanvas.org/?repo=https://github.com/GustavMachine/dron-inspeccion-electronica/tree/main/placa_integrada) | [Esquemático](placa_integrada/Esquematico.pdf) · [PCB, cara superior](placa_integrada/PCB_cara_superior.pdf) · [PCB, cara inferior](placa_integrada/PCB_cara_inferior.pdf) |
| **Gases**: CO, H₂S, CH₄, CO₂, temperatura y humedad | [Abrir en KiCanvas](https://kicanvas.org/?repo=https://github.com/GustavMachine/dron-inspeccion-electronica/tree/main/placa_gases) | [Esquemático](placa_gases/Esquematico.pdf) · [PCB, cara superior](placa_gases/PCB_cara_superior.pdf) · [PCB, cara inferior](placa_gases/PCB_cara_inferior.pdf) |

En KiCanvas, el icono de carpeta cambia entre el PCB y las hojas del esquemático. Para ver los datos de una pieza en el esquemático, hacer doble clic sobre ella.

KiCanvas todavía no muestra la lista de redes de los archivos de KiCad 10.

## Placa integrada

116 × 92 mm, 4 capas.

![Placa integrada](placa_integrada/PCB_vista_3D.png)

## Placa de gases

74 × 54 mm, 4 capas. Los sensores van arriba y la electrónica, abajo.

![Placa de gases](placa_gases/PCB_vista_3D.png)

## Abrir en KiCad

Se necesita KiCad 10.

- **Integrada:** `placa_integrada/placa_integrada.kicad_pro`. Su esquemático incluye también la hoja de gases.
- **Gases, PCB:** `placa_gases/placa_gases.kicad_pro`.
- **Gases, esquemático:** `placa_gases/placa_gases_redibujada.kicad_pro`. Es el mismo circuito de la hoja de gases, redibujado para que se entienda. No usarlo para actualizar el PCB: ese se generó desde el esquemático de la placa integrada.

Los archivos `.step` son los modelos 3D de cada placa y se pueden abrir en Autodesk Viewer.

## Revisión

- KiCad: 0 errores de reglas y 0 pistas sin conectar en las dos placas. Eso indica que se cumplen las reglas de diseño, **no que el circuito funcione**.
- Antes de fabricar la de gases: elegir los zócalos de los sensores y corregir su taladro, que hoy es estimado.
- Falta una revisión manual completa de las dos placas.
