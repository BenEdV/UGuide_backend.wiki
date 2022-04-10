# Databases
UGuide uses two databases to store its data.

## Postgres
The postgres database is used to store Users, Constructs, Collections and other information directly used by UGuide. This is interfaced by SQLAlchemy.

## MongoDB
The LRS is managed by the open source [LearningLocker](https://www.ht2labs.com/learning-locker-community/overview/). LearningLocker uses MongoDB for its database. UGuide allows access to LearningLocker for adding and retrieving learning statements with xAPI compliance. For more advanced querying and improved performance UGuide utilizes direct communication with the underlying Mongo database.

# Extensions
UGuide uses two extensions: Celery and SQLAlchemy.

## Celery
UGuide uses [celery](https://docs.celeryproject.org/en/stable/index.html) for scheduling tasks. In `docker-entrypoint.sh` the celery worker is started which communicates with the main Flask application via a Redis backend. Tasks which the celery worker runs are found in `learnlytics/tasks`. These are then imported in other functions and can be called with
```python
celery_job.delay()
```
to defer the task to the celery worker or use
```python
over_three_hours = datetime.now(tz=pytz.timezone("Europe/Amsterdam")) + timedelta(hours=1)
celery_job.apply_async(eta=over_three_hours) # run over ~3 hours
```
to specify a time for the task to be run.

## SQLAlchemy
UGuide uses [sqlalchemy](https://www.sqlalchemy.org) to interface with the postgres database.

# Logging
UGuide uses the built-in python [logging](https://docs.python.org/3/howto/logging.html) system to log actions. The configuration file is located at `logging.conf`. All logging files are found in the `log` directory. Connectors each have there own logging file and there are separate files for logging all the errors that occur during runtime. The Celery worker also has its own log file `log/celery.log` which is specified in `docker-entrypoint.sh`. On macOS it is recommended to use the Console to track these files.