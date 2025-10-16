# Game Title: LASERADE

# Game Concept
 A tile-based puzzle adventure where the player navigates tile-based rooms, strategically placing and rotating devices (e.g. lasers, mirrors, buttons) to activate other devices and unlock doors leading to the next level.  
  
# Storyboard Overview

 ## 1. Start Screen

 
 ![title_screen](https://github.com/user-attachments/assets/bec2c493-7761-44e0-8965-bdea2ff03a08)  
  
 All of the text will be in a font more similar to the title logo below.  
  
 ### Title Logo:  
 <img width="448" height="160" alt="title" src="https://github.com/user-attachments/assets/34bb382f-e7c9-4b90-b811-2c2f47488333" />  
  
 Settings screen will have volume settings.  

 ## 2. Tutorial Level

 ### Objective: Teach basic movement and interaction.  
   
 <img width="640" height="512" alt="example_tutorial" src="https://github.com/user-attachments/assets/45d80255-ccb7-45f8-a0af-d2f37fcf8d84" />  
   
 ### Player Mechanics Introduced: 
    
 - Walking  
 - Picking up and placing things  
  
 ### Puzzle Mechanics Introduced:  
 - Buttons  
 - Power Sockets  
 - Doors  
  
 ## 3. Level Structure

 ### Each level consists of the following:  
   
 <u>Floor Tiles</u>: Tiles which the player can move to.  
  
 <img width="128" height="128" alt="floortile_in_action" src="https://github.com/user-attachments/assets/390c37dc-b064-478e-adb9-08c15e3fa851" />  
  
 <u>Player Start Position</u>: Tile where the player starts  the level at.  
  
 <img width="128" height="128" alt="spawntile_in_action" src="https://github.com/user-attachments/assets/2cec7cb8-1d37-492b-8080-6e737cb40ab2" />  
  
 <u>Wall Tiles</u>: Tiles that the player cannot move to.  
  
 <img width="128" height="128" alt="wall_in_action" src="https://github.com/user-attachments/assets/1fd6d73b-30e3-4f2b-9040-f18d8d2db126" />  
  
 <u>Door</u>: Opens when provided with power. Player beats the level by leaving through the opened door.  
  
 <img width="512" height="128" alt="door_in_action" src="https://github.com/user-attachments/assets/ba79b402-012c-4739-8ec9-6931f28b1396" />  
  
 ### Devices:  
    
 - <u>Laser Emitter</u>: When provided with power, fires a laser that extends until it hits something.  
   
   <img width="512" height="128" alt="emitter_in_action" src="https://github.com/user-attachments/assets/43ec4bc4-0464-4e59-87b5-c000bd74e9eb" />  
    
 - <u>Mirror</u>: Reflects lasers at 90° angles.  
    
   <img width="256" height="256" alt="mirror_in_action" src="https://github.com/user-attachments/assets/1a4de46b-a1d0-4118-891b-15e2d8c4b739" />  
  
 - <u>Button</u>: Provides power when pressed by player or objects.  
  
   <img width="256" height="256" alt="button_in_action" src="https://github.com/user-attachments/assets/b43242cc-39db-4485-aea7-8065c2722733" />

 - <u>Box</u>: Blocks lasers and presses buttons.  
  
   <img width="128" height="128" alt="box_in_action" src="https://github.com/user-attachments/assets/714a3b0e-243c-42e9-8cc5-8ad985f3c02d" />  
  
 - <u>Receiver</u>: Generates power when hit by a laser.  
  
   <img width="256" height="256" alt="receiver_in_action" src="https://github.com/user-attachments/assets/a8fcb167-7219-48d8-9484-97e9305722fd" />  
  
 - <u>Power Socket</u>: Transfers power to other connected power sockets and connected devices.  
  
   <img width="256" height="384" alt="socket_in_action" src="https://github.com/user-attachments/assets/f1524075-df95-4057-8a52-65615062789f" />  
  
 - <u>Locked Device</u>: Devices which start the level on this tile with are "locked" and cannot be moved.  
    
   <img width="128" height="128" alt="lock_in_action" src="https://github.com/user-attachments/assets/f644b492-e499-4111-a13b-3971975df3e0" />  

 ## 4. Gameplay Loop

 Explore the room.  
   
 Interact with devices (move, rotate, activate).  
   
 Solve the puzzle by activating buttons and/or aligning lasers to hit receivers.  
   
 Unlock the door.  
   
 Advance to the next level.  

 ## 5. Level Example: “Mirror Mindset”

 ### Goal: Use mirrors to redirect a laser to a receiver.  
   
<img width="640" height="512" alt="example_mirror" src="https://github.com/user-attachments/assets/96034b14-e083-4b87-8526-a6fe298fd438" />  
  
 ### Tiles/Objects:  
   
 - Laser Emitter (locked)  
 - Button (locked)  
 - Laser Receiver (locked)  
 - Power Sockets  
 - 3 Mirrors  
 - Door  
   
 Challenge: Avoid walls and use limited mirrors to guide the laser and to open the door.  

 ## 6. Advanced Mechanics (Later Levels)

 Color-coded Power: Power and lasers only activate matching color devices.*  
  
 <img width="384" height="384" alt="color_in_action" src="https://github.com/user-attachments/assets/bead392a-64db-4453-96d5-980471ae97ae" />  
  
 Colored Glass: Changes a laser that passes through to the same color.
  
 Splitters: Divide one laser into multiple lasers.

 Combiners: Combines multiple lasers into one laser.

 Laser Strength: Lasers can now be either weak or strong. Has different implications for different devices.

 

 ## 7. Level Order  
  
 Each set of levels focuses on a certain mechanic.  
 One super easy level to introduce the level. 1 easy-medium difficulty level that pretty much only uses the mechanic. 1-2 medium-hard difficulty levels
 that use the mechanic along with other previously introduced mechanics.  
  
 The order of introduction of each mechanic will be as follows:  
  
 Tutorial Phase: (Button, Box, Door, Power Socket, Emitter, Receiver)  
  
 These are all basic puzzle mechanics that will be a part of almost every puzzle, so they are introduced in the first few tutorial levels.  
  
 Normal Phase: (Mirror, Locked Tiles)  
  
 These are mechanics that will be present in the game.  
  
 Advanced Phase: (Color-Coded Power -> Colored Glass -> Splitter -> Combiner, Laser Strength) (in that order)  
  
 These are mechanics from the Advanced Mechanics section that may or may not be present in the final version of the game to be submitted for class. 
   
 I would start adding these in once I finish all the mechanics from the previous phases, as well as finish designing all of the levels that use the
 other ones.  
  
 Since I like these mechanics and have some idea of how i might implement them, I think I would still try to add these mechanics in after the end of the
 class if I don't finish them by the end.  
   
 ## 8. Victory Screen

 Visuals: Door opens, player walks through.  
   
 Options: Next Level, Main Menu.  
   

 ## 9. Art Style

 Top-down 2D grid  
   
 Clean, futuristic, pixel art aesthetic  
   
 Color-coded elements for clarity  
   
 Subtle animations for devices and lasers  
