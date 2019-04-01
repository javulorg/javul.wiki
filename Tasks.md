Also import from here: https://github.com/javulorg/javul/wiki/List-of-Suggestions-and-Issues-(to-be-moved-to-Github-when-Finalized)

1. Fix Task management system (task creation, edits, approval, bidding, assignment, submit, completion, task awards)
2. Check/make changes to 'Bid Now' page
3. Signup email: If an email was used at the time of sign up, they should get a Welcome email. Implement email verification (randomized link click which verifies the email) and resend email verification if not received.
4. Search bar not showing up for User when not logged in (interface should be the same when possible)
5. Check Task management stages and the order they appear in when editing a task, or when searching for tasks. https://javul.org/tasks - should 'approval' be removed and go straight to 'open for bidding' ? Change 'in progress' called 'work in progress'. Need to change 'Completion Evaluation' to .... 'Completed - Awaiting Evaluation'
6. Update page title for Skill search results - https://javul.org/job_skills/b1g8GW8exJ - (tasks page, and click on any specific skill) e.g. 'Tasks with skill 'ABC''
7. When creating a Task, the times shown should be only shown for days (specifying Hours and minutes is not needed). For example Jan 5 can be set as the date of completion and the midnight of that day will be the time that the system checks.
8. Save login indefinitely (currently it expires after a short time e.g. 1 hour).
9. Editing user wiki pages: Add option to allow/disallow editing of user wiki pages by other users - https://github.com/javulorg/javul/issues/86 (see second comment)
10. https://www.javul.org/site_admin (login with Admin rights). First, the 'Site Admin' link needs to appear for anyone who has Admin rights. Link can be at the bottom of the site. Also need to think about how to handle this interface, while allowing multiple people to work on improving it. Or leave editing rights with one person but we can then have people give suggestions on a forum (might be enough for this). Need a way to import the tree structure, possibly from an XML file or other tree structure. Search for a commonly used Tree structure creation tool.
11. Add Search functionality to Skills and Areas of Interest - Some details here:  https://github.com/javulorg/javul/issues/101#issuecomment-475925502

Minor
1. How to deal with Dots in gmail addresses? A user can create multiple accounts using the same gmail. https://github.com/javulorg/javul/issues/125 -- Check other other websites deal with this and then implement the fix - 

Issues:
1. HTML code shows up in Diffs. Should we show that or use some kind of color highlight to represent white space such as P tags and such? Or maybe the diff should render the HTML code as it is so we dont see any P tags and we see the result of those tags. This will make it consistent with the Rich text editor. https://github.com/javulorg/javul/issues/118 - note that Diffs are shown for many edits such as those for Units, Tasks, Objectives, Issues etc.
2. Create wiki page on Financial Functions with Info from: https://github.com/javulorg/javul/issues/66
