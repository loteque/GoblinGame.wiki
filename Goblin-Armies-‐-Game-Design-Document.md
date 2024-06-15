# Goblin Armies


### pxlpush

Revision: 0.0.1

License 

Copyright © Loteque, maeve 2024 - Present


## Overview
### Theme / Setting / Genre
- Themes: Environmental conservation
- Goblin army in a Fantasy Mad Max style wasteland.
- Genre: Console Real Time Strategy

### Targeted platforms
- Web
- Windows
- Linux


### Project _**scope**_ 
- **Game Time Scale**
  - Time Scale 2 weeks total

- **2 Core team members**
  - Maeve - Art
  - Loteque - Programming, Else

- **Aditional team members**
  - Jonah Bloom - Composer/Recording


### Influences
- Disgaea
  - Video Game
  - Noted for its turn-based strategy and character-throwing mechanics.
- Pikmin
  - Video game
  - Mentioned in the context of RTS but clarified that it is an RTS, not TBS.
- Mad Max Furiosa
  - Movie
  - Visual style, feel.
- Pizza Tower
  - Video Game
  - Visual Style

### The Elevator Pitch
Pikmin, but goblins with more war

### What sets this project apart?
- It is an RTS, fully playable on console. These are rare
- It has Thematic elements of Environmental Conservation through teamwork
- If give a unique perspective of goblins as protectors of the land


## Story and Gameplay
### Story Brief
- Corrupted goblins have taken over the lands and are taking all they can!
- Player’s goblin group are among the last uncorrupted and must save the land by defeating the corrupted goblins

### Core Gameplay Mechanics Brief
- Goblins are a primary resource.
- Player must build goblin army up to defeat the coruption

### Core Gameplay Mechanics
- Goblins are a primary resource.
- Special goblins (e.g., big goblins who throw smaller goblins).
- Character movement
  - Movement with keyboard / gamepad
- Player collects goblins
- Attackables:
  - Enemy Goblins
- Breakables:
  - Enemy Goblin Camps
  - ~~Crate~~ :_**scope**_
- Collectables:
  - Scrap
- Player has health
- NPC goblins can attack
- Autoattack based on range.
  - Can target:
    - Attackables
    - Breakables
  - Can collect Collectables
    - Auto-collect when near
- (stretch) Basic goblins can specialize into advanced classes like:
    - tough goblins
   - wizards
- Map:
  - Mostly Open
  - Minimal obstacles
- Player has a base, A single (Command center)
- Player can upgrade the command center.
  - Upgrades cost scrap
  - When they upgrade the base:
    - Increases Goblin production rate.
    - increases 'green' on the map

### Gameplay Brief
- The player starts with a player goblin. 
- They must wander the land, collecting npc goblins, build an army and build up their base in order to destroy the corrupted goblin army and restore the land.

### Gameplay
- [x] #30
- [x] #31
- [x] #32
- [x] ~~Player locates breakables.~~ :_**scope**_
- [x] #33
- [x] ~~NPC Goblins break breakables and collect scrap~~ :_**scope**_
- [ ] #35
- [ ] #34
- [ ] #36
- [x] #37
- [ ] #38
- [ ] #39
- [ ] #40
- [ ] #41
- [ ] #42
- [ ] #43
- [ ] #44
- [ ] #45
- [ ] #46


## Assets
### 2D
### Textures
- [ ] #48
  - [ ] green ground
  - [ ] grey ground
  - [ ] corrupted ground
- [x] ~~Tiling lava rivers~~ :_**scope**_
- [ ] #47

### Sprites
- [ ] NPC Goblins
  - [ ] #49
  - [ ] #50
  - [ ] #51
  - [ ] #52
  - [ ] #53
  - [ ] #54
  - [ ] #55

- [ ] Player Goblin
  - [ ] #56
  - [ ] #57
  - [ ] #58
  - [ ] #59
  - [ ] #60

- [ ] Corrupted Goblin (medium size)
  - [x] #61
  - [x] #62
  - [x] #63
  - [x] #64
  - [x] #65
  - [x] #66
  - [x] #67

- [x] Environment
  - [x] ~~Dead trees~~ :_**scope**_
  - [x] ~~Cliff faces~~ :_**scope**_
    - [x] ~~West and South are the faces~~ :_**scope**_
  - [x] ~~Cliff edges~~ :_**scope**_
    - [x] ~~East and north are the edges~~ :_**scope**_
  - [x] ~~Lava Plumes~~
  - [ ] #68
  - [x] ~~Healing pool~~ :_**scope**_

- [ ] Player Goblin Base
  - [ ] #69
    - [ ] #70
  - [ ] #71
    - [ ] #72
  - [ ] #73
    - [ ] #74
  - ~~Upgraded state 3~~ :_**scope**_
    - ~~Damaged~~ :_**scope**_
  - ~~Destroyed~~ :_**scope**_

- [ ] Enemy Goblin Base
  - [x] #75
    - [x] #76
  - [x] #77
    - [x] #78
  - [x] #79
    - [x] #80
  - [x] ~~Upgraded state 3~~ :_**scope**_
    - [x] ~~Damaged~~ :_**scope**_
  - [x] ~~Destroyed~~ :_**scope**_

- [ ] HUD Elements
  - [ ] #81
  - [ ] #82
  - [ ] #83
  - [ ] #84
  - [ ] #85
  - [ ] #86
  - [x] ~~Destructibles health bar~~ :_**scope**_

### Code
- [ ] Character Scripts (Player Pawn/Player Controller)
  - [ ] Controller
  - [ ] Stats
  - [ ] State
  - [ ] animation

- [ ] NPC Scripts
  - [ ] controller
  - [ ] Stats
  - [ ] State
  - [ ] animation

- [ ] Base Scripts
  - [ ] Base State
  - [ ] Army Manager

- [ ] Collectables Scripts
  - [ ] Scrap

- [ ] Breakables Script
  - [ ] Bases

- [ ] Ambient Scripts (Runs in the background)
  - [ ] Game state Manager
  - [ ] Level Manager
  - [ ] HID Manager
  - [ ] Audio Manager
  - [ ] Environemnt Manager (ground tiles)