To return to the Airport Feature hub page *[click here.](Airport-Feature)*

## Description of Feature

After the total work force reaches a population of 10 and the largest industrial cell is greater than or equal to 2, the airport is under construction between 3-5 timesteps determined randomly. If there is no available workers to continue the construction of the airport, then the construction halts.  

## Purpose of Feature

It will construct the airport to bring in goods and people to increase population and income for the city.  

## Data Storage and Interaction

The airport has private variables mostly private integers and one 2d vector for the region map. Then, each function has the 2d vector as a parameter then edits and returns it. 


## Functions Used in the Code

Allocation of the airport is appending under-construction to the top right of the map. It will go from right bound of last region map and searches from left to right then top to bottom to find power plant or power line. Once it finds them, it takes the closes airport cell and subtracts it from the power/road position and builds along the x axis and then the y axis until it reaches airport.