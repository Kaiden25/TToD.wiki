#Item

##Description
This class is used to determine which variables are used to define items.

##Variable

###Name : String
The String Name is used to define the names of all items.

###Healing : float
The variable Healing of the type float is used to determine the Healing value of an item, which is later used to calculate Health regained. The value of Healing must be between 1 and 100.

###Defence : float
The variable Defence of the type float is used to determine the defence value of an item, which is later used to calculate damage taken. The value of Defence must be between 1 and 100.

###Attack : float
The variable Attack of the type float is used to determine the attack value of an item, which is later used to calculate damage dealt. The value of Attack must be between 1 and 100.

###MaxCount : int
This variable of type int determines how many of a single item a Player is allowed to posses at any given time.

###Type : Types.ItemType
This variable determines which type the item belongs to.

###Value : float
This variable determines the value an item has during trade.

###IsCombatItem : boolean
This variable is used to check if an item is allowed to be used in combat.