Overall looks good except for Activity points that may need the most changes but we can discuss.
Some I didnt check too thoroughly.... I suppose we can check as we go along (as its implemented).

Users table: Need 'geographic location' entry (city, state, country)

Activity points. 
Info from doc:
---------
We also want to keep statistics of all these things, e.g. Users with most activity points (lifetime and last 6 months)
Activity points should be tracked with the unit, for which they apply. For example a user can have 20 activity points in Unit 1, 50 points in Unit 2 and so on. On their user profile, the points are listed with the Unit for which they apply. A total of all activity points is also shown on their user profile.
----------
User profile can show:

	 Total activity points (last 6 months, lifetime)
	 Activity points by Unit:
		Unit 1     10 points
		Unit 2     5 points
		
	[Optional because its not in document]: Display activity points on user profile by activity type e.g.
	Task creation: 10 points, Task editing: 5 points
	Unit creation: 10 points.


	"Need to show users with most activity points" (last 6 months, and lifetime) so ....
	Site-wide: 
	User 1   100 points (last 6 months)        10 points (lifetime)
	User 2    80 points                   5


[Optional because its not in document]
 On Unit home pages:
    Most Active users last 6 months, lifetime
	User 1,  100, 50
	User 2,  50,  10

-----------------------------------	
	
archive tables ..? (to store deleted items). Can be duplicate of 'main' tables, but just '_archived' in the table name.


objective_importance_level ...
(I couldnt understand why user_id is there in the new objectives_importance table..?)
 can be merged to main objectives table, and that table can be deleted?
   importance_level int(10)    (initial value=1)

Similar for issues_importance table, can be merged I think.

tasks Table:
user completing the task will get activity points in all cases (even if $ reward is present)