To return to the Airport Feature hub page *[click here.](Airport-Feature)*

## Description of Feature

Giving each worker a classification as they move into the city they are unemployed in a 3d vector. When industrial, airport, or commercial needs workers it will assign unemployed workers to that cell.  

## Purpose of Feature

To be able to keep track of the unemployment of people who are killed or unemployed in the event of a plane crash. 

## Data Storage and Interaction

The data is stored in a 3 dimensional vector which is stored inside of the cells of the residential portion of the region map. There is a third vector which holds employment status for all residents of that cell. 


## Functions Used in the Code

In residential we included an assigned jobs function which receives the number of employees to be assigned and the zone they will be assigned to. Also, has functions that depend on it like unemployment functions which makes unemployed workers if the plane crash lands on their region.