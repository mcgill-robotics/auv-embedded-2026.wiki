# How to Connect to a Teensy (Teensy Status, UDev Rules, PlatformIO)

## Checking for Teensy Status

1. Check for dead Teensy by short testing 3V and GND - they should not be shorted.
2. For USB-connection, check the two pads on the back, next to the 5V - they should NOT be cut. See image below
3. For external power connection, the two pads SHOULD BE CUT.
<img width="400" alt="cut teensy" src="https://github.com/user-attachments/assets/bf5c8b8e-9849-4aba-81e4-faf17b896c65" />


## Setup PlatformIO

1. In VSCode > Extensions search for PlatformIO IDE and install. It is an orange alien icon.
2. Click on the PlatformIO icon on the left sidebar to open the workspace. Click 'Open Project' and select the folder in which the `platformio.ini` file exists (`auv-embedded_2026/pio_workspace`)
3. At the bottom of your VSB, the text bar under the terminal/output window, select the environment you want to be working in, ie. `env:power (pio_workspace)`.
<img width = "500" alt="pio environment" src="https://github.com/user-attachments/assets/660c4fda-2a6d-49e8-b1f2-fbc478cc5d44" />

4. Check the additional requirements for your OS [here](https://docs.platformio.org/en/stable/core/installation/requirements.html).
    1. **For Mac:** Download and follow the instructions to setup UDev Rules from [this link](https://www.pjrc.com/teensy/00-teensy.rules).
    2. For other OS, check the [link](https://docs.platformio.org/en/stable/core/installation/requirements.html).
    3. See troublshooting section at the end if issues arise.


## Running Code with PlatformIO

1. Plug the Teensy into the laptop and open the PIO Workspace (left sidebar, PIO Icon).
2. Under Project Tasks > teensy40 > General > *Clean* to wipe the Teensy of prior artifacts.
3. Hit *Build* to compile the code.
4. Hit *Upload and Monitor* to upload the code to the Teensy.


## Troubleshooting for UDev Rules

**DESTINATION LOCATION DOES NOT EXIST**

If you have an error copying, you may not have the folders it needs on your computer: `/etc/udev/rules.d/` or `/lib/udev/rules.d/`. Use the following code to create the folder for you:

```
sudo mkdir -p /etc/udev/rules.d
```
Then follow the instructions from the file: `sudo cp 00-teensy.rules /etc/udev/rules.d/00-teensy.rules`

**CANNOT GET THE .rules FILE**

If you have trouble downloading the .rules file, you can just create a blank .rules file through terminal:

```
code 00-teensy.rules
```

Paste and save the text from the website to this file.