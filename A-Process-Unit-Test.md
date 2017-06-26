## How to test an atarc process.

Let's assume there is an opportunity trigger with the atarc engine running.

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
    
    protected override void action(SObject oldRecord, SObject newRecord, AsyncTriggerArc.AsyncTriggerArcContext triggerContext){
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

The following is the test class for the class above:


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
        
        //Register the atarc process with the custom setting.
        List<AsyncTriggerArqSettings__c> testSettings = new List<AsyncTriggerArqSettings__c>{
            new AsyncTriggerArqSettings__c(Name='Update Renewal Date',SObject__c='Opportunity', ApexHelperClassName__c='UpdateRenewalDate',
                                           Event__c='BeforeUpdate',IsActive__c=true,Order__c=1, isAsync__c=false)
         };
                    
         insert testSettings;
        
        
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
