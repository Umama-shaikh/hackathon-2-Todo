# Quickstart Guide: Console Todo App

**Feature**: 001-console-todo-app
**Created**: 2026-01-02

## Prerequisites
- Python 3.13 or higher
- UV package manager (optional, for dependency management)

## Setup
1. Clone or create the project directory
2. Ensure Python 3.13+ is installed and accessible from command line
3. No additional dependencies required (using standard library only)

## Running the Application
```bash
python main.py [command] [arguments]
```

## Basic Usage Examples

### Add a new task
```bash
# Add task with title only
python main.py add "Buy groceries"

# Add task with title and description
python main.py add "Buy groceries" "Milk, bread, and eggs"
```

### View all tasks
```bash
python main.py list
```

### Mark a task as complete
```bash
# Mark task with ID 1 as complete
python main.py complete 1
```

### Update a task
```bash
# Update task with ID 1
python main.py update 1 "Buy food" "Fruits and vegetables"
```

### Delete a task
```bash
# Delete task with ID 1
python main.py delete 1
```

### Get help
```bash
python main.py help
# or
python main.py --help
```

## Expected Output Examples

### Adding a task:
```
Task added successfully with ID: 1
```

### Listing tasks:
```
ID  | Title             | Status    | Description
----|-------------------|-----------|------------------------
1   | Buy groceries     | pending   | Milk, bread, and eggs
2   | Call mom          | completed | Schedule for tomorrow
```

### Error handling:
```
Error: Task with ID 5 not found
```

## Troubleshooting

### Common Issues:
- **Python not found**: Ensure Python 3.13+ is installed and in your PATH
- **Command not recognized**: Run from the directory containing main.py
- **Invalid arguments**: Check command syntax with `python main.py help`

## Next Steps
1. Implement the core functionality as per the data model
2. Test all CLI commands with various inputs
3. Verify error handling works correctly
4. Ensure all constitutional requirements are met