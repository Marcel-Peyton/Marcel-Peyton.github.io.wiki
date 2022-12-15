**Determining who wins in League Of Legends**

by Marcel Peyton

League of Legends is a popular competitive multiplayer game that pits two teams of 5 against each other with the objective being to destroy the others nexus. The game has over a 100 playable characters with each and millions of players there’s a lot to consider when determining who will win. Using the Riot API, I am going to determine who has won a game based on their stats in the game. Here's the documentation I used: https://riot-watcher.readthedocs.io/en/latest/. The motivation behind this project is figuring out what is the most important part of being a winning player in League of legends. League of Legends is a team game with everyone chipping in to win. But in this project we will only look at what an individual player has done. The question is what traits will reveal the results of the game while only looking at one players stats. After knowing these traits, players can focus on them to win more games.

# Wrangling Data

Like I said I will using the riot API. I got a database of 10k games with 100k players. The Riot API allows you to get alot of information on each of the players. Besides seeing the who won and who lost, there are over 100 other features. We are going to decision tree to see which ones are most important. To those who are experienced with the game, it is possible to guess the most important features. But first let's see how to get all this data.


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

Let's see what the results are without information from the map. 

![image](https://user-images.githubusercontent.com/112825860/207818421-716ce8b5-e7c1-41f2-a80e-db66f18b4003.png)

Accuracy dropped by 13% down to 80% 

Despite League of Legends being a team game, this decision determines who wins individually. Without looking at turret takedowns, the most important feature is bounty level which is a measurement of how dominating the player is. Even before we removed turret takedowns, bounty level and gold earned was very important features to know whether someone won. 
![image](https://user-images.githubusercontent.com/112825860/207818604-a9fd1a16-3ecb-4d26-a1e4-ee38abe9286b.png)

![image](https://user-images.githubusercontent.com/112825860/207818938-8676eb14-7a3b-4ba5-987f-b2302a70fb38.png)

These decision trees are huge. We just looked at the first few depths of them and judging from that we can determine what are the most important things to look at to determine if someone won their game or not.  
# Exploration
Let's see more of the data we are working with and what type of players we have. 

![image](https://user-images.githubusercontent.com/112825860/207819523-3c934e2a-be11-43ba-b8b8-f8953d069f93.png)

We took a 28k sample of the data and as shown most players are in Bronze. League of Legends is a player vs player game and the enemy is often an obstacle to progressing towards a win. So eliminating enemy players is very valuable. Let's go into depth on getting kills vs win rate. 

![image](https://user-images.githubusercontent.com/112825860/207821440-f70c5fc8-ff25-43a8-9fbf-5a6b1277467d.png)

The graph above shows for the players who got the achievement as percentage of those players winning. The most impressive achievements offer high win-rates if achieved in a game. Let's place them next to rarity. 

![image](https://user-images.githubusercontent.com/112825860/207823108-280ea3d5-5d5f-4669-8743-b96944cb8f3f.png)

It is interesting to note Quadra, Penta, and Legendary kills boasts higher win rates the the predictions made in the decision tree. Despite being extremely rare, looking for these achievements is a good way to determine whether a player won or not. 

Here's the code to make those graphs:

![image](https://user-images.githubusercontent.com/112825860/207822486-81949fe1-6637-49d5-8718-1ce86a4e7570.png)

![image](https://user-images.githubusercontent.com/112825860/207822570-b2223221-a980-42b5-80a1-5a98b780987d.png)

![image](https://user-images.githubusercontent.com/112825860/207822623-da6ceaee-751c-410a-9a27-d2fe44d346a1.png)

![image](https://user-images.githubusercontent.com/112825860/207822680-bc8dc374-6143-4486-af8a-753e4edaad88.png)

![image](https://user-images.githubusercontent.com/112825860/207822781-ee61ef08-22a7-4b44-a629-873f4ea01adf.png)

![image](https://user-images.githubusercontent.com/112825860/207822850-ba9682e6-528e-429b-bb27-fe3da8999a89.png)


# Hypothesis testing

This should be simple with sklearn:

![image](https://user-images.githubusercontent.com/112825860/207824789-4e1c6474-91f6-4a86-a145-6683745b1250.png)

![image](https://user-images.githubusercontent.com/112825860/207825555-1388fa16-e7d0-4172-97a5-ecf42a872b24.png)

![image](https://user-images.githubusercontent.com/112825860/207828332-8b11ae4c-c973-4425-85f4-ba30b0e904d2.png)

![image](https://user-images.githubusercontent.com/112825860/207828604-efeec553-1608-4203-8cd7-7f308f6ad090.png)

# Is there a difference between High and Low Rank

We are going to run through the decision tree again expect we are going to do one only considering Gold and under and Platinum to Master. 
![image](https://user-images.githubusercontent.com/112825860/207838711-9ec9970b-ef3a-4563-8bd0-88c48b705a23.png)

### Iron to Gold 

![image](https://user-images.githubusercontent.com/112825860/207844406-49e83699-4edf-43fe-a735-bca6d0e77370.png)
![image](https://user-images.githubusercontent.com/112825860/207844461-902f33f9-9f0c-4693-a420-9d83af098323.png)


### Platinum to Masters

![image](https://user-images.githubusercontent.com/112825860/207844535-6aa97812-f3c5-4537-88f1-91acd0b01d90.png)
![image](https://user-images.githubusercontent.com/112825860/207844582-5dc24f91-ceec-4ef5-af82-7be8a0424f82.png)

### Discussion on Difference:
There are different traits being looked at for high rank and low rank. High rank has a lower amount of players and they are also playing the game differently than lower ranked players. In order to make sense of the features we need some understanding of the game. 

**The Top Features for Low Rank:**

Bounty Level

Damage Dealt To Buildings 

Assists - Deaths - Damage Dealt To Objectives  


**The Top Features for High Rank:**

Bounty Level

Assists - Damage Dealt To Objectives  

Deaths - Total Time Spent Dead - Damage Dealt To Buildings

  
The values and the things you can get away between the ranks is quite different. The decision tree takes different steps when predicting high rank players winning.

# Communication of Results

When is comes to determining if a player is a winner or not it is clear that turret takedowns are the most important. This makes a lot of sense because that is the only way to win a game of League of Legends without a surrender. When we get rid of that, the predictions get significantly worse by dropping 13%. League of Legends is a very complicated game for a computer to understand having countless of variables that can determine a winners and losers. I also went into Riot's API and how they have so much information available to all players. This information is so potent that op.gg (an extremely popular site which stores every single players stats and match history) is not only entirely reliant on this robust API but also directly supported by Riot. Most the data collection required days of waiting for results given an extremely large sample size of 10k games with 100k players. We also saw that rank is an important detail to decide which is most important feature.  

The most important detail we learned was the bounty level trait is the best way to determine whether someone will win. Stay alive and keeping your bounty high is the best way to win games as an individual person. 
