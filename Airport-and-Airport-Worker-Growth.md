To return to the Airport Feature hub page *[click here.](Airport-Feature)*

## Description of Feature

After the total work force reaches a population of 10 and the largest industrial cell is greater than or equal to 2, the airport is under construction between 3-5 timesteps determined randomly. If there is no available workers to continue the construction of the airport, then the construction halts.  

## Purpose of Feature

The purpose is to initialize and construct the airport according to the randomly determine timestep growth, then grow the airport worker population according to construction status and current worker population.  

## Data Storage and Interaction

The airport has private variables mostly private integers and one 2d vector for the region map. Then, each function has the 2d vector as a parameter then edits and returns it. 


## Functions Used in the Code

Once the total worker population and industrial cell population satisfied the requirements, the airport simulation is initialized and construction begins according to a random generated number between 3-5 inclusive. Each construction timestep, if available workers permits, the airport will receive one worker each iteration until it reaches the maximum number allowed for the airport which is determined by the number of timesteps that was randomly determined for construction x1.75 rounded down (this value is the worker coefficient).