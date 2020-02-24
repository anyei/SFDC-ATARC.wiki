# ATARC BIBLE

The following are the rules which are an extension of apex best practices (https://developer.salesforce.com/page/Apex_Code_Best_Practices) in order to max optimize a transaction hence a better performance.

A big organization with many business units asking and submitting requests and enhancements may push developers wanting to do a good job in the back end to put a lot of spaghetti code ( I don't want to point out fingers when i see a bad implementation because i understand business is fast pace moving and wants results in lighting frame time hence reducing assessment and even development time and a good solution takes some time to develop ).

By having a trigger framework flexible enough where the business logic is 100% isolated from the trigger implementation (in this case featuring ATARC) along with mindset and a set of rules to follow to assure the architecture that when developing a solution within salesforce which requires code developers will stick to best practices, is a good starting point so that developers focus more on the business logic itself as the framework is already built.

The following is a list of general rules developers should follow:

### 1- Before Events 

#### DON'T

* DML Statements (insert, update, delete)
* Submit approval process
* Http Callouts
* Chatter Posts
* Email Notifications
* Any type of notifications
* Any type of actions that could trigger anything in an external system

#### DO
* Record validations (addError calls)
* Assign value to a record's field (field updates)


### 2- After Events

#### DON'T 
* Record validations when using "async" feature, the ideal is that processes attached to "before" events handle the validations (add error calls wont work if "async" feature is set using atarc framework ). 
* Field updates (this actually throws an error) 


#### DO
* Record validation only when not using "async" feature if it is extremely necessary.
* Submit approval process only when not using "async" feature if you want the users to see any approval process error. If you don't care if when submitting a record for approval you get validation errors then you can make the process async to submit the approval process.
* DML Statements (insert, update, delete) always ideally with "async" feature.
* Http callouts ideally with "async" feature.
* Chatter post ideally with "async" feature.
* Email notifications ideally with "async" feature.
* Any type of notifications ideally with "async" feature
* Any type of actions that could trigger anything in an external system ideally with "async" feature.


# ATARC IMPLEMENTATION BEST PRACTICES


### Triggers

* One trigger per object is enough. The trigger should be attached to all the events:

```java

trigger ATARCOpportunityTrigger on Opportunity (before insert, before update, before delete, after insert, after update, after delete, after undelete) {
    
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
    
    atarc.start();

}
```

* If more than one trigger, do not attach two triggers to the same event


### Atarc Processes
* Atarc Process (apex class extending the AsyncTriggerArc.AsyncTriggerArcFEAProcessBase or AsyncTriggerArc.AsyncTriggerArcProcessBase  abstract classes) should be focus on a single responsibility. This way you will be able to have full control over any feature (let's say an atarc process that sends email notification can be easily turn off if we want to turn off the notifcation temporarily without worrying about other stuff that could be in the code).

* Use atarc's trigger context variable always in order to access the records being processed and more triggers variable.

* Use atarc's trigger context **debug** method always to print to the debug log. 

```java
//using FEA pattern base class, this can also be done using the regular base class
public class OpptyScoreCalculationProcess extends AsyncTriggerArc.AsyncTriggerArcFEAProcessBase {
    
    Set<id> oppties = new Set<id>();

    protected override void filter(sObject oldRecord, sObject newRecord, AsyncTriggerArc.AsyncTriggerArcContext triggerContext){
      Opportunity oldR = (Opportunity)oldRecord;
      Opportunity newR = (Opportunity)newRecord;

      //called one time per each record
      if(oldR.stageName != newR.StageName)
          oppties.add(newR.Id);
    }
    
    protected override object execute(AsyncTriggerArc.AsyncTriggerArcContext triggerContext)
    {  
       
         //this is printed to the log if "debug" is checked for the current process
          triggerContext.debug('Total amout of opportunities meeting the criteria ' + oppties.size());
        
       return null;
        
    }
    
    protected override void action(sObject oldRecord, sObject newRecord, AsyncTriggerArc.AsyncTriggerArcContext triggerContext){
      //called one time per each record
    }

}
```
* Use AsyncTriggerArc.debug from helpers classes whenever is needed to try to write to the debug log from outside. this will behave as triggerContext.debug. This means that if this helper is called from an atarc process, the debug flag from the process can control the output to the debug log.

```java
public class DummyHelper {
    public static void Calculate(){
        integer result=1+2;
        AsyncTriggerArc.debug('this is the result = '+result);
    }

}
```

* If you want to make sure an atarc process has ben executed successfully before running another process, call **setFailed** method if the result of the atarc process is not the expected within the **execute** method. 

```java
//FEA pattern base class, this can be done using the regular base class as well
public class OpptyScoreCalculationProcess extends AsyncTriggerArc.AsyncTriggerArcFEAProcessBase {
    
    Set<id> oppties = new Set<id>();

    protected override void filter(sObject oldRecord, sObject newRecord, AsyncTriggerArc.AsyncTriggerArcContext triggerContext){
      Opportunity oldR = (Opportunity)oldRecord;
      Opportunity newR = (Opportunity)newRecord;

      //called one time per each record
      if(oldR.stageName != newR.StageName)
          oppties.add(newR.Id);
    }
    
    protected override object execute(AsyncTriggerArc.AsyncTriggerArcContext triggerContext)
    {  
       if(oppties.size() <= 0){
          //allways do this if the operation will not give the correct result.
          triggerContext.setFailed();
        }  
        
       return null;
        
    }
    
    protected override void action(sObject oldRecord, sObject newRecord, AsyncTriggerArc.AsyncTriggerArcContext triggerContext){
      //called one time per each record
    }

}

```
* When using async processes **avoid** going beyond 4 level of async (queueable) chaining since salesforce has a hard limit of 5 async depth, the sixth attempt of depth will throw an error.

* More like a recommendation, try to put a sufix to your atarc classes like HashGenerator_AP, that way you can easily identify them just by convention.






