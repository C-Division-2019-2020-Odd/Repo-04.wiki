# BLACK BOX

1] Inputs for bottle capping machine:
Input can be given to the machine in three forms i.e, ENERGY, MATERIALS, DATA.

| SL no.| INPUTS| 
|--|--|
|1.| Electrical energy|
|2.| Water filled bottles|
|3.| Bottle caps|
|4.| Arduino program commands|
|5.| Storing bottle caps|


2] Outputs of bottle capping machine:
Outputs from the machine can be obtained in three forms i.e, ENERGY, MATERIALS, DATA.

| SL no.| OUTPUTS|
|--|--|
|1.| Capped bottles|
|2.| Beep sound(To indicate process completion)|
|3.| Led bulb(Signalling working of machine)|





**FUNCTIONAL DECOMPOSITION**

| SL no.| |
|--|--|
|1.| Provide electrical energy|
|2.| Energy conversion|
|3.| Store bottles|
|4.| Store caps|
|5.| Recieve program coding from Ardiuno|
|6.| Sensor senses the presence of bottle|
|7.| Conveyer belt takes the bottles ahead to the capping section|
|8.| Bottle gets capped at the capping section|
|9.| Bottle withdrawal indicator|
|10.| Indicate the presence of caps|







**USER ACTION MACHINE BEHAVIOUR TABLE**


| | USER ACTION| |MACHINE BEHAVIOUR|
|--|--|--|--|
|1.| Place the bottle on the conveyer belt| 2.|Senses the bottle|
| | |3.| Check the cap availability|
| | |4.| Start the conveyer belt|
| | |5.| Senses the bottle at capping section|
| | |6.| Stops the conveyer belt|
| | |7.| Cap slides and gets placed on bottle mouth|
| | |8.| At capping section DC motor starts capping bottle|
| | |9.| DC motor goes back to the initial position|
| | |10.| Bottle moves to the withdrawal section|
| | |11.| Sensor senses bottle at withdrawal section|
| | |12.| Beep sound indicates user to withdraw bottle|
|13.|Customer collects the capped bottle| 


 
