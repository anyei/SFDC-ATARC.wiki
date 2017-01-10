### Custom Setting AsyncTriggerArqSettings

The custom setting AsyncTriggerArqSettings is a key player in the overall architecture of ATARC as is the source from where the engine will get the trigger subscriptions or better said what process will run on which trigger at what particular event. In other words, you need this to define a process to run. 

Each field in the custom setting is tight to a particular ATARC feature and plays a role (except the "Description" field, it is just to provide a brief description of the process/apex class).

So the following table gives you an idea of how this custom setting looks with records:


| name | ApexHelperClassName | SObject | ApexTriggerName | Event | IsActive | isAsync | Order | breakIfError | DependsOn |
|---------------------------|---------------------|-------------|--------------------------|--------------|----------|---------|-------|--------------|-----------|
| NameChanger1.0 | NameChanger | Opportunity | OpportunityBeforeTrigger | BeforeInsert | true | false | 1 | true |  |
| WinProbabilityCalc | ProCalculator | Opportunity | OpportunityBeforeTrigger | BeforeInsert | true | false | 2 | false |  |
| ComplexNotificationCenter | ComplexNotifyier | Opportunity | OpportunityAfterTrigger | AfterInsert | true | false | 1 | true |  |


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
Name of the helper class with the functionality (code) that will be executed by ATARC from within the specified trigger. This apex class must exist in the org and it must implement the interface AsyncTriggerArc.IAsyncTriggerArc. (this is what we call the process as you can think of this as a unit of work). 

##### SObject
The name of the SObject related to the apex trigger specified. ATARC use this along with the apex trigger name and the event to determine to run the process.

##### ApexTriggerName 
The name of the apex trigger. ATARC use this along with the sobject name and the event to determine to run the process.

##### Event 
A value represents the trigger event the process will run on. The possible options are the following (**cannot combine them**):
AfterInsert
AfterUpdate
AfterDelete
BeforeInsert
BeforeUpdate
BeforeDelete

