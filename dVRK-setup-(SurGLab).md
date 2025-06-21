# Reference

* dVRK Wiki (official):  https://dvrk.readthedocs.io/devel/index.html
* dVRK Wiki (community): https://research.intusurg.com/index.php/Main_Page
* dVRK repo by JHU:  https://github.com/jhu-dvrk

# System Version

* Original version: da Vinci S full system (clinical)
* We replaced the existing arms with 1 PSM and 1 ECM provided by IS, ensuring compatibility with the dVRK system.
* Current configuration: Si ver. for PSM&ECM, Classic ver. for MTM

# Hardware Setup

1. Remove all electronic components in the base of the patient cart, including battery, power supply, FPGA circuit etc
2. Place the 4 DVRK controllers in this space.

***
3. (**IMPORTANT**) Check the number of custom ESPM boards you have:

* You will need:  1 ESPM board per SUJ and 1 ESPM board per PSM(or ECM)
* These boards are responsible for updating the firmware of each arm at **every boot**.
* You must ensure that the appropriate version of the firmware is correctly copied to the Micro SD card inserted in each ESPM board.
* For the boards attached to PSM/ECM, copy the firmware from the following link:

https://github.com/jhu-cisst/mechatronics-embedded/releases/latest/download/fpgav3-micro-sd.zip
* For the boards attached to the SUJ, use the firmware provided by JHU.
* Each controller also has a Micro SD card, and the same firmware as PSM/ECM should be copied onto it.
***

4. Remove the plastic cover on the robot arm (PSM) and connect the custom ESPM board (by JHU). Make sure the cable with the yellow marking must be oriented toward the board.
5. Remove the platic cover on the robot arm (


