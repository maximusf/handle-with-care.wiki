# Overview

Handle with care is a 2D side-scrolling golf-like game. You are a delivery guy for <em>Not Amazon</em> and you pride yourself in doing as little as possible in your delivery job. They definitely do not pay you enough to care anymore. Recently you came up with a new challenge for yourself: kick the packages until the delivery is completed. Though you must kick the package as little as possible, so you don’t get a bad review or do too much for the mega corporation! The game will play similar to Terraria's golf mini-game and Cursed To Golf. 

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/720823c6-9b42-40fc-8578-301723f8b914" />

[Terraria](https://store.steampowered.com/app/105600/Terraria/)

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/aaf43ea6-dff7-4604-bfba-f397b8e5fc00" />

[Cursed to Golf](https://store.steampowered.com/app/1726120/Cursed_to_Golf/)

# Detailed Features and Mechanics

## Interactions and Rules
### Movement 
The player can move left, right and jump. The player will have basic movement as they move around the package to kick it. The package's movement will vary based on direction the player chooses it to go and how long the player presses the kick button. The package will not move far if not pressed for long enough and far if held for a long time. Both the player and the packages will be affected by gravity. 

<img width="960" alt="Movement example" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/02_movement.png" />

### Player's Kick
The player will be able to set up a kick next to the package based on proximity. The player will be able to aim the kick based on mouse position. When the player holds down the kick button the power of the kick will cycle from the weakest to the hardest kick. The player will be able to cancel the kick if they desire a better angle. 

<img width="960" alt="Kick example" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/03_kick.png" />

### Package Health 
The package will start each level with a fixed amount of health. The package will take a small amount of damage each time its kicked and a large amount when it collides with a hazard. 

<img width="960" alt="Package damage states" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/04_package_states.png" />

### Levels
The game will feature a tutorial level and 3 regular levels. Each level will feature a place to get packages and a place to deliver them to. Along the way there will be hazards that the player must avoid kicking the package into. (Also, each level may have sub objectives to discover.)

### Hazards 
The player must avoid kicking the packages into hazards to deliver them "safely". The hazards to avoid include spikes, puddles, and lasers.

<img width="960" alt="Hazards concept art" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/05_hazards.png" />

### Delivery Truck and Dolly
The courier's shift begins at the Not Amazon delivery truck parked in the loading area outside the hotel. The courier loads the packages onto a dolly and wheels it into each area of the hotel. At the start of every level, the dolly sits by the entrance and holds that level's package supply, which is always one more package than the number of deliveries required. The dolly releases one package at a time, and when a package is destroyed or lost, the next one comes off the dolly at a penalty to the delivery performance. Once every delivery in the level is complete, the player pushes the dolly through the exit to reach the next area. While pushing the dolly, the player cannot jump or kick.

<img width="960" alt="Delivery truck and dolly" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/06_truck_dolly.png" />

### Delivery Zone
The delivery zone is the destination for the packages. As long as all the packages are within the zone the delivery will be marked as completed.

<img width="960" alt="Delivery zone" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/07_delivery_zone.png" />

### Customer Satisfaction / Performance on delivery
When all the packages are delivered the player will get a score based on the condition of them. Ideally the player will want to kick the packages as little as possible to cause the least damage.

## Objectives
The main objective is to deliver all packages to the delivery zone while they suffer the least amount of damage.

### Conflict
The player must efficiently kick the package until the delivery is completed while avoiding all hazards. The better the condition of the package the higher the player's score. 

## Menus and Interfaces

### HUD
The HUD, or Heads Up Display, shows the information the player needs during a stage while keeping the center of the screen clear for kicking. The top-left corner lists the stage objectives, such as "Deliver packages 1/3," along with any optional sub-objectives. The bottom-left corner shows one icon for every package in the stage. The active package has a white outline, delivered packages receive a green checkmark, and destroyed or lost packages receive a red X. This lets the player see at a glance whether they still have enough packages left to finish the level.

The kick direction and power only appear beside the character while the player is aiming. When the player holds the left mouse button near the package, an arrow points toward the cursor and charges the longer the button is held, and a right click cancels the kick. When a package rests inside a delivery zone, a five-second confirmation timer appears directly above it. The condition of each package is shown on the package sprite itself as intact, damaged, or destroyed instead of on a health bar.

<img width="960" alt="HUD concept" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/08_hud.png" />

### Main Menu
The main menu will feature the title of the game, "Handle With Care," and buttons to start the game, open the settings, or exit the game. The background will be a text-free version of the hotel hallway capsule art, and the main theme will play in the background.

<img width="960" alt="Main Menu concept" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/09_main_menu.png" />

### Settings
The settings menu will allow the player to adjust the music and sound effect volume with sliders. It will also list the game controls and the credits for the development team. The controls are A and D to move, Space to jump, holding the left mouse button near a package to aim and charge a kick, releasing the left mouse button to kick, pressing the right mouse button to cancel a kick, and pressing R to restart the level. A back button will return the player to the main menu.

<img width="960" alt="Settings menu concept" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/10_settings.png" />

### Win / Lose Screen
When every delivery zone in the final level has been completed, the player will see a "Successful Delivery" screen. If every package in a level is destroyed, the player loses and will instead see a "Failed Delivery" screen. Both screens will show the statistics of the run, including the number of packages delivered and the number of packages destroyed or lost. The win screen will play a confetti overlay and the win chime, while the lose screen will play the lose sound. Both screens will have a back button that returns the player to the main menu.

<img width="960" alt="Win and Lose screens" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/11_win_lose.png" />

## Characters and Story
### The Courier
The player controls an underpaid delivery driver for <em>Not Amazon</em>. The courier looks like a dopey teenager, with a red hoodie, a brown backwards cap, wide blue eyes, and a grin shaped like a square bracket. While the player aims a kick, the courier's head follows the cursor so the player can always tell where the next kick is headed. The courier is not a villain and never harms anyone. They have simply stopped caring about doing the job the proper way, and they would rather turn every delivery into a game.

<img width="960" alt="The Courier concept art" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/12_courier.png" />

### Hotel Guests
The guests waiting on their packages are not enemies and will never chase or attack the player. They exist for comedy, watching from their doors as their packages bounce down the hallway and reacting to the condition of the box once it finally arrives.

### Story
The courier has been assigned a route at a large hotel full of guests waiting on their orders. At the start of each area, the courier carefully wheels the packages in on a dolly, sets them down, and then kicks every single one of them to its destination. Every kick wears the box down a little more, so the courier has to get each package to its door before it falls apart. As one guest puts it, "You were carrying them perfectly fine five seconds ago." Once a package settles on its delivery mat, the courier snaps a proof of delivery photo, no matter how battered the box looks. The shift takes the courier from the loading area outside the hotel, through the lobby and the guest hallways, and up the stairwell.

