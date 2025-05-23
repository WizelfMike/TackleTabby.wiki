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
Last edited on: 23-05-2025  
Last edited by: Mikey Clarke 

## Introduction
When a combo is complete, and the different bait types have been used, a fish must be caught. This fish must correspond to these bait types, and displayed to the player. 

## Basic Fish Idea
![Technical Design Fish](https://github.com/user-attachments/assets/9dffd003-d9ef-431f-afe3-062b1b6c5920)

## Fish Manager
![Fish Manager Technical Design](https://github.com/user-attachments/assets/00dd4bdc-5737-4887-95c2-9b6d34e6c671)
The Fish Manager communicates with the Combo Manager to get it's bait combo. 

## Visual Sheet  
![FishManager Technical Design](https://github.com/user-attachments/assets/554b5777-ff12-4da8-91bc-0d98a54fe410)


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
Last edited on: 23-04-2025  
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
![VisualSheetHungerBar](https://github.com/user-attachments/assets/64fa8e39-6f25-4905-9704-771a65cd7495)

# Save and Load
Author: Mikey Clarke  
Created on: 17-04-2025  
Last edited on: 23-05-2025  
Last edited by: Mikey Clarke  

## Introduction
Mobile games are very loose with their play time. Therefor, if you were to quit the game and lose all your progress, it wouldn't exactly be pleasant. Hence the need for saving and loading.

## Solution
From the list of possible solutions for saving and loading, going for the basic file creation, and recalling of that data would be the quickest most consistent method available. 

### Additional Data Challange:
Parsing simple Int, Bool, Float data is easy enough, but we had to parse the caught fish through as well. This was difficult due to the JSON conversion not liking Dictionaries very much.

For parsing the fish data, getting all of the data to go through would simply be impossible, so instead we chose to use a Hashcode. Each fish would define their own unique Hashcode using Magic Keys, which once defined, would be readable on load to revert any data stored on that fish:  
![image](https://github.com/user-attachments/assets/037bfe17-cf77-4175-bcb7-c3dc8edc4252)  

### JSON conversion
To have the data parse into the file in a uniform structure, we convert all the data through JSON before writing it all. All the data is thrown into a "Save Instance" which is then translated into a JSON string:
![image](https://github.com/user-attachments/assets/703115dc-72e8-4e35-8685-8e2d639ce538)  


<details>
<summary>Once written into the file, it'll come out as a JSON String</summary>
<br>
{"SavedFishList":[{"FishType":{"FishName":"Largemouth Bass","MagicKey":"67e4cf2e6fe5d9a28c874d85566e95ec","Verify":"7622a8a916e6bff7dd096ca79d8dcde4"},"CaughtSize":17.0748},{"FishType":{"FishName":"Tuna","MagicKey":"cb27ae65c9318132d7faeaa23d7b83e4","Verify":"032f7246437c2fa33d53a53cf1b55513"},"CaughtSize":13.1625366},{"FishType":{"FishName":"Whale Shark","MagicKey":"84313259f58088b4c294c9969adeeed3","Verify":"3e4a0cb5fc1de24d6381cbb7c73f71c2"},"CaughtSize":401.9779},{"FishType":{"FishName":"Salmon","MagicKey":"98baa786289f293fc9745f598454f6b9","Verify":"a79fda257030ad741421d6c14c2ac04e"},"CaughtSize":29.2363758},{"FishType":{"FishName":"Moon Jelly","MagicKey":"4207d40066fb14d59cdb58d7853b3129","Verify":"34148a6fb5a98f0029d8f608f3d5143d"},"CaughtSize":10.9973726},{"FishType":{"FishName":"Turtle","MagicKey":"e07db87768f59db6383c5a073e4fe703","Verify":"9a60c49976e046eb81f563d339bf7a65"},"CaughtSize":28.0732117},{"FishType":{"FishName":"Cat Fish","MagicKey":"787dfb13b688b6b8897dbf7073b12c5e","Verify":"ba1a548882187ab03dab306a0d27a650"},"CaughtSize":15.0905256},{"FishType":{"FishName":"Axolotl","MagicKey":"7713339393f8b7ae7f110c45ffe6cd69","Verify":"b324df63526af71fcdf7f16a6922dc42"},"CaughtSize":7.22770166},{"FishType":{"FishName":"Moray Eel","MagicKey":"c3243ee8d1be5a5afa4061a87518f545","Verify":"746575a91f0716fb9e277142b1e0cbb6"},"CaughtSize":35.67572},{"FishType":{"FishName":"Koi Carp","MagicKey":"b41019de566e399728c02042630a9445","Verify":"4ca00cad581695a28fc4f08c05f3922e"},"CaughtSize":25.5295067}],"CaughtAmount":10,"SavedSatiationAmount":10}
</details>



## Requirements
This system has to:
* Grab necessary data through the game
* Save that data into a separate file
* Transcribe it through JSON
* Recall the data
* Set the recalled data in the game

## Visual Sheet
![Technical Design Save System](https://github.com/user-attachments/assets/fe631f75-6dc8-49f9-bf6e-129695284039)


# Cookbook
Author: Mitchel Vonk  
Created on: 19-05-2025  
Last edited on: 19-05-2025  
Last edited by: Mitchel Vonk  

## Introduction
Most mobile match-3 games tell the player which matches to make to get/achieve a specific item or object. This is a so-called `Cookbook`.

## What we need
Since it's slightly different per game on how a cookbook works, I'll also describe what we need for it to be useful.
Our game is built around catching fish through creating combinations with different bait-matches. Say for example: you create a match with shrimp, and then you create a match with grub; this combo will result in you catching a Whale-shark.  
We want to show the player that when he creates a match with the shrimp, what other matches he needs to create to catch the Whale-shark:  
![Unity_NVtNEzmLdp](https://github.com/user-attachments/assets/63387ea4-791f-4761-895b-7a5b309bc15b)

## Knowledge
The player also has a progress in the encyclopedia. This progress is used in deciding when to show the image of the fish or bait coloured of blacked out:  
Without knowledge:  
![Unity_uG5OirMb6d](https://github.com/user-attachments/assets/2b2cff8b-cca8-4a10-bdb7-77b017cf2b71)  
With prior knowledge:  
![Unity_NVtNEzmLdp](https://github.com/user-attachments/assets/63387ea4-791f-4761-895b-7a5b309bc15b)  
For the player to gain knowledge, all they have to do is catch a fish. After catching that fish, it'll show up coloured in the cookbook, as well as the bait required will from now on show coloured.

## Cookbook in action
![Unity_sZWuknG7A2](https://github.com/user-attachments/assets/00fd62a3-cae2-4e76-8ad3-d15f08b7705f)  
