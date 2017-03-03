## User Stories:
### Victory Message

As a player, I want a victory message to display when I sink all my opponent's ships so that I know I have finished the game and beaten my opponent. This victory message should tell me I have won and provide a way for me to restart the game so that I can play again. My opponent and I should not be able to keep playing or continue firing at each others boards once this message is displayed.

### Defeat Message

As a player, I want a defeat message to display when all my ships have been sunk by my opponent so that I know the game has finished and that I have lost. This defeat message should tell me I have lost and provide me with a way to restart the game so that I can play again. My opponent and I should not be able to keep playing or continue firing at each other's boards once the defeat message is displayed.

### Stealth Feature

As a player, I want there to be two types of ships, Battleship and Submarine, that have stealth capability so that they are undetected by the scan feature. When I use the scan feature, I should not receive a message telling me there are ships in that area if there are only ships with the stealth feature around those coordinates.

### Lock Fire And Scan Until All Ships Have Been Placed

As a player, I want the fire and scan abilities to be unusable until I have placed all my ships so that I cannot fire or scan before I have placed all my ships. Once I get done placing all my ships, I should see a message instructing me how to fire and scan on the opponents board, and the buttons should light up so that I know I can hit them.

### Create civilian ships and military ships

As a player, I want there to be different types of ships which will make the game more difficult, and increase the amount of strategy needed to be successful so that I can enjoy the game more. Conversation: There should be two types of ships- civilian ships, and military ships. The civilian ships should be able to be sunk in one hit, and the military ships should not be able to be seen using the scanning feature, except the aircraft-carrier. These types of ships will be two separate child classes which will inherent from the ship class, and will be implemented on the back end of the battleship game.

### Scan Feature

As a player, I want the ability to scan for enemy ships and be notified whether there is a ship in the surrounding cells so I can have more information to base my fires off of. Conversation: How should we notify the player? We will add a message to the message box that tells the user whether a ship was found or not. How will we know if a ship is found. We will iterate through the possible points being scanned and see if theres a ship there. We will then have to check if that ship has stealth or not.


### Keep User From Placing Ship Twice

As a developer, I would like to minimize the need for error checking and user error by eliminating the possibility of placing a ship more than once. Conversation: We could do this by just disabling the radio button for the ship that was just placed. If there was a successful place ship call, the radio button for that ship will become disabled and the radio list for ships will automatically select the next possible ship to place.

### Message Box.
As a player, I would like a message box that gives me instructions on how to play the game and gives me feedback on what actions I have taken. 
Conversation: This message box should tell me how to place my ships. This message box will tell me I have placed my ships
Then inform me on how to fire and scan. When i have placed a ship it will tell me where i placed the ship. When i fire it will tell where i fired. When i use the scan function it will inform me if i found a ship.

### Ship Sunk Feature
As a player of battle ship I would like to be informed when a ship has been sunk. The message will be displayed through the message box. If i sink an Enemy ship i should be told which ship. If the computer sinks one of my ships I should be informed.

### Reset button
As a player of battle ship I would like a reset button so i can easily restart the battle ship game. This button will reset the game if I'm in the middle of a game or at the end of a game.
### Old Model (Sam Bonner)
![](https://github.com/GarrettHaley/group17_project3/blob/master/Current%20model.jpg)
### New Model Plan (Garrett Haley)
![](https://github.com/GarrettHaley/group17_project3/blob/master/New%20model.jpg)

### Actual Model (Thomas Noelcke)
![](https://github.com/tnoelcke/group17_project3/blob/33b974436165259638b6ae5d8fdda014d28071cb/src/Photos/Actual%20Model.jpg) 

### Sequence Diagram (Daniel Schroeder)
![](https://github.com/DSchroederOSU/group17_project3/blob/master/UML%20SEQUENCE%20DANIEL%20SCHROEDER.jpg) 