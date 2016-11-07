#Game

##Description
This class holds all information regarding the Town and the method's concerning specific action the Player can take in the town.

##Variable

###Town : Town
This variable hold all information concerning Town.

###Dungeon : Dungeon
This variable hold all information concerning Dungeon.

##Method

    `/** Initializes everything needed to start a new game */`
    `public void startNewDefaultGame(){`
        `initializeDefaultPlayer();`
        `Dungeon.generateDefaultFloors();`
        `Town.generateDefaultTraders();`
    `}`

    `/** Initializes the Player */`
    `public void initializeDefaultPlayer(){`
        `Player.getOurInstance().FloorCount = 0;`
        `Player.getOurInstance().setMaxLife(1500);`
        `Player.getOurInstance().Attack = 60;`
        `Player.getOurInstance().Luck = new Random().nextInt(100);`
        `Player.getOurInstance().Charisma = new Random().nextInt(100);`
        `Player.getOurInstance().TimesCleared = 0;`
        `Player.getOurInstance().BlockChance = 60;`
        `Player.getOurInstance().CritChance = 60;`
        `Player.getOurInstance().Defense = 60;`
        `Player.getOurInstance().Initiative = new Random().nextInt(100);`
        `Player.getOurInstance().MaxItems = 20;`
        `Player.getOurInstance().GEIL = 0;`
        `Item cape = new Item();`
        `cape.Type = Types.ItemType.Armor;`
        `cape.Name = "Hero cape";`
        `cape.Value = 300;`
        `cape.Defense = 30;`
        `cape.MaxCount = 1;`
        `Player.getOurInstance().addItem(cape);`
        `Player.getOurInstance().setArmor(cape);`
        `Item stick = new Item();`
        `stick.Name = "Fancy stick of fancyness";`
        `stick.Type = Types.ItemType.Weapon;`
        `stick.Attack = 20;`
        `stick.Value = 50;`
        `stick.MaxCount = 1;`
        `Player.getOurInstance().addItem(stick);`
        `Player.getOurInstance().setWeapon(stick);`
    `}`