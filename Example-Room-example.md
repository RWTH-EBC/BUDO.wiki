# Example of room automation of an office room

![Image of an example room and example datapoints inside](./images/examples-room_automation.png "Image of an example room")

| Number | category | assignment | specification | BUDO |
| --- | --- | --- | --- | --- |
| 1 | subsubsystem | sensor | temperature | SEN+T |
| 1 | signal type | measured value | temperature | MEA+T |
| 2 | signal type | controlled value | temperature | CV+T |
| 2 | signal type 2nd specification | setpoint | - | SP |
| 3 | subsubsystem | sensor | total volatile organic compounds | SEN+TVOC |
| 3 | signal type | measured value | total volatile organic compounds | MEA+TVOC |
| 4 | subsubsystem | sensor | presence | SEN+PRES |
| 4 | signal type | measured value | presence | MEA+PRES |
| 5 | subsubsystem | door | - | DOR |
| 5 (example 1) | signal type | switching command | closed/close | COM.SWI+CL |
| 5 (example 2) | signal type | switching command | open | COM.SWI+OP |
| 5 (example 3) | signal type | status message | closed/close | STAT+CL |
| 5 (example 4) | signal type | status message | open | STAT+OP |
| 5 (example 5) | signal type | alarm | closed/close | AL+CL |
| 5 (example 6) | signal type | alarm | open | AL+OP |
| 6 | subsubsystem | window | - | WIN |
| 6 (example 1) | signal type | switching command | closed/close | COM.SWI+CL |
| 6 (example 2) | signal type | switching command | open | COM.SWI+OP |
| 6 (example 3) | signal type | status message | closed/close | STAT+CL |
| 6 (example 4) | signal type | status message | open | STAT+OP |
| 6 (example 5) | signal type | alarm | closed/close | AL+CL |
| 6 (example 6) | signal type | alarm | open | AL+OP |
| 6 (example 7) | signal type | measured value | degree of opening | STAT+DEG.OP |
| 6 (example 8) | signal type | controlled value | degree of opening | STAT+DEG.OP |
| 7 | subsubsystem | sensor | relative humidity | SEN+HUM.REL |
| 7 | signal type | measured value | relative humidity | MEA+HUM.REL |
| 8 | subsubsystem | sensor | carbon dioxide (CO2) | SEN+CO2 |
| 8 | signal type | measured value | carbon dioxide (CO2) | MEA+CO2 |
| 9 | room control device | - | - | R.CD |
