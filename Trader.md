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
Charisma is a Value between 1 and 100. Charisma is used to determine the sell-/buy-price of an item. 
##Methods
###buyItem(Item item): Types.TradeResult
Adds the given Item to the player if he has enought money to aford it.
The Item will only be given to the player if the trader owns it.

The player looses GEIL in the hight of the sell buy price of the item.

**Returns:** The result of the trade (Successful, NotEnoughtMoney, etc.): 
###sellItem(Item item)
Removes given item from player if he owns it. Adds GEIL in the value of the item sell price to the player.

**IMPORTANT:** If the trader can't efford the item sell price, he'll give all his GEIL to the player.
###getItemSellPrice(Item item): float
**Returns:** The item sell price.
###getItemBuyPrice(Item item): float
**Returns:** The item buy price