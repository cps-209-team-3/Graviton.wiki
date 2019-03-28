## Introduction
Our proposed project, Graviton, is a real-time action game from top-down perspective.  Your spaceship is caught in a dangerous field of gravity wells, which could destabilize into black holes at any moment!  Thinking quickly, you must collect nearby energy orbs and deposit them to calm the gravity wells before your ship is torn apart by the gravitational distortions.  How long will you survive this race against time, stranded in the depths of space?
## Details
### Player
The player is given a ship with gravity-link propulsion drives, which can amplify the effects of gravity (i.e. gravity wells) to provide movement capabilities. The player will move using the arrow or WASD keys (TBD) and will attempt to gather energy orbs of different frequencies (colors) that spawn randomly across the map. The ship has an energy bank that permits the storage of 3-5 energy orbs (definite number TBD). The player deposits energy orbs in a required frequency order (i.e. red to violet) by flying over a stable gravity well, which earns said player a small number of points. A large number of points are awarded to a player that completely neutralizes a gravity well by completing the frequency chain. The player has the option to use 2-3 energy orbs in storage to activate a boost or instant neutralization. Boosts allow the player to propel himself in any direction he chooses and instant neutralization causes a destabilized gravity well to instantly collapse without destroying any orbs (neutralization has a long cooldown, boosts may or may not have a small cooldown).
### Gravity Wells
Gravity wells are both the central obstacle and goal. They spawn semi-regularly at random positions on the map with position constraints to prevent them from spawning too close together or taking up too much of a given area. They may spawn more frequently or destabilize more quickly as the game progresses to provide more difficulty. They begin with a timer countdown to destabilization, at which point it can suck in players or AI and destroy them (no respawns). The countdown can be reset or set back by depositing an energy orb of the correct frequency in the well. Once the required frequency chain has been completed, the well will neutralize and spawn a powerup energy packet (abilities include but are not limited to wormhole generation, well ghosting, destabilization bomb, and barriers). If a well is destabilized and not forced to collapse by an instant neutralization, it will begin emitting shockwaves in the order of energy frequencies (colors) that destroy energy orbs of that frequency within range until the well collapses.
### AI
Competitive AI will be included to challenge the player for points and impose artificial difficulties on the player. 
### Maps
Maps will also be randomly/procedurally generated at the start of each match.
### Cheat Mode
Cheat mode spawns an optionally invincible airplane piloted by none other than the Red Baron, Dr. Schaub, himself. The controller (can you really call it a player at this point) can create destabilized gravity wells wherever they click on the map and can take control of any other object on the map, allowing them to remotely operate ships, move energy orbs, and more.
### Application Specs
The game will operate on Windows 10 using WPF and possibly Xamarin (if we get to a mobile application). The title screen will allow a player to enter a username and any cheatcodes that he might have access to along with the standard ‘help’, ‘about’, and ‘highscores’ buttons.
## Sketch
![Project Sketch](https://github.com/cps-209-team-3/Graviton/blob/master/proposal.png) 
## Features
### B-Level
* Help Screen
* Title Screen
* About Screen
* Cheat Mode
* Scoring
* Game Logic
* Sound Effects
* Save and Load Game State
* Basic Game Play
* Real-time action
### A-Level
* AI Ships
* Power Ups
* Networked Multiplayer
* Difficulty Levels
* Multiple Levels (procedurally generated)
* Easter Eggs
