Guitar Bot is a robot that plays the guitar using two systems:
- The left hand selects notes on the fretboard with the sliders and pressers
- The right hand plays notes by plucking the strings with the pluckers

Sliders, Pressers, and Pluckers each have 6 motors. Each motor has its own control board. The openCR board runs C++ that sends signals to each of these motor control boards.

On the Linux machine, Python is used to do all of the path planning. Python sends phrase-by-phrase messages to the OpenCR board over OSC.

# Setup
Follow these steps carefully, in this specific order:
1. Make sure the openCR board is plugged into the computer via USB, and press its reset button.

2. Push the pluckers all the way down, so that they look like this:
<img width="729" height="482" alt="Screenshot 2026-05-12 at 8 30 56 PM" src="https://github.com/user-attachments/assets/79c09aa0-6968-4a3f-8264-60018e62c633" />

3. Move sliders closer to left side of fret board
4. **⭐ IMPORTANT:** Make sure the serial monitor is not on yet
5. Turn on each of the power supplies behind the board. 24v -> pluckers + sliders, 12v -> pressers.
6. In the Arduino IDE on the computer, open the serial monitor.

# Reset
In case you need to reset the guitar bot:
1. Power off
2. Serial Monitor off
3. Stop receiver script
4. Reset pluckers
5. Reset openCR board
6. Turn on motors
7. Turn on serial monitor
8. Check for errors
9. Restart receiver

# Teardown
1. Unplug everything: power sources, openCR board, alligator clips
2. Put the openCR board in its box
3. Loosen the clamps that hold the chassis to the desk. Guitar Bot is ready to move.
4. With help, set Guitar Bot on the masonite board on its red cart.

# Playing Guitar Bot
TODO: description of python files and their functions, as well as the Guitar Bot DAW.