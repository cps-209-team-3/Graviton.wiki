# Graviton Game Specification
Specifications for Graviton game
## Characters and Objects
* The player - the player pilots a spaceship equipped with gravity-link propulsion drives. It can carry up to 5 energy orbs and one of each powerup.            
![ship](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/Ship1.png)
* AI ships - the AI ships are visually distinct from the player's ship. There will be 10 present in each game. Like the player, they can carry 5 energy orbs and can use powerups. More details below.          
![ai ship](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/AI.png)
* Gravity wells - spawn randomly at intervals and have a timer that counts down to destabilization. Timer resets when an orb is deposited. Have gravitational attraction that will affect player and AI ships.           
![gravity well](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/WellRed1.png)
![well orange](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/WellOrange1.png)
![well yellow](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/WellYellow1.png)
![well green](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/WellGreen1.png)
![well blue](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/WellBlue1.png)
![well purple](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/WellPurple1.png)
* Black Holes - occur when a gravity well destabilizes. Deadly to the player and AI; destroy nearby energy orbs with periodical shockwaves and disappear after a while. Have stronger gravitational attraction than wells.           
![black hole](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/destabilized1.png)
* Energy Orbs - six colors (red, orange, yellow, green, blue, purple). spawn randomly at more frequent intervals than gravity wells          
![orb red](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/OrbRed.png)
![orb orange](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/OrbOrange.png)
![orb yellow](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/OrbYellow.png)
![orb green](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/OrbGreen.png)
![orb blue](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/OrbBlue.png)
![orb purple](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/OrbPurple.png)
* Powerups - 3 varieties (neutralize, destabilize, ghost). Mechanics explained in Powerup Effects section.          
![neutralize](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/Neutralize.png)
![Destabilize](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/powerup.png)
![ghost](https://github.com/cps-209-team-3/Graviton/blob/master/GravitonClient/Assets/Images/Ghosting.png)

## Sound and Music
* [Sound Effects](https://github.com/cps-209-team-3/Graviton/tree/master/GravitonClient/Assets/Sound/SFX)
* [Music](https://github.com/cps-209-team-3/Graviton/tree/master/GravitonClient/Assets/Sound/Music)
## Story
It is the year 2739. You are a spaceship pilot for remote research station Z-23 in the gravity fields beyond the solar system. You are enjoying a quiet, uneventful ride on routine inspection until a warning light flashes. A dangerous gravity storm has been detected, and it is moving closer to the station! All available ships are to head into the tempest and attempt to stop the distortions before they grow too big! The station is a bit low on personnel at the moment, and you are the only pilot in the immediate area. You pull your ship around and head to confront the storm!
## Gameplay
In Graviton, you pilot a spaceship in a field of gravity wells. The objective is to prevent gravity wells from destabilizing into dangerous black holes. In order to calm the gravity wells, you must pick up energy orbs by flying over them and place them into the wells. Depositing enough orbs into a gravity well will neutralize it.  Wells destabilize into black holes after a certain amount of time; the time can be reset by depositing an energy orb.  Getting too close to a black hole will result in player death, ending the game. Black holes disappear after a while and periodically send out shockwaves that destroy nearby energy orbs. The goal is to survive until time runs out and to accumulate the highest score possible by neutralizing gravity wells.
## Energy Orbs and Gravity Well Neutralization
Energy orbs will spawn in six colors (red, orange, yellow, green, blue, and purple). Moving your ship over one will pick it up; currently carried orbs and their colors are displayed at the top of the screen. Moving over a gravity well will attempt to deposit your orbs. Gravity wells will request orbs in a specific order of color (same as listed above); the well will be the same color as its requested orb. Moving over a well will deposit orbs until the well requests a color you are not currently carrying.  For instance, if your ship is carrying a red, an orange, and a yellow orb, and you run over a well currently requesting red, all 3 orbs will be deposited and the well will change to green.  If you are carrying a red, orange, and green, only the red and the orange will be deposited, and the well will become yellow. After depositing one orb of each color, the well will be neutralized and will disappear.
## Powerup Effects
Powerups will spawn randomly from neutralized gravity wells.
* Neutralize - instantly destroys a nearby black hole.
* Destabilize - instantly destabilizes a well, causing the player to become invincible for a few seconds. AI ships caught in the resulting black hole will reward points.
* Ghost - Locks AI ships from depositing orbs in a particular gravity well. User gains brief invulnerability.
## Heads Up Display
The HUD will be at the top and right side of the screen. It will display the colors of currently carried orbs at the top left and any powerups the player is currently carrying at the right side; the game timer and current score will be displayed at the top right.
## Game Controls
The player can move up, down, left, or right.  Gravity wells will have a certain amount of pull that increases player velocity when moving toward them and decreases velocity when moving away. The player can also consume 3 energy orbs (chosen randomly) for a short boost in speed, and a few powerups will be available, each with its own keypress.
* Up - pressing W key
* Down - pressing S key
* Left - pressing A key
* Right - pressing D key
* Boost - pressing Space key
* Neutralize powerup - pressing Q key
* Destabilize powerup - pressing F key
* Ghost powerup - pressing E key
## AI Behavior
AI ships will seek the nearest energy orbs until they have collected 3, at which point they will attempt to deposit them at the nearest gravity well.  If their inventory falls below 3 orbs, they will pick up more.  AI will automatically target the nearest well that is requesting a color they are carrying; if no wells are available, the AI will clear its inventory and pick up more orbs.  AI automatically use any powerups they have when the conditions for activating the powerup are met, and they use speed boost if their orb inventory becomes full.
## Scoring
Points are obtained by depositing orbs, neutralizing wells, and destroying AI ships by using the Destabilize powerup on a well.
* 10 points - depositing an orb
* 100 points - neutralizing a gravity well
* 200 points - destroying an enemy ship
## Home Screen
Options for single player, multiplayer, high scores, help, about, and exit.
## Play Screen
Player will enter a username; contains start game and load game buttons, difficulty selection, cheat toggle, and back options.
## Network Play Screen
Contains username prompt, join game, and back options.
## Game Screen
Where the gameplay happens. Screen goes black and resume, load, help, and exit buttons are displayed when paused.  Next round and exit buttons appear when time is up, and exit button appears when player is killed.
## About Screen
Contains information on the programming team. Will also show the story. Includes a return to menu button.
## Help Screen
Contains details on game mechanics and controls. Includes a return to menu button.
## High Scores Screen
Displays high scores in order. Includes a return to menu button.
## Cheat Mode
When in cheat mode, the player will be unaffected by the gravitational pull of wells and black holes and black holes will not be able to kill the player.
## Technical Description
Graviton will be available for Windows machines.