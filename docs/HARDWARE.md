# Hardware and reproduction notes

## Connections

- J1 pin 1: +5 V; pin 2: GND.
- D1 pin 2: LED anode / +5 V; pin 1: LED cathode / collector.
- Q1: board expects pin 1 base, pin 2 collector (including tab), pin 3 emitter. Check the exact D882 supplier datasheet: the name alone does not establish package pinout.
- LM324 section C: pin 10 command, pin 9 feedback, pin 8 drive; supply pins 4 and 11.

R8/R9/R11 mix the oscillator outputs. R7 and C10 form the command filtering network. U4 drives Q1 through R12. R10 and C11 form the feedback/compensation network; R14 connects base to emitter. R13 is the 1-ohm sense resistor. In regulation, emitter current is approximately command voltage / R13; collector current is slightly lower due to base current. This relationship applies only while supply and output headroom allow regulation.

## Component selection

The BOM preserves the source values. U1–U3 have inherited symbol value `NE555P` but SOIC-8 footprints: purchase the appropriate SMD ordering code, not DIP parts. Choose capacitors by actual capacitance, voltage rating, dielectric and DC-bias behavior; 10 uF in 0402 does not imply 10 uF in circuit.

R13 is labelled `1R 1% / 0.25W` in the schematic but has a standard 0402 footprint. The footprint does not prove a 0.25 W rating. Select a resistor by its actual datasheet and operating current; power is I²R. At 50 mA resistor current this would be 2.5 mW, while at 200 mA it would be 40 mW. Total supply current is not automatically equal to resistor current. Do not promise 200 mA continuous output without verifying the complete stage and thermal behavior.

## Battery and enclosure

The PCB is a 5 V flame driver, not a battery charger. The completed prototype uses a separate USB-C module and cell. The exact module, its output voltage, battery protection, charge-current setting and operation while charging have not been identified in the published source files. Confirm these before reproducing the battery subsystem. The casing is not documented as waterproof.

Fusion, STEP and STL files are provided as design references. The STEP assembly and STL may require splitting into printable parts. Print orientation, tolerances, hardware sizes and final filament settings are not yet documented. `18650-SolarCharger.3mf` in the original working folder was excluded because its relationship to this enclosure is not established.

## Verification on 4 November 2026

KiCad 10 ERC: zero violations. PCB DRC: zero errors and zero unconnected items after an in-memory zone refill. One library warning: the local logo footprint library is not available. Schematic parity reports nine warnings: repeated/unlinked references on four mechanical mounting-hole footprints and two display-value differences on J1/D1. No electrical connectivity mismatch is reported. Some rule types are disabled in the supplied project; inspect the included JSON report for the exact check scope.

The schematic was saved later than the board/Gerbers. Original fabrication outputs are retained as ordered, not silently regenerated from a later source. This repository does not claim a byte-for-byte regenerated fabrication release.

The prototype working on the bench is a builder-reported result. Battery life, maximum current and environmental ratings have not been characterized.
