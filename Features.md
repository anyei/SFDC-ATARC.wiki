### Better estructure and organized code

By isolating specific business logic or processes within helpers classes it helps in many aspects, easy to maintain, easy to identify what the helper does, easy to identify where is the respective code for specific process.

A helper apex class is a unit of work with a single process responsibility.

### Dynamic Process Injection by Configuration

Apex triggers should never be married or bound to helpers classes. By having the ability to dynamically inject what helper class should run in runtime the apex trigger has no dependency to any helper at all, this is one of the most powerful feature of this framework. 
Helpers are registered as entries in a special custom metadata settings which users can easily add at any given time as long as the apex helper class exists in the environment. This is the definition of a "Process" and the pilar of the framework.
 
### Real time turn on/off of process

This is a time saver feature. By making possible to activate or deactivate specific process (apex class) in real time it makes the business analyst happy as the immediate need of shutting down some specific functionality can happen within a minute technically, it makes the administrators happy as they will play a role in this (ideally they will be the ones turning the functionality off by editing the custom metadata type record), it makes the development team happy as there is no code deployment involved and taking away a process of updating the code saved the precious time for developers and dev ops guys to have to deal with "removing" or even "commenting" specific parts of code in helpers or even triggers from production.

### Order of execution

The control of knowing what code executes first, visually, it is a big deal when it comes to having a big organization with a lot of process implemented. Further more, if you could change that order on runtime that is awesome. I'm not saying we always change the logical order of execution for processes, but if ever come to happen you actually need this, it is available here.
 
### Catch code exceptions
The door is open in the code, yet not implemented, the possibility of a centralized code bug catcher is there. Each atarc process execution is actually controlled so that if it throw an exception it's trapped and we could do whatever we want with it.

### Processes in Async mode

Each apex class extending the base class AsyncTriggerArc.AsyncTriggerArcProcessBase or AsyncTriggerArc.AsyncTriggerArcFEAProcessBase  can use the ATARC "Async" mode, which is nothing more than a queuable execution. This is very powerful also, besides allowing switch between async or synchronous in runtime, allowing for more room since another transaction will be generated out of the queueable context.
  
### Process execution dependency

Yes, besides process order, we can specify that if process A didn't executed successfully process B cannot be executed, how do you like that? :D

Or even further, doing the exact opposite. Process A ran successfully we can specify that process B cannot be executed.

### Passing data between processes

Yes, you are reading correct. In the old days where you had all the logic inside a trigger, if you do specific process producing an output you could use that output further in the trigger logic. Not only you could pass outputs between processes (Process A returns an output and process B use it) for synchronous operations but also you can do it for async (queueble) operations.

### Control over process recursion (running more than once per transaction)
If by any reason a transaction has to run triggers two times or more, you can control if your atarc processes should also be executed this many times.
Using the ATARC Global Setting custom setting you can define a default number of times a atarc processes should be executed in such scenario. Also, at each individual process level you can override this when the "Override Loop Limit" field is true specifying the value in the "LoopLimit" field from the "ATARC Process Settings" custom metadata type. Lastly, each process from the code itself are also able to do this by setting the trigger context's LoopLimit variable. 

### Bypass API

An api is available to bypass by category, object, event, or even the process name. A global bypass flag is available also to prevent all the processes from being executed.


### Debug different 

If you use the api to write debug logs provided by the engine's trigger context, you may be able to easily turn on or off the debug on the fly. With this, you will be able to debug smarter by just putting on the single process's debug you want to focus on thus seeing less garbage from the debug, besides you will be able to easily identify the debug belonging to a particular process hence you could filter better from the developer console.