# Arduino-H-Bridge-Inverter-using-MOSFETs
This project demonstrates the design and simulation of an Arduino-based H-Bridge inverter circuit using MOSFET transistors and a transformer in Proteus. The Arduino Uno generates switching signals to convert DC voltage into AC output.

## Repository files

- [Proteus simulation](Solar%20Inventer.pdsprj) contains the schematic and simulation project.
- [Arduino sketch](Arduino_Code.ino) contains the AVR Timer1 interrupt routine that alternates the bridge command states.
- [License](LICENSE) covers the repository.

The sketch uses AVR registers directly. Timer behavior depends on the simulated microcontroller and clock configuration. The repository documents a simulation and includes no measured output or hardware qualification results.
