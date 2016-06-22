##OVERVIEW
ArduFSM is a framework for running behavioral protocols on an Arduino microcontroller using a [finite-state machine](https://en.wikipedia.org/wiki/Finite-state_machine) architecture. The code for ArduFSM is encapsulated in a git repository available at:

https://github.com/cxrodgers/ArduFSM.git

ArduFSM is used for running a number of distinct behavioral protocols. For all protocols, ArduFSM consists of separate desktop-side and Arduino-side programs that communicate with each other via a serial port connection.

The **_desktop-side_** code is responsible for setting trial parameters, sending trial parameters to the Arduino over a serial port connection, granting the Arduino permission to initiate trials, and listening for acknowledgement messages and trial results transmitted back from the Arduino. 

The **_Arduino-side_** code is responsible for listening for trial parameters from the desktop program, waiting for permission from the desktop to initiate trials, controlling trial-related hardware to execute trials, recording responses from the subject and transmitting trial results back to the desktop-side program, and advancing the state of a finite state machine program running on the Ardunio.  

##PROGRAM STRUCTURE
The code for ArduFSM is contained in a repository available on [github](https://github.com/cxrodgers/ArduFSM.git). The contents of the repository can be divided into three different types: 
 1. Protocol-independent, desktop-side Python scripts 
 2. Protocol-independent, Arduino-side C++ libraries 
 3. Protocol-specific directories

###1) Protocol-independent desktop-side Python scripts
ArduFSM includes a number of Python modules and scripts used across all protocols. These include things like:

 * `chat.py`, a module that defines classes for managing and logging communications between a desktop computer and an Arduino
 * `Scheduler.py`, code for deciding the parameters of upcoming trials
 * `TrialSpeak.py`, code for generating commands to send to the Arduino

###2) Protocol-independent Arduino-side C++ libraries
One top-level directory, `library`, contains C++ libraries for use in the Arduino-side code across different behavioral protocols. These include:

 * `TimedState`, which defines classes used to control the Arduino's behavior during certain task epochs
 * `chat`, which defines functions used to communicate between the Arduino and the desktop-side program
 * `mpr121`, which defines functions for reading input from a capacitative touch sensor.

###3) Protocol directories
The remaining directories contain files specific to individual protocols. These are things like `TwoChoice`, `PassiveDetect`, `MultiSens`, etc. These directories contain the programs that are actually called by the user when executing the experiment. Each protocol directory should include at least four main files: 
 
 * `main.py`, the main desktop-side program to be executed at the time of the experiment
 * `protocol.ino`, (where `protocol` stands in for a protocol name), the main sketch running on the Arduino
 * `States.h` and `States.cpp`, source code files defining state-dependent operations for the current protocol
 * `hwconstants.h`, a header file defining pin numbers, etc., for particular behavior rigs
 
At the heart of the main `protocol.ino` sketch for any given protocol is a `switch case` statement nested within Arduino's main `loop` function. The `switch case` statement evaluates a variable called `current_state`, and, for any given value, executes a particular block of code (much like an `if` statement). 

Importantly, the code within each `case` should be something that can execute quickly, i.e. on a millisecond time scale, so that each pass of `loop` can complete as quickly as possible; this allows the program to regularly perform certain actions, like checking for licks, at a very high frequency. This means making sparing use of the `delay` command, which stops the Arduino from doing anything else for the duration of the delay period.

To illustrate in more detail how this works, let's go through how a typical trial in the TwoChoice protocol might be executed. The code is available at:

https://github.com/cxrodgers/ArduFSM/tree/master/TwoChoice

###Step-by-step description of how ArduFSM TwoChoice protocol works

At the beginning of every trial, the variable `current_state` is initialized to `WAIT_TO_START_TRIAL`, and `flag_start_trial` is intialized to `false`.    

The sketch starts its pass of `loop`, which begins by getting the current time. There follows a series of static declarations - ignore these for now. The variable `next_state` is by default set equal to `current_state`. 

####Comminucate with the computer
`loop` then calls a function called `communications`, defined in chat.h and chat.cpp in ArduFSM/libraries, to receive any new input from the computer and take appropriate action. Notably, `communications` doesn't actually return any messages it receives in the normal, "formal" way (e.g., the way a function like `int sum(int x, int y)` would return an `int`), so much of how the Arduino responds to serial input is dictated by code either within or called by `communications` itself. Thus, it's worth examining in some detail how `communications` works.  

`communications` parses input from the serial port into three `char` arrays, namely, a command and two arguments. The command can either be `"ACT"` or `"SET"`. If the command is `"ACT"`, then the first argument is some function abbreviation that maps on to a function (like giving a reward) through a dispatch table; the second argument is made blank. If the command is `"SET"`, then the first arugment is some trial parameter abbreviation, and the second argument is the value of that parameter. 

It begins by defining empty (i.e., `""`) `char` arrays for `protocol_cmd`, `argument1` and `argument2`. It also defines a `char` pointer `received_chat`, which will later essentially store any received messages from the computer.  

It then calls a function called `receive_chat`, which is defined in the same library. `receive_chat` reads characters off of the Arduino one by one and puts them in a `char` array until it receives a newline (`'\n'`) character. Because arrays are not a legal return type in C++, `receive_chat` just returns a pointer to the first element of the received `char` array. In C++, a pointer to the first element of an array can be treated just like an array itself using the syntax `pointer[index]`. This returned pointer becomes the value of `received_chat`, which can now be treated as a `char` array (i.e., a string).     

`communcations` then calls `handle_chat`, also defined in the same library. This function parses `received_chat` into separate words, but, again, does so without actually returning anything. Here is how. First, `handle_chat` takes pointers to `received_chat`, `protocol_cmd`, `argument1` and `argument2` as input arguments. It then goes through `received_chat`, finds any spaces, then splits up received_chat into up to three `char` arrays (thus, each `char` array represents a single word). 

Then, for each one of these words, it calls `strncpy`. `strncpy` is a function from the `cstring` library, which  is included in Arduino.h by default. `strncpy` takes a `char` array and a pointer, then copies the `char` array to the variable pointed to by the pointer. In this case, the `char` array is a single word from `received_chat`, and the pointer is one of the pointers that `handle_chat` took as an argument - i.e., to `protocol_cmd`, `argument1` or `argument2`. Thus, for each word, `strncpy` copies the word to one of the variables `protocol_cmd`, `argument1` or `argument2`. Recall that these variables were originally defined outside of `handle_chat` itself, at the beginning of `communications`; this means that `communications` will have access to the `char` data copied over to these variables, even though `handle_chat` hasn't actually formally returned anything to `communications`.       

In addition to parsing the received chat, `handle_chat` checks if the received chat includes a partcular special message: `"RELEASE_TRL"`. If so, `handle_chat` takes a special action beyond just parsing the message that, unlike everything described in the chat library so far, affects variables outside the scope of the library. `handle_chat` changes the value of the `boolean` variable `flag_start_trial` to 1. `flag_start_trial` is a variable that is defined and initialized to 0 in the main sketch, and used to signal when the FSM can begin executing the trial. Because `flag_start_trial` is not actually defined in the chat library, it has be declared `extern` at the beginning of chat.cpp, meaning that it is defined in another ("external") file, namely, the main sketch.    

`communications` then calls `take_action`, which takes appropriate actions given `command`, `argument1` and `argument2`. Unlike the other functions called so far by `communications`, it is declared in chat.cpp as `extern`, meaning that it is not actually defined in chat.cpp itself; rather, it is defined in another ("external") file. In this case, that file is the main sketch, which defines `take_action` after the `main loop` code. The reason for this is that `take_action` is used to update trial parameters, and thus must be able to refer to the arrays `param_abbrevs` and `param_values`, which store the parameter abbreviations used by the computer and the current trial parameters, respectively. However, these arrays are not defined in ArduFSM/libraries/chat because they are protocol-specific, and as a general-purpose library used across protocols, chat should not depend on protocol-specific code; we don't want to have to worry about changing #include statements in chat every time we run a new protocol. Instead, `take_action` is defined in the main sketch, where `param_values` and `param_abbrevs` are declared (albeit "extern" as will be discussed later).     

`take_actions` then essentially implements the if statement described when we first introduced `communications`: if command is `"ACT"`, then it uses `argument1` as an index to a function, and if command is `"SET"`, then it uses `argument1` as a parameter abbreviation and `argument2` as a parameter value, then writes the value to the parameter by searching the param_abbrevs for a match with `argument1`, saving the index, then writing the value of `argument2` to `param_values[index]`.     

So much for how `communications` works. Now let's go back out to `loop`, and suppose that `communications` has not detected any serial input from the computer on this pass.   

####Check for licks
Now, we check for any licks by calling `pollTouchInputs`, defined in ArduFSM/libraries/mpr121. Checking for licks is something that we want to do very frequently, as we want to monitor the animal's behavior as closely as possible. This is why we want the code on each pass of `loop` to execute quickly; so that we can reach this point on the subsequent pass of `loop` to check for licks again as soon as possible.   

####Wait to start the trial
Now we get to the `switch case` statement. Recall that `current_state` is initialized to `WAIT_TO_TRIAL_START`, so the switch case statement executes the code in the corresponding block. This case consists entirely of an `if` statement that only executes if `flag_start_trial` is `true`. `flag_trial_start` is set to its default value of `false`, so the sketch goes straight to the `break` line, which exits the `switch case` statement. 

After the `switch case` statement, the sketch updates the value of `current_state` to the value of `next_state`. Since the value of `next_state` was set to be the same as the value of `current_state` at the beginning of `loop`, and since the value of `next_state` was not changed over the course of `loop`, the value of `current_state` remains unchanged. The sketch then begins another iteration of `loop` with `current_state` equal to `WAIT_TO_TRIAL_START`, and the cycle begins again. 

This cycle repeats itself until `communications` detects that the message `"RELEASE_TRL"` has been received. When this happens, `handle_chat` sets `flag_trial_trial_start` to `true`. Now, when the sketch reaches the `switch case` statement, the sketch will still execute the same case (because `current_state` is still `WAIT_TO_START_TRIAL`), but this time `flag_trial_start` is `true`, so the Arduino executes the code inside the `if` statement. The code inside the `if` statement sets `next_state` to `TRIAL_START`, then the sketch exits the `switch case` statement. Now, when `current_state` takes on the value of `next_state`, `current_state` gets updated to `TRIAL_START`. 

Thus, when the sketch reaches the switch case statement on the next iteration of `loop`, the Arduino will execute the code in the `TRIAL_START` case. This dims the house lights, prints the current trial parameters over the serial port, updates the trial parameters and resets the timers of all trial-related state objects [using a syntax I don't understand??], then sets `next_state` to `ROTATE_STEPPER1`.

From now on, the heart of every case in the `switch case` statement will be constituted by one of two types of function: non-class functions and class functions. Non-class functions are for performing actions that can be completed on one pass of `loop`, i.e., on the order of milliseconds, while the class functions are for controlling behavior that must persist over multiple passes of `loop`, e.g., task epochs that last on the order of seconds. All of these functions are declared in States.h and defined in States.cpp, which accompany the main sketch in the TwoChoice protocol folder.  

####Rotate the stepper: an example of a **_non-class_** function
Consider for example the current case we are on, `ROTATE_STEPPER1`. This case consists entirely of a call to one function: `state_rotate_stepper1`. This is an example of a non-class function, and because many non-class functions share the same syntax, it's worth examining in more detail how this function works.

`state_rotate_stepper1` takes `next_state` as its sole argument, but it does so in a special way. Note the ampersand in the function signature - this indicates that the function takes `next_state` "by reference", which means that the value of `next_state` can be changed within the function itself. By contrast, when functions take a variable the more common way - i.e., "by value" rather than "by reference" - they are actually just *copying the value of* the input variable into the scope of the function, and cannot affect the original variable itself (such functions are only be able to return a value to whatever program called it, and the calling program itself must assign that returned value to the variable it wants to update). 

`state_rotate_stepper1` accepts `next_state` by reference, then makes a stepper rotate some number of steps. It gets the number of steps to rotate from the array `param_values`, which, as mentioned above, stores the parameter values for the current trial. `param_values` is defined in the global scope of States.cpp, so `state_rotate_stepper1` will have access to it (recall that all state functions are also defined in States.cpp). `state_rotate_stepper1` then calls a custom function `rotate`, also defined in States.cpp, which takes the number of steps to rotate as an input argument. `rotate` in turn takes an instance of the class `Stepper` and calls its `step` function. The `Stepper` class is defined in the standard Arduino library Stepper.h, and the particular `Stepper` instance is created in the main sketch; the reference to the particular instance in States.cpp is permitted because it is declared `extern` at the beginning of the file. After rotating the stepper, `state_rotate_stepper1` updates the value of `next_state` to `INTER_ROTATION_PAUSE`.      

This is the basic template for how many of the non-class functions work: they take `next_state` by reference, do something fast, then update `next_state`. 

####Wait between rotations: an example of a **_class_** function
This brings us to the case `INTER_ROTATION_PAUSE`, which illustrates the other main type of function: the class functions, which are used for dictating the Arduino's behavior throughout the course of task epochs that persist over multiple passes of `loop`. The case `INTER_ROTATION_PAUSE` consists entirely of a call to the class function `state_interrotation_pause.run`. Like the non-class functions, the class functions share much of the same syntax, so it's worth understanding this example in more detail. 

In this example, `run` is a function belonging to the object `state_interrortation_pause`, which is an instance of the class `StateInterRotationPause`. The individual instance `state_interrotation_pause` is created in the main sketch, and the class `StateInterRotationPause` is declared in States.h and defined in States.cpp. `StateInterRotationPause` inherits in turn from the class `TimedState`, which is declared in ArduFSM/libraries/TimedState. This means that `state_interrotation_pause` is itself a `TimedState` object, meaning that it has all of the variables and functions defined in the `TimedState class`. All of the objects invoked in the class function states are `TimedState` objects.  

At the core of every `TimedState` object is a public function called `run`, which is called at most once on each pass of the `switch case` statement and takes the current time as its sole argument. Every `TimedState` object also has, among other things, a variable called `timer`, which is by default set to 0. The behavior of `run` depends on the relationship between timer and the current time.   

If `timer` is equal to 0 (i.e., the default value), this means that that the task epoch monitored by `run` has not yet begun. In this scenario, `run` calls another `TimedState` class function called `s_setup`. By default, this function does nothing, but because it is a virtual function, it can be redefined in any class that inherits from `TimedState` (i.e., it is polymorphic). This is done in the definition of the "child" class in States.cpp. In the particular case of `StateInterRotationPause`, `s_setup` is *not* redefined, so it retains its default definition of doing nothing. After calling `s_setup`, `run` adds the intended duration of the current task epoch to the current time to obtain the appropriate end time of the current task epoch; this becomes the new value of `timer`, and on subsequent calls to `run` during the current task epoch, the fact that `timer` is greater than 0 will signal that the task epoch has already begun. 

If `timer` is greater than the current time, this means that we're in the middle of the task epoch monitored by `run`. In this scenario, `run` calls the `TimedState` class function `loop` - this is not to be confused with the main `loop` function in the global scope of the main sketch! Like `s_setup`, `loop` does nothing by default but is polymorphic and can be redefined for each class that inherits from `TimedState`. This really constitutes the core of what the Arduino is doing throughout the duration of the task epoch. In the particular case of StateInterRotationPause, however, we want the Arduino to do nothing throughout the course of the task epoch, so `loop` is not redefined.  

If the current time is greater than `timer`, this means that the task epoch monitored by `run` is over. `run` calls the `TimedState` class function `s_finish`, which, like `s_setup`, does nothing by default but is polymorphic and can be defined for each class that inherits from TimedState. `timer` is also reset to 0. `s_finish` is often used to advance `next_state`. Like the non-class functions, the class functions can update `next_state` without returning anything. Unlike the non-class functions, they don't even take `next_state` by reference; rather, `next_state` is declared as `extern` in States.cpp (to be later defined and initialized in the main sketch). In the particular case of `StateInterRotiationPause`, `s_finish` advances next_state to `ROTATE_STEPPER2`.

####Rotate stepper 2
On the next pass of `loop`, the Arduino will execute the code in the case `ROTATE_STEPPER2`. This calls the non-class function `state_rotate_stepper2(next_state)`, which, like the previous non-class function example, just rotates a stepper then advances `next_state`, this time to` MOVE_SERVO`.

####Move the servo
On the next pass of `loop`, the Arduino will execute the case `MOVE_SERVO`. Like the `INTER_ROTATION_PAUSE` case, this case relies on class functions. Unlike `INTER_ROTATION_PAUSE`, however, this case calls *two* distinct class functions from the main sketch : `state_wait_for_servo_move.update` and `state_wait_for_servo_move.run`, where `state_wait_for_servo_move` is an instance of the class `StateWaitForServoMov`e (`which, again, inherits from TimedState`). We've already seen how `run` works, so let's take a look at `update`. 

Like `s_setup` and `s_finish`, `update` is declared as a virtual function in the declaration of `TimedState`, so it can be redefined for any class that inherits from `TimedState` (by default it does nothing). This function is typically used for updating private variables. In this particular case, for example, when the class `StateWaitForServoMove` is declared in States.h, it declares a private variable called `my_linServo` (in addition to all of the variables that it inherits from `TimedState`). Then, in States.cpp, `StateWaitForServoMove`'s version of `update` is re-defined; it now takes a `Servo` object (from the standard Arduino Servo library) as its argument and sets that `Servo` object as the value of the private variable `my_linServo`. As `state_wait_for_servo_move` is an instance of this class, it is the actual individual object that has the variable `my_linServo` and  

As in the previous example, `state_wait_for_servo_move.run` sets `timer` then governs the Arduino's behavior throughout the duration of the task epoch. In this case, it opens the left or right reward valve (depending on the trial parameters given in `param_values`) 500ms before the end of the task epoch . Once the task epoch is complete, the `timer` is reset to 0 and `next_condition` set to `RESPONSE_WINDOW`.


####Get responses from the mice and give reward accordingly
On the next pass of `loop`, the Arduino executes the case `RESPONSE_WINDOW`, another class function state. Unlike in the previous cases, the `next_case` here is not predetermined; rather, it will depend on feedback from the mouse. This calls `srw.update` and `srw.run`, where `srw` is an instance of `StateResponseWindow`. `srw.run` checks which reward pipe the mouse is licking and writes the results to the `results_values` array. 

If the mouse does not ever respond, the trial is scored as `NOGO` and next_state advances to `INTER_TRIAL_INTERVAL` (described in more detail below).  

If the mouse responds incorrectly, `next_state` is advanced to `ERROR`. This is a class function case that calls `state_error_timeout.run`, where `state_error_timeout` is an instance of the `StateErrorTimeout` class. `state_error_timout.run` does nothing for the duration of a timeout period then advances `next_state` to `INTER_TRIAL_INTERVA`L.  

If the mouse responds correctly, `next_state` is advanced to `REWARD_L` or `REWARD_R`. These are non-class function cases that call `state_reward_r` or `state_reward_l`, respectively, which simply dispense a reward then advance `next_state` to `POST_REWARD_PAUSE`. 

`POST_REWARD_PAUSE` is a class function case that calls `state_post_reward_pause.run(time)`, where `state_post_reward_pause` is another `TimedState` object. This cycles the state *back* to `RESPONSE_WINDOW`. As long as the mouse continues to respond correctly, this cycle will continue until either a) the the response window elapses or b) the mouse receives the maximum number of rewards. In either case, `next_state` will advance to `INTER_TRIAL_INTERVA`L. This is a class function case that calls `state_inter_trial_interval.run`, which reports the trial results back to the computer, does nothing for the duration of the intertrial interval, then advances `next_state` to `WAIT_TO_START_TRIAL`. Now we're back where we started, with `current_state` set to `WAIT_TO_START_TRIAL` and `flag_start_trial` set to `false` (which happened immediately after the last trial was released), and the cycle repeats again.
