### Initial Tasks 
* Create DB tables: Users, Site Activity Logging, Activity Points, Global Site Statistics, Unit, Objective, Task
* Create HTML/CSS based Skeletal structure for site showing Home page link, options to create U/O/T, Site search bar, and at bottom Global Site Statistics

###1. Functionality for editing and creating Units, Objectives, Tasks
* Make Creating/editing Interface for U/O/T

 ..** A creation/edit or other site activity has activity points that need to be assigned to the user who made them

..** sd

. *




..* Numbers are also added to Global Site Statistics as appropriate. Site activity is also logged in the Logging table.

* Test creation/editing of U/O/T (wiki features are not needed at this point).

..* Ensure that the object is created, activity points are assigned, site actions are logged, and in case of creation, Global Statistics are updated.

* Deletion of the object can be done only by Site admin and Unit Admin. Deletion will also update User activity points, Site log and Global site statistics.

..* For deletion, move the DB items to an 'archive' table so it can be restored by Site Admin if needed.

###2. Task Management System
*DB table and Create Task was created before.
*What actions can be taken on a task item, depends on its current state which is discussed in the document.
*Implement the task view according to each state, one by one starting from the first state 'Editable'.

###3. Issue Reporting and Tracking
Issues belong to the Unit in which they were created.
* Create DB table for Issues
* A link "Add an Issue" should exist for each existing Unit.
* Test creation and edit of an issue. Deletion of Issue is possible by Unit admin or Site admin. The deleted issue is sent to an archive table (it has the same fields as the Issue table but different name like 'issues_archive')

###4. Paypal and/or Stripe integration with the website
There are 4 different types of donations:
* VD1: Donate to Unit ( it will record into unit_fund with unit_id to donate or awarded and objective_id is null where fund_type is units). This button exists on every page of the unit (home page, Objectives, Tasks)
* VD2: Donate to Objective ( it will record into unit_fund with objective_id to donate or awarded and unit_id is null where fund_type is objectives). This button exists on an Objectives page.
* VD3: Donate to User ( it will record into user_fund with user_from_id and user_to_id with amount ). Appears on the User's profile.
* VD5: Donate for General purpose ( it will record into unit_fund with objective_id and unit_id is null where fund_type is general_purpose)

All donations are logged. All funds are deposited into the Javul Stripe account. In the database, the funds are recorded for whoever they belong to. Donations can be given by a site user, or by an external site visitor (no registration is needed). The person donating can choose to be anonymous for any donation. Calculations are performed according to the amount donated and numbers are adjusted.

Test by giving small donations of various types (donation by external user, site user) into different sinks (Unit, objective, User, General purpose). Verify the donation is logged, amounts are adjusted, anonymous/non-anonymous is treated as expected.

###5. Item Categories (create, edit)

###6. Activity Tracking / Statistics

###7. Globally accessible information

###8. Integrate FWC

###9. Adding wiki features to above items (edits of Units, Objectives, Tasks, Issues)
