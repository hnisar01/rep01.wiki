# App06: Zuul Game Console Application
*[Start by creating a GitHub repository by Using This BlueJ Template](https://github.com/BNU-CO452/App06-Zuul)*    
*[Start by creating a GitHub repository by Using This IntelliJ IDEA Template](https://github.com/BNU-CO452/IJ-App06-Zuul2)*
## Description (10 Marks)
*GAME allows individuals to indulge in the crazy world of monsters, where one needs to either kill or be killed to survive.
The player must travel through different areas of the game battling through foes and enemies to reach the end, while scavenging for hidden treasures
spread amongst the grounds of the game. Beware once in the land of GAME the only way out is to win.
   
This game is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)   
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)   
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://www.amc.com/shows/halt-and-catch-fire/exclusives/colossal-cave-adventure)
## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 rooms for individual programmers,  12 rooms for a team of two and 16 rooms for a team of 3.  
The game prototype must include the following new features:-
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 3 individually, 5 teams of 2, 7 teams of 3)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
5. A clear single objective.
## Example Zuul Rooms
![Zuul Starting Rooms](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-00.jpg)
## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 
![Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App06%20Use%20Cases.jpg)  
### UML Class Diagram (20 marks for 10 classes)
 

IF CLASS DIAGRAM IS NOT CLEAR ENOUGH PLEASE OPEN IMAGE IN NEW TAB AND ZOOM TO SEE CLEARLY
![Basic Design](https://github.com/BNU-Comp-Mauro/App-06-Zuul-Game-BlueJ/blob/main/BlueJ-App06/App06%20class.jpg)
*The student should include a more detailed Class Diagram *
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | North from Origin  | "Go North" from origin | The player will go North to another room. |  | |
| 02 | East from Origin  | "Go East" from origin | The player will go East to another room. |  | |    
| 03 | South from Origin  | "Go South" from origin | The player will go South to another room. |  | |    
| 04 | West from Origin  | "Go West" from origin | The player will go West to another room. |  | |    
| 05 | Pickup Stick  | "Grab Stick" | The Stick will be in the players inventory |  | |    
| 06 | Pickup Stone  | "Grab Stone" | The Stone will be in the players inventory |  | |    
| 07 | Pickup Brick | "Grab Brick" | The Brick will be in the players inventory |  | |    
| 08 | Pickup Spatula  | "Grab Spatula" | The Spatula will be in the players inventory |  | |    
| 09 | Pickup Health | "Grab Health" | Health will be updated |  | |    
| 10 | Pickup Energy | "Grab Energy" | Energy will be updated |  | |    
| 11 | Pickup Bat | "Grab Bat" | The Bat will be in the players inventory |  | |    
| 12 | Pickup Spear  | "Grab Spear" | The Spear will be in the players inventory |  | |    
| 13 | Pickup Shield  | "Grab Shield" | The Shield will be in the players inventory |  | |    
| 14 | Pickup Sword  | "Grab Sword" | The Sword will be in the players inventory |  | |    
| 15 | Pickup Armor  | "Grab Armor | Armor will be updated |  | |    
| 16 | Pickup Trident  | "Grab Trident" from valley | The Trident will be in the players inventory |  | |    
| 17 |   | "Go South" from valley | Enter Slit |  | |    
| 18 | South from Valley  | "Go South" from valley | Enter Slit |  | |    
| 19 | Losing the game  | "Go South" from valley | Enter Slit |  | |    
| 20 | Winning the game  | "Go South" from valley | Enter Slit |  | |        

## Game Walkthroughs (Testing 40% of total)
*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
These walkthroughs should include*
1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Example Game](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-01.jpg)
## Programming Issues (20 marks for 10 issues)
*Issue with the tunnels when creating, a tunnel was made so the user could go to another room but was not allowed back in that room.

*SQL lite will not engage because too much input and output requests

*Duplicate values (variables) across the table of the database

*Data/code to move data was missing when trying to move a player so had to re-do the code 

*Method for picking up items was not working so we added grab item method in the player class

*When we needed the player to go north as we typed "Go North", the player went south so we had to make sure the tunnels were connected to the right direction

*The difficulty options we had added were not functioning for different types of ranked weapons so we had to implement another type of difficulty so we added harder the game, the more rooms are implemented into the game.


*Item generator generated items out of index so as the ID did not work it outputted errors

*Starting room for the game did not load, because it was looking for a variable but gave a string

*The back tracking algorithm for the maze generator did not work because it back tracked double the amount it was meant so a incomplete maze was generated 

*ALL THESE ISSUES HAVE BEEN RESOLVED
## Application Evaluation (10 Marks for 5 improvements)
*A Multi-Player option could be added, so that individuals could enjoy and complete the games with friends.

*A neural network that learns of the user

*A 3D version of the game 

*GUI - maybe instead of having text when defeating an enemy have an image or a symbol to show what you have done.

*Have an option for different language.

*Use Game renderer with native libraries such as DirectX or OpenGL to stitch the GUI with the game backend code producing a game usable over all platforms.