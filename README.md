# 4-Bit Adder/Subtractor on the DE2-115 FPGA
**ECE 221 Digital Logic Design · Lab 4 · Valparaiso University · Fall 2026**

> **Key result:** 6 of 6 calculations correct in Questa

Rebuilt the Design Project 3 adder/subtractor as a Quartus block diagram, simulated six calculations in Questa and programmed it onto the DE2-115's Cyclone IV E FPGA. Every 4-bit result was correct, and the two answers outside the -8 to +7 range showed why the design needs an overflow flag.

## Report
- 📄 [Full report (PDF)](Guerrero_ECE221_Lab4_Altera_Adder_Subtractor_DE2-115.pdf)

## Figures

### Schematic: 4-bit adder/subtractor as a Quartus block diagram
![4-bit adder/subtractor as a Quartus block diagram](Lab4_Quartus_Block_Diagram.jpg)

### Schematic: Full adder plus cell with the MODE-controlled inverter
![Full adder plus cell with the MODE-controlled inverter](Lab4_Full_Adder_Plus_Cell.jpg)

### Waveform: Questa simulation of the six test calculations
![Questa simulation of the six test calculations](Lab4_Questa_Waveform.jpg)

## Tools
Quartus Prime, Questa, FPGA

---

**Austin Guerrero** · Electrical Engineering, Valparaiso University (Christ Honors College)  
Portfolio: [austinguerrero.dev](https://austinguerrero.dev) · LinkedIn: [in/guerrero-austin](https://www.linkedin.com/in/guerrero-austin)
