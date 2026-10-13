# Python To-Do List Application – Version 2.0

## Project Overview
The Python To-Do List Application is a simple command-line task management system. It allows users to add, view, delete, and mark tasks as completed. The application uses JSON file storage to preserve tasks even after the program is closed.

## Features
- Add new tasks.
- View all available tasks.
- Delete tasks using task numbers.
- Mark tasks as completed.
- Automatically save tasks in a JSON file.
- Load previously saved tasks when the application starts.
- Validate user input and handle invalid entries.

## Technologies Used
- Python 3
- JSON
- Git
- GitHub

## Python Concepts Used
- Lists and dictionaries
- Functions
- While and for loops
- Conditional statements
- User input
- Exception handling
- File handling
- JSON data storage

## Project Structure

```text
TO-DO-APP/
│
├── Todo.py
├── Todo_backup.py
├── tasks.json
├── README.md
└── basic.zip
```

## How to Run

1. Install Python 3.
2. Download or clone this repository.
3. Open CMD in the project folder.
4. Run:

```bash
python Todo.py
```

## Application Menu

```text
========== TO-DO LIST ==========
1. Add Task
2. View Tasks
3. Delete Task
4. Mark Task as Completed
5. Exit
================================
```

## Data Storage
Tasks are stored in `tasks.json` using JSON format. The application automatically loads saved tasks when restarted.

## Future Enhancements
- Task priorities.
- Task due dates.
- Search and filter tasks.
- Graphical user interface (GUI).

## Author
**Anjali Dasa**

GitHub: https://github.com/Anjalidasa344