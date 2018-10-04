# Lab - 2: 
# Task 1: Design Tic Tac Toe game using angularjs.
# Task 2: Design Youtube search using angularjs.

** Name:** Murali Krishna Sai Chukka.

**Class Id:** 05

**Partner Name:** Venkatesh Ponduri.

**Partner Class Id:** 23

## Objective :  

## Task -1 : (Murali krishna sai Chukka)

To design Tic Tac Toe game using angularjs.

## Task -2 : (Venkatesh Ponduri)

To design Youtube search using angularjs

## Approach : 

## Task -1 :

To design Tic Tac Toe we need 2 players. we created one human player and one ai player. When the human player plays the game then we check the whether anyone wins or draw. If no one wins or draws then the ai player will play. Both will play until anyone will win or draw.

## Task -2 :

To design the youtube search, we created a textbox(to enter the keyword to search) and button. when the user enters the keyword we are validating the keyword whether it is empty or not. If the keyword is empty then we are throwing an error else we are making API call to youtube and get the result. when the user clicks on any thumbnail then we are playing that video.

## Modules List : 

## Task -1 :

1. Tic tac toe game.

## Task -2 :

1. Youtube search.

 
## Demo : 

https://www.youtube.com/watch?v=-ZawEDcgmAY&t=1s

## Source code : 

https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/tree/master/Lab_2

## Screenshots :

### Task 1 : 

**1. Homepage** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/tic-1.PNG "")

**2. Human won** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/tic-2.PNG "")

**3. Draw** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/tic-3.PNG "")

**4. AI won** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/tic-4.PNG "")

### Task 2 :

**1. HomePage** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/y-1.PNG "") 

**2. After search results** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/y-2.PNG "") 

**3. Playing the selected video** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/y-3.PNG "") 

**4. Validation error** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/y-4.PNG "") 

### Mobile page : 

### Task 1 : 

**1. Homepage** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/tic-m-1.PNG "")

**2. Human won** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/tic-m-2.PNG "")

**3. Draw** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/tic-m-3.PNG "")

**4. AI won** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/tic-m-4.PNG "")

### Task 2 :

**1. HomePage** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/y-m-1.PNG "") 

**2. After search results** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/y-m-2.PNG "") 

**3. Playing the selected video** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/y-m-3.PNG "") 

**4. Validation error** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/y-m-4.PNG "") 

## Code Explanation : 

### Task 1 : 

**1. Variables declaration:**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/t-code-1.PNG "")

In this, we created two player huPlayer(Human player) and aiPlayer(AI player). Board contains 9 number which is used to identify the user clicks. **$scope.win** contains all possible combinations for winning. **$scope.boardcopy** is used to push the selected numbers. This is used to check whether the game is draw or not. **$scope.winner** is used to show the winner message. **$scope.huPlayerCheck and $scope.aiPlayerCheck** are used to store the respective selected number to track the selected numbers of players.

**2. Init method:**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/t-code-2.PNG "")

In this method, we are initializing the variables. This method is also used to reset the board when the user clicks on the reset button.

**3. Checkbox method:**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/t-code-3.PNG "")

This method will call when the user clicks on any box in the tic tac toe. In this method, we are calling mark method to mark the selected box then we are checking whether the human player wins or the game is draw. If no one wins or game is not drawn then we are calling aiPlay method.

**4. mark Method**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/t-code-4.PNG "")

In mark method, we are passing player(who is playing), number(selected box number) and element(div element). In this method, first, we are marking the player symbol then pushing that number into $scope.boardcopy. After that, we are changing the style accordingly.    

**5. aiPlay Method**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/t-code-5.PNG "")

In this method, first, we are checking the remaining positions on the board then we are picking some random position. Then we are calling the mark method to mark that box. After that, we are checking the ai wins or draw.

**6. draw Method**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/t-code-6.PNG "")

In this draw method, we are checking the game is draw or not. In this, we are comparing the bordcopy array and board array lengths. if both are equal that implies there is no place to mark which means the game is draw.

**7. win Method**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/t-code-7.PNG "")

In this win method, we are taking two counts one for human and other for ai. We are iterating the wins array and checking the human or ai have the winning combination. Wins array is an array of win combination numbers. So each time when we are iterating the wins array we are again iterating the win combination array also and checking the human or ai has that sequence. If the count of human or ai is 3 that means anyone is having the winning combination sequence. Then we are checking counts and declare the winner.

**8. reset Method**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/t-code-8.PNG "")

In this reset method, we clearing the boxes and calling the init method to reinitialize the variables.


### Task 2 : 

**1. search Method:**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/y-code-1.PNG "")

In this method, First, we are checking whether the searchTerm is empty or not. If it is empty then we are showing error by changing the **$scope.showError = true**. Else we are making API request to youtube and then we are getting the response. Once we got the response then we are fetching the items from that response and assign them to $scope.results. This results variable will iterate in HTML using ng-repeat and display the results. 

**2. play Method:**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_2/documentation/y-code-2.PNG "")

This method will call when the user clicks on any thumbnail. In this method, we are taking the videoId and then we are concatenating that video id to the youtube URL and playing the video. Before playing the video we are setting the $scope.isVideo to true, this will display the iframe which contains youtube video player.   


 ***

<h2 align="center">Thank you</h2>

  
