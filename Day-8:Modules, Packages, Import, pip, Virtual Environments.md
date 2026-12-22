# **Python for Azure Data Engineers – Day 8**

Day 8 of 30

Beginner to Intermediate

**Today's Topic: Python Modules, Packages, Import Statements and Built-in Modules**

**Environment:** Ubuntu 24.04, Python 3, VS Code
**Workspace:** `~/azure-data-engineering/day8`

Welcome to Day 8 of your Python for Azure Data Engineer course.

Today, we will learn Python modules and packages. These concepts are very important when developing real-time Data Engineering applications.

In production projects, we don't write the entire application in one Python file. We divide the application into multiple modules and reuse functions across different files.

By the end of today, you will understand how to create your own Python modules, import functions, install external packages and organize an Azure Data Engineering project.

## **1\. What is a Python Module?**

A Python module is a Python file containing reusable code such as:

-   Functions

-   Variables

-   Classes

-   Statements

A module has a `.py` extension.

For example:

```plaintext
employee.py
salary.py
database.py
azure_storage.py
```

Instead of writing all functions in one file, we can create separate Python files and import them whenever required.

### **Example without modules**

Suppose you need to calculate employee salaries in multiple programs.

You might write the same salary calculation code repeatedly.

### **Example with modules**

Create one Python file containing the salary calculation function and reuse it in other Python programs.

**Advantages of modules:**

1.  Code reusability.

2.  Easy maintenance.

3.  Better application organization.

4.  Less code duplication.

5.  Easier debugging.

6.  Suitable for large applications.

## **2\. Create Your First Python Module**

Let's create a practical project.

### **Step 1: Create project directory**

```
mkdir -p ~/azure-data-engineering/day8
cd ~/azure-data-engineering/day8
```

### **Step 2: Create a module**

```
nano employee.py
```

Write the following code:

```
# Employee Module

employee_name = "Ramesh"
department = "IT"
salary = 65000

def employee_details():
    print("Employee Name:", employee_name)
    print("Department:", department)
    print("Salary:", salary)

def welcome():
    print("Welcome to Azure Data Engineering")
```

Save the file.

### **Step 3: Create another Python file**

```
nano main.py
```

Write:

```
import employee

employee.employee_details()

employee.welcome()
```

### **Step 4: Execute the program**

```
python3 main.py
```

Expected output:

```plaintext
Employee Name: Ramesh
Department: IT
Salary: 65000
Welcome to Azure Data Engineering
```

### **Explanation**

-   `employee.py` is the module.

-   `import employee` imports the module.

-   `employee.employee_details()` calls the function.

-   `employee.welcome()` calls another function.

## **3\. Different Ways to Import Modules**

Python supports multiple import methods.

### **A. Import entire module**

```
import math

print(math.sqrt(25))
```

Output:

```plaintext
5.0
```

### **B. Import specific function**

```
from math import sqrt

print(sqrt(36))
```

Output:

```plaintext
6.0
```

### **C. Import multiple functions**

```
from math import sqrt, factorial

print(sqrt(49))
print(factorial(5))
```

Output:

```plaintext
7.0
120
```

### **D. Import using an alias**

An alias gives a module a shorter name.

```
import math as m

print(m.sqrt(64))
```

Output:

```plaintext
8.0
```

### **E. Import all names**

```
from math import *
```

This imports public names from a module into the current namespace.

**Best practice:** Avoid `from module import *` in production projects because it can cause naming conflicts and make code difficult to understand. Prefer explicit imports.

## **4\. Important Built-in Python Modules**

Python provides many built-in modules.

These modules help developers perform common operations without installing additional packages.

| Module | Purpose |
| --- | --- |
| `math` | Mathematical operations |
| `os` | Operating system operations |
| `sys` | Python runtime and interpreter information |
| `datetime` | Date and time operations |
| `json` | JSON processing |
| `csv` | CSV file processing |
| `random` | Random number generation |
| `time` | Time-related operations |
| `re` | Regular expressions |
| `logging` | Application logging |
| `collections` | Specialized data structures |
| `pathlib` | File and directory paths |

Let's practise the most important modules for Data Engineering.

## **5\. Math Module**

The `math` module provides mathematical functions.

Example:

```
import math

print(math.sqrt(25))
print(math.factorial(5))
print(math.pi)
print(math.ceil(10.5))
print(math.floor(10.9))
```

Output:

```plaintext
5.0
120
3.141592653589793
11
10
```

### **Data Engineering example**

Calculate an employee's annual salary.

```
import math

monthly_salary = 50000

annual_salary = monthly_salary * 12

print("Annual Salary:", annual_salary)
```

Output:

```plaintext
Annual Salary: 600000
```

## **6\. OS Module**

The `os` module helps interact with the operating system.

It is particularly useful for Data Engineers working with Linux and Azure environments.

### **A. Check current directory**

```
import os

print(os.getcwd())
```

### **B. Create directory**

```
import os

os.makedirs("employee_data", exist_ok=True)

print("Directory created")
```

### **C. List files**

```
import os

files = os.listdir(".")

print(files)
```

### **D. Check whether a file exists**

```
import os

if os.path.exists("main.py"):
    print("File exists")
else:
    print("File not found")
```

### **E. Environment variables**

```
import os

print(os.getenv("HOME"))
```

Example output:

```plaintext
/home/username
```

### **Real-time Azure Data Engineering example**

```
import os

storage_account = os.getenv("AZURE_STORAGE_ACCOUNT")

if storage_account:
    print("Storage account configured")
else:
    print("Storage account not configured")
```

This approach helps read configuration from the environment instead of hardcoding it in the application.

## **7\. Sys Module**

The `sys` module provides information about the Python interpreter and runtime environment.

Example:

```
import sys

print(sys.version)
print(sys.platform)
print(sys.executable)
```

Example output:

```plaintext
3.12.x
linux
/usr/bin/python3
```

### **Check Python version**

```
import sys

if sys.version_info >= (3, 10):
    print("Python version is supported")
else:
    print("Please upgrade Python")
```

## **8\. Datetime Module**

The `datetime` module is important for Data Engineering because data pipelines frequently work with dates and timestamps.

Example:

```
import datetime

current_date = datetime.date.today()

print(current_date)
```

### **Current date and time**

```
import datetime

current_time = datetime.datetime.now()

print(current_time)
```

### **Format date**

```
import datetime

current_date = datetime.datetime.now()

formatted_date = current_date.strftime("%Y-%m-%d")

print(formatted_date)
```

Example output:

```plaintext
2026-12-22
```

### **Data Engineering example**

Create a filename using today's date.

```
import datetime

today = datetime.date.today()

filename = f"employee_{today}.csv"

print(filename)
```

Example output:

```plaintext
employee_2026-12-22.csv
```

Date-based filenames are commonly used in daily ETL batch processing.

## **9\. JSON Module**

JSON stands for JavaScript Object Notation.

It is a common format used to exchange data between applications and APIs.

Python provides a built-in module called `json`.

### **A. Convert Python dictionary into JSON**

```
import json

employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT",
    "salary": 65000
}

json_data = json.dumps(employee, indent=4)

print(json_data)
```

Output:

```
{
    "id": 101,
    "name": "Ramesh",
    "department": "IT",
    "salary": 65000
}
```

### **B. Convert JSON string into Python dictionary**

```
import json

json_data = '{"id": 101, "name": "Ramesh"}'

employee = json.loads(json_data)

print(employee["name"])
```

Output:

```plaintext
Ramesh
```

### **C. Write JSON into a file**

```
import json

employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT"
}

with open("employee.json", "w") as file:
    json.dump(employee, file, indent=4)

print("JSON file created")
```

### **D. Read JSON from a file**

```
import json

with open("employee.json", "r") as file:
    employee = json.load(file)

print(employee)
print(employee["name"])
```

**Important distinction:**

| Function | Purpose |
| --- | --- |
| `json.dumps()` | Python object to JSON string |
| `json.loads()` | JSON string to Python object |
| `json.dump()` | Python object to JSON file |
| `json.load()` | JSON file to Python object |

## **10\. CSV Module**

CSV stands for Comma-Separated Values.

CSV files are commonly used in Data Engineering to exchange tabular data.

### **A. Write CSV file**

```
import csv

employees = [
    ["ID", "Name", "Department", "Salary"],
    [101, "Ramesh", "IT", 65000],
    [102, "Suresh", "HR", 45000],
    [103, "Kiran", "Finance", 75000]
]

with open("employees.csv", "w", newline="") as file:

    writer = csv.writer(file)

    writer.writerows(employees)

print("CSV file created")
```

### **B. Read CSV file**

```
import csv

with open("employees.csv", "r") as file:

    reader = csv.reader(file)

    for row in reader:
        print(row)
```

Example output:

```plaintext
['ID', 'Name', 'Department', 'Salary']
['101', 'Ramesh', 'IT', '65000']
['102', 'Suresh', 'HR', '45000']
['103', 'Kiran', 'Finance', '75000']
```

Notice that CSV reader values are returned as strings by default.

### **C. Read CSV using DictReader**

```
import csv

with open("employees.csv", "r") as file:

    reader = csv.DictReader(file)

    for employee in reader:
        print(employee["Name"], employee["Department"])
```

Output:

```plaintext
Ramesh IT
Suresh HR
Kiran Finance
```

## **11\. Random Module**

The `random` module generates random values.

Example:

```
import random

print(random.randint(1, 100))
```

The output will be a random integer between 1 and 100.

### **Data Engineering example**

Generate test employee IDs.

```
import random

for i in range(5):

    employee_id = random.randint(1000, 9999)

    print(employee_id)
```

Use random values for testing and sample data generation, not for generating production employee identifiers.

## **12\. Logging Module**

Logging is very important in real-time Data Engineering projects.

Instead of relying only on `print()`, production applications use logging to record:

-   Pipeline execution started.

-   Data extraction completed.

-   Records processed.

-   Data loading completed.

-   Errors and exceptions.

Example:

```
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logging.info("Employee data pipeline started")

logging.warning("Employee salary is missing")

logging.error("Data loading failed")
```

Example output:

```plaintext
2026-12-22 10:30:00 - INFO - Employee data pipeline started
2026-12-22 10:30:00 - WARNING - Employee salary is missing
2026-12-22 10:30:00 - ERROR - Data loading failed
```

Actual timestamps will depend on when you run the program.

### **Write logs into a file**

```
import logging

logging.basicConfig(
    filename="pipeline.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logging.info("Pipeline started")
logging.info("Data extraction completed")
logging.info("Data loading completed")
```

Check the file:

```
cat pipeline.log
```

## **13\. What is a Python Package?**

A package is a way to organize related Python modules in a directory hierarchy.

Example:

```plaintext
azure_data_engineering/
│
├── main.py
│
├── employee/
│   ├── __init__.py
│   ├── details.py
│   └── salary.py
│
└── database/
    ├── __init__.py
    └── connection.py
```

Here:

-   `employee` is a package.

-   `details.py` is a module.

-   `salary.py` is a module.

-   `database` is another package.

-   `connection.py` is a module.

### **Create a simple package**

Create directories:

```
mkdir -p employee
touch employee/__init__.py
```

Create employee details module:

```
nano employee/details.py
```

Code:

```
def employee_details():

    print("Employee Name: Ramesh")
    print("Department: IT")
```

Create salary module:

```
nano employee/salary.py
```

Code:

```
def calculate_salary(salary, bonus):

    return salary + bonus
```

Create main program:

```
nano main.py
```

Code:

```
from employee.details import employee_details

from employee.salary import calculate_salary

employee_details()

total = calculate_salary(65000, 5000)

print("Total Salary:", total)
```

Execute:

```
python3 main.py
```

Output:

```plaintext
Employee Name: Ramesh
Department: IT
Total Salary: 70000
```

## **14\. What is pip?**

`pip` is the standard package installer used to install Python packages from package indexes such as PyPI.

Check pip:

```
python3 -m pip --version
```

### **Install a package**

Ubuntu 24.04 may restrict installing packages directly into its system Python environment. Use a virtual environment for project dependencies.

Create a virtual environment:

```
python3 -m venv venv
```

Activate:

```
source venv/bin/activate
```

Upgrade pip:

```
python -m pip install --upgrade pip
```

Install Pandas:

```
python -m pip install pandas
```

Check installation:

```
python -m pip show pandas
```

Test Pandas:

```
import pandas as pd

data = {
    "Name": ["Ramesh", "Suresh"],
    "Salary": [65000, 45000]
}

df = pd.DataFrame(data)

print(df)
```

Deactivate the virtual environment when finished:

```
deactivate
```

## **15\. Important Python Packages for Azure Data Engineers**

| Package | Purpose |
| --- | --- |
| `pandas` | Data cleaning and transformation |
| `requests` | API communication |
| `azure-storage-blob` | Azure Blob Storage and ADLS Gen2 operations |
| `azure-identity` | Azure authentication |
| `pyspark` | Distributed data processing |
| `sqlalchemy` | Database interaction |
| `pyodbc` | ODBC database connectivity |
| `openpyxl` | Excel file processing |
| `pytest` | Automated testing |
| `python-dotenv` | Loading local environment configuration |

**Important:** These are external packages. You need to install them in your Python environment before using them.

## **16\. Mini Project – Employee Data Processing Using Modules**

Day 8 practical project

### **Project scenario**

You are working as an Azure Data Engineer.

The HR department provides employee information. Your responsibility is to create a modular Python application that:

1.  Stores employee data.

2.  Validates employee records.

3.  Calculates total salary.

4.  Creates a JSON file.

5.  Creates a CSV file.

6.  Writes execution logs.

### **Step 1: Create project structure**

```
mkdir -p ~/azure-data-engineering/day8/employee_project
cd ~/azure-data-engineering/day8/employee_project
```

Create files:

```
mkdir -p employee
touch employee/__init__.py
touch employee/data.py
touch employee/validation.py
touch employee/processing.py
touch main.py
```

Expected structure:

```plaintext
employee_project/
│
├── employee/
│   ├── __init__.py
│   ├── data.py
│   ├── validation.py
│   └── processing.py
│
└── main.py
```

### **Step 2: Create employee data module**

Open:

```
nano employee/data.py
```

Code:

```
employees = [
    {
        "id": 101,
        "name": "Ramesh",
        "department": "IT",
        "salary": 65000
    },
    {
        "id": 102,
        "name": "Suresh",
        "department": "HR",
        "salary": 45000
    },
    {
        "id": 103,
        "name": "Kiran",
        "department": "Finance",
        "salary": 75000
    }
]
```

### **Step 3: Create validation module**

Open:

```
nano employee/validation.py
```

Code:

```
def validate_employee(employee):

    if employee["id"] <= 0:
        return False

    if not employee["name"].strip():
        return False

    if employee["salary"] < 0:
        return False

    return True
```

### **Step 4: Create processing module**

Open:

```
nano employee/processing.py
```

Code:

```
def calculate_total_salary(employees):

    total = 0

    for employee in employees:

        total += employee["salary"]

    return total

def high_salary_employees(employees):

    return [
        employee
        for employee in employees
        if employee["salary"] > 50000
    ]
```

### **Step 5: Create main program**

Open:

```
nano main.py
```

Code:

```
import json
import csv
import logging

from employee.data import employees
from employee.validation import validate_employee

from employee.processing import (
    calculate_total_salary,
    high_salary_employees
)

# Configure logging
logging.basicConfig(
    filename="pipeline.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

print("EMPLOYEE DATA PROCESSING")
print("========================")

# Validate employee records
valid_employees = []

for employee in employees:

    if validate_employee(employee):

        valid_employees.append(employee)

    else:

        logging.warning("Invalid employee record found")

logging.info("Employee validation completed")

# Calculate salary
total_salary = calculate_total_salary(valid_employees)

print("Total Salary:", total_salary)

# Filter high-salary employees
high_salary = high_salary_employees(valid_employees)

print("\nHIGH SALARY EMPLOYEES")

for employee in high_salary:

    print(employee["name"], employee["salary"])

# Create JSON file
with open("employees.json", "w") as file:

    json.dump(valid_employees, file, indent=4)

# Create CSV file
with open("employees.csv", "w", newline="") as file:

    writer = csv.DictWriter(
        file,
        fieldnames=["id", "name", "department", "salary"]
    )

    writer.writeheader()

    writer.writerows(valid_employees)

logging.info("Employee JSON file created")
logging.info("Employee CSV file created")

print("\nJSON and CSV files created successfully")

logging.info("Pipeline completed successfully")
```

### **Step 6: Execute the application**

```
python3 main.py
```

Expected output:

```plaintext
EMPLOYEE DATA PROCESSING
========================
Total Salary: 185000

HIGH SALARY EMPLOYEES
Ramesh 65000
Kiran 75000

JSON and CSV files created successfully
```

### **Step 7: Verify generated files**

```
ls -l
```

Expected files:

```plaintext
employee/
main.py
employees.csv
employees.json
pipeline.log
```

Read JSON:

```
cat employees.json
```

Read CSV:

```
cat employees.csv
```

Read logs:

```
cat pipeline.log
```

### **Step 8: Understand the real-time Azure connection**

Our application now has separate modules for:

| Module | Responsibility |
| --- | --- |
| `data.py` | Employee source data |
| `validation.py` | Data validation |
| `processing.py` | Business transformations |
| `main.py` | Pipeline orchestration |

In a future Azure project, we can extend this architecture with:

```plaintext
HR API
   |
   v
data_extraction.py
   |
   v
validation.py
   |
   v
transformation.py
   |
   v
storage.py
   |
   v
Azure Data Lake Storage Gen2
```

## **17\. Common Errors and Troubleshooting**

| Error | Reason | Solution |
| --- | --- | --- |
| `ModuleNotFoundError` | Module or package not found | Check installation and import path |
| `ImportError` | Requested name cannot be imported | Check function and module names |
| `FileNotFoundError` | File does not exist | Check file path |
| `PermissionError` | Insufficient file permissions | Check Linux permissions |
| `ModuleNotFoundError: pandas` | Pandas is not installed in the active environment | Install it using pip |
| `ImportError: circular import` | Modules depend on each other cyclically | Restructure imports |

### **Example 1: ModuleNotFoundError**

Incorrect:

```
import pandass
```

Error:

```plaintext
ModuleNotFoundError
```

Correct:

```
python -m pip install pandas
```

Then:

```
import pandas
```

### **Example 2: Incorrect module name**

Suppose your file is:

```plaintext
employee.py
```

Incorrect:

```
import employees
```

Correct:

```
import employee
```

### **Example 3: Check module location**

```
import os

print(os.getcwd())
print(os.listdir())
```

This helps identify the current directory and available files.

## **18\. Day 8 Hands-on Exercises**

Complete the following exercises yourself.

**Exercise 1:** Create a module named `addition.py` containing an addition function.

**Exercise 2:** Import the addition function into `main.py`.

**Exercise 3:** Import the `math` module and calculate the square root of 144.

**Exercise 4:** Use the `os` module to create a directory called `data`.

**Exercise 5:** Use the `datetime` module to display today's date.

**Exercise 6:** Create an employee dictionary and convert it into a JSON string.

**Exercise 7:** Create a CSV file containing five employee records.

**Exercise 8:** Use the logging module to record pipeline execution.

**Exercise 9:** Create an employee package containing separate data and salary modules.

**Exercise 10:** Install Pandas using a Python virtual environment.

**Exercise 11:** Create a Python application that imports three different modules.

**Exercise 12:** Build a small employee-processing application using modules.

### **Exercise solutions**

## **19\. Day 8 – Interview Questions and Answers**

Here are 20 important interview questions for Python Data Engineers.

**Q1. What is a Python module?**

A module is a Python file containing reusable code such as functions, variables and classes.

**Q2. What is a Python package?**

A package organizes related Python modules inside directories.

**Q3. What is the difference between module and package?**

-   Module: A single Python file.

-   Package: A directory containing related modules.

**Q4. What is the import statement?**

The `import` statement allows us to use code from another module.

**Q5. What is pip?**

pip is the standard Python package installer.

**Q6. What is PyPI?**

Python Package Index is a repository of Python software packages.

**Q7. What is the OS module?**

It provides functions for interacting with the operating system.

**Q8. What is the Sys module?**

It provides access to Python interpreter and runtime information.

**Q9. What is the JSON module?**

It helps encode and decode JSON data.

**Q10. What is the CSV module?**

It provides functions to read and write CSV files.

**Q11. What is the datetime module?**

It provides functionality for working with dates and times.

**Q12. What is the logging module?**

It records application events, warnings and errors.

**Q13. What is an alias in Python imports?**

An alias provides an alternative name for an imported module.

Example:

```
import pandas as pd
```

**Q14. What is** `json.dumps()`**?**

It converts a Python object into a JSON string.

**Q15. What is** `json.loads()`**?**

It converts a JSON string into a Python object.

**Q16. What is the difference between** `json.dump()` **and** `json.dumps()`**?**

-   `json.dump()` writes JSON data into a file.

-   `json.dumps()` returns JSON data as a string.

**Q17. Why do Data Engineers use Pandas?**

Pandas helps clean, transform, filter and analyze structured data.

**Q18. Why do we use virtual environments?**

Virtual environments isolate project dependencies and help avoid package conflicts.

**Q19. What is a ModuleNotFoundError?**

It occurs when Python cannot locate the requested module or package.

**Q20. Why are modules important in Azure Data Engineering?**

Modules help organize ETL applications into reusable components for extraction, validation, transformation, storage and logging.

## **20\. Day 8 Knowledge Assessment**

Test your understanding.

**Day 8 Python Quiz**

8 Questions

**1****.** **What is a Python module?**

A database

A Python file containing reusable code

An operating system

A storage account

**2****.** **Which command imports a module?**

include

load

import

module

**3****.** **Which module is used for JSON processing?**

os

json

math

sys

**4****.** **Which module helps interact with the operating system?**

os

random

csv

math

**5****.** **Which function converts a Python object into a JSON string?**

json.load()

json.loads()

json.dump()

json.dumps()

**6****.** **What does pip do?**

Runs Linux commands

Installs Python packages

Creates databases

Starts Azure

**7****.** **Which module is used for date and time operations?**

datetime

random

sys

csv

**8****.** **Why do we use virtual environments?**

To create databases

To isolate project dependencies

To install Ubuntu

To execute SQL

Submit answers0 of 8 answered

## **21\. Day 8 Homework**

Complete these tasks on your Ubuntu machine.

-   Create the Day 8 workspace.

-   Create three Python modules.

-   Import functions from other modules.

-   Practise `os`, `sys`, `math` and `datetime`.

-   Create JSON files using the JSON module.

-   Read and write CSV files.

-   Practise application logging.

-   Create a Python package.

-   Create and activate a virtual environment.

-   Install Pandas.

-   Complete the employee-processing mini-project.

-   Complete all 12 exercises.

-   Prepare answers for the 20 interview questions.

-   Complete the Day 8 quiz.

## **22\. What We Will Learn on Day 9**

# **Day 9 – Python Exception Handling**

Next lesson topics:

1.  What are exceptions?

2.  Common Python exceptions.

3.  `try` and `except`.

4.  Multiple except blocks.

5.  `else` block.

6.  `finally` block.

7.  Raising exceptions using `raise`.

8.  Custom exceptions.

9.  File handling error scenarios.

10.  API error handling.

11.  Azure Data Engineering pipeline error handling.

12.  Real-time employee data validation project.

**Important learning advice:** Modules and packages are essential for building professional Python applications. Practise creating separate files and importing functions instead of writing all your code in one file.

When you are ready, type **Day 9** and we will continue with the same detailed practical training.
