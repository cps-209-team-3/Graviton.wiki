
![Class Diagram](https://github.com/cps-209-team-3/Graviton/blob/master/classdiagram4.PNG) 

# Game 
A Game instance holds all the information for the game. It updates when prompted by the View. It also loads and saves the game state.
### Variables
* AIShips: A list of computer ships.
* GameObjects: A list of all the GameObjects on the map.
* IsCheat: A bool whether cheat mode is on.
* IsOver: A bool whether the game is over.
* Player: The Ship that the user controls.
* Points: How many points the user has in the game.
* Random: A reference to a Random object.
* Orbs: A list of Orbs in the game.
* UnstableWells: A list of unstable Wells in the game.
* StableWells: A list of stable Wells in the game.
* Points: The number of points the user has.
* Ticks: The frame that the game is on.
* Timer: A timer to represent the frame rate.
* Username: A string showing the username of the user.
* Viewcamera: A reference to a Camera object.
* VerticalInput: An int representing which vertical keys are depressed. (i.e. 1 for 'w', -1 for 's', 0 for neither)
* HorizontalInput: An int representing which horizontal keys are depressed.
### Methods
* GameOver(): This is fired when the game ends.
* Initialize(): Initializes the game state.
* InitializeWithShipCreated() Initializes the game state with a ship already created.
* KeyPressed(): Contains the logic for a keypress (i.e. update horizontalInput, update verticalInput, or trigger a speed boost).
* KeyReleased(): Contains the logic for a key release (i.e. update horizontalInput or update verticalInput).
* NearOtherObject(): Returns a bool whether the given coordinates are too closeto another game object.
* Load(): Loads a game.
* Save(): Saves a game.
* Timer_Tick(): This is called every frame. It will call UpdateUser() and UpdateWells(). It will (occasionally) call SpawnOrb() or SpawnWell(). Finally, it will raise a GameUpdatedEvent.
* UpdatePlayer(): This will move the player and update the player if he is over a well or an orb.
* UpdateAI(): This will move the AI and update the AI if he is over a well or an orb. 
* UpdateGravity(): This will move the ship according to gravity and the WASD/AI logic input.
* UpdateWells(): Updates the strength/state of all stable wells.
* SpawnOrb(): Spawns an orb.
* SpawnWell(): Spawns a stable well.
* SpawnAI(): Spawns an AI ship.

# GameObject
This is an abstract class that represents an object in the game (i.e. Ship, Orb, or Well).
### Variables
* Type: A string representing which type of GameObject it is.
* Xcoor: The x-coordinate of the GameObject.
* Ycoor: The y-coordinate of the GameObject.
### Methods
* Serialize(): Serializes the object.
* Deserialize(): Deserializes the object.
* FromJsonFactory(): Returns a GameObject according to some json file.

# Well
This represents a stable well in the game.
### Variables
* IsStable: Whether or not the well is stable.
* IsGhost: Whether the well is ghosted or not.
* IsTrap: Whether the well is a trap.
* Owner: Which ship owns the well (for powerups).
* rand: A Random object.
* ShockWave: The shockwave associated with the well.
* Strength: The gravity strength of the well.
* Orbs: How many orbs the well contains.
* TicksLeft: How many ticks remaining until destabilization (or disappearance).

# Orb
This represents an energy orb object in the game.
### Variables
* Color: An int representing which color the orb is.

# Shockwave
This represents a shockwave in the game.
### Variables
* ParentGame: A reference to the parent game.
* ParentWell: A reference to the parent well.
* Radius: The radius of the (circular) shockwave.
* TicksLeft: How many ticks until the wave expires.
### Methods
* Pulse(): Causes the shockwave object to emit a pulse (new wave).

# Ship
This class holds the information for a ship in the game.
### Variables
* rand: A Random object.
* Orbs: A list of orbs that the ship is carrying.
* ParentGame: A reference to the Game object that the ship is in.
* SpeedX: The horizontal speed of the ship.
* SpeedY: The vertical speed of the ship.
* Points: How many points the ship has.
* BoostFactor: How much the user input should be scaled (according to a boost).
* GamePowerup: A reference to a powerup object.
* IsImmune: A bool whether the ship is immune or not.
* ImmuneTicksLeft: How much longer the ship will be immune.

### Methods
* DepositOrbs(): The ship deposits orbs into a well.
* WellOver(): Returns the Well that the Ship is over, or null if it is not over any.
* OrbOver(): Returns the Orb that the Ship is over, or null if it is not over any.
* Move(): Moves the ship according to input and gravity.
* SpeedBoost(): Gives the ship a speed boost.
* IncrementScore(): Increments the score.

# AIShip
This class represents a ship controlled by the computer.
### Variables
* TargetDist: The distance to the target well/orb.
* TargetOrb: The orb being targeted.
* TargetWell: The well being targeted.
* TargetX: The target x coordinate.
* TargetY: The target y coordinate.
* XMove: The horizontal direction the ship should move.
* YMove: The vertical direction the ship should move.

### Methods
* AIMove(): This method moves the AI ship.
* FindTargetDist(): This method sets TargetDist
* IncrementScore(): Increments the score.
* InitializeTargets(): This method initializes which orb/well the AIShip is targeting.
* IsCloser(): This method returns a bool whether the ship is closer to its target.
* SetMoveDir(): This method sets XMove and YMove.
* SetTargetPos(): This method sets TargetX and TargetY.
* TargetNearestOrb(): This method targets the nearest orb.
* TargetNearestWell(): This method targets the nearest well.
* UseDestabilize(): Causes the ship to use the destabilize powerup. 
* UseGhost(): Causes the ship to use the ghost powerup. 
* UseNeutralize(): Causes the ship to use the neutralize powerup. 

# Powerup
This class deals with all the logic to implement a powerup.
### Variables
* CurrentPowerups: A list of all the powerups in the object.
* ParentGame: A reference to the parent game.
* rand: A Random object.
* CarryingDestabilize: A bool representing whether the object has a destabilize powerup.
* CarryingNeutralize: A bool representing whether the object has a neutralize powerup.
* CarryingGhost: A bool representing whether the object has a ghost powerup.

### Methods
* AddNew(): Adds a (semi)random powerup to CurrentPowerups.
* UseDestabilize(): Implements the logic for a destabilize powerup.
* UseNeutralize(): Implements the logic for a neutralize powerup.
* UseGhost(): Implements the logic for a ghost powerup.
