## tests
This means that a concept is tested by the question. If a user gives a correct answer it shows that they have proficiency in the concept.
- Activity: `question.multiple_choice`
- Construct: `concept`

### Properties
| Key | Type | Details |
| --- | ---- | ------- |
| `value_pairs` | Dictionary | The keys of the dictionary are the answer ids, the values are the score the user receives for giving the answer. The values should be non-zero and the value of the correct answer must be greater than or equal to other values |

## exhibits
This shows that an incorrect answer is exhibiting a misconception held by the user.
- Activity: `question.multiple_choice`
- Construct: `misconception`

### Properties
| Key | Type | Details |
| --- | ---- | ------- |
| `value_pairs` | Dictionary | The keys of the dictionary are the answer ids, the values are the score the user receives for giving the answer. The values should be non-zero and the correct answer must not be present in the keys |

## teaches
This means that a concept is taught by the material. Completing the activity should help in users learning of the subject.
- Activity: `material`
- Construct: `concept`

### Properties
| Key | Type | Details |
| --- | ---- | ------- |

## remedies
This means that a misconception is remedied by the material. Completing the activity should help explaining the issues with the misconception.
- Activity: `material`
- Construct: `misconception`

### Properties
| Key | Type | Details |
| --- | ---- | ------- |