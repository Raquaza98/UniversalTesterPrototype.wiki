# Introduction

In this page I will showcase most internal components used in the program, mostly libraries, and what they were used for

## Language

I've used java on the version <> with also the use of the Swing library for the GUI

### Classes

I've used multiple native java functions mostly in the [MainFrame.java](https://github.com/Raquaza98/UniversalTesterPrototype/blob/master/src/MainFrame.java) file for control of format types or creation of saves

* java.sql.*

This library is responsible for sending sql commands to a DB

* java.awt.Desktop

This library was used to create the settings window and controlling its behaviour

* java.io.*

Library used to control IO flow

* java.net.*

Library for Url functions such as opening a web page, used to create the help button on the ? menu

* java.util.StringTokenizer

Library for using the StringTokenizer, an utility to divide strings in arrays, used to read the saved files

* java.swing.JFileChooser

Library for choosing the file to test

* java.text.SimpleDateFormat + java.util.Calendar

Functions to create a time stamp format for saving the start and end of the test

* java.util.logging.*

Libraries used to show error logs

* java.awt.*

Library used to graph improvements

## External Libraries

I've used the [Sigar API](https://github.com/hyperic/sigar) for the gathering of the computer info during the test; it was used in the [SystemListener.java](https://github.com/Raquaza98/UniversalTesterPrototype/blob/master/src/SystemListener.java) and without it the program won't work

### Classes

* org.hyperic.sigar.Cpu

This function can get cpu infos from the computer, specifically it can gather total, user, system, idle or combined usage percentage of the Cpu

* org.hyperic.sigar.CpuPerc

Does the same as before but outputs in a percentage format

* org.hyperic.sigar.Mem

This function can get RAM infos from the computer, but total RAM is outputted in MBs while the other functions are outputted as double

* org.hyperic.sigar.SigarException + org.hyperic.sigar.SigarPermissionDeniedException + org.hyperic.sigar.cmd.SigarCommandBase

Libraries that contain control functions for the above sigar functions
