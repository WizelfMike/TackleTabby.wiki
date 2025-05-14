# Introduction
The game is going to be a combination between a match 3 game and a fishing game. The match 3 part of the game is similar to Candy Crush in mechanics. The fishing part is a game controlled by the match 3 part where a cat will try to catch all the fishes in a lake.  

# What is a match-3 game?
The match 3 part of the game could be on a square field which is for example 8*8. The objects in the grid are represented by common fishing bait. You may move the bait to any horizontally / vertically adjacent grid position. If it doesn’t create a match of three or more with other adjacent objects, it will be moved back to its original position.  

# What is the goal of matching the bait?
When a match is created it will start a combo with the maximum amount of two matches. When a combo is completed, the cat catches something depending on what the combo consists of.  
![image](https://github.com/user-attachments/assets/ef0673d3-c0db-4b75-8fd9-dff00ed23ec9)  

# What is a match?
A match is when you line up 3 or more of the same type of bait in a straight line vertically or horizontally. These matches can be created by the player moving bait in a spot where it will cause a match to happen. Another possibility for matches to form is by the pieces falling as a result of the empty space formed when the player has made a match.  
![image](https://github.com/user-attachments/assets/3079f599-613b-44e8-b7c3-a8b6dea16869)  

# What are the results of a match?
When a match occurs, the matched bait will disappear, and the lines above it will fall down, filling the grid to full. A complete match will update the combo in the UI with the matched bait type, showing the player what their combo consists of.  
![image](https://github.com/user-attachments/assets/74055e9f-4c2d-4dcc-9122-87b1c52ffab4)  

# What happens when a fish is caught?
When catching a fish, the cat will play an animation reeling in the fish. After that the cat will play an animation showing the player what fish it caught, and the fish will be added to an encyclopedia which records all the caught fish types and the biggest of that type that you’ve caught.  
![image](https://github.com/user-attachments/assets/a042e042-b653-4372-8a8d-f740f614e77b)

# What is the catalogue?
Every fish type caught by the player will be stored in the catalogue so the player is always able to look back at their fishing progress. The player is able to access the catalogue by clicking the button on the top left of their screen.  
![image](https://github.com/user-attachments/assets/908609c5-a28a-4116-83c1-3fa184143a10)  
The info displayed in the catalogue is which fishes the player has already caught, which combination of bait it took to catch that fish, and the size of the fish that the player caught.  
![image](https://github.com/user-attachments/assets/f419b88b-b4a7-450c-a361-ddbb4d22acd1)  
