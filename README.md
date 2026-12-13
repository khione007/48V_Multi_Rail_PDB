# 48V Power Distribution Board

My Round 1 electronics task. It takes 48 V in and gives five outputs using buck converters. Made in KiCad 10, 2 layer board.

## Outputs

| Rail | Output | IC |
|---|---|---|
| 1 | 28 V, 5 A | TPS54560B |
| 2 | 12 V, 4 A | TPS54560B |
| 3 | 24 V, 0.82 A | TPS54360B |
| 4 | 5 V, 1 A | TPS54360B |
| 5 | 5 V, 2.5 A (separate from rail 4) | TPS54360B |

The input goes through a 10 A fuse, a TVS diode and two 100 uF capacitors before reaching the five bucks.

## Schematic

![Schematic](images/schematic.png)

## 3D renders

![Top](images/48V_Multi_Rail_PDB_Top.png)
![Angle](images/48V_Multi_Rail_PDB_Bottom_Angle.png)
![Bottom](images/48V_Multi_Rail_PDB_Bottom.png)

(Inductors, fuse, D1 and D2 show only pads because there is no 3D model for them.)

## IC selection

I used the TPS54560B (5 A) for the 28 V and 12 V rails because they need the most current, and the TPS54360B (3.5 A) for the other three. Both work up to 60 V and have the switch built in.

They also have the same pinout, so I could draw one buck, copy it and change the values. Switching frequency is about 400 kHz (243k on the RT pin).

## Feedback resistors

The reference voltage is 0.8 V, so

VOUT = 0.8 x (1 + Rtop/Rbottom)

I fixed Rbottom at 10.2k and found Rtop for each rail:

- 28 V: 10.2k x (28/0.8 - 1) = 346.8k, used 348k, gives 28.09 V
- 12 V: 10.2k x (12/0.8 - 1) = 142.8k, used 143k, gives 12.02 V
- 24 V: 10.2k x (24/0.8 - 1) = 295.8k, used 294k, gives 23.86 V
- 5 V: 10.2k x (5/0.8 - 1) = 53.55k, used 53.6k, gives 5.00 V

## Layout

High current paths are filled copper areas. Bottom layer is ground, connected with vias. ERC and DRC show 0 errors. Minimum drill is set to 0.2 mm for the vias under the ICs.

## Not checked yet

- Board is not built or tested.
- Compensation values are only calculated, not simulated.
- Inductor, 100 uF capacitor and fuse footprints need to be matched with real parts.
- The ICs are rated 60 V and the TVS can clamp above that.
- 28 V rail may get hot.
