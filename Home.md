[Kate Gordon Dyslexia Sticker](https://github.com/Tomkat3370/App06-Zuul/blob/main/estickers%20Dyslexia.dyspraxia.docx)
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
| 04 | Items set in rooms | enter any room and "look" | Item is found | Item is found | multiple items cannot be found in one room |
| 04a | Items set in rooms | enter any room and "look" | Item is found | Item is found | collect method not working |
| 05a | Collect command | "collect" | message confirming collection of 'item' | message confirming collect command executed missing item | fix collect method |
| 05b | Exchange command | "exchange" | remove tokens from inventory and replace with key | game does not recognise command | simplify game, not enough time |
| 06 | Item removed from room after collected | "collect" | add item to inventory and remove from room | StackOverflowError | fix remove item coding |
| 07 | StackOverflowError fixed | "collect" | 'item' added to inventory and removed from room | item collected all messages none existent | solve missing messages and add player statistics |
| 08 | Collect command issues | "collect" | 'item' added to inventory and removed from room | "no Item available to collect" message regardless of item availability | fix collect method!!!! |
| 09a | Collect command adjusted | "collect" | 'item' added to inventory and removed from room | "There is nothing here!" message | moving on, or laptop goes out the window |
|09b | Quit command | "quit" | finish the game | game finished | faaabulous darling!!!!! something works!!! |
| 10 | Collect command Testing | "collect 'item'"| Item added to inventory, message to confirm | Exception in thread...| fix rucksack|
| 11 | Remove Item method and Collect Command work together | "collect 'item'" / "look" | nothing found on second look after item collected | nothing found on second look after item collected | |
| 12a | Test Inventory command | "inventory" | message "Your rucksack contains: 'items'" | "Your rucksack contains[] "| fix coding issues |
| 12b | Test Player Statistics updating | any command | players energy to decrease and score to increase | players energy to decrease and score to increase |  |
| 13 | Test drop item and inventory | | evidence of drop item and inventory functioning | testing failed to print | will double-check files are valid in the future |
| 14a | Player statistics appear upon Run | Run | Player Statistics appear after welcome message | Player Statistics appear after welcome message | |
| 14b | Inventory prints | "inventory" | message "You are carrying: 'item'" | message "You are carrying: 'item'" | coding moved from rucksack to player, rucksack class deleted |
| 15a | Items affect players statistics | "collect 'item'" | player statics change dependent on the item | player statics change dependent on the item | need a separate method to make this clear to users |
| 15b | Game Over due to lack of energy |  | game ends when player runs out of energy | "Game Over!!" message appears, can continue playing despite negative energy | need to alter game, play method |
| 16 | evidence of inventory printing | "inventory" | You are carrying: 'items' |  You are carrying: 'items' | doesn't remove item after "use" command |
| 17 | Use command | "use" | player statistics change accordingly and item removed from inventory | player statistics change accordingly and item removed from inventory | |
| 18a | can lose game | play the game | game ends when player runs out of energy | game ends when player runs out of energy | final score also printed |
| 18b | Help command | "help" | print current position, goal, exits and player statistics | print current position, goal, exits and player statistics  | errors and repetition in print need to be altered/fixed |
| 19 | help print errors | "help" | print current position, goal, exits and player statistics | jargon printed alongside exits | remove second print of available exits |
| 20 | Help problems resolved | "help" | print current position, goal, exits and player statistics |print current position, goal, exits and player statistics |  |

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
[Test 1.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%201.pdf)
[Test 2.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%202.pdf)
[Test 3.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%203%20-%20Room%20exsistence%20and%20Exit%20functionality.pdf)
[Test 4.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%204%20-%20Items%20in%20rooms.pdf)
[Test 4a.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%204a%20-%20Items%20in%20rooms.pdf)
[Test 5.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%205.pdf)
[Test 6.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%206%20-%20Major%20Error%20Occured.pdf)
[Test 7.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%207%20-%20collect%20item%20not%20functioning.pdf)
[Test 8.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%208%20-%20collect%20item%20still%20not%20working.pdf)
[Test 9.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%209%20-%20collect%20items%20better%20but%20not%20collecting.pdf)
[Test 10.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%2010%20-%3D%20new%20errors%20on%20collect%20item.pdf)
[Test 11.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%2011%20-%20collect%20item%20working.pdf)
[Test 12.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%2012%20-%20collect%20fully%20functional.pdf)
[Test 13.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%2013%20-%20drop%20and%20inventory-rucksack%20need%20work.pdf)
[Test 14.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%2014%20collect%20and%20inventory%20working.pdf)
[Test 15.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%2015%20game%20over%20does%20not%20end%20game.pdf)
[Test 16.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%2016%20-%20use%20not%20removing%20item%20from%20inventory.pdf)
[Test 17.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%2017%20-%20use%20now%20removing%20item%20from%20inventory.pdf)
[Test 18.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%2018%20-%20%20can%20lose%20the%20game.pdf)
[Test 19.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%2019%20-%20help%20not%20printing%20brain%20area%20name.pdf)
[Test 20.](https://github.com/Tomkat3370/App06-Zuul/blob/main/Testing/Test%2020%20-%20issues%20with%20help%20solved.pdf)


## Programming Issues (20 marks for 10 issues)
[Issues that occurred during programming](https://github.com/Tomkat3370/App06-Zuul/issues?q=is%3Aissue+is%3Aclosed)

## Application Evaluation (10 Marks for 5 improvements)
1. Simplify the items
2. Adding clues to gain items
3. The game requirements too complex for the available time
4. Github synchronisation issues need to be addressed prior to starting the project when working in teams
5. Better winning outcome
6. Enjoyed using our imaginations to come up with a different concept
7. Enjoyed exploring new coding as well as combining previously learnt coding to produce a usable application
8. No more BlueJ, much prefer IntelliJ especially when coding with dyslexia/sight problems
9. Finally completed!
10. Working as a team, expanding and sharing ideas and knowledge with one another, resulting in a better product.