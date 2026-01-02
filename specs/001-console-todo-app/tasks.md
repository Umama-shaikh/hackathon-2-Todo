---
description: "Task list for Phase I In-Memory Python Console Todo-App implementation"
---

# Tasks: Console Todo App

**Input**: Design documents from `/specs/001-console-todo-app/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: No explicit tests requested in feature specification, but will include validation tasks for error handling and edge cases.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Python project**: `src/`, `tests/` at project root
- **Project structure**: `todo.py`, `main.py`, `utils.py` as specified in plan

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [x] T001 Create project directory structure for Python console todo app
- [x] T002 [P] Create main.py with basic Python script structure
- [x] T003 [P] Create todo.py with basic Python module structure
- [x] T004 [P] Create utils.py with basic Python module structure

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [x] T005 Implement Task class in src/todo.py with id, title, description, status, created_at attributes
- [x] T006 Add Task validation rules to Task class (title length, status values, etc.)
- [x] T007 [P] Implement basic input validation functions in src/utils.py
- [x] T008 [P] Implement date/time utility functions in src/utils.py
- [x] T009 [P] Implement argparse setup in src/main.py for command parsing
- [x] T010 Implement basic error handling utilities in src/utils.py
- [x] T011 Setup in-memory storage for TodoList in src/todo.py
- [x] T012 Implement TodoList class with tasks list and basic operations in src/todo.py

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Add New Todo (Priority: P1) 🎯 MVP

**Goal**: Enable users to add new todo items to their list so they can track tasks they need to complete

**Independent Test**: Can be fully tested by adding todo items via command line and verifying they appear in the list, delivering the core value of task tracking.

### Implementation for User Story 1

- [x] T013 [P] [US1] Implement add_task method in TodoList class in src/todo.py
- [x] T014 [US1] Add command handling for 'add' in src/main.py
- [x] T015 [US1] Implement success response for add operation in src/main.py
- [x] T016 [US1] Add input validation for add command in src/utils.py
- [x] T017 [US1] Test adding todo with title only via CLI
- [x] T018 [US1] Test adding todo with title and description via CLI

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - View Todo List (Priority: P1)

**Goal**: Enable users to view their current todo list so they can see all tasks they need to complete

**Independent Test**: Can be fully tested by adding sample todos and viewing the list, delivering the core value of task visibility.

### Implementation for User Story 2

- [x] T019 [P] [US2] Implement get_all_tasks method in TodoList class in src/todo.py
- [x] T020 [US2] Add command handling for 'list' in src/main.py
- [x] T021 [US2] Implement formatted display of tasks in src/main.py
- [x] T022 [US2] Handle empty list case with appropriate message
- [x] T023 [US2] Test viewing todos with multiple items in list
- [x] T024 [US2] Test viewing todos when list is empty

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - Mark Todo Complete (Priority: P2)

**Goal**: Enable users to mark completed todo items as done so they can track progress and focus on remaining tasks

**Independent Test**: Can be fully tested by marking todos as complete and viewing the updated status, delivering task management value.

### Implementation for User Story 3

- [x] T025 [P] [US3] Implement mark_complete method in TodoList class in src/todo.py
- [x] T026 [US3] Add command handling for 'complete' in src/main.py
- [x] T027 [US3] Implement success response for complete operation in src/main.py
- [x] T028 [US3] Add input validation for complete command in src/utils.py
- [x] T029 [US3] Test marking todo as complete via CLI
- [x] T030 [US3] Test viewing updated status after marking complete

**Checkpoint**: At this point, User Stories 1, 2 AND 3 should all work independently

---

## Phase 6: User Story 4 - Update Todo Description (Priority: P2)

**Goal**: Enable users to update the description of their todo items so they can correct mistakes or modify task details

**Independent Test**: Can be fully tested by updating todo descriptions and verifying changes persist, delivering task editing value.

### Implementation for User Story 4

- [x] T031 [P] [US4] Implement update_task method in TodoList class in src/todo.py
- [x] T032 [US4] Add command handling for 'update' in src/main.py
- [x] T033 [US4] Implement success response for update operation in src/main.py
- [x] T034 [US4] Add input validation for update command in src/utils.py
- [x] T035 [US4] Test updating todo title only via CLI
- [x] T036 [US4] Test updating todo title and description via CLI

**Checkpoint**: At this point, User Stories 1, 2, 3 AND 4 should all work independently

---

## Phase 7: User Story 5 - Delete Todo (Priority: P3)

**Goal**: Enable users to remove todo items from their list so they can keep their list clean and focused

**Independent Test**: Can be fully tested by deleting todos and verifying they're removed from the list, delivering task cleanup value.

### Implementation for User Story 5

- [x] T037 [P] [US5] Implement remove_task method in TodoList class in src/todo.py
- [x] T038 [US5] Add command handling for 'delete' in src/main.py
- [x] T039 [US5] Implement success response for delete operation in src/main.py
- [x] T040 [US5] Add input validation for delete command in src/utils.py
- [x] T041 [US5] Test deleting todo via CLI
- [x] T042 [US5] Test attempting to delete non-existent todo

**Checkpoint**: All user stories should now be independently functional

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [x] T043 [P] Add help command and documentation to src/main.py
- [x] T044 [P] Implement comprehensive error handling for all commands
- [x] T045 [P] Add validation for edge cases (empty titles, invalid IDs, etc.)
- [x] T046 [P] Add help text for all commands with usage examples
- [x] T047 [P] Implement consistent response formatting across all commands
- [x] T048 [P] Add command validation to handle invalid commands gracefully
- [x] T049 [P] Add validation for invalid input scenarios from spec
- [x] T050 Run quickstart validation to ensure all functionality works as expected

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P1)**: Can start after Foundational (Phase 2) - May integrate with US1 but should be independently testable
- **User Story 3 (P2)**: Can start after Foundational (Phase 2) - May integrate with US1/US2 but should be independently testable
- **User Story 4 (P2)**: Can start after Foundational (Phase 2) - May integrate with US1/US2/US3 but should be independently testable
- **User Story 5 (P3)**: Can start after Foundational (Phase 2) - May integrate with US1/US2/US3/US4 but should be independently testable

### Within Each User Story

- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- Models within a story marked [P] can run in parallel
- Different user stories can be worked on in parallel by different team members

---

## Parallel Example: User Story 1

```bash
# Launch all components for User Story 1 together:
Task: "Implement add_task method in TodoList class in src/todo.py"
Task: "Add command handling for 'add' in src/main.py"
Task: "Add input validation for add command in src/utils.py"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test User Story 1 independently
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Add User Story 3 → Test independently → Deploy/Demo
5. Add User Story 4 → Test independently → Deploy/Demo
6. Add User Story 5 → Test independently → Deploy/Demo
7. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1
   - Developer B: User Story 2
   - Developer C: User Story 3
   - Developer D: User Story 4
   - Developer E: User Story 5
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence