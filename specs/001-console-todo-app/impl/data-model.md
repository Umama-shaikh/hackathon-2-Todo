# Data Model: Console Todo App

**Feature**: 001-console-todo-app
**Created**: 2026-01-02

## Task Entity

### Attributes
- **id**: integer
  - Unique identifier for the task
  - Auto-generated when task is created
  - Required field
- **title**: string
  - Title/description of the task
  - Maximum 200 characters
  - Required field
- **description**: string
  - Optional detailed description of the task
  - Maximum 1000 characters
  - Optional field (can be null/empty)
- **status**: string
  - Current status of the task
  - Valid values: "pending", "completed"
  - Default value: "pending"
  - Required field
- **created_at**: datetime
  - Timestamp when the task was created
  - Auto-generated when task is created
  - Required field

### Validation Rules
- id must be a positive integer
- title must be 1-200 characters (no empty strings)
- description, if provided, must be 1-1000 characters
- status must be either "pending" or "completed"
- created_at must be a valid datetime

## TodoList Entity

### Attributes
- **tasks**: list of Task entities
  - Collection of all tasks in the system
  - Maintains order of creation

### Operations
- **add_task(title: string, description: string = null) -> Task**
  - Creates a new Task with provided parameters
  - Sets status to "pending" by default
  - Sets created_at to current datetime
  - Assigns next available id
  - Adds to tasks list
  - Returns the created Task

- **remove_task(id: integer) -> boolean**
  - Removes Task with given id from tasks list
  - Returns true if task was found and removed
  - Returns false if task was not found

- **update_task(id: integer, title: string = null, description: string = null) -> boolean**
  - Updates Task with given id using provided parameters
  - Only updates provided fields (null values are ignored)
  - Returns true if task was found and updated
  - Returns false if task was not found

- **get_all_tasks() -> list of Task**
  - Returns all tasks in the system
  - Returns empty list if no tasks exist

- **mark_complete(id: integer) -> boolean**
  - Changes status of Task with given id to "completed"
  - Returns true if task was found and updated
  - Returns false if task was not found

### State Transitions
- Task status can transition from "pending" to "completed"
- Task status cannot transition from "completed" back to "pending" (in current scope)

## Relationships
- TodoList contains zero or more Task entities
- Each Task belongs to exactly one TodoList (the application's in-memory list)