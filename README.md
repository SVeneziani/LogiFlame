# LogiFlame

![LogiFlame — completed working prototype](Foto/IMG_3559.jpeg)

[PCBWay project and PCB ordering](https://www.pcbway.com/project/shareproject/LogiFlame_Analog_LED_Flame_Effect_Without_a_Microcontroller_bb357984.html)

**An analog LED flame effect. Three timers, no microcontroller, no firmware.**

LogiFlame is a compact flame-effect driver designed and built by **Sergio Veneziani**. Three NE555 oscillators run at different rates. Their outputs are weighted and filtered, then an LM324 and a D882 regulate the LED current. The result is a flickering light pattern with apparent irregularity; it is not a true random generator.

[Documentazione italiana](README.it.md) · [Schematic](docs/LogiFlame.svg) · [BOM](hardware/BOM.csv) · [Hardware notes](docs/HARDWARE.md)

## Tested prototype

The builder reports that the manufactured SMD PCB worked on its first power-up on 27 October 2026. The finished build includes a rechargeable battery, an external USB-C charging/power module, a switch and a custom translucent enclosure. The charger/power module is separate from the flame-driver PCB.

The intended PCB input is **regulated 5 V**. Operation observed at 3.7 V is an experiment, not a guaranteed operating specification for the bipolar NE555. A reading around 50 mA was observed by the builder; this is not a characterized average or a guaranteed battery-runtime figure.

## Hardware

- Three NE555 timers in SOIC-8.
- One LM324 in SOIC-14; one amplifier section is used.
- One D882 NPN transistor in SOT-89.
- Predominantly 0402 metric-1005 resistors and ceramic capacitors.
- External nominal 3 V / 200 mA LED bulb. Rated current is not the current necessarily supplied by this circuit.
- Two-layer PCB, 5 V input and external LED connection.

The three oscillator frequencies are nominally about 0.69, 2.08 and 6.87 Hz using ideal timing values. Capacitor tolerance and ceramic DC-bias effects change the actual rates.

[Build photographs](Foto/README.md)

## Files

- `hardware/kicad/`: editable KiCad 10 project snapshot.
- `hardware/gerber/`: original fabrication outputs; the original order ZIP is also retained.
- `hardware/BOM.csv`: component values and footprints extracted from the current schematic.
- `docs/`: schematic export, connections and verification notes.
- `enclosure/`: Fusion source and STEP/STL exports supplied with the project.
- `pcbway/`: English presentation text prepared for PCBWay.

See the hardware notes before reproducing the design, especially the D882 pinout, sense-resistor power rating and the distinction between original Gerbers and later schematic metadata. The working prototype is evidence of one build; it is not a specification for every LED or battery module.

## Credits and licensing

Design, PCB layout, soldering, enclosure and bench testing: **Sergio Veneziani**. Development and troubleshooting assistance: OpenAI ChatGPT/Codex.

Original design contributions are shared under **CC BY-NC-SA 4.0**, following LogiVOX. Commercial use requires separate permission. This noncommercial license is not an open-source-hardware license under the OSHWA definition. See [LICENSE.md](LICENSE.md) for scope and third-party exclusions.


## Related project

[LogiStar](https://github.com/SVeneziani/LogiStar) adapts the LogiFlame circuit for a 3D-printed Christmas star with two warm-white LED bulbs.
