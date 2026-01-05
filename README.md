🚀 DEEDS Elevator Simulation - Final Project

Course: Microprocessors and Microcontrollers
Project: Dual-Core Asynchronous Elevator Control System

-------------------------------------------------------------------------
📂 1. PROJECT FILES
-------------------------------------------------------------------------
Please ensure these files are in the same directory:

1. elevator_project.pbs  -> The main circuit file.
2. DMC1.mc8              -> Code for Left Processor (Cabin Control).
3. DMC2.mc8              -> Code for Right Processor (Call Control).

-------------------------------------------------------------------------
🛠 2. HOW TO RUN
-------------------------------------------------------------------------
1. Open "elevator_project.pbs" in Deeds-DcS.
2. Load the microcomputer codes:
   - Right-click Left CPU (DMC1) -> Load "DMC1.mc8"
   - Right-click Right CPU (DMC2) -> Load "DMC2.mc8"
3. Press F9 (Play) to start simulation.

-------------------------------------------------------------------------
🎮 3. OPERATION
-------------------------------------------------------------------------
- Call Elevator: Use buttons on the right (DMC2). LED indicates request is queued.
- Movement: Left processor (DMC1) drives the motor and 7-Segment Display (Port OD).
- Handshaking: Processors communicate via Port A (Data/ACK) and Port B (REQ).
- Emergency: Use the Interrupt switch to halt the system.

-------------------------------------------------------------------------
