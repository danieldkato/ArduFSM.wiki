Some ideas on possible improvements:

Currently [<160506], all of the `TimedState` objects are declared static at the beginning of `loop()`, and the timers are reset (using a syntax I don't understand) in the `TRIAL_START` switch case statement. This involves manually listing every `TimedState` object.

Would it be better if we could move references to individual `TimedState` objects to States.cpp? For example, rather than instantiating each one at the beginning of loop(), they could be instantiated in States.cpp, then we could have an function returning them in an array to the main sketch (like I do with `devPtrs`). Moreover, in the States source code, we could define indexes into the `TimedState` object array using macros, so that way all references to particular `TimedState` objects in the main sketch can be replaced with something like `TimedStateArray[INDEX]`.

Also, in order to reset the timers on the `TimedState` objects, each object could have a `resetTimer()` function, and during the `TRIAL_START` switch case statement, the sketch could iterate through `TimedStateArray` and call each object's `resetTimer()` function.