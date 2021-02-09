# App06: Zuul Game Console Application
*[Started by creating a GitHub repository by Using This IntelliJ Ultimate IDEA Template](https://github.com/BNU-CO452/IJ-App06-Zuul2)*

## Description (10 Marks)
### Brain Fog 
Brain Fog is a text-based adventure game which starts in the intracranial space of the brain and requires the player to move through the different areas of the brain to collect items working their way through to the Cerebellum where they can collect a Trophy to win the game.
  
Brain Fog is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)   
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)   
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://www.amc.com/shows/halt-and-catch-fire/exclusives/colossal-cave-adventure)

## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose, your game should contain a minimum of 12 rooms.  
The game prototype must include the following new features:-
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 5)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 6)
5. A clear single objective.

## Example Zuul Rooms
![Zuul Starting Rooms](https://github.com/Tomkat3370/App06-Zuul/blob/main/Images/App06-Zuul%20Game%20Map%20UML%20Diagram.jpg)

## Example of Game Requirements
Our game will consist of 12 rooms based on the classic Calossal Cave Adventure and the objective is to find your way through the game to the Cerebellum and the Trophy hidden within.  Some of the rooms have items that must be used in order to progress.

### Item List
1. Key
2. Food
3. Vodka
4. Booby-Trap
5. Trophy

## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
![Use Case Diagram](https://github.com/Tomkat3370/App06-Zuul/blob/main/Images/App06-Zuul%20Case%20Diagram.jpg)  

### UML Class Diagram (20 marks for 10 classes)
![Class Diagram](https://github.com/Tomkat3370/App06-Zuul/blob/main/Images/App06%20-%20Class%20Diagram.jpg)


## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | South from Valley  | "Go South" from valley | Enter Slit |  | |    
| 02 | West from Valley | "Go West" from valley | No exit message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    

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
*Each member of the team must have posted at least 3 issues and a total of 10 issues*

## Application Evaluation (10 Marks for 5 improvements)
1. Simplify the items
2. Adding clues to gain items
3. The game requirements to complex for the available time
4. 
