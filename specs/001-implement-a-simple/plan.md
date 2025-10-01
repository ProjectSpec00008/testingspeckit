# Implementation Plan: Task Manager (Basic CRUD)

**Feature Branch**: `001-implement-a-simple`  
**Created**: 2025-10-01  
**Status**: Draft

---

## Tech Stack

### Backend
- **Java 17+**: Recommended LTS version for Spring Boot.
- **Spring Boot 3.x**:
  - Spring Web: Handle HTTP requests, controllers, and routing.
  - Spring Data JPA: Interact with the H2 database using repositories.
  - Spring Boot Starter Thymeleaf: Server-side rendering of HTML templates.

### Database
- **H2 Database (in-memory)**:
  - Used for persisting tasks.
  - Auto schema creation with JPA/Hibernate.
  - Web console enabled for debugging (`/h2-console`).

### Frontend
- **Thymeleaf templates**:
  - HTML forms + table rendering.
  - No advanced CSS/JS frameworks.
  - Simple form submissions (POST/GET).

---

## Architecture

### Domain Layer
- **Task Entity**:
  - `Long id`: Primary key, auto-generated.
  - `String title`: Mandatory.
  - `String description`: Nullable.
  - `Boolean completed`: Defaults to `false`.
  - `LocalDateTime createdAt`.
  - `LocalDateTime updatedAt`.

- **Business Rules**:
  - Title is mandatory.
  - Completed defaults to `false`.

### Application Layer
- **TaskService Interface**:
  - `createTask(Task task)`.
  - `getAllTasks()`.
  - `updateTask(Long id, Task updatedTask)`.
  - `deleteTask(Long id)`.
  - Input validation: Title must not be empty.

### Infrastructure Layer
- **TaskRepository**:
  - Extends `JpaRepository<Task, Long>`.
  - H2 database as storage (in-memory, auto schema creation).

### Presentation Layer
- **TaskController**:
  - Handles HTTP requests.
  - Maps endpoints to Thymeleaf templates.

- **Thymeleaf Templates**:
  - `tasks.html`: List + forms for add/update/delete.
  - `add-task.html`: Add new task form.
  - `edit-task.html`: Update existing task form.

---

## Data Model

### Entity: Task
```java
Task {
  Long id; // PK, auto-generated
  String title; // Not null
  String description; // Nullable
  Boolean completed; // Default: false
  LocalDateTime createdAt;
  LocalDateTime updatedAt;
}
```

### Database
- **H2 in-memory database**:
  - URL: `jdbc:h2:mem:tasksdb`.
  - Auto-create schema from JPA entities (`spring.jpa.hibernate.ddl-auto=update`).
  - Accessible via web console (`/h2-console`).

---

## Endpoints & Views

### Endpoints
- `GET /tasks`: List all tasks (render `tasks.html`).
- `GET /tasks/new`: Show `add-task` form.
- `POST /tasks`: Create a new task.
- `GET /tasks/{id}/edit`: Show `edit-task` form.
- `POST /tasks/{id}/update`: Update task details.
- `POST /tasks/{id}/delete`: Delete task.

### Views
- `tasks.html`: Displays task list and forms for add/update/delete.
- `add-task.html`: Form for adding a new task.
- `edit-task.html`: Form for editing an existing task.

---

## Testing

### Unit Tests
- Test `TaskService` logic:
  - Create, update, delete tasks.
  - Validate input (e.g., title not empty).

### Integration Tests
- Use `@SpringBootTest` + `MockMVC`:
  - Test controllers and repository integration.
  - Verify CRUD operations persist correctly in H2.

### Dependencies
- **Spring Boot Starter Test**:
  - JUnit 5.
  - MockMVC for controller and API endpoint testing.

---

## Acceptance Criteria Coverage

- Adding a task shows up immediately in `/tasks`.
- Editing a task updates the database and refreshes the list.
- Deleting removes it from the database and view.
- Tasks persist for session lifetime (H2 memory).
- Tests validate service and controller layers.

---

## Build & Dependency Management

- **Build Tool**: Maven.
- **Dependencies**:
  - Spring Boot Starter Web (Spring MVC).
  - Spring Boot Starter Thymeleaf.
  - Spring Boot Starter Data JPA.
  - H2 Database.
  - Spring Boot Starter Test (JUnit, MockMVC).