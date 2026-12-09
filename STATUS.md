## Current status:
### Removed files:
(Due to irrelevancy/outdated)
- CS4250ProjectUNOcode.ino  # We don't talk about UNO, no, no, no.
- MockBuildUNO.PNG          # UNO related
- SchematicUNO.PNG          # UNO related
- MPU5060TestAxis.py        # Used for testing before code was finalized.
- CS4250ProjectV3.stl       # Outdated model

### Added files:
- Marble_Maze_Digital_Images    # Contains viewing angles of the project.
- BackTopView.PNG   # All PNG files listed here are viewing angles.
- BackView.PNG
- FrontTopView.PNG
- FrontView.PNG
- LeftBackTopView.PNG
- LeftFrontTopView.PNG
- LeftTopView.PNG
- LeftView.PNG
- RightBackTopView.PNG
- RightFrontTopView.PNG
- RightTopView.PNG
- RightView.PNG
- TopView.PNG
- Models            # Contains 3D files for project.
- CS4250_ALL.stl    # The whole "assembled" model.
- Marble8mm.stl     # It's just an 8mm sphere.
- Maze.stl          # Source: https://www.thingiverse.com/thing:7438424. Maze to place into Maze_Contain_V0.stl
- Maze_Contain_Servo_Align_Frame_1_V4.stl   # One side of the internal frame that houses the servos.
- Maze_Contain_Servo_Align_Frame_1-2_V1.stl # One side of the internal frame that houses the servos.
- Maze_Contain_Servo_Align_Frame_2_V0.stl   # One side of the external frame that houses the servos.
- Maze_Contain_Servo_Align_Frame_2b_V0.stl  # One side of the external frame that houses the servos.
- Maze_Contain_V0.stl   # Holds the maze itself in place.
- Maze_Legs_A-V0.stl    # Legs to raise maze frame to allow for more range of movement.
- autorun   # Contains the info/script for the autorun.

### Unchanged files:
- ProjectThing.ino  # Code has been working for weeks.

### Additional notes:
- I do have the project built, just didn't take physical pictures.
- I bought connectors to make my own USB link cable but they haven't come in yet (just replaces the short temp wires in use).
- Everything electrical & physical & programmed is working.
- In the images you'll see a big black box under the maze, that is to contain the electronics. Not explicitly modeled since it can be any box.

## Previous status:
(This is messy but that's how I did it previously)
Created a 3d model of a the maze stage to house the maze, frame and servos.
Created a wiring diagram of the servos connected to an Arduino UNO.
Updated wiring diagram to include a mock thumbstick and added +6v supply.
+6v is for the servos and preventing overdraw from the board.
Created initial code for the Arduino UNO with support for servos and input.
Included wiring schematic for teh Arduino UNO.
Decided to scrap the thumbstick because this dev board sucks and doesn't have a digital to analog signal converter.
Included 2test.py for the MPU5060 testing.
Using servos through the servo controller on the IIC bus with the MPU5060 works.
Created an arduino sketch that controls a servo per axis of movement.
Created startup script on the dev board.
Script autoruns on boot as a systemd service.
Script pinmuxes Pins B11 and B12 for IIC use, loads a precompiled sketch onto the small core.
I'll keep the script off until the project is ready.
Added cs4250startup.sh and autorunSetup.md to project.
Added ProjectThing.ino to project.
Renamed some files to be more accurate.
Added file CS4250ProjectV3.stl to replace CS4250Project.stl.
New model file uses a new method of movement by mounting the maze to 2 servos (ServosX) and mounting ServosX to an internal frame. The internal frame is connected to 2 other servos (ServosY) and mounts to the external frame. ServosY move ServosX with the maze, ServosX only moves the maze. This is for increased stability and compactibility.
Will assemble this week which won't take long.
Will create a controller housing for the MPU5060 to make controlling easier.
