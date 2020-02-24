# Custom  Metadata Types and Custom Settings Reference

## Custom Metadata Type "ATARC Process Settings"

The custom metadata type **ATARC Process Settings** is a key player in the overall architecture of ATARC as is the source from where the engine will get what processes will run on what particular object/event. In other words, you need this to define a process to run. One record in this custom metadata type represents a process/apex class to run. 

Each field in the custom metadata type is tied to a particular ATARC feature and plays a role (except the "Description" field, it is just to provide a brief description of the process/apex class and the "Label" field).

And for the sake of the following reference, "process" or "the process" is an entry in this custom metadata type object.

So the following table gives you an idea of how this custom metadata type records looks with records:

| Label | ATARC Process Setting Name                      | ApexHelperClassName | SObject     | Event        | IsActive | IsAsync | Order | DependsOnSuccess | DependsOnFailure | Debug | DebugLevel | breakIfError | Isolate | Override Loop Limit | LoopLimit
|---------------------------|---------------------------|---------------------|-------------|--------------|----------|---------|-------|------------------|----------------|-------|------------|--------------|--------------|--------------|--------------|
| Name Changer | NameChanger1.0            | NameChanger         | Opportunity | BeforeInsert | true     | false   | 1     |                  |                | true  | DEBUG      | false        | false | false | 1 |
| Win Probability | WinProbabilityCalc        | ProCalculator       | Opportunity | BeforeInsert | true     | false   | 2     | NameChanger1.0   |                | true  | DEBUG      | false        | false | false | 1|
| Complex Notification | ComplexNotificationCenter | ComplexNotifyier    | Opportunity | AfterInsert   | true     | true    | 1     |                  |                | true  | DEBUG      | false        | true | false | 1|

#### Custom Metadata Type Fields Reference

##### ATARC Process Setting Name
The name of the process, this field is unique (regular DeveloperName field on custom metadata types). ATARC use this field to identify the process. Also it is used by other processes to access to particular information, such as the status of the process (executed successfully or failed) or data output produced by a process. The following example shows the usage of the method **getProcessData** which is part of the triggerContext parameter, as you can see it uses the name of the process to get the result of the execution of 'NameChanger1' (in this case 'NameChanger1' ran before RocketLauncher process: 
```java 
public class RocketLauncher extends AsyncTriggerArc.AsyncTriggerArcProcessBase {
    
    protected override object execute(AsyncTriggerArc.AsyncTriggerArcContext triggerContext){       
       
        object outputData = triggerContext.getProcessData('NameChanger1');
    
        system.debug('data from NameChanger1 ' + outputData);

        return null;
    }

}

 ```


##### ApexHelperClassName 
Name of the helper class with the functionality (code) that will be executed by ATARC from within the specified trigger. This apex class must exist in the org and it must extend the base class AsyncTriggerArc.AsyncTriggerArcProcessBase or AsyncTriggerArc.AsyncTriggerArcFEAProcessBase. This is what we call the process as you can think of this as a unit of work. You can specify an inner class as well as long as they have the **public** access modifier, for example: MyFirstClass.MySecondCalculator 
MySecondCalculator would be a public class defined within MyFirstClass.

##### SObject
The name of the SObject where you have a trigger with the engine instantiated. ATARC use this along with the Event name to determine when to run the apex class specified in **ApexHelperClassName** field.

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
Checkbox/boolean switch to turn on/off. If true ATARC will run the specified apex class as a queueable using a queuable wrapper. According to the **ATARC BIBLE** there are little few scenarios where you will run the specified apex class with this set to true from within a **before** events, so please keep in mind it is very important thing that all the pieces are in the correct place in order to get the max out of your transactions. This is a powerful feature which used wisely it could help to reduce a lot of transaction stress from your org. Processes with isAsync set to true may affect the order of execution. The field "Isolate" affects directly the queuable behavior, further in this documentation there is a description specific for this field.

##### Order
Numeric field representing the order for the process when multiple process are hooked with the same combination of sObjectName/Event. This gives you real control of what goes first and what's next. **NOTE**: The processes with isAsync set to false will be grouped and considering the sObjectName/Event conbination will be sorted and executed depending on the Order field. This also happens with the processes with isAsync set to true, but since they are both grouped, the ones with the isAsync set to false will always run first, the second group will run from the queuable wrapper.

##### breakIfError 
Checkbox/boolean switch to turn on/off. If true, if an apex code exception occurs within the specified apex class ATARC will let that exception to break the execution of the current transaction. If false, ATARC will not let the exception breaks the current transation's execution.

##### DependsOnSuccess 
Represents the name of a process that must run successfully before the current process for the current process to run. If an exception occurs within the specified apex class for the given process, ATARC will flag that process with a "Failed" status, process with a "Failed" status means they didn't run successfully. Also, if no apex code exception happens but the process wants to flag itself with status "Failed" the method **setFailed** from the triggerContext parameter allows it to do it hence it means if other process has it listed in DependsOnSuccess it will not run .
```java 
//code here
...
triggerContext.setFailed();
...
//more code
``` 

##### DependsOnFailure
Represents the name of a process that **must not** run successfully before the current process for the current process to run. It works exactly the opposite of DependsOnSuccess.


The base class  **AsyncTriggerArc.AsyncTriggerArcProcessBase** only supports the option "EXECUTE" while the base class **AsyncTriggerArc.AsyncTriggerArcFEAProcessBase** supports the three options and they can be combined like this FILTER|ACTION|EXECUTE.


##### Description
Text field, for general purpose usage. Recommended to give a brief description to each process so that its easy to understand what they do.


##### Category
Text field, to group several processes. Specially used with the **bypass api**, when a group of processes with the same category can be bypassed. In the following example it shows how to bypass all the processes with the 'category1' category.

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


##### Isolate
Checkbox/Boolean switch to turn on/off. If true and "IsAsync" is also true, the queueable transaction will not be shared with any other process further in the list, that means the queueable will get enqueued so that salesforce runs it whenever it wants, then the next processes to execute will be executed without waiting for it to finish. See the next simple graphic as example:
 
```java                             
transaction begins>>------enqueue process 1-------execute process 2------execute process 3-----execute process 4-----transaction ends
                                  .                          
                                  .                         
                           queueable transaction begins-----execute process 1-----queueable transaction ends
```

If false and "IsAsync" is also true, the queueable transaction will be shared with any other process further in the list, that means the queueable will get enqueued and then once salesforce runs it, the atarc engine will execute the next pending processes from the queueable transaction. See the next graphic as example:
 
```java 
transaction begins>>----execute process 1------enqueue process 2------<<transaction ends
                                                       .
                                                       .
                                            queueable transaction beings-----execute process 2------execute process3-------queueable transaction ends

``` 

This means we can actually chain async processes (technically queueable) when the Isolate field is set to false and IsAsync true, consider the following graphical example:

```java 
transaction begins>>----enqueue process 1-------<<transaction ends
                               .
                               .
                         queueable transaction beings-----execute process 1-----enqueue process 2-----queueable transaction ends
                                                                                       .
                                                                                       .
                                                                                queueable transaction begins-----execute process 2----enqueue process 3------queueable transaction ends                                            
                                                                                                                                             .                                                                                    
                                                                                                                                             .                                                                             
                                                                                                                                   queable transaction begins------execute process 3------queable transaction ends 
``` 
* Keep in mind, as of now, salesforce only permits 5 level of chaining (depth), it will throw an error when you try to enqueue the level 6. Try to **avoid** chaining more than 4 async processes to keep it safe.*

* Keep in mind also, as of now, salesforce only permits 1 queueable to be enqueued from a queueable execution context. As example, if you were to execute three or more async processes, in which the first one has the isolate configuration not checked, but the rest as isolate configuration checked so that it looks like the following:

```java
synchronous transaction begins>>----enqueue process 1-------<<sychronous transaction ends
                               .
                               .
                         queueable transaction beings-----execute process 1---------enqueue process 2------------------------------------------------------------------------enqueue process 3-----------------------queueable transaction ends
                                                                                       .                                                                                         .
                                                                                       .                                                                                         .
                                                                                queueable transaction begins-----execute process 2------queueable transaction ends               .
                                                                                                                                                                          queueable transaction begins-------- execute process 3-------queueable transaction ends

``` 
The process 2 will be successfully enqueued so that it is executed with its own isolated execution queueable transaction, however, the process 3 will not be executed with its own queueable transaction, rather process 1 and process 3 will share the queueable transaction. 

This is due to the hard limit on salesforce previously described so ATARC engine will not allow this particular scenario and it will do as explained previously. 

##### Override Loop Limit

Checkbox/Boolean switch to turn on/off. If true, the LoopLimit field is used to control how many times the process can be executed within a recursive transaction.

##### LoopLimit

Numeric field to control how many times the process can be executed within recursive transaction only if "Override Loop Limit" is checked, if not then "ATARC Global Settings" custom settings controls this or from the code using triggerContext.LoopLimit by the process itself allow the process to be executed n times.

```java 
//code here
...
triggerContext.LoopLimit = 2;
...
//more code
``` 

## Custom Settings "ATARC Global Setting"

#### Custom Settings Fields Reference

##### Debug

Checkbox/Boolean switch to turn on/off. If true, additional debug logs are added by the engine to the transaction which are independent from the executed processes. When false, these logs are not included in the transaction.

##### LoopLimit

Numeric field to control how many times the processes can be executed within recursive transactions, by default the value is 1 (recommended) but it can be changed. This will be the default value used in each process execution unless specified in the ATARC Process Setting record when "Override Loop Limit" is checked and "LoopLimit" field has a value. Additionally, from the code using triggerContext.LoopLimit by the process itself allow the process to be executed n times.

##### SkipAll

Checkbox/Boolean swith to turn on/off. If true, all the processes are skip and no one is executed. This is a way to prevent all the processes from getting executed if needed.

----