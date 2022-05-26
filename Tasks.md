Welcome to the pbp-technical-assessment wiki! Outlined below are the tasks I would like you to accomplish for this technical assessment.

## Tasks

I have provided an API contract for the various routes I would like you to write the logic for. All of these routes have been scaffolded in [app.controller.ts](https://github.com/pzalep1/pbp-technical-assessment/tree/main/src/app.controller.ts) for you and database interactions can be found in the [database.service.ts](https://github.com/pzalep1/pbp-technical-assessment/tree/main/src/database/database.service.ts). You can take any approach you would like and feel free to rewrite anything in this repository! Also feel free to write tests if that is something that you would like to attempt. 

### Criteria

You will be assessed on how clean and documented your code is for the tasks you decide to attempt. Remember, it's ok if you don't complete everything associated with each task, I want to see an attempt so I can see how you code.

### Task 1 - Getting a Student by ID

### Get Student by ID

GET http://localhost:3001/students/:id

---

| HTTP Status Code | Response Body |
| --- | --- |
| 200 | A single Student |
| 404 | Student was not found |

### Task 2 - Create Student

POST http://localhost:3001/students

___

Body (in JSON format)

```
{
    "name": "John Doe",
    "major": "Computer Science",
    "department": "Computer and Information Sciences"
}
```

---

| HTTP Status Code | Response Body |
| --- | --- |
| 201 | Student was created |

### Task 3 - Update Student

PATCH http://localhost:3001/students/:id

---

Body (in JSON format) - Partial Student Object

```
{
    "name": "Jane Doe"
}
```

---

| HTTP Status Code | Response Body |
| --- | --- |
| 204 | The student was updated |
| 404 | The student to update was not found |

### Task 4 - Delete Student

DELETE http://localhost:3001/students/:id

---

| HTTP Status Code | Response Body |
| --- | --- |
| 204 | The student was deleted |
| 404 | The student to delete was not found |

## Database Schema
| Attribute | Type | Example |
| --- | --- | --- |
| name | string | Jane Doe |
| major | string | Computer Science |
| department | string | Computer and Information Sciences |

## Existing Routes 
Below is the route that has been written for you already.

### Get All Heroes

GET http://localhost:3001/students

---

| HTTP Status Code | Response Body |
| --- | --- |
| 200 | An array of Students |

