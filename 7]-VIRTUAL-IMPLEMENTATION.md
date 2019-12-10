***
# [A] 3D - MODELING
***
### 1) SUBSYSTEM (i)
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/Assembly1.jpg)
***
### 2) SUBSYSTEM (ii)
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/Assembly2.jpg)
***
### 3) SUBSYSTEM (iii)
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/Assembly3.jpg)
***
### 4) ASSEMBLY
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/FullAssembly.jpg)
***
# [B] CIRCUIT DIAGRAM
***
### 1) CIRCUITRY FOR SUBSYSTEM (i)
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/sub2.png)
***
### 2) CIRCUITRY FOR SUBSYSTEM (ii) AND (iii)
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/sub1.png)
***
### 3) CIRCUITRY FOR BOTTLE CAPPING SYSTEM (MODEL)
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/assem.png)
***
# [C] FLOWCHART ( SIMULINK MODEL )
***
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/Untitled%20Diagram.jpg)
***
# [D] BILL OF MATERIALS
***
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/BILL%20%20OF%20%20MATERIALS-page0001.jpg)
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/BILL%20%20OF%20%20MATERIALS-page0002.jpg)
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/BILL%20%20OF%20%20MATERIALS-page0003.jpg)
![](https://github.com/VARAD221200/EXPANDABLES/blob/master/BILL%20%20OF%20%20MATERIALS-page0004.jpg)
***
# [E] MOTOR SIZING AND BATTERY SIZING
***
**Number of motors used in our bottle capping machine are listed below :-**

|Sl.no| Number of motors used | Placement of motors | Type of motor required |
|--|--|--|--|
|1)|1|Cylindrical base mover|DC motor|
|2)|1|Bottle capper|DC motor|
|3)|1|Platform mover|DC motor|
|4)|1|Bottle holder|DC motor|
|5)|1|Cap placer|Servo motor|

***
**Selected motors with their RPM, voltage requirement, and current consumption is listed below :-**

|Sl.no| Selected motor type | RPM | Current consumption | Voltage requirement |
|--|--|--|--|--|
|1)|DC motor|15 rpm|300 mA|12 V|
|2)|DC motor|200 rpm|300 mA|12 V|
|3)|DC motor|200 rpm|300 mA|12 V|
|4)|DC motor|60 rpm|300 mA|12 V|
|5)|Servo motor|Varies|750 mA|5 V|

***

# JUSTIFICATION

1) Mass of a Bisleri water bottle = 0.98 gm ~ 1 kg 
2) Mass of a bottle cap = 3 gm = 0.003 kg
3) Mass of Acrylic sheet = 0.486 kg/sqft = 14.813 kg/sqcm
4) Mass of nylon rod of diameter (19 mm) = 0.0038 kg ~ 0.004 kg
5) Mass of nylon rod of diameter (12 mm) = 0.0017 kg ~ 0.002 kg
6) Mass of Aluminium tube thickness (1.5 mm) = 0.0086 kg ~ 0.009 kg
7) Mass of Screw = 0.0005 kg

So, 
Load torque required by a wheel(kg-cm)= total mass (M) * Radius of cylindrical holder(r).

In our case **Factor Of Safety ( FOS )** = 1.5
***
## Motor 1 :

**Total mass**

= mass of acrylic disc + mass of acrylic base + mass of four bisleri bottle + mass of four nylon rod (12 mm) + mass of nine screw + mass of nylon rod (19 mm)

= ( 0.284 + 0.568 + 4 + 0.012 + 0.0045 + 0.016 ) kg

= 5 kg ~ 4 kg

**Total force** = Total mass * Friction (0.55) = 2.2 N

**Load torque** = Total force * Radius of cylindrical holder = 2.2 * 1 cm = 2.2 kg-cm

**Total torque** = Load torque * FOS = 2.2 kg-cm * 1.5 = 3.3 kg-cm

**RPM** = 15 at 12 V ( 300 mA )
***
## Motor 2 :

**Total mass**

= mass of dc motor + mass of capper + mass of screws + mass of treaded rod + mass of acrylic sheet + mass of cap 

= ( 0.1 + 0.05 + 0.001 + 0.032 + 0.012 + 0.003 ) kg

= 0.198 kg ~ 0.2 kg

**Total force** = 0.2 N

**Load torque** = Total force * Radius of motor shaft = 0.2 * 0.3 = 0.06 kg-cm

**Total torque** = Load torque * FOS = 0.06 * 1.5 = 0.09 kg-cm

**RPM** = 200 at 12 V ( 300 mA )
***
## Motor 3 :

**Total mass**

= mass of capper + mass of screw 

= ( 0.05 + 0.0005 ) kg

= 0.0505 kg ~ 0.05 kg

**Total force** = Total mass * Friction (0.6) = 0.05 * 0.6 = 0.03 N

**Load torque** = Total force * Radius of motor shaft = 0.03 * 2 = 0.06 kg-cm

**Total torque** = Load torque * FOS = 0.06 * 1.5 = 0.09 kg-cm

**RPM** = 200 at 12 V ( 300 mA )
***
## Motor 4 :

**Total mass**

= mass of two spur gear + mass of worm + mass of aluminium channel + mass of two shafts + mass of acrylic custom parts + mass of two screw

= ( 0.05 + 0.025 + 1 + 0.001 + 0.05 + 0.001 ) kg

= 1.127 kg ~ 2 kg

**Total force** = Total mass * Friction (0.6) = 1.2 N

**Load torque** = Total force * Radius of motor shaft = 0.36 kg-cm

**Total torque** = Load torque * FOS = 0.54 kg-cm ~ 0.6 kg-cm

**RPM** = 60 at 12 V ( 300 mA )
***
## Motor 5 : 

**Total mass** 

= mass of slider + mass of screw

= ( 0.05 + 0.0005 ) kg

= 0.0505 kg

**Stall torque** = 1.8 kg-cm at 5 V ( 750 mA )
***
# [F] FILE ATTACHMENTS
***
[ZIP FILE FOR MODEL PARTS](https://github.com/VARAD221200/EXPANDABLES/blob/master/Assembly1.zip)
***