_This page is under development._

Details of Steps 7-9 from the Issue page: https://github.com/javulorg/javul/issues/66

Variables involved: 

* Global: funds_available, funds_awarded
* User: funds_balance, funds_awarded
* Unit, Objective: funds_balance, funds_awarded
* Task: financial_reward

A Unit has many objectives. An objective is completed when all of its tasks are completed.

Scenario 1: Someone donates $100 to Unit. They will actually donate e.g. 102 to cover for the fees but Javul receives the amount after fees are charged. This money $100 goes to Javul's main Paypal account.
Every Unit has a 'funds_available' database field. Now the Unit's 'funds_available' are now +100. This means increase current amount of that DB field by 100. Internally there is a Global database field 'funds_available' that is now +100. This is displayed at the bottom of the website in the page footer (funds available). This means the total funds available on the website for all Units and Objectives.

The idea is that funds in a Unit can be used for Objectives and Tasks within that Unit. Each Objective has a 'funds_available' database field, just like the Unit has. Someone assigns $30 to an Objective in that Unit. This is how it happens. When we click on 'add funds' for any Objective and there are funds available in that Unit (>0), we can see two options. One is the regular "Donate via Paypal". The other is a 'Transfer from Unit' button. There is a place to enter the money which has to be less then the Unit's funds_available. The person presses the Transfer button with $30 entered. The Unit 'funds_available' is now 70. The Objective 'funds_available' are updated to be 30.

Each Task has an 'financial_reward' database field. 
User A creates a task with $20 as the Financial reward (for completing the task)

Every user has a "Funds_balance" database field. User A completes a Task belonging to that Objective. After the task is completed by the User and approved by the Site admin, the Funds_balance is +20.
When this happens these three database fields get a +20: The Objectives 'funds_Awarded', Unit's 'funds_Awarded' and the Global website 'funds_awarded' (displayed in website's Footer).

Uptil now the money has remained in Javul's Paypal account. We're just internally assigning the owner of a special amount of funds.

"Withdraw" button inside a User's Account settings can allow them to transfer the amount they have in the 'funds_balance' from Javul's Paypal to their own Paypal account. They can enter the amount they want to transfer (0 to the maximum of Funds_available). Suppose they select 20 and transfer. So now $20 is sent to User's Paypal. Paypal fees for the transfer are paid by the User.
Their funds_balance is now 0$. The user's funds_Awarded is +20.

Scenario 2: Someone donates $30 directly to an Objective. The money goes to Javul's paypal account. The Objectives 'Funds_available' and global 'funds_available' is updated as +30. A Task is created with $20 and is completed by the user. The rest of the process is the same as above. Even in this case when the User is  awarded the money, the Unit's 'funds_awarded" will be +20.