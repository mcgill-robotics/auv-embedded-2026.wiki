# Welcome to the AUV-Embedded-2026 Wiki!

>  🌊  **Quick Links**
> - [How to Assemble the Robot](https://github.com/mcgill-robotics/auv-embedded-2026/wiki/5.1-How-to-Assemble-Robot)
> - [How to Run the Robot](https://github.com/mcgill-robotics/auv-embedded-2026/wiki/5.2-How-to-Run-the-Robot)

Welcome to the official wiki for the AUV-Embedded-2026 team at McGill Robotics! We are the electrical subteam of the AUV (Autonomous Underwater Vehicle) team at McGill Robotics. Our mission is to design and implement the PCBs and embedded systems that power our underwater robot, enabling it to navigate and perform tasks autonomously. Our team comprises dedicated students with diverse skills in electrical, computer, and software engineering. 

Here, you'll find information about our team's mission, structure, and the key components we develop. We aim to push the boundaries of underwater robotics by designing advanced PCBs and embedded systems for autonomous navigation and task performance.

On this wiki you will find:
* Tutorials for team members
* Guides to tools used by our team
* Overview of the [electrical](https://github.com/mcgill-robotics/auv-embedded-2026/wiki/6.-Electrical-Architecture) and [embedded](https://github.com/mcgill-robotics/auv-embedded-2026/wiki/Embedded-Architecture) architectures.

_Looking for something else? Check out the [Software wiki page](https://github.com/mcgill-robotics/AUV-2026/wiki) for a more complete directory of information about our team or see the [McGill Robotics Website](https://mcgillrobotics.com/auv)._

## Team Structure

### Electrical Leads
- [Anna Joy Aylward Burgess](https://ca.linkedin.com/in/anna-joy-aylward-burgess)
- [Yau Hong Chau](https://ca.linkedin.com/in/yauchau)

### Project Managers
- [Caileigh Bates](https://ca.linkedin.com/in/caileigh-bates-302152230)
- [John-Paul Chouery](https://www.linkedin.com/in/jchouery/) (Electrical Advisor)

### Senior Members
* [Alec Boudreau](https://www.linkedin.com/in/alec-c-boudreau/)
* [Rachel Bunsick](https://www.linkedin.com/in/rachel-bunsick/)
* [Masa El-Soufi](https://www.linkedin.com/in/masa-el-soufi-98b6b1249/)
* [Nathaniel Factor](https://www.linkedin.com/in/nathaniel-factor/)
* [Sheng-Jie (Jay) Huang](https://www.linkedin.com/in/sheng-jie-huang/)
* [Yeonung Kim](https://www.linkedin.com/in/yeonung-kim/)
* Matt Levasseur
* [Dorothy Ma](https://www.linkedin.com/in/dorothy-maa/)
* [Benjamin Nysetvold](https://www.linkedin.com/in/benjamin-nysetvold/)
* [Tinhinane Ramdani](https://www.linkedin.com/in/tinhinane-ramdani-00562632b/)
* [Céline Shao](https://www.linkedin.com/in/c%C3%A9line-shao/)
* [Jason Wang](https://www.linkedin.com/in/jasonwangrb/)

## Main PCBs

Our AUV incorporates six main PCBs, each serving a critical function:

- **Actuator board**: Controls the robot's grabber, dropper, and torpedo.
- **Display board**: Powers the pressure sensor and displays critical data.
- **Power board**: Manages power distribution to various components and the thrusters.
- **Pressure sensor board**: Monitors underwater pressure to calculate depth underwater.
- **Hydrophone board**: Detects and processes acoustic signals for positioning.
- **Peripherals board**: Interfaces with the DVL and thruster kill switch.

All boards except for the hydrophone board use the Teensy 4.0 microcontroller and are powered by the Arduino framework. The folder structure is organized using PlatformIO. The hydrophone board utilizes an STM32 microcontroller for enhanced processing capabilities.