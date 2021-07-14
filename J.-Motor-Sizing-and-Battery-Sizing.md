# Governing Equations
###  Force(F) = mass(m) x acceleration due to gravity(g)

### F = M(Mass of motor and crusher) X 9.8


***
###  Mass of the Crusher = Volume x Density
###  Mass of the Crusher = Area X Height X Density
####  Mass of the Crusher = 19.63 sq.cm  x  6.5 cm  x  0.0079 kg/cubic cm
####  Mass of the Crusher = 1.008 kg 

***



### Mass of Motor = Volume x Density
####  Mass of Motor = 52.023 cubic cm x 8.05 g/cubic cm
####  Mass of Motor = 450 g = 0.45 kg

***


## Mass = 1.008 + 0.45 = 1.458 kg

***

### Force = Mass x 9.8 m/s
####  Force = 1.458 kg x 9.8 m/s = 14.28 N

***



###  Torque = Force x Perpendicular distance 
####  D = 226 mm = 0.226 m
#### D/2 = 0.226 / 2 = 0.113
####  Torque = F x D/2
####  Torque = 14.28 x 0.113 = 1.61 Nm

***



###  Power = (2 x pi x N x Torque) / 60
####   Power = (2 x 3.14 x 100 x 1.61)/60
####  Power = 1011.08 / 60 = 16.85 Watt


***
### Mass of robotic arm = 300 g = 0.3 kg
### Length of robotic arm = 30 cm = 0.3 m

***

### Force = mass x g
#### Force =  0.3 x 9.8 = 2.94 N

***

### Torque = Force x length
#### Torque = 2.94 x 0.03 = 0.0882 Nm

***

###  Power = (2 x pi x N x Torque) / 60
####   Power = (2 x 3.14 x 30 x 0.882)/60
####  Power = 166.1688/60 = 2.76 Watt

***



# SELECTION OF ADAPTER
### From the specifications, load current for 100 rpm DC motor is 300 mA at 12V
### Number of DC motor used = 1
### Current required = 300 mA


***

### From the specifications, load current for 30 rpm Servo motor is 650 mA at 5V
### Number of Servo motors used = 2
### Current required = 2 x 650 mA = 1300 mA

***



### Other components used :	
####  LCD 
####  LED
####  PIR Sensor 
####  Ultrasonic Sensor  
####  Buzzer 
####  Arduino Uno R3 

***


### Factor of Safety (FOC) = 1.2
###  Total current at 12V = 300 mA x 1.2 = 360 mA
### Total current at 5V = 1300mA x 1.2 = 1560 mA = 1.5 A
##  So we require 2 Adapters of ratings :-
###  1. 12V and 1A 
###  2. 5V and 1.5 A




