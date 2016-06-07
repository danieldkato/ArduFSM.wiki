1. If I downlad ArduFSM as a subdirectory of an existing Arduino sketchbook (for exmaple, on a computer that already has other Arduino sketches), can this libraries folder stay in ArduFSM? Or do its contents have to be moved to the pre-existing sketchbok's library?     


2. In TwoChoice, do the non-class functions `state_rotate_stepper1`, etc., ever get used? It seems not

3. Why is `take_actions()` defined in the main sketch rather than in States.cpp?*           

...Also, how does this even work? The main sketch includes States.h, but States.h doesn't declare param_values; rather, param_values is defined in States.cpp. param_values is declared extern at the beginning of the main sketch, but isn't actually defined in any of the included code, so how does a function in the main sketch access param_values?

4. What data type exactly is touched?
 
5. What is this sticky_touched business?

6. Why is the `extern` declaration for `next_state` in States.cpp rather than States.h?

7. Why do the non-class functions take `next_state` by reference?

8. Once again, how does the extern reference actually work? The main sketch that instantiates the stepper object is not actually included in States.cpp. Can variables declared extern be defined in ANY linked file? And if so, what actually constitutes a linked file? I need to better understand the basic logic of how extern declarations work.

9. How is the changing signature of TimedState.update() allowed?    

10. why is reward given in the move servo epoch??