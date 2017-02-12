#Requirements
##Functional Requirements

###User Expirience
A user must be able to:
* Report the earning of points. Includes value and reason.
* Report the spending of points. Include value and reason. 
* View Transaction History

##1.1.0 Requrements

* App remembers reasons to spend points and shows them in a list to click on. For example, If I were to earn a point by swimming 20 laps, the first time, I would enter it into the system. the next time, I could select from a list of past transactions.

#Design

##Technologies
###Android SDK
For main framework of app.

###Shared Preferences
* For storing current balance

###SQLite
*Storing past transaction history

Transaction Schema
* id
* type: {INCOME,EXPENSE}
* date:
* value:
* details:

Operations

To get history
* Select * from Transaction 

To get things to purchass
* Select * from Transaction where type = EXPENSE

To get things to earn points through
* Select * from Transaction where type = Income

To insert into Transactions
* Insert Command




