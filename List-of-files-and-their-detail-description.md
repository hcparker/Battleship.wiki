# Name of files with their description
## Files inside SRS folder
### Menu controller
It handles drawing and user interactions from the menus in the game, it includes main, settings 
### Highscore controler
It display and collecting high score data which is saved on external text file
### Gamestate
It represent state of the game play, which is used to control action and display view to the 
### GameResource
It has all the game resource in this file, like images, sounds, spash screen, message strings, fonts etc
### Utility function
All the utility function for darwing and interacting with file
### Gamelogic
It just start the game and load all the resources
### Game controller
Responsible for controlling the game and managing user input and displays current state of the game 
### Discovery controller
It handles battle phase , it also handles inout during the discovery phase of the game
Handles attacking the location
### Deployment controller
It controls player action during the deployment phase
## File inside Model Folder
### AlHard player
It has an algoritham for hard mode for the game player, it basically knows all the dirction of the ships,  and just destroys ships when there are more than 1, 
### Almedium player
It has an algoritham for medium mode, basically destroys ships, when ever it locates one
### AI options 
It just had different mode levels of game for player like easy, medium, hard
### Aiplayer
It just a type of player, which randomly deploy ships, also generate coordinate and shots at tiles
### AttackResult 
It gives a result, after shot has been made,
### Battleship game 
It controls the big part of the game, adds two players to the game and make sure ships are deployed before starting the game, it alow player swap turns and shot, it also checks players health
### Direction
It has all the direction where ship can be oriented 
### I sea grid
It defines and read only interface for the grid
### Player
It has its own grid, it can also see enmy grid, it can check all the ships if they have deployed or destroyed 
### Result of Attack
It just gets the result of the attack , weather it hit the enemy or not
### SeaGrid
It is grip upon which ships are deployed 
### Sea grid adapter
The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is
presented it changes the view into a sea tile instead of a ship tile.
### Ship
A Ship has all the details about itself. For example the ship name,
size, number of hits taken and the location. Its able to add tiles,
remove, hits taken and if its deployed and destroyed.
### ShipName
This file contains names of all the ships in the game
### Tile
Tile knows its location on the grid, if it is a ship and if it has been shot before
### TileView
The values that are visible for a given tile
## files in Resource folder
### images 
images folder has all the images related to battleship game
### Sound
this folder has sound files of related to Battleship game
### Animation
this folder had script written, which runs when swingame first loaded.