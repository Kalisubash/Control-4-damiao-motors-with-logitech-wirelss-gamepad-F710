# Control-4-damiao-motors-with-logitech-wirelss-gamepad-F710
Python script to control 4 Damiao (DM) servo motors using a Logitech Wireless Gamepad F710 over CAN bus. Includes real-time joystick reading, deadzone filtering, forward/backward movement, and left/right steering. Uses DM_CAN_Library with USB-CAN interface, supports Raspberry Pi or PC, and requires proper 120 Ω CAN termination.

The script includes:
Real-time gamepad reading
Deadzone filtering for smooth control
Forward/reverse movement using right joystick (ABS_RY)
Left/right turning using left joystick (ABS_X)
Inverted motor logic for mecanum or differential robots
Safe motor enable/disable
USB-CAN communication

Support for Raspberry Pi or PC

This repository is useful for building:
Mecanum drive robots
Differential drive robots
Robotic platforms
Actuator systems

Research and prototyping with CAN-controlled motors

📦 Required Python Libraries
pip install pyserial
pip install inputs


Ensure DM_CAN_Library.py is included in the folder.

🔌 Hardware Requirements
4× Damiao DM6006 motors
USB-CAN adapter (SlCAN, CANable, Waveshare, etc.)
120 Ω termination resistor (required!)
Logitech F710 Wireless Gamepad
Raspberry Pi 4 or PC
Stable motor power supply

🔌 CAN Bus Wiring & Termination
CANH → CANH  
CANL → CANL  
GND  → GND  
Motor Power → External Supply  
USB-CAN → Raspberry Pi / PC


A 120Ω termination resistor is required at each end of the CAN line.
Without it, motors may not respond or CAN errors may appear.
