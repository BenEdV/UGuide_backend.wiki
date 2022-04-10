# Exams
## exam

### Properties
| Key | Type | Details |
| --- | ---- | ------- |
| `max_score` | Integer | The maximum score that can be achieved for the exam. This should be the sum of the `max_score` properties for the question objects that are related through `exam_question`. |

# Questions
## question.multiple_choice
A multiple choice question where only one answer is marked as correct.

### Properties
| Key | Type | Details |
| --- | ---- | ------- |
| `max_score` | Integer | The score achieved for selecting the correct answer.
| `body` | String | The body of the content that is necessary to answer the question.
| `prompt` | String | The prompt given to which the answer directly answer.
| `answers` | Array | Answer objects with keys `id`, `body`, `correct`, and `remote_id`.

# Materials
## material.file.factsheet
A factsheet with text and/or diagrams detailing a concept. In the attachments of the activity should be a file of type `pdf`.

## material.file.slides
A file with a list of slides presented at a lecture. In the attachments of the activity should be a file of type `pdf`.

## material.video
A video that the user can watch on a website

### Properties
| Key | Type | Details |
| --- | ---- | ------- |
| `url` | String | The url where the video can be watched.
| `start_time` | String | The begin time in the video for the relevant information given in `MM:SS`.
| `end_time` | String | The end time in the video for the relevant information given in `MM:SS`.

## material.book

### Properties
| Key | Type | Details |
| --- | ---- | ------- |
| `isbn` | String | The unique ISBN number for the book.
| `authors` | Array(String) | The names of the authors of the book.
| `publish_date` | Date | The date this book was published.
| `edition` | String | The edition of the book to be used.

## material.book.chapter

### Properties
| Key | Type | Details |
| --- | ---- | ------- |
| `index` | String | The index for the chapter for example `1.3` or `5`.
| `start_page` | Int | The page on which the chapter starts.
| `end_page` | Int | The page on which the chapter ends.
