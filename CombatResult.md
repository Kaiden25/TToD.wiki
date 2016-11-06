#CombatResult

##Description
This class holds the variables that are used by the TUI(text-user-interface) to inform the Player about the result of his action.

##Variable

###PlayerLifeDifference : float
The Variable PlayerLifeDiference is used to calculate the damage the Player takes


###EnemyLifeDifference : float
The Variable EnemyLifeDifference is used to calculate the damage the Player takes

###PlayerAction : Types.CombatActionResult
The Variable PlayerAction determines which CombatActionResult is returned for the Player after the turn is concluded.

###EnemyAction : Types.CombatActionResult
The Variable EnemyAction determines which CombatActionResult is returned for the enemy after the turn is concluded.

###PlayerItemUsed : Item
The Variable PlayerItemUsed determines if the Player used an Item.

###EnemyItemUsed : Item
The Variable EnemyItemUsed determines if the enemy used an Item.

###EnemyHadFirstHit: boolian
The Variable EnemyHadFirstHit is used to determine the turn order

