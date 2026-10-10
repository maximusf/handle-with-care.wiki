# Game Engine
* **Godot** - We are using Godot because it provides the tools and features we need to develop our game effectively. Its simple interface and powerful game development tools allow our team to work efficiently and bring our project to life.
# Other Software / Tools
* **Git / GitHub** - Host and manage game files and assets to centralize workflow to one unified source
* **FL Studio** - Sound editing software to create music and sound effects
* **Aseprite** - Create and animate sprites
# Executable Platforms
The game will be released as a Windows Executable
# Scenes State Diagram
<div align="center"><img width="767" height="490" alt="Scene State Diagram" src="https://github.com/user-attachments/assets/9764c6b6-c091-4954-bbd0-dc634fe433c5" /></div>

# Scene List
## Main Menu - Scene 00
| **Main Menu - Scene 00** | **Descriptions** |
|---|---|
| **Objective** | - Provides the **player** a way to start and exit the game <br>- Allows the player to view settings|
| **Outgoing Transitions** | - TO Level 01 WHEN Player presses "Start" button <br>- TO Settings WHEN Player presses "Settings" button <br>- TO Exit WHEN Player presses "Exit" button|
| **Comments** | This is the first scene the player should see when entering the game |

## Level 01 Tutorial - Scene 01
| **Level 01 Tutorial - Scene 01** | **Descriptions** |
|---|---|
| **Objective** | - Tutorial level to teach controls and game mechanics <br> - **Player** will need to deliver the various different **packages** without losing/breaking them <br> - **Player** has optional mission objectives Ex. "Deliver packages in under 5 minutes"|
| **Outgoing Transitions** | - TO Level 02 WHEN Player delivers all **packages** <br> - To Lose Menu WHEN Player breaks all **packages**|
| **Comments** | This scene will be similar to a Tutorial Level. It will teach the player the basic kicking mechanics and introduce the first types of packages |

## Level 02 - Scene 02
| **Level 02 - Scene 02** | **Descriptions** |
|---|---|
| **Objective** | - **Player** will need to deliver the various different **packages** without losing/breaking them <br> - **Player** has optional mission objectives Ex. "Deliver packages in under 5 minutes"|
| **Outgoing Transitions** | - TO Level 03 WHEN Player delivers all **packages**  <br> - To Lose Menu WHEN Player breaks all **packages**|
| **Comments** | Introduce new "Types" of packages and hazards |

## Level 03 - Scene 03
| **Level 03 - Scene 03** | **Descriptions** |
|---|---|
| **Objective** | - **Player** will need to deliver the various different **packages** without losing/breaking them <br> - **Player** has optional mission objectives Ex. "Deliver packages in under 5 minutes"|
| **Outgoing Transitions** | - TO Level 04 WHEN Player delivers all **packages** <br> - To Lose Menu WHEN Player breaks all **packages** | 
| **Comments** | N/A |

## Level 04 Final Level - Scene 04
| **Level 04 Final Level - Scene 04** | **Descriptions** |
|---|---|
| **Objective** | - **Player** will need to deliver the various different **packages** without losing/breaking them <br> - **Player** has optional mission objectives Ex. "Deliver packages in under 5 minutes"|
| **Outgoing Transitions** | - TO Win Menu WHEN Player delivers all **packages** <br> - To Lose Menu WHEN Player breaks all **packages**| 
| **Comments** | N/A |

## Lose Menu - Scene 05
| **Lose Menu - Scene 05** | **Descriptions** |
|---|---|
| **Objective** | - Displays the player with a "Failed Delivery" message and provide the statistics of the players run  |
| **Outgoing Transitions** | - TO Main Menu WHEN Player presses "Back" button|
| **Comments** | N/A |

## Win Menu - Scene 06
| **Win Menu - Scene 06** | **Descriptions** |
|---|---|
| **Objective** | - Displays the player with a "Successful Delivery" message and provide the statistics of the players run  |
| **Outgoing Transitions** | - TO Main Menu WHEN Player presses "Back" button |
| **Comments** | N/A |

## Settings - Scene 07
| **Settings - Scene 07** | **Descriptions** |
|---|---|
| **Objective** | - Allows the Player to change settings like volume <br> - Allows the Player to see the game controls |
| **Outgoing Transitions** | - TO Main Menu WHEN Player presses "Back" button|
| **Comments** | N/A |

# Level Designs
All four levels take place in one hotel, with each level built as its own scene for a different area of the building. Each level begins with a dolly by the entrance that holds that level's package supply, and the dolly releases one package at a time. Every level provides one more package than the number of deliveries it requires, so a single destroyed or lost package can still be recovered from.

If the player no longer has enough packages left to fill every remaining delivery zone, they will need to restart the level by pressing R. If every package in the level is destroyed, the player loses and the Failed Delivery screen appears.

Delivery zones are marked mats in front of their destinations. When a package comes to rest on a mat, the mat turns yellow and a five-second proof of delivery photo timer begins. If the package is knocked off the mat, the timer resets. When the timer finishes, the camera flashes, the mat turns green, and the package locks in place. Once every mat in the level is green, a level complete sound effect plays, the exit unlocks, and the player can continue to the next level by pushing the dolly into the next area. While pushing the dolly, the player cannot jump or kick.

Since every kick wears down the package, each delivery route is designed to take only about three to five kicks, leaving the player a few extra kicks to correct mistakes before the package is destroyed.

## Level 01 Tutorial - Hotel Exterior
| **Level 01 Tutorial** | **Details** |
|---|---|
| **Setting** | The loading area outside the hotel, where the delivery truck is parked |
| **Deliveries** | 1 required, 2 available |
| **Hazards** | - A small puddle that makes the package slide farther <br> - A curb and entry steps that make the package bounce |
| **Puzzles** | None |
| **Design Goal** | - Teaches moving, jumping, aiming, charging, and canceling a kick with short on-screen prompts <br> - Mostly flat ground so the player learns how charge affects distance <br> - Introduces the delivery mat and photo timer at the receiving platform by the hotel doors |

<img width="960" alt="Level 01 layout" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/13_level01_layout.png" />

## Level 02 - Lobby
| **Level 02** | **Details** |
|---|---|
| **Setting** | The hotel lobby with the front desk, a decorative fountain, and a luggage storage room |
| **Deliveries** | 2 required, 3 available |
| **Hazards** | - Wet floor that makes packages slide, marked by a wet floor sign that can also be used as a ramp <br> - Robot vacuum that patrols a fixed route and pushes packages off course <br> - Decorative fountain that ruins a package left in the water for more than a moment |
| **Puzzles** | Wall lever that opens the luggage storage door when a package is kicked into it |
| **Design Goal** | - Introduces moving hazards and the first puzzle <br> - Delivery mats are at the bell desk and inside the luggage storage room |

<img width="960" alt="Level 02 layout" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/14_level02_layout.png" />

## Level 03 - Guest Hallway
| **Level 03** | **Details** |
|---|---|
| **Setting** | A long guest hallway lined with numbered room doors |
| **Deliveries** | 2 required, 4 available |
| **Hazards** | - Housekeeping cart that moves along the hallway and blocks or deflects packages <br> - Guest room doors that swing open and knock packages away <br> - Potted cacti <br> - Robot vacuum |
| **Puzzles** | Pressure plate that must hold a package for two seconds to latch the freight door open |
| **Design Goal** | - Delivery mats are doormats in front of numbered rooms <br> - Tests precise, low-power kicks, since a strong kick can overshoot the correct door |

<img width="960" alt="Level 03 layout" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/15_level03_layout.png" />

## Level 04 Final Level - Stairwell
| **Level 04** | **Details** |
|---|---|
| **Setting** | The hotel stairwell, with guest room doors on each landing |
| **Deliveries** | 3 required, 5 available |
| **Hazards** | - Stairs that make packages bounce unpredictably <br> - Windows on the landings that bounce back a weak hit but shatter from a strong one, sending the package outside where it is lost <br> - Robot vacuum crossing one landing <br> - Housekeeping cart blocking another landing |
| **Puzzles** | Wall switch on a lower landing that must be hit by bouncing a package down the stairs to unlock the top landing |
| **Design Goal** | - Combines the hazards and puzzles from earlier levels <br> - Forces the player to choose between careful low-power kicks and risky launches that could go through a window |

<img width="960" alt="Level 04 layout" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/16_level04_layout.png" />

# Game Objects / Component Diagrams
## Main Menu

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/1c4120e6-26ab-455b-aa47-a2038362a742" />

## Levels 01-04
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/993bafa1-3c3b-4ddf-9e20-161bddfe9d81" />

## Win / Lose / Settings Menus
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/2b7c8cd4-b438-470c-8522-8af678b79df4" />

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/62280021-163f-4313-9f56-543facefb64d" />

# Game Object List

## Player (Prefab)
| **Player** | **Game Object** |
|---|---|
| **Group** | - Player  |
| **Required Nodes/Components** | - CharacterBody2D (Root Node) <br> - AnimatedSprite2D <br> - CollisionShape2D (To Collide with physics) <br> - Area2D (To Detect packages) <br> - AudioStreamPlayer2D|
| **Associated Game Objects** | - Package <br> - Level_Manager <br> - Hazard|
| **Comments** | - This player will be used in all Level Scenes  |

## Package (Prefab)
| **Package** | **Game Object** |
|---|---|
| **Group** | - packages  |
| **Required Nodes/Components** | - RigidBody2D (Root Node) <br> - AnimatedSprite2D <br> - CollisionShape2D(To Collide with physics) <br> - AudioStreamPlayer2D |
| **Associated Game Objects** | - Player <br> - Level_Manager <br> - Hazard|
| **Comments** | - There will be many types of packages |

## Delivery_Zone (Prefab)
| **Delivery_Zone** | **Game Object** |
|---|---|
| **Group** | - Delivery_Zone  |
| **Required Nodes/Components** | - Area2D (Root Node) <br> - CollisionShape2D <br> - Label <br> - Sprite2D <br> - AudioStreamPlayer2D |
| **Associated Game Objects** | - Packages <br> - Level_Manager |
| **Comments** | - The location where the packages will be delivered <br> - The Label will display how many packages are required in the zone|

## Hazard (Prefab)
| **Hazard** | **Game Object** |
|---|---|
| **Group** | - Hazard  |
| **Required Nodes/Components** | - Area2D (Root Node) <br> - CollisionShape2D <br> - Sprite2D <br> - AudioStreamPlayer2D |
| **Associated Game Objects** | - Packages <br> - Level_Manager |
| **Comments** | - There are multiple hazards with differing sprite images and audio, but they all essentially do the same thing which is to manipulate the packages position |

## Pressure Plate (Prefab)
| **Pressure Plate** | **Game Object** |
|---|---|
| **Group** | - interaction  |
| **Required Nodes/Components** | - Area2D (Root Node) <br> - CollisionShape2D <br> - Sprite2D <br> - AudioStreamPlayer2D |
| **Associated Game Objects** | - Player <br> - Packages <br> - Level_Manager |
| **Comments** | - Detects if either the player or package is on top  |

## Lever (Prefab)
| **Lever** | **Game Object** |
|---|---|
| **Group** | - interaction  |
| **Required Nodes/Components** | - Area2D (Root Node) <br> - CollisionShape2D <br> - Sprite2D <br> - AudioStreamPlayer2D |
| **Associated Game Objects** | - Player <br> - Packages <br> - Level_Manager |
| **Comments** | - Can be pulled by collision by both the package and player  |


## Level_Manager
| **Level_Manager** | **Game Object** |
|---|---|
| **Group** | - Levels  |
| **Required Nodes/Components** | - Node (Root Node) <br> - Level_0# (The current Level) <br> - User_Interface <br> - Camera2D <br> - AudioStreamPlayer|
| **Associated Game Objects** | N/A |
| **Comments** | - This is the main node that everything will be played on - Will handle the swapping of Levels <br> - Will handle the camera movement <br> - Will handle the UI <br> - Will handle the background music |

## User_Interface
| **User_Interface** | **Game Object** |
|---|---|
| **Group** | - N/A |
| **Required Nodes/Components** | - CanvasLayer (Root Node) <br> - Main_Menu (GO) <br> - Settings_Menu (GO) <br> - Win_Menu (GO) <br> - Lose_Menu (GO) <br> - HUD (GO) |
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - This will contain all User Interfaces of the game, like the menus |

## Main_Menu
| **Main_Menu** | **Game Object** |
|---|---|
| **Group** | - UI |
| **Required Nodes/Components** | - Control (Root Node) <br> - Button <br> - Label <br> - AudioStreamPlayer|
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - This will be the UI that displays a Play Button, Settings Button, and Exit Button |

## Settings_Menu
| **Settings_Menu** | **Game Object** |
|---|---|
| **Group** | - UI |
| **Required Nodes/Components** | - Control (Root Node) <br> - Button <br> - Label <br> - AudioStreamPlayer|
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - This will be the UI that displays game controls <br> - Allows the user to change the volume for sounds <br> - Has a back button to return to Main_Menu |

## Win_Menu
| **Win_Menu** | **Game Object** |
|---|---|
| **Group** | - UI |
| **Required Nodes/Components** | - Control (Root Node) <br> - Button <br> - Label <br> - AudioStreamPlayer|
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - This will be the UI that displays a win screen <br> - Shows the stats of the Player <br> - Has a back button to return to Main_Menu |

## Lose_Menu
| **Lose_Menu** | **Game Object** |
|---|---|
| **Group** | - UI |
| **Required Nodes/Components** | - Control (Root Node) <br> - Button <br> - Label <br> - AudioStreamPlayer|
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - This will be the UI that displays a lose screen <br> - Shows the stats of the Player <br> - Has a back button to return to Main_Menu |

## HUD
| **HUD** | **Game Object** |
|---|---|
| **Group** | - UI |
| **Required Nodes/Components** | - Control (Root Node) <br> - Label <br> - TextureProgressBar |
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - This will be the HUD displaying the level objectives as well as the kicking meters |


## Level 01
| **Level 01** | **Game Object** |
|---|---|
| **Group** | - Levels  |
| **Required Nodes/Components** | - Node2D (Root Node) <br> - Player (GO) <br> - Package (GO) <br> - Delivery_Zone (GO) <br> - Hazard (GO) <br> - TileMap / TileMapLayer |
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - Levels get increasingly difficult as the level increases <br> - Move on to next level when all packages delivered |

## Level 02
| **Level 02** | **Game Object** |
|---|---|
| **Group** | - Levels  |
| **Required Nodes/Components** | - Node2D (Root Node) <br> - Player (GO) <br> - Package (GO) <br> - Delivery_Zone (GO) <br> - Hazard (GO) <br> - TileMap / TileMapLayer |
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - Levels get increasingly difficult as the level increases <br> - Move on to next level when all packages delivered |

## Level 03
| **Level 03** | **Game Object** |
|---|---|
| **Group** | - Levels  |
| **Required Nodes/Components** | - Node2D (Root Node) <br> - Player (GO) <br> - Package (GO) <br> - Delivery_Zone (GO) <br> - Hazard (GO) <br> - TileMap / TileMapLayer |
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - Levels get increasingly difficult as the level increases <br> - Move on to next level when all packages delivered |

## Level 04
| **Level 04** | **Game Object** |
|---|---|
| **Group** | - Levels  |
| **Required Nodes/Components** | - Node2D (Root Node) <br> - Player (GO) <br> - Package (GO) <br> - Delivery_Zone (GO) <br> - Hazard (GO) <br> - TileMap / TileMapLayer |
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - Final Level|


# Node/Component List

| **CharacterBody2D** | **Node** |
|---|---|
| **Description** | - Handles player movement and collisions with the level <br> - Will be used as the root node for the Player Game Object |
| **Comments** | - Provided by Godot |

| **RigidBody2D** | **Node** |
|---|---|
| **Description** | - Gives package physics <br> - Will be used as the root node for the Package Game Object |
| **Comments** | - Provided by Godot |

| **AnimatedSprite2D** | **Node** |
|---|---|
| **Description** | - Responsible for handling our animations for Game Objects |
| **Comments** | - Provided by Godot |

| **Sprite2D** | **Node** |
|---|---|
| **Description** | - Displays a 2D image <br> - Used for Delivery Zone |
| **Comments** | - Provided by Godot |

| **CollisionShape2D** | **Node** |
|---|---|
| **Description** | - Defines the character's collision boundaries and allows it to interact with other objects and the environment with engine physics |
| **Comments** | - Provided by Godot |

| **Area2D** | **Node** |
|---|---|
| **Description** | - Will be used to detect physics bodies entering or exiting. <br> - When the package is in kicking range <br> - When the package is in the delivery zone |
| **Comments** | - Provided by Godot |

| **Camera2D** | **Node** |
|---|---|
| **Description** | - Allows the player to view the game by following game objects in the scene <br> - Camera will follow the Player Game Object <br> - When Player kicks a package, while the package is in the air the camera will follow the package <br> - When package touches the ground, the camera will smoothly go back to following the player |
| **Comments** | - Provided by Godot |

| **Node** | **Node** |
|---|---|
| **Description** | - Base Node that's used to organize game objects <br> Root Node for Level_Manager |
| **Comments** | - Provided by Godot |

| **Node2D** | **Node** |
|---|---|
| **Description** | - A 2D Base Node with position, rotation, and scale that's used to organize game objects. <br> Root Node for each Level |
| **Comments** | - Provided by Godot |

| **TileMapLayer** | **Node** |
|---|---|
| **Description** | - Will be used to draw the levels <br> - Used by each Level |
| **Comments** | - Provided by Godot |

| **CanvasLayer** | **Node** |
|---|---|
| **Description** | - Puts all UI in front of the level <br> - Root node for User_Interface  |
| **Comments** | - Provided by Godot |

| **Control** | **Node** |
|---|---|
| **Description** | - Base node for UI panels <br> - Root node for all Menus and HUD  |
| **Comments** | - Provided by Godot |

| **Button** | **Node** |
|---|---|
| **Description** | - Clickable UI Element <br> - Used to press Play, Exit, Back... etc |
| **Comments** | - Provided by Godot |

| **Label** | **Node** |
|---|---|
| **Description** | - Displays text <br> - Used in all User_Interface Game Objects |
| **Comments** | - Provided by Godot |

| **TextureProgressBar (Subject to change)** | **Node** | 
|---|---|
| **Description** | - Displays a progress bar <br> - Used for kick-power |
| **Comments** | - Provided by Godot |

| **AudioStreamPlayer** | **Node** |
|---|---|
| **Description** | - Plays non-positional audio <br> - Used for background music and menu SFX |
| **Comments** | - Provided by Godot |

| **AudioStreamPlayer2D** | **Node** |
|---|---|
| **Description** | - Plays positional audio <br> - Used for in-game SFX  |
| **Comments** | - Provided by Godot |


# Art List
## Visual Assets

| Player Sprite Body | Details |
|---|---|
| **Description** | Asset for player body |
| **Format** | PNG RGBA Sprite Sheet with 48x64 cells |
| **Animated Sequences** | - Jump <br> - Walk <br> - Kick  |
| **Comments** | The player character will have a separate body from their head. This will make it easier for the player to tell where they are aiming. |
| **Concept Art** | <img width="384" height="295" alt="player_preview_Body_8x" src="https://github.com/user-attachments/assets/8669e6e5-1657-4df4-9ce6-0d40b052a8ab" /> |

| Player Sprite Head | Details |
|---|---|
| **Description** | Asset for player head |
| **Format** | PNG RGBA Sprite Sheet with 48x64 cells |
| **Animated Sequences** | Eye brows will furrow when the bar hits the max power and relax when low power  |
| **Comments** | Separate from the player body to follow the direction arrow |
| **Concept Art** | <img width="270" height="223" alt="player_preview_HEAD8x" src="https://github.com/user-attachments/assets/7d475564-0bbd-4f68-9c7f-9737be773833" /> |

| Package - Full health | Details |
|---|---|
| **Description** | Package when it has full health |
| **Format** | PNG RGBA |
| **Comments** | N/A |
| **Concept Art** | <img width="248" height="256" alt="package_preview_FULL8x" src="https://github.com/user-attachments/assets/ba79a8ce-2f01-4c7c-9b25-d59e866677db" /> |

| Package - Damaged | Details |
|---|---|
| **Description** | Package after it has taken damage from kicks or hazards |
| **Format** | PNG RGBA |
| **Comments** | N/A |
| **Concept Art** | <img width="384" alt="Package damaged" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_package_damaged.png" /> |

| Package - Destroyed | Details |
|---|---|
| **Description** | Package when its health reaches zero |
| **Format** | PNG RGBA |
| **Comments** | N/A |
| **Concept Art** | <img width="384" alt="Package destroyed" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_package_destroyed.png" /> |

| Checkmark Sprite | Details |
|---|---|
| **Description** | Check mark to go over delivered packages |
| **Format** | PNG RGBA |
| **Comments** | N/A |
| **Concept Art** | <img width="384" alt="Checkmark sprite" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_checkmark.png" /> |

| X mark sprite | Details |
|---|---|
| **Description** | X mark to go over destroyed packages |
| **Format** | PNG RGBA |
| **Comments** | N/A |
| **Concept Art** | <img width="384" alt="X mark sprite" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_xmark.png" /> |

| Ground - Grassy | Details |
|---|---|
| **Description** | Sprite for ground consisting of grass and dirt.  |
| **Format** | PNG RGBA |
| **Comments** | N/A |
| **Concept Art** | <img width="384" alt="Grassy ground tile" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_ground_grassy.png" /> |

| Ground - Interior flooring | Details |
|---|---|
| **Description** | Sprite for an interior ground. Tile flooring |
| **Format** | PNG RGBA |
| **Comments** | N/A |
| **Concept Art** | <img width="384" alt="Interior flooring tile" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_ground_interior.png" /> |

| Concrete Wall | Details |
|---|---|
| **Description** | Walls for a building made of concrete. |
| **Format** | PNG RGBA |
| **Comments** | N/A |
| **Concept Art** | <img width="384" alt="Concrete wall tile" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_concrete_wall.png" /> |

| Roof | Details |
|---|---|
| **Description** | Roof for a building with black tiles. |
| **Format** | PNG RGBA |
| **Comments** | N/A |
| **Concept Art** | <img width="384" alt="Roof tile" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_roof.png" /> |

| Level Main BG | Details |
|---|---|
| **Description** | Background seen behind the player.  |
| **Format** | PNG RGBA |
| **Comments** | The main background for levels. This sprite will at least be 1920x1080 and extended to better fit levels. In the future might be modified to be themed. |
| **Concept Art** | <img width="384" alt="Level main background" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_level_bg.png" /> |

| Spikes | Details |
|---|---|
| **Description** | Spikes hazard. |
| **Format** | PNG RGBA |
| **Comments** | The spikes will attach to walls or floors. |
| **Concept Art** | <img width="384" alt="Spikes hazard" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_spikes.png" /> |

| Puddle Sprite | Details |
|---|---|
| **Description** | Puddle Hazard |
| **Format** | PNG RGBA Sprite Sheet with 48x12 cells |
| **Animated Sequences** | Swirling |
| **Comments** | N/A|
| **Concept Art** | <img width="384" alt="Puddle animation" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_puddle.gif" /> |

| Main Menu BG | Details |
|---|---|
| **Description** | Background for main menu |
| **Format** | PNG RGBA |
| **Comments** | Required to be at least 1920x1080. |
| **Concept Art** | <img width="384" alt="Main menu background" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_main_menu_bg.png" /> |

| Settings Menu BG | Details |
|---|---|
| **Description** | Background for settings menu |
| **Format** | PNG RGBA |
| **Comments** | Required to be at least 1920x1080. |
| **Concept Art** | <img width="384" alt="Settings menu background" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_settings_bg.png" /> |

| Win Overlay | Details |
|---|---|
| **Description** | Will appear on the player's screen when they win. |
| **Format** | PNG RGBA Sprite Sheet with 240x135 cells |
| **Animated Sequences** | Confetti, 8 frames |
| **Comments** | Animation not necessary but would be nice. It will be similar to happy wheels "victory" screen. |
| **Concept Art** | <img width="384" alt="Win overlay" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_win_overlay.png" /> |

| Lose Overlay | Details |
|---|---|
| **Description** | Will appear on the player's screen when they lose. |
| **Format** | PNG RGBA |
| **Comments** | N/A |
| **Concept Art** | <img width="384" alt="Lose overlay" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_lose_overlay.png" /> |


| Lever | Details |
|---|---|
| **Description** | A lever that will be flipped to activate something. |
| **Format** | PNG RGBA Sprite Sheet with 32x32 cells |
| **Animated Sequences** | - Off <br> - Mid <br> - On |
| **Comments** | N/A |
| **Concept Art** | <img width="384" alt="Lever" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_lever.png" /> |

| Pressure Plate | Details |
|---|---|
| **Description** | A pressure plate on a surface that can be activated. |
| **Format** | PNG RGBA Sprite Sheet with 32x16 cells |
| **Animated Sequences** | - Up <br> - Down |
| **Comments** | N/A |
| **Concept Art** | <img width="384" alt="Pressure plate" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_pressure_plate.png" /> |

| Wall Switch | Details |
|---|---|
| **Description** | A wall mounted switch, an alternative to the lever. |
| **Format** | PNG RGBA Sprite Sheet with 32x32 cells |
| **Animated Sequences** | - Off <br> - On |
| **Comments** | N/A |
| **Concept Art** | <img width="384" alt="Wall switch" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_wall_switch.png" /> |

| Power Arrow | Details |
|---|---|
| **Description** | Arrow that shows the direction of a kick. |
| **Format** | PNG RGBA Sprite Sheet with 64x16 cells |
| **Animated Sequences** | Six charge steps from low power to full power |
| **Comments** | Will start off green and transition to red. |
| **Concept Art** | <img width="576" alt="Power arrow" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_power_arrow.png" /> |

| Effects | Details |
|---|---|
| **Description** | Feedback effects: kick impact, cardboard debris, dust puff, puddle splash, guest reaction bubbles, camera flash and photo timer. |
| **Format** | PNG RGBA Sprite Sheets. Kick impact and debris 32x32 cells, dust puff 32x16, puddle splash 48x32, reaction bubbles 16x16, camera flash 32x32, photo timer 32x24 |
| **Animated Sequences** | - Kick impact hit <br> - Debris burst <br> - Dust puff <br> - Puddle splash <br> - Camera flash <br> - Photo timer countdown |
| **Comments** | Reaction bubbles are one frame each: exclamation mark, question mark, heart and anger mark. |
| **Concept Art** | <img width="640" alt="Effects" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_fx.png" /> |

| Laser | Details |
|---|---|
| **Description** | Security tripwire laser hazard made of an emitter, a beam and a receiver. |
| **Format** | PNG RGBA Sprite Sheets. Emitter and receiver 16x16 cells, beam 32x16 cells, impact 32x32 cells, warning sign 16x16 |
| **Animated Sequences** | - Emitter off, warming, on <br> - Beam on, powering down <br> - Receiver off, on, tripped <br> - Impact burst |
| **Comments** | The beam cell tiles horizontally so the laser can be any length. |
| **Concept Art** | <img width="640" alt="Laser" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_laser.png" /> |

| Hotel Tileset | Details |
|---|---|
| **Description** | Tiles for the hotel interior and exterior, plus doors, windows, delivery mats and wall decor. |
| **Format** | PNG RGBA tile sheet, 256x224 with 32x32 tiles |
| **Comments** | Doors are 2x3 tiles, windows are 2x2 tiles and delivery mats are 2x1 tiles. |
| **Concept Art** | <img width="624" alt="Hotel tileset" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_hotel_tileset.png" /> |

| Delivery Truck | Details |
|---|---|
| **Description** | The YEET step van parked in the loading area. |
| **Format** | PNG RGBA, 192x96 |
| **Comments** | White van with the YEET wordmark. |
| **Concept Art** | <img width="480" alt="YEET delivery truck" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_delivery_truck.png" /> |

| Dolly | Details |
|---|---|
| **Description** | Hand truck that holds each level's package supply. |
| **Format** | PNG RGBA Sprite Sheet with 40x64 cells |
| **Animated Sequences** | - Idle <br> - Roll |
| **Comments** | N/A |
| **Concept Art** | <img width="384" alt="Dolly" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_dolly.png" /> |

| Package Variants | Details |
|---|---|
| **Description** | Alternative looks for the basic package: flap box, YEET box, cereal box and pizza box. |
| **Format** | PNG RGBA Sprite Sheets with 32x32 cells |
| **Animated Sequences** | - Intact <br> - Damaged <br> - Destroyed |
| **Comments** | The cereal and pizza boxes are everyday boxes that a sender reused as a parcel, so they carry a shipping label. |
| **Concept Art** | <img width="640" alt="Package variants" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_package_variants.png" /> |

| Package Types | Details |
|---|---|
| **Description** | Gimmick packages: small, long, mailer, fragile, large, heavy, bouncy, cold, balloon, explosive and animal. |
| **Format** | PNG RGBA Sprite Sheets. Cell size depends on the type |
| **Animated Sequences** | Three to six damage stages per type |
| **Comments** | Stretch goal. These are drawn but not required for the four planned levels. |
| **Concept Art** | <img width="800" alt="Package types" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_package_types.png" /> |

| Hotel Guests | Details |
|---|---|
| **Description** | Thirteen guests who wait at their doors and react to the delivery. |
| **Format** | PNG RGBA Sprite Sheets with 48x64 cells |
| **Animated Sequences** | - Idle <br> - Blink <br> - Happy <br> - Laughing <br> - Shocked <br> - Angry <br> - Confused <br> - Sad |
| **Comments** | One frame per expression. |
| **Concept Art** | <img width="800" alt="Hotel guests" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_guests.png" /> <br> <img width="800" alt="Guest expressions" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_guest_expressions.png" /> |

| Hotel Props | Details |
|---|---|
| **Description** | Decoration and level props such as the fountain, robot vacuum, housekeeping cart, front desk and elevator. |
| **Format** | PNG RGBA. Animated props are Sprite Sheets |
| **Animated Sequences** | - Fountain flow <br> - Robot vacuum patrol, bump, stuck <br> - Housekeeping cart roll <br> - Luggage door and elevator closed, half, open |
| **Comments** | 52 props in total. Several props come in more than one design for variety. |
| **Concept Art** | <img width="800" alt="Hotel props 1" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_props_1.png" /> <br> <img width="800" alt="Hotel props 2" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_props_2.png" /> |

| UI Kit | Details |
|---|---|
| **Description** | Cardboard themed buttons, panels, sliders, checkbox, key cap and mouse icons for the menus. |
| **Format** | PNG RGBA. Buttons and panels are nine-patch |
| **Animated Sequences** | Button normal, hover, pressed, disabled |
| **Comments** | N/A |
| **Concept Art** | <img width="800" alt="UI kit" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_ui_kit.png" /> |

| HUD and Result Screen Sprites | Details |
|---|---|
| **Description** | Panels, ribbons, stars, stat icons and package slots used by the HUD, the win screen and the lose screen. |
| **Format** | PNG RGBA. Panels are nine-patch |
| **Animated Sequences** | N/A |
| **Comments** | N/A |
| **Concept Art** | <img width="800" alt="HUD and result screen sprites" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_screen_sprites.png" /> |

| Title Logo | Details |
|---|---|
| **Description** | Handle With Care logo for the main menu. |
| **Format** | PNG RGBA, 135x59 |
| **Comments** | N/A |
| **Concept Art** | <img width="384" alt="Title logo" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_title_logo.png" /> |

| Game Icon | Details |
|---|---|
| **Description** | Icon for the executable and window. |
| **Format** | PNG RGBA, 64x64 and 256x256 |
| **Comments** | N/A |
| **Concept Art** | <img width="128" alt="Game icon" src="https://raw.githubusercontent.com/wiki/maximusf/handle-with-care/images/art_game_icon.png" /> |

| Provided Font | Details |
|---|---|
| **Description** | Font provided by Godot |
| **Format** | Font |
| **Comments** | N/A |
| **Concept Art** | |

## Audio Assets

| Main theme | Details |
|---|---|
| **Description** | Main theme that plays during the main menu and settings |
| **Type** | Music |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** | TBD... |
| **Concept Art** |  |

| Level Theme | Details |
|---|---|
| **Description** | The basic level theme. |
| **Type** | music |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** | Minimalistic |
| **Concept Art** | The rain formerly known as purple from Risk of Rain 2 |

| Win Chime | Details |
|---|---|
| **Description** | The sound that will play when the player wins. |
| **Type** | SFX |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** | Will probably sound like Happy Wheel's win sound. |
| **Concept Art** |  |

| Lose Sound | Details |
|---|---|
| **Description** | The sound that will play when the player loses. |
| **Type** | SFX |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** | Will resemble Team Fortress 2 losing sound with boos. |
| **Concept Art** |  |

| Kick | Details |
|---|---|
| **Description** | The sound that will play when the player kicks a package. |
| **Type** | SFX |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** | N/A |
| **Concept Art** |  |

| Whoosh | Details |
|---|---|
| **Description** | The sound that will play when the package is traveling through the air |
| **Type** | SFX |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** | N/A |
| **Concept Art** |  |

| Plop - solid | Details |
|---|---|
| **Description** | The sound that plays when the package collides with a solid surface. |
| **Type** | SFX |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** | N/A |
| **Concept Art** |  |

| Plop - Hazard | Details |
|---|---|
| **Description** |  The sound that plays when the package collides with a hazard. |
| **Type** |  SFX|
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** |  N/A |
| **Concept Art** |  |

| Package destroyed | Details |
|---|---|
| **Description** | The sound that plays when a package is destroyed.  |
| **Type** | SFX |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** | N/A |
| **Concept Art** |  |

| Player jump | Details |
|---|---|
| **Description** | Sound that plays when the player jumps. |
| **Type** | SFX |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** | N/A |
| **Concept Art** |  |

| Player land | Details |
|---|---|
| **Description** | The sound that plays when the player lands. |
| **Type** | SFX |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** | N/A |
| **Concept Art** |  |

| Lever | Details |
|---|---|
| **Description** |  The sound a lever will make when flipped. |
| **Type** | SFX |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** | N/A |
| **Concept Art** |  |

| Pressure Plate | Details |
|---|---|
| **Description** | The sound a pressure plate will make when pressed |
| **Type** | SFX |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** |  N/A |
| **Concept Art** |  |
