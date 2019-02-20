Format:
* Card: (“As a [user], I want [function], so that [value]”)
* Conversation: (Details that clarify the user story)
* Confirmation: (Tests to show when the User Story is completed)

# Card #1:

**Story** As a player, I want my ships to contain one captains quarter so that ships are able to be sunk faster.

**Guidelines / Acceptance Tests:**
* All ships have the "captain's quarters"
* First hit on minesweepers ship sinks the ship immediately
* First hit on destroyer or battleship "captain's quarters" count as "miss"
* Second hit on destroyer or battleship "captain's quarters" sink the ship

**Conversation:** Users receive a new feature called "Captains Quarter". If hit this location on a minesweeper then the ship is immediately sunk. Captains Quarters on destroyers and battleships are armored and require two hits in order to be sunk. 

**Confirmation:** When playing the game minesweepers captains quarter is hit and immediately sinks that ship. When destroyers captains quarter is hit once, then it is counted as a miss. When is hit again in the captains quarter then the destroyer is sunk. Same thing happens to battleship when tested in game.

# Card #2:

**Story** As a player, I want a special weapon to reveal a portion of the map so that I can guess where the enemy's ships are.

**Guidelines / Acceptance Tests:**
* After the player successfully sinking the first enemy ship, unlock the special weapon "sonar pulse"
* "Sonar pulse" can be used twice
* "Sonar pulse" reveal 13 squares of the map
* "Sonar pulse" does not reveal the captain's quarters

**Conversation:** After the first ship has been sunk the player will receive an option to drop two sonars in different locations revealing 13 squares each time. These sonars will only reveal if there is a ship in a location.

**Confirmation:** After sinking one ship the user is given the option to drop sonars. When a sonar is dropped, 13 squares around the sonar are revealed. Each location revealed did not reveal captains quarters.


# Card #3:

**Story** As a Player, I want to know how many sonar pulses I have left, so that I can make more informed decisions when playing.

**Guidelines / Acceptance Tests:**
* The UI should notify the player when sonar pulses become available after sinking the first ship
* The UI should visibly show how many sonar pulses the player has left
* The UI should indicate when a user is trying to use sonar pulses when then have none left

**Conversation:**
* The new UI elements should fit in with the current aesthetic
* The notifications should try to not to obstruct the player playing the game 
* The counter for how many sonar pulses are left should be located next to the sonar pulse button

**Confirmation:**
* When playing the game, these UI elements should exist and function as described in the guidelines above
* No discrepancies should appear between the board state shown to the player and the internal board state