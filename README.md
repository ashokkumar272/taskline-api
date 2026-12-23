# TaskLine API

Spring Boot and MySQL REST API for student tasks and deadlines, with validated requests and structured error responses.

Create a task, query the next 48 hours, and mark it complete. The [controller](src/main/java/com/example/taskline/controller/TaskController.java) exposes the HTTP contract and the [request DTO](src/main/java/com/example/taskline/dto/TaskCreateRequest.java) defines validation rules.

## Local setup

Use JDK 17 and MySQL 8. Create the database with `CREATE DATABASE taskManager;`. Set `DB_USERNAME` and `DB_PASSWORD` in your terminal. The default JDBC URL is `jdbc:mysql://localhost:3306/taskManager`. Set `DB_URL` for a different host.

~~~sh
git clone https://github.com/ashokkumar272/taskline-api.git
cd taskline-api
sh mvnw spring-boot:run
~~~

On Windows use `.\mvnw.cmd spring-boot:run` from PowerShell. The service listens on http://localhost:8080.

## Try the API

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/tasks` | Create a new task |
| `GET` | `/api/tasks` | Retrieve all tasks |
| `GET` | `/api/tasks/{id}` | Get task by ID |
| `PUT` | `/api/tasks/{id}/done` | Mark task as completed |
| `DELETE` | `/api/tasks/{id}` | Delete a task |
| `GET` | `/api/tasks/upcoming?hours=48` | Get tasks with deadlines within specified hours |

### Sample Request & Response

**Create Task:**
`POST /api/tasks`

```json
{
  "title": "Submit lab report",
  "description": "Attach experiment results",
  "deadline": "2030-02-05T18:00:00"
}
```

**Response:**
```json
{
  "id": 1,
  "title": "Submit lab report",
  "description": "Attach experiment results",
  "deadline": "2030-02-05T18:00:00",
  "status": "PENDING"
}
```

For a validation example, submit `{"title":""}` to the same endpoint. The request violates both **Title is required** and **Deadline is required**. Inspect the [exception handler](src/main/java/com/example/taskline/exception/GlobalExceptionHandler.java) for the error format. To exercise the upcoming query, choose a deadline within the next two days.
