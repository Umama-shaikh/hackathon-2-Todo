# CLI API Contract: Console Todo App

**Feature**: 001-console-todo-app
**Created**: 2026-01-02

## Command Structure
```
python main.py [command] [arguments]
```

## Commands

### 1. Add Task
**Command**: `python main.py add [title] [description?]`
**Description**: Add a new task to the todo list
**Parameters**:
- title: Required string (1-200 characters)
- description: Optional string (0-1000 characters)
**Return**: Success message with task ID or error message
**Examples**:
- `python main.py add "Buy groceries"`
- `python main.py add "Buy groceries" "Milk, bread, eggs"`

### 2. List Tasks
**Command**: `python main.py list`
**Description**: Display all tasks with their status
**Parameters**: None
**Return**: Formatted list of all tasks or message if empty
**Example**: `python main.py list`

### 3. Mark Complete
**Command**: `python main.py complete [id]`
**Description**: Mark a task as completed
**Parameters**:
- id: Required integer (positive)
**Return**: Success message or error if task not found
**Example**: `python main.py complete 1`

### 4. Update Task
**Command**: `python main.py update [id] [new_title] [new_description?]`
**Description**: Update an existing task
**Parameters**:
- id: Required integer (positive)
- new_title: Required string (1-200 characters)
- new_description: Optional string (0-1000 characters)
**Return**: Success message or error if task not found
**Example**: `python main.py update 1 "Buy food" "Fruits and vegetables"`

### 5. Delete Task
**Command**: `python main.py delete [id]`
**Description**: Remove a task from the list
**Parameters**:
- id: Required integer (positive)
**Return**: Success message or error if task not found
**Example**: `python main.py delete 1`

### 6. Help
**Command**: `python main.py help` or `python main.py --help`
**Description**: Display help information
**Parameters**: None
**Return**: Help text with command usage
**Example**: `python main.py help`

## Error Handling
- Invalid command: Display error and show help
- Invalid arguments: Display error and show command usage
- Task not found: Display appropriate error message
- Invalid input: Display validation error

## Success Responses
- Add: "Task added successfully with ID: [id]"
- List: Formatted table of tasks
- Complete: "Task [id] marked as completed"
- Update: "Task [id] updated successfully"
- Delete: "Task [id] deleted successfully"

## Error Responses
- "Error: Task with ID [id] not found"
- "Error: Invalid input - [specific issue]"
- "Error: Command usage - [usage information]"