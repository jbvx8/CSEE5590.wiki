# CSEE5590/CS490 APS  
## Programming for Web/Cloud/Mobile Applications  

### Lab Assignment 2  
### 3 AngularJS tasks
[Source code](https://github.com/jbvx8/CSEE5590/tree/master/Web/Lab2/Source) | [Screenshots](https://github.com/jbvx8/CSEE5590/tree/master/Web/Lab2/Documentation)
***

### Part 1: A YouTube app that allows users to search for and play videos from YouTube.

The simple one page app contains only a search bar and submit button:<br>
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab2/Documentation/Task1-1.jpg?raw=true)<br><br>

After the user enters a search term and presses the button, the video results (5) are dynamically displayed:<br>
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab2/Documentation/Task1-2.jpg?raw=true)<br><br>

The user has all the controls available to play the video in the page:<br>
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab2/Documentation/Task1-3.jpg?raw=true)<br><br>

The user can also make the video full screen:<br>
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab2/Documentation/Task1-4.jpg?raw=true)<br><br>

### Part 2: Create Tic Tac Toe game using AngularJS   
Tic Tac Toe game is traditional game with 3x3 board and two players, however player can change dimensions of the board by picking the size from drop down list. Available dimension are: 3x3, 4x4 and 5x5. Application will count number of wins for each player. Users can start new game by pressing “New Game” button. 
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab2/Documentation/DocsTask2/1.JPG?raw=true)  
Game continues until board is filled out or one of the players wins. If one of the players wins - alert will pop up saying that Player 1 or 2 won the game:  
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab2/Documentation/DocsTask2/3.JPG?raw=true)    
After clicking “OK” button in alert new game will start and score will be incremented:     
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab2/Documentation/DocsTask2/4.JPG?raw=true)     
In following example we can see that the was a draw and alert will pop up as well:   
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab2/Documentation/DocsTask2/5.JPG?raw=true)    
Example of 4x4 board:    
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab2/Documentation/DocsTask2/7.JPG?raw=true)  
Example of 5x5 board:    
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab2/Documentation/DocsTask2/9.JPG?raw=true)  
### Part 3: Use the Twitter API to get a user's friends list and display it with D3.js

This simple one page app contains a search bar and submit button:<br>
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab2/Documentation/Task3-1.jpg?raw=true)<br><br>

After the user enters a screen name and presses the button, the friends (10) are displayed in a tree:<br>
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab2/Documentation/Task3-2.jpg?raw=true)<br><br>

When one of the friend nodes is clicked, the API is called again and the friends appear in the tree:<br>
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab2/Documentation/Task3-3.jpg?raw=true)<br><br>

And this process can keep on going ...<br>
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab2/Documentation/Task3-4.jpg?raw=true)<br><br>

