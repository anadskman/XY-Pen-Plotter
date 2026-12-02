# XY Pen Plotter
<img width="2560" height="1052" alt="ee8525d2-eddb-4ada-9c49-b861ac378a01" src="https://github.com/user-attachments/assets/d32ae790-8754-4979-8f8e-b6f91852d028" />

## About the Project

The XY Pen Plotter is a machine I'm designing to automatically draw images, text, logos and other designs onto paper. It will have an A3 drawing area (420 × 297mm) and work similarly to a 3D printer, where I can upload a design and the machine follows the paths to draw it using a pen or Spindle.
I'm using a CoreXY movement system with two stepper motors, linear rails and a moving gantry. The Pen Mech uses a lead screw and stepper motor.

## Why I Made It

I wanted to make something more complicated than my usual electronics and 3D printing projects. I've used 3D printers before, so I thought it would be interesting to design a machine that works in a similar way but draws instead of printing.
I also wanted to learn more about CoreXY mechanics, motion systems, motor control and designing electronics in KiCad. The aim is to build something that is reasonably fast and accurate without making it unnecessarily expensive.

## How It Will Work

1. Create or import a design using Inkscape.
2. Convert the design into suitable drawing paths and optimise them using vpype.
3. Export the paths as G-code.
4. Send the G-code to the plotter, which will be running FluidNC on an ESP32.
5. The machine will move the pen around the paper and lift it whenever it needs to move without drawing.

## Mechanical Design

The machine is being designed around an A3 drawing area, using 2040 aluminium extrusions for the main frame and gantry. The movement system uses MGN linear rails, GT2 belts and two NEMA 17 stepper motors.
Most of the brackets, mounts, belt clamps and other smaller parts will be 3D printed. The pen holder is designed to be removable, with a dovetail mounting system so different tool holders can be fitted.

## Electronics
The electronics are being designed around an ESP32 DevKit and three DRV8825 stepper drivers. Two drivers will control the CoreXY movement, while the third will control the Z-axis.

The planned control system also includes:
- 24V power input.
- 24V to 5V buck converter.
- Three stepper motor connections.
- Two mechanical limit switches.
- An optical sensor for the Z-axis.
- Emergency stop and power switch.

I'm laying out the circuit in KiCad and plan to build it using perfboard rather than ordering a custom PCB.

## Software

The plan is to use existing software rather than write everything from scratch.

- **Inkscape:** Creating and importing designs.
- **vpype:** Optimising drawing paths.
- **FluidNC:** Controlling the motors and reading G-code on the ESP32.

The firmware will need to be configured for CoreXY movement, homing, motor steps and the pen-lifting mechanism.

## BOM
| Name | Description | QTY | Cost (EUR) | Link |
|---|---|:---:|:---:|---|
| M6 Heat Inserts | Threaded brass inserts for securing removable printed components | 1 | 4.12 | [AliExpress](https://www.aliexpress.com/item/1005004535859664.html) |
| M5 Bolts | Fasteners for mounting brackets, extrusions and mechanical components | 1 | 1.80 | [AliExpress](https://www.aliexpress.com/item/1005013615608907.html) |
| Pin Headers | Removable electrical connections for the ESP32 and stepper drivers | 1 | 3.48 | [AliExpress](https://www.aliexpress.com/item/1005009909562312.html) |
| NEMA 17 | Stepper motors for the CoreXY X and Y movement | 2 | 12.56 | [AliExpress](https://www.aliexpress.com/item/1005010089137496.html) |
| Stop Button | Emergency stop button for stopping the machine | 1 | 1.74 | [AliExpress](https://www.aliexpress.com/item/1005013374725560.html) |
| LM2596 Buck Converter | Steps down 24V input to 5V for the ESP32 and other electronics | 1 | 0.61 | [AliExpress](https://www.aliexpress.com/item/1005009707539254.html) |
| Optical Endstop | Optical sensor used for Z-axis homing | 1 | 1.70 | [AliExpress](https://www.aliexpress.com/item/32852113543.html) |
| Perfboard | Used to assemble the electronics without ordering a custom PCB | 1 | 3.17 | [AliExpress](https://www.aliexpress.com/item/1005006072226767.html) |
| ESP32 DevKit | Main controller running FluidNC and controlling the motors and sensors | 1 | 4.97 | [AliExpress](https://www.aliexpress.com/item/1005010243973125.html) |
| MGN15H 550mm | Linear rail and carriage for the X-axis, providing support for the moving tool assembly | 1 | 26.28 | [AliExpress](https://www.aliexpress.com/item/1005002992503189.html) |
| MGN12H 450mm | Linear rails and carriages for the Y-axis gantry movement | 2 | 16.60 | [AliExpress](https://www.aliexpress.com/item/1005003696820721.html) |
| 2040V 550mm | Aluminium extrusions used for the frame and moving gantry | 5 | 12.34 | [AliExpress](https://www.aliexpress.com/item/1005004679698586.html) |
| Limit Switches | Mechanical endstop switches for X and Y homing | 2 | Owned | |
| DRV8825 Drivers | Stepper motor drivers for the two CoreXY motors and Z-axis motor | 3 | Owned | |
| Leadscrew | T8 threaded rod used to move the Z-axis vertically | 1 | Owned | |
| T8 Nut | Brass nut that travels along the leadscrew to move the Z-axis | 1 | Owned | |
| Smooth Rods | 8mm guide rods for the Z-axis linear movement | 2 | Owned | |
| Linear Bearings | LM8UU bearings that slide along the smooth rods | 4 | Owned | |
| NEMA 17 Stepper | Stepper motor used to drive the Z-axis leadscrew | 1 | Owned | |
| Leadscrew Coupler | Connects the Z-axis stepper motor shaft to the T8 leadscrew | 1 | Owned | |
| Import Fees | | | 61.58 | |
| Shipping | | | 6.71 | |
| **Total** | *The total is based on the current discounts, which are due to end on December 3rd. Owned components are excluded from the purchase cost.* | | **236.77** | |


## Gallery

| Schematic | PCB | CAD |
| --- | --- | --- |
| <img width="1915" height="1064" alt="Screenshot 2026-11-29 184824" src="https://github.com/user-attachments/assets/1461b86e-b1b6-44c3-be1c-d50d0da26bc5" /> | <img width="835" height="1205" alt="Screenshot 2026-11-30 185448" src="https://github.com/user-attachments/assets/63489bc7-3903-4392-b370-6f4fa6abd47e" /> | <img width="1742" height="1104" alt="Screenshot 2026-11-28 201252" src="https://github.com/user-attachments/assets/8dee8e65-42b9-4d59-8848-c8e2bb159a20" /> |
