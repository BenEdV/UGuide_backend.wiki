Learnlytics uses a [Postgres](https://www.postgresql.org) database to store various information. All database definitions are found in the [learnlytics.database](https://gitlab.com/LearnLyticsUU/LearnLytics_backend/tree/develop/learnlytics/database) module. Here they are split up in submodules
* api
* connector
* authorization
* studydata

## Database initialization
The `init_db()` function found in [learnlytics.database.\_\_init\_\_](https://gitlab.com/LearnLyticsUU/LearnLytics_backend/tree/develop/learnlytics/database/__init__.py) will attach the application to the database located in the environment variable `SQLALCHEMY_DATABASE_URI` which is defined in [config](https://gitlab.com/LearnLyticsUU/LearnLytics_backend/tree/develop/config.py). The flag `new` can be set to create a new database, this is used in database creation scripts such as [create_metadb](https://gitlab.com/LearnLyticsUU/LearnLytics_backend/tree/develop/create_metadb.py). 

### Authorization
The authorization module expects there to be a set of permissions and roles in the database, to allow the resources to function. If the authorization tables of database are not initialized authorization functions such as:
```
if authorize(Course.get_code(course_id).collection, ["manage_collection"]):
```
will not run as the permissions table is empty. Therefore `init_authorization_db()` in [learnlytics.database.authorization.\_\_init\_\_](https://gitlab.com/LearnLyticsUU/LearnLytics_backend/tree/develop/learnlytics/database/authorization.__init__.py) should also be run when creating a new database.


## Usage
The database has a session member, this can be used to write and read things to and from the database.
```python
db.session.commit()
```
This commits all changes to the database.
```python
db.session.flush()
```
This flushes the entities in the backend to the database, this will create the fields that are determined by the database such as `id`. Until this is called a created entity will have `None` as `id`.