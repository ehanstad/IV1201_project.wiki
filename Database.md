The group identified that the application could be completed with either relational- or document-based solutions, both technologies have capabilities which satisfy the requirements. Since the data from the old database has to be migrated, and there is no need to store semi-structured data, the group found no significant advantage with switching to a document-based solution. In the end the group decided to go with **Heroku PostgreSQL**, here are some advantages:
* Easy to use along with the chosen frameworks, there are well developed libraries.
* Free cloud storage options.
* Simpler migration since data being provided is already SQL-structured.

## Migration
To merge the old database data to the Heroku PostgreSQL the group will write a Python script using the libraries SQLAlchemy, Pandas and Psycopg. The plan is to connect to the old database with SQLAlchemy and copy the content to Pandas DataFrames. Then connect to the new database and insert the DataFrames to the appropriate tables. This strategy was developed with the help of the following [guide](https://pythontic.com/pandas/serialization/postgresql). The group chose this approach because of the simplicity in working with the Python libraries mentioned above.

## Incomplete user accounts
The group has identified two types of incomplete user accounts in the old database. The first type is users lacking social security number and email. The second type is users lacking username and password.

For the first type users will be redirected to page when they login where they'll be forced to update their profile in order to continue to the rest of the application.

For the second type there will be an option for users to request to update their account by entering their email. The server will then send a link to the email with a unique link which will expire after a certain amount of time. The user will be able to use the link in order to update their account. This will be done using tokens.

## Database requirements
* The data in the old database should not be lost in the new database.
* The group has not been given a budget for this project, therefore it's preferable to use a solution free of cost.
* The database service should be available under a 2 week period.
* The database should be able to store the old data as well as at least 15,000 applications.