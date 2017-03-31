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