# PCBWay project draft

Title: LogiFlame — Analog LED Flame Effect Without a Microcontroller

Elevator pitch: A compact analog flame effect using three NE555 timers, an LM324 and a D882. No code, just electronics and warm flickering light.

## From a breadboard to a pocket-size flame

LogiFlame began with a simple question: can a few 555 timers create a convincing LED flame effect without an Arduino? The answer became a hands-on learning project in oscillators, analog signal mixing, feedback, PCB layout and tiny SMD soldering.

Three NE555 astables operate at different rates. Resistors mix their outputs and an RC network smooths the transitions. One section of an LM324 controls a D882 transistor using emitter-current feedback, varying the brightness of an external LED bulb. The light pattern is apparently irregular rather than truly random.

The manufactured SMD board worked on its first power-up on 27 October 2026. It was then fitted into a custom translucent enclosure with a battery, separate USB-C charging/power module and switch. Most passive components are 0402, making hand assembly a rewarding challenge.

## Power and build notes

The flame-driver PCB is designed for regulated 5 V. Around 50 mA varying input current was observed by the builder, but average consumption and battery runtime have not been characterized. The external bulb is nominally 3 V / 200 mA and is operated at a lower varying current. The battery module is separate and its exact model and wiring still need documentation.

KiCad files, the extracted BOM, original Gerbers and enclosure CAD are included in the GitHub repository. Please read the reproduction notes, particularly the D882 pinout and sense-resistor rating, before ordering or changing the circuit.

GitHub: https://github.com/SVeneziani/LogiFlame

Designed, assembled and tested by Sergio Veneziani. Development and troubleshooting assistance: OpenAI ChatGPT/Codex.

License for original design contributions: CC BY-NC-SA 4.0. This permits noncommercial reuse under its terms; commercial use requires separate permission. If PCBWay does not offer this license in its selection menu, do not choose a different license as an equivalent: resolve the platform setting first.

## Publication checklist

- Final photos available in `Foto/`; use IMG_3559.jpeg as the cover. A video has not been supplied.
- Confirm the exact battery/USB-C module and how 5 V reaches J1.
- Link the GitHub repository after it is published.
- Select an appropriate electronics/lighting category from the actual available menu.
- Upload the original Gerber ZIP and schematic; enable Gerber download if desired.
