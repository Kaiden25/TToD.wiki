#Player

##Description


##Variable
    `public int TimesCleared;`

    ///Value Between 0-100
    `public int Charisma;`

    ///Current Floor in Dungeon
    `public int FloorCount;`


##Methode

    `public static Player getOurInstance() {`
        `if(ourInstance == null){`
        `ourInstance = new Player();`
    `}`
