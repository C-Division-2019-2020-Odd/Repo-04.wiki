# SPRINT [ i ] 
***
## BUILDING PHASE 
***
### A] Name of the System :- 
### `" HANDLING UNIT "`
***
### B] Fabrication Plan :-

|Part|Off-the shelf part/custom-made or hand crafted part|Type of material|Fabrication process needed|Approximate time needed for fabrication|
|--|--|--|--|--|
|1.|||||
|2.|||||
|3.|||||
|4.|||||
|5.|||||
|6.|||||
|7.|||||
|8.|||||
|9.|||||
|10.|||||
|11.|||||
|12.|||||
|13.|||||
|14.|||||
|15.|||||
|16.|||||
|17.|||||
|18.|||||
|19.|||||
|20.|||||
|21.|||||
|22.|||||
|23.|||||
|24.|||||
|25.|||||
|26.|||||
|27.|||||
|28.|||||
|29.|||||
|30.|||||
***
### C] Integration Aspect Details :-

|Sub System 1 (Handling Unit)||
|--|--|
||**Sub System 2 (Capping Unit)**|
|Energy Interaction|0|
|Data Interaction|1|
|Material Interaction|1|
|Spatial Interaction|1|

EXPLANATION :-

**Data Interaction --> Handling unit sends data to capping unit in order to control the capping of bottle.**

**Material Interaction --> Handling unit sends bottle (material) to capping unit in order to cap bottle.**

**Spatial Interaction --> Handling unit holds bottle for proper placing of cap, which is controlled by capping unit.** 
***
### D] Program :-
***
### E] Built Subsystem :-
***
## TESTING PHASE
***
### A] Functionality Test :-

|Functions|Planned inputs for the function|Test procedure for checking function|Expected outputs for the function|Actual outputs after testing|Pass/Fail|
|--|--|--|--|--|--|
|1.|IR sensor detects bottle||IR sensor detects bottle|IR sensor detects bottle only and avoids unnecessary signals.|Pass|
|2.|Motor 1 drives bottle to capping area||Motor 1 drives bottle to capping area|Motor 1 drives bottle to capping area |Pass|
|3.|Motor 2 holds bottle using grippers||Motor 2 holds bottle using grippers|Motor 2 holds bottle finely|Pass| 
***
***
# SPRINT [ ii ]
***
### A] Name of the System :- 
### `" CAPPING UNIT "`
***
### B] Fabrication Plan :-

|Part|Off-the shelf part/custom-made or hand crafted part|Type of material|Fabrication process needed|Approximate time needed for fabrication|
|--|--|--|--|--|
|1.|||||
|2.|||||
|3.|||||
|4.|||||
|5.|||||
|6.|||||
|7.|||||
|8.|||||
|9.|||||
|10.|||||
|11.|||||
|12.|||||
|13.|||||
|14.|||||
|15.|||||
|16.|||||
|17.|||||
|18.|||||
|19.|||||
|20.|||||
|21.|||||
|22.|||||
|23.|||||
|24.|||||
|25.|||||
|26.|||||
|27.|||||
|28.|||||
|29.|||||
|30.|||||
***
### C] Integration Aspect Details :- 

|Sub System 2 (Capping Unit)||
|--|--|
||**Sub System 1 (Handling Unit)**|
|Energy Interaction|0|
|Data Interaction|1|
|Material Interaction|1|
|Spatial Interaction|1|

EXPLANATION :- 

**Data Interaction --> Capping unit receives data to cap the bottle from handling unit.**

**Material Interaction --> Capping unit receives bottle to be capped from handling unit.**

**Spatial Interaction --> Capping unit places cap on holded bottle and tightens the cap.** 
***
### D] Program :- 
***
### E] Built Subsystem :-

***
## TESTING PHASE
***
### A] Functionality Test :-

|Functions|Planned inputs for the function|Test procedure for checking function|Expected outputs for the function|Actual outputs after testing|Pass/Fail|
|--|--|--|--|--|--|
|1.|Servo Motor places cap on bottle mouth||Servo Motor places cap on bottle mouth|Servo Motor places cap on bottle mouth|Pass|
|2.|Motor 3 moves capping chuck up and down||Motor 3 moves capping chuck up and down|Motor 3 moves capping chuck up and down|Pass|
|3.|Motor 4 drives the capping chuck||Motor 4 drives the capping chuck|Motor 4 drives the capping chuck|Pass|
***
### B] Integration Test :-

**Both the subsystems of bottle capping machine work finely after integration. None of the subsystem creates problem to other.**
***
### C] Performance Test :-

**Model has passed the performance test and is capable of running for hours without user interference.**

***