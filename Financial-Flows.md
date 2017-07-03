Here's a simplified diagram of how the finances can work:

![image](https://user-images.githubusercontent.com/19337355/27256620-cabc7e62-5388-11e7-96a9-06d03141a828.png)

We can see:
* A logged-in user or anonymous person can donate in different ways using Paypal or BitCoin. These flows are shown by Black arrows. Every Donation that comes in goes to the main Javul BitCoin/Paypal account. Donation can be made to a specific Unit, Objective or User. It can also be made into the General Purpose fund.
* Once that donation is completed, transfer of funds can be done internally using the red arrows. For these internal transfers Paypal or BitCoin is not involved. 
* Here is an example scenario: An anonymous user donates $100 to a Unit ABC using BitCoin. What actually happens is that the BitCoin goes to Javul's main BitCoin account. So now we have $100 in Javul's main BitCoin account. In our database we record that $100 was donated to Unit ABC and the donation balance for Unit ABC is updated. From there we can assign $20 from the Unit's funds into a specific Objective that belongs to that Unit. The Objective can assign funds to a Task. When a user completes that tasks, they get an external payment using BitCoin/Paypal for completing that task. The $20 is transfered from the main Javul BitCoin or Paypal account to the user's BitCoin.

For now disable Paypal. We will focus on BitCoin. This can be the implementation plan.
* Implement an anonymous donation to a Unit. Assign funds to an objective and then to a Task and then to a user.