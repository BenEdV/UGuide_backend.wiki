The StudyLens backend has 2 important modules. The API module contains code for the public-facing General API. This API allows third parties to deliver new information to the system. The Connector modules are code structures that have been implemented within StudyLens to draw information from external systems and translate them to a format which can be connected to the internal General API.

The process for adding information via the General API follows a procedure
- Add the exam
- Add the persons
- Add the results (this requires that the exam and persons exist)

The General API will handle linking the persons to users within the StudyLens system. This is done by providing information such as name, student id and mail address to the Person entity to reconcile it with the information of the users in the StudyLens system.