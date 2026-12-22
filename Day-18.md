# **Python for Azure Data Engineers – Day 18 of 30**

**Topic: Python Modules, Packages, Imports and Virtual Environments**

**Day:** 18 of 30
**Level:** Beginner to Intermediate
**Environment:** Ubuntu 24.04
**Python Version:** Python 3
**Workspace:** `~/azure-data-engineering/day18`

## **1\. Today's learning objectives**

By the end of today's lesson, you will understand:

1.  What Python modules are.

2.  Difference between modules and packages.

3.  How to use built-in Python modules.

4.  How to create custom Python modules.

5.  How to import functions and classes.

6.  What `__init__.py` is used for.

7.  How to create Python packages.

8.  How to create virtual environments using `venv`.

9.  How to install Python libraries using `pip`.

10.  How to manage dependencies using `requirements.txt`.

11.  How to build a reusable Python package for Azure Data Engineering.

## **2\. What is a Python module?**

A **module** is a Python file containing reusable code such as:

-   Functions

-   Variables

-   Classes

-   Statements

A Python module normally has the `.py` extension.

For example:

```plaintext
employee.py
database.py
logging_config.py
file_operations.py
```

Instead of writing all your code in one Python file, you can divide it into multiple modules and reuse them.

### **Example**

Create a directory:

```
mkdir -p ~/azure-data-engineering/day18
cd ~/azure-data-engineering/day18
```

Create a Python file:

```
nano employee.py
```

Add:

```
def employee_details():

    print("Employee Name: Ravi")
    print("Department: IT")
    print("Salary: 40000")

def employee_salary():

    print("Employee Salary: 40000")
```

Save the file.

Create another file:

```
nano main.py
```

Add:

```
import employee

employee.employee_details()

employee.employee_salary()
```

Run:

```
python3 main.py
```

Output:

```plaintext
Employee Name: Ravi
Department: IT
Salary: 40000
Employee Salary: 40000
```

**Explanation:**

-   `employee.py` is a module.

-   `main.py` imports the employee module.

-   `import employee` makes its accessible names available through the module namespace.

-   `employee.employee_details()` calls a function from that module.

## **3\. Different ways to import modules**

Python provides different import methods.

### **Method 1: Import complete module**

```
import math

print(math.sqrt(25))
print(math.factorial(5))
```

Output:

```plaintext
5.0
120
```

### **Method 2: Import specific function**

```
from math import sqrt

print(sqrt(64))
```

Output:

```plaintext
8.0
```

### **Method 3: Import multiple functions**

```
from math import sqrt, factorial

print(sqrt(100))
print(factorial(5))
```

Output:

```plaintext
10.0
120
```

### **Method 4: Import with alias**

```
import datetime as dt

current_time = dt.datetime.now()

print(current_time)
```

### **Method 5: Import all names**

```
from math import *

print(sqrt(81))
print(pow(2, 3))
```

Output:

```plaintext
9.0
8.0
```

**Best practice:** Avoid `from module import *` in production projects because it can create naming conflicts and make code difficult to understand.

## **4\. Important built-in Python modules**

Python provides many built-in modules that are useful in automation and data engineering.

| Module | Purpose | Data Engineering use |
| --- | --- | --- |
| `os` | Operating system operations | File and directory management |
| `sys` | Python runtime information | Command-line arguments and paths |
| `datetime` | Date and time operations | ETL timestamps |
| `json` | JSON processing | API data processing |
| `csv` | CSV file processing | Employee data extraction |
| `math` | Mathematical operations | Calculations |
| `logging` | Application logging | ETL monitoring |
| `time` | Time-related operations | Execution delays |
| `pathlib` | File path operations | File management |
| `subprocess` | Run external commands | Linux automation |

Let's practice important modules.

### **4.1 OS module**

The `os` module helps interact with the operating system.

Create:

```
nano os_example.py
```

Code:

```
import os

print("Current Directory:")
print(os.getcwd())

print("Operating System:")
print(os.name)

print("Files and Directories:")
print(os.listdir("."))

print("Home Directory:")
print(os.path.expanduser("~"))
```

Run:

```
python3 os_example.py
```

Example output:

```plaintext
Current Directory:
/home/user/azure-data-engineering/day18

Operating System:
posix

Files and Directories:
['employee.py', 'main.py', 'os_example.py']

Home Directory:
/home/user
```

The exact paths and filenames will depend on your system.

### **4.2 Sys module**

The `sys` module provides information about the Python runtime.

Create:

```
nano sys_example.py
```

Code:

```
import sys

print("Python Version:")
print(sys.version)

print("Python Executable:")
print(sys.executable)

print("Python Platform:")
print(sys.platform)

print("Command Line Arguments:")
print(sys.argv)
```

Run:

```
python3 sys_example.py Ravi IT
```

Output will look similar to:

```plaintext
Python Version:
3.x.x

Python Executable:
/usr/bin/python3

Python Platform:
linux

Command Line Arguments:
['sys_example.py', 'Ravi', 'IT']
```

Access individual arguments:

```
import sys

employee_name = sys.argv[1]
department = sys.argv[2]

print("Employee:", employee_name)
print("Department:", department)
```

Run:

```
python3 sys_example.py Ravi IT
```

Output:

```plaintext
Employee: Ravi
Department: IT
```

### **4.3 Datetime module**

The `datetime` module is useful for ETL execution timestamps and date transformations.

```
from datetime import datetime, date, timedelta

current_time = datetime.now()

print("Current Date and Time:", current_time)

print("Today's Date:", date.today())

tomorrow = date.today() + timedelta(days=1)

print("Tomorrow:", tomorrow)

formatted_date = current_time.strftime("%Y-%m-%d %H:%M:%S")

print("Formatted Date:", formatted_date)
```

Example output:

```plaintext
Current Date and Time: [current timestamp]
Today's Date: [today's date]
Tomorrow: [tomorrow's date]
Formatted Date: [formatted timestamp]
```

### **4.4 JSON module**

JSON is commonly used when extracting data from REST APIs.

Create:

```
nano json_example.py
```

Code:

```
import json

employee = {
    "employee_id": 101,
    "name": "Ravi",
    "department": "IT",
    "salary": 40000
}

# Convert Python dictionary to JSON string

json_data = json.dumps(employee, indent=4)

print("JSON Data:")
print(json_data)

# Convert JSON string to Python dictionary

python_data = json.loads(json_data)

print("Employee Name:", python_data["name"])
print("Employee Salary:", python_data["salary"])
```

Output:

```plaintext
JSON Data:
{
    "employee_id": 101,
    "name": "Ravi",
    "department": "IT",
    "salary": 40000
}

Employee Name: Ravi
Employee Salary: 40000
```

Important functions:

| Function | Purpose |
| --- | --- |
| `json.dumps()` | Python object to JSON string |
| `json.loads()` | JSON string to Python object |
| `json.dump()` | Python object to JSON file |
| `json.load()` | JSON file to Python object |

### **4.5 CSV module**

CSV files are commonly used for employee, sales, financial and transaction datasets.

Create:

```
nano csv_example.py
```

Code:

```
import csv

employees = [
    ["employee_id", "name", "department", "salary"],
    [101, "Ravi", "IT", 40000],
    [102, "Kiran", "HR", 35000],
    [103, "Suresh", "Finance", 50000]
]

with open("employees.csv", "w", newline="") as file:

    writer = csv.writer(file)

    writer.writerows(employees)

print("Employee CSV file created successfully")
```

Run:

```
python3 csv_example.py
```

Verify:

```
cat employees.csv
```

Output:

```csv
employee_id,name,department,salary
101,Ravi,IT,40000
102,Kiran,HR,35000
103,Suresh,Finance,50000
```

## **5\. What is a custom Python module?**

A custom module is a Python file that you create to store reusable functions, classes and variables.

Example project:

```plaintext
day18/
├── main.py
├── employee.py
├── salary.py
└── department.py
```

### **Step 1: Create employee.py**

```
nano employee.py
```

Code:

```
def employee_details(name, employee_id):

    print("Employee Name:", name)

    print("Employee ID:", employee_id)
```

### **Step 2: Create salary.py**

```
nano salary.py
```

Code:

```
def calculate_salary(basic_salary, bonus):

    total_salary = basic_salary + bonus

    return total_salary
```

### **Step 3: Create department.py**

```
nano department.py
```

Code:

```
def department_details():

    print("Department: Information Technology")
```

### **Step 4: Import all modules into main.py**

```
nano main.py
```

Code:

```
import employee
import salary
import department

employee.employee_details("Ravi", 101)

total = salary.calculate_salary(40000, 5000)

print("Total Salary:", total)

department.department_details()
```

Run:

```
python3 main.py
```

Output:

```plaintext
Employee Name: Ravi
Employee ID: 101
Total Salary: 45000
Department: Information Technology
```

**Real-time use:** Separate your extraction, transformation, validation and loading functions into different modules so they can be reused across ETL jobs.

## **6\. What is a Python package?**

A **package** is a directory that groups related Python modules together.

A package helps organize large applications.

Example:

```plaintext
azure_project/
│
├── main.py
│
└── employee_package/
    ├── __init__.py
    ├── employee.py
    ├── salary.py
    └── department.py
```

### **Step 1: Create package directory**

```
mkdir -p employee_package
```

### **Step 2: Create** `__init__.py`

```
touch employee_package/__init__.py
```

### **Step 3: Create employee module**

```
nano employee_package/employee.py
```

Code:

```
def employee_details():

    print("Employee Name: Ravi")

    print("Employee ID: 101")
```

### **Step 4: Create salary module**

```
nano employee_package/salary.py
```

Code:

```
def calculate_salary():

    basic_salary = 40000

    bonus = 5000

    return basic_salary + bonus
```

### **Step 5: Import package modules**

Create `main.py`:

```
from employee_package import employee
from employee_package import salary

employee.employee_details()

total_salary = salary.calculate_salary()

print("Total Salary:", total_salary)
```

Run:

```
python3 main.py
```

Output:

```plaintext
Employee Name: Ravi
Employee ID: 101
Total Salary: 45000
```

### **What is** `__init__.py`**?**

`__init__.py` is a special Python file used to initialize a regular package and optionally expose selected package-level names.

It can be empty.

Modern Python also supports namespace packages without `__init__.py`, but using it is still common for conventional project structures.

Example:

```
from .employee import employee_details
from .salary import calculate_salary
```

Now you can import directly:

```
from employee_package import employee_details, calculate_salary

employee_details()

print(calculate_salary())
```

## **7\. What is a Python virtual environment?**

A **virtual environment** is an isolated Python environment for a project.

Different projects may require different versions of libraries.

For example:

-   Project 1 may use one version of `requests`.

-   Project 2 may use another version.

-   Project 3 may require Azure SDK libraries.

Virtual environments help prevent dependency conflicts between projects.

### **Step 1: Check Python version**

```
python3 --version
```

### **Step 2: Install venv support if required**

On Ubuntu 24.04:

```
sudo apt update

sudo apt install python3-venv -y
```

### **Step 3: Create virtual environment**

Navigate to the workspace:

```
cd ~/azure-data-engineering/day18
```

Create environment:

```
python3 -m venv venv
```

This creates a directory named `venv`.

### **Step 4: Activate virtual environment**

```
source venv/bin/activate
```

Your terminal should display something similar to:

```plaintext
(venv) user@ubuntu:~/azure-data-engineering/day18$
```

### **Step 5: Verify Python location**

```
which python
```

Expected path:

```plaintext
/home/user/azure-data-engineering/day18/venv/bin/python
```

Check pip:

```
python -m pip --version
```

### **Step 6: Deactivate virtual environment**

```
deactivate
```

Your terminal returns to the normal environment.

## **8\. What is pip?**

`pip` is Python's package installer.

It is used to install, upgrade and remove third-party Python libraries.

Examples:

| Library | Purpose |
| --- | --- |
| `requests` | HTTP/API communication |
| `pandas` | Data analysis and processing |
| `numpy` | Numerical calculations |
| `openpyxl` | Excel file processing |
| `pyodbc` | Database connectivity through ODBC |
| `azure-storage-blob` | Azure Blob Storage operations |
| `azure-identity` | Azure authentication |
| `azure-keyvault-secrets` | Azure Key Vault integration |
| `pyspark` | Apache Spark Python API |

### **Step 1: Activate virtual environment**

```
cd ~/azure-data-engineering/day18

source venv/bin/activate
```

### **Step 2: Upgrade pip**

```
python -m pip install --upgrade pip
```

### **Step 3: Install requests**

```
python -m pip install requests
```

Verify:

```
python -m pip show requests
```

### **Step 4: Install multiple libraries**

```
python -m pip install pandas numpy openpyxl
```

### **Step 5: List installed libraries**

```
python -m pip list
```

### **Step 6: Uninstall a library**

```
python -m pip uninstall requests
```

## **9\. What is requirements.txt?**

`requirements.txt` is a text file used to record Python dependencies for a project.

It helps other developers install the same project dependencies.

### **Step 1: Create requirements.txt**

Make sure your virtual environment is activated.

```
python -m pip install requests pandas numpy
```

Generate the file:

```
python -m pip freeze > requirements.txt
```

View:

```
cat requirements.txt
```

Example:

```plaintext
numpy==...
pandas==...
requests==...
```

The exact versions depend on your installed environment.

### **Step 2: Install dependencies from requirements.txt**

On another environment:

```
python3 -m venv venv

source venv/bin/activate

python -m pip install -r requirements.txt
```

### **Why is this important?**

In a real project:

1.  Developer creates the Python application.

2.  Developer installs the required libraries.

3.  Developer creates `requirements.txt`.

4.  Code and dependency file are committed to Git.

5.  Jenkins or another CI/CD platform installs dependencies.

6.  The application executes in the deployment environment.

## **10\. Python project structure for Azure Data Engineering**

A real-world Python data engineering project should be organized into reusable modules.

Example:

```plaintext
azure-data-engineering/
│
└── employee_etl/
    │
    ├── main.py
    ├── requirements.txt
    ├── README.md
    │
    ├── config/
    │   └── settings.py
    │
    ├── extraction/
    │   ├── __init__.py
    │   └── extract_employee.py
    │
    ├── transformation/
    │   ├── __init__.py
    │   └── transform_employee.py
    │
    ├── loading/
    │   ├── __init__.py
    │   └── load_employee.py
    │
    ├── utils/
    │   ├── __init__.py
    │   └── logger.py
    │
    └── tests/
        └── test_employee.py
```

**Explanation:**

| Directory/file | Responsibility |
| --- | --- |
| `main.py` | Application entry point |
| `config/` | Configuration settings |
| `extraction/` | Read source data |
| `transformation/` | Clean and transform data |
| `loading/` | Load processed data |
| `utils/` | Shared utilities |
| `tests/` | Automated tests |
| `requirements.txt` | Project dependencies |

This modular design makes the project easier to maintain, test and deploy.

## **11\. Mini project: Build a reusable Python ETL package**

Hands-on project

**Project objective:** Create a modular employee ETL application using Python modules and packages.

### **Step 1: Create project directories**

```
cd ~/azure-data-engineering/day18

mkdir -p employee_etl/extraction
mkdir -p employee_etl/transformation
mkdir -p employee_etl/loading
mkdir -p employee_etl/utils
```

Create package files:

```
touch employee_etl/__init__.py
touch employee_etl/extraction/__init__.py
touch employee_etl/transformation/__init__.py
touch employee_etl/loading/__init__.py
touch employee_etl/utils/__init__.py
```

### **Step 2: Create input CSV**

Create:

```
nano employees.csv
```

Data:

```csv
employee_id,name,department,salary
101,Ravi,IT,40000
102,Kiran,HR,35000
103,Suresh,Finance,50000
104,Anil,IT,45000
```

### **Step 3: Create extraction module**

File:

```plaintext
employee_etl/extraction/extract_employee.py
```

Code:

```
import csv

def extract_employee_data(filename):

    employees = []

    with open(filename, "r", newline="") as file:

        reader = csv.DictReader(file)

        for row in reader:

            employees.append(row)

    print("Employee data extracted successfully")

    return employees
```

### **Step 4: Create transformation module**

File:

```plaintext
employee_etl/transformation/transform_employee.py
```

Code:

```
def transform_employee_data(employees):

    transformed_employees = []

    for employee in employees:

        employee["salary"] = int(employee["salary"])

        employee["salary_category"] = (
            "High"
            if employee["salary"] >= 40000
            else "Normal"
        )

        transformed_employees.append(employee)

    print("Employee data transformed successfully")

    return transformed_employees
```

### **Step 5: Create loading module**

File:

```plaintext
employee_etl/loading/load_employee.py
```

Code:

```
import csv

def load_employee_data(employees, filename):

    fieldnames = [
        "employee_id",
        "name",
        "department",
        "salary",
        "salary_category"
    ]

    with open(filename, "w", newline="") as file:

        writer = csv.DictWriter(
            file,
            fieldnames=fieldnames
        )

        writer.writeheader()

        writer.writerows(employees)

    print("Employee data loaded successfully")
```

### **Step 6: Create logging utility**

File:

```plaintext
employee_etl/utils/logger.py
```

Code:

```
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s",
    handlers=[
        logging.FileHandler("etl.log"),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger("EmployeeETL")
```

### **Step 7: Create main.py**

```
nano main.py
```

Code:

```
from employee_etl.extraction.extract_employee import (
    extract_employee_data
)

from employee_etl.transformation.transform_employee import (
    transform_employee_data
)

from employee_etl.loading.load_employee import (
    load_employee_data
)

from employee_etl.utils.logger import logger

def main():

    try:

        logger.info("ETL process started")

        employees = extract_employee_data("employees.csv")

        transformed_data = transform_employee_data(employees)

        load_employee_data(
            transformed_data,
            "processed_employees.csv"
        )

        logger.info("ETL process completed successfully")

    except Exception:

        logger.exception("ETL process failed")

        raise

if __name__ == "__main__":

    main()
```

### **Step 8: Execute ETL application**

```
python3 main.py
```

Expected output:

```plaintext
Employee data extracted successfully
Employee data transformed successfully
Employee data loaded successfully
```

You will also see timestamped log messages.

### **Step 9: Verify output**

```
cat processed_employees.csv
```

Expected output:

```csv
employee_id,name,department,salary,salary_category
101,Ravi,IT,40000,High
102,Kiran,HR,35000,Normal
103,Suresh,Finance,50000,High
104,Anil,IT,45000,High
```

Check log file:

```
cat etl.log
```

### **Step 10: Verify project structure**

```
tree .
```

If `tree` is not installed:

```
sudo apt install tree -y
```

## **12\. How this project connects to Azure Data Engineering**

The local ETL project can be extended to use Azure services.

**Source system**

Employee API / SQL Server / CSV

**Python extraction module**

Extract records using API, CSV or database connectors

**Transformation module**

Clean, validate and transform data

**Azure Data Lake Storage Gen2**

Store raw and processed data

**Azure SQL / Analytics**

Serve transformed data for reporting and analytics

Possible Azure libraries:

```
python -m pip install azure-identity
python -m pip install azure-storage-blob
python -m pip install azure-keyvault-secrets
```

These libraries help with Azure authentication, storage operations and secret management.

**Important:** Do not hardcode Azure passwords, access keys or connection strings in Python modules. Use managed identity or another secure authentication method, and Azure Key Vault where appropriate.

## **13\. Important interview questions and answers**

**Q1. What is a Python module?**

A module is a Python file containing reusable functions, classes and variables.

**Q2. What is a Python package?**

A package is a directory that groups related Python modules.

**Q3. What is the difference between a module and a package?**

A module is generally a single Python file. A package organizes multiple modules into a directory structure.

**Q4. What is** `__init__.py`**?**

It is a special file used to initialize a regular Python package and optionally expose package-level functions and classes.

**Q5. What is the purpose of the** `import` **statement?**

It allows a Python program to use code defined in another module or package.

**Q6. What is the difference between** `import module` **and** `from module import function`**?**

`import module` imports the module namespace. `from module import function` imports a specific name directly.

**Q7. What is a virtual environment?**

A virtual environment is an isolated Python environment used to manage project-specific dependencies.

**Q8. What is pip?**

Pip is a Python package installer used to install and manage external libraries.

**Q9. What is requirements.txt?**

It is a file that records project dependencies and their versions.

**Q10. Why do Data Engineers use Python packages?**

They help organize reusable ETL code into extraction, transformation, loading, configuration and utility components.

**Q11. What is the difference between a built-in module and an external package?**

Built-in modules are included with Python. External packages are installed separately, usually using pip.

**Q12. Why should we use virtual environments in production projects?**

They isolate project dependencies and reduce conflicts between applications.

**Q13. What is the purpose of** `if __name__ == "__main__":`**?**

It ensures that the specified code runs when the file is executed directly, rather than when it is imported as a module.

**Q14. How do you install project dependencies on another server?**

Create or activate a virtual environment and run:

```
python -m pip install -r requirements.txt
```

**Q15. How can Python modules help in Azure Data Factory projects?**

They allow reusable Python ETL logic to be organized and executed through supported integration methods, such as Azure Batch or Azure Databricks activities, depending on the architecture.

## **14\. Practical exercises**

### **Exercise 1: Create a custom module**

Create `addition.py`:

```
def add(a, b):

    return a + b
```

Import it into `main.py`:

```
import addition

result = addition.add(10, 20)

print(result)
```

Expected output:

```plaintext
30
```

### **Exercise 2: Create a module for employee salary**

Create `salary.py`:

```
def calculate_salary(basic, bonus):

    return basic + bonus
```

Import it and calculate salary.

Expected output:

```plaintext
Total Salary: 55000
```

### **Exercise 3: Create a virtual environment**

Run:

```
python3 -m venv myenv

source myenv/bin/activate

python -m pip install requests

python -m pip list

deactivate
```

### **Exercise 4: Create a JSON processing module**

Create a module that:

1.  Accepts employee information.

2.  Converts the information to JSON.

3.  Saves it into `employee.json`.

4.  Reads the JSON file.

5.  Prints the employee name and department.

### **Exercise 5: Build a modular ETL application**

Create separate modules for:

1.  Extracting employee data.

2.  Transforming employee salary.

3.  Loading processed employee records.

4.  Logging ETL execution.

## **15\. Day 18 knowledge check**

**Day 18 quiz**

0/5 answered

**1****.** **What is a Python module?**

A Python file containing reusable code

A Linux directory

A database

A virtual machine

**2****.** **Which file is commonly used to initialize a regular Python package?**

main.py

requirements.txt

\_\_init\_\_.py

config.json

**3****.** **Which command creates a virtual environment?**

pip create venv

python3 -m venv venv

python install venv

mkdir python

**4****.** **Which command installs dependencies from requirements.txt?**

pip list

pip freeze

pip install -r requirements.txt

pip show requirements

**5****.** **Which module is used to process JSON data?**

csv

json

math

sys

Submit answers

## **16\. Day 18 homework**

Complete the following tasks on Ubuntu 24.04:

1.  Create five custom Python modules.

2.  Create one package containing those modules.

3.  Import functions from different modules.

4.  Create a virtual environment.

5.  Install `requests`, `pandas` and `numpy`.

6.  Generate a `requirements.txt` file.

7.  Create a modular employee ETL application.

8.  Explain the difference between a module and a package.

9.  Explain why virtual environments are important.

10.  Describe how you would deploy a modular Python application in an Azure environment.

## **17\. Day 18 completion checklist**

-   Understand Python modules.

-   Understand Python packages.

-   Practice import statements.

-   Practice built-in modules.

-   Create custom modules.

-   Create a package using `__init__.py`.

-   Create a virtual environment.

-   Activate and deactivate the environment.

-   Install packages using pip.

-   Create requirements.txt.

-   Complete the modular ETL project.

-   Practice interview questions.

## **18\. Preview of Day 19**

**Topic: Python API Integration – REST APIs, HTTP Requests and JSON Data Processing**

Tomorrow we will learn:

1.  What is an API?

2.  What is a REST API?

3.  HTTP methods: GET, POST, PUT, PATCH and DELETE.

4.  HTTP status codes.

5.  Installing and using the `requests` library.

6.  Sending GET requests.

7.  Sending POST requests.

8.  Processing API responses.

9.  Extracting JSON data from APIs.

10.  API authentication basics.

11.  API error handling and timeouts.

12.  Building a practical API-to-CSV employee data extraction project.

**Today's target:** Build a modular Python ETL application, understand virtual environments and manage dependencies using `requirements.txt`.