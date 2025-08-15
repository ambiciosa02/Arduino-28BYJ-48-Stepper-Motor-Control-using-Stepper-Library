# Arduino-28BYJ-48-Stepper-Motor-Control-using-Stepper-Library
This sketch is a Stepper Motor Control Project using Arduino and 28BYJ-48. It rotates a stepper motor at a controlled speed.

🔍 How it works
1️⃣ Hardware used

Arduino (Uno, Nano, or similar)

28BYJ-48 stepper motor

ULN2003 driver module (to interface motor with Arduino)

2️⃣ Program flow

Setup:

Define number of steps per revolution of the stepper motor (2048 for 28BYJ-48).

Initialize the Stepper library object with motor pins (8, 10, 9, 11).

Set rotation speed in RPM (10 RPM in this sketch).

Loop:

Move the motor one step at a time using myStepper.step(1).

Repeats continuously, rotating the motor slowly in one direction.

3️⃣ Notes

Increase the step value in myStepper.step() to rotate faster.

The ULN2003 driver protects Arduino from the motor current.
