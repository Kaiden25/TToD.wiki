#Types

##Description
Types is a handler of enumerate variables of the Type type.

It holds all enumerate values that are called by other classes as several classes require several different types.

The classes which use an enumerate variable of the Type type are the following: Character, Combat, CombatResult, Enemy, EnemyController, Floor, Item, ItemController

##Methods

    `public enum Trader {`
        `Armor, Weapon, General`
    `}`

    `public enum TradeResult {`
        `Successful, UnexistingItem, NotEnoughMoney, NotEnoughSpace`
    `}`

    `public enum Enemy {`
        `Dragon, Humanoid, Goblinoid, Creature, Shepard, Undead`
    `}`

    `public enum CombatActionResult {`
        `ItemUsed, ItemMissed, Attacked, AttackMissed, Defended, Escaped, Waited, Evolved`
    `}`

    `public enum ItemType {`
        `Armor, Sword, Potion, Scrap`
    `}`