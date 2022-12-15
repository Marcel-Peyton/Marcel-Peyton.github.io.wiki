**Predicting who wins in League Of Legends**

League of Legends is a popular competitive multiplayer game that pits two teams of 5 against each other with the objective being to destroy the others nexus. The game has over a 100 playable characters with each and millions of players there’s a lot to consider when determining who will win. Using the Riot API, I am going to predict who will win.

Like I said I will using the riot API. I got a database of 10,000 games with 100,000 players. The Riot API allows you to get alot of information on each of the players. Besides seeing the who won and who lost, there are over 100 other features. We are going to decision tree to see which ones are most important. To those who are experienced with the game, it is possible to guess the most important features. But first let's see how to get all this data.


![image](https://user-images.githubusercontent.com/112825860/207808070-d106c4a4-e3d7-43eb-86b3-51c7e6308aeb.png)

Here I am using the riotwatcher API to get information. We need a riot key (gotten from signing up on the website) and we need a ton of game ids. I got 10,000 of them from a database. The Riot API allows for 100 requests every 2 minutes so we have to delay a requests. This took multiple days but eventually we got all the data for the 10k games.

We still don't have all the information possible. Individual players have ranks and to get that I used more requests from the Riot API. After around 23k requests I chose to stop as it already took over 5 days due to errors. To add onto the 100 features, I added win-ratio, wins and losses on the account, and the rank the account is at.
![image](https://user-images.githubusercontent.com/112825860/207808787-5bcfa0df-788c-4982-bb2c-df1c99aa37de.png)
