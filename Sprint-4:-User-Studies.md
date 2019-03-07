Format:
* Card: (“As a [user], I want [function], so that [value]”)
* Conversation: (Details that clarify the user story)
* Confirmation: (Tests to show when the User Story is completed)

# Story #1:

**Card**: As a user, I want to play with a submarine, to add more variety to the game.

**Conversation:** This submarine brings a new set of features to the game including filling up five blocks on the board.

**Confirmation:** JUnit test was done to make sure that the new ship is included in the game and is part of the set that must be placed before starting the game and destroyed to win/lose the game. 

# Story #2:

**Card**: As a user, I want to be able to attack the same square multiple times, so I won't receive error messages constantly.  

**Conversation:** Attack the square which was attacked will result in a MISS.

**Confirmation:** JUnit test was done to make sure that attack the same square multiple times will return true instead of false.