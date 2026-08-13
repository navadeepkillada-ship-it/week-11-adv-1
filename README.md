# Employee Data Storage using Pickle

## Overview

This project demonstrates how to use Python's **pickle** module to store and retrieve employee information from a file. The program serializes a dictionary containing employee records and saves it to a binary file. It then deserializes the data and displays the stored employee information.

This project is designed for beginners who want to learn about file handling, serialization, dictionaries, and functions in Python.

---

# Features

* Store employee information in a dictionary.
* Serialize data using the `pickle` module.
* Save data to a binary file.
* Load stored data from the file.
* Display all employee records.
* Demonstrates the use of Python functions and file operations.

---

# Technologies Used

* Python 3
* Pickle Module (Built-in)

---

# Project Structure

```text
project/
│
├── employee_storage.py   # Main Python program
├── storage               # Binary file created after execution
└── README.md
```

---

# Employee Data Format

Each employee is stored as a dictionary.

Example:

```python
{
    "key": "bhargav",
    "job": "data analyst",
    "salary": "60,000"
}
```

The main database stores multiple employee records:

```python
{
    "bhargav": {...},
    "nova": {...}
}
```

---

# How the Program Works

### 1. Store Data

The `storedata()` function:

* Creates employee dictionaries.
* Stores them in a database dictionary.
* Opens a binary file.
* Saves the dictionary using `pickle.dump()`.

---

### 2. Load Data

The `loaddata()` function:

* Opens the binary file.
* Reads the stored dictionary using `pickle.load()`.
* Displays each employee and their information.

---

# Sample Output

```text
bhargav ==> {'key': 'bhargav', 'job': 'data analyst', 'salary': '60,000'}
nova ==> {'key': 'nova', 'job': 'manager', 'salary': '62,000'}
```

---

# Concepts Covered

* Python Functions
* Dictionaries
* File Handling
* Binary Files
* Serialization
* Deserialization
* Pickle Module
* Dictionary Traversal

---

# Requirements

* Python 3.x

No external libraries are required since `pickle` is included with Python.

---

# How to Run

1. Save the program as:

```text
employee_storage.py
```

2. Open a terminal in the project folder.

3. Run the program:

```bash
python employee_storage.py
```

4. A binary file named `storage` will be created automatically.

5. The stored employee information will be displayed in the terminal.

---

# Learning Outcomes

By completing this project, you will understand how to:

* Store Python objects permanently.
* Read serialized data from files.
* Work with dictionaries effectively.
* Organize code using functions.
* Use Python's built-in `pickle` module for data persistence.

---

# Future Improvements

Possible enhancements include:

* Add new employee records through user input.
* Search employees by name.
* Update employee details.
* Delete employee records.
* Display records in a formatted table.
* Handle missing or corrupted files using exception handling.
* Store salaries as numeric values for calculations.
* Build a menu-driven Employee Management System.

---

# Author

**Navadeep Killada**

---

# License

This project is created for educational and learning purposes. Feel free to modify and expand it as you continue learning Python.
