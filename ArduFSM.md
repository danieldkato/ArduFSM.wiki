###OVERVIEW
ArduFSM is a framework for running behavioral protocols on an Arduino microcontroller using a [finite-state machine](https://en.wikipedia.org/wiki/Finite-state_machine) architecture. The code for ArduFSM is encapsulated in a git repository available at:

https://github.com/cxrodgers/ArduFSM.git

ArduFSM is used for running a number of distinct behavioral protocols. For all protocols, ArduFSM consists of separate desktop-side and Arduino-side programs that communicate with each other via a serial port connection.

The **_desktop-side_** code is responsible for setting trial parameters, sending trial parameters to the Arduino over a serial port connection, granting the Arduino permission to initiate trials, and listening for acknowledgement messages and trial results transmitted back from the Arduino. 

The **_Arduino-side_** code is responsible for listening for trial parameters from the desktop program, waiting for permission from the desktop to initiate trials, controlling trial-related hardware to execute trials, recording responses from the subject and transmitting trial results back to the desktop-side program, and advancing the state of a finite state machine program running on the Ardunio.  

###PROGRAM STRUCTURE
The code for ArduFSM is contained in a repository available on [github](https://github.com/cxrodgers/ArduFSM.git). The contents of the repository can be divided into three different types: 
 1. Protocol-independent, desktop-side Python scripts 
 2. Protocol-independent, Arduino-side C++ libraries 
 3. Protocol-specific directories


####1) Protocol-independent desktop-side Python scripts
ArduFSM includes a number of Python modules and scripts used across all protocols. These include things like:

* `chat.py`, a module that defines classes for managing and logging communications between a desktop computer and an Arduino
* `Scheduler.py`, code for deciding the parameters of upcoming trials
* `TrialSpeak.py`, code for generating commands to send to the Arduino


####2) Protocol-independent Arduino-side C++ libraries
One top-level directory, `library`, contains C++ libraries for use in the Arduino-side code across different behavioral protocols. These include:

* `TimedState`, which defines classes used to control the Arduino's behavior during certain task epochs
* `chat`, which defines functions used to communicate between the Arduino and the desktop-side program
* `mpr121`, which defines functions for reading input from a capacitative touch sensor.


####3) Protocol directories
The remaining directories each correspond to a single protocol. These are things like `TwoChoice`, `PassiveDetect`, `MultiSens`, etc. Each such directory contains files specific to an individual protocol; these include the scripts actually run by the user at the time of the experiment. Each protocol directory should include at least four main files: 
 
* `main.py`, the main desktop-side program to be executed at the time of the experiment
* `protocol.ino`, (where `protocol` stands in for a protocol name), the main sketch running on the Arduino
* `States.h` and `States.cpp`, source code files defining state-dependent operations for the current protocol
* `hwconstants.h`, a header file defining pin numbers, etc., for particular behavior rigs
 
At the heart of the main `protocol.ino` sketch is a `switch case` statement nested within Arduino's main `loop` function. The `switch case` statement evaluates a variable called `current_state`, and, for any given value, executes a particular block of code (much like an `if` statement). 

Importantly, the code within each `case` should be something that can execute quickly, i.e. on a millisecond time scale, so that each pass of `loop` can complete as quickly as possible; this allows the program to regularly perform certain actions, like checking for licks, at a very high frequency. This means making sparing use of the `delay` command, which stops the Arduino from doing anything else for the duration of the delay period.

