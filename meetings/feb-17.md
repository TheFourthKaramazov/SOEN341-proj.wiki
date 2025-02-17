Team meeting - February 17, 2025

Purpose of this meeting was for Bran to show the rest of the team how to interact with the database.

Attendies: Bran Benny Chrix Malcolm mediis mint tropometrie

Frontend: 
* Bran setup how he thought the structure should be, feel free to redo it

Reminder: When you see the __init__.py file: Just placeholder files to tell python that when you're running scripts, it's so that it knows it's a module.

database.py:
* Initialization for the database
* Will create a new database if it's not there
* Caution: passing True to force_reset in init_db will delete everything
    * If you do need to delete something, just delete the database.db file that pops up. Warning do not do this as it will delete everything in the database. You can delete things individually by querying the database. Only delete the file if you know for sure you want to delete the entire database history. THIS IS PERMANENT.

    * It's only used for the Unit Test since with SQL, if you try to recreate a database, you get an error if the database still exists because the IDs have unique constraints on them which means no two entries can have the same ID. You will not be permitted to add someone else with the same ID. (this will eventually need error messages so the admin can know what went wrong)

api.py:
* If anything to the structure of the tables needs to be modified, let Bran know and he'll modify it
* Use pip install <package name> to install the missing packages.

* We will need a Requirements.txt file
    * We'll need to keep track of everything we pip install so that we can add to the requirements file

tests/
* Use the different test files as a template for future unit tests
* Example: Ensuring table 

Type in the following command:
sqlite3 app/backend/database.db
* You can now run queries to run test
    SELECT * FROM direct_messages;
    SELECT * FROM direct_messages WHERE USER_ID=4052025;

* For timestamp, frontend people will need to convert the timestamps to display correctly.
    * They are currently in the following format: 18:09:18.334953

* Main issue we'll run into with backend is package imports. 


* Quick frontend mockup from trompometrie:
    ![Frontend Mockup](images/screenshots/frontend_mockup.png)

Next sprint due on 2nd, need to be done by reading week.
* Would be good to be done by the Friday (February 28, 2025) so that we can get full marks.

