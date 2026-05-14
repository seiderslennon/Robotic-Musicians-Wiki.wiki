[[Shimon]] is a MIDI controlled instrument. Shimon receives MIDI notes, setup/calibration commands and head controls via OSC.
The "Brain" of Shimon is a Raspberry Pi, which connects to the user's computer via ethernet to recieve OSC.

Shimon's movement consists of three systems:  
**1. Head**  
**2. Sliders**  
**3. Strikers**

# Powering Shimon
* Each system has its own outlet. 
* The sliders MUST be plugged into 220v (Not 120!) on black power supply box. NOTHING ELSE SHOULD PLUG INTO THIS BOX.
* Strikers power plugs into the wall.
* Head plugs into wall.

# Shimon Setup
Ensure that all necessary parts of [[Shimon]] (except for head) are plugged in.

### To turn on
<img width="375" height="300" alt="greenred" src="https://github.com/user-attachments/assets/bdb7cb42-6fa8-4111-a52f-a758748b6d0a" />

1. Press green button for strikers. You should hear a fan turn on.

<img width="400" height="300" alt="openCR" src="https://github.com/user-attachments/assets/704c346c-0048-423d-9723-590ec07c8212" />

2. Press reset button on openCR board.

<img width="325" height="300" alt="sliderpsu" src="https://github.com/user-attachments/assets/121dac0a-6b0e-45ba-b0c9-d90f31d3678d" />

3. Sliders: powered by big black box. Flick blue switch to turn on sliders. Listen for clicks (one click right away and then a second click).

4. Head: to turn on, plug into wall. Lights should turn on in the back of the head assembly.

### Raspberry Pi
* Make sure that the Raspberry pi is plugged into monitor on left. 
* Connect ethernet to Raspberry Pi -> computer. Shimon has a splitter if needed.
* Head and arms(strikers+sliders) are two separate c++ files:
1. Arm
```bash
cd Desktop/ShimonControllerArm/build
./ShimonController
```

2. Head
```bash
Cd Desktop/ShimonControllerHead/build
./ShimonController
```
- If head was just turned on, this script will need to be run twice

### Mac Mini
- Username: CODMusic
- Pw: Atlanta2025
- Open MaxMSP. Open ShimonController1 patch.
- To home arms: (messages should be showing up on raspberry pi terminal ./ShimonControllerArm)
    - Click servos on/off button. Should head a click when this turns on
    - Click clear errors. 
    - Click Home. This calibrates/homes the arms
- [[Shimon]] is ready to play. Test this by pressing some keys in the max patch.
- If any strikers are on the marimba/dead, click Restart strikers in the patch.

# Shimon Demo
1. On the Mac Mini:
```bash
cd Desktop/Shimon/ShimonDemo
conda activate shimon
python3 main.py
```
You can edit main.py to change whether to use audio or midi.

2. Open the "Shimon's morning" Max patch. In the Patch, toggle on what you want to use. This demo uses a set of HMMs, and tries its best to match rhythm. It takes a phrase you play, modifies it a bit, and plays it back to you in the same rhythm. It tries to start and end the same. Works with single notes or chords.
    - Press highest D key to initiate beat matching. Shimon's head will bob along to the beat.
    - To allow Shimon to interrupt you, enable the lower right small toggle in patch. Then, go into main.py and set keyboard (line 81) = "from       Max 2”. Change notein near toggle in max patch to portable grand 1.

# Interactions
* ShimonLogicPlayDance: plays logic files, contains head movement stuff.
* TODO: expand shimon performance descriptions