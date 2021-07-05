# 1. Safety rules and protocols
This chapter describes some safety rules which should be follow when using the CoLAB and the robot it is attached to. The second part contains a short action list about what to do in case of a fire.

## 1.1 Safety rules
* The robot and CoLAB are only meant for inside use.
* Do not spray the robot with or submerge the robot in water or other fluids.
* In case of smoke from the robot or CoLAB, if safely possible turn off the robot and remove the power source.
* In case of fire on the robot or CoLAB, extinguish using a powder extinguisher.
* Do not utilize the robot and CoLAB when it or parts of it are damaged.
* Do not utilize the robot near open containers of water or other fluids.
* When lifting the robot, do so from the side of the mounting plate without the on/off switch. 
* Do not lift the robot by the CoLAB or the front and back mounting structures.
* Hand in broken batteries with chemical waste.
* Do not throw batteries in fire.

## 1.2 Safety protocols
In case the fire safety program is engaged a robot will have two kinds of behavior. If the robots detects fire it will stand still immediately. If the robot gets a fire notice through the system it will move to the nearest wall to stay out of the way.
In all cases personal safety goes first. If possible extinguish the fire and call 112. Ask for the fire department and provide your location. 

For more details about the fire emergency program read the fire emergency report.


# 2. Indication LEDs
This chapter will explain what each of the LEDs on the CoLAB does and how they are connected.

## 2.1 List of LEDs and their functions

When working with a robot it is always good to know what is happening inside the robot. To make it possible for the user to see which functions are active and which commands are executed. Therefore several LED’s have been installed in the robot.
These LED’s are:
-	On - for knowing when the robot is on. This is a green LED.
-	Connected - a LED that shows when the robot is connected to the network with which the robot communicate. This is a blue LED.
-	Error - a LED that turns on when something goes wrong and the robot cannot find a way to solve the problem. This is a red LED.
-	Doing task – turns on when the robot starts a task, turns off again when the task is finished. This is a yellow LED.
-	Closing in on object – this LED indicates when the robot sees an obstacle and will try to find a way around the obstacle. This is a orange LED.
-	Emergency protocol started – this Led shows when the robot has started an emergency protocol, for now this will only react to the fire protocol code. This is a red LED.
-	Battery low – shows when the battery is low. This is a yellow LED.
-	Charging – shows when the battery is charging. This is a yellow LED.

These LEDs have all been attached to the robot and tested through the use of a simple program (appendix 1). All LEDs are functional and are ready for use. However an example of the LED system fully working cannot be provided due to the fact that a central part of the software for the robot could not be completed in time. Because of this the robot cannot function properly as of now.

## 2.2 LED installation positions
* The On LED is placed on the 3.3V output on pin position 1 on the CoLAB Pi.
* The Connected LED is placed on GPIO 25 on the CoLAB Pi.
* The Error LED is placed on GPIO 15 on the CoLAB Pi.
* The Doing task LED is placed on GPIO 18 on the CoLAB Pi.
* The Closing in on object (CIOO) LED in on object is placed on GPIO 23 on the CoLAB Pi.
* The Emergency protocol started (EPS) LED is placed on GPIO 27 on the CoLAB Pi.
* The Battery low LED is placed on the PCB inside CoLAB.
* The Charging LED is placed on the PCB inside CoLAB.

On, Connected and Error share a ground on pin 20. 
Doing task, Closing in on object and Emergency protocol started share a ground on pin 14.

![](https://github.com/fontysrobotics/DCRC/blob/Pictures/schematic%20LED%20connections.png)


# 3. Battery safety
This chapter contains information about the battery undercharge protection, the raspberry pi over voltage protection and the proces of designing this circuit. 

## 3.1 Design
The top part of the circuit depicted to the left is the battery undercharge protection. This part of the circuit makes use of an 1N4738A Zener diode and R1 a 1kΩ resistor in series connected to the base pin of a NPN TIP120 transistor. This circuit only allows enough voltage to flow to the robot for the raspberry pi to power on when the charge of the battery is above 12V. This limit is chosen because 12V is the lowest output voltage acceptable to use from the battery. Lower than this voltage may damage the battery. This part of the circuit is tested and works.

The lower part of the circuit consisting of R2, a 1N4728A Zener diode and R2 a 1kΩ resistor. The connection to the robot is a signal that goes directly to the raspberry pi. This signal signifies when the charge from the battery gets to low and will tell the raspberry pi to shut down safely. The 1N4728A Zener diode is overcharge protection for the raspberry pi as it can only receive a maximum voltage of 3.3V. This part of the circuit is only theoretical because it was not possible to get a 1N4728A Zener diode to test with before the end of the project.

Zener diodes:

Of each 3 have been ordered but at the time of writing this report they have not arrived yet.
1N4728A 1W 3.3V zener diode, https://nl.farnell.com/on-semiconductor/1n4728a/diode-zener-3-3v-do-41/dp/1467572
1N4738A 1W 8.2V zener diode, https://nl.farnell.com/multicomp/1n4738a/diode-zener-1w-8-2v-do-41/dp/1861453#

![](https://github.com/fontysrobotics/DCRC/blob/Pictures/schematic%20battery%20protection.png)

## 3.2 Electrical implementation

### 3.2.1 Undercharge protection
To find out which components where needed to let the raspberry pi startup at 12V a few test where done. All test where done with an adjustable power supply with the setting I = 1.00 A. For testing the voltage starts at 11.00 V and is slowly raised in increments of 0.10 V. The raspberry pi is connected to a screen to show when the it is able to turn on and stay on. The entire circuit is built on the PCB board made in the EES lessons.

For the first set of tests an Zener diode is chosen with a 10 V Zener voltage. In series with the Zener diode a resistor is placed. The resistor starts at 10 kΩ and is gradually changed to find the right combination of Zener and resistor to get the desired lowest startup voltage of Umin = 12.00 V.
The first set of test went as follows:
-	With R1 = 10 kΩ the lowest required voltage from the source is Umin = 14.70 V. This is too high. Choosing a lower value resistor to let a higher voltage through.
-	With R1 = 6.8 kΩ the lowest required voltage from the source is Umin = 14.10 V. This is too high. Choosing a lower value resistor to let a higher voltage through.
-	With R1 = 4.7 kΩ the lowest required voltage from the source is Umin = 13.70 V. This is too high. Choosing a lower value resistor to let a higher voltage through.
-	With R1 = 1.0 kΩ the lowest required voltage from the source is Umin = 13.50 V. This is too high. Choosing a lower value resistor to let a higher voltage through.
-	With R1 = 330 Ω the lowest required voltage from the source is Umin = 13.50 V. This is the same as the previous test, apparently the difference in resistor value is too small to make a difference.

To get the minimum required voltage lower the Zener diode needs to have a lower Zener voltage so the circuit will let more voltage trough. Seeing as the combination of a 10V Zener diode and a resistor of 1.0 kΩ resulted in a Umin of 13.50 V, it can be assumed that to get to a Umin of 12V the circuit need to require 1.5 V less. This can be achieved by choosing a Zener diode with a Zener Voltage of 8.5V, the closest two Zener diode types have a Zener voltage of 9.1 V and a 8.2 V.

To find out witch of the two is better a quick test of both with a 10 kΩ and a 1.0 kΩ resistor:
With the 9.1 V Zener diode:
* R = 10 kΩ then Umin = 13.60 V
* R = 1.0 kΩ then Umin = 12.50 V

With the 8.2 V Zener diode:
* R = 10 kΩ then Umin = 12.90 V
* R = 1.0 kΩ then Umin = 12.00 V

The 8.2 V Zener diode combined with the 1.0 kΩ resistor nicely results in a minimum require voltage of 12.00 V from the battery. This will protect the battery from being used to start the robot when it contains less than 12 V. but will it protect the battery from continuous use when the robot is already on, a quick test shows the answer is no. When the source voltage is lowered while the raspberry pi is still on it turns off at 11.20 V due to not getting enough charge. This is not good for the battery and the raspberry pi.

### 3.2.2 Safe shutdown control
To solve the problem of the raspberry pi turning off to late a side circuit is used. This circuit takes the Voltage over the resistor and send it to the raspberry pi as a signal, which can be used to indicate when there is enough voltage for the raspberry pi to stay on. When the source voltage is 12.20V the signal to the raspberry pi will reach a steady 1.8 V and higher. 1.8 V is the minimum voltage needed for the raspberry pi to see the signal as on. However the intended highest source voltage from the battery is around 15V. This results in a voltage of around 4.8 V as the signal, the highest allowed voltage as an incoming signal to a raspberry pi is 3.3 V. So solve this a Zener diode with a Zener voltage of 3.3V is used as a voltage limiter, this makes sure that the incoming signal will never reach above 3.3V and protect the raspberry pi from over voltage.

I measured the amperage over the 8.2V Zener and the 1 kΩ resistor at 15 V and 1.0 A input. 
The 1 kΩ resistor gets about 5 mA and 5 V which corresponds to 25mW and the 8.2V Zener gets 8.3 V and 4.8 mA which corresponds to 39.84mW.
The 8.2V Zener has a maximum power limit of 1W. meaning that with the 40mW the Zener diode will not be overloaded.
 
## 3.3 Software implementation

To let the raspberry pi’s know when they should shut down a short piece of code needs to be added. This code reads the signal input and when this signal switches to low and stays low for 5 seconds, which will happened when the source voltage props below 12.20V, the raspberry pi’s will shut down. To make sure this piece of code can always be activated it is run in a second thread.

Tynytronics recommends the usage of 150 Ω resistors with the LEDs when using a 3.3V source. However we had plenty of 220 Ω resistors so these have been used instead. This does mean that the LEDs are a little less bright but they are still bright enough that it will not be a problem. The current through the LEDs gets reduced from 20 mA to 15 mA.

The battery protection also requires two 1.0 kΩ resistors. Of which we also had plenty too use.
 
# 4. Appendix

Appendix 1:
The On LED is not named in this code because it is connected to a 3.3V output from the raspberry pi and thus turns on when the raspberry pi turns on.

The LEDtest.py code:
````
import gpiozero
from time import sleep

connected = gpiozero.LED(25)
error = gpiozero.LED(15)
doingTask = gpiozero.LED(18)
closingInOnObject = gpiozero.LED(23)
emergencyProtocolStarted = gpiozero.LED(27)

connected.on()
sleep(2)
connected.off()

error.on()
sleep(2)
error.off()

doingTask.on()
sleep(2)
doingTask.off()

closingInOnObject.on()
sleep(2)
closingInOnObject.off()

emergencyProtocolStarted.on()
sleep(2)
emergencyProtocolStarted.off()