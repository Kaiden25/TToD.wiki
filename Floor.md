#Floor

##Description
This class holds all floor relevant information and the method's on how to handle floor-specific tasks.

##Variable

###FloorName : String
This variable holds Name which has been assigned to the corresponding Floor.

###PossibleEnemies : ArrayList<Enemy>
This variable holds a list of list of all enemy's on a specific floor


###Boss : Enemy 
This variables hold the information on what the floors boss is and what stats this boss has.

###FinishedBattles : int 
This variable tracks how many battles have been concluded on a specific floor.

###FloorNumber : int
This variable records the number of the floor the Player has ascended to.

###SealIsActivated : boolean
This variable checks if a floor-boss has been defeated and if not the floor above it can't be reached.

##Method

###nextCombat() : Combat
This method checks how many battles have been fought, if the floor-boss has to appear or if the next floor has to be unlocked.

###canLeave() : boolean
This method verifies if the Player is allowed to leave the tower before clearing a floor completely.