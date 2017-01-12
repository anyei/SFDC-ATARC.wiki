#API Reference

## AsyncTriggerArc 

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
No parameters.
Returns Map<string,AsyncTriggerArcProcessInfo>.
Returns a map where the key is the process name and the value is an instance of the type AsyncTriggerArcProcessInfo. It provides information of the status of a process.

 

