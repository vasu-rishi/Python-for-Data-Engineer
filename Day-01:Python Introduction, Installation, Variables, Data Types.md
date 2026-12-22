# **Day 1 – Python Fundamentals for Azure Data Engineer**

Day 1 of 30

Beginner

Detailed Training

**Environment:** Ubuntu 24.04
**Cloud platform:** Microsoft Azure
**Focus:** ADLS Gen2, Azure Data Factory, Azure Databricks and PySpark.

Welcome to your 30-day Python for Azure Data Engineer course.

We will start from zero. You do not need previous Python programming experience.

The goal is not simply to learn Python syntax. The goal is to become comfortable writing Python programs that solve practical Data Engineering problems.

## **1\. Complete 30-day learning roadmap**

| Module | Days | Topics |
| --- | --- | --- |
| Python fundamentals | 1–10 | Variables, data types, operators, loops, collections, functions, files and exceptions |
| Intermediate Python | 11–18 | OOP, modules, generators, decorators, APIs, SQL and Pandas |
| Data Engineering Python | 19–24 | ETL, CSV, JSON, Parquet, data cleaning, incremental loads and APIs |
| Python with Azure | 25–30 | Azure SDK, ADLS Gen2, ADF, Databricks, PySpark and end-to-end project |

## **2\. Today's learning objectives**

By the end of Day 1, you should be able to:

1.  Explain what Python is and how it is used in Data Engineering.

2.  Install and run Python on Ubuntu 24.04.

3.  Understand variables and naming conventions.

4.  Work with Python data types.

5.  Identify integer, float, string and Boolean values.

6.  Understand lists, tuples, sets and dictionaries.

7.  Check data types using `type()`.

8.  Convert values using type casting.

9.  Accept values using `input()`.

10.  Write basic employee and Azure configuration programs.

## **3\. What is Python?**

Python is a high-level, interpreted, general-purpose programming language.

Let's understand these terms.

| Term | Explanation |
| --- | --- |
| High-level | Easier for humans to read and write |
| Interpreted | Python code is executed by the Python runtime |
| General-purpose | Used for many different types of applications |
| Dynamically typed | You do not declare a variable's type in advance |

### **Why do Azure Data Engineers use Python?**

Imagine that a company has employee information stored in an HR application.

You need to move that data into Azure Data Lake Storage Gen2.

You might perform the following tasks:

1.  Connect to an HR API.

2.  Extract employee information.

3.  Read CSV and JSON files.

4.  Validate employee records.

5.  Clean incorrect or missing values.

6.  Transform the data.

7.  Store it in ADLS Gen2.

8.  Use Databricks and PySpark for larger transformations.

Python helps automate these operations.

## **4\. Python in Azure Data Engineering architecture**

[Azure Storage & ADLS Gen2: Where Does Your Data Actually Live? | recode hive](https://images.openai.com/static-rsc-4/0OnDJpxU0zhz2XEzLiHGKPkjLb6Uzj9jCjthkT1pfUpLaC_GnB_0ZLkQD7LwpwyI32g9LeUueoX1yijJzs3HiUi0HZawyldkzJvlLcXPBJo3znrqlmxYmvL-JdE3bLhFPjmKCKDnpb_U7pcHzw5QVkaDE6UnRi1DbGIyJnBQzhA?purpose=inline)

Understand the role of each technology:

| Technology | Purpose |
| --- | --- |
| Python | Programming, extraction, transformation and automation |
| REST API | Retrieve data from external applications |
| Azure Data Factory | Orchestrate and schedule pipelines |
| ADLS Gen2 | Store raw and processed data |
| Azure Databricks | Develop and execute data processing workloads |
| PySpark | Process large datasets across distributed compute |
| Delta Lake | Manage reliable data tables |
| Azure SQL | Store structured relational data |
| Power BI | Visualize analytical results |

### **Example of a real-time project**

Suppose HR sends employee data every day.

A typical architecture could be:

**HR Application / REST API**

Employee source data

Ingestion and orchestration

**Azure Data Factory**

Schedules and manages the pipeline

**ADLS Gen2 – Bronze**

Raw employee records

**Azure Databricks – PySpark**

Clean, validate and transform data

**ADLS Gen2 – Silver and Gold**

Cleaned and business-ready data

Today's Python fundamentals are the starting point for developing the code used in this architecture.

**Important:** We will not connect to Azure today. We will first learn Python locally. Azure connections, authentication and actual cloud operations come later in Days 25–30.

# **Module 1 – Python Installation and Environment Setup**

## **5\. Install Python on Ubuntu 24.04**

Ubuntu 24.04 commonly ships with Python 3.12.

Let's verify the installation.

### **Step 1: Open Ubuntu terminal**

Press:

```plaintext
CTRL + ALT + T
```

Execute:

```
python3 --version
```

Expected output will look like:

```plaintext
Python 3.12.x
```

Your patch version may differ.

### **Step 2: Check Python executable**

```
which python3
```

Example output:

```plaintext
/usr/bin/python3
```

This tells you where the system Python executable is located.

### **Step 3: Check pip**

```
python3 -m pip --version
```

If pip is unavailable, install the required Ubuntu packages:

```
sudo apt update

sudo apt install python3 python3-pip python3-venv -y
```

Explanation:

| Command or package | Purpose |
| --- | --- |
| `apt update` | Refresh Ubuntu package information |
| `python3` | Python interpreter |
| `python3-pip` | Python package installer |
| `python3-venv` | Create isolated Python environments |

### **Step 4: Create your Python course directory**

```
mkdir -p ~/azure-data-engineering/python-course/day1

cd ~/azure-data-engineering/python-course/day1
```

Explanation:

-   `mkdir` creates a directory.

-   `-p` creates parent directories if needed.

-   `~` represents your home directory.

-   `cd` changes the current directory.

Verify:

```
pwd
```

Example:

```plaintext
/home/your-user/azure-data-engineering/python-course/day1
```

### **Step 5: Create a virtual environment**

A virtual environment isolates Python packages for a particular project.

This is especially useful when working with Azure SDKs, Pandas, PySpark and other libraries.

Execute:

```
python3 -m venv .venv
```

Activate it:

```
source .venv/bin/activate
```

Your terminal prompt should show something similar to:

```plaintext
(.venv) user@ubuntu:~/azure-data-engineering/python-course/day1$
```

Check Python:

```
python --version
```

### **Step 6: Check pip inside the virtual environment**

```
python -m pip --version
```

Upgrade pip within the virtual environment:

```
python -m pip install --upgrade pip
```

**Important Ubuntu note:** Ubuntu 24.04 protects its system-managed Python installation from unrestricted global pip package installation. Use virtual environments for course packages rather than forcing system-wide pip installation.

### **Step 7: Create your first Python file**

```
nano day1.py
```

Enter:

```
print("Welcome to Python for Azure Data Engineering")
```

Save the file:

-   Press `CTRL + O`.

-   Press Enter.

-   Press `CTRL + X`.

Run:

```
python day1.py
```

Expected output:

```plaintext
Welcome to Python for Azure Data Engineering
```

First Python program completed

You have successfully executed Python on Ubuntu 24.04.

# **Module 2 – Python Fundamentals**

## **6\. Understanding Python program structure**

Let's examine the first program.

```
print("Welcome to Python for Azure Data Engineering")
```

Line-by-line explanation:

| Code | Meaning |
| --- | --- |
| `print` | Python built-in function used to display output |
| `(` | Starts the function arguments |
| `"Welcome..."` | String value |
| `)` | Ends the function call |

Example with multiple print statements:

```
print("Python")
print("Azure")
print("Data Engineering")
```

Output:

```plaintext
Python
Azure
Data Engineering
```

You can also display several values in one statement:

```
print("Python", "Azure", "Data Engineering")
```

Output:

```plaintext
Python Azure Data Engineering
```

## **7\. Python Variables**

### **What is a variable?**

A variable is a name that refers to an object containing a value.

Think of a variable as a label that helps you access information in your Python program.

### **Syntax**

```
variable_name = value
```

Example:

```
employee_name = "Ramesh"
```

Here:

-   `employee_name` is the variable name.

-   `=` assigns a value to the variable.

-   `"Ramesh"` is the string value.

### **Example 1: Create different variables**

```
employee_id = 101

employee_name = "Ramesh"

department = "IT"

salary = 65000

location = "Hyderabad"
```

Display them:

```
print(employee_id)

print(employee_name)

print(department)

print(salary)

print(location)
```

Output:

```plaintext
101
Ramesh
IT
65000
Hyderabad
```

### **Example 2: Use variables in a message**

```
employee_name = "Ramesh"

department = "IT"

print("Employee Name:", employee_name)

print("Department:", department)
```

### **Example 3: Update a variable**

```
salary = 50000

print("Old Salary:", salary)

salary = 65000

print("Updated Salary:", salary)
```

Output:

```plaintext
Old Salary: 50000
Updated Salary: 65000
```

The variable now refers to the new integer value.

### **Real-time Azure Data Engineering example**

Suppose you are preparing a configuration for a data pipeline.

```
source_name = "HR_API"

target_name = "ADLS_GEN2"

file_format = "parquet"

environment = "development"

print("Source:", source_name)

print("Target:", target_name)

print("File Format:", file_format)

print("Environment:", environment)
```

Output:

```plaintext
Source: HR_API
Target: ADLS_GEN2
File Format: parquet
Environment: development
```

These variables describe the pipeline configuration.

Later, we will connect them to actual Azure services.

## **8\. Rules for Python Variable Names**

Python variable names must follow specific naming rules.

| Rule | Example |
| --- | --- |
| Must start with a letter or underscore | `employee_name` |
| Cannot start with a number | `employee1` is valid |
| Cannot contain spaces | `employee_name` |
| Can contain numbers after the first character | `employee2` |
| Case-sensitive | `name` and `Name` differ |
| Cannot use Python keywords | Do not use `class` as a variable |

### **Valid variable names**

```
employee_name = "Ramesh"

employee_id = 101

employee1 = "Suresh"

_employee = "Kiran"
```

### **Invalid variable names**

```
# 1employee = 101
# employee name = "Ramesh"
# class = "IT"
```

These examples are invalid because of Python's naming rules.

### **Naming convention: snake\_case**

Python commonly uses `snake_case` for variables.

Good examples:

```
employee_name = "Ramesh"

employee_id = 101

total_records = 1000

source_file_name = "employee.csv"

target_storage_account = "mystorageaccount"
```

Avoid unclear variable names such as:

```
a = 101

x = 500

d = "IT"
```

Descriptive names make Data Engineering code easier to maintain.

## **9\. Case Sensitivity**

Python is case-sensitive.

Example:

```
name = "Ramesh"

Name = "Suresh"

NAME = "Kiran"

print(name)

print(Name)

print(NAME)
```

Output:

```plaintext
Ramesh
Suresh
Kiran
```

These are three separate variables.

## **10\. Dynamic Typing in Python**

Python determines the type of a value automatically.

You do not need to specify a variable's data type when creating it.

Example:

```
data = 100

print(data)

print(type(data))

data = "Employee Records"

print(data)

print(type(data))
```

Output:

```plaintext
100
<class 'int'>
Employee Records
<class 'str'>
```

Explanation:

Initially, `data` refers to an integer object.

Later, it refers to a string object.

This behavior is called dynamic typing.

**Interview point:** Python is dynamically typed, but it is also strongly typed. It does not automatically combine incompatible values such as strings and integers using arithmetic operations.

# **Module 3 – Python Data Types**

## **11\. What are Data Types?**

A data type defines the kind of value represented by an object.

For example:

```
employee_id = 101

employee_name = "Ramesh"

salary = 65000.50

is_active = True
```

These variables contain different types of data.

Python has several built-in data types.

| Category | Data types |
| --- | --- |
| Numeric | `int`, `float`, `complex` |
| Text | `str` |
| Boolean | `bool` |
| Sequence | `list`, `tuple`, `range` |
| Set | `set`, `frozenset` |
| Mapping | `dict` |
| None | `NoneType` |

Let's understand the important ones individually.

## **12\. Integer – int**

An integer represents whole numbers without a decimal component.

Examples:

```
employee_id = 101

age = 30

number_of_records = 1000

print(employee_id)

print(age)

print(number_of_records)
```

Output:

```plaintext
101
30
1000
```

### **Real-time Data Engineering example**

```
source_count = 10000

target_count = 9500

failed_records = 500

print("Source Count:", source_count)

print("Target Count:", target_count)

print("Failed Records:", failed_records)
```

Here all three variables represent integer values.

## **13\. Float – float**

A float represents numbers with a decimal component.

Example:

```
salary = 65000.50

percentage = 85.5

average_salary = 62500.75

print(salary)

print(percentage)

print(average_salary)
```

Output:

```plaintext
65000.5
85.5
62500.75
```

### **Real-time Data Engineering example**

Suppose you are calculating the average salary of employees.

```
total_salary = 300000

total_employees = 5

average_salary = total_salary / total_employees

print("Average Salary:", average_salary)
```

Output:

```plaintext
Average Salary: 60000.0
```

The `/` operator produces a float.

## **14\. Complex – complex**

Complex numbers contain a real part and an imaginary part.

Example:

```
number = 10 + 5j

print(number)

print(type(number))
```

Output:

```plaintext
(10+5j)
<class 'complex'>
```

Complex numbers are useful in specialized scientific and mathematical applications, but they are not commonly needed in everyday Azure Data Engineering pipelines.

## **15\. String – str**

A string represents text.

Strings are created using single quotes, double quotes or triple quotes.

Example:

```
employee_name = "Ramesh"

department = 'Data Engineering'

message = """Welcome to Azure Data Engineering"""

print(employee_name)

print(department)

print(message)
```

Output:

```plaintext
Ramesh
Data Engineering
Welcome to Azure Data Engineering
```

### **Real-time Data Engineering example**

```
source_system = "HR_APPLICATION"

storage_account = "mystorageaccount"

container_name = "employee-data"

file_format = "parquet"

print(source_system)

print(storage_account)

print(container_name)

print(file_format)
```

String values are used heavily when working with API endpoints, filenames, table names and storage paths.

**Important:** Do not store passwords, client secrets or access tokens directly in your Python source code.

## **16\. Boolean – bool**

Boolean stores only two possible values:

```
True
False
```

Example:

```
is_active = True

is_data_loaded = False

print(is_active)

print(is_data_loaded)

print(type(is_active))
```

Output:

```plaintext
True
False
<class 'bool'>
```

### **Real-time Data Engineering example**

Suppose a pipeline should start only when source data is available.

```
source_available = True

if source_available:
    print("Source data is available")
else:
    print("Source data is unavailable")
```

Output:

```plaintext
Source data is available
```

We will learn conditional statements in detail on Day 2.

## **17\. List – list**

A list stores multiple values in an ordered and changeable collection.

Example:

```
employees = ["Ramesh", "Suresh", "Kiran"]

print(employees)

print(type(employees))
```

Output:

```plaintext
['Ramesh', 'Suresh', 'Kiran']
<class 'list'>
```

You can access elements using indexes.

```
print(employees[0])
```

Output:

```plaintext
Ramesh
```

**Data Engineering example:**

```
employee_ids = [101, 102, 103, 104, 105]
```

This can represent a collection of employee IDs retrieved from a source system.

We will learn lists in detail on Day 5.

## **18\. Tuple – tuple**

A tuple stores multiple values in an ordered but immutable collection.

Example:

```
database_details = ("AzureSQL", "EmployeeDB", 1433)

print(database_details)

print(type(database_details))
```

Output:

```plaintext
('AzureSQL', 'EmployeeDB', 1433)
<class 'tuple'>
```

You can read the values:

```
print(database_details[0])
```

Output:

```plaintext
AzureSQL
```

However, you cannot directly change an element after creating the tuple.

We will learn tuples in detail on Day 6.

## **19\. Set – set**

A set stores unique values.

Example:

```
departments = {"IT", "HR", "Finance", "IT"}

print(departments)

print(type(departments))
```

The resulting set contains:

```plaintext
{'IT', 'HR', 'Finance'}
```

The duplicate `IT` is automatically eliminated.

**Data Engineering example:**

```
source_ids = {101, 102, 103, 101, 104}

print(source_ids)
```

This is useful when identifying unique values.

We will learn sets in detail on Day 6.

## **20\. Dictionary – dict**

A dictionary stores information using key-value pairs.

Example:

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT",
    "salary": 65000
}

print(employee)

print(type(employee))
```

Output:

```plaintext
{'id': 101, 'name': 'Ramesh', 'department': 'IT', 'salary': 65000}
<class 'dict'>
```

Access values using keys:

```
print(employee["name"])

print(employee["salary"])
```

Output:

```plaintext
Ramesh
65000
```

**Data Engineering example:** Dictionaries are one of the most common structures used to represent JSON API responses.

We will learn dictionaries in detail on Day 6.

## **21\. NoneType – None**

`None` represents the absence of a value.

Example:

```
middle_name = None

print(middle_name)

print(type(middle_name))
```

Output:

```plaintext
None
<class 'NoneType'>
```

### **Real-time Data Engineering example**

Suppose an employee record does not provide a middle name.

```
employee = {
    "id": 101,
    "first_name": "Ramesh",
    "middle_name": None,
    "last_name": "Kumar"
}

print(employee["middle_name"])
```

Output:

```plaintext
None
```

This is useful when processing optional fields in API and JSON data.

## **22\. Complete Python Data Types Summary**

| Data type | Example | Description |
| --- | --- | --- |
| `int` | `101` | Whole number |
| `float` | `65000.50` | Decimal number |
| `complex` | `10+5j` | Complex number |
| `str` | `"Python"` | Text |
| `bool` | `True` | Boolean value |
| `list` | `[101, 102]` | Ordered, mutable collection |
| `tuple` | `(101, 102)` | Ordered, immutable collection |
| `set` | `{101, 102}` | Unique elements |
| `dict` | `{"id": 101}` | Key-value pairs |
| `range` | `range(5)` | Integer sequence |
| `NoneType` | `None` | No value |

# **Module 4 – Checking Data Types**

## **23\. Using type()**

Python provides the built-in `type()` function to identify the type of an object.

Syntax:

```
type(variable)
```

### **Example**

```
employee_id = 101

employee_name = "Ramesh"

salary = 65000.50

is_active = True

print(type(employee_id))

print(type(employee_name))

print(type(salary))

print(type(is_active))
```

Expected output:

```plaintext
<class 'int'>
<class 'str'>
<class 'float'>
<class 'bool'>
```

### **Real-time Data Engineering example**

Suppose you receive employee data from a source system. Before performing calculations, you want to examine the types of the values.

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "salary": 65000.50,
    "active": True
}

for key, value in employee.items():

    print(key, ":", type(value))
```

Output:

```plaintext
id : <class 'int'>
name : <class 'str'>
salary : <class 'float'>
active : <class 'bool'>
```

## **24\. Using isinstance()**

The `isinstance()` function checks whether an object belongs to a particular type or class.

Example:

```
employee_id = 101

print(isinstance(employee_id, int))

print(isinstance(employee_id, str))
```

Output:

```plaintext
True
False
```

### **Real-time Data Engineering example**

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "salary": 65000.50
}

if isinstance(employee["id"], int):
    print("Employee ID has the expected integer type")
else:
    print("Employee ID has an incorrect type")

if isinstance(employee["name"], str):
    print("Employee name has the expected string type")
```

This is a basic form of data-type validation.

**Interview point:** `type()` returns the object's actual type. `isinstance()` checks whether the object is an instance of a particular class, including its subclasses. For general type checking, `isinstance()` is often preferable.

# **Module 5 – Python Type Conversion**

## **25\. What is Type Conversion?**

Type conversion means changing a value from one data type into another.

There are two main categories:

1.  Implicit type conversion.

2.  Explicit type conversion.

### **A. Implicit Type Conversion**

Python automatically converts certain compatible types during operations.

Example:

```
a = 100

b = 20.5

result = a + b

print(result)

print(type(result))
```

Output:

```plaintext
120.5
<class 'float'>
```

Explanation:

-   `a` is an integer.

-   `b` is a float.

-   Python converts the integer to a float for the calculation.

-   The final result is a float.

### **B. Explicit Type Conversion**

Explicit conversion means converting values using built-in functions.

Important functions:

| Function | Purpose |
| --- | --- |
| `int()` | Convert to integer |
| `float()` | Convert to float |
| `str()` | Convert to string |
| `bool()` | Convert to Boolean |
| `list()` | Convert iterable to list |
| `tuple()` | Convert iterable to tuple |
| `set()` | Convert iterable to set |
| `dict()` | Create a dictionary from suitable data |

## **26\. String to Integer**

Example:

```
employee_id = "101"

employee_id = int(employee_id)

print(employee_id)

print(type(employee_id))
```

Output:

```plaintext
101
<class 'int'>
```

Line-by-line explanation:

1.  `"101"` is initially a string.

2.  `int(employee_id)` converts it into an integer.

3.  The converted result is assigned back to `employee_id`.

4.  `type()` confirms that it is now an integer.

### **Real-time Data Engineering example**

Some CSV source fields are initially represented as text.

```
salary = "65000"

bonus = 5000

salary = int(salary)

total_salary = salary + bonus

print("Total Salary:", total_salary)
```

Output:

```plaintext
Total Salary: 70000
```

## **27\. String to Float**

Example:

```
salary = "65000.75"

salary = float(salary)

print(salary)

print(type(salary))
```

Output:

```plaintext
65000.75
<class 'float'>
```

## **28\. Integer to String**

Example:

```
employee_id = 101

employee_id = str(employee_id)

print(employee_id)

print(type(employee_id))
```

Output:

```plaintext
101
<class 'str'>
```

Why is this useful?

Suppose you want to combine an employee ID with a text message.

```
employee_id = 101

message = "Employee ID: " + str(employee_id)

print(message)
```

Output:

```plaintext
Employee ID: 101
```

## **29\. Integer to Float**

Example:

```
salary = 65000

salary = float(salary)

print(salary)
```

Output:

```plaintext
65000.0
```

## **30\. Float to Integer**

Example:

```
salary = 65000.95

salary = int(salary)

print(salary)
```

Output:

```plaintext
65000
```

**Important:** `int()` truncates the decimal component; it does not round to the nearest integer.

For rounding, use:

```
salary = 65000.95

print(round(salary))
```

Output:

```plaintext
65001
```

## **31\. String to List**

Use `list()` to convert a string into a list of individual characters.

```
name = "PYTHON"

characters = list(name)

print(characters)
```

Output:

```plaintext
['P', 'Y', 'T', 'H', 'O', 'N']
```

## **32\. List to Tuple**

```
employees = ["Ramesh", "Suresh", "Kiran"]

employee_tuple = tuple(employees)

print(employee_tuple)
```

Output:

```plaintext
('Ramesh', 'Suresh', 'Kiran')
```

## **33\. List to Set**

```
employee_ids = [101, 102, 103, 101, 102]

unique_ids = set(employee_ids)

print(unique_ids)
```

This converts the list into a set and removes duplicates.

## **34\. String to Boolean – Important**

Python's `bool()` function follows truth-value rules.

Example:

```
print(bool(1))

print(bool(0))

print(bool("Python"))

print(bool(""))
```

Output:

```plaintext
True
False
True
False
```

**Important Data Engineering warning:**

Do not assume `bool("False")` returns False.

```
print(bool("False"))
```

Output:

```plaintext
True
```

Why? Because `"False"` is a non-empty string.

If a source system sends Boolean values as text, use explicit conversion logic:

```
status = "false"

is_active = status.strip().lower() == "true"

print(is_active)
```

Output:

```plaintext
False
```

This is much safer for processing API and CSV fields.

## **35\. Type Conversion Errors**

Some values cannot be converted into the requested data type.

Example:

```
employee_id = "ABC"

employee_id = int(employee_id)
```

This raises:

```plaintext
ValueError
```

Because `"ABC"` is not a valid integer representation.

Another example:

```
salary = "65000.50"

salary = int(salary)
```

This also raises `ValueError` because the string contains a decimal point.

Correct:

```
salary = "65000.50"

salary = float(salary)

print(salary)
```

We will learn proper error handling and validation on Day 10.

# **Module 6 – Python input() Function**

## **36\. What is input()?**

The `input()` function allows a Python program to receive information from a user.

### **Syntax**

```
variable = input("Enter information: ")
```

### **Example 1: Accept employee name**

```
employee_name = input("Enter Employee Name: ")

print("Employee Name:", employee_name)
```

Example execution:

```plaintext
Enter Employee Name: Ramesh
Employee Name: Ramesh
```

### **Line-by-line explanation**

| Line | Explanation |
| --- | --- |
| `employee_name = input(...)` | Waits for user input |
| User enters `Ramesh` | Python receives the entered value |
| `print()` | Displays the value |

### **Example 2: Accept employee ID**

```
employee_id = input("Enter Employee ID: ")

print(employee_id)

print(type(employee_id))
```

Even when you enter `101`, the output type is:

```plaintext
<class 'str'>
```

**Important interview question:** `input()` always returns a string by default.

### **Example 3: Convert input to integer**

```
employee_id = int(input("Enter Employee ID: "))

print("Employee ID:", employee_id)

print(type(employee_id))
```

### **Example 4: Convert input to float**

```
salary = float(input("Enter Employee Salary: "))

print("Salary:", salary)
```

### **Example 5: Accept multiple employee details**

```
employee_id = int(input("Enter Employee ID: "))

employee_name = input("Enter Employee Name: ")

department = input("Enter Department: ")

salary = float(input("Enter Salary: "))

print("\nEMPLOYEE DETAILS")

print("Employee ID:", employee_id)

print("Employee Name:", employee_name)

print("Department:", department)

print("Salary:", salary)
```

Example execution:

```plaintext
Enter Employee ID: 101
Enter Employee Name: Ramesh
Enter Department: IT
Enter Salary: 65000

EMPLOYEE DETAILS
Employee ID: 101
Employee Name: Ramesh
Department: IT
Salary: 65000.0
```

# **Module 7 – Python Comments and Constants**

## **37\. Comments in Python**

Comments are used to explain Python code.

The Python interpreter ignores ordinary comments.

### **Single-line comment**

Use `#`.

```
# This program stores employee details

employee_id = 101

employee_name = "Ramesh"

print(employee_id)

print(employee_name)
```

### **Multiple-line comments**

You can write multiple single-line comments.

```
# Employee Data Engineering Project
# Store employee details
# Display employee information
# Prepare records for transformation

employee_id = 101
employee_name = "Ramesh"
```

Triple-quoted strings are commonly used for docstrings, rather than being a dedicated comment syntax.

Example:

```
def employee_details():
    """Return basic employee information."""
    return "Employee data"
```

## **38\. Constants in Python**

A constant is a value that a programmer intends not to change during program execution.

Python does not enforce constants. However, the convention is to use uppercase variable names.

Example:

```
AZURE_STORAGE_ACCOUNT = "mystorageaccount"

DATABASE_NAME = "EmployeeDB"

FILE_FORMAT = "parquet"

ENVIRONMENT = "development"

print(AZURE_STORAGE_ACCOUNT)

print(DATABASE_NAME)

print(FILE_FORMAT)

print(ENVIRONMENT)
```

### **Real-time Azure Data Engineering example**

```
# Pipeline configuration

SOURCE_SYSTEM = "HR_API"

TARGET_CONTAINER = "employee-data"

FILE_FORMAT = "parquet"

ENVIRONMENT = "development"

print("Source:", SOURCE_SYSTEM)

print("Container:", TARGET_CONTAINER)

print("Format:", FILE_FORMAT)

print("Environment:", ENVIRONMENT)
```

**Security note:** Never store Azure account keys, passwords or client secrets as hardcoded constants. In production, use managed identities, secure environment configuration and Azure Key Vault as appropriate.

# **Module 8 – Real-Time Azure Data Engineering Python Program**

## **39\. Understand the Pipeline Configuration Program**

Before working with actual Azure services, let's learn how Python can represent a simple pipeline configuration.

Suppose you are building an employee data ingestion pipeline.

You need to configure:

-   Source application.

-   Target storage account.

-   Target container.

-   File format.

-   Environment.

-   Expected number of records.

### **Python program**

```
# Azure Data Engineering Pipeline Configuration

# Source configuration

source_system = "HR_API"

# Target Azure storage configuration

storage_account = "mystorageaccount"

container_name = "employee-data"

# File configuration

file_format = "parquet"

# Environment configuration

environment = "development"

# Record information

expected_records = 1000

# Display configuration

print("AZURE DATA PIPELINE CONFIGURATION")

print("=================================")

print("Source System:", source_system)

print("Storage Account:", storage_account)

print("Container Name:", container_name)

print("File Format:", file_format)

print("Environment:", environment)

print("Expected Records:", expected_records)
```

### **Line-by-line explanation**

| Python statement | Purpose |
| --- | --- |
| `source_system = "HR_API"` | Defines the data source |
| `storage_account = ...` | Defines a placeholder Azure storage account name |
| `container_name = ...` | Defines the destination container |
| `file_format = "parquet"` | Defines the output format |
| `environment = "development"` | Identifies the deployment environment |
| `expected_records = 1000` | Stores expected record count |
| `print()` | Displays pipeline configuration |

Expected output:

```plaintext
AZURE DATA PIPELINE CONFIGURATION
=================================
Source System: HR_API
Storage Account: mystorageaccount
Container Name: employee-data
File Format: parquet
Environment: development
Expected Records: 1000
```

This is a configuration simulation. No Azure resource is created or accessed.

## **40\. Employee Record Data Structure Using Python**

Now let's create one employee record using a Python dictionary.

```
employee = {
    "employee_id": 101,
    "employee_name": "Ramesh Kumar",
    "department": "IT",
    "salary": 65000.50,
    "location": "Hyderabad",
    "is_active": True
}

print(employee)
```

### **Access individual fields**

```
print("Employee ID:", employee["employee_id"])

print("Employee Name:", employee["employee_name"])

print("Department:", employee["department"])

print("Salary:", employee["salary"])

print("Location:", employee["location"])

print("Active:", employee["is_active"])
```

### **Check the data types**

```
for key, value in employee.items():

    print(key, ":", type(value))
```

This is a small example of preparing structured data before serializing it as JSON or transforming it into a DataFrame.

# **Module 9 – Day 1 Main Mini Project**

## **41\. Mini Project – Employee Data Collection and Validation**

Day 1 Main Project

**Project name:** Employee Data Collection for Azure Data Engineering.

### **Business scenario**

You are working as a Junior Azure Data Engineer.

The HR team provides employee information.

Your task is to:

1.  Collect employee data.

2.  Store it in Python variables.

3.  Convert numeric values into the correct types.

4.  Create a structured employee dictionary.

5.  Display the data.

6.  Check the data types.

7.  Prepare the employee record for future JSON ingestion.

### **Step 1: Create the project directory**

```
mkdir -p ~/azure-data-engineering/day1

cd ~/azure-data-engineering/day1
```

### **Step 2: Create a Python program**

```
nano employee_data.py
```

### **Step 3: Write the complete Python program**

```
# ==========================================
# Employee Data Collection Project
# Python for Azure Data Engineering
# Day 1
# ==========================================

# Step 1: Display project title

print("EMPLOYEE DATA COLLECTION")

print("=========================")

# Step 2: Collect employee information

employee_id = int(input("Enter Employee ID: "))

employee_name = input("Enter Employee Name: ")

department = input("Enter Department: ")

salary = float(input("Enter Salary: "))

location = input("Enter Location: ")

# Step 3: Define employee active status

is_active = True

# Step 4: Create employee dictionary

employee = {

    "employee_id": employee_id,

    "employee_name": employee_name,

    "department": department,

    "salary": salary,

    "location": location,

    "is_active": is_active

}

# Step 5: Display employee details

print("\nEMPLOYEE DETAILS")

print("================")

print("Employee ID:", employee["employee_id"])

print("Employee Name:", employee["employee_name"])

print("Department:", employee["department"])

print("Salary:", employee["salary"])

print("Location:", employee["location"])

print("Active Status:", employee["is_active"])

# Step 6: Display data types

print("\nEMPLOYEE DATA TYPES")

print("===================")

for key, value in employee.items():

    print(key, ":", type(value))

# Step 7: Display final status

print("\nEMPLOYEE DATA COLLECTION COMPLETED")
```

### **Step 4: Execute the program**

```
python3 employee_data.py
```

Example execution:

```plaintext
EMPLOYEE DATA COLLECTION
=========================

Enter Employee ID: 101

Enter Employee Name: Ramesh Kumar

Enter Department: IT

Enter Salary: 65000

Enter Location: Hyderabad

EMPLOYEE DETAILS
================
Employee ID: 101
Employee Name: Ramesh Kumar
Department: IT
Salary: 65000.0
Location: Hyderabad
Active Status: True

EMPLOYEE DATA TYPES
===================
employee_id : <class 'int'>
employee_name : <class 'str'>
department : <class 'str'>
salary : <class 'float'>
location : <class 'str'>
is_active : <class 'bool'>

EMPLOYEE DATA COLLECTION COMPLETED
```

### **Step 5: Understand the end-to-end flow**

## **Day 1 Employee Data Preparation**

**HR Employee Information**

Source information

**Python Variables and Data Types**

Collect and convert values

**Employee Dictionary**

Structured employee record

**Future JSON / CSV Processing**

We will learn file handling and JSON operations later

**Future ADLS Gen2 Ingestion**

Azure integration in later lessons

# **Module 10 – Day 1 Hands-on Exercises**

## **42\. Practical Assignments**

Now it is your turn to write Python programs independently.

These exercises are designed for beginners.

10 Hands-on Exercises

### **Exercise 1 – Employee Information**

Create five variables to store:

-   Employee ID.

-   Employee name.

-   Department.

-   Salary.

-   Location.

Print all values.

### **Exercise 2 – Python Data Types**

Create variables using:

-   Integer.

-   Float.

-   String.

-   Boolean.

-   List.

-   Tuple.

-   Set.

-   Dictionary.

Display their data types using `type()`.

### **Exercise 3 – Type Conversion**

Convert the following string into an integer and add 500.

```
salary = "45000"
```

Expected output:

```plaintext
45500
```

### **Exercise 4 – User Input**

Write a program that accepts:

-   Employee ID.

-   Employee name.

-   Age.

-   Salary.

Convert the employee ID and age to integers and the salary to float.

### **Exercise 5 – Employee Dictionary**

Create an employee dictionary containing:

```plaintext
id
name
department
salary
location
active
```

Print each field separately.

### **Exercise 6 – Azure Pipeline Configuration**

Create variables for:

```
source_system = "HR_API"

storage_account = "mystorageaccount"

container_name = "employee-data"

file_format = "parquet"

environment = "development"
```

Display the complete pipeline configuration.

### **Exercise 7 – Multiple Assignments**

Create three variables in one statement:

-   Employee name.

-   Employee age.

-   Employee department.

Print the values.

### **Exercise 8 – Dynamic Typing**

Create a variable called `data`.

First assign an integer value, then a string value.

Print its type after each assignment.

### **Exercise 9 – Type Validation**

Create an employee dictionary and use `isinstance()` to validate:

-   Employee ID is an integer.

-   Employee name is a string.

-   Salary is a float.

-   Active status is a Boolean.

### **Exercise 10 – Employee Data Preparation**

Build a complete program that:

1.  Defines an employee record.

2.  Checks the data types.

3.  Displays the employee information.

4.  Generates a message using an f-string.

5.  Displays the final processing status.

## **43\. Exercise Solutions**

Try solving each exercise yourself before opening the solutions.

**Exercise 1 – Employee information**

Show solution

**Exercise 2 – Data types**

Show solution

**Exercise 3 – Type conversion**

Show solution

**Exercise 4 – User input**

Show solution

**Exercise 5 – Employee dictionary**

Show solution

**Exercise 6 – Azure configuration**

Show solution

**Exercise 7 – Multiple assignment**

Show solution

**Exercise 8 – Dynamic typing**

Show solution

**Exercise 9 – Type validation**

Show solution

**Exercise 10 – Complete employee preparation**

Show solution

# **Module 11 – Python Interview Preparation**

# **44\. Day 1 – 20 Interview Questions and Answers**

These questions are relevant for Python Developer, Junior Data Engineer and Azure Data Engineer interviews.

### **Q1. What is Python?**

Python is a high-level, interpreted, general-purpose programming language used for automation, application development, data processing and analytics.

### **Q2. Why is Python used in Data Engineering?**

Python is used for:

-   Extracting data from REST APIs.

-   Reading CSV, JSON and Parquet files.

-   Cleaning and transforming data.

-   Automating ETL pipelines.

-   Interacting with Azure services.

-   Processing data with PySpark.

### **Q3. What is a variable in Python?**

A variable is a name that refers to a value or object.

Example:

```
employee_name = "Ramesh"
```

### **Q4. What are Python data types?**

Common Python data types include:

`int`, `float`, `complex`, `str`, `bool`, `list`, `tuple`, `set`, `dict` and `NoneType`.

### **Q5. What is the difference between int and float?**

-   `int` represents whole numbers.

-   `float` represents numbers with decimal components.

Example:

```
a = 100

b = 100.50
```

### **Q6. What is a string?**

A string is a sequence of characters enclosed within quotation marks.

Example:

```
name = "Python"
```

### **Q7. What is Boolean?**

Boolean is a data type containing two possible values:

```
True

False
```

### **Q8. What is the difference between a list and tuple?**

-   A list is mutable.

-   A tuple is immutable.

-   Lists use square brackets.

-   Tuples commonly use parentheses.

### **Q9. What is a dictionary?**

A dictionary stores information as key-value pairs.

Example:

```
employee = {
    "id": 101,
    "name": "Ramesh"
}
```

### **Q10. What is a set?**

A set is a mutable collection of unique, hashable elements. It does not support positional indexing.

### **Q11. What is the purpose of the type() function?**

`type()` returns the type of an object.

Example:

```
employee_id = 101

print(type(employee_id))
```

### **Q12. What is isinstance()?**

`isinstance()` checks whether an object belongs to a specified type or class.

Example:

```
employee_id = 101

print(isinstance(employee_id, int))
```

### **Q13. What is type casting?**

Type casting means converting one data type into another.

Example:

```
salary = "50000"

salary = int(salary)
```

### **Q14. What is dynamic typing in Python?**

Python determines the type of a variable's referenced object at runtime. You do not need to explicitly declare the type.

### **Q15. What is the difference between = and ==?**

-   `=` is an assignment operator.

-   `==` is an equality comparison operator.

Example:

```
a = 100

print(a == 100)
```

### **Q16. What is the purpose of input()?**

`input()` receives information from the user and returns it as a string by default.

### **Q17. What is None in Python?**

`None` represents the absence of a value.

Example:

```
middle_name = None
```

### **Q18. What is indentation?**

Indentation means spaces at the beginning of a line to define code blocks.

Python commonly uses four spaces per indentation level.

### **Q19. Why is JSON important in Azure Data Engineering?**

JSON is a common format for exchanging structured data between applications and REST APIs.

Python's built-in `json` module can convert JSON strings into Python objects and serialize Python objects into JSON.

### **Q20. What is the role of Python in Azure Data Engineering?**

Python supports data extraction, data validation, data cleaning, data transformation and pipeline automation.

It is commonly used alongside:

-   Azure Data Factory.

-   Azure Data Lake Storage Gen2.

-   Azure Databricks.

-   PySpark.

-   Azure SQL.

# **Module 12 – Day 1 Knowledge Assessment**

Test your understanding before moving to Day 2.

**Day 1 Python Quiz**

10 Questions

Select one answer per question. Submit when all questions are answered.

**1****.** **Which command checks the installed Python version on Ubuntu?**

python --install

python3 --version

pip --version only

apt python

**2****.** **Which symbol is used for variable assignment?**

\==

\=

!=

is

**3****.** **Which data type stores whole numbers?**

float

str

int

bool

**4****.** **Which data type stores decimal numbers?**

int

float

str

list

**5****.** **What is the result of type('Python')?**

int

str

float

bool

**6****.** **Which data structure stores key-value pairs?**

List

Tuple

Dictionary

Set

**7****.** **Which function checks an object's data type?**

len()

type()

input()

print()

**8****.** **What does input() return by default?**

Integer

Float

String

Boolean

**9****.** **Which conversion changes a string into an integer?**

str()

int()

float()

bool()

**10****.** **What is the purpose of a Python virtual environment?**

Delete Python

Isolate project dependencies

Create Azure accounts

Replace Ubuntu

Submit Answers

# **Day 1 Homework Checklist**

Complete these practical tasks on your Ubuntu 24.04 machine.

**Day 1 practical progress**

0 of 16 completed

0%

Verify Python 3 installation

Install python3-venv and pip if required

Create the Azure Data Engineering course directory

Create and activate a virtual environment

Execute your first Python program

Practice variables and naming conventions

Practice all major Python data types

Practice type() and isinstance()

Practice type conversion

Practice input() with integer and float conversion

Practice comments and constants

Create the employee data dictionary

Complete the main Employee Data Collection project

Complete all 10 hands-on exercises

Review 20 interview questions

Complete the Day 1 quiz

## **What you should know after Day 1**

You should now be comfortable with:

-   Running Python programs on Ubuntu.

-   Creating and using variables.

-   Understanding Python's built-in data types.

-   Converting strings into numeric values.

-   Collecting employee information.

-   Representing employee records as dictionaries.

-   Understanding how Python prepares data for Azure ingestion.

## **Day 2 preview – Operators and Conditional Statements**

Next lesson

# **Day 2 – Python Operators and Conditional Statements**

**Topics:**

1.  Arithmetic operators.

2.  Comparison operators.

3.  Logical operators.

4.  Assignment operators.

5.  Membership operators.

6.  Identity operators.

7.  if statements.

8.  if-else statements.

9.  if-elif-else.

10.  Nested if statements.

11.  Real-time employee validation.

12.  Data pipeline status checking mini-project.

**My advice:** Don't just read the examples. Type every program yourself in Ubuntu, change the values and observe the output. Your objective is to understand why the program works, not memorize the syntax.

Once you are comfortable with Day 1, type **Day 2** and continue the course.
