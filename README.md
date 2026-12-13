# 48V Power Distribution Board

My Round 1 electronics task. It takes 48 V in and gives five outputs using buck converters. Made in KiCad 10, 2-layer board.

## Outputs

| Rail | Output | IC |
| :--- | :--- | :--- |
| 1 | 28 V, 5 A | TPS54560B |
| 2 | 12 V, 4 A | TPS54560B |
| 3 | 24 V, 0.82 A | TPS54360B |
| 4 | 5 V, 1 A | TPS54360B |
| 5 | 5 V, 2.5 A (separate from rail 4) | TPS54360B |

The input goes through a 10 A fuse, a TVS diode, and two 100 µF capacitors before reaching the five buck converters.

## Schematic

![Schematic](schematic.png)

## 3D Renders

| Top | Bottom Angle | Bottom |
| :---: | :---: | :---: |
| ![Top](48V_Multi_Rail_PDB_Top.png) | ![Angle](48V_Multi_Rail_PDB_Bottom_Angle.png) | ![Bottom](48V_Multi_Rail_PDB_Bottom.png) |

*(Note: Inductors, fuse, D1, and D2 show only pads because there is no 3D model assigned for them.)*

## IC Selection

I used the **TPS54560B** (5 A) for the 28 V and 12 V rails because they need the most current, and the **TPS54360B** (3.5 A) for the other three. Both work up to 60 V and have the switching MOSFET built in.

They also share the same pinout, allowing me to draw one buck stage, copy it, and adjust the component values. The switching frequency is set to about 400 kHz (243 kΩ on the RT pin).

## Feedback Resistors

The reference voltage is $0.8\text{ V}$, calculated using:

$$V_{\text{OUT}} = 0.8 \times \left(1 + \frac{R_{\text{top}}}{R_{\text{bottom}}}\right)$$

I fixed $R_{\text{bottom}}$ at $10.2\text{ k}\Omega$ and calculated $R_{\text{top}}$ for each rail:

* **28 V:** $10.2\text{ k}\Omega \times (28 / 0.8 - 1) = 346.8\text{ k}\Omega$ → used **$348\text{ k}\Omega$**, gives **$28.09\text{ V}$**
* **12 V:** $10.2\text{ k}\Omega \times (12 / 0.8 - 1) = 142.8\text{ k}\Omega$ → used **$143\text{ k}\Omega$**, gives **$12.02\text{ V}$**
* **24 V:** $10.2\text{ k}\Omega \times (24 / 0.8 - 1) = 295.8\text{ k}\Omega$ → used **$294\text{ k}\Omega$**, gives **$23.86\text{ V}$**
* **5 V:** $10.2\text{ k}\Omega \times (5 / 0.8 - 1) = 53.55\text{ k}\Omega$ → used **$53.6\text{ k}\Omega$**, gives **$5.00\text{ V}$**

## Layout

High-current paths use filled copper zones. The bottom layer is a solid ground plane stitched with vias. ERC and DRC both pass with 0 errors. Minimum drill size is set to 0.2 mm for the thermal vias under the ICs.

## Not Checked Yet

* Board is not yet built or physically tested.
* Compensation values are only calculated, not simulated.
* Inductor, 100 µF capacitor, and fuse footprints need to be verified against real part datasheets.
* The ICs are rated up to 60 V, and the selected TVS diode can clamp above that threshold.
* The 28 V rail may experience thermal dissipation issues under full load.
