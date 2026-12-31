# Automated-Chessboard-0.1
## Introduction
The goal of this project is to build a functional prototype for an automated chessboard that uses PCB coil to move a piece of magnet around, the prototype will contain 4 x 4 coils. Final design will have 16 x 16 coils.  
<img width="895" height="350" alt="image" src="https://github.com/user-attachments/assets/5a43bcea-5eac-47cc-8d22-7595ca961399" />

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
     
## Background
A prototype of 8 layers 4x4 PCB coils board have been made, parameters for the PCB coils will be taken from that board.

## Power module
A buck converter circuit will be used to convert 12V to 6V<br/>
Maximum current draw for the PCB coils is expected to be 300mA<br/>
Current ripple is set to be 60mA<br/>
Peak current is 360mA<br/><br/>

RT8110BGJ8 selected as power IC<br/>
Components will be selected based on values listed in [1] <br/>

Output voltage ripple is calculated to be 72.5mV<br />
<img width="1111" height="650" alt="image" src="https://github.com/user-attachments/assets/6cbf14ad-4ce2-465d-b3ed-93178c70fcb0" />

## Control Module
PC will transmit signal to device using USB port, then a USB-to-UART IC will communicate with the MCU. MCU will use a 4-to-16 decoder and Darlington transistors to switch PCB coils on and off.<br/>
In the final project the number of ICs will greatly increase and may require power than an USB can provide.
<img width="1003" height="832" alt="image" src="https://github.com/user-attachments/assets/8a2290fa-dfb2-42c2-b5bb-53d4000fafcd" />

## Test Plan
1. Power output of the power module will be measured with a test pad, output is expected to be between 5V to 7V
2. USB-to-UART communication will be tested by sending 'Hello World' to MCU and having the MCU echo the string back, a 3 pin connector will also be added to read the UART messages if debugging is needed
3. A piece of magnet will be placed at the corner of the PCB coil board, MCU will then control it to traverse through all cells on the board.

## Reference
[1] https://www.lcsc.com/datasheet/C27917.pdf<br/>
[2] https://www.ti.com/lit/an/slva157/slva157.pdf
