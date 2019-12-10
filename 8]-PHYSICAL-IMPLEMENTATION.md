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
|1.|Mechanical Arm|Acrylic Sheet|Laser Cutting|10 mins|
|2.|Rotating Disk|Acrylic Sheet|Laser Cutting|10 mins|
|3.|Aluminium L Channel|Aluminium metal|Cutting and Bending|2 Days|
|4.|Shafts|Nylon rod|Cutting, Facing and Turning|1 hour|
|5.|Base Sheet|Foam Sheet|Cutting and Filing|1 hour|
|6.|Top Sheet|Acrylic Sheet|Laser Cutting|10 mins|
|7.|Gears|Thermosetting Plastic|||
|8.|||||
|9.|||||
|10.|||||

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
### D] Built Subsystem :-
***
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/WhatsApp%20Image%202019-12-10%20at%209.48.48%20AM%20(1).jpeg)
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
|1.|Capping Platform|Acrylic Sheet|Laser Cutting|10 mins|
|2.|Capping Chuck|Thermosetting Palstic|||
|3.|Cap storage|Hollow pipe|Cutting|30 mins|
|4.|Sliding Platform|Foam Sheet|Cutting and Filing|3 hours|
|5.|||||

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

#include <Servo.h>

Servo myservo;

int pos=0;

void setup()

{

  Serial.begin(9600);

  pinMode(13,OUTPUT);

  pinMode(12,OUTPUT);

  pinMode(11,OUTPUT);

  pinMode(10,OUTPUT);

  pinMode(9,OUTPUT);

  pinMode(8,OUTPUT);

  pinMode(7,OUTPUT);

  pinMode(6,OUTPUT);

  pinMode(2,INPUT);

  pinMode(1,OUTPUT);

  pinMode(0,OUTPUT);

  myservo.attach(5);

}

void loop()

{

  while ( digitalRead(2) == 0 )

  { 
  
  digitalWrite(1,HIGH);

  digitalWrite(0,LOW); 

  delay(5000); 
   
  digitalWrite(13,HIGH);

  digitalWrite(12,LOW);

  delay(2700);
  
  digitalWrite(13,LOW);

  digitalWrite(12,LOW);

  delay(1000);
    
  digitalWrite(11,LOW);

  digitalWrite(10,HIGH);

  delay(2000);
  
  digitalWrite(11,LOW);

  digitalWrite(10,LOW);

  delay(1000);
  
  for ( pos = 0; pos <= 180; pos+=3 ) 

  {

    myservo.write(pos);

    delay(15);

  }

  delay(1000);

  for ( pos = 180; pos >= 0; pos-=3 ) 

  {

    myservo.write(pos);

    delay(15);

  }  
  
  digitalWrite(9,LOW);

  digitalWrite(8,HIGH);

  digitalWrite(7,LOW);

  digitalWrite(6,HIGH); 

  delay(22000);  

  digitalWrite(9,LOW);

  digitalWrite(8,LOW);  

  digitalWrite(7,LOW);

  digitalWrite(6,LOW);

  delay(1000);

  digitalWrite(9,HIGH);

  digitalWrite(8,LOW); 

  delay(22000);

  digitalWrite(9,LOW);

  digitalWrite(8,LOW);

  delay(1000);
  
  digitalWrite(11,HIGH);

  digitalWrite(10,LOW);

  delay(2000);

  digitalWrite(11,LOW);

  digitalWrite(10,LOW);

  delay(500);
     
  digitalWrite(13,HIGH);

  digitalWrite(12,LOW);

  delay(2600);

  digitalWrite(13,LOW);

  digitalWrite(12,LOW);

  delay(500);
  
  digitalWrite(1,LOW);

  delay(5000);

  digitalWrite(0,HIGH);

  }

} 
***
### E] Built Subsystem :-
***
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/WhatsApp%20Image%202019-12-10%20at%209.48.48%20AM.jpeg)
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
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/WhatsApp%20Image%202019-12-08%20at%209.51.54%20AM.jpeg)
***
### C] Performance Test :-

**Model has passed the performance test and is capable of running for hours without user interference.**

***