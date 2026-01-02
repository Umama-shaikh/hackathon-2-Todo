# Console Todo Application

A simple command-line todo application with in-memory storage (persisted to JSON file).

## Features

- Add new todo items
- List all todo items
- Mark todo items as complete
- Update todo items
- Delete todo items

## Requirements

- Python 3.13+

## Installation

No installation required. The application is a pure Python script.

## Usage

```bash
# Add a new todo item
python src/main.py add "Title" ["Description (optional)"]

# List all todo items
python src/main.py list

# Mark a todo item as complete
python src/main.py complete <ID>

# Update a todo item
python src/main.py update <ID> "New Title" ["New Description (optional)"]

# Delete a todo item
python src/main.py delete <ID>

# Show help
python src/main.py --help
```

## Examples

```bash
# Add a simple task
python src/main.py add "Buy groceries"

# Add a task with description
python src/main.py add "Buy groceries" "Milk, bread, eggs"

# List all tasks
python src/main.py list

# Mark task #1 as complete
python src/main.py complete 1

# Update task #2
python src/main.py update 2 "Updated title" "Updated description"

# Delete task #3
python src/main.py delete 3
```

## Data Persistence

Data is stored in `todo_data.json` in the project root. The file is automatically created when the first task is added.

## Architecture

- `src/main.py`: CLI interface and command handling
- `src/todo.py`: Core data models and business logic
- `src/utils.py`: Utility functions for validation and formatting