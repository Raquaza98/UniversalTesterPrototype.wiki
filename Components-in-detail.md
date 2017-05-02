# Main Frame

<iframe src="https://docs.google.com/presentation/d/1n1LFw5N0PXMkFqzxdLoYWOvdgzyyfzCPZ-QJRvN7yvo/embed?start=false&loop=false&delayms=3000" frameborder="0" width="960" height="569" allowfullscreen="true" mozallowfullscreen="true" webkitallowfullscreen="true"></iframe>

## Function

It holds the components that allows to start the listener and the reporter and to oversee eventual errors.

### Visual elements

* A text area where errors will be transmitted to the user where possible (with minimal tips about it and the solution for the problem)
* A selection file button for allowing the end user to select the proper file to test
* A spinner to further specify the amount of time of the test
* A start test button
* A combobox to select the log file to view
* A start report button
* A progress bar for the tests that will only show up when a test starts

### Code elements

* Checks for inputs for the various functions
* Selected file conversion functions (path, name, process name)
* Master log file check and eventual creation

# Listener

## Function

This is the core of the entire project, it allows to create a log file with infos on the program and system and a flow of infos about memory and cpu usage

### Code Elements

* It starts the selected program
* It uses SIGAR API to check on the system infos
* It converts memory checks in MB
* CPU is in percentuals
* When the time limit runs out it notifies the timer and the main frame to save the infos of the test


# Reporter

## Function

After selecting the desired file to view, this part of the program will visualize the test's results, as in a graph for both CPU and RAM usage

### Visual elements
* 2 canvas for the graphs
* 2 labels for the time of the test and for the RAM memory in that system

### Code elements
* Whenever something about the frame changes, it re creates the graphs
* The function to create the graph is unique, via arguments it can enhance the graph
