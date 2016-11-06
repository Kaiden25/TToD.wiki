#Main

##Description


##Variable


##Methode

    `public static void main(String[] args) {`
        `CurrentGame = new Game();`
        `CurrentGame.startNewDefaultGame();`
        `seperator();`
        `writeline("Welcome to TTOD");`
        `seperator();`
        `namePlayer();`
        `seperator();`
        `writeline(new String[]{`
                `"Welcome to the Kingdom of Angelfall",`
                `"You are the mighty hero: " + Player.getOurInstance().Name,`
                `"Please save the village of Paladia from the evil Tower of Doom"`
        `});`
        `seperator();`
        `if(askQuestion("Do you wanna learn more?")){`
            `seperator();`
            `writeline(new String[]{`
                    `"The mighty wizard 'Goran the Lich' has spawned an 8 floor tower",`
                    `"at the gate to the little village Paladia. The people of Paladia",`
                    `"are scared, because the creatures of said tower are attacking them.",`
                    `"Because the Tower was so scary, they called it the 'TOWER OF DOOM'.",`
                    `"To help the people of Paladia you have to fight the boss of every",`
                    `"floor. Once the boss is beaten you can remove the seal and go on",`
                    `"to the next floor. We need you to remove all the seals. If you do",`
                    `"that, we can finally live in peace again."`
            `});`
        `}`
        `seperator();`
        `writeline(new String[] {`
                `"And so, the hero traveled to Paladia",`
                `"The adventure began..."`
        `});`
        `goToTown();`
    `}`