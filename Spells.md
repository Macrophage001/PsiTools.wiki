# Quick Introduction:

## Tricks
**Recall** Teleports the target to the given position

**Void Block** Breaks blocks at given position and voids drops

**Cast** Casts another spell in the given slot at ~80% of the spell's original psi cost.

**Capture** Throws a ball of psi energy that captures the target entity

**Kill Capture** Kills the entity in a core

**Release** Releases an entity from a core


## Operators
**Compare to Block** Compares block at target position to block in target slot. 1 if true, 0 otherwise

**Equal To** Compares two numbers. Returns 1 if both are equal, 0 otherwise

**Less Than** A < B. 1 if true, 0 otherwise

**Greater Than** A > B. 1 if true, 0 otherwise

**Or** A || B. 1 if either, 0 if neither or both

**And** A && B. 1 if both, 0 otherwise.

**Direction** Gets the direction vector relative to the player's facing direction. 0 = Left of the player, 1 = Right

**Available Psi** Returns how much psi the player has left

**Add To List (Block)** Stores the block in target slot in a list

**Compare To List** Compares target entity to list, 1 if match is found, 0 otherwise

**Random Block** Gets a random block from a list

**Block Position** Retrieves a block position from a block


## Selectors
**Nearby Common Ores** Selects common ores in a given position