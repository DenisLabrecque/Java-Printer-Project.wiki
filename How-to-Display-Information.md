Currently, the `DisplayAssembly` needs to be referenced from whatever assembly is using it. That means every assembly gets passed a reference back to the printer on creation.

There are three levels of messages:

* Message: something is going on (an assembly is warming up).
* Warning: something bad will eventually happen, but not enough to stop the printer (the ink is getting low, the drum is getting used up, paper is low).
* Error: something bad has happened, and the printer cannot print (ink has run out, the paper is jammed). Errors are blocking, so the error will get displayed, and the user will have to solve the problem.