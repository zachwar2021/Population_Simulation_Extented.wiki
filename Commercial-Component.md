## Purpose of Component

The purpose of the Commercial component is to control the growth of the commercial zone biased off of how many workers and goods are available. It also holds the simulation function which first checks if there is one or more available workers and 1 or more available goods, if that is true it goes threw a couple of checks and increases the highest populated cell first.

## How Data Was Stored

The data is passed into the constructor and/or set functions which is in a 2d vector, boolean, or integer. This data is them manipulated and accessed across the class and accessed outside the class through get functions. Most of the functions pass a data type back to where it was called like simulation passes the finished 2d vector, this is for easier access of other functions in the next time step.

## Functionality of Component

The important functions are simulation, numAdj, nextCell, and findCommercialZone. The simulation function is the main function that takes all the data and does tests to see what can increase or not increase. The highest population is increased first then its based off of cells x and y value. The numAdj function finds the amount of cells around a given coordnate that equal a char passed into the function, also these cells have to be within bounds found by nextCell. The nextCell function finds the 1 by 1 square cells that are industrial cells for a given coordinate. findCommercialZone fuction is like that name says it finds the first commercial cell and counts how wide and tall it is.