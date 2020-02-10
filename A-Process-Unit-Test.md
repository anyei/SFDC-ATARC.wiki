## How to test an atarc process.

### Option 1 - Custom Metadata Type Record existing in the sandbox/production environment

* Let's assume there is an opportunity trigger with the atarc engine running.

```java
/* Created By : anyei
 * Created Date: 6/25/2017
 * ATARC Trigger 
 */
trigger ATARCOpportunityTrigger on Opportunity (before insert, before update, before delete, after insert, after update, after delete, after undelete) {
 new AsyncTriggerArc(trigger.isBefore,trigger.isAfter,trigger.isInsert,trigger.isUpdate,trigger.isDelete,trigger.isUndelete,trigger.new,trigger.old,trigger.newmap,trigger.oldmap).start();
    
}
```

The following is an apex class use as an atarc process.

```java
/*
 * Created By : anyei
 * Created Date: 6/24/2017
 * ATARC Process: Update Renewal Date
 */ 
public class UpdateRenewalDate extends AsyncTriggerArc.AsyncTriggerArcFEAProcessBase {
    
    protected override void filter(SObject oldRecord, SObject newRecord, AsyncTriggerArc.AsyncTriggerArcContext triggerContext){
        Opportunity oldOppty = (Opportunity)oldRecord;
        Opportunity newOppty = (Opportunity)newRecord;
        
        if(oldOppty.Renewal_Approved__c != newOppty.Renewal_Approved__c && newOppty.Renewal_Approved__c == true && newOppty.Renewal_Date__c != null)
        {  
            newOppty.Renewal_Date__c = newOppty.Renewal_Date__c.addDays(55);
           triggerContext.debug('Updating renewal date');
        }
        
    }
  
}
```

And there is a custom metadata record in the sandbox/production environment already there, should look like as follow:


| Label | ATARC Process Setting Name                      | ApexHelperClassName | SObject     | Event        | IsActive | IsAsync | Order | DependsOnSuccess | DependsOnFailure | Debug | DebugLevel | breakIfError | Isolate
|---------------------------|---------------------------|---------------------|-------------|--------------|----------|---------|-------|------------------|----------------|-------|------------|--------------|--------------|
| Update Renewal Date | UpdateRenewalDate            | UpdateRenewalDate         | Opportunity | BeforeUpdate | true     | false   | 1     |                  |                | true  | DEBUG      | false        | false |

* The following is the test class for the class above, all it does is in the setup method creating an opportunity record with the desired field values, and it has a test method to run the specific test case desired:

```java
/*
* Created By: anyei
* Created Date : 6/25/2017
* Tested Class : UpdateRenewalDate
* Tested ATARC Process: Update Renewal Date
*/ 
@isTest
public class UpdateRenewalDateTest {
    
    @testsetup static void setup(){
        
        Opportunity oppty = new Opportunity(Name='Opportunity 1',CloseDate =date.today().addDays(1), Renewal_Date__c=Date.Today(), StageName='Identify');
        insert oppty;
    }


    //test the functionality
    @istest static void RenewalApprovedDateUpdate(){
        Opportunity oppty = [select id, Renewal_Approved__c from opportunity limit 1];
        oppty.Renewal_Approved__c = true;
        
        test.starttest();
        update oppty;
        test.stoptest();
        
        oppty = [select Renewal_Date__C from opportunity limit 1];
        system.assert(oppty.renewal_date__c == date.today().adddays(55), 'Renewal date is not expected, current :  '+oppty.renewal_date__c);
    }
    
   
}
```

Since the custom sandbox/production environment where the test is running already has the custom metadata type record the test class doesn't have to do anything about it rather just focus on the records and test scenario it wants to do.
