Welcome to the pbp-technical-assessment wiki! Outlined below are the tasks I would like you to accomplish for this technical assessment.

## Tasks

The backend tasks will have you create the Quests module for this application.  The Heroes module has already been provided, you can see those routes at [Existing Routes](#existing-routes).  Where you should define your quest routes are located at [this router](src/modules/quest-module/router.js), this router is already hooked up in [app.js](src/app.js).  Feel free to use the Heroes module as a example to get the hang of express but we want to see how you code and how you would organize/make things more efficient.

See the root level [README](../README.md) for the database schema.

### Criteria

You will be assessed on how clean and documented your code is for the tasks you decide to attempt. 

Remember, it's ok if you don't complete everything associated with each task, we want to see an attempt so we can see how you code.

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
    "department": "Computer and Information Sciences",
    "birthday": "Sat Apr 3 2001"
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


## Existing Routes 
Below is the route that has been written for you already.

### Get All Heroes

GET http://localhost:3001/students

---

| HTTP Status Code | Response Body |
| --- | --- |
| 200 | An array of Students |

