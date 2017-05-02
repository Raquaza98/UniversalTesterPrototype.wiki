# Main Frame

## Function

It holds the components that allows to start the listener and the reporter and to oversee eventual errors.

![MainFrameComponents](https://github.com/Raquaza98/UniversalTesterPrototype/blob/Wiki/Wiki%20resources/base%20components.png)

### Visual elements

1. File menu where you can access the settings menu
2. Help menu where you can get redirected to the tutorial or this wiki
3. Selection file button, will open a file chooser
4. Log text area, inside of it the program will report commands done or errors if it encounters any (with minimal tips about it and the solution for the problem)
5. Spinner for test time, below 30 seconds the program will not start
6. Label for the selected program's name
7. Start test button, if some parameters are missing the test will not start
8. After the test, new files will show up in the combo box available to be selected
9. Start reporter button
10. Hidden progress bar for test execution

# Settings menu

## Function

Allows the user to change some settings of the program's behaviour; by default it won't connect to a DB and files will be saved on the folder where the .java is

![SettingsMenuComponents](https://github.com/Raquaza98/UniversalTesterPrototype/blob/Wiki/Wiki%20resources/setting%20base%20components.png)

### Visual elements

1. Text Field for the name of the program logs; by default it is set to UTProgramLogs.txt
2. Checkbox for the DB connection; by default it is set to false
3. Combobox for selecting the DB type; 4 available types: MySql, DB2, Oracle, Sybase
4. Text Field for DB IP input
5. Text Field for DB Port input
6. Text Field for DB Username input
7. Text Field for DB Password input
8. Text Field for output files 
9. Save and exit settings; only this button will save any changes made in this menu

# Listener

## Function

This is the core of the entire project, it allows to create a log file with infos on the program and system and a flow of infos about memory and cpu usage, doesn't have a GUI

### Code Elements

* It starts the previously selected program
* It uses SIGAR API to check on the system infos
* It converts memory checks in MB
* CPU is in percentuals
* When the time limit runs out it notifies the timer and the main frame to save the infos of the test


# Reporter

## Function

After selecting the desired file to view, this part of the program will visualize the test's results, as in a graph for both CPU and RAM usage

![ReporterComponents](https://github.com/Raquaza98/UniversalTesterPrototype/blob/Wiki/Wiki%20resources/reporter%20base%20components.png)

### Visual elements

1. Button for swapping the graph from total to program's, each graph has it
2. Button for reloading the graph, each graph has it
3. Text Area where additional infos will be shown
4. Graph area, left for RAM usage, right for CPU usage
