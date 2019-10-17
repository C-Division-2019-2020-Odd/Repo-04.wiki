***
## FORMULA'S USED -
***
### **Torque Calculation :**
_`T = F * r = F * D / 2`_

### **Vertical force Calculation :**
_`F = W = m * g`_

### **Horizontal force Calculation :**
_`F = 𝜇 * W`_

𝜇 - coefficient of friction

### **Inclined force Calculation :**
_`F = F(downward) + m * g * ( sin𝜃 + 𝜇 cos𝜃 )`_

### **Load Torque Calculation :**
_`T(load) = ( ( 𝜇𝐹𝐴 + 𝑚𝑔 ) * 𝐷 ) / 2`_

### **Load Torque required by a wheel in (N-m) :**
_`T(load) = ( m g D ) / 2`_

### **Load Torque required by a wheel in (Kg-cm) :**
_`T(load) = ( m D ) / 2`_

### **Total Torque with FOS :**
_`T(total) = T(load) * FOS`_

In our case FOS = 1.5`
***
# MOTOR SIZING
***
**Number of motors used in our bottle capping machine are listed below :-**

|Sl.no| Number of motors used | Placement of motors | Type of motor required |
|--|--|--|--|
|1)|1|Bottle capper|DC motor|
|2)|1|Cylindrical base|DC motor|
|3)|1|Cylindrical cap storing|DC / Stepper motor|
|4)|1|Cap placer|Stepper / Servo motor|

***
**Selected motors with their RPM, voltage requirement, and current consumption is listed below :-**

|Sl.no| Selected motor type | RPM | Current consumption | Voltage requirement |
|--|--|--|--|--|
|1)|DC motor|
|2)|DC motor|
|3)|DC motor|
|4)|Stepper motor|

***

# JUSTIFICATION

1) Mass of a Bisleri water bottle=980gm=0.98kg.
2) Mass of a single bottle cap=2.18gm=0.00218kg.
3) Mass of Acrylic sheet=0.486kg/sqft=14.813kg/sqcm.

So, 
Load torque required by a wheel(kg-cm)= total mass(M)*Radius ofcylindrical holder.

# TOTAL MASS IS:

1) Mass of a Bisleri bottle.
2) Mass of single cap.
3) Mass of Acrylic sheet.

Now,
 Torque(T)=total mass*12= 189.5422 kg-cm

Hence, Load torque required= 189.5422 kg-cm


