# Introduction

## Premise  
Tackle Tabby is a match 3 collectathon puzzle game where you play as a cat, Michael, fishing in a lake. To win the game, the player must catch different types of fish to fill a catalogue. If you run out of hunger, which depletes whenever you complete a bait combo, Michael will go home to find food. 

## Gameplay Loop  
The play board consists of different bait types. From grubs, shrimp and even bread. To use a bait type, you must match 3 of them on the board. Once matched, it will be added to your combo queue. If two bait combinations are in the combo queue, you will catch fish, if the combination would result in a fish, or trash, if the combination would not result in a fish. Fish gives you hunger back, and trash depletes it. 

# What is a match-3 game?
The match 3 part of the game could be on a square field which is 5*5. The objects in the grid are represented by common fishing bait. You may move the bait to any horizontally / vertically adjacent grid position. If it doesn’t create a match of three or more with other adjacent objects, the baits will stay in the positions you swapped them to and won't create a match.

# What is a match?
A match is when you line up 3 or more of the same type of bait in a straight line vertically or horizontally. These matches can be created by the player moving bait in a spot where it will cause a match to happen. Another possibility for matches to form is by the pieces falling as a result of the empty space formed when the player has made a match.  
![image](https://github.com/user-attachments/assets/3079f599-613b-44e8-b7c3-a8b6dea16869) 

# What is the goal of matching the bait?
When a match is created it will start a combo with the maximum amount of two matches. When a combo is completed, the cat catches something depending on what the combo consists of.  
![image](https://github.com/user-attachments/assets/ef0673d3-c0db-4b75-8fd9-dff00ed23ec9)  
 
# What are the results of a match?
When a match occurs, the matched bait will disappear, and the lines above it will fall down, filling the grid to full. A complete match will update the combo in the UI with the matched bait type, showing the player what their combo consists of.  
![image](https://github.com/user-attachments/assets/74055e9f-4c2d-4dcc-9122-87b1c52ffab4)  

# What happens when a fish is caught?
When catching a fish, the cat will play an animation reeling in the fish. After that the cat will play an animation showing the player what fish it caught, and the fish will be added to the catalogue which records all the caught fish types and the biggest of that type that you’ve caught.  
![image](https://github.com/user-attachments/assets/a042e042-b653-4372-8a8d-f740f614e77b)

# What is the catalogue?
Every fish type caught by the player will be stored in the catalogue so the player is always able to look back at their fishing progress. The player is able to access the catalogue by clicking the button on the top left of their screen.  
![image](https://github.com/user-attachments/assets/908609c5-a28a-4116-83c1-3fa184143a10)  
The info displayed in the catalogue is which fishes the player has already caught, which combination of bait it took to catch that fish, and the size of the fish that the player caught.  
![image](https://github.com/user-attachments/assets/f419b88b-b4a7-450c-a361-ddbb4d22acd1)  

# What is the cookbook
The cookbook functions as a hint to the player when creating matches. It tells the player - when the first match in the combo is created - what other match to make if the player wants to catch a specific fish.  
![image](https://github.com/user-attachments/assets/bbef5d87-4af6-46d5-ba52-82c16eb4e2e3)  
Say the player starts their combo by creating a match with worms:  
![image](https://github.com/user-attachments/assets/b883bcdd-a84a-4aa8-a6dd-0882479cbfd0)  
The cookbook will now show the player which fishes can be caught from this point:  
![image](https://github.com/user-attachments/assets/921ce2b7-c39a-47eb-a418-f38042d86293)  
Now when the player creates a match of grub, they catch a turtle. As is shown for the catalogue entry of the turtle:  
![image](https://github.com/user-attachments/assets/2945d618-c7ca-47cc-82c8-003782f9a419)  
The cookbook will also respect the progress made by the player in the catalogue. Meaning that when the player hasn't caught a specific fish yet, it'll show the sprite in full black - instead of coloured:  
![image](https://github.com/user-attachments/assets/0ac24c86-2209-4a5c-b328-d493ec8cc290)  
The same rule applies to when a type of bait hasn't been used yet:  
![image](https://github.com/user-attachments/assets/981c86e2-73b8-42fb-a0ed-0bd0d846898e)  
In the image above, the player can still clearly make out which type of bait to use - we didn't want to make it too difficult - but the fact it's not coloured in implies that the bait-type is yet to be used by the player to catch a fish. So after catching the turtle in the above situation, from then on will both the turtle and the grub be coloured in and not slightly obscured from the player.

# How do you win?
You win when you've caught all the different types of fishes at least once. When you win you will get a screen popup telling that you've completed the catalogue and have thus won the game. After you click the comfirm button you can still keep playing the game.  

[Possible edit:]
To win the game, you must have completed the catalogue without having run out of hunger completely. Once the catalogue is full, with the last fish caught, the game will tell you that you've won! You can then still continue to play afterwards.  

![image](https://github.com/user-attachments/assets/91967992-8656-4d66-b0f4-08eb18462585)

# How do you lose?
You lose when you've fully depleted your hungerbar. When you lose Michael will walk away and then you will get a screen popup telling you that you've depleted your hunger and heve thus lost the game. After you click the comfirm button you will be send back to the main menu with your save data wiped so you can start again.  

[Possible edit:]  
When the hunger bar reaches zero, Michael, the cat, will get up and leave. This will signify that he has gotten too hungry, and that you have lost. Once he's gone, a screen will tell you that you have lost. The only option that remains is one that wipes the saved data and sends you back to the main menu.  
![image](https://github.com/user-attachments/assets/16d4228e-9334-47fa-b53f-4bd286e61e22)
