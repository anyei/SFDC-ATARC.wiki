# ATARC Bible

The following are the rules which are an extension of apex best practices (https://developer.salesforce.com/page/Apex_Code_Best_Practices) in order to max optimize a transaction hence a better performance.

A big organization with many business units asking and submitting requests and enhancements may push developers wanting to do a good job in the back end to put a lot of spaghetti code ( I don't want to point out fingers when i see a bad implementation because i understand business is fast pace moving and wants results in lighting frame time hence reducing assessment and even development time and a good solution takes some time to develop ).

By having a trigger framework flexible enough where the business logic is 100% isolated from the trigger implementation (in this case featuring ATARC) along with mindset and a set of rules to follow to assure the architecture that when developing a solution within salesforce which requires code developers will stick to best practices, is a good starting point so that developers focus more on the business logic itself as the framework is already built.

The following is a list of rules developers should follow:

### 1- Before Triggers

#### DON'T

* DML Statements (insert, update, delete)
* Submit approval process
* Http Callouts
* Chatter Posts
* Email Notifications

#### DO
* Record validations (addError calls)
* Assign value to a record's field.


### 2- After Triggers

#### DON'T 
* Record validations (add error calls, actually they wont work if "async" feature is set using atarc framework, "async" feature is not set they will work, but the ideal is that processes attached to "before" events handle the validations).


#### DO
* Record validation only when not using "async" feature
* Submit approval process only when not using "async" feature.
* DML Statements (insert, update, delete) "async" feature.
* Http callouts "async" feature.
* Chatter post "async" feature.
* Email notifications using "async" feature.


