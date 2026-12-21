# Module Security


## Required Security methods

Modules have to register the required security methods, no matter how dangerous they are, if they are not registered inside of the module then the module will be rejected during install.

## sandboxing
Modules are always sandboxed and can only disable their sandboxing via the developer themselves, a module is never able to disable its own sandbox.
Sandboxing events will be logged to the console.

## Own security methods
Modules are required to have their own security methods tailored to the modules purpose and goal, these methods have to be properly documented.