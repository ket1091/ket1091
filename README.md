<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Ketan%20L%20Jain&fontColor=00e5ff&fontSize=64&fontAlignY=38&desc=Avionics%20%C2%B7%20Control%20Systems%20%C2%B7%20Embedded%20%C2%B7%20FPGA&descSize=18&descColor=b0bec5&descAlignY=60" width="100%" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=00E5FF&center=true&vCenter=true&width=720&lines=Avionics+Intern+%40+HAL+Aerospace+Division;50-channel+FPGA+data+acquisition+for+SSLV;EKF+%7C+PID+%7C+FSM+%7C+State-Space;Building+autonomous+machines+that+fly" alt="Typing SVG" />
</a>

<br/>

![Location](https://img.shields.io/badge/Bangalore-India-0f2027?style=for-the-badge&logo=googlemaps&logoColor=00e5ff)
![Role](https://img.shields.io/badge/Electronics_Engineer-ECE-203a43?style=for-the-badge&logo=arduino&logoColor=00e5ff)
![Status](https://img.shields.io/badge/Open_to-Opportunities-2c5364?style=for-the-badge&logo=rocket&logoColor=white)

</div>

---

## `> whoami`

```python
class Ketan:
    role       = "Electronics Engineer"
    education  = "B.Tech ECE · NMIT · 8.65 CGPA · Minor in Robotics (First Class w/ Distinction)"
    focus      = ["Avionics", "Control Systems", "Embedded Firmware", "FPGA Design"]
    superpower = "Intuitively understanding dynamic systems"
    now        = "Realizing SSLV launch vehicle avionics @ HAL"

    def motto(self):
        return "Learn fast. Adapt faster. Ship hardware that works."
```

I like complex designs and hard problems, especially autonomous machines. My edge is **control systems**, backed by solid foundations in **embedded architecture, interrupt handling, memory management and FPGA-based design**.

---

## `> ls ./experience`

### 🚀 HAL, Aerospace Division · Specialized Project Intern
`Oct 2026 – Present`

Working with the **SSLV launch vehicle avionics group** on the electrical architecture: control electronics, navigation, on-board computers and checkout systems. Exposure to FPGAs, DSPs, ARM controllers, ICs, relays and power systems.

**Project: Data Acquisition Unit**
- Handles about **50 analog channels** across the rocket body: structural strain, stress, temperature, pressure and vibration pickups.
- Conditions the data and outputs it in a usable format for the **Telemetry Handling Unit**.
- **FPGA-based**, chosen for its many GPIOs, digital processing power, low power consumption and programmability.
- Sensor signals are analog, so suitable **ADCs** convert them to digital for FPGA processing.

### 🔥 Aviominds Global Pvt Ltd · Avionics Systems Engineer Intern
`Jan 2026 – Jul 2026`

Early-stage startup closing the gap in using gas turbojet engines for low-thrust applications such as UAVs. I owned the **complete electronics side, from design to documentation and implementation**.

- Built the digital model of the engine in **MATLAB and Simulink**, applying control theory.
- Designed the real engine operation sequence using **LUTs and numerical methods** on available CFD data.
- Implemented **PID thrust control** and an **FSM for fuel input** driven by temperature and RPM.

<div align="center">
<img src="assets/engine-fsm.png" width="75%" alt="Engine flight software state flowchart" /><br/>
<sub>Engine flight software state flowchart</sub>
</div>

---

## `> cat ./projects`

### 🛰️ CanSat · 7U Payload Satellite
*Lead engineer, flight software*

A small satellite system that replicates a satellite's basic functions. Its mission is to deploy a parachute mid-flight and control the descent of the rocket and payload for better recovery.

- **FSM-based decision making** so the mission runs autonomously with no ground commands.
- Sensor calibration code (pressure, temperature, IMU), loop timing for every component, and telemetry framing.

`C/C++` `FSM` `IMU` `Telemetry`

<table align="center">
<tr>
<td align="center"><img src="assets/cansat-fsm.png" width="100%" alt="Flight software state machine" /><br/><sub>Flight software state machine</sub></td>
<td align="center"><img src="assets/cansat.png" width="100%" alt="CanSat without outer cover" /><br/><sub>CanSat without outer cover</sub></td>
</tr>
</table>

---

### 🚁 Arohana · The Autonomous Drone
*2 kg class · 100 g payload · 15+ min flight time*

Designed for autonomous operation with mapping, safe-landing-spot detection and obstacle avoidance.

- **STM32** flight controller, picked for real-time capability, abundant GPIO and open-source ecosystem.
- **XBee** telemetry and command link, with telemetry encoded into memory-efficient packets.
- **Jetson Nano** for on-board processing.
- **EKF** state estimation and **PID** attitude control, holding position against strong winds and external disturbances.

`STM32` `Jetson Nano` `XBee` `EKF` `PID`

<table align="center">
<tr>
<td align="center"><img src="assets/drone.png" width="100%" alt="Drone on landing pad" /><br/><sub>The drone on its landing pad</sub></td>
<td align="center"><img src="assets/drone-block-diagram.png" width="100%" alt="Hardware-software integration block diagram" /><br/><sub>Hardware-software integration block diagram</sub></td>
</tr>
</table>

---

### ⚖️ Inverted Pendulum Balancing
*Fundamental to self-balancing robots and rocket control*

- Modelled the physics first: derived the force model, converted it to a **transfer function**, then analyzed stability, linearity and controllability.
- Implemented a **PID loop** on the cart from the transfer function.
- Explored configurations with reaction wheels or an end mass for different applications.
- Simulated in **MATLAB**.

`MATLAB` `State Space` `PID` `Control Theory`

---

## `> cat ./stack`

**Languages**

<img src="https://skillicons.dev/icons?i=c,cpp,python,matlab&theme=dark" />&nbsp;![SystemVerilog](https://img.shields.io/badge/SystemVerilog-1a1a2e?style=for-the-badge&logoColor=00e5ff)

**Hardware and boards**

![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![ARM](https://img.shields.io/badge/ARM_Cortex--M-0091BD?style=for-the-badge&logo=arm&logoColor=white)
![NXP](https://img.shields.io/badge/NXP-FFD200?style=for-the-badge&logoColor=black)
![Teensy](https://img.shields.io/badge/Teensy-1a1a2e?style=for-the-badge&logoColor=white)
![Jetson](https://img.shields.io/badge/Jetson-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-C51A4A?style=for-the-badge&logo=raspberrypi&logoColor=white)

**FPGA**

![Altera](https://img.shields.io/badge/Altera_Cyclone_V-0071C5?style=for-the-badge&logo=intel&logoColor=white)
![SmartFusion2](https://img.shields.io/badge/SmartFusion2-EE3524?style=for-the-badge&logoColor=white)

**Protocols**

`I2C` · `UART` · `SPI` · `MIL-STD-1553` · `RF modules`

**Controls and modelling**

`State-Space Analysis` · `PID` · `EKF` · `Rigid Body Dynamics` · `System Modelling` · `Simulink`

**Tools**

<img src="https://skillicons.dev/icons?i=linux,git,github,bash&theme=dark" />

---

## `> cat ./certifications`

- 🛰️ Small Satellite Development Programme · **NMIT**
- ⏱️ FreeRTOS Training · **NMIT**
- 🧠 Machine Learning in Embedded Systems · **DigiToad**
- 👁️ IEEE CAS MiLe FPGA Vision · **IEEE CAS MiLe**
- 🤖 Basics of Robotics · **Tech Analogy**

---

## `> stats`

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=YOUR_GITHUB_USERNAME&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0f2027" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_GITHUB_USERNAME&layout=compact&theme=tokyonight&hide_border=true&bg_color=0f2027" />

</div>

---

## `> contact --open`

<div align="center">

[![Email](https://img.shields.io/badge/Email-ketanljainn004@gmail.com-00e5ff?style=for-the-badge&logo=gmail&logoColor=black)](mailto:ketanljainn004@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/YOUR_LINKEDIN)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,100:0f2027&height=100&section=footer" width="100%" />

</div>
