***
# CLUSTERING OF FUNCTIONAL TREE
***
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/NEW1.jpg)
***
# IDENTIFIED LIST OF SUBSYSTEMS
***
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/NEW3.jpg)
***
# COMPONENT HIERARCHY
***
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/NEW5.jpg)
***
# INTERACTION TABLE
***
### 1] **HANDLING UNIT**

| |CAPPING UNIT|DISPENSING UNIT|
|--|--|--|
|Material|1|0|
|Data|1|0|
|Energy|0|0|
|Spatial Arrangements|0|1|

**Details :**

**1. Handling unit --> Capping unit (Material) :** Handling unit sends material (bottle) to capping unit in order to cap bottles.

**2. Handling unit --> Capping unit (Data) :** Handling unit sends data to capping unit in order to control the capping of bottles.

**3. Handling unit --> Dispensing unit (Spatial Arrangements) :** Handling unit and dispensing unit work together to maintain clean production of capped bottles. 

***

### 2] **CAPPING UNIT**

| |HANDLING UNIT|DISPENSING UNIT|
|--|--|--|
|Material|0|1|
|Data|0|1|
|Energy|0|0|
|Spatial Arrangements|0|0|

**Details :**

**1. Capping unit --> Dispensing unit (Material) :** Capping unit sends material (capped bottles) to the dispensing unit in order to withdraw bottles.

**2. Capping unit --> Dispensing unit (Data) :** Capping unit sends data to dispensing unit in order to control swift and easy withdrawal of bottles after capping.

***

### 3] **DISPENSING UNIT**

| |HANDLING UNIT|CAPPING UNIT|
|--|--|--|
|Material|0|0|
|Data|1|1|
|Energy|0|0|
|Spatial Arrangements|1|0|

**Details :**

**1. Dispensing unit --> Handling unit (Data) :** Dispensing unit sends data to handling unit in order to control the speed of capped bottles.

**2. Dispensing unit --> Capping unit (Data) :** Dispensing unit sends data to capping unit in order to avoid traffic of bottles at withdrawal area.

**3. Dispensing unit --> Handling unit (Spatial Arrangements) :** Dispensing unit and handling unit work together to maintain clean production of capped bottles.
 
***