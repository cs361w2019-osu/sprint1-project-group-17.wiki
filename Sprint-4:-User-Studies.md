Format:
* Card: (“As a [user], I want [function], so that [value]”)
* Conversation: (Details that clarify the user story)
* Confirmation: (Tests to show when the User Story is completed)

# Story #1:

**Card**: As a user, I want to place a new type of ship called submarine, to add more variety to the game.

**Conversation:** This submarine brings a new set of features to the game including filling up five blocks on the board that are on multiple lines and the ability to be submerged or on the surface.

**Confirmation:** JUnit test were done to make sure that the new ship is included in the game and is part of the set that must be placed before starting the game and destroyed to win/lose the game. 

# Story #2:

**Card**: As a user, I want to be able to attack the same square multiple times, so I won't receive error messages constantly.  

**Conversation:** Attack the square which was attacked will result in a MISS.

**Confirmation:** JUnit test was done to make sure that attack the same square multiple times will return true instead of false.

# Story #3:

**Card**: As a user, I want to move my ship in direction I want, so I can dodge the enemy's attack.

**Conversation:** Allow players to move their ship twice after sinking two ships. Ships can't move out of bounds, and ships can't overlap. Users are able to move their ships using (N,S,E, W).  

**Confirmation:** Use JUnit test to make sure player will not move their ships out of bounds, and ships will not overlap. 

# Story #4:

**Card**: As a user, I want to add a new weapon (the space laser) which can hit both surface and underwater, so I can sink the submarine more efficiently. 

**Conversation:** Add a new kind of special weapon: "the space laser". After player sinks first ship. Their weapon is upgraded to "the space laser". The space laser can hit both surface and underwater ships.

**Confirmation:** Use JUnit test to make sure after the player sinks the first ship, their attack can hit both the surface and underwater.



