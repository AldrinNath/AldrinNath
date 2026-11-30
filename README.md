# Hi, I'm Aldrin 👋

**Embedded systems · Control engineering · Drones & rotorcraft**

**BS (Research) in Physics** at the **Indian Institute of Science (IISc), Bangalore** (2023–2027), with electives in power electronics, embedded systems, mechatronics and control. 🌐 **Portfolio: [aldrinnath.github.io](https://aldrinnath.github.io)** · 💼 **[LinkedIn](https://www.linkedin.com/in/aldrin-nath-2983ab284/)**
Technical Lead of the IRC rover team and coordinator of **[Club Vicharaka](https://vicharaka.iisc.ac.in/)**, IISc's student robotics club.

I build hardware that flies. I design the electronics, write the firmware, model the dynamics, and tune the controllers until it works on the real thing.

## 🔧 What I work with

| Area | Tools |
| --- | --- |
| Firmware & embedded | C/C++, STM32 (STM32CubeIDE), Microchip PIC/dsPIC (MPLAB IDE), DSP on TI LaunchPads, Arduino, Teensy, PlatformIO, SPI/I²C sensors, DShot ESC control |
| Control & system ID | MATLAB, Python, cascaded PID, EKF, phase sweeps, chirp & step-response identification |
| Electronics | KiCad (PCB design), LTspice (circuit simulation) |
| Mechanical | SOLIDWORKS, Fusion 360, Ansys (FEA & simulation) |
| Drones | Custom flight controllers, ArduPilot / Mission Planner, Betaflight |
| Tools & GUIs | Python (Tkinter, NumPy, Matplotlib), OriginLab, LaTeX |

## 🚁 Featured projects

### [VYOMA: IRC Mars Rover, Team Vicharaka](https://github.com/AldrinNath/irc-rover) · [6-DOF Robotic Arm](https://github.com/AldrinNath/6dof-robotic-arm)

<a href="https://github.com/AldrinNath/irc-rover">
  <img src="https://raw.githubusercontent.com/AldrinNath/irc-rover/main/images/rover.jpg" alt="IRC rover" width="32%">
</a>
<a href="https://github.com/AldrinNath/irc-rover">
  <img src="https://raw.githubusercontent.com/AldrinNath/irc-rover/main/images/pcbs.jpg" alt="Rover PCBs" width="32%">
</a>
<a href="https://github.com/AldrinNath/6dof-robotic-arm">
  <img src="https://raw.githubusercontent.com/AldrinNath/6dof-robotic-arm/main/images/arm_cad.png" alt="6-DOF arm CAD" width="32%">
</a>

🏆 **Team Vicharaka placed 15th internationally at IRC 2026** in our debut year, with our 2025-generation rover. Our new rover, **VYOMA**, is a four-wheel, independently steered rocker for the **International Rover Challenge**, with a **6-DOF arm carrying 10 kg at 1.2 m**. As **Technical Lead**, I worked on:
- **Rover electronics (team project):** the motor driver boards with the electronics team, plus main power distribution planning and wiring (18 V 5S pack, kill switch, per-module fuses, 5/12/18 V rails)
- **Chassis CAD** and the full **rover assembly**, plus work on the robotic arm

### [Swashplateless Helicopter](https://github.com/AldrinNath/swashplateless-helicopter)

<a href="https://github.com/AldrinNath/swashplateless-helicopter">
  <img src="https://raw.githubusercontent.com/AldrinNath/swashplateless-helicopter/main/images/heli_side.webp" alt="Swashplateless helicopter" width="49%">
</a>
<a href="https://github.com/AldrinNath/swashplateless-helicopter">
  <img src="https://raw.githubusercontent.com/AldrinNath/swashplateless-helicopter/main/images/heli_gimbal_rig.jpg" alt="Helicopter on the roll test rig" width="49%">
</a>

A single-rotor helicopter that hovers with **no swashplate and only two actuators**. Roll and pitch come from modulating the main motor's torque once per revolution. Passive hinges skewed at 45° turn that into cyclic blade pitch.
- **Teensy 4.1 flight controller:** 4 kHz DShot motor interrupt phase-locked to an AS5047P encoder, 1 kHz attitude/yaw/governor loop
- **Control:** RPM governor for thrust, heading-hold yaw, optical-flow + ToF altitude hold with an EKF
- **System ID:** phase sweeps, chirp and step tests, MATLAB models of the rotor and yaw axis
- **Ground station:** Python GUI for live telemetry, tuning and log analysis

### [MicroDrone V2.0](https://github.com/AldrinNath/microdrone)

<a href="https://github.com/AldrinNath/microdrone">
  <img src="https://raw.githubusercontent.com/AldrinNath/microdrone/main/images/microdrone.webp" alt="MicroDrone V2.0" width="49%">
</a>
<a href="https://github.com/AldrinNath/microdrone">
  <img src="https://raw.githubusercontent.com/AldrinNath/microdrone/main/images/pcb_3d.webp" alt="MicroDrone flight controller PCB" width="49%">
</a>

A palm-sized quadcopter with a **custom 4-layer flight-controller PCB** I designed in KiCad.
- **ESP32-S3** MCU with **MPU-6050** IMU, **MS5611** barometer and **HMC5883L** magnetometer on board
- MOSFET + gate-driver stage for four brushed coreless motors
- 1S LiPo power: TPS61023 boost to 5 V and a 3.3 V LDO
- SPI, I²C and GPIO expansion headers for extra sensors

### [Singing Flame: Musical Plasma Arc](https://github.com/AldrinNath/singing-flame)

<a href="https://youtu.be/dCSxLU3q6Yo">
  <img src="https://raw.githubusercontent.com/AldrinNath/singing-flame/main/images/arc_discharge.jpg" alt="Musical plasma arc" width="49%">
</a>
<a href="https://github.com/AldrinNath/singing-flame">
  <img src="https://raw.githubusercontent.com/AldrinNath/singing-flame/main/images/setup.jpg" alt="Singing flame bench setup" width="49%">
</a>

A 60–75 kV plasma arc that **plays music**. Built for the International Physicists' Tournament (IPT) 2025. [▶ Watch it on YouTube](https://youtu.be/dCSxLU3q6Yo)
- ZVS (Mazilli) driver + CRT flyback at ~60 kHz, audio injected through a transformer from a Class-D amp
- Physics model: Joule heating → forced acoustic wave equation → monopole radiation, with a thermal low-pass cutoff
- LTspice circuit simulation, COMSOL acoustic simulation, and a measured 20 Hz–20 kHz response

### [Musical Tesla Coil](https://github.com/AldrinNath/musical-tesla-coil)

<a href="https://github.com/AldrinNath/musical-tesla-coil">
  <img src="https://raw.githubusercontent.com/AldrinNath/musical-tesla-coil/main/media/tesla_coil_music.gif" alt="Tesla coil playing music" width="35%">
</a>

A Tesla coil that **plays music**. An interrupter gates the coil at audio rates, with duty-cycle modulation driven straight from a laptop's audio jack. [▶ Instagram reel](https://www.instagram.com/mosfet2415/reel/DXuMZCXE2sh/)

### [Electric Bikes](https://github.com/AldrinNath/electric-bike)

<a href="https://github.com/AldrinNath/electric-bike">
  <img src="https://raw.githubusercontent.com/AldrinNath/electric-bike/main/images/ebike_side.jpg" alt="Electric bike" width="49%">
</a>

Team Vicharaka's e-bike testbeds: a custom mild-steel frame with a **1.5 kW motor and 1 kWh LFP pack** (≈60 km/h, ≈50 km range), with onboard SOC/SOH and power logging. The research covers regen-braking battery optimisation, PI-controlled fast onboard charging and adaptive cruise control.

*More projects coming soon.*
