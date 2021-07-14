# Governing Equations
###  Force(F) = mass(m) x acceleration due to gravity(g)

### F = M(Mass of motor and crusher) X 9.8


***
###  Mass of the Crusher = Volume x Density
###  Mass of the Crusher = Area X Height X Density
####  Mass of the Crusher = 19 sq.cm  x  5 cm  x  0.0079 kg/cubic cm
####  Mass of the Crusher = 0.750 kg 

***



### Mass of Motor = Volume x Density
####  Mass of Motor = 40 cubic cm x 8.05 g/cubic cm
####  Mass of Motor = 322 g = 0.32 kg

***


## Mass = 0.75 + 0.32 = 1.07 kg

***

### Force = Mass x 9.8 m/s
####  Force = 1.07 kg x 9.8 m/s = 10.4 N

***



###  Torque = Force x Perpendicular distance 
####  D = 100 mm = 0.1 m
#### D/2 = 0.1 / 2 = 0.05
####  Torque = F x D/2
####  Torque = 10.4 x 0.05 = 0.52 Nm

***


#### Selected motor is of 30rpm 
###  Power = (2 x pi x N x Torque) / 60
####   Power = (2 x 3.14 x 30 x 0.52)/60
####  Power = 1.63  Watt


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
### From the specifications, load current for 30 rpm DC motor is 300 mA at 12V
### Number of DC motor used = 1
### Current required = 300 mA


***

### From the specifications, load current for 30 rpm Servo motor is 1200 mA at 5V
### Number of Servo motors used = 2
### Current required = 2 x 1200 mA = 2400 mA = 2.4 A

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
### Total current at 5V = 2400 mA x 1.2 = 2880 mA = 2.8 A
##  So we require 2 Adapters of ratings :-
###  1. 12V and 1A 
###  2. 5V and 3A




