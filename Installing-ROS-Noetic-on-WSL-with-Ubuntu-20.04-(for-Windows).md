This guide will walk you through installing ROS Noetic on WSL (Windows Subsystem for Linux) with Ubuntu 20.04 on a Windows machine. These steps were tested on Windows 11.

## References
Before you start, you can refer to the following webpages for detailed instructions and troubleshooting:
- [Install ROS Noetic on WSL](https://github.com/ishkapoor2000/Install_ROS_Noetic_On_WSL)
- [Connecting USB Devices in WSL](https://learn.microsoft.com/en-us/windows/wsl/connect-usb)

## Steps for Installation

1. **Install WSL**
   - Download and install WSL from this [link](https://www.microsoft.com/en-in/p/ubuntu/9nblggh4msv6?activetab=pivot:overviewtab).

2. **Enable WSL in Windows Features**
   - Open "Turn Windows features on or off."
   - Ensure that "Windows Subsystem for Linux" is checked. If it’s not, enable it manually.

3. **Set Default WSL Version to 2**
   - Run the following commands in an elevated (Administrator) PowerShell or Command Prompt:
     ```bash
     wsl --set-default-version 2
     wsl -l -v
     ```
   - The output should look something like this (it is okay if Ubuntu is not yet displayed):
     ```
     NAME            STATE           VERSION
     * Ubuntu-20.04  Stopped         2
     ```

4. **Install the WSL Update**
   - I recommend installing the update from this [link](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi).

5. **Install Ubuntu 20.04 from Microsoft Store** (if it does not appear after `wsl -l -v`)
   - Go to the Microsoft Store and install [Ubuntu 20.04.6](https://apps.microsoft.com/detail/9mttcl66cpxj?hl=en-in&gl=IN).

6. **Run Ubuntu**
   - You can now run Ubuntu as an application from the Start menu.

   Alternatively, you can run Ubuntu directly through WSL:
   - Open a terminal.
   - Run the following command
     ```bash
     wsl --set-default Ubuntu-20.04
     ```
   - You can now run Ubuntu by simply typing `wsl` in you terminal.

7. **Verify Ubuntu Installation**
   - In your terminal, running `wsl -l -v` should now list Ubuntu.

8. **Install ROS Noetic**
   - Launch your installation of Ubuntu.
   - Run the following commands in your Ubuntu terminal:
     ```bash
     sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
     curl -sSL 'http://keyserver.ubuntu.com/pks/lookup?op=get&search=0xC1CF6E31E6BADE8868B172B4F42ED6FBAB17C654' | sudo apt-key add -
     sudo apt update
     sudo apt install -y ros-noetic-desktop python3-rosdep
     sudo rosdep init
     rosdep update
     ```

   - I recommend adding ROS setup to your bashrc file:
     ```bash
     echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
     source ~/.bashrc
     ```

9. **Run VSCode from WSL**
   - Ensure Visual Studio Code is already installed on your Windows machine.
   - Launch VSCode in Windows, then type `code` in your Ubuntu terminal. VSCode from Windows should launch in your Ubuntu environment.

10. **Connect USB Devices to WSL**
    - Run the following command in a terminal:
      ```bash
      wsl --update
      ```
    - Download the `.msi` from this [link](https://github.com/dorssel/usbipd-win/releases) and run it to install USB support.

11. **List USB Devices**
    - Open an elevated terminal and type:
      ```bash
      usbipd list
      ```
    - Identify the `<busid>` of the USB device you want to connect to Ubuntu.

12. **Bind USB Device to WSL**
    - Run the following command to bind the USB device to WSL:
      ```bash
      usbipd bind --busid <busid>
      ```
    - Example:
      ```bash
      usbipd bind --busid 4-4
      ```

13. **Attach USB Device to WSL**
    - To attach the USB device to your WSL instance, use:
      ```bash
      usbipd attach --wsl --busid <busid>
      ```

14. **Verify USB Connection in Ubuntu**
    - In your Ubuntu terminal, type:
      ```bash
      lsusb
      ```
    - This command will list the USB devices connected to your Ubuntu environment.

15. **Detach USB Device from WSL**
    - To disconnect the USB device from Ubuntu, run:
      ```bash
      usbipd detach --busid <busid>
      ```

This guide should help you set up ROS Noetic on WSL with Ubuntu 20.04 and connect USB devices seamlessly. If you run into any issues, refer to the linked guides or reach out to your team for support.