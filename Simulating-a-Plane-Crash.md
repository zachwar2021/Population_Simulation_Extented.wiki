To return to the Airport Feature hub page *[click here.](Airport-Feature)*

## Description of Feature

It uses pollutions findvalue function to find the initial pollution value of the tile that the plane has crashed on. The function then adds two to the value, representing the crash pollution. Then it sets that tile to the new pollution value, and calls the spread pollution function at that co-ordinate to spread the pollution to nearby tiles.

## Purpose of Feature

Produces pollution wherever it is needed in the region map.

## Data Storage and Interaction

Unlike the other components, due to the character storage limitations involved in the required output for pollution, we need our final region map in the form of a 2D vector of string, instead of chars. Also a class constructor is utilized to complete the tasks in main().


## Functions Used in the Code

The crashPollution function pollutes where the airplane crashes. This function takes two integer values representing the coordinates of the plane crash.  To pollute the airport, it takes the airportPollution function. This function uses nested loops to set the airport tiles each to the correct pollution value. It then uses a second nested loop to spread the pollution appropriately by calling the spreadPollution function for each tile of the airport.