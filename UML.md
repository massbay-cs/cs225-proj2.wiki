# Initial design

* Game (main class) - main method
* Cell (cell of the puzzle) - current state, correct state, change state
* Puzzle (contains the actual puzzle) - puzzle matrix, names, numbers, correct answer check, etc
* GUI Class (all the gui stuff is here)

# Current UML

Click to view full-size image.

[![UML](https://raw.githubusercontent.com/massbay-cs/cs225-proj2/master/UML.png)](https://raw.githubusercontent.com/massbay-cs/cs225-proj2/master/UML.png)

# To-do

* Should we use Cell class instead of separate arrays?
* Should the State enum provide methods to aid checking of state or correctness?
* Should Game be split into two classes: one for entry point (main), another for GUI?