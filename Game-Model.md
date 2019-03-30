TODO
![Class Diagram](https://github.com/cps-209-team-3/Graviton/blob/master/classdiagram.PNG) 

# Game 
A Game instance holds all the information for the game. It updates when prompted by the View. It also loads and saves the game state.
### Variables
* ViewCamera: A Camera object that holds the information how the GameObjects should be rendered.
* IsCheat: A bool whether cheat mode is on.
* User: The Ship that the user controls.
* Orbs: A list of Orbs in the game.
* Wells: A list of Wells in the game.
* Points: The number of points the user has.
* Ticks: The frame that the game is on.
* Timer: A timer to represent the frame rate.
* VerticalInput: An int representing which vertical keys are depressed. (i.e. 1 for 'w', -1 for 's', 0 for neither or both)
* HorizontalInput: An int representing which horizontal keys are depressed.
### Methods
* KeyPressed(): Contains the logic for a keypress (i.e. update horizontalInput, update verticalInput, or trigger a speed boost).
* KeyReleased(): Contains the logic for a key release (i.e. update horizontalInput or update verticalInput).
* Load(): Loads a game.
* Save(): Saves a game.
* Timer_Tick(): This is called every frame. It will call UpdateUser() and UpdateWells(). It will (occasionally) call SpawnOrb() or SpawnWell(). Finally, it will update the ViewCamera and will raise a GameUpdatedEvent.
* UpdateUser(): This will move the user according to gravity and the WASD input. It will also update the user if he is over a well or an orb.
* UpdateWells(): Updates the strength/state of all wells.
* SpawnOrb(): Spawns an orb.
* SpawnWell(): Spawns a well.

# GameObject
Represents an object in the game (i.e. Ship, Orb, or Well).
### Variables
* Type: A string representing which type of GameObject it is.
* Xcoor: The x-coordinate of the GameObject.
* Ycoor: The y-coordinate of the GameObject.
### Methods
* Serialize(): Serializes the object.
* Deserialize(): Deserializes the object.

# Ship
This class holds the information for the ship that the user manipulates.
### Variables
* Orbs: A list of orbs that the ship is carrying.
* ParentGame: A reference to the Game object that the ship is in.
* Speed: The speed of the ship.
### Methods
* DepositOrbs(): The ship deposits orbs into a well.
* WellOver(): Returns the Well that the Ship is over, or null if it is not over any.
* OrbOver(): Returns the Orb that the Ship is over, or null if it is not over any.

# Orb
This represents an energy orb object in the game.
### Variables
* Color: An int representing which color the orb is.

# Well
This represents a gravity well in the game.
### Variables
* Strength: How strong the gravity is from the well.
# StableWell
This represents a stable well in the game.
### Variables
* Orbs: How many orbs the well contains.
* TicksLeft: How many ticks remaining until destabilization.
# UnstableWell
This represents a well that has destabilized. 



 