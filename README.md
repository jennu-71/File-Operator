# File-Operator

A simple command-line journal application built with Python. It allows users to add journal entries, view saved entries, search entries by keyword or date, and delete all saved entries.

## Features

- Add a New Entry – Add journal entries with date and time.
- View All Entries – Display all saved journal entries.
- Search for an Entry – Search entries using keywords or dates.
- Delete All Entries – Delete all saved entries after confirmation.
- Exit – Close the application.

## Technologies Used

- Python
- Datetime Module
- File Handling
- Object-Oriented Programming (OOP)
- Classes and Methods
- Exception Handling
- Match-Case Statement

## Project Structure

```text
Personal-Journal-Manager/
│
├── main.py
├── Journal.txt
└── README.md
```

## How to Run

1. Clone or download the project.
2. Open the project folder in VS Code.
3. Open the terminal.
4. Run the following command:

```bash
python main.py
```

5. Select an option from the menu.

## Menu Options

| Option | Description |
|--------|-------------|
| 1 | Add a New Entry |
| 2 | View All Entries |
| 3 | Search for an Entry |
| 4 | Delete All Entries |
| 5 | Exit |

## Example Usage

### 1. Add a New Entry

```text
Enter your journal entry:

Today was a productive day. I learned about file handling in Python.

Entry added successfully!
```

### 2. View All Entries

```text
Your Journal Entries:
------------------------------

[2026-12-14 17:45:19]
Today was a productive day. I learned about file handling in Python.

[2026-12-14 17:45:43]
Had a great session on OOP concepts!
```

### 3. Search for an Entry

```text
Enter a keyword or date to search: productive

Matching Entries:
------------------------------

Today was a productive day. I learned about file handling in Python.
```

### 4. Delete All Entries

```text
Are you sure you want to delete all entries? (yes/no): yes

All journal entries have been deleted.
```

### 5. Exit

```text
Thank you for using Personal Journal Manager. Goodbye!
```

## How It Works

The project uses a `JournalManager` class with the following methods:

- `__init__()` – Initializes the journal file.
- `add_entry()` – Adds a new entry with the current date and time.
- `view_entries()` – Displays all saved entries.
- `search_entry()` – Searches entries using keywords or dates.
- `delete_entries()` – Deletes all entries after confirmation.

## File Handling Modes

| Mode | Purpose |
|------|---------|
| `a` | Append new entries |
| `r` | Read existing entries |
| `w` | Clear file contents |

## Error Handling

The project handles errors using:

- `FileNotFoundError`
- `PermissionError`
- `Exception`

## Current Limitations

- Journal entries are stored in a plain text file.
- The journal is not password-protected or encrypted.
- Non-numeric menu input is not handled.
- Empty-entry validation does not currently stop the entry from being saved.
- Search displays the current timestamp instead of the original entry timestamp.

## Learning Outcomes

Through this project, I learned:

- Python Object-Oriented Programming.
- Creating classes and methods.
- File handling and data storage.
- Reading and writing text files.
- Working with date and time.
- Searching text using keywords.
- Exception handling.
- Implementing menu-driven applications.

---

**Project Name:** Personal Journal Manager

**Programming Language:** Python

**Storage:** Text File (`Journal.txt`)

**Project Type:** Command-Line Application

## Output

![Screenshot](1.png)
![Screenshot](2.png)
![Screenshot](3.png)
![Screenshot](4.png)