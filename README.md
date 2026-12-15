# 24V-power-supply
120 VAC to 24 VDC linear regulated power supply designed in KiCad featuring bridge rectification, Zener/op-amp feedback regulation, and single-layer routing. Off-board transformer and fuse.

## Specifications
| Parameter | Value / Notes |
| :--- | :--- |
| **Input Voltage** | 120 VAC (via off-board step-down transformer & fuse) |
| **Output Voltage** | 24 VDC |
| **Regulation Topology** | Full-bridge rectifier, 18V Zener reference & op-amp feedback |
| **PCB Layer Count** | 2-layer (F.Cu & B.Cu) (single-sided routing on F.Cu) |
| **EDA Tool** | KiCad 10.0.6 |

## Schematic
<img width="1072" height="453" alt="Screenshot 2026-12-14 at 1 02 19 PM" src="https://github.com/user-attachments/assets/17254d0b-1c0b-4759-947f-c5d5e704922e" />

## 3D Layout
<img width="1127" height="474" alt="Screenshot 2026-12-15 at 6 35 42 PM" src="https://github.com/user-attachments/assets/827b3d5c-f600-4956-b739-0c75400ffa7d" />

## Safety Disclaimer
This design interfaces directly with 120 VAC mains voltage, which carries a risk of electric shock, fire, or injury. These files are shared strictly for educational purposes. Always follow proper safety practices when building or testing mains-powered equipment.

## License 
CERN Open Hardware Licence Version 2. See LICENSE.md for more information.
