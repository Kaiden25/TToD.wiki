#Character

##Description


##Variable

    /**The Character Name*/
###Name : String

    /** The Characters current Life */
###Life : float

    /** The max Character Life
     * Min Value = 1 */
###MaxLife : float

    /**T he Character Defense
     * Value between 1-100*/
###Defense : float

    /** The Character Attack
     * Value between 1-100*/
###Attack : float

    /** The Character Inteligence
     * Value between 1-100*/
###Inteligence : float

    /** The Character Critical Hit Chance
     * Value between 1-100*/
###CritChance : float

    /** The Character Blocking Chance
     * Value between 1-100*/
###BlockChance : float

    /** The Character Luck Value
     * Value between 1-100*/
###Luck : float

    /** The Character Speed
     * Value between 1-100*/
###Initiative : int

    /** The Characters maximum of Items
     * Min Value = 0*/
###MaxItems : int

     /** The Money of the Character
     * Min Value = 0*/
###GEIL : float

    /** The current Armor of the Character */
###Armor : Item

    /** The current Weapon of the Character */
###Weapon : Item

    /** The current Items the character has
     * Can't be higher than MaxItems*/
###Items : ArrayList



##Methode

    /** Savely adds item to character
     * returns false if item wasn't addable */
###addItem : Item.item

    /** Savely removes an item from the Character
     * returns false if the item wasn't removable */
###removeItem : Item.item

    /** Savely sets Armor of the Character
     * returns false if adding wasn't possible */
###setArmor : Item.Armor

    /** Savely sets the Weapon of the Character
     * returns false if adding wasn't possible */
###setWeapon : Item.Weapon

    /** Savely sets MaxLife */
###setMaxLife : MaxLife
