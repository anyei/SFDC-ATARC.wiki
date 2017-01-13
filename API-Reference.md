#API Reference

## AsyncTriggerArc 
***

This apex class is the core of the framework. It is the responsible of getting the list of processes to run, ordering, managing the execution dependency and everything related to the framework.

### Public Constructors

new AsyncTriggerArc(string sObjectName, string triggerName, boolean isBefore, boolean isAfter, boolean isInsert, boolean isUpdate, boolean isDelete, List<SOBject> newList, List<SObject> oldList,Map<Id, SObject> newMap, Map<id,SObject> oldMap)


new AsyncTriggerArc(string triggerName, boolean isBefore, boolean isAfter, boolean isInsert, boolean isUpdate, boolean isDelete, List<SOBject> newList, List<SObject> oldList,Map<Id, SObject> newMap, Map<id,SObject> oldMap)

### Public Instance Methods

| Name                             	| Parameters                                                                      	| Returns         	| Description                                                                                                                                                              	|
|----------------------------------	|---------------------------------------------------------------------------------	|-----------------	|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| **Start**                            	|                                                                                 	| void            	| Starts the atarc engine. Must call from within a trigger.                                                                                                                	|
| **getProcessesExecutionInformation** 	|                                                                                 	| Map\<string, AsyncTriggerArc.AsyncAsyncTriggerArcProcessInfo\>                	| Returns a map where the key is the process name and the value is an instance of the type AsyncTriggerArcProcessInfo. It provides information of the status of a process. 	|
| **AddProcessSkip**                   	| processName, string, this is the name of a process from the custom setting.     	| AsyncTriggerArc 	| Adds a bypass for a specific process.                                                                                                                                    	|
| **AddSObjectSkip**                   	| SObjectName, string, this is the name of a SObject from the custom setting.     	| AsyncTriggerArc 	| Adds a bypass for a specific SObject.                                                                                                                                    	|
| **AddTriggerSkip**                   	| apexTriggerName, string, this is the name of a trigger from the custom setting. 	| AsyncTriggerArc 	| Adds a bypass for a specific trigger.                                                                                                                                    	|
| **AddEventSkip**                     	| eventName, string, this is the name of an event from the custom setting.        	| AsyncTriggerArc 	| Adds a bypass for a specific trigger event.                                                                                                                              	|
| **removeProcessSkip**                	| processName, string, this is the name of a process from the custom setting.     	| AsyncTriggerArc 	| Clears the bypass for a specific process.                                                                                                                                	|
| **removeObjectSkip**                 	| SObjectName, string, this is the name of a SObject from the custom setting.     	| AsyncTriggerArc 	| Clears the bypass for a specific SObject.                                                                                                                                	|
| **removeTriggerSkip**                	| apexTriggerName, string, this is the name of a trigger from the custom setting. 	| AsyncTriggerArc 	| Clears the bypass for a specific trigger.                                                                                                                                	|
| **removeEventSkip**                  	| eventName, string, this is the name of an event from a custom setting.          	| AsyncTriggerArc 	| Clears the bypass for a specific trigger event.                                                                                                                          	|



## AsyncTriggerArcProcessInfo

An instance of this class holds information about specific process. Calling the AsyncTriggerArc.getProcessesExecutionInformation() will return a map where the key is a process name and the value is an instance of this class.

```java
...
 Map<string, AsyncTriggerArc.AsyncAsyncTriggerArcProcessInfo> processesInfo = AsyncTriggerArc.getProcessesExecutionInformation();
...
```

### Public Properties
| Name        	| DataType 	| Description                                                  	|
|-------------	|----------	|--------------------------------------------------------------	|
| status      	| string   	| The status of the process, possible values: Executed, Failed 	|
| processTime 	| decimal  	| The time in milliseconds the process took to finish.         	|
|             	|          	|                                                              	|