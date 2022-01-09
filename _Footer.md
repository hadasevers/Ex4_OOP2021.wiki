# _**The Pokemons Game:**_

The purpose of the Pokemon game, as already understood, is to be able to "eat" as many Pokemon as possible - and reach the highest grade,
within the limited time, and the amount of limited "move" actions.

## **Summary:**

To reach the goal, it is necessary to think of three main functions, which most influence the success of the game.
First function - the starting point of the agents in the game.
A function we will use only once for each stage, at the beginning of the game, in which we will initialize the starting position of each agent.
Second function - setting the next goal of each agent.
Every agent who reaches the goal set for him, must get a new goal - to perform another task, and to be able to eat another Pokemon.
Third function - the ability to determine when we will use the "move" action.
The "move" operation is the operation that updates the agents on their progress, and also updates the server on the new agents' locations.
Apparently this function should not have been used if we were not limited in the amount of "move" in the game. But because we are limited -it is necessary to use this action wisely.
In the way we use this action as little as possible, and on the other hand - that the agents' update does not "skip" over Pokemon - so apparently even if the agent reached it -
the Pokemon was not updated as the Pokemon we ate.

## **The Classes in our implementation:**

In order to realize all the functions, build the pygame, and operate the game, we used different classes.
Also in classes from previous assignments, and also new classes we added.
Graph and algorithm classes have not undergone any serious change but we have added Pokemon loading, agent loading and so on.
In the class of node we made no change, and in the class of button-for-stop button.
We built 2 more classes - a Pokemon class and an agents class.

When we entered into each of them the relevant data for the same variable-
In Pokemon's class - there is a type of Pokemon, its value, its position on the game board, and also - the source node and the target node of the side on which it is located.
In the agents' class - each agent has an agent number, his current location. The node of the source - where did it go, and the node of the destination - where do we want it to go.
In case the agent is right on a node - his target node is set to: -1.
In addition, each agent has a speed - a rate at which it progresses on each edge.
When each edge also has a different weight - which expresses the speed in this edge.
Each agent's speed of progress is perfected according to his speed, rib speed, and the amount of Pokemon (of course according to their value) that he ate.

## **How to implement the functions and algorithms:**

**The first function** - Start location: start_pos (num_of_agent)

The function gets the number of agents there are at the current game stage.
The function uses an help function - a function that returns a list of all the Pokemon that are in the graph arranged according to their value.
When the larger the Pokemon value, the Pokemon is located at the beginning of the list.
Once the function receives the list of Pokemon by values - it starts "filtering".
That is - it removes from the list all the Pokemon that are placed on the same edge and leaves only one Pokemon on the list - as the representative with the greatest value.
It also removes from the list the Pokemon whose source node is a target node of a larger-value Pokemon. So that the agent will reach him after the first Pokimon.
Finally - there is a loop that places each agent on the next Pokemon on the list. When they are placed in the order of value of the Pokemon.
That is, if the highest value Pokemon is on a edge that starts at node 2, then the first agent will be placed in a starting position at node 2.

**The second function** - defines the next target of an agent.

This function uses the Dijkstra's_algorithm.
Here too we will use the list of Pokemon that are in the graph.
At first, the function removes from the list all the Pokemon that have an agent on their way to them and very close to them.
This means that there is an agent whose source node is the same as the source node of the Pokemon and its target node is the same as the target node of the same Pokemon,
and in addition - the agent is in front of the Pokemon, ie on the way to eat it.
The function then goes through all the agents with the target = -1, meaning they have completed the mission and are ready for a new mission.
The loop has accumulated on all of these agents, and each agent searches for the Pokemon closest to him. Using the "short_path" function.
When she finds the same Pokemon, before she moves on to the next agent - it updates the agent's target to be the next node on the way to the same Pokemon - according to what we got in "short_path".
And deletes from the list of Pokemon the Pokemon that are on the same side or very close to the same Pokemon as we mentioned in the previous function.

**The third function** - determines when to call the action "move".

As we explained at the beginning this function is only necessary because of the limitation in the use of this operation.
We defined in the function two cases-
One case - if there is an agent who is really close to a Pokemon - whether he is on the node of the Pokemon's source or on the edge right near him -
we would like to make a "move" call according to the time it will take him to reach the Pokemon. In order not to miss any Pokemon - we made a loop that goes through all the agents and Pokemon -
finds the agent that is closest to any Pokemon, and according to the time it will take him to reach Pokemon - is called the "move" action. Rather we will wait with the help of "sleep" the necessary time until called to action.
The second case - is when there is no agent who is really close to any Pokemon. That is, the source and destination of the agents do not match a particular Pokemon.
So in this case - we'd like to skip straight to the next node - maybe it's a Pokemon source node.
Again - in order not to miss any Pokemon we will make a loop that goes through all the agents and finds the agent whose target vertex is closest to it -
so we want him to reach him and then we will do a new test if he is now on the original node of a Pokemon.
We will then wait for the time it will take for that agent to reach its target node, and call the action "move".
So on the one hand - we optimized the calls for action "move" according to our needs, precisely so as not to miss any Pokemon, and on the other hand - we did not call it beyond what is allowed.

## **The Game Screen:**

You can see in the pictures the two types of Pokemon-
Pokemon of the "up" type, and Pokemon of the "down" type.

When the first type of Pokemon is marked as an orange triangle pointing upwards.
That is, the Pokemon is on the edge whose source node number is lower than the target node number.
And the Pokemon of the second type - "down", marked as a triangle in a light blue color pointing downwards.
That is, the number of the source node of the edge on which the Pokemon is placed, is bigger than the number of the target node.


![Pictures from the game](https://github.com/hadasevers/Ex4_OOP2021/blob/main/wiki_image/%D7%A9%D7%A7%D7%95%D7%A4%D7%99%D7%AA1.JPG)
![](https://github.com/hadasevers/Ex4_OOP2021/blob/main/wiki_image/%D7%A9%D7%A7%D7%95%D7%A4%D7%99%D7%AA4.JPG)

## **The GamePlay:**

**Link to video:**
https://user-images.githubusercontent.com/93738177/148704423-69ebce02-abd7-4c71-98e2-7f0db7d9ff54.mp4
