# Database requirements
* The data in the old database should not be lost in the new database.
* The group has not been given a budget for this project, therefore it's preferable to use a solution free of cost.
* The database service should be available under a 2 week period.
* The database should be able to store the old data as well as at least 15,000 applications.

The group identified that the application could be completed with either SQL or NoSQL, both technologies have options which satisfy the requirements. Since the data from the old database would have to be migrated either way, the group found no significant advantage in either technology. In the end the group decided to go with Heroku postgres(SQL), here are some advantages:
* Easy to use along with the chosen frameworks, there are well developed libraries.
* Free cloud storage options.
* Since data being provided are already in SQL-structured
* The data not SEMI-structured witch is an advantage using No-SQL

To merge the old database data to the Heroku postgres the group will use Panda with the help of the following [guide](https://pythontic.com/pandas/serialization/postgresql).