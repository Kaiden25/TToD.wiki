#Combat
##Description
A fight between the player and an enemy. Always returns a combat result.

Every round the player and the enemy can do one move. 
##Variables
###CurrentEnemy : Enemy
The enemy the player is fighting against
##Methods
###attack() : CombatResult
The player attacks the enemy
###defense() : CombatResult
The player tries to block the enemy attack, and reduces the given damage to him.
###usePotion(Item item) : CombatResult
Player uses an potion in combat
###flee() : CombatResult
Player tries to escape from the fight, and returns to the village.
###getAttacked() : CombatResult
Player gets attacked.