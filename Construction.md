These are preliminary instructions that will be more detailed later on.

# Print the files from the stl-directory

The microscope is a standard Openflexure microscope with a modified stage and base to accommodate the touch screen.

* Print all the stl files with PLA-filament.

# Assemble the microscope
[This video](https://www.youtube.com/watch?v=Ec65Ky3U3Lo&t=851s) has detailed instructions on how to assemble the Openflexure parts. When the Openflexure parts are done, continue with the points below.

* Attach the microscope slide stage with hex screws.
* Mount the screen in the printed plastic frame.
* Mount the Raspberry Pi on the screen.
* Attach the PCB standoffs to the Raspberry Pi.
* Attach the screen to the arms of the base.
* Connect the ribbon cables of the camera and the screen to the Raspberry Pi.
* Mount the motor controller on top of the Raspberry Pi.
* Connect the motor cables and the led cable to the controller board.
* Connect the controller board to the Raspberry Pi with a (short!!!) USB cable.

<img src="https://github.com/WOIDMO/Mini-hematology-lab/blob/main/motor_controller/driver_board_img.png" width="400" height="400">

The microscope can now be powered from the motor controller board.

**If the screen flashes a bright white after booting, the USB cables are too long or not suitable to carry the power (voltage drop). This is especially important when using a USB battery pack to power the microscope.**

# Software

* Load the code from the Arduino directory onto the Arduino Nano. Use the Arduino IDE to do this.
* Load the Raspberry Pi image onto an SD-card and insert into the Raspberry Pi.

# Useful Openflexure commands

ofm upgrade

ofm restart

ofm status
