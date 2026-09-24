# Game Engine
* **Godot** - We are using Godot because it provides the tools and features we need to develop our game effectively. Its simple interface and powerful game development tools allow our team to work efficiently and bring our project to life.
# Other Software / Tools
* **Git / GitHub** - Host and manage game files and assets to centralize workflow to one unified source
* **FL Studio** - Sound editing software to create music and sound effects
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
## Level 01

# Game Objects / Component Diagrams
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
| **Required Nodes/Components** | "Fill in" |
| **Associated Game Objects** | "Fill in"|
| **Comments** | "Fill in" |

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
| ** Win_Menu** | **Game Object** |
|---|---|
| **Group** | - UI |
| **Required Nodes/Components** | - Control (Root Node) <br> - Button <br> - Label <br> - AudioStreamPlayer|
| **Associated Game Objects** | - Level_Manager |
| **Comments** | - This will be the UI that displays a win screen <br> - Shows the stats of the Player <br> - Has a back button to return to Main_Menu |

## Lose_Menu
| ** Lose_Menu** | **Game Object** |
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
| **Format** | PNG RBGA Sprite Sheet with 256x256 cells |
| **Animated Sequences** | - Jump <br> - Walk <br> - Kick  |
| **Comments** | The player character will have a separate body from their head. This will make it easier for the player to tell where they are aiming. |
| **Concept Art** | |

| Player Sprite Head | Details |
|---|---|
| **Description** | Asset for player head |
| **Format** | PNG RBGA Sprite Sheet with 256x256 cells |
| **Animated Sequences** | Eye brows will furrow when the bar hits the max power and relax when low power  |
| **Comments** | Separate from the player body to follow the direction arrow |
| **Concept Art** | |

| Package - Full health | Details |
|---|---|
| **Description** | Package when it has full health |
| **Format** | PNG RBGA |
| **Comments** | N/A |
| **Concept Art** | |

| Package Medium Health | Details |
|---|---|
| **Description** | Package when it is slightly damaged |
| **Format** | PNG RBGA |
| **Comments** | N/A |
| **Concept Art** | |

| Package - Low Health | Details |
|---|---|
| **Description** | Package when it is nearly destroyed |
| **Format** | PNG RBGA |
| **Comments** | N/A |
| **Concept Art** | |

| Checkmark Sprite | Details |
|---|---|
| **Description** | Check mark to go over delivered packages |
| **Format** | PNG RBGA |
| **Comments** | N/A |
| **Concept Art** | |

| X mark spite | Details |
|---|---|
| **Description** | X mark to go over destroyed packages |
| **Format** | PNG RBGA |
| **Comments** | N/A |
| **Concept Art** | |

| Ground - Grassy | Details |
|---|---|
| **Description** | Sprite for ground consisting of grass and dirt.  |
| **Format** | PNG RBGA |
| **Comments** | N/A |
| **Concept Art** | |

| Ground - Interior flooring | Details |
|---|---|
| **Description** | Sprite for an interior ground. Tile flooring |
| **Format** | PNG RBGA |
| **Comments** | N/A |
| **Concept Art** | |

| Concrete Wall | Details |
|---|---|
| **Description** | Walls for a building made of concrete. |
| **Format** | PNG RBGA |
| **Comments** | N/A |
| **Concept Art** | |

| Roof | Details |
|---|---|
| **Description** | Roof for a building with black tiles. |
| **Format** | PNG RBGA |
| **Comments** | N/A |
| **Concept Art** | |

| Level Main BG | Details |
|---|---|
| **Description** | Background seen behind the player.  |
| **Format** | PNG RBGA |
| **Comments** | The main background for levels. This sprite will at least be 1920x1080 and extended to better fit levels. In the future might be modified to be themed. |
| **Concept Art** | |

| Spikes | Details |
|---|---|
| **Description** | Spikes hazard. |
| **Format** | PNG RBGA |
| **Comments** | The spikes will attach to walls or floors. |
| **Concept Art** | |

| Puddle Sprite | Details |
|---|---|
| **Description** | Puddle Hazard |
| **Format** | PNG RBGA Sprite Sheet with 256x256 cells |
| **Animated Sequences** | Swirling |
| **Comments** | N/A|
| **Concept Art** | |

| Main Menu BG | Details |
|---|---|
| **Description** | Background for main menu |
| **Format** | PNG RBGA |
| **Comments** | Required to be at least 1920x1080. |
| **Concept Art** | |

| Settings Menu BG | Details |
|---|---|
| **Description** | Background for settings menu |
| **Format** | PNG RBGA |
| **Comments** | Required to be at least 1920x1080. |
| **Concept Art** | |

| Win Overlay | Details |
|---|---|
| **Description** | Will appear on the player's screen when they win. |
| **Format** | PNG RBGA Sprite Sheet with 256x256 cells |
| **Animated Sequences** | Confetti |
| **Comments** | Animation not necessary but would be nice. |
| **Concept Art** | |

| Lose Overlay | Details |
|---|---|
| **Description** | Will appear on the player's screen when they lose. |
| **Format** | PNG RBGA |
| **Comments** | N/A |
| **Concept Art** | |

| Provided Font | Details |
|---|---|
| **Description** | Font provided by Godot |
| **Format** | Font |
| **Comments** | N/A |
| **Concept Art** | |

| Template | Details |
|---|---|
| **Description** |  |
| **Format** | PNG RBGA Sprite Sheet with 256x256 cells |
| **Animated Sequences** |  |
| **Comments** | |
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
| **Concept Art** | The rain formally known as purple from Risk of Rain 2 |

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
| **Comments** |  |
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
| **Comments** |  |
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

| Template | Details |
|---|---|
| **Description** |  |
| **Type** | |
| **Format** | MP3, 44.1 kHz, 24-bit, 128kbps |
| **Comments** |  |
| **Concept Art** |  |
