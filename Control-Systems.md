### PixHawk
The main control system consists of the PixHawk4. Some of the external peripherals include:
* GPS 
* Telemetry for WifiBroacast 
* Telemetry to RDL900 Radio
* 3 Servos for Vectored Thrusters
* 3 ESC motor control

[RadioLink PixHawk Manual](https://github.com/corebinary/ai-raft/blob/main/PIXHAWK%2BUser%2BManual_20210628.pdf)  
[ArduPilot Wiki - Documentation](https://ardupilot.org/ardupilot/)  
[MAVProxy - Code & Docs](https://github.com/ArduPilot/MAVProxy)  
[pyMavlink](https://github.com/ArduPilot/pymavlink)

### Jetson Nano
Will be primary computer with serial connection to pixHawk. MAVlink Router will be running onboard for talking to remote Mission Planner via RDL900 radio.

Serial Ports (3.3v):
* ttyTHS1 - J41 Header - Pin out: 6-GND, 8-TX, 10-RX - 57600 8N1 (matches RDL900 baud rate) 
* ttyTHS2
* ttyS0 - Back Header - Pin out: 3-RX, 4-TX, 7-GND - LINUX CONSOLE - Not basic UART

### PWM circuit switch / Redundant Flight Controller
Future switch design for selective control of Vectored Thrust 2x RC PWMs. The switch would be controlled from the Jetson Nano and could be used for emergency control over Vectored Thrust in case of main Flight Controller failure.