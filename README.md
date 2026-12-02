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
| Name          | Description                                                       | QTY | Cost(EUR)  | Link |
|-----------------|-------------------------------------------------------------------|-----|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| M6 Heat Inserts |                                                                   | 1   | 4.12       | https://www.aliexpress.com/item/1005004535859664.html?aem_p4p_detail=2026120111504619229679962391140003621114&pdp_ext_f=%7B%22order%22%3A%224024%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&search_p4p_id=2026120111504619229679962391140003621114_4 |
| M5 Bolts        |                                                                   | 1   | 1.80       | https://www.aliexpress.com/item/1005013615608907.html?pdp_ext_f=%7B%22order%22%3A%22-1%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D |
| Pin Headers     |                                                                   | 1   | 3.48       | https://www.aliexpress.com/item/1005009909562312.html?pdp_ext_f=%7B%22order%22%3A%22311%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D |
| Nema 17         |                                                                   | 2   | 12.56      | https://www.aliexpress.com/item/1005010089137496.html?pdp_ext_f=%7B%22order%22%3A%222037%22%2C%22eval%22%3A%221%22%2C%22orig_sl_item_id%22%3A%221005010089137496%22%2C%22orig_item_id%22%3A%221005009109261550%22%2C%22fromPage%22%3A%22search%22%7D |
| Stop Button     |                                                                   | 1   | 1.74       | https://www.aliexpress.com/item/1005013374725560.html?pdp_ext_f=%7B%22order%22%3A%221%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D |
| LM2596 Buck Con |                                                                   | 1   | 0.61       | https://www.aliexpress.com/item/1005009707539254.html?pdp_ext_f=%7B%22order%22%3A%2210%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D |
| Optical Endstop |                                                                   | 1   | 1.70       | https://www.aliexpress.com/item/32852113543.html?pdp_ext_f=%7B%22order%22%3A%2226%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D |
| Perfboard       |                                                                   | 1   | 3.17       | https://www.aliexpress.com/item/1005006072226767.html?aem_p4p_detail=2026112805384615036060688755520001413494&pdp_ext_f=%7B%22order%22%3A%22224%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&search_p4p_id=2026112805384615036060688755520001413494_13 |
| Esp32 Dev       |                                                                   | 1   | 4.97       | https://www.aliexpress.com/item/1005010243973125.html?spm=a2g0o.cart.0.0.26ce38daONk9eu&mp=1&pdp_npi=6%40dis%21EUR%21EUR%205.59%21EUR%204.97%21%21EUR%204.88%21%21%21%400b8848e317961552490672363e0f61%2112000051658431217%21ct%21IE%212650473942%21%211%210%21 |
| MGN15H 550mm    |                                                                   | 1   | 26.28      | https://www.aliexpress.com/item/1005002992503189.html?spm=a2g0o.cart.0.0.26ce38dalFmQz4&mp=1&pdp_npi=6%40dis%21EUR%21EUR%2048.66%21EUR%2026.28%21%21EUR%2024.75%21%21%21%400b8848e317961553642485598e0f61%2112000025104955257%21ct%21IE%212650473942%21%211%210%21 |
| MGN12H 450mm    |                                                                   | 2   | 16.60      | https://www.aliexpress.com/item/1005003696820721.html?spm=a2g0o.cart.0.0.26ce38dalFmQz4&mp=1&pdp_npi=6%40dis%21EUR%21EUR%2030.75%21EUR%2016.60%21%21EUR%2015.64%21%21%21%400b8848e317961553642485598e0f61%2112000026841821259%21ct%21IE%212650473942%21%212%210%21 |
| 2040V 550mm     |                                                                   | 5   | 12.34      | https://www.aliexpress.com/item/1005004679698586.html?spm=a2g0o.cart.0.0.26ce38daPoEf6Q&mp=1&pdp_npi=6%40dis%21EUR%21EUR%2024.67%21EUR%2012.34%21%21EUR%2011.62%21%21%21%400b8848e317961556229614283e0f61%2112000030075377745%21ct%21IE%212650473942%21%215%210%21 |
| _Import Fees_   |                                                                   |     | _61.58_    | |
| _Shipping_      |                                                                   |     | _6.71_     | |
| Total           | _A little lower as Discounts are currently applied until dec 3rd_ |     | **236.77** | |

## Gallery

| Schematic | PCB | CAD |
| --- | --- | --- |
| <img width="1915" height="1064" alt="Screenshot 2026-11-29 184824" src="https://github.com/user-attachments/assets/1461b86e-b1b6-44c3-be1c-d50d0da26bc5" /> | <img width="835" height="1205" alt="Screenshot 2026-11-30 185448" src="https://github.com/user-attachments/assets/63489bc7-3903-4392-b370-6f4fa6abd47e" /> | <img width="1742" height="1104" alt="Screenshot 2026-11-28 201252" src="https://github.com/user-attachments/assets/8dee8e65-42b9-4d59-8848-c8e2bb159a20" /> |
