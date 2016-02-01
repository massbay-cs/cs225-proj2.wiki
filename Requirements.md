# Functionality

* Answer receiver: checks answers provided by user
* Matrix of the puzzle: stores answers and other relevant state information
* Only needs to offer one puzzle
* Click squares to cycle between states: unknown, incorrect, correct
* Fourth state: implicitly incorrect because correct answer has already been chosen for column/row
* Button to reset incorrect states to unknown
* Button to check answer

# Usability

* GUI - Matrix visualization
* Should be usable by someone familiar with the game
* No instructions included
* Intuitive controls

# Reliability

* Liberal exception handling

# Performance

* Run in real-time on typical desktop PC without significant resource usage
* Must not hang on user input

# Support

* Use interfaces for most types so multiple people can work on implementations simultaneously
* Easily extensible to offer multiple puzzles

# Miscellaneous

* JavaFX for GUI
* Minimum Java version: 8
* Can't be headless Java installation
* Support OpenJDK and Oracle JVM