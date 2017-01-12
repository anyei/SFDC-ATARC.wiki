#API Reference

## AsyncTriggerArc 
***

This apex class is the core of the framework. It is the responsible of getting the list of processes to run, ordering, managing the execution dependency and everything related to the framework.

### Public Constructors

new AsyncTriggerArc(string sObjectName, string triggerName, boolean isBefore, boolean isAfter, boolean isInsert, boolean isUpdate, boolean isDelete, List<SOBject> newList, List<SObject> oldList,Map<Id, SObject> newMap, Map<id,SObject> oldMap)


new AsyncTriggerArc(string triggerName, boolean isBefore, boolean isAfter, boolean isInsert, boolean isUpdate, boolean isDelete, List<SOBject> newList, List<SObject> oldList,Map<Id, SObject> newMap, Map<id,SObject> oldMap)

### Public Instance Methods

#### Start
No parameters. 
Returns void.
Starts the atarc engine. Must call from within a trigger.

#### getProcessesExecutionInformation
Returns a map where the key is the process name and the value is an instance of the type AsyncTriggerArcProcessInfo. It provides information of the status of a process.

No parameters.
Returns Map<string,AsyncTriggerArcProcessInfo>.


#### AddProcessSkip
Adds a bypass to a specific process, this is the name from the custom setting.

##### Parameter, string processName
Name of a process.
##### Returns instance of AsyncTriggerArc.


#### AddSObjectSkip
Adds a bypass to a specific SObject, this is a SObject name from the custom setting.

##### Parameter, string SObjectName
Name of an SObject.


#### AddTriggerSkip
Adds a bypass to a specific trigger, this is an apex trigger name from the custom setting.

##### Parameter, string apexTriggerName
Name of an apex trigger.


#### AddEventSkip
Adds a bypass to a specific event, this is an event name from the custom setting.

##### Parameter, string eventName
Name of an event.


 

