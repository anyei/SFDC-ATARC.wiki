#API Reference

## Apex Classes Diagram

![API Diagram](http://owncloud.tecroco.com/owncloud/index.php/s/B8xlRxa4qoeKdV3/download)

## AsyncTriggerArc 
class
***

This apex class is the core of the framework. It is the responsible of getting the list of processes to run, ordering, managing the execution dependency and everything related to the framework.

### Public Constructors


AsyncTriggerArc(boolean isBefore, boolean isAfter, boolean isInsert, boolean isUpdate, boolean isDelete, boolean isUndelete, List<SOBject> newList, List<SObject> oldList,Map<Id, SObject> newMap, Map<id,SObject> oldMap)

```java
AsyncTriggerArc atarc = new AsyncTriggerArc(
                                             trigger.isBefore, 
                                              trigger.isAfter, 
                                              trigger.isInsert, 
                                              trigger.isUpdate, 
                                              trigger.isDelete,
                                              trigger.isUndelete,
                                              trigger.new,
                                              trigger.old,
                                              trigger.newmap, 
                                              trigger.oldmap);

```


AsyncTriggerArc(string sObjectName, boolean isBefore, boolean isAfter, boolean isInsert, boolean isUpdate, boolean isDelete, boolean isUndelete, List<SOBject> newList, List<SObject> oldList,Map<Id, SObject> newMap, Map<id,SObject> oldMap)

```java
AsyncTriggerArc atarc = new AsyncTriggerArc('Opportunity',
                                             trigger.isBefore, 
                                              trigger.isAfter, 
                                              trigger.isInsert, 
                                              trigger.isUpdate, 
                                              trigger.isDelete,
                                              trigger.isUndelete,
                                              trigger.new,
                                              trigger.old,
                                              trigger.newmap, 
                                              trigger.oldmap);
    
   
```

### Public Static Variables

| Name                             	| DataType                                                                      	| Description                                                                                                                                                              	|
|----------------------------------	|---------------------------------------------------------------------------------	|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
|PROCESS_EXECUTED|string|Constant value representing an atarc process status of "Executed"|
|PROCESS_FAILED|string|Constant value representing an atarc process status of "Failed"|
|globalSkip|boolean|Use this if you want to skip all the processes at once from within a transaction. If true, no injections from within the custom setting will be evaluated and everything will be skipped. Think of this as a global bypass.|

### Public Instance Methods

| Name                             	| Parameters                                                                      	| Returns         	| Description                                                                                                                                                              	|
|----------------------------------	|---------------------------------------------------------------------------------	|-----------------	|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| **Start**                            	|                                                                                 	| void            	| Starts the atarc engine. Must call from within a trigger.                                                                                                                	|
| **getProcessesExecutionInformation** 	|                                                                                 	| Map\<string, AsyncTriggerArc.AsyncAsyncTriggerArcProcessInfo\>                	| Returns a map where the key is the process name and the value is an instance of the type AsyncTriggerArc.AsyncTriggerArcProcessInfo. It provides information of the status of a process. 	|
| **bypass**                   	| **skipType**, string, This value represents the type of skip we want to do. The accepted list of values is the following: category, object, event, process.

**skipValue**, this is the value respective to the skipType you choose. For instance if you want to skip specific process then skipValue sholud be the name of the process defined in the custom settings.     	| AsyncTriggerArc 	| Adds a bypass for a specific category or object, or event or process.                                                                                                                                    	|
| **AddSObjectSkip**                   	| SObjectName, string, this is the name of a SObject from the custom setting.     	| AsyncTriggerArc 	| Adds a bypass for a specific SObject.                                                                                                                                    	|
| **AddTriggerSkip**                   	| apexTriggerName, string, this is the name of a trigger from the custom setting. 	| AsyncTriggerArc 	| Adds a bypass for a specific trigger.                                                                                                                                    	|
| **AddEventSkip**                     	| eventName, string, this is the name of an event from the custom setting.        	| AsyncTriggerArc 	| Adds a bypass for a specific trigger event.                                                                                                                              	|
| **removeProcessSkip**                	| processName, string, this is the name of a process from the custom setting.     	| AsyncTriggerArc 	| Clears the bypass for a specific process.                                                                                                                                	|
| **removeObjectSkip**                 	| SObjectName, string, this is the name of a SObject from the custom setting.     	| AsyncTriggerArc 	| Clears the bypass for a specific SObject.                                                                                                                                	|
| **removeTriggerSkip**                	| apexTriggerName, string, this is the name of a trigger from the custom setting. 	| AsyncTriggerArc 	| Clears the bypass for a specific trigger.                                                                                                                                	|
| **removeEventSkip**                  	| eventName, string, this is the name of an event from a custom setting.          	| AsyncTriggerArc 	| Clears the bypass for a specific trigger event.                                                                                                                          	|



## AsyncTriggerArc.AsyncTriggerArcProcessInfo
class
***

An instance of this class holds information about specific process. Calling the AsyncTriggerArc.getProcessesExecutionInformation() will return a map where the key is a process name and the value is an instance of this class.

```java
...
 Map<string, AsyncTriggerArc.AsyncAsyncTriggerArcProcessInfo> processesInfo = AsyncTriggerArc.getProcessesExecutionInformation();
...
```

### Public Instance Properties
| Name        	| DataType 	| Description                                                  	|
|-------------	|----------	|--------------------------------------------------------------	|
| status      	| string   	| The status of the process, possible values: Executed, Failed 	|
| processTime 	| decimal  	| The time in milliseconds the process took to finish.         	|
|             	|          	|                                                              	|


## AsyncTriggerArc.AsyncTriggerArcContext
class
***

This is a very important class. This apex class is passed by the ATARC engine to the **execute** method of the apex class implementing the interface IAsyncTriggerArc. It contains most of the context variables you can see in the standard **trigger** variable within a transaction.

### Public Instance Methods

| Name                  	| Parameters                                                                 	| Returns 	| Description                                                                                                                                                       	|
|-----------------------	|----------------------------------------------------------------------------	|---------	|-------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| getProcessData        	| processName, string, this is the name of a process from the custom setting 	| object  	| This method let's you get the output of a process. The output is actually the value returned from the **execute** method of the interface AsyncTriggerArc.IAsyncTriggerArc. One can pass data from a process to another by leveraging this method.       	|
| getCurrentProcessName 	|                                                                            	| string  	| Returns the name of the current process that actually executed the apex class ( atarc process ).                                                                  	|
| getProcessStatus      	| processName, string, this is the name of a process from the custom setting 	| string  	| Returns the status of a given process. The possible return values are Executed, Failed or null. If the process has not been called yet, the return value is null. 	|
| setFailed             	|                                                                            	| void    	| Set the current processes status as Failed.                                                                                                                       	|

### Public Instance Properties
| Name     	| DataType         	| Description                                                                                                                      	|   	|
|----------	|------------------	|----------------------------------------------------------------------------------------------------------------------------------	|---	|
| IsBefore 	| boolean          	| True if it runs within a trigger attached to a before event.                                                                     	|   	|
| IsAfter  	| boolean          	| True if it runs from within a trigger attached to an after event                                                                 	|   	|
| IsInsert 	| boolean          	| True if it runs from within a trigger attached to a insert event                                                                 	|   	|
| IsUpdate 	| boolean          	| True if it runs from within a trigger attached to an update event.                                                               	|   	|
| IsDelete 	| Boolean          	| True if it runs from within a trigger attached to a delete event.                                                                	|   	|
| IsUnDelete 	| Boolean          	| True if it runs from within a trigger attached to a undelete event.                                                                	|   	|
| newList  	| List<SObject>    	| Similar to trigger.new.  It contains a list of records which are the initiators of the DML that fired the trigger events.        	|   	|
| newMap   	| Map<Id, SObject> 	| Similar to trigger.newmap, It contains a map of records which are the initiators of the DML that fired the triggers events.      	|   	|
| oldList  	| List<SObject>    	| Similar to trigger.old.,It contains a list of records which are the previous state of the records within the newList property.   	|   	|
| oldMap   	| Map<Id,SObject>  	| Similar to trigger.oldmap.,It contains a list of records which are the previous state of the records within the newMap property. 	|   	|


## AsyncTriggerArc.IAsyncTriggerArc
interface
***

This interface is very important. Any class implementing this interface will become ATARC compliant, this means, it can be listed in the custom setting and it can be used as an atarc process. It only contains a simple method to implement, **execute**. 
**If any constructor is defined, the class must have at least one parameterless, no constructor defined is also acceptable.**

```java
public class NameChanger implements AsyncTriggerArc.IAsyncTriggerArc {


    public object execute(AsyncTriggerArc.AsyncTriggerArcContext triggerContext)
    {  
        List<Opportunity> ops = (List<Opportunity>)triggerContext.newList;

        for(Opportunity op : ops.values()){
            op.Name = ' name changer ';
        }

        return null;

    }

}
```

The engine will provide an instance of **AsyncTriggerArc.AsyncTriggerArcContext** so that the developer use it as it was working from within a trigger.