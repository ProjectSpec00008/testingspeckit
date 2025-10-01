# Tasks: Task Manager (Basic CRUD)

**Input**: Design documents from `/specs/001-implement-a-simple/`
**Prerequisites**: plan.md (required)

---

## Folder Structure

```
project-root/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── taskmanager/
│   │   │               ├── domain/
│   │   │               │   └── Task.java
│   │   │               ├── application/
│   │   │               │   └── TaskService.java
│   │   │               ├── infrastructure/
│   │   │               │   └── TaskRepository.java
│   │   │               └── presentation/
│   │   │                   └── TaskController.java
│   └── resources/
│       ├── templates/
│       │   ├── tasks.html
│       │   ├── add-task.html
│       │   └── edit-task.html
│       └── application.properties
└── test/
    ├── java/
    │   └── com/
    │       └── example/
    │           └── taskmanager/
    │               ├── service/
    │               │   └── TaskServiceTest.java
    │               ├── controller/
    │               │   └── TaskControllerTest.java
    │               ├── domain/
    │               │   └── TaskTest.java
    │               └── repository/
    │                   └── TaskRepositoryTest.java
    └── resources/
```

---

## Phase 1: Setup
- [ ] T001 Create project structure per implementation plan.
- [ ] T002 Initialize Maven project with Spring Boot dependencies.
- [ ] T003 [P] Configure linting and formatting tools (e.g., Checkstyle).

---

## Phase 2: Tests First (TDD)
**CRITICAL: These tests MUST be written and MUST FAIL before ANY implementation**
- [ ] T004 [P] Unit test for `TaskService.createTask` in `src/test/java/com/example/taskmanager/service/TaskServiceTest.java`.
- [ ] T005 [P] Unit test for `TaskService.getAllTasks` in `src/test/java/com/example/taskmanager/service/TaskServiceTest.java`.
- [ ] T006 [P] Unit test for `TaskService.updateTask` in `src/test/java/com/example/taskmanager/service/TaskServiceTest.java`.
- [ ] T007 [P] Unit test for `TaskService.deleteTask` in `src/test/java/com/example/taskmanager/service/TaskServiceTest.java`.
- [ ] T008 Integration test for `TaskController` endpoints in `src/test/java/com/example/taskmanager/controller/TaskControllerTest.java`.
- [ ] T008a Unit test for `Task` entity validation logic in `src/test/java/com/example/taskmanager/domain/TaskTest.java`.
- [ ] T008b Unit test for `TaskRepository` database operations in `src/test/java/com/example/taskmanager/repository/TaskRepositoryTest.java`.
- [ ] T021 Add task for handling empty task list display in `TaskController`.
- [ ] T024 Add task for setting default title logic in `TaskService`.
- [ ] T025 Add performance validation tests.
- [ ] T026 Add scalability validation tests.
- [ ] T027 Standardize terminology across all artifacts (e.g., "task title" vs. "task name").

---

## Phase 3: Core Implementation (ONLY after tests are failing)
- [ ] T009 Create `Task` entity in `src/main/java/com/example/taskmanager/domain/Task.java`.
- [ ] T010 Implement `TaskRepository` in `src/main/java/com/example/taskmanager/infrastructure/TaskRepository.java`.
- [ ] T011 Implement `TaskService` in `src/main/java/com/example/taskmanager/application/TaskService.java`.
- [ ] T012 Implement `TaskController` in `src/main/java/com/example/taskmanager/presentation/TaskController.java`.
- [ ] T013 Create Thymeleaf template `tasks.html` in `src/main/resources/templates/`.
- [ ] T014 Create Thymeleaf template `add-task.html` in `src/main/resources/templates/`.
- [ ] T015 Create Thymeleaf template `edit-task.html` in `src/main/resources/templates/`.

---

## Phase 4: Integration
- [ ] T016 Connect `TaskRepository` to H2 database.
- [ ] T017 Enable `/h2-console` for debugging.
- [ ] T018 Configure application properties for H2 and JPA.
- [ ] T019 Implement input validation for task title in `TaskService`.
- [ ] T019a Add security validation for task operations in `TaskService`.

---

## Phase 5: Polish
- [ ] T020 Integration tests for Thymeleaf templates (render check) in `src/test/java/com/example/taskmanager/templates/ThymeleafTemplateTests.java`.
- [ ] T022 [P] Update documentation in `README.md`.
- [ ] T023 [P] Perform manual testing and validation.

---

## Dependencies
- Setup tasks (T001-T003) must be completed first.
- Tests (T004-T008) must be completed before core implementation (T009-T015).
- Core implementation tasks must be completed before integration (T016-T019).
- Integration tasks must be completed before polish (T020, T022-T023).

---

## Parallel Execution Guidance
- **Phase 2 Tests**: T004-T007 can run in parallel.
- **Phase 5 Polish**: T022-T023 can run in parallel.

---

## Notes
- Commit after each task.
- Verify tests fail before implementing core functionality.
- Ensure no task modifies the same file as another [P] task.