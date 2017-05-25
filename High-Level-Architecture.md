# Introduction

This page is the result of the design phase, where will be explained how the program should work

The program will be divided in 3 main blocks

## 1st block

The first block is responsible for total user interaction, meaning the user can select the file and change settings; it should also tip the user about some solutions for execution errors.  
After the user decides which program to test and for how much time, the execution will be passed down to the 2nd block.  
When the test ends this block will regain focus.  
From this block the user can then access the 3rd block given the file name of the test to see the results of it.

## 2nd block 

After receiving the data from the 1st block, this block should start the program and wait for it to start; after it starts the program shall gather system information about RAM and CPU every second and save it on a file.  
At the end of the test, all the data about the system usage when the program is active should be in that file and focus is given to the 1st block

## 3rd block

When this block is called, given the right file name, it will read the file that has information about the test (system RAM and CPU usage) and it shall convert the data in graphs that the user can easily read.  
It will also give additional information of the test such as average usage of RAM and CPU to the user.

![Visualization of the blocks](https://github.com/Raquaza98/UniversalTesterPrototype/blob/Wiki/Wiki%20resources/High%20arch%20draw.png)