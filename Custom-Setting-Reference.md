# Custom Setting Reference

## Custom Setting ATARC Process Settings

The custom setting **ATARC Process Settings** is a key player in the overall architecture of ATARC as is the source from where the engine will get the trigger subscriptions or better said what process will run on which trigger at what particular event. In other words, you need this to define a process to run. One record in this custom settings represents a process/class to run. 

Each field in the custom setting is tied to a particular ATARC feature and plays a role (except the "Description" field, it is just to provide a brief description of the process/apex class).

And for the sake of the following reference, "process" or "the process" is an entry in this custom setting object.

So the following table gives you an idea of how this custom setting looks with records:

| Name                      | ApexHelperClassName | SObject     | Event        | IsActive | IsAsync | Order | DependsOnSuccess | DependsOnError | Debug | DebugLevel | breakIfError | pattern |
|---------------------------|---------------------|-------------|--------------|----------|---------|-------|------------------|----------------|-------|------------|--------------|---------|
| NameChanger1.0            | NameChanger         | Opportunity | BeforeInsert | true     | false   | 1     |                  |                | true  | DEBUG      | false        | EXECUTE |
| WinProbabilityCalc        | ProCalculator       | Opportunity | BeforeInsert | true     | false   | 2     | NameChanger1.0   |                | true  | DEBUG      | false        | EXECUTE |
| ComplexNotificationCenter | ComplexNotifyier    | Opportunity | AfterInsrt   | true     | true    | 1     |                  |                | true  | DEBUG      | false        | EXECUTE |

#### Custom Settings Fields Reference

##### name
The name of the process, this field is unique. ATARC use this field to identify the process. Also it is used by other processes to access to particular information, such as the status of the process (executed successfully or failed) or data output proceduced by a process. The following example shows the usage of the method **getProcessData** which is part of the triggerContext parameter, as you can see it use the name of the process: 
```java 
public class HelperClass4 implements AsyncTriggerArc.IAsyncTriggerArc {
    
    public object execute(AsyncTriggerArc.AsyncTriggerArcContext triggerContext){       
       
        object outputData = triggerContext.getProcessData('NameChanger1');
    
        system.debug('data from NameChanger1 ' + outputData);

        return null;
    }

}

 ```


##### ApexHelperClassName 
Name of the helper class with the functionality (code) that will be executed by ATARC from within the specified trigger. This apex class must exist in the org and it must implement the interface AsyncTriggerArc.IAsyncTriggerArc. (this is what we call the process as you can think of this as a unit of work). You can specify an inner class as well as long as they are **public**, for example: MyFirstClass.MySecondCalculator 
MySecondCalculator would be a public class defined within MyFirstClass.

##### SObject
The name of the SObject related to the apex trigger specified. ATARC use this along with the apex trigger name and the event to determine to run the process.

##### Event 
A value represents the trigger event the process will run on. The possible options are the following (**cannot combine them**):
* BeforeInsert
* BeforeUpdate
* BeforeDelete
* AfterInsert
* AfterUpdate
* AfterDelete
* AfterUndelete



##### isActive
Checkbox/boolean switch to turn on/off. If true ATARC will take the process into consideration to run, otherwise it will not even be evaluated.

##### isAsync
Checkbox/boolean switch to turn on/off. If true ATARC will run the specified apex class as a queueable using a queuable wrapper, now, according to the **ATARC BIBLE** there are little few scenarios where you will run the specified apex class with this set to true from within a **before** trigger, so please keep in mind it is very important thing that all the pieces are in the correct place in order to get the max out of your transactions. This is a powerful feature which used wisely it could help to reduce a lot of stress from your org.

##### Order
Numeric field representing the order for the process when multiple process are hooked with the same combination of sObjectName/apexTriggerName/Event. This gives you real control of what goes first and what's next.

##### breakIfError 
Checkbox/boolean switch to turn on/off. If true, if an apex code exception occurs within the specified apex class ATARC will let that exception to break the execution of the current transaction. If false, ATARC will not let the exception breaks the current transation's execution.

##### DependsOnSuccess 
Represents the name of a process that must run successfully before the current process for the current process to run. If an exception occurs within the specified apex class for the give process, ATARC will flag that process with a "Failed" status, process with a "Failed" status means they didn't run successfully. Also, if no apex code exception happens but the process wants to flag itself with status "Failed" the method **setFailed** from the triggerContext parameter allows it to do it hence it means if other process has it listed in DependsOn it will not run .
```java 
//code here
...
triggerContext.setFailed();
...
//more code
``` 

##### DependsOnFailure
Represents the name of a process that **must not** run successfully before the current process for the current process to run. It works exactly the opposite of DependsOnSuccess.


##### Pattern
Text field. Represents the usage of the FEA pattern steps, all this does is to tell the engine what method to execute from either interfaces **AsyncTriggerArc.IAsyncTriggerArc** or **AsyncTriggerArc.IAsyncTriggerArcFEA**. The possible options are the following which can be combined using a pipe (ie. FILTER|EXECUTE|ACTION): 
* FILTER
* EXECUTE
* ACTION

The interface  **AsyncTriggerArc.IAsyncTriggerArc** only supports the option "EXECUTE" while the interface **AsyncTriggerArc.IAsyncTriggerArcFEA** supports the three options and they can be combined like this FILTER|ACTION|EXECUTE.


##### Description
Text field, for general purpose usage. Recommended to give a brief description to each process so that its easy to understand what they do.


##### Category
Text field, to group several processes. Specially used with the bypass api, when a group of processes with the same category can be bypassed. 

```java 
//code here
...
triggerContext.bypass('category','category1');
...
//more code
``` 


##### Debug
Checkbox/Boolean switch to turn on/off. If true, the method debug of the trigger context parameter will print the given message into the debug log. If false, this method won't do anything. This is very helpful as provides capability of making debug messages silent for specific processes when debugging.

```java 
//code here
...
triggerContext.debug('Debugging some code');
...
//more code
``` 


##### debugLevel
Text field. If **Debug** is set to true, this field will tell the system the level of debug. The possible options are the following:
* NONE
* ERROR
* WARN
* INFO
* DEBUG
* FINE
* FINER
* FINEST

----

## ATARC Object Mode Settings

ATARC Engine supports two ways to run atarc processes (apex classes) according to the order of them, you can set what way to go in this custom setting. The custom setting **ATARC Object Mode Settings** is where you set this.

#### Custom Settings Fields Reference

##### name

Text field. This is the name of the object where you want to set the processing mode. It can be the api name of a standard or custom object.

##### Processing Mode

Text field. This tells the system what is the way to go when running the atarc processes (apex classes). The possible options are:

* QUEUE_SYNCHRONOUS_PRIORITY 
* QUEUE_RESPECT_ORDER

The first one is something called **QUEUE_SYNCHRONOUS_PRIORITY** which is the engine's default. It means that the engine will try to run all the processes without the "Async" flag checked first regardless if you are from a before or after event (but still maintaining their order). The second way is called **QUEUE_RESPECT_ORDER** which means the engine will respect the exact order of execution for the processes. 
If no records are found in this custom setting, the system go with the first way.