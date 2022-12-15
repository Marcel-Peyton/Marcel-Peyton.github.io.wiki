**Predicting who wins in League Of Legends**

League of Legends is a popular competitive multiplayer game that pits two teams of 5 against each other with the objective being to destroy the others nexus. The game has over a 100 playable characters with each and millions of players there’s a lot to consider when determining who will win. Using the Riot API, I am going to predict who will win.

# Wrangling Data

Like I said I will using the riot API. I got a database of 10,000 games with 100,000 players. The Riot API allows you to get alot of information on each of the players. Besides seeing the who won and who lost, there are over 100 other features. We are going to decision tree to see which ones are most important. To those who are experienced with the game, it is possible to guess the most important features. But first let's see how to get all this data.


![image](https://user-images.githubusercontent.com/112825860/207808070-d106c4a4-e3d7-43eb-86b3-51c7e6308aeb.png)

Here I am using the riotwatcher API to get information. We need a riot key (gotten from signing up on the website) and we need a ton of game ids. I got 10,000 of them from a database. The Riot API allows for 100 requests every 2 minutes so we have to delay a requests. This took multiple days but eventually we got all the data for the 10k games.

We still don't have all the information possible. Individual players have ranks and to get that I used more requests from the Riot API. After around 23k requests I chose to stop as it already took over 5 days due to errors. To add onto the 100 features, I added win-ratio, wins and losses on the account, and the rank the account is at.
![image](https://user-images.githubusercontent.com/112825860/207808787-5bcfa0df-788c-4982-bb2c-df1c99aa37de.png)

# Data Management
![image](https://user-images.githubusercontent.com/112825860/207815523-990355f6-8d35-47af-803d-f861bb2992dc.png)

Before we start to put all the features inside the a decision tree , we have to first remove useless features. There's alot of features and a few we don't need. There's some redundant win features such as taking down the nexus which would make it clear who won much like the win binary flag. Other features are also redundant such as turret takedown vs turret kills vs team turret takedowns. To get a good decision tree is very important to clean up these features. Right now is fine, we will continue to make the tree. 

### First Decision Tree
![image](https://user-images.githubusercontent.com/112825860/207816567-eb834b4c-ab03-4ac5-bea3-182169839661.png)
![image](https://user-images.githubusercontent.com/112825860/207816875-f547177e-59fc-4075-b304-8423aaefdd55.png)

![image](https://user-images.githubusercontent.com/112825860/207816999-b1ffbd59-e205-436c-b57a-5703224d8510.png)
![image](https://user-images.githubusercontent.com/112825860/207817050-411b0e57-0519-4198-b750-b430f7cbc4b7.png)

We can see from these features the most important feature is turrets being destroyed. It happens up and down the decision tree with different values for the turrets being destroyed. For experienced League Of Legends players, Turrets must be destroyed in order to win the game so it becomes obvious who is winning based solely on who has more points. It is effectively like predicting who won a Basketball Game by showing the final score. That's why the prediction is so high at 93%. I think it fairer and more useful to remove turrets from the decision which is what I have done for the second decision tree

 ### Improved Decision Tree
Here's the features we removed everything else is the same as the first. 
![image](https://user-images.githubusercontent.com/112825860/207818197-a814c3d6-329e-4f08-8db4-9be9825612ed.png)

