**9/2/15**  
  
Finalized idea:  
* Dungeon crawler  
* Preferably 3D  
* Top-down camera  
  
Implements:  
* Pathfinding  
* Procedural generation of floors/rooms  
* Enemy AI  
  
**16/2/15**  
* Decided on using MonoGame 3.3 for pipeline tool  
* Started MonoGame 3.2 tutorials as there are no 3.3 tutorials  

**23/2/15**  
* Adapted tutorials for MonoGame 3.2 to learn how to use MonoGame 3.3  
* Learned how to use the content pipeline provided with MonoGame 3.3  
* Got fonts working within my test project, but unable to change font or font size  
![Proof of MonoGame practice](http://i.imgur.com/mKzjp8d.png)  
  
**2/3/15**  
* Used texture atlases to input an animated sprite  
* Finished learning the basics for making 2D games  
  
**16/3/15**  
* Created basic assets and started creation of game
* Decided on a 2D game instead to save time
* Implemented a basic algorithm to draw a room (can be used for procedural generation)
![First room generated](http://i.imgur.com/5MOJ6xX.png)
  
**23/3/15**
* Implemented basic player and movement
* Movement speed is currently based on update speed
* Interaction with walls needs work  
  
**13/04/15**  
* Fixed interaction with walls  
* Next level now occurs when player walks over stairs  
* Basic procedural generation implemented  
* GitHub repository started  
  
**14/04/15**  
* Game size increased  
* Procedural generation improved  
* Path from player to stairs always available  
![Randomly generated level](http://i.imgur.com/MZ1sszV.png)  
  
**17/04/15**  
* Changed the player to move in real time as opposed to update time  
* Fixed interactions with walls occasionally allowing the player to walk through them  
* Converted all player related variable into a single player class  
  
**18/04/15**  
* Enemy class created  
* Basic pathfinding for enemies implemented  
* Added a timer that activates every time an enemy damages the player which stops that enemy from acting for 1 second  
  
**19/04/15**  
* Added chests to each floor (occasionally not appearing)  
* Added equipment that can be gathered from the chests  
* Added charges to the equipment that are reduced by using them  
  
**20/04/15**  
* Added a camera class that follows the player  
* Added a HUD that displays important information  
* Added a death screen with the option to restart the game when dead  
![Finished camera and HUD](http://i.imgur.com/k40S78L.png)