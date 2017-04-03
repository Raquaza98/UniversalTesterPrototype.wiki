## Function

This is the core of the entire project, it allows to create a log file with infos on the program and system and a flow of infos about memory and cpu usage

### Code Elements

* It starts the selected program
* It uses SIGAR API to check on the system infos
* It converts memory checks in MB
* CPU is in percentuals
* When the time limit runs out it notifies the timer and the main frame to save the infos of the test
