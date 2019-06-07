This page is intended to be a general summary of the site's functionality for developers.

Javul.org is basically a generic task-management system which allows people to create focus areas called 'Units'. Units can have their own objectives and tasks. The goal is to make it easy for people to collaborate and work together on achieving common goals in their areas of interest.

Most of the content below was written by the first web development team. More detailed documentation about the site will be available later.

### Login and Create account
User can access unit, objectives, tasks and issues after registering. User can create an account at
http://javul.org/register
User can login into system at http://javul.org/login

### Units
* User can show all units by clicking on “Units” on header menus.  User can search unit using certain criteria like category, unit location
* User can create new unit using “ADD UNIT” button on unit listing page and also by clicking “+ UNIT” button on header menu
* User can see unit details by clicking on “Unit Title”
* User can edit unit using pencil icon on unit details page.
* User can add unit in his/her watchlist by clicking on eye icon on unit details page.
* User can add/donate funds to Unit by clicking FUNDS + icon on units listing page.

### Objectives

* User can show all objectives by clicking on “Objectives” menu from header menus.
* User can create new objective under created units by clicking on “ADD OBJECTIVE” button on objective listing page.
* User can view objective details by clicking on Objective Name link.
* User can edit objective details by click on pencil icon on objective details page.
* User can add objectives in his/her watchlist by clicking on eye icon on objective details page.
* User can add/donate funds to Objective by clicking FUNDS + icon on objectives listing page.

### Tasks

* User can show all tasks by clicking on “Tasks” menu from header menus.  User can search tasks using certain criteria like task skill and task status.
* User can create new task under created objective by clicking on “ADD TASK” button on task listing page.
* User can view task details by clicking on “Task Name” on task listing page.
* User can edit task details by clicking on pencil icon on task details page.
* User can add tasks in his/her watchlist by clicking on eye icon on task details page.
* User can add/donate funds to Task by clicking on FUNDS + icon on tasks listing page.

### Issues

* User can show all issues by clicking on “Issues” menu from header menus. 
* User can create new issues under unit/objective/task by clicking on ‘ADD ISSUE’ button on issues listing page.
* User can view issue details by clicking on “Issue Title” on issues listing page.
* User can edit issue details by clicking on pencil icon on issue details page.
* User can add/donate funds to Issue by clicking on FUNDS + icon on issue listing page.

### Top Menu
After login into system user can find links on header menu
* Alerts: User will find all notifications. 
* Watch lists :   User can find all units/objectives/tasks/issues which is added in his/her watchlist
* My Contributions: Here user can see all logs of that logged in user.
* My Tasks: User can see all Bided tasks and Assigned task to user.
* Inbox: User can send/view mail sent by other users.
* My Profile: User can view profile details and all his/her created unit/objectives/task.
* Account Settings: User can edit his/her details on this page and also user can turn on/off notification alerts. 
* Logout: User can logout from system by clicking on this link.

### Forum
User can add new thread under Unit/Objective/Task /Other Discussion by clicking on FORUM link on unit information details page.

### Chat
User can chat with users by clicking on CHAT link on unit information details page. 

### Wiki
User can see all wiki details by clicking on Wiki link on unit information page. User can create new page by clicking + New Page on header. User can view all recent changes of wiki pages by clicking on Recent Changes on header. User can see all pages of wiki by clicking on List all pages on header.

### Donations
A logged-in or anonymous user can donate to Javul in different ways. Money can go to a user, a Unit, an Objective. IT can also go to a general purpose Javul account where funds can be internally routed in different ways.

## Laravel
You can learn laravel using below link: https://laravel.com/docs/5.2/
You can check route.php file here you will find all the route and change accordingly.
You can find all function in files under controller folder. Like if you want to change any Unit-related change then you will find all function under UnitsController.php