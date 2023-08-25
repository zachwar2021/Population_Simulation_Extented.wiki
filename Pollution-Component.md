## Purpose of Component

The pollution component of this simulation actually has its actions take place AFTER all timesteps of the simulation have been conducted and we have a final iteration of the region map post-growth of industrial, commercial, and residential tiles.

The pollution function will take the final region map and spread pollution values across the region based on the conditional presences of industrial cells. This is made possible by casting the final out state region 2D vector of chars to a 2D vector of strings and then passing that region map off to the poulltion function to, well, pollute cells in the final region based on conditions given for the simualtion.

## How Data Was Stored

Unlike the other components, due to the character storage limitations involved in the required output for pollution, we need our final region map in the form of a 2D vector of string, instead of chars. Also a class constructor is utilized to complete the tasks in main().

## Functionality of componenet

Functionality is taken care of by a main simulation of pollution function (pollute) which has project-specific conditions within it that affect how the pollution is spread to the cells. This function has a few helper functions involved. findValue and setPollution are used to initiate the spreadPollution function, which is then called in pollute() to simulate that pollution growth rate based on conditions returned in that function.