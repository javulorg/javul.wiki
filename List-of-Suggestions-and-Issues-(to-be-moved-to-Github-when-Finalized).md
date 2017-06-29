Temporary holding place for Issues before they are moved to Issues list. Need to give priority in case its lower priority.

1. SuperAdmin rights. Certain things can only be done by Superadmin (I think), like categories approval
DB edit to set super admin user? (according to user ID)

2. Account age on User profile. User profile shows account age as a date. We want the page text to say: Account created:" and then just list the date (no time). For example Jan 5, 2017. And then show. Account age: 6 hours. For long periods we want to break it down e.g. just now   (if less than 60 seconds)
1 min 6 sec
1 hour
1 day 6 hours
1 month 6 days
1 year 5 months

3. Login screen: In user login, change "enter email" to "Username / Email address"

4. Labels for some Text fields: In web fields for user reg and login, show the Labels outside of the text boxes in small font with some vertical separation

5. User registration. Username check (various issues)
* When I try to register a username, I type 'Ed' and it says the username must be atleast 6 chars long. I would like to change this limit to 2 characters. 
* Also this check only works when I submit the form. It should work "live" just like it does for "This username already exists in our system". 
* When username contains the word "javul", we are shown an alert that says "this username already exists...". The first thing to notice is grammar so change the alert from "The username already exist in system." to: "This username already exists in the system."
Next the alert is actually incorrect. The alert should actually be something like "this username is not allowed". The relevant place in code where this alert is generated: https://github.com/javulorg/javul/blob/master/resources/views/auth/register.blade.php#L164

I would like to disable this rule (so we can allow Javul in the username). Same is true for any username containing the word "admin". This rule is OK but the alert that disallows the username should say "Usernames cannot contain the word 'admin'"
* Now we need to check what happens if we actually try to register a username that already exists.

6. "Remember me" login needs to be long, as long as possible. Cookie expire, maybe 30 days. Timer resets back to 0 on every visit (if possible). Or implement a standard way so user stays logged in

7. Create system for Email confirmation. So wherever a username enters their email (either user registration or later in account settings), we want to send a confirmation email. Confirmation link expires in 72 hours. When email link is clicked, this sets a flag in the system for email confirmation. User can re-send confirmation email if not confirmed yet.

8. Account Settings. Change tab name from "Settings" to "Alert Settings". Set email alerts to ON for default, for watched items and Inbox. Hide On-site alert Column (because it cannot be changed so we dont need to show it) and insert a note in that tab that says "On-site alerts will always be generated for the above activities".

9. Submits for both user registration and item edits are taking a long time (a few minutes). Possibly temporary, could be due to server load but need to check.

10. Task Creation Estimated time. In Task Creation, estimated time From and To should be blank by default.

11. Issues list. Need to show Issue Title first: http://javul.org/issues  Check other fields for the best order.

12. Issue cannot be added to watch list. Add functionality for this like other watched items and test all watchlist related functions (add or remove from watchlist, check notification emails)

13. Edit of existing issues leads to error (Column 'file_attachments' cannot be null). Remove this requirement as file attachments is optional.

14. Notification should not be generated for this activity: User ABC creates an objective or Task and they get an email. Turn off this email.

15. Do site-wide search for this email (aadhyatechnologies34 at gmail..) and replace it with "notifications@javul.org". I got two emails with the 'aad...' emails address for the above activities (Task Created, Objective Created)

16. Are notifs emails generated twice for Objective and Task edits? .. Please check. We need only once.

17. Notif emails need to get rid of Grey box at bottom with Twitter, etc. Also get rid of the big Orange bar at top. 

18. Inside email "Manage Alert Setting" link goes to 404.  Also change text of this link to "Manage Alert Settings"

19. Notif email is addressed wrongly. It says "hi [name of user who did the activity]", instead of "hi [User who has the item on the watch list]".

20. Add note at bottom of all Notif emails: "You are receiving this alert because you [added an item to your watchlist]"
[] = whatever action was done by the user to enable that alert. On the Wiki, please create a list of all possible notification emails so we can keep track of them.

All the above applies to all notif emails (Objective, Task, check any others)

==Lower Priority (for later when all significant bugs are fixed)==
1. (lower priority for later on) Implement Dark Theme for the site. The theme can be set in a logged-in user's account settings.