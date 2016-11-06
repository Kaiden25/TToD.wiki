#Character

##Description
This class is the parent-class for both the Player.java class,the Enemy.java class and the EnemyController.java class.
It determines all attributes which are shared among these classes. 

##Variable

###Name : String
The String Name is used to define the names of the player as well as the names of all enemy's.

###Life : float
The variable Life of the type float is used to determine the current health of a character, be it player or enemy.
The value of Life can't be higher than the value of MaxLife and can't be bellow 0:

###MaxLife : float
The variable MaxLife of the type float is used to determine the maximum amount of health possible for a character, be it player or enemy.
The value of MaxLife must be above 0.

###Defence : float
The variable Defence of the type float is used to determine the natural defence value of a character, which is later used to calculate damage taken.
The value of Defence must be between 1 and 100.

###Attack : float
The variable Attack of the type float is used to determine the natural attack value of a character, which is later used to calculate damage dealt.
The value of Attack must be between 1 and 100.

###Intelligence : float
The variable Intelligence of the type float is used to determine the natural attack value of a character, which is later used to calculate turn order.
The value of Intelligence must be between 1 and 100.

###CritChance : float
The variable CritChance of the type float is used to determine the natural CritChance value of a character, which is later used to calculate damage dealt.
The value of CritChance must be between 1 and 100.

###BlockChance : float
The variable BlockChance of the type float is used to determine the natural BlockChance value of a character, which is later used to calculate damage taken.
The value of BlockChance must be between 1 and 100.

###Luck : float
The variable Luck of the type float is used to determine the natural Luck value of a character, which is later used to calculate turn order.
The value of Luck must be between 1 and 100.

###Initiative : int
The variable Initiative of the type int is used to determine the natural Initiative value of a character, which is later used to calculate turn order.
The value of Initiative must be between 1 and 100.

###MaxItems : int
The variable MaxItems of the type int is used to determine the MaxItems value of a character, which is later used to determine how many items a character can carry.
The value of MaxItems must not be bellow 0.

###GEIL : float
The variable GEIL of the type int is used to determine the amount of GEIL a character currently owns, which is later used to determine how much a character can buy in town.
The value of GEIL must not be bellow 0.

###Armor : Item
The variable Armor of the type Item is used to determine if or in case there is one what Armor a character currently has equipped, which is later used to calculate damage taken.
The value of Armor can be either 0 or 1.

###Weapon : Item
The variable Weapon of the type Item is used to determine if or in case there is one what Weapon a character currently has equipped, which is later used to calculate damage dealt.
The value of Weapon can be either 0 or 1.

###Items : ArrayList
Items is an Arraylist which holds all items the character carries.
The number of different items that are contained in Items must not exceed the value of MaxItem.

##Methode

###addItem : Item.item
The Method addItem adds items to the arrraylist Items.

###removeItem : Item.item
The Method removeItem removes items to the arrraylist Items.

###setArmor : Item.Armor
The Method setArmor assigns a specific armorto the Variable Armor.

###setWeapon : Item.Weapon
The Method setWeapon assigns a specific weapon to the Variable Weapon.

###setMaxLife : MaxLife
The Method setMaxLife assigns a specific value to the Variable MaxLife.