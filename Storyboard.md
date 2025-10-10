# 🎮 Game Title: FraymeWork

## 🧩 Game Concept
> A tile-based puzzle adventure where the player navigates grid-based rooms, strategically placing and rotating devices (e.g. lasers, mirrors, buttons) to activate other devices and unlock doors leading to the next level.

## 📘 Storyboard Overview

 ### 1. Start Screen

 Visuals: Title logo, background depicting lasers bouncing off mirrors.  
   
 Options: Start Game, Continue, Settings.  
   
 Music: Futuristic ambient tones.  

 ### 2. Tutorial Level

 Objective: Teach basic movement and interaction.  
   
 <img width="640" height="512" alt="example_tutorial" src="https://github.com/user-attachments/assets/45d80255-ccb7-45f8-a0af-d2f37fcf8d84" />  
    
    
 Tiles/Objects:  
   
 - Player Start Tile   
 - Button
 - Power Socket
 - Door
   
 Mechanics Introduced: 
    
 - Walking with arrow/WASD keys.  
 - Pushing buttons.  
 - Activating power sockets.
 - Opening doors (via power sockets).
 - Picking up and placing devices.  

 ### 3. Level Structure

 Each level consists of:  
   
 <u>Floor Tiles</u>  
  
 <img width="128" height="128" alt="floortile_in_action" src="https://github.com/user-attachments/assets/390c37dc-b064-478e-adb9-08c15e3fa851" />  
  
 <u>Player Start Position</u>  
  
 <img width="128" height="128" alt="spawntile_in_action" src="https://github.com/user-attachments/assets/2cec7cb8-1d37-492b-8080-6e737cb40ab2" />  
  
 <u>Wall Tiles</u>  
  
 <img width="128" height="128" alt="wall_in_action" src="https://github.com/user-attachments/assets/1fd6d73b-30e3-4f2b-9040-f18d8d2db126" />  
  
 <u>Door</u>  
  
 <img width="512" height="128" alt="door_in_action" src="https://github.com/user-attachments/assets/ba79b402-012c-4739-8ec9-6931f28b1396" />  
  
 Devices:  


    
 - Laser Emitters: Fire a laser that extends until it hits something.  
   
<img width="256" height="128" alt="emmitter_in_action" src="https://github.com/user-attachments/assets/04d4d5d8-29c2-4861-8533-875115a64826" />

    
 - Mirrors: Reflect lasers at 90° angles.
    
<img width="256" height="256" alt="mirror_in_action" src="https://github.com/user-attachments/assets/1a4de46b-a1d0-4118-891b-15e2d8c4b739" />


 - Buttons: Provide power when activated by player or objects.  
 <img width="128" height="128" alt="button_lg" src="https://github.com/user-attachments/assets/24df049d-3966-4027-a8f1-efaacf6289ec" />   
    
 - Receivers: Must be hit by a laser to generate power.  
 <img width="128" height="128" alt="receiver_lg" src="https://github.com/user-attachments/assets/ca797e0b-8c21-4761-a6ae-d10feb4cd540" />   
    
 - Power Sockets: Transfer power to other connected power sockets and devices.  
 <img width="128" height="128" alt="socket_lg" src="https://github.com/user-attachments/assets/4cd5ba18-d688-433b-b7b5-15dc273dc414" />   

 - Locked Devices: Devices which start the level on a tile with a red outline are "locked" and cannot be picked up or moved.
    
    
 Obstacles:  
 - Walls  
 - Lasers  

 ### 4. Gameplay Loop

 Explore the room.  
   
 Interact with devices (move, rotate, activate).  
   
 Solve the puzzle by activating buttons and/or aligning lasers to hit receivers.  
   
 Unlock the door.  
   
 Advance to the next level.  

 ### 5. Level Example: “Mirror Mindset”

 Goal: Use mirrors to redirect a laser to a receiver.  
   
<img width="640" height="512" alt="example_mirror" src="https://github.com/user-attachments/assets/96034b14-e083-4b87-8526-a6fe298fd438" />  
  
 Tiles/Objects:  
   
 - Laser Emitter (fixed)  
 - Button (fixed)  
 - 3 Mirrors  
 - Laser Receiver (fixed)  
 - Power Sockets
 - Door  
   
 Challenge: Avoid walls and use limited mirrors to complete the path.  

 ### 6. Advanced Mechanics (Later Levels)

 Color-coded Power: Only activate matching color devices.  
   
 Splitters: Divide one laser into multiple beams.  

 ### 7. Victory Screen

 Visuals: Door opens, player walks through.  
   
 Options: Next Level, Main Menu.  
   

 ### 8. Art Style

 Top-down 2D grid  
   
 Clean, futuristic, pixel art aesthetic  
   
 Color-coded elements for clarity  
   
 Subtle animations for devices and lasers  
