Ensure that all necessary parts of [[Shimon]] (except for head) are plugged in.

TURN ON:
1. Press green button for strikers (GREEN/RED thing). Should hear fan. Press reset button on openCR board.
2. Sliders: powered by big black box. Flick blue to turn on sliders. Listen for clicks (one click right away and then a second click).
3. Head: to turn on, plug into wall. Lights should turn on in the back of head setup

Once on:
- Raspberry pi is plugged into monitor on left. 
- Head and arms(strikers+sliders) are two separate c++ files:
- Arm
    - Cd Desktop/ShimonControllerArm/build
    - ./ShimonController
- Head
    - Cd Desktop/ShimonControllerHead/build
    - ./ShimonController
    - IF head was just turned on, this script will need to be run twice
- Connect ethernet to Raspberry Pi -> computer
    - Shimon has a splitter if needed
- Home the arms:
    - A pair of arms pushed to each side
    - OSC command to home arms from computer