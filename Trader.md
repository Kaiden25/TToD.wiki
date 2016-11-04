#Trader
##Description
The "Trader"-Class serves as a way for the player to sell and buy Items

##Variables
###Items : ArrayList<Item>
The items the trader owns.

From every item just one listed. (Means you can buy an unlimited ammount of an item, if the trader owns it)
###Type : Types.Trader
The trader type. (Blacksmith, etc.)
###GEIL : float
The total ammount of GEIL(Money) the trader has.

**CAN'T BE LESS THAN 0!**
###Name : String
The name of the trader.
###Charisma : int
Charisma is a Value between 1 and 100. Charisma is used to determin the sell-/buy-price of an item. 
##Methods
###buyItem(Item item)
###sellItem(Item item)
###getItemSellPrice(Item item)
###getItemBuyPrice(Item item)