The authorization model consists of four entities:
* User
* Collection
* Role
* Permission

## Collection
A Collection is a unit for where a user can have a set of permissions. A Collection could be a faculty such as 'computer science' or a larger group such as 'beta sciences', each Course must be connected to a single Collection. These Collections are collected in a tree structure where a permission for a parent implies the same permission for its children. A studieadviseur could have permissions that are valid for a whole faculty.

## Role
A Role is a set of permissions that a group of users may share. A teacher would have a 'teacher' Role for the Collection of a course they are teaching. A user can have multiple roles, for example a user could be a 'student' for one course but a 'teaching assistant' in a separate course.

## Permission
A Permission is a granular way of allowing users to access information or perform tasks.

# Adding permissions
The list of permissions is found in the [initialization of the authorization model](https://gitlab.com/LearnLyticsUU/LearnLytics_backend/learnlytics/database/__init__.py).

# Checking permissions
In the modules that use authorization ensure that the you are checking the correct collection. All entities such as Exams and Concepts have globally unique ids for accessing them. It is therefore redundant to pass an `course_id` with an `exam_id` as one implies the other. This also makes it possible to access information that should not accessible, by giving the id for course that you have permissions for but an exam that you do not have permissions for. Exams have an associated collection through their course so use
```python
if authorize(exam.collection, ["see_exams"]):
```