## Purpose of Component

The purpose of the file-in component is to be able to open the correct initial region file, represented as a character-represented CSV file, and read that character information into a data structure so that simulation and value manipulation may take place and the region will be saved in a workable data structure form.

## How Data Was Stored

The character data read in from the CSV file is to be stored in the data structure of a 2D vector of chars. This initial region state, stored in the 2D vector of chars, will then be passed and manipulated by other simulation functions as the simulation commences. This initial region state is essential to grab so that we have a baseline for the city we are simulating, stored within the 2D vector. The 2D vectors were used so that our preferred iteration method of row-column indexing would be manageably utilitarian in our code writing.

## Functionality of Component

The functionality of the component lies in the use of file-in library functionality. The 2D vector of chars is created. Then, using filein commands, the CSV is iterated through (rows), grabbing characters and pushing them in a vector. That vector represents a row in our 2D vector. Once a row is iterated through, the vector is then pushed to the vector of vectors - thus creating a 2D vector with characters filling the rows and columns (x and y values). This 2D vector of chars is our initial region state, which is then passed into the simulation. 