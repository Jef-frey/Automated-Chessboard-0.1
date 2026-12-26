# Automated-Chessboard-0.1
## Introduction
The goal of this project is to build a functional prototype for an automated chessboard that uses PCB coil to move a piece of magnet around, the prototype will contain 4 x 4 coils. Final design will have 16 x 16 coils.  
<img width="899" height="352" alt="image" src="https://github.com/user-attachments/assets/6774359b-bb29-4cbb-a072-748f7c3d7a56" />

## Specifications
1. USB A input will be used
   - A widely supported communication method is needed
   - A way to supply 5V for the ICs is needed
   - USB A port is used for ease of assemble
2. 12V barrel jack input will be used
   - PCB coils need more power than USB can provide
   - A 120VAC to 12VDC adapter is available for me
3. USB-to-UART communication will be used for the controller
   - USB is too complex for the task needed
4. 2 PCB boards will be used
   - PCB coils need 8 layers, but it's too expensive and unnecessary for the rest of the design, the rest needs no more than 4 layers.
5. (Optional) Customizable PCB coils voltage
   - controller will control the voltage of PCB coils, but for this prototype the voltage will be set to 6V 

## Power module
A buck converter circuit will be used to convert 12V to 6V<br/>
Maximum current draw is expected to be 300mA<br/>
Current ripple is set to be 60mA<br/>
Peak current is 360mA<br/><br/>

RT8110BGJ8 selected as power IC<br/>
Parameters:
- supports an input voltage of 10V to 28V
- switching frequency of 400kHz
Components will be selected based on values listed in [1] <br/>

DMN3061SVTQ selected as nMOS switches<br /> 
Parameters:
- V<sub>DS</sub> = 30V
- Q = 3.5nC when V<sub>GS</sub> = 4.5V
- R<sub>DS</sub>(ON) = 41mΩ to 100mΩ

SMDRI127-101MT selected as inductor <br />
Parameters:
- inductance = 100uH
- Current Rating = 1.7A
- Saturation Current = 3.5A	
- DCR = 220mΩ

0805B274K500NT selected as output capacitor <br />
Parameters:
- capacitance = 270nF
- voltage rating = 50V
- DF = 0.035

Voltage ripple is calculated to be 72.5mV<br />

CUS10S30,H3F selected as bootstrapping diode<br/>
Parameters:
- DC reverse voltage = 20V
- Forward voltage = 230mV@100mA
- I<sub>FSM</sub> = 5A

0805B123K500CT selected as bootstrapping capacitor
Parameters:
- Capacitance = 12nF
- Voltage rating = 50V

## Background
A prototype of 8 layers 4x4 PCB coils board have been made, parameters for the PCB coils will be taken from that board.

## Reference
[1] https://www.lcsc.com/datasheet/C27917.pdf
