The group identified that the application could be completed with either relational- or document-based solutions, both technologies have capabilities which satisfy the requirements. Since the data from the old database has to be migrated, and there is no need to store semi-structured data, the group found no significant advantage with switching to a document-based solution. In the end the group decided to go with **Heroku PostgreSQL**, here are some advantages:
* Easy to use along with the chosen frameworks, there are well developed libraries.
* Free cloud storage options.
* Simpler migration since data being provided is already SQL-structured.

## Migration
To merge the old database data to the Heroku PostgreSQL the group will write a Python script using the libraries SQLAlchemy, Pandas and Psycopg. The plan is to connect to the old database with SQLAlchemy and copy the content to Pandas DataFrames. Then connect to the new database and insert the DataFrames to the appropriate tables. This strategy was developed with the help of the following [guide](https://pythontic.com/pandas/serialization/postgresql). The group chose this approach because of the simplicity in working with the Python libraries mentioned above.

## Database requirements
* The data in the old database should not be lost in the new database.
* The group has not been given a budget for this project, therefore it's preferable to use a solution free of cost.
* The database service should be available under a 2 week period.
* The database should be able to store the old data as well as at least 15,000 applications.