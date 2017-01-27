It's easier to create single window app using angular, react, etc. You don't need to worry about communicating with different windows, processes, etc.

But let's try to create an app with several windows.

# Main and Renderer 
Before starting we have to understand 2 concepts *Main* process and *Renderer* process.

Electron has 2 types of processes. 
* The *Main* process is responsible for interacting with the native GUI of your operating system and creates the GUI of your application (your application windows)
* The *Renderer* process is your html (with js, css included) rendered file, the window. 
It's the *Main* process that created the renderer process 
