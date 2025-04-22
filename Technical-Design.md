# Match and Validate
Author: Mitchel Vonk  
Created on: 25-03-2025  
Last edited on: 25-03-2025  
Last edited by: Mitchel Vonk  

## Introduction
Since we are making a match-3 game, we need a way of detecting when a valid match is being created.
I came up with two idea's, one allowing for more complex shapes, the other only straight lines.

## Idea One: Complex
The first idea I came up with was one that would allow to detect complex shapes. These complex shapes in the match-3 field could then be constructed as a connection tree. After the initial construction, the tree could be transposed such that the bottom-left bait is always the root. this Ensures an easy way of equality checks between the what's in the field and predefined allowed shapes.  
![Transposing of the tree](https://github.com/user-attachments/assets/8a1feaaf-893f-4b87-aef3-12fd6a6eeead)  


## Idea Two: Straight Lines
The second idea that I came up with was a simple system: just recursively checking in straight directions and keeping track with a progress list. This system would check outwardly traversing the baits in the field starting from the updated bait.  
![Surrounding detection](https://github.com/user-attachments/assets/2b4bdafe-2168-4c73-80c6-b1a825069775)  
In the image above, the red lines show the directions which were tested for other baits of the same type/kind.

## Pros and Cons
### Pros
Idea one:
 - Allows for complex shapes
 - Very customisable

Idea two:
 - Simple but elegant
 - efficient in checking for validation

### Cons
Idea one:
 - Some shapes could be too complex
 - Equality checking is not efficient
 - Building the tree may cause for double entries

Idea two:
 - Only simple shapes

### Conclusion
Considering that idea one offers way more than we need, is difficult to implement and bug prone; so we went with idea two.

## Visual sheet
![MatchAndValidate](https://github.com/user-attachments/assets/3faa0c02-e6ee-41c3-98b2-f659f062b729)

***

# Combo Management
Author: Mikey Clarke  
Created on: 27-03-2025  
Last edited on: 27-03-2025  
Last edited by: Mikey Clarke  

## Introduction
In our match 3 game, every match you make is meant to represent a bait that the user wishes to use in a combo. The bait in the combo dictates what fish you catch. This feature is meant to log what combo the player has made, and display it in UI elements. 

## Idea:
When a match is made, the bait type matched will be sent to a Combo Handler gameobject. This will then add that bait to a list. Once the list is full, it should be able to then send that as a combo to a future fish manager of some sort to then match the made combo with a list of fish. 

## Pros and Cons: 

### Pros:
- Use and communication with the Combo Manager will be easy
- Can offer some freedom for combo size

### Cons:
- Ui communication can be tough to set up depending on what data is being sent around. 

### Conclusion:
Considering that the only real con is linking the system with UI elements, this will be the approach we will take. 

## Visual Sheet
![Combo Manager Technical Design](https://github.com/user-attachments/assets/f2e3395f-b314-4aff-9620-4b0d08fe4fb4)

***

# Fish Management
Author: Mikey Clarke  
Created on: 28-03-2025  
Last edited on: 28-03-2025  
Last edited by: Mikey Clarke 

## Introduction
When a combo is complete, and the different bait types have been used, a fish must be caught. This fish must correspond to these bait types, and displayed to the player. 

## Basic Fish Idea
![Technical Design Fish](https://github.com/user-attachments/assets/9dffd003-d9ef-431f-afe3-062b1b6c5920)

## Fish Manager
![Fish Manager Technical Design](https://github.com/user-attachments/assets/00dd4bdc-5737-4887-95c2-9b6d34e6c671)
The Fish Manager communicates with the Combo Manager to get it's bait combo. 

# bait swapping
Author: Daan Dijkstra
Created on: 28-03-2025  
Last edited on: 03-04-2025  
Last edited by: Daan Dijkstra

## Introduction
For our game we want the player to be able to create matches. In order to do that the player needs to be able to move the baits in a row of three. To achieve this we need a system to do that. One of the possible solutions for this is to have the player swipe from one bait to another swapping them.
![BaitSwappingConcept](https://github.com/user-attachments/assets/bfd787e7-043d-4b2a-8ccc-f0fd7ac89b3c)

## Possible solution
As a solution I wrote a system that make use of the unity input system. When the player taps on a spot on their phone and swipes in any direction. The position the player first tapps and the direction will be saved and used to determine what two baits will swap places.   
![BaitSwapping](https://github.com/user-attachments/assets/bf15af14-bd5f-4a8e-929b-a3ec0b73faed)

## Requirements
This system has to:

* Detect the starting position when you touch your phone
* Detect whether you're tapping or holding as an input on your phone
* Detect the direction the player swipes in
* Detect if the starting position of the touch is on a bait
* Swap the bait on the starting position with the bait in the swipe direction
* Make it toggleable to have swapped bait swap back if a match wasn't made

## Visual Sheet
![VisualSheetBaitSwapping](https://github.com/user-attachments/assets/bb40682f-093a-4233-9485-ed9fcea099e6)

# Removing & Spawning & Falling
Author: Mitchel Vonk  
Created on: 31-03-2025  
Last edited on: 31-03-2025  
Last edited by: Mitchel Vonk  

## Introduction
A neccesity in match-3, is the cleaning of the playing field after creating a match. This is done by removing the found match, spawning them back in, and applying gravity to fill in the gaps in the field.

## Match Removal
To remove a match, we first need to know when a match is created by the player. Luckily, this is already communicated by the `MatchMediator`:  
![image](https://github.com/user-attachments/assets/1f0aaaf4-dc54-4a10-a111-326b8e073906)  
This event passes a list of the field-blocks that form a match as the argument.
When we remove a match, we need to consider the following: we're building a mobile game. So destroying and creating new objects is not preferred.
An easy and effective solution is using an Object-Pool. Here we can store the objects that formed a match to later retrieve from when placing them back in the field.  
![image](https://github.com/user-attachments/assets/d59338ae-d6cf-420d-99fa-6e01c4a7e612)  
This component has two events, the former for conveying the info about which match was destroyed, and the latter to inform in which columns and their count.  
![Unity_xAfN6KXte3](https://github.com/user-attachments/assets/ebd4218e-16f5-4064-a99c-5193c3254f0d)  

## Spawning
After the match has been removed, we obviously need to repopulate the playing field - we can't keep a gaping hole in there.
The match remover fires of an event `OnRemovedFromColumns` that passes the column-indices and count as an argument.
Binding to this event, we can listen to how many blocks are destroyed and in which columns. Then we can retrieve the blocks from the previously mentioned Object-Pool, and place them above their respective columns:  
![Unity_KtXG9smGLq](https://github.com/user-attachments/assets/754cd9d6-6530-47c3-b346-1befb8521381)  
<sup>(This step is obviously hidden from the player via an alpha-mask)</sup>  

## Gravity
Now that we spawned the blocks back in at the top of their respective columns. We can apply gravity on the blocks.  
![Unity_dOVY8NnaiZ](https://github.com/user-attachments/assets/f3d69f3d-b897-4e57-bfbd-57678543a18c)  
When a block lands, it searches around itself for a block of the same type. If one has been found, the cycle repeats itself. As can be seen in the gif above.

## Conclusion
The entire process is build up with 2 separate systems: one that handles the removal, and another that handels the spawning and the falling. Combined they make this cycle possible where matches are removed and the playing field is filled again.  
Another gif with debug-info:  
![Unity_B8c0LQPIxQ](https://github.com/user-attachments/assets/d3e5463a-dc2f-4948-a591-f0690138a20a)  
This short gif demonstrates when a block is searching for other blocks and when block-updates are happening.

## Visual Sheet
![Removal&Refill](https://github.com/user-attachments/assets/a3d04492-f167-4904-bb69-74b1b448bfdb)

# Encyclopedia
Author: Daan Dijkstra
Created on: 08-04-2025  
Last edited on: 08-04-2025  
Last edited by: Daan Dijkstra

## Introduction
For our game we want the player to be able to look at their progress in catching fish. To achieve this we need a system to gather all the necessary data and show it on the UI of the encyclopedia.

## Possible solution
As a solution I made a system that locks all the entries in the encyclopedia, whenever the player fishes up a fish. The entry for that fish gets unlocked or updated. when the player clicks on an unlocked entry it will display the data based off the data it got from the FishManager.  
![Encyclopedia entry](https://github.com/user-attachments/assets/2dcbdccf-5e2f-47d6-a41f-18ce72f6026a)

## Requirements
This system has to:
* Open and close the UI of the encyclopedia
* Unlock the buttons of the fishes the player has already caught
* Display the fish sprite of the selected fish entry
* Display the name of the selected fish entry
* Display the combo the player needs to make to recatch the selected fish entry
* Display the biggest caught size of the selected fish entry
* Open the previous selected fish entry when reopening the encyclopedia

## Visual Sheet
![encyclopedia VisualSheet](https://github.com/user-attachments/assets/7611a1d9-e0cd-4825-90fa-df289b3b0b03)

# Hunger bar
Author: Daan Dijkstra
Created on: 10-04-2025  
Last edited on: 15-04-2025  
Last edited by: Daan Dijkstra

## Introduction
For our we want a hunger mechanic so we can attach that to our lose condition. To achieve this we need a system to change the amount of hunger depending on what the player fishes up.

## Possible Solution
As a solution I made a system to keep track of the satiation level and to update the UI whenever the satiation level changes. When the player fishes up a fish the satiation amount goes up by a value defined in the fish itself. When the player fishes up trash the satiation amount goes down by one.  
![Hungerbar](https://github.com/user-attachments/assets/94c00ca6-543b-449e-8405-384365f4d63d)

## Requirements
This system has to:
* Keep track of the current satiation amount.
* Update the UI with the correct amount of satiation.
* Be able to call an event when the satiation amount is zero.

## Visual Design


# Save and Load
Author: Mikey Clarke  
Created on: 17-04-2025  
Last edited on: 22-04-2025  
Last edited by: Mikey Clarke  

## Introduction
Mobile games are very loose with their play time. Therefor, if you were to quit the game and lose all your progress, it wouldn't exactly be pleasant. Hence the need for saving and loading.

## Solution
From the list of possible solutions for saving and loading, going for the basic file creation, and recalling of that data would be the quickest most consistent method available. 

## Requirements
This system has to:
* Grab necessary data through the game
* Save that data into a seperate file
* Transcribe it through JSON
* Recall the data
* Set the recalled data in the game

## Visual Sheet
![Technical Design Save System](https://github.com/user-attachments/assets/5dd4db92-8b0f-4bc6-9d03-bf233a6f54d0)
