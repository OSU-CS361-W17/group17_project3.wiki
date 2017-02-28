## User Stories:

### Victory Message

As a user, I want a victory message to display when I sink all my opponent's ships so that I know I have finished the game and beaten my opponent. This victory message should tell me I have won and provide a way for me to restart the game so that I can play again. My opponent and I should not be able to keep playing or continue firing at each others boards once this message is displayed.

### Defeat Message

As a user, I want a defeat message to display when all my ships have been sunk by my opponent so that I know the game has finished and that I have lost. This defeat message should tell me I have lost and provide me with a way to restart the game so that I can play again. My opponent and I should not be able to keep playing or continue firing at each other's boards once the defeat message is displayed.

### Stealth Feature

As a user, I want there to be two types of ships, Battleship and Submarine, that have stealth capability so that they are undetected by the scan feature. When I use the scan feature, I should not receive a message telling me there are ships in that area if there are only ships with the stealth feature around those coordinates.

### Lock Fire And Scan Until All Ships Have Been Placed

As a user, I want the fire and scan abilities to be unusable until I have placed all my ships so that I cannot fire or scan before I have placed all my ships. Once I get done placing all my ships, I should see a message instructing me how to fire and scan on the opponents board, and the buttons should light up so that I know I can hit them.

### Create civilian ships and military ships

As a user, I want there to be different types of ships which will make the game more difficult, and increase the amount of strategy needed to be successful so that I can enjoy the game more. Conversation: There should be two types of ships- civilian ships, and military ships. The civilian ships should be able to be sunk in one hit, and the military ships should not be able to be seen using the scanning feature, except the aircraft-carrier. These types of ships will be two separate child classes which will inherent from the ship class, and will be implemented on the back end of the battleship game.

### Scan Feature

As a player, I want the ability to scan for enemy ships and be notified whether there is a ship in the surrounding cells so I can have more information to base my fires off of. Conversation: How should we notify the player? We will add a message to the message box that tells the user whether a ship was found or not. How will we know if a ship is found. We will iterate through the possible points being scanned and see if theres a ship there. We will then have to check if that ship has stealth or not.


### Keep User From Placing Ship Twice

As a developer, I would like to minimize the need for error checking and user error by eliminating the possibility of placing a ship more than once. Conversation: We could do this by just disabling the radio button for the ship that was just placed. If there was a successful place ship call, the radio button for that ship will become disabled and the radio list for ships will automatically select the next possible ship to place.
 

