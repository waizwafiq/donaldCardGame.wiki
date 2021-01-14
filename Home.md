# Project: The Donald Card Game

## A.	Problem Statement 

You are required to develop a program that would be able to play the game. The program should be able to be played with multiplayer without the internet. 

**i)	Basic Requirement**<br>
        The program should support multiplayers. By default, there should be 4 players who would be forming two teams each with 2 people. The program should be able to calculate the score of each player and define the winning point correctly. The game should also follow the rules stated below.



**ii)	 Game rules**<br>
          There is a card deck with 52 cards, each card with a different Rank or Color. The value of the card is compared by the color then only by the rank value. However, there is one more rule for this, for example if the first player played card BLUE 4, then all the following players should play BLUE card also if they have a BLUE card on their hand. If they don’t have BLUE card, they can play any other color card, but the other card would be considered as having lowest value unless it is a “donald” card which is called at the beginning if and only if the player who called for the donald have played the card already. To have a better understanding, can refer to the output in the output section. Then after the player has won a round of game, the next round would be starting from the player who won the round.


**Default Card Priority**<br>
**Rank value : 1 < 2 < 3 < 4 < 5 < 6 < 7 < 8 < 9 < 10 < A < B < C**<br>
**Color value : GREEN < BLUE < YELLOW < RED**<br>


At the beginning, after the cards are assigned equally and randomly to the players, they should start to call for donald (number of donald + donald value)to decide the winning criteria. Call for donald means they should bid to change the priority of the color value and also the winning criteria. For example, if I call for 3 RED, then my team would need to win 9 (6 + 3) pairs of cards to win the game while the other team only needs 4 (7 - 3) pairs of cards to win the game. Besides, if 3 RED is called then it means the RED card would be bigger than any other color card without considering their rank. Same goes to other donald values except for NO DONALD which means the game will follow the default card priority.

**Donald Priority**<br>
**Number of donald : 1 < 2 < 3 < 4 < 5 < 6**<br>
**Donald value : GREEN < BLUE < YELLOW < RED < NO DONALD**
<br><br>
**Winning Criteria**<br>
**Team who called for donald: 6 + number of donald**<br>
**Another team: 8 - (number of donald)**<br>


## B.	Additional Challenge
1)	Make some different game modes such as player vs computer.<br>
2)	Deploy a GUI (Graphic User Interface) for it.<br>
3)	Feel free to add in any other card games into it.<br>
4)	Maybe can make use of the Exception class to handle the input of users.<br>For example, catch the InputMisMatchException for the field where the user should enter an integer but he/she gave it a float value.<br>
5)	Any other features that you could think of.
