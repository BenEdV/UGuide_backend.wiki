The backend is divided into two major systems architecturally: the Resources and the Models.
## Database
* SQL Database definitions
* Aggregation of database entries

## Model
* Communication with the database
* Logic/Algorithms
* Abort if request not found in database

## Resource
* Authentication
* Authorization (do not call current_identity() in the model)
* Entry sanitation
* Result validation

# Example

## Resource

```python
@ns.route('/mapconcept/<question_id>/<concept_id>')
@ns.doc(params={"course_code": "The code of the course",
                "question_id": "The id of the question",
                "concept_id": "The id of the concept"})
@ns.response(400, 'Bad Request')
@ns.response(401, 'Unauthorized')
@ns.response(404, 'Not Found')
class CourseConceptMappingConcept(Resource):
    """
    This class is the resource.py endpoint for a specific concept's concept 
    mapping for a question.
    """

    @auth_required()
    @ns.response(200, 'Success')
    def delete(self, course_code, question_id, concept_id):
        """
        Removes a mapping from the mapped concept lists for the given course, 
        question and mapping.
        - __:param *course_code*__: The code of the course to delete the mapping from.
        - __:param *question_id*__: The id of the question to delete the mapping from.
        - __:param *concept_id*__: The id of the concept mapping to delete.
        - __:return__: True
        """
        course = md.Course.get_code(course_code, required=True)
        question = md.Question.get(question_id, required=True)
        concept = md.Concept.get(concept_id, required=True)

        if authorize(course.collection, ["manage_collection"]):
            CourseConceptMappingsModel.delete_concept_mapping(question, concept)

```
Here the required entities for the call are retrieved. The BaseModel will abort the call if the entities are not found. Note that the resources use the `code` for the course instead of the `id`. The model should never cause 404 errors.
```python
course = md.Course.get_code(course_code, required=True)
question = md.Question.get(question_id, required=True)
concept = md.Concept.get(concept_id, required=True)
```

Here we check if the current user is authorized for the collection attributed to the course, for the set of permissions. If a new permission is to be created refer to [database](database). The `authorize` method will abort the call with a 401 error, if the currently logged in user is unauthorized. The `authorize` can also abort with a 404 error if a permission is not yet in the database.
```python
if authorize(course.collection, ["manage_collection"]):
```

Here the call is left to the model
```python
CourseConceptMappingsModel.delete_concept_mapping(question, concept)
```

### Fields
When the input of an endpoint is more than what fits in the endpoint name or the output is more than a status code we use fields. For input we create an expected fields definition
```python
mapping_fields = conceptsns.model(
    "data", {
        "concept_id": fields.Integer(required=True, example="1"),
        "concept_name": fields.String(example="Longen"),
        "exam_id": fields.Integer(example="1"),
        "question_id": fields.Integer(example="1"),
        "weights": fields.List(fields.Nested(weight_fields))
    })
```
By adding the decorator to the method definition
```python
@ns.expect(mapping_fields)
def post(self, course_id):
```
we require the posted data to take this form.

Similarly for return data we want to enforce a structure that the data has. We can write a fields definition
```python
id_fields = {
    "id": fields.Integer(),
    "title": fields.String(),
    "average_grade": fields.String(),
    "no_questions": fields.Integer(),
    "no_candidates": fields.Integer()
}
```
and then use 
```python
@marshal_with(id_fields)
def get(self, course_id):
```
SQLAlchemy object can be marshalled so we should not create a dictionary and fill it with fields from the entity and then marshal it, the middle step can be skipped
```python
id_fields = {
    "id": fields.Integer(),
    "name": fields.String(),
    "average_grade": fields.String(attribute="average"),
}

@marshal_with(id_fields)
def get(self, course_id):
    course = Course.get_code(course_code, required=True)
    return course
```
See [Flaskrest_plus documentation](http://flask-restplus.readthedocs.io/en/stable/marshalling.html) for further details.

## Model

The model should expect SQLAlchemy objects of the database entries.
```python
class CourseConceptMappings(object):  # pylint: disable=no-init
    """
    Contains a method for posting a new concept mapping, mapping from answers to concepts
    """
    @staticmethod
    def delete_concept_mapping(question, concept):
        """
        Removes a mapping from the mapped concept lists for the given course, test, 
        question and mapping.
        :param question: The question to delete the mapping from
        :param concept: The concept mapping to delete
        :return: 404 or nothing
        """

        answers = question.answers
        for answer in answers:
            value = md.ConceptValue.query.filter(and_(
                md.ConceptValue.concept_id == concept.id,
                md.ConceptValue.answer_id == answer.id)).one_or_none()
            if value:
                db.session.delete(value)
        db.session.commit()
        return 200
```