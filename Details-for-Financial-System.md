**(under construction)**

This page shows more details about the financial transactions on the website.

Aspects of the financial system:
* Logging
* Performing actual transactions
* Maintaining records (total send/received, current balance etc)

The system should make it easy to display reports with the most simple queries (to reduce DB load)

Notes:
* Any funds donated will be from either a Javul user account or anonymous (so account creation on Javul is not needed for donating). Funds rewarded will be to Javul users only.
* A few DB tables will be used for the financial system
** Financial transaction logging table which will record all transactions. Fields are:
Date/Time | Amount (US$) | Action (incoming/outgoing) | Initiator Type (Javul user, anonymous, Javul) |  Initiator's User ID (if applicable) | Target Type (Unit, Objective or User) | Action
