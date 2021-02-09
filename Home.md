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
Our game will consist of 12 rooms based on the classic Calossal Cave Adventure and the objective is to find your way through the game to the Cerebellum and the Trophy hidden within.  Some of the rooms have items that must be used to progress.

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
*Each member of the team must produce at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | Initial Run Test | Run | Game opens and runs | Game opens and runs |  |    
| 02a | Initial Exits Test | "go forward" | move into frontal lobe | move into frontal lobe | description needs adjusting to be more user friendly|
| 02b | Initial Exits Test | "go left" | move into writing centre | move into writing centre | description needs adjusting to be more user friendly|
| 02c | Initial Exits Test | "go forward" | "There is no door!" message | "There is no door!" message  | | 
| 02d | Initial Exits Test | enter nothing | "I don't know what you mean..." UNKNOWN command print | "I don't know what you mean..." UNKNOWN command print  | | 
| 02e | Initial Exits Test | "go backwards" | move back into frontal lobe | "There is no door!" message  | initialise exits from rooms backwards | 
| 03a | Test entry to Parietal Lobe | "go left" | Parietal lobe description | Parietal lobe description  | description needs to be more user friendly|
| 03b | Test entry to Taste Centre | "go left" | Parietal lobe description | Parietal lobe description |  |
| 03c | Test entry to Touch Centre | "go forward" | Touch Centre description | Touch Centre description |  |
| 03d | Test entry to Puzzle Centre | "go right" | Puzzle Centre description | Puzzle Centre description |  |
| 03e | Test exit to Intracranial Space | "go back" | Intracranial Space description | Intracranial Space description |  |
| 03f | Test entry to Concentration Centre | "go forward" | Concentration Centre description | Concentration Centre description |  |
| 03g | Test entry to Olfactory Centre | "go right" | Olfactory Centre description | Olfactory Centre description |  |
| 03h | Test entry to Temporal Lobe | "go right" | Temporal Lobe description | Temporal Lobe description |  |
| 03i | Test entry to Memory Centre | "go left" | Memory Centre description | Memory Centre description |  |
| 03j | Test entry to Music Centre | "go right" | Music Centre description | Music Centre description |  |
| 03k | Test entry to Hearing Centre | "go forward" | Hearing Centre description | Hearing Centre description |  |
| 03l | Test entry to Occipital Lobe | "go up" | Occipital Lobe description | Occipital Lobe description |  |
| 03m | Test entry to Reading Centre | "go right" | Reading Centre description | Reading Centre description |  |
| 03n | Test entry to Vision Centre | "go left" | Vision Centre description | Vision Centre description |  |
| 03o | Test entry to Cerebellum | "go down" | Cerebellum description | Cerebellum description | message needed to tell user won game |
| 04 |  | 
| 05 |
| 06 |
| 07 |
| 08 |
| 09 |
| 10 | Collect command Testing | "collect 'item'"| Item added to inventory, message to confirm | Exception in thread...| fix rucksack|
| 11 | Remove Item method and Collect Command work together | "collect 'item'" / "look" | nothing found on second look after item collected | nothing found on second look after item collected | |
| 12 | Test Inventory command | "inventory" | message "Your rucksack contains: 'items'" | "Your rucksack contains[] "| fix coding issues |
| 13 |
| 14 |
| 15 |
| 16 |
| 17 |
| 18 |
| 19 |
| 20 | 

## Game Walkthroughs (Testing 40% of total)
*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
These walkthroughs should include*
1. Going into each of the rooms
2. Winning the game
3. Losing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Test Evidence]
[Test 1.] (https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%201.pdf)
[Test 2.] (https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%202.pdf)
[Test 3.] (https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%203%20-%20Room%20exsistence%20and%20Exit%20functionality.pdf)
[Test 4.]
[Test 5.]
[Test 6.]
[Test 7.]
[Test 8.]
[Test 9.]
[Test 10.] (https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%2010%20-%3D%20new%20errors%20on%20collect%20item.pdf)
[Test 11.] (https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%2011%20-%20collect%20item%20working.pdf)
[Test 12.]
[Test 13.]
[Test 14.]
[Test 15.]
[Test 16.]
[Test 17.]
[Test 18.]
[Test 19.]
[Test 20.]


## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 3 issues and a total of 10 issues*

## Application Evaluation (10 Marks for 5 improvements)
1. Simplify the items
2. Adding clues to gain items
3. The game requirements to complex for the available time
4. 
