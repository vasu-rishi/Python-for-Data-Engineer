# **Python for Azure Data Engineers – Day 17 of 30**

**Topic: Python Iterators, Generators, Decorators and Context Managers**

**Day:** 17 of 30
**Level:** Beginner to Intermediate
**Environment:** Ubuntu 24.04
**Python Version:** Python 3
**Workspace:** `~/azure-data-engineering/day17`

## **1\. Today's learning objectives**

By the end of today's lesson, you will understand:

1.  What iterators are and how they work.

2.  Difference between iterable and iterator.

3.  How to use `iter()` and `next()`.

4.  What generator functions are.

5.  How to use the `yield` keyword.

6.  Difference between generators and normal functions.

7.  What decorators are and how to create custom decorators.

8.  How context managers work using `with`.

9.  How generators help process large datasets efficiently.

10.  How to build a memory-efficient Python ETL application.

## **2\. Introduction to iterators**

An **iterator** is a Python object that allows you to access elements one at a time.

For example, consider an employee list:

```
employees = ["Ravi", "Kiran", "Suresh", "Anil"]

for employee in employees:
    print(employee)
```

Output:

```plaintext
Ravi
Kiran
Suresh
Anil
```

Python internally uses an iterator when executing a `for` loop.

### **Iterable vs Iterator**

| Iterable | Iterator |
| --- | --- |
| An object that can return an iterator | An object that returns elements one by one |
| Examples: list, tuple, string | Examples: objects returned by `iter()` |
| Supports `iter()` | Supports `next()` |
| Can be iterated over | Maintains iteration state |

## **3\. Understanding** `iter()` **and** `next()`

### **Step 1: Create an iterable**

Create a file:

```
cd ~/azure-data-engineering/day17
nano iterator_example.py
```

Python code:

```
employees = ["Ravi", "Kiran", "Suresh", "Anil"]

employee_iterator = iter(employees)

print(next(employee_iterator))
print(next(employee_iterator))
print(next(employee_iterator))
print(next(employee_iterator))
```

Run:

```
python3 iterator_example.py
```

Output:

```plaintext
Ravi
Kiran
Suresh
Anil
```

### **Step 2: What happens when elements finish?**

Add one more `next()` call:

```
employees = ["Ravi", "Kiran", "Suresh"]

employee_iterator = iter(employees)

print(next(employee_iterator))
print(next(employee_iterator))
print(next(employee_iterator))
print(next(employee_iterator))
```

Output:

```plaintext
Ravi
Kiran
Suresh

StopIteration
```

Python raises `StopIteration` when there are no more elements.

### **Step 3: Handle StopIteration**

```
employees = ["Ravi", "Kiran", "Suresh"]

employee_iterator = iter(employees)

while True:
    try:
        employee = next(employee_iterator)
        print(employee)

    except StopIteration:
        print("All employees processed")
        break
```

Output:

```plaintext
Ravi
Kiran
Suresh
All employees processed
```

**Azure Data Engineering use case:** Iterators are useful when processing records from database cursors, files, and other data sources one record at a time.

## **4\. What are generators?**

A **generator** is a special type of iterator that produces values one at a time.

Generators are created using:

-   Generator functions with `yield`.

-   Generator expressions.

They are useful when processing large datasets because they do not need to create and store every result in memory at once.

### **Normal function vs generator function**

Normal function:

```
def get_numbers():
    return [1, 2, 3, 4, 5]

numbers = get_numbers()

print(numbers)
```

Output:

```plaintext
[1, 2, 3, 4, 5]
```

Generator function:

```
def get_numbers():
    yield 1
    yield 2
    yield 3
    yield 4
    yield 5

numbers = get_numbers()

print(next(numbers))
print(next(numbers))
print(next(numbers))
```

Output:

```plaintext
1
2
3
```

**Important:** `return` sends back a result and ends the function. `yield` produces a value and pauses the function so it can continue later.

## **5\. Understanding the** `yield` **keyword**

The `yield` keyword returns a value from a generator while preserving its execution state.

Example:

```
def employee_records():

    print("Processing employee 1")
    yield "Ravi"

    print("Processing employee 2")
    yield "Kiran"

    print("Processing employee 3")
    yield "Suresh"

employees = employee_records()

print(next(employees))
print(next(employees))
print(next(employees))
```

Output:

```plaintext
Processing employee 1
Ravi
Processing employee 2
Kiran
Processing employee 3
Suresh
```

Notice that the next part of the function executes only when another value is requested.

## **6\. Generator using a for loop**

Instead of calling `next()` repeatedly, you can use a `for` loop.

```
def employee_names():

    yield "Ravi"
    yield "Kiran"
    yield "Suresh"
    yield "Anil"

for employee in employee_names():
    print(employee)
```

Output:

```plaintext
Ravi
Kiran
Suresh
Anil
```

## **7\. Generator expressions**

Generator expressions use parentheses instead of square brackets.

List comprehension:

```
numbers = [x * 2 for x in range(5)]

print(numbers)
```

Output:

```plaintext
[0, 2, 4, 6, 8]
```

Generator expression:

```
numbers = (x * 2 for x in range(5))

for number in numbers:
    print(number)
```

Output:

```plaintext
0
2
4
6
8
```

### **Difference between list comprehension and generator expression**

| List comprehension | Generator expression |
| --- | --- |
| Uses `[]` | Uses `()` |
| Creates a list | Creates a generator |
| Stores all results in memory | Produces results as requested |
| Useful for smaller datasets | Useful for large datasets |

## **8\. Real-time example: Process employee records using generators**

Create:

```
nano employee_generator.py
```

Python code:

```
def employee_data():

    employees = [
        {"id": 101, "name": "Ravi", "salary": 40000},
        {"id": 102, "name": "Kiran", "salary": 50000},
        {"id": 103, "name": "Suresh", "salary": 60000},
        {"id": 104, "name": "Anil", "salary": 45000}
    ]

    for employee in employees:
        yield employee

for employee in employee_data():

    print("Employee ID:", employee["id"])
    print("Name:", employee["name"])
    print("Salary:", employee["salary"])
    print("--------------------")
```

Output:

```plaintext
Employee ID: 101
Name: Ravi
Salary: 40000
--------------------
Employee ID: 102
Name: Kiran
Salary: 50000
--------------------
Employee ID: 103
Name: Suresh
Salary: 60000
--------------------
Employee ID: 104
Name: Anil
Salary: 45000
--------------------
```

**Real-time Azure application:** A generator can read employee records from a source and pass each record to a transformation function before loading it into ADLS Gen2 or Azure SQL.

## **9\. What are decorators?**

A **decorator** is a function that adds additional behavior to another function without changing its original source code.

Decorators are commonly used for:

-   Logging

-   Execution-time measurement

-   Authentication

-   Retry mechanisms

-   Monitoring

-   Error handling

### **Basic decorator example**

Create:

```
nano decorator_example.py
```

Python code:

```
def my_decorator(function):

    def wrapper():

        print("Before function execution")

        function()

        print("After function execution")

    return wrapper

@my_decorator
def welcome():

    print("Welcome to Python Data Engineering")

welcome()
```

Output:

```plaintext
Before function execution
Welcome to Python Data Engineering
After function execution
```

### **How does it work?**

The following syntax:

```
@my_decorator
def welcome():
    print("Hello")
```

Is equivalent to:

```
def welcome():
    print("Hello")

welcome = my_decorator(welcome)
```

The decorator wraps the original function with additional behavior.

## **10\. Custom decorator with arguments**

A practical decorator should support functions with arguments.

```
def my_decorator(function):

    def wrapper(*args, **kwargs):

        print("Function started")

        result = function(*args, **kwargs)

        print("Function completed")

        return result

    return wrapper

@my_decorator
def add_numbers(a, b):

    return a + b

result = add_numbers(10, 20)

print("Result:", result)
```

Output:

```plaintext
Function started
Function completed
Result: 30
```

Here:

-   `*args` accepts positional arguments.

-   `**kwargs` accepts keyword arguments.

-   `result` stores the original function's return value.

## **11\. Real-time decorator: Logging ETL execution**

In Azure Data Engineering, we often need to record when ETL functions start and finish.

Example:

```
from datetime import datetime
from functools import wraps

def log_execution(function):

    @wraps(function)
    def wrapper(*args, **kwargs):

        print("ETL started:", datetime.now())

        result = function(*args, **kwargs)

        print("ETL completed:", datetime.now())

        return result

    return wrapper

@log_execution
def extract_employee_data():

    print("Extracting employee data")

    return "Employee data extracted successfully"

result = extract_employee_data()

print(result)
```

Output will contain timestamps similar to:

```plaintext
ETL started: 2026-12-22 10:00:00.000000
Extracting employee data
ETL completed: 2026-12-22 10:00:00.000000
Employee data extracted successfully
```

`@wraps(function)` preserves useful metadata such as the original function name and documentation.

**Production note:** If the ETL function raises an exception, the completion message above will not print. In production, use `try/finally` or Python's logging module to record failures too.

## **12\. What are context managers?**

A **context manager** manages resources such as:

-   Files

-   Database connections

-   Network connections

-   Locks

Python provides the `with` statement to use context managers.

### **Without context manager**

```
file = open("employee.txt", "w")

file.write("Ravi")
file.close()
```

You must remember to close the file.

### **With context manager**

```
with open("employee.txt", "w") as file:

    file.write("Ravi")

print("File operation completed")
```

Python automatically closes the file when the `with` block finishes, including when an exception occurs.

Read the file:

```
with open("employee.txt", "r") as file:

    data = file.read()

    print(data)
```

Output:

```plaintext
Ravi
```

## **13\. Creating a custom context manager**

Python allows you to create your own context managers using a class with `__enter__()` and `__exit__()`.

Example:

```
class DatabaseConnection:

    def __enter__(self):

        print("Database connection opened")

        return self

    def __exit__(self, exc_type, exc_value, traceback):

        print("Database connection closed")

        return False

with DatabaseConnection():

    print("Executing SQL query")
```

Output:

```plaintext
Database connection opened
Executing SQL query
Database connection closed
```

`__exit__()` is called when the `with` block exits. Returning `False` means exceptions are not suppressed.

## **14\. Using generators for large datasets**

Imagine that you need to process 1 million employee records.

Creating a list of all transformed records may consume considerable memory.

A generator can process one record at a time.

```
def employee_records(total):

    for employee_id in range(1, total + 1):

        yield {
            "employee_id": employee_id,
            "name": f"Employee_{employee_id}",
            "salary": 30000 + employee_id
        }

for employee in employee_records(5):

    print(employee)
```

Output:

```plaintext
{'employee_id': 1, 'name': 'Employee_1', 'salary': 30001}
{'employee_id': 2, 'name': 'Employee_2', 'salary': 30002}
{'employee_id': 3, 'name': 'Employee_3', 'salary': 30003}
{'employee_id': 4, 'name': 'Employee_4', 'salary': 30004}
{'employee_id': 5, 'name': 'Employee_5', 'salary': 30005}
```

You can change `5` to `1000000` without creating a million dictionaries immediately.

## **15\. Mini project: Memory-efficient employee ETL pipeline**

Hands-on project

**Project objective:** Build a Python application that reads employee records from a CSV file using a generator, transforms them, and writes the processed records into another CSV file.

### **Step 1: Create project directory**

```
mkdir -p ~/azure-data-engineering/day17
cd ~/azure-data-engineering/day17
```

### **Step 2: Create input CSV file**

```
nano employees.csv
```

Add:

```csv
employee_id,name,department,salary
101,Ravi,IT,40000
102,Kiran,HR,35000
103,Suresh,Finance,50000
104,Anil,IT,45000
105,Meena,HR,38000
```

### **Step 3: Create Python ETL application**

```
nano employee_etl.py
```

Python code:

```
import csv
from datetime import datetime
from functools import wraps

# Decorator for ETL logging

def log_execution(function):

    @wraps(function)
    def wrapper(*args, **kwargs):

        print("ETL process started")

        try:
            return function(*args, **kwargs)

        except Exception as error:
            print("ETL process failed:", error)
            raise

        finally:
            print("ETL process finished")

    return wrapper

# Generator for reading employee records

def read_employee_data(filename):

    with open(filename, "r", newline="") as file:

        reader = csv.DictReader(file)

        for row in reader:

            yield row

# Transform employee records

def transform_employee_data(employee):

    employee["salary"] = int(employee["salary"])

    employee["salary_category"] = (
        "High" if employee["salary"] >= 40000 else "Normal"
    )

    return employee

# Main ETL function

@log_execution
def employee_etl():

    input_file = "employees.csv"
    output_file = "processed_employees.csv"

    with open(output_file, "w", newline="") as file:

        fieldnames = [
            "employee_id",
            "name",
            "department",
            "salary",
            "salary_category"
        ]

        writer = csv.DictWriter(
            file,
            fieldnames=fieldnames
        )

        writer.writeheader()

        for employee in read_employee_data(input_file):

            transformed = transform_employee_data(employee)

            writer.writerow(transformed)

            print("Processed:", transformed["name"])

    print("ETL completed at:", datetime.now())

# Execute application

employee_etl()
```

### **Step 4: Run the application**

```
python3 employee_etl.py
```

Expected output:

```plaintext
ETL process started
Processed: Ravi
Processed: Kiran
Processed: Suresh
Processed: Anil
Processed: Meena
ETL completed at: [current timestamp]
ETL process finished
```

### **Step 5: Verify output**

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
105,Meena,HR,38000,Normal
```

### **Step 6: Understand the project architecture**

**employees.csv**

Source employee data

**Generator – read****\_****employee****\_****data()**

Reads one CSV record at a time

**Transformation**

Converts salary and assigns categories

**processed****\_****employees.csv**

Processed output data

**How this relates to Azure:**

In a real Azure project, you could adapt this design to:

1.  Read source files from Azure Data Lake Storage Gen2.

2.  Use generators to process records in batches.

3.  Apply transformations and validations.

4.  Write processed data back to ADLS Gen2.

5.  Load the processed data into Azure SQL Database.

6.  Schedule and monitor the ETL process through Azure Data Factory.

For very large datasets, use suitable batch-processing tools such as PySpark rather than assuming a Python generator alone provides distributed processing.

## **16\. Important interview questions and answers**

**Q1. What is an iterator in Python?**

An iterator is an object that returns elements one at a time using the `next()` function.

**Q2. What is the difference between iterable and iterator?**

An iterable can provide an iterator using `iter()`. An iterator provides the next element using `next()` and maintains its current position.

**Q3. What is a generator?**

A generator is an iterator created using a generator function or generator expression. It produces values lazily.

**Q4. What is the purpose of** `yield`**?**

`yield` returns a value from a generator and pauses its execution, preserving its state for the next request.

**Q5. What is the difference between** `return` **and** `yield`**?**

`return` ends a function. `yield` pauses a generator and allows it to resume later.

**Q6. Why are generators useful in Data Engineering?**

They allow records to be processed one at a time, reducing the need to keep all processed records in memory.

**Q7. What is a decorator?**

A decorator is a function that extends or modifies another function's behavior without changing its original source code.

**Q8. What is the purpose of** `@wraps`**?**

It preserves the original function's metadata when a decorator wraps it.

**Q9. What is a context manager?**

A context manager manages resources and performs cleanup when a `with` block exits.

**Q10. What are** `__enter__()` **and** `__exit__()`**?**

`__enter__()` runs when entering a `with` block. `__exit__()` runs when leaving it.

**Q11. Can generators process large CSV files?**

Yes. A generator can yield one CSV record at a time, avoiding the need to load the entire file into memory.

**Q12. What happens when a generator has no more values?**

It raises `StopIteration`. A `for` loop handles this automatically.

## **17\. Practical exercises**

Try these exercises yourself before checking the solutions.

### **Exercise 1: Number generator**

Create a generator that produces numbers from 1 to 10.

Expected output:

```plaintext
1
2
3
4
5
6
7
8
9
10
```

**Solution:**

```
def number_generator():

    for number in range(1, 11):

        yield number

for number in number_generator():

    print(number)
```

### **Exercise 2: Even number generator**

Create a generator that produces even numbers between 1 and 20.

**Solution:**

```
def even_numbers():

    for number in range(1, 21):

        if number % 2 == 0:

            yield number

for number in even_numbers():

    print(number)
```

### **Exercise 3: Create a decorator**

Create a decorator that prints `Starting application` before function execution and `Application completed` after execution.

**Solution:**

```
def application_decorator(function):

    def wrapper():

        print("Starting application")

        function()

        print("Application completed")

    return wrapper

@application_decorator
def run_application():

    print("Running ETL application")

run_application()
```

### **Exercise 4: Read a large file using a generator**

Create a text file containing employee names and read it line by line using a generator.

**Solution:**

```
def read_file(filename):

    with open(filename, "r") as file:

        for line in file:

            yield line.strip()

for employee in read_file("employees.txt"):

    print(employee)
```

## **18\. Day 17 knowledge check**

**Day 17 quiz**

0/5 answered

**1****.** **Which keyword is used to create a generator function?**

return

yield

break

continue

**2****.** **Which function creates an iterator from an iterable?**

next()

range()

iter()

list()

**3****.** **Which symbol is commonly used for a generator expression?**

\[\]

{}

()

<>

**4****.** **What is the main purpose of a decorator?**

Delete a function

Add behavior to a function

Create a database

Stop a loop

**5****.** **Which statement helps automatically close a file?**

if

for

with

while

Submit answers

## **19\. Day 17 homework**

Complete these tasks on Ubuntu:

1.  Create a generator that produces employee IDs from 101 to 150.

2.  Create a generator that reads a CSV file line by line.

3.  Create a decorator to calculate function execution time.

4.  Create a custom context manager for opening and closing a file.

5.  Build an employee ETL application using generators and decorators.

6.  Explain why generators are useful for processing large datasets.

## **20\. Day 17 completion checklist**

-   Understand iterable and iterator.

-   Understand `iter()` and `next()`.

-   Understand generators.

-   Practice the `yield` keyword.

-   Create generator expressions.

-   Understand decorators.

-   Create custom decorators.

-   Understand context managers.

-   Process CSV records using generators.

-   Complete the employee ETL project.

-   Answer the interview questions.

## **21\. Preview of Day 18**

**Topic: Python Modules, Packages, Imports and Virtual Environments**

Tomorrow we will learn:

1.  What are Python modules?

2.  Built-in modules: `os`, `sys`, `datetime`, `json`, `csv`.

3.  Creating custom Python modules.

4.  Creating Python packages.

5.  Understanding `__init__.py`.

6.  Importing functions and classes.

7.  Python virtual environments using `venv`.

8.  Installing libraries using `pip`.

9.  Managing dependencies using `requirements.txt`.

10.  Building a reusable Python package for Azure Data Engineering.

**Today's target:** Understand generators, decorators and context managers, and complete the employee ETL project using Python on Ubuntu 24.04.
