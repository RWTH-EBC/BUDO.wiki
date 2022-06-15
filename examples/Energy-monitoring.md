# Example of energy monitoring of a dwelling

![Image of meters of a dwelling](./images/examples-balancing.png "Image of meters of a dwelling (water, electrical, cooling energy, heating energy)")

| Number | category | assignment | specification | BUDO |
| --- | --- | --- | --- | --- |
| 1 | subsubsystem | meter | water | MET+WS |
| 1 (example 1) | signal type | measured value | volume flow | MEA+VF |
| 1 (example 2) | signal type | measured value | water quantity | MEA+WS |
| 1 (example 3) | signal type | measured value | water quantity | MEA+WS |
| 1 (example 3) | signal type 2nd specification | summed/cumulated | - | SUM |
| 2 | subsubsystem | meter | electrical | MET+EL |
| 2 (example 1) | signal type | measured value | active energy | MEA+EN.ACT |
| 2 (example 2) | signal type | measured value | active power | MEA+POW.ACT |
| 2 (example 3) | signal type | measured value | apparent electrical energy | MEA+EN.AP |
| 2 (example 4) | signal type | measured value | apparent electrical power | MEA+POW.AP |
| 2 (example 5) | signal type | measured value | complex power | MEA+POW.CMX |
| 2 (example 6) | signal type | measured value | current angle | MEA+CUR.AN |
| 2 (example 7) | signal type | measured value | current imbalance | MEA+CUR.IMB |
| 2 (example 8) | signal type | measured value | current magnitude | MEA+CUR.MAG |
| 2 (example 9) | signal type | measured value | electric charge | MEA+EL.CRG |
| 2 (example 10) | signal type | measured value | electric conductance | MEA+CONDC |
| 2 (example 11) | signal type | measured value | electric current | MEA+EL.CUR |
| 2 (example 12) | signal type | measured value | electric voltage | MEA+V |
| 2 (example 13) | signal type | measured value | electrical energy | MEA+EN.EL |
| 2 (example 14) | signal type | measured value | electrical energy | MEA+EN.EL |
| 2 (example 14) | signal type 2nd specification | summed/cumulated | - | SUM |
| 2 (example 15) | signal type | measured value | electrical power | MEA+POW.EL |
| 2 (example 16) | signal type | measured value | electrical reactive energy | MEA+EN.REA |
| 2 (example 17) | signal type | measured value | electrical reactive power | MEA+POW.REA |
| 2 (example 18) | signal type | measured value | total harmonic current distortion | MEA+THDC |
| 2 (example 19) | signal type | measured value | voltage angle | MEA+V.AN |
| 2 (example 20) | signal type | measured value | voltage imbalance | MEA+V.IMB |
| 2 (example 21) | signal type | measured value | voltage magnitude | MEA+V.MAG |
| 3 | subsubsystem | meter | chill | MET+CH |
| 3 (example 1) | medium | water | chill | WS+CH |
| 3 (example 1) | signal type | measured value | temperature | MEA+T |
| 3 (example 1) | medium 2nd specification | flow | - | FLO |
| 3 (example 2) | medium | water | chill | WS+CH |
| 3 (example 2) | signal type | measured value | temperature | MEA+T |
| 3 (example 2) | medium 2nd specification | return flow | - | RET |
| 3 (example 3) | medium | water | chill | WS+CH |
| 3 (example 3) | signal type | measured value | volume flow | MEA+VF |
| 3 (example 4) | medium | water | chill | WS+CH |
| 3 (example 4) | signal type | measured value | cooling energy | MEA+EN.C |
| 3 (example 5) | medium | water | chill | WS+CH |
| 3 (example 5) | signal type | measured value | cooling power | MEA+POW.C |
| 4 | subsubsystem | meter | heat | MET+H |
| 4 (example 1) | medium | water | heat/hot | WS+H |
| 4 (example 1) | signal type | measured value | temperature | MEA+T |
| 4 (example 1) | medium 2nd specification | flow | - | FLO |
| 4 (example 2) | medium | water | heat/hot | WS+H |
| 4 (example 2) | signal type | measured value | temperature | MEA+T |
| 4 (example 2) | medium 2nd specification | return flow | - | RET |
| 4 (example 3) | medium | water | heat/hot | WS+H |
| 4 (example 3) | signal type | measured value | volume flow | MEA+VF |
| 4 (example 4) | medium | water | heat/hot | WS+H |
| 4 (example 4) | signal type | measured value | cooling energy | MEA+EN.C |
| 4 (example 5) | medium | water | heat/hot | WS+H |
| 4 (example 5) | signal type | measured value | cooling power | MEA+POW.C |

