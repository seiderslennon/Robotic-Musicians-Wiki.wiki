[[Shimon]] is a MIDI controlled instrument. Shimon receives MIDI notes, setup/calibration commands and head controls via OSC.
The "Brain" of Shimon is a Raspberry Pi, which connects to the user's computer via ethernet to recieve OSC.

Shimon's movement consists of three systems:  
**1. Head**  
**2. Sliders**  
**3. Strikers**

# Powering Shimon
* Each system has its own outlet. 
* The sliders should be plugged into 220v on black power supply box.
* Strikers power plugs into the wall. Optionally: striker power plugged into 110v on black box. AVOID doing this, if accidentally plugged into 220v this will break Shimon.
* Head plugs into wall.

# Shimon Setup
Ensure that all necessary parts of [[Shimon]] (except for head) are plugged in.

### To turn on
1. Press green button for strikers (thing with a bit green and big red button). You should hear a fan turn on.
<img width="338" height="205" alt="Screenshot 2026-05-12 at 8 03 57 PM" src="https://github.com/user-attachments/assets/bdb7cb42-6fa8-4111-a52f-a758748b6d0a" />
2. Press reset button on openCR board.
<img width="695" height="521" alt="Screenshot 2026-05-12 at 8 05 37 PM" src="https://github.com/user-attachments/assets/704c346c-0048-423d-9723-590ec07c8212" />
3. Sliders: powered by big black box. Flick blue switch to turn on sliders. Listen for clicks (one click right away and then a second click).
<img width="424" height="396" alt="Screenshot 2026-05-12 at 8 06 29 PM" src="https://github.com/user-attachments/assets/121dac0a-6b0e-45ba-b0c9-d90f31d3678d" />
4. Head: to turn on, plug into wall. Lights should turn on in the back of the head assembly.

### Raspberry Pi
* Make sure that the Raspberry pi is plugged into monitor on left. 
* Connect ethernet to Raspberry Pi -> computer. Shimon has a splitter if needed.
* Head and arms(strikers+sliders) are two separate c++ files:
1. Arm
    - Cd Desktop/ShimonControllerArm/build
    - ./ShimonController
2. Head
    - Cd Desktop/ShimonControllerHead/build
    - ./ShimonController
    - IF head was just turned on, this script will need to be run twice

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
# Shimon Performance
* ShimonLogicPlayDance: plays logic files, contains head movement stuff.