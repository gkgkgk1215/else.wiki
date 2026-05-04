# dVRK Setup Guide (Ubuntu 20.04)

---

## Reference

- dVRK Wiki (official): https://dvrk.readthedocs.io/2.3.0/
- dVRK Wiki (community): https://research.intusurg.com/index.php/Main_Page
- dVRK repo by JHU: https://github.com/jhu-dvrk

---

## System Version

- Original version: da Vinci S full system (clinical)
- We replaced the existing arms with 1 PSM and 1 ECM provided by IS, ensuring compatibility with the dVRK system.
- Current configuration: Si ver. for PSM&ECM, Classic ver. for MTM

---

# Hardware Setup

---

## Hardware Setup for Patient Cart

### 1. Clean-up
Remove all electronic components in the base of the patient cart, including battery, power supply, FPGA circuit etc

---

### 2. Controller

#### 2-1. Controller
Place the 4 DVRK controllers in this space. Open the housing of each controller and set the board ID.

#### 2-2. dSIB board
Connect the controller’s dSIB board, safety chain, FireWire (or Ethernet) cable, and power cable.  
(Refer to the dVRK Wiki for details.)

Use #4-40x3/8inch (L=9.5mm) screw to tighten dSIB board to the back of the controller.

---

### 3. (IMPORTANT) ESPM setting

Check the number of custom ESPM boards you have:

- You will need: 1 ESPM board per SUJ and 1 ESPM board per PSM(or ECM). The ESPM boards are provided by JHU.
- In our case, we have 8 ESPM board in total for 4 SUJ and 3 PSM with 1 ECM.
- These boards are responsible for updating the firmware of each arm at **every boot**.
- You must ensure that the appropriate version of the firmware is correctly copied to the Micro SD card inserted in each ESPM board.

#### Firmware

- For the boards attached to PSM/ECM:
  https://github.com/jhu-cisst/mechatronics-embedded/releases/latest/download/fpgav3-micro-sd.zip

- For the boards attached to the SUJ, use the firmware provided by JHU.
- Each controller also has a Micro SD card, and the same firmware as PSM/ECM should be copied onto it.

---

### 4. ESPM connection (PSM/ECM)

Remove the plastic cover on the PSM/ECM and connect the ESPM board.  
Make sure the cable with the yellow marking must be oriented toward the board.

---

### 5. ESPM connection (SUJ)

Remove the plastic cover on the SUJ and connect the ESPM board.  
With the internal board of the SUJ facing you, plug the ESPM board into the connector located on the left side.  
Make sure the cable with the yellow marking must be oriented toward the board.

---

### 6. Power check

Turn on the power of the controller.  
Each ESPM board's LED will briefly turn on (approximately 1 second) and then turn off.

- PSM/ECM boards → white LED  
- SUJ boards → blue LED  

---

## Hardware Setup for Surgeon's Console

### 1. Cover
Remove the plastic covers on the side/back of the master console.

---

### 2. Clean-up
Remove all electric components at the back, including battery, power supply, PCB boards, etc.  

Refer to **S_Console_Disassembly** from dVRK community.  
We only need large cables connected to MTM.  
**NEVER CUT electrical wires.**

---

### 3. Connection

- Connect the thick cables that comes from the MTM to the controller.
- Update the micro-SD card in the MTM controller.
- Check connection of the safety chain, firewire, etc.

---

# Install dVRK Software (Ubuntu 20.04)

---

## 0. Python setting

```bash
sudo apt install python-is-python3