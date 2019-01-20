User Story #1:

**Story:** As a player, I should be able to place 3 ships anywhere on the board at the beginning of the game so that our board and game is set up.

**Guidelines / Acceptance Tests:**
* Player can place Battleship, Cruiser, and Destroyer on board.
* Ships cannot be placed diagonally.
* No part of the ship can hang off of the board.
* Ships may not overlap each other.
* Cannot place ship over another ship.
* Ships cannot be moved once the guessing has started.

User Story #2:

**Story:** As a player, I should receive game feedback every turn so that I know if I have hit, miss or sunk my opponent's ship.

**Guidelines / Acceptance Tests:**
* Game should say if the player has guessed an acceptable coordinate.
* Should receive feedback on whether guess was a hit or miss and place an appropriate color peg in that location.
* Announce if have sunk a ship, "hit and sunk".
* If all 3 ships sunk then should end the game and announce the winner.

User Story #3:

**Story:** As a player, I should assume the game has set up my opponent so that I have not seen the location of its ships.

**Guidelines / Acceptance Tests:**
* Ships are randomly placed on board.
* Bot randomly selects places to attack
* Bot will not attack the same place twice
* Players do not guess at the same time

User Story #4:

**Story** As a creator, I want to keep track of the board status so that I know is the game end or not.

**Guidelines / Acceptance Tests:**
* Store coordinates have ships
* Update coordinates has been hit
* Check and update the status of each ship
* Check and update whether one of the players sunk all ships
