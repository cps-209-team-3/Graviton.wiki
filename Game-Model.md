TODO
![Class Diagram](https://github.com/cps-209-team-3/Graviton/blob/master/classdiagram.PNG) 

## Game 
A Game instance holds all the information for the game. It updates when prompted by the View. It also loads and saves the game state.
### Variables
* isCheat: A bool whether cheat mode is on.
* user: The Ship that the user controls.
* aiShips: A list of the computer's ships.
* orbs: A list of Orbs in the game.
* wells: A list of Wells in the game.
* points: The number of points the user has.
* powerups: The number of powerups the user has.
* ticks: The frame that the game is on.
* timer: A timer to represent the frame rate.
* verticalInput: An int representing which vertical keys are depressed. (i.e. 1 for 'w', -1 for 's', 0 for neither or both)
* horizontalInput: An int representing which horizontal keys are depressed.
### Methods
* KeyPressed(): Contains the logic for a keypress (i.e. update horizontalInput, update verticalInput, trigger a speed boost, or use a powerup).
* KeyReleased(): Contains the logic for a key release (i.e. update horizontalInput or update verticalInput).
* Load(): Loads a game.
* Save(): Saves a game.
* Timer_Tick(): This is called every frame. It will call UpdateUser() and UpdateWells(). It will (occasionally) call SpawnOrb() or SpawnWell(). Finally, it will raise a BoardUpdatedEvent.
* UpdateUser(): This will move the user through gravity and the WASD input. It will also update the user if he is over a well or an orb.

 