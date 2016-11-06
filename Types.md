#Types

##Description
Types is a handler of enumerate variables of the Type type.

It holds all enumerate values that are called by other classes as several classes require several different types.

The classes which use an enumerate variable of the Type type are the following: Character, Combat, CombatResult, Enemy, EnemyController, Floor, Item, ItemController

##Variables

###Trader : enum 
`
The enumerate variables in this list are used by the class Trader.java to define what a trader is by setting the smallest possible variable.

###TradeResult : enum
The enumerate variables in this list are used by the class Trader.java to define how the result of a trade will be handelt.

###Enemy : enum
The enumerate variables in this list are used by the class Enemy.java to define basic variables and is then used to determine what enemy will be spawned by the class EnemyController.java.
As soon the enemy's are defined Floor.java can call the enumerate values and receive the corresponding enemy from EnemyController.java.

###CombatActionResult : enum
The enumerate variables in this list are used by the class CombatResult.java to define the simplest possible variables. After which the class Combat.java uses the enumerate values to calculate combat actions and results. 

###ItemType : enum
The enumerate variables in this list are used by the class Item.java to define the simplest possible variables. Following that definition the class ItemController.java defines the values the individual items have by type.
Later they are used to calculate combat actions and results.