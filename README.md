## Project:    Marble Maze

### Expected parts list:
- 4 S51 servo module
- PCA9685 servo driver module
- 5V power supply
- MPU5060
- Marble
- oz64
- USB 2.0 Type A Male/Female to 4 Pin Screw Terminal Block Connector
- USB extention

### Credits:
- Maze.stl # maze file from grustave71 https://www.thingiverse.com/thing:7438424

### Description:
- A small marble maze controlled from a MPU5060.
- The oz64 receives input from the MPU5060 and translates to an output of servos.
- The servos and oz64 will be in a game frame while the MPU5060 is connected via wire.
- The frame and maze are seperate because I want to be able to create different mazes and drop them inplace.
- Ideally the mazes will be 3d printed for ease of access.

### Physical setup:
- 2 servos per axis (X,Y) to increase stability. (Previously 1 servo per axis for cost but let's be real, they come in packs of 12).
- The maze will be loose meaning it will drop inplace and be ready to play.
- I designed this with DIY in mind. Easily assembled/disassembled, cheap, only need to purchase electronics. Simple education tool.

### Scrapped/On-Hold:
- Wiimote controller (Scrapped) - needs bluetooth.
- Thumbstick (scrapped) - analog not supported.

### Timeline:
- This week - Assembly and code tweaks.
- Next week (Presentation week) - Last touches + presentation info.

## Final touches:
- Get something done for the presentation aspect of the grade.
- Make absolutely sure the code both fully functions and autoruns.
- Get the USB terminal built.
- MPU5060 housing (easier control handling).