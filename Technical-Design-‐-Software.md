# Game Engine
* **Godot** - We are using Godot because it provides the tools and features we need to develop our game effectively. Its simple interface and powerful game development tools allow our team to work efficiently and bring our project to life.
# Other Software / Tools
* **Git / GitHub** - Host and manage game files and assets to centralize workflow to one unified source
* **FL Studio** - Sound editing software to create music and sound effects
# Executable Platforms
The game will be released as a Windows Executable
# Scenes State Diagram
# Scene List
## Main Menu - Scene 00
| **Main Menu - Scene 00** | **Descriptions** |
|---|---|
| **Objective** | - Provides the **player** a way to start, pause, and exit the game <br>- Allows the player to view settings <br> - Allows the player to select an unlocked Level|
| **Outgoing Transitions** | - TO Level 01 WHEN Player presses "Start" button <br>- TO Settings WHEN Player presses "Settings" button <br>- TO Exit WHEN Player presses "Exit" button|
| **Game Objects** | - Main Menu Manager <br> - Canvas <br> - Camera |
| **Comments** | This is the first scene the player should see when entering the game |

## Level 01 - Scene 01
| **Level 01 - Scene 01** | **Descriptions** |
|---|---|
| **Objective** | - **Player** will need to deliver the various different **packages** without losing/breaking them <br> - **Player** has optional mission objectives Ex. "Deliver packages in under 5 minutes"|
| **Outgoing Transitions** | - TO Level 02 WHEN Player delivers all **packages** |
| **Game Objects** | - Player <br> - Packages <br> - Canvas <br> - Camera <br> - Delivery_Zone <br> - Level Manager <br> - Hazards(TBD)|
| **Comments** | This scene will be similar to a Tutorial Level. It will teach the player the basic kicking mechanics and introduce the first types of packages |

## Level 02 - Scene 02
| **Level 02 - Scene 02** | **Descriptions** |
|---|---|
| **Objective** | - **Player** will need to deliver the various different **packages** without losing/breaking them <br> - **Player** has optional mission objectives Ex. "Deliver packages in under 5 minutes"|
| **Outgoing Transitions** | - TO Level 03 WHEN Player delivers all **packages** |
| **Game Objects** | - Player <br> - Packages <br> - Canvas <br> - Camera <br> - Delivery_Zone <br> - Level Manager <br> - Hazards(TBD)|
| **Comments** | Introduce new "Types" of packages and hazards |

## Level 03 - Scene 03
| **Level 03 - Scene 03** | **Descriptions** |
|---|---|
| **Objective** | - **Player** will need to deliver the various different **packages** without losing/breaking them <br> - **Player** has optional mission objectives Ex. "Deliver packages in under 5 minutes"|
| **Outgoing Transitions** | - TO Level 04 WHEN Player delivers all **packages** | 
| **Game Objects** | - Player <br> - Packages <br> - Canvas <br> - Camera <br> - Delivery_Zone <br> - Level Manager <br> - Hazards(TBD)|
| **Comments** | N/A |

## Lose Menu - Scene (Change Later)
| **Lose Menu - Scene 00** | **Descriptions** |
|---|---|
| **Objective** | - Displays the player with a "Failed Delivery" message and provide the statistics of the players run  |
| **Outgoing Transitions** | - TO Main Menu WHEN Player presses "Back" button <br> - TO Level 01 WHEN Player presses "Restart" button|
| **Game Objects** | - Lose Menu Manager <br> - Canvas <br> - Camera |
| **Comments** | N/A |

## Win Menu - Scene (Change Later)
| **Win Menu - Scene 00** | **Descriptions** |
|---|---|
| **Objective** | - Displays the player with a "Successful Delivery" message and provide the statistics of the players run  |
| **Outgoing Transitions** | - TO Main Menu WHEN Player presses "Back" button <br> - TO Level 01 WHEN Player presses "Restart" button|
| **Game Objects** | - Win Menu Manager <br> - Canvas <br> - Camera |
| **Comments** | N/A |

## Settings - Scene (Change Later)
| **Settings - Scene 00** | **Descriptions** |
|---|---|
| **Objective** | - Allows the Player to change settings like volume  |
| **Outgoing Transitions** | - TO Main Menu WHEN Player presses "Back" button|
| **Game Objects** | - Settings Manager <br> - Canvas <br> - Camera |
| **Comments** | N/A |

# Level Designs
## Level 01
# Game Objects / Component Diagrams
# Game Object List
## Player (Prefab?)
| **Player** | **Game Object** |
|---|---|
| **Tags** | - Player  |
| **Required Components** | - AnimatedSprite2D <br> - CollisionShape2D(To Collide with physics) <br> - Area2D - With CollisionShape2D(To Detect packages)|
| **Associated Game Objects** | - Package <br> - Level Manager <br> - Camera(We should just put the camera in the Level Manager) <br> - Hazard|
| **Comments** | This player will be used in all Level Scenes  |

## Packages (Prefab)
| **Packages** | **Game Object** |
|---|---|
| **Tags** | - packages  |
| **Required Components** | - AnimatedSprite2D <br> - CollisionShape2D(To Collide with physics) |
| **Associated Game Objects** | - Player <br> - Level Manager <br> - Camera(We should just put the camera in the Level Manager) <br> - Hazard|
| **Comments** | There will be many types of packages? |




# Component/Node List

| **AnimatedSprite2D** | **Node** |
|---|---|
| **Description** | - Responsible for handling our animations for Game Objects |
| **Comments** | Provided by Godot |

| **CollisionShape2D** | **Node** |
|---|---|
| **Description** | - Defines the character's collision boundaries and allows it to interact with other objects and the environment. |
| **Comments** | Provided by Godot |

# Art List
# Audio Assets
