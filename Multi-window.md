It's easier to create single window app using angular, react, etc. You don't need to worry about communicating with different windows, processes, etc.

But let's try to create an app with several windows.

# Main and Renderer 
Before starting we have to understand 2 concepts *Main* process and *Renderer* process.

Electron has 2 types of processes. 
* The *Main* process is responsible for interacting with the native GUI of your operating system and creates the GUI of your application (your application windows)
* The *Renderer* process is your html (with js, css included) rendered file, the window. 
It's the *Main* process that created the renderer process 

# ipcMain and ipcRenderer
The different windows (rendered processes) can't communicate directly between them. Indeed, a window can't have the instance of the futur created window. 

This is the reason why we have to go through the Main process to dispatch the messages.

To do that we use ipcMain and ipcRenderer. it's 2 objects instances of [EventEmitter](https://nodejs.org/api/events.html#events_class_eventemitter). As you can guess, we will use some events and listeners.

To dispatch an event from a window to the main process or to listen some events coming from the *Main* process, we use *ipcRenderer*