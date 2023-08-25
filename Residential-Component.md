## Purpose of Component

The residential component is a conditional check-update component of the growth simulation that occurs in the region throughout the timesteps - centered around residential-type cells, workers, and growth of those. This component assesses residential cells and surroundings for conditions appropriate for growth of that cell. The altered region state post-simulated residential growth is received and outputs the new changed state after residential has finished its simulation, so that it may be passed along in the simulation to Commercial so that its associated, updated/growth-simulated worker values can be utilized for conditions in the Commercial functionality.

## How Data Was Stored

Data was stored and manipulated in a 2D vectors of characters, the same structure the data from the CSV file was read-into and stored in for simulation to take place and the region map to be updated and passed across functionality.

## Functionality of Component

Firstly, data (aka the representative characters) is iterated through using row-column index searching and applying our conditions for residential growth to the growth that may occur in a zone during a timestep, and updating the affected tiles and values accordingly.

**SOME FUNCTIONS NEEDED TO INTITALIZE AND PERFORM THE FUNCTIONALITY INCLUDE:**

- A function that checks the adjacent cells to a residential cell for a population of workers and increments a counting variable (depending on the conditions in place) and returns it. This is known as: adjPop().

- A function that checks if there are any adjacent power cells and returns true if the there is an adjacent power cell to that index residential cell. This is known as isAdjPower().

These two functions serve as helper in functions in the great simulation() function for residential.

- The simulation function of the residential component takes in the current-state region map (2D vector of chars), iterates through the 2D vector while checking for conditions for growth. Once those conditional statements are assessed, a return value of a COUNT of the cells that have been updated (met conditions for growth). This value of cells grown is equivalent to the growth of workers added by the residential spaces in the time step. This return back to main so that it may be passed calculated into the current region's available and total workers and pass those important values off to the next functionality in the simuation loops - Commercial

Link to Commercial here: [Commercial](Commercial-Component)