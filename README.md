### What it is --------------------------
NERVA Ring is a smart ring tailored to the user's nervous system. It is similar to traditional wearables like Oura or WHOOP and it includes their standard features and sensors, but adds an additional sensor called an EDA sensor. An EDA (electrodermal activity) sensor measures activity in the user's sweat glands, which correspond to nervous system activation. Most rings use HRV to gauge stress, but HRV only measures stress in the long term, while EDA can react instantaneously. This is really important because pairing these two metrics allows for even more detailed nervous system/stress tracking features. The NERVA Ring app builds a profile of which habits and activities trigger stress responses, while also measuring how quickly the nervous system recovers from them. The ring's electronics are built on a polyimide-based flexible PCB with custom RF-tuned antenna geometry.

### How it works ------------------------
 - POWER MANAGEMENT: The BQ25120AYFPR is the power management IC which handles charging, buck conversion, battery level, ESD protection, and I2C communication.
      - It provides a 1.8v voltage to the system, which is what most of the ICs and subcircuits run on.
      - The boost converter supplies 5 volts to the PPG sensor so that the green LED will work. The green LED reflects onto the photodiode, goes through a FIFO buffer, and is read via I2C.
- THE BRAIN: The MCU and Bluetooth Module is the ANNA-B402-00b which has an integrated antenna so it does not require too much RF-geometry engineering.
- GSR CIRCUIT: The circuit uses the dual op-amp TLV8542RUGR which outputs a 0.5v current through the user's skin and is filtered. The final output is read via the ADC on the MCU.
      - The electrodes are gold-plated rivets electrically protected with an ESD diode.
- MOTION: The IMU is a simple LSM6DSVQTR with I2C.
- HEART RATE: The PPG sensor works by outputting a green LED which reflects differently from the skin when there is a heartbeat. This difference is noticed by the photodiode and is processed and communicated via I2C.

### Design files ------------------------
| File | What it is |
|---|---|
| `hardware/pcb/NERVA_Ring_v2_schematic.epro2` | EasyEDA Pro file source for the v2 schematic |
| `hardware/pcb/NERVA_Ring_v2_pcb.epro2` | EasyEDA Pro file source for the v2 PCB layout |
| `hardware/pcb/Gerber_NERVA_v2_2026-11-25.zip` | Gerbers for the v2 flex PCB |
| `hardware/pcb/PCB_3D_NERVA_v2.step` | 3D model of the assembled v2 PCB |
| `hardware/cad/` | Fusion 360 ring housing (Ringv7) and STEP exports |
| `BOM.csv` | Bill of materials |

EasyEDA Pro 3.x exports file source as `.epro2` (it no longer writes separate `.esch` / `.epcb` files). Open them in EasyEDA Pro with File → Open, or File → Import → EasyEDA (Professional).

The original v1 prototype (MDBT42 / MAX30102) is archived on the [`legacy/v1-mdbt42`](https://github.com/NRG24/NERVA_Ring/tree/legacy/v1-mdbt42) branch and is not part of this design.

### Challenges ------------------------
- Several challenges included:
    - RF-Geometry - I had to design a counterpoise for the integrated antenna on the Bluetooth Module. This required a lot of time and perfectionism.
    - Electrode placement - The electrodes had to be distanced from each other while still leaving room for the other components and the battery.
    - Routing - Tight routing was required on this 7.5mm by 45mm board.
    - Flexibility rules - I had to abide by JLCPCB's 8-stiffener limit while also keeping stiffener islands small enough to support the bend radius.

<img width="972" height="634" alt="Screenshot 2026-12-07 at 9 23 09 AM" src="https://github.com/user-attachments/assets/34ccaf0b-4654-48fc-9db2-46d07cccfda3" />
<img width="1107" height="567" alt="Screenshot 2026-11-22 at 6 03 13 PM" src="https://github.com/user-attachments/assets/68ba1d96-e0fd-44bf-9d26-4ad1a8721843" />
<img width="2000" height="2000" alt="nerva_hero_stone_open_black" src="https://github.com/user-attachments/assets/a556542a-b929-48a3-ad54-c9c05df0de08" />
<img width="1100" height="1100" alt="check_sil" src="https://github.com/user-attachments/assets/cd7ac3a4-5530-4a8b-9adf-f151d6e655aa" />


