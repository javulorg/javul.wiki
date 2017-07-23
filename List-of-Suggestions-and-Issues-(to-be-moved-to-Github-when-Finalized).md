Temporary holding place for Issues before they are moved to Issues list. **Note**: Issues in this list do not have to be resolved unless they are first moved to the Issues list.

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

8. --

9. --

10. Task Creation Estimated time. In Task Creation, estimated time From and To should be blank by default.

11. Issues list. Need to show Issue Title first: http://javul.org/issues  Check other fields for the best order.

12. Issue cannot be added to watch list. Add functionality for this like other watched items and test all watchlist related functions (add or remove from watchlist, check notification emails)

13. Report a concern link at bottom of pages, not working.

14. On pages that have two buttons (submit and Cancel), highlight the 'Submit' button with green background etc, (like in Github)

15. View of a Wiki page needs login (fix so non-logged users can view the page). View of a forum post also requires login. Check all other possible views for login issues.

16. Notifications popup (Alerts link): Change title to Notifications and internal text to "No new notifications found"

17. I saw some notifications in my list for Units I am not watching. Its possible they are being triggered by the name of the item which is not what we want. Maybe add a notice that tells people why a certain item appeared in their watch list. Need to investigate. Create a task named 'test'. Add it to watch list. Now create various items like Unit, task and objective that contain the same name. Check watchlist.

18. Favicon logo icon on Mobile devices is the old version (checked on Android)

19. If I'm logged out and I click on the 'Edit' icon for a Unit, I am taken to the login screen. After that I should be redirected back to the URL that required the login. This needs to be fixed system-wide so all links requiring login redirect back to the original location.

20. Edit history for a Unit seems to be showing the wrong usernames. Edit any Unit and check the history. Also check for other items.

21. When adding a Unit, certain fields are required. If fields are required, this needs to be shown on the form (e.g. with an Asterisk). Test for other item creations too.

22. Creation of Unit: Not working as needed. For example add a new Unit. Just enter the name. It will now ask for certain fields. Enter the category. Even though Category is selected, its still showing the "missing" indication. So when fields are entered, the missing indication should go away if the new entry is valid.

23. User Wiki link for Recent changes is giving an error. e.g.: http://javul.org/users/ed_p/rWeZxyLpmx/wiki/recent_changes
What should be seen is something like a Unit's wiki Recent changes.

24. In a User Wiki, the link "+ New page" should only be visible to that user, not to other users or non-logged in users.



### Lower Priority 
(for later when all significant bugs are fixed)
1. (lower priority for later on) Implement Dark Theme for the site. The theme can be set in a logged-in user's account settings.

### Issues to Reopen later as needed
https://github.com/javulorg/javul/issues/64 - Chat attachments (low priority)
https://github.com/javulorg/javul/issues/4 - Notifications
https://github.com/javulorg/javul/issues/2 - Better way of recording Log activity items
https://github.com/javulorg/javul/issues/61 - Ability to delete Wiki pages