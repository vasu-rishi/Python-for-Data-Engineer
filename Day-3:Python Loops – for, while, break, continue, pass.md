# **Day 3 – Python Loops for Azure Data Engineer**

Day 3 of 30

Beginner Level

**Today's topics:** for Loop, while Loop, range(), break, continue, pass, Nested Loops, and Iterating Through Lists and Dictionaries.

Welcome to Day 3 of your Python for Azure Data Engineer course.

On Day 1, we learned variables, data types and type conversion.

On Day 2, we learned operators and conditional statements.

Today, we will learn how to execute the same set of instructions repeatedly using Python loops.

**Why are loops important for Azure Data Engineers?**

Imagine that your organization receives 10,000 employee records from an HR application.

You need to:

-   Read employee records one by one.

-   Validate each record.

-   Identify missing employee IDs.

-   Process records in batches.

-   Identify invalid records.

-   Generate processing statistics.

Writing separate code for every record is inefficient.

Instead, we use Python loops to automate repetitive operations.

# **1\. What are Loops in Python?**

A loop is a programming structure that repeatedly executes a block of code.

Example without a loop:

```
print("Processing employee 1")
print("Processing employee 2")
print("Processing employee 3")
print("Processing employee 4")
print("Processing employee 5")
```

This works, but imagine processing 10,000 employees.

It would be impractical to write 10,000 print statements.

We can use a loop:

```
for i in range(1, 6):
    print("Processing employee", i)
```

Output:

```plaintext
Processing employee 1
Processing employee 2
Processing employee 3
Processing employee 4
Processing employee 5
```

The loop executes the same instruction five times.

## **2\. Types of Loops in Python**

Python primarily provides two looping statements.

| Loop | Purpose |
| --- | --- |
| `for` loop | Iterates over a sequence or iterable |
| `while` loop | Repeats while a condition remains True |

Other important loop-related statements:

| Statement | Purpose |
| --- | --- |
| `break` | Terminates a loop |
| `continue` | Skips the current iteration |
| `pass` | Does nothing; acts as a placeholder |

We will learn all of these with practical Data Engineering examples.

# **3\. Python for Loop**

A `for` loop is used to iterate over a sequence or iterable.

Examples of iterables include:

-   Lists

-   Tuples

-   Strings

-   Dictionaries

-   Sets

-   Ranges

### **Syntax**

```
for variable in sequence:
    statement
```

Here:

-   `for` starts the loop.

-   `variable` receives the current element.

-   `in` specifies the iterable.

-   `sequence` contains the elements.

-   The indented statements execute for each element.

### **Example 1: Simple for loop**

```
for i in range(5):
    print(i)
```

Output:

```plaintext
0
1
2
3
4
```

The loop executes five times.

### **Example 2: Print employee names**

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun", "Raj"]

for employee in employees:
    print(employee)
```

Output:

```plaintext
Ramesh
Suresh
Kiran
Arun
Raj
```

**Line-by-line explanation:**

1.  We create a list containing five employees.

2.  The `for` loop accesses each employee.

3.  The current employee is assigned to the variable `employee`.

4.  The `print()` statement displays that employee.

5.  The loop continues until the list is exhausted.

### **Example 3: Print numbers from 1 to 10**

```
for number in range(1, 11):
    print(number)
```

Output:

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

This introduces the important `range()` function.

# **4\. The range() Function**

The `range()` function generates a sequence of integers.

It is commonly used with `for` loops.

There are three common ways to use it.

### **A. range(stop)**

```
for i in range(5):
    print(i)
```

Output:

```plaintext
0
1
2
3
4
```

The sequence starts from zero and stops before five.

### **B. range(start, stop)**

```
for i in range(1, 6):
    print(i)
```

Output:

```plaintext
1
2
3
4
5
```

The starting value is included, but the stopping value is excluded.

### **C. range(start, stop, step)**

The third argument determines the increment.

```
for i in range(1, 11, 2):
    print(i)
```

Output:

```plaintext
1
3
5
7
9
```

Here, the loop increments the value by two.

### **Example: Descending numbers**

```
for i in range(10, 0, -1):
    print(i)
```

Output:

```plaintext
10
9
8
7
6
5
4
3
2
1
```

### **Real-time Data Engineering example: Batch numbering**

Suppose you have 10,000 records and want to divide them into batches of 1,000.

```
total_records = 10000
batch_size = 1000

number_of_batches = total_records // batch_size

for batch in range(1, number_of_batches + 1):
    print("Processing Batch:", batch)
```

Output:

```plaintext
Processing Batch: 1
Processing Batch: 2
Processing Batch: 3
Processing Batch: 4
Processing Batch: 5
Processing Batch: 6
Processing Batch: 7
Processing Batch: 8
Processing Batch: 9
Processing Batch: 10
```

This example generates batch numbers. Actual record extraction and loading will require additional code.

# **5\. for Loop with Strings**

A string is also an iterable.

This means that we can use a `for` loop to access individual characters.

Example:

```
department = "PYTHON"

for character in department:
    print(character)
```

Output:

```plaintext
P
Y
T
H
O
N
```

### **Real-time example: File name processing**

```
file_name = "employee_data.csv"

for character in file_name:
    print(character)
```

This demonstrates string iteration. In an actual file-processing pipeline, we would normally use string methods or path-handling functions to inspect filenames.

# **6\. for Loop with Lists**

Lists are frequently used to hold collections of records.

Example:

```
employee_ids = [101, 102, 103, 104, 105]

for employee_id in employee_ids:
    print("Processing Employee ID:", employee_id)
```

Output:

```plaintext
Processing Employee ID: 101
Processing Employee ID: 102
Processing Employee ID: 103
Processing Employee ID: 104
Processing Employee ID: 105
```

### **Example: Calculate total salary**

```
salaries = [40000, 50000, 60000, 70000, 80000]

total_salary = 0

for salary in salaries:
    total_salary += salary

print("Total Salary:", total_salary)
```

Output:

```plaintext
Total Salary: 300000
```

Explanation:

-   `total_salary` starts at zero.

-   The loop reads each salary.

-   The `+=` operator adds the current salary.

-   After the loop finishes, the total is displayed.

### **Example: Calculate average salary**

```
salaries = [40000, 50000, 60000, 70000, 80000]

total_salary = 0

for salary in salaries:
    total_salary += salary

average_salary = total_salary / len(salaries)

print("Average Salary:", average_salary)
```

Output:

```plaintext
Average Salary: 60000.0
```

Here, `len()` returns the number of elements in the list.

# **7\. for Loop with Dictionaries**

Dictionaries store data in key-value pairs.

They are commonly used when processing JSON API responses.

Example:

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT",
    "salary": 65000
}
```

### **A. Iterate through dictionary keys**

```
for key in employee:
    print(key)
```

Output:

```plaintext
id
name
department
salary
```

### **B. Iterate through dictionary values**

Use `values()`:

```
for value in employee.values():
    print(value)
```

Output:

```plaintext
101
Ramesh
IT
65000
```

### **C. Iterate through keys and values**

Use `items()`:

```
for key, value in employee.items():
    print(key, ":", value)
```

Output:

```plaintext
id : 101
name : Ramesh
department : IT
salary : 65000
```

### **Real-time Data Engineering example: JSON record processing**

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT",
    "salary": 65000
}

for key, value in employee.items():

    print("Column:", key)
    print("Value:", value)
    print("----------------")
```

This is similar to inspecting the fields of a JSON record received from an API.

# **8\. while Loop in Python**

A `while` loop repeatedly executes a block of code as long as its condition is True.

### **Syntax**

```
while condition:
    statement
```

Unlike a `for` loop, you do not need to iterate over a predefined collection.

You need to manage the condition so that the loop eventually terminates.

### **Example 1: Print numbers from 1 to 5**

```
number = 1

while number <= 5:

    print(number)

    number += 1
```

Output:

```plaintext
1
2
3
4
5
```

### **Explanation**

Initially:

```
number = 1
```

Python checks:

```
number <= 5
```

When the condition is True, Python executes:

```
print(number)
```

Then:

```
number += 1
```

The number increases by one.

This process continues until `number` becomes 6.

At that point, the condition is False, and the loop stops.

### **Example 2: Countdown**

```
counter = 5

while counter > 0:

    print(counter)

    counter -= 1

print("Completed")
```

Output:

```plaintext
5
4
3
2
1
Completed
```

### **Example 3: Data processing counter**

```
total_records = 500
processed_records = 0
batch_size = 100

while processed_records < total_records:

    processed_records += batch_size

    print("Processed Records:", processed_records)
```

Output:

```plaintext
Processed Records: 100
Processed Records: 200
Processed Records: 300
Processed Records: 400
Processed Records: 500
```

This simulates batch processing progress. A production pipeline would also read and process the actual records in each batch.

# **9\. Difference Between for Loop and while Loop**

This is an important Python interview question.

| for loop | while loop |
| --- | --- |
| Iterates over an iterable or sequence | Repeats while a condition is True |
| Commonly used when processing collections | Commonly used when repetition depends on a condition |
| Often has a known number of iterations | Number of iterations may not be known in advance |
| Automatically advances through iterable elements | You must update the condition as needed |

### **Example using for loop**

```
employees = ["Ramesh", "Suresh", "Kiran"]

for employee in employees:
    print(employee)
```

### **Example using while loop**

```
count = 1

while count <= 3:
    print("Processing employee", count)
    count += 1
```

**Azure Data Engineering recommendation:**

Use `for` loops to process collections such as records and filenames. Use `while` loops when repetition depends on a changing condition, such as a retry counter or a processing limit.

# **10\. break Statement**

The `break` statement immediately terminates the nearest enclosing loop.

### **Syntax**

```
for variable in sequence:

    if condition:
        break

    statement
```

### **Example 1: Stop a loop**

```
for i in range(1, 11):

    if i == 5:
        break

    print(i)
```

Output:

```plaintext
1
2
3
4
```

When `i` becomes 5, Python executes `break` and terminates the loop.

### **Example 2: Find an employee**

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun"]

for employee in employees:

    print("Checking:", employee)

    if employee == "Kiran":
        print("Employee found")
        break
```

Output:

```plaintext
Checking: Ramesh
Checking: Suresh
Checking: Kiran
Employee found
```

Python stops checking the remaining employees.

### **Real-time Data Engineering example: Stop when an invalid record is found**

```
employee_ids = [101, 102, 103, 0, 105]

for employee_id in employee_ids:

    if employee_id <= 0:
        print("Invalid Employee ID found")
        break

    print("Valid Employee ID:", employee_id)
```

Output:

```plaintext
Valid Employee ID: 101
Valid Employee ID: 102
Valid Employee ID: 103
Invalid Employee ID found
```

**Important:** This program stops at the first invalid record. In real ETL pipelines, you may prefer to collect invalid records and continue processing valid records instead of stopping the entire pipeline.

# **11\. continue Statement**

The `continue` statement skips the remaining code in the current iteration and moves to the next iteration.

### **Syntax**

```
for variable in sequence:

    if condition:
        continue

    statement
```

### **Example 1: Skip number 5**

```
for i in range(1, 11):

    if i == 5:
        continue

    print(i)
```

Output:

```plaintext
1
2
3
4
6
7
8
9
10
```

When `i` equals 5, the print statement is skipped.

### **Example 2: Skip inactive employees**

```
employees = [
    {"name": "Ramesh", "active": True},
    {"name": "Suresh", "active": False},
    {"name": "Kiran", "active": True},
    {"name": "Arun", "active": False}
]

for employee in employees:

    if not employee["active"]:
        continue

    print("Processing:", employee["name"])
```

Output:

```plaintext
Processing: Ramesh
Processing: Kiran
```

### **Real-time Data Engineering example: Skip empty records**

```
employee_ids = [101, 102, None, 104, None, 106]

for employee_id in employee_ids:

    if employee_id is None:
        print("Skipping missing employee ID")
        continue

    print("Processing Employee:", employee_id)
```

Output:

```plaintext
Processing Employee: 101
Processing Employee: 102
Skipping missing employee ID
Processing Employee: 104
Skipping missing employee ID
Processing Employee: 106
```

This demonstrates how `continue` can help skip invalid or incomplete records.

# **12\. pass Statement**

The `pass` statement does nothing.

It is used as a placeholder when Python syntax requires a statement but you have not implemented the logic yet.

### **Example 1: Basic pass**

```
for i in range(1, 6):

    if i == 3:
        pass

    print(i)
```

Output:

```plaintext
1
2
3
4
5
```

Unlike `continue`, `pass` does not skip the remaining statements.

### **Example 2: Incomplete processing logic**

```
employees = ["Ramesh", "Suresh", "Kiran"]

for employee in employees:

    if employee == "Suresh":
        pass

    print("Processing:", employee)
```

Output:

```plaintext
Processing: Ramesh
Processing: Suresh
Processing: Kiran
```

### **Comparison of break, continue and pass**

| Statement | Behavior |
| --- | --- |
| `break` | Stops the entire current loop |
| `continue` | Skips the current iteration |
| `pass` | Does nothing and continues normally |

Remember these three statements. They are commonly asked in Python interviews.

# **13\. Nested Loops in Python**

A nested loop means placing one loop inside another loop.

You can use:

-   A `for` loop inside another `for` loop.

-   A `while` loop inside another `while` loop.

-   A `for` loop inside a `while` loop.

-   A `while` loop inside a `for` loop.

### **Syntax**

```
for outer_variable in outer_sequence:

    for inner_variable in inner_sequence:

        statement
```

The inner loop completes its iterations for each iteration of the outer loop.

### **Example 1: Basic nested loop**

```
for i in range(1, 4):

    for j in range(1, 4):

        print(i, j)
```

Output:

```plaintext
1 1
1 2
1 3
2 1
2 2
2 3
3 1
3 2
3 3
```

### **Explanation**

-   The outer loop starts with `i = 1`.

-   The inner loop executes three times.

-   The outer loop then changes to `i = 2`.

-   The inner loop executes three more times.

-   This repeats until the outer loop completes.

Total iterations:

\\\[ 3 \\times 3 = 9 \\\]

### **Example 2: Print a multiplication table**

```
for i in range(1, 4):

    for j in range(1, 6):

        print(i, "x", j, "=", i * j)

    print("----------------")
```

### **Real-time Data Engineering example: Processing multiple files and records**

Imagine that you receive multiple source files. Each file contains several employee records.

```
files = {
    "employee1.csv": [101, 102, 103],
    "employee2.csv": [201, 202, 203],
    "employee3.csv": [301, 302, 303]
}

for file_name, employee_ids in files.items():

    print("Processing File:", file_name)

    for employee_id in employee_ids:

        print("Processing Employee:", employee_id)

    print("-------------------")
```

Output:

```plaintext
Processing File: employee1.csv
Processing Employee: 101
Processing Employee: 102
Processing Employee: 103
-------------------
Processing File: employee2.csv
Processing Employee: 201
Processing Employee: 202
Processing Employee: 203
-------------------
Processing File: employee3.csv
Processing Employee: 301
Processing Employee: 302
Processing Employee: 303
-------------------
```

This illustrates nested iteration over files and records.

**Performance note:** Nested loops can become expensive for large datasets. For large-scale transformations, Pandas operations or distributed PySpark processing may be more suitable.

# **14\. Using enumerate() with for Loops**

The `enumerate()` function allows you to access both the index and the value when iterating over an iterable.

### **Example without enumerate()**

```
employees = ["Ramesh", "Suresh", "Kiran"]

index = 0

for employee in employees:

    print(index, employee)

    index += 1
```

### **Example using enumerate()**

```
employees = ["Ramesh", "Suresh", "Kiran"]

for index, employee in enumerate(employees):

    print(index, employee)
```

Output:

```plaintext
0 Ramesh
1 Suresh
2 Kiran
```

To start numbering at 1:

```
employees = ["Ramesh", "Suresh", "Kiran"]

for index, employee in enumerate(employees, start=1):

    print(index, employee)
```

Output:

```plaintext
1 Ramesh
2 Suresh
3 Kiran
```

### **Real-time Data Engineering example: Record numbering**

```
employee_ids = [101, 102, 103, 104]

for row_number, employee_id in enumerate(employee_ids, start=1):

    print("Row Number:", row_number)
    print("Employee ID:", employee_id)
```

This is useful for logging and identifying records during processing.

# **15\. Using zip() with for Loops**

The `zip()` function combines multiple iterables element by element.

### **Example**

```
employee_names = ["Ramesh", "Suresh", "Kiran"]

employee_ids = [101, 102, 103]

for name, employee_id in zip(employee_names, employee_ids):

    print(employee_id, name)
```

Output:

```plaintext
101 Ramesh
102 Suresh
103 Kiran
```

### **Real-time Data Engineering example**

Suppose employee names and salaries arrive in separate lists.

```
employee_names = ["Ramesh", "Suresh", "Kiran"]

salaries = [50000, 60000, 70000]

for name, salary in zip(employee_names, salaries):

    print("Employee:", name)
    print("Salary:", salary)
```

**Important:** By default, `zip()` stops when the shortest iterable is exhausted. This means unmatched elements in longer collections are not processed.

# **16\. Looping Through Tuples and Sets**

### **A. Tuple**

```
database_details = ("AzureSQL", "EmployeeDB", "Hyderabad")

for detail in database_details:

    print(detail)
```

Output:

```plaintext
AzureSQL
EmployeeDB
Hyderabad
```

### **B. Set**

```
departments = {"IT", "HR", "Finance"}

for department in departments:

    print(department)
```

The set contains unique values, but its iteration order should not be relied upon.

# **17\. Loop with else**

Python supports an `else` block with both `for` and `while` loops.

The loop's `else` block executes when the loop finishes normally, without being terminated by `break`.

### **Example 1: for-else**

```
employees = ["Ramesh", "Suresh", "Kiran"]

for employee in employees:

    print(employee)

else:

    print("All employees processed")
```

Output:

```plaintext
Ramesh
Suresh
Kiran
All employees processed
```

### **Example 2: for-else with break**

```
employees = ["Ramesh", "Suresh", "Kiran"]

for employee in employees:

    if employee == "Suresh":
        print("Employee found")
        break

else:

    print("Employee not found")
```

Output:

```plaintext
Employee found
```

The `else` block does not execute because the loop ended with `break`.

### **Example 3: Search for a missing employee**

```
employees = ["Ramesh", "Suresh", "Kiran"]

search_employee = "Arun"

for employee in employees:

    if employee == search_employee:
        print("Employee found")
        break

else:

    print("Employee not found")
```

Output:

```plaintext
Employee not found
```

This is useful when checking whether a value exists by explicitly searching through a collection.

# **18\. Infinite Loops and How to Avoid Them**

An infinite loop is a loop that never terminates because its condition always remains True or its exit condition is never reached.

Example:

```
count = 1

while count <= 5:

    print(count)
```

This program never updates `count`, so the condition remains True.

Correct version:

```
count = 1

while count <= 5:

    print(count)

    count += 1
```

Output:

```plaintext
1
2
3
4
5
```

### **Real-time Data Engineering example: Bounded retry simulation**

Suppose a source connection fails temporarily.

You might retry a limited number of times.

```
attempt = 1
max_attempts = 3

while attempt <= max_attempts:

    print("Connection attempt:", attempt)

    attempt += 1

print("Retry limit reached")
```

Output:

```plaintext
Connection attempt: 1
Connection attempt: 2
Connection attempt: 3
Retry limit reached
```

This only simulates retry attempts. An actual pipeline should check the connection result and use appropriate error handling before deciding whether to retry.

# **19\. Important Loop Methods Summary**

| Concept | Description | Typical use |
| --- | --- | --- |
| `for` | Iterates over an iterable | Processing records |
| `while` | Repeats while a condition is True | Retry logic |
| `range()` | Generates integer sequences | Batch numbering |
| `break` | Terminates a loop | Stop a search |
| `continue` | Skips one iteration | Skip invalid records |
| `pass` | Placeholder statement | Incomplete implementation |
| Nested loop | Loop inside another loop | Multiple files and records |
| `enumerate()` | Provides index and value | Record numbering |
| `zip()` | Iterates over multiple iterables together | Combining related lists |
| `for-else` | Else executes when loop ends normally | Search operations |

# **20\. Practical Python for Data Engineering – Batch Processing**

Real-Time Practice

Now let's connect loops with a common Data Engineering requirement: processing large numbers of records in smaller batches.

### **Scenario**

You have 1,000 employee records.

Instead of processing all records in one batch, you want to process 100 records at a time.

This gives you 10 batches.

### **Python program**

```
total_records = 1000
batch_size = 100

for start in range(0, total_records, batch_size):

    end = min(start + batch_size, total_records)

    print("Processing Records:", start, "to", end - 1)
```

Output:

```plaintext
Processing Records: 0 to 99
Processing Records: 100 to 199
Processing Records: 200 to 299
Processing Records: 300 to 399
Processing Records: 400 to 499
Processing Records: 500 to 599
Processing Records: 600 to 699
Processing Records: 700 to 799
Processing Records: 800 to 899
Processing Records: 900 to 999
```

### **Explanation**

Consider:

```
range(0, total_records, batch_size)
```

It generates starting positions:

```plaintext
0, 100, 200, 300, 400, 500, 600, 700, 800, 900
```

For each starting position, we calculate the batch's ending position.

This is a common programming pattern for batch processing.

**Important:** This example calculates batch boundaries. It does not retrieve 100 records from a database or load them into Azure. We will implement actual data extraction and processing in later lessons.

### **Handling the final incomplete batch**

Suppose you have 1,050 records instead of 1,000.

```
total_records = 1050
batch_size = 100

for start in range(0, total_records, batch_size):

    end = min(start + batch_size, total_records)

    print("Processing Records:", start, "to", end - 1)
```

The final batch will contain records 1,000 through 1,049.

This approach is useful because it handles incomplete final batches without losing records.

# **21\. Mini Project – Employee Record Processing**

Day 3 Main Project

**Project name:** Employee Record Validation and Processing Using Python Loops

## **Business scenario**

You are working as an Azure Data Engineer.

The HR application provides employee records.

Your responsibility is to process these records and identify:

1.  Valid employees.

2.  Inactive employees.

3.  Invalid employee IDs.

4.  Missing employee names.

5.  Total valid records.

6.  Total invalid records.

We will use Python lists, dictionaries, for loops, conditional statements, `continue`, `enumerate()` and counters.

## **Step 1: Create the Ubuntu project directory**

```
mkdir -p ~/azure-data-engineering/day3
cd ~/azure-data-engineering/day3
```

## **Step 2: Create the Python file**

```
nano employee_processing.py
```

## **Step 3: Write the complete Python program**

```
# Employee Record Processing Project
# Python for Azure Data Engineering

print("EMPLOYEE DATA PROCESSING")
print("========================")

# Sample employee records
employees = [
    {
        "id": 101,
        "name": "Ramesh",
        "department": "IT",
        "active": True
    },
    {
        "id": 102,
        "name": "Suresh",
        "department": "HR",
        "active": True
    },
    {
        "id": 0,
        "name": "Kiran",
        "department": "Finance",
        "active": True
    },
    {
        "id": 104,
        "name": "",
        "department": "IT",
        "active": True
    },
    {
        "id": 105,
        "name": "Arun",
        "department": "Sales",
        "active": False
    },
    {
        "id": 106,
        "name": "Raj",
        "department": "IT",
        "active": True
    }
]

# Initialize result collections
valid_employees = []
invalid_employees = []
inactive_employees = []

# Process each employee
for row_number, employee in enumerate(employees, start=1):

    print("\nProcessing Row:", row_number)

    employee_id = employee.get("id")
    employee_name = employee.get("name")

    # Validate employee ID
    if not isinstance(employee_id, int) or employee_id <= 0:

        invalid_employees.append(employee)

        print("Invalid Employee ID")

        continue

    # Validate employee name
    if not employee_name:

        invalid_employees.append(employee)

        print("Employee Name Missing")

        continue

    # Check active status
    if not employee.get("active", False):

        inactive_employees.append(employee)

        print("Employee is Inactive")

        continue

    # Add valid employee
    valid_employees.append(employee)

    print("Employee Processed Successfully")

# Display final summary
print("\nFINAL PROCESSING SUMMARY")
print("========================")

print("Total Employees:", len(employees))

print("Valid Employees:", len(valid_employees))

print("Invalid Employees:", len(invalid_employees))

print("Inactive Employees:", len(inactive_employees))

print("\nVALID EMPLOYEE DETAILS")

for employee in valid_employees:

    print(employee)
```

## **Step 4: Execute the program**

```
python3 employee_processing.py
```

Expected output:

```plaintext
EMPLOYEE DATA PROCESSING
========================

Processing Row: 1
Employee Processed Successfully

Processing Row: 2
Employee Processed Successfully

Processing Row: 3
Invalid Employee ID

Processing Row: 4
Employee Name Missing

Processing Row: 5
Employee is Inactive

Processing Row: 6
Employee Processed Successfully

FINAL PROCESSING SUMMARY
========================
Total Employees: 6
Valid Employees: 3
Invalid Employees: 2
Inactive Employees: 1
```

## **Step 5: Understand the project logic**

## **Employee record processing flow**

**Employee Source Records**

Six incoming records

**Python for Loop**

Reads records one by one

**Data Validation**

Check ID, name and active status

**Valid**

# **3**

**Invalid**

# **2**

**Inactive**

# **1**

### **Important Python concepts used**

| Concept | How we used it |
| --- | --- |
| List | Stored employee records |
| Dictionary | Stored individual employee information |
| for loop | Iterated over employees |
| enumerate() | Generated row numbers |
| if | Validated conditions |
| continue | Skipped invalid or inactive records |
| append() | Added records to result lists |
| len() | Calculated record counts |
| get() | Retrieved dictionary values safely |

### **Step 6: Understand the Azure Data Engineering connection**

In a real Azure project, you might implement this workflow:

[Recently explored this medallion-style architecture that uses Azure-native services to build a scalable, production-ready data pipeline. | Pranav Reddy](https://images.openai.com/static-rsc-4/Acwvpt9t_petNz9Wsr88-0gR1LiZ6xwjBubs1KjCO3BYxBmlJtY-Xrttz3zpuTlDh6_D9-R38FlZEMkVXJ9G1dD2NuCCJFtrEmRVIc9C45lXN_JH7qrJqe8ur8hQ7ZgtqHG40D5J_LGT6WztAzQxRNilmn1vq_b1UcJgGgWZdWA?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/pd257_recently-explored-this-medallion-style-architecture-activity-7350739874221613056-Ph4h?utm_source=chatgpt.com)

| Current Python project | Future Azure implementation |
| --- | --- |
| Sample employee list | Source CSV or API |
| Python for loop | Record processing logic |
| Employee validation | PySpark data quality rules |
| Valid employee list | Silver data |
| Invalid employee list | Quarantine or rejected records |
| Processing summary | Pipeline monitoring metrics |
| Python output | ADLS Gen2 storage |

This is a simplified in-memory exercise. Real production pipelines generally process files and DataFrames using Pandas or PySpark rather than Python loops for every individual record.

# **22\. Mini Project 2 – Batch Processing Simulator**

Let's build another practical program that processes employees in batches.

### **Scenario**

You receive 23 employee IDs from a source application.

Your requirement is to process five employee IDs per batch.

### **Complete Python program**

```
# Employee Batch Processing Simulator

employee_ids = [
    101, 102, 103, 104, 105,
    106, 107, 108, 109, 110,
    111, 112, 113, 114, 115,
    116, 117, 118, 119, 120,
    121, 122, 123
]

batch_size = 5

total_records = len(employee_ids)

print("TOTAL EMPLOYEE RECORDS:", total_records)

batch_number = 1

for start in range(0, total_records, batch_size):

    batch = employee_ids[start:start + batch_size]

    print("\nProcessing Batch:", batch_number)

    print("Employee IDs:", batch)

    print("Records in Batch:", len(batch))

    batch_number += 1

print("\nALL BATCHES PROCESSED")
```

Expected output:

```plaintext
TOTAL EMPLOYEE RECORDS: 23

Processing Batch: 1
Employee IDs: [101, 102, 103, 104, 105]
Records in Batch: 5

Processing Batch: 2
Employee IDs: [106, 107, 108, 109, 110]
Records in Batch: 5

Processing Batch: 3
Employee IDs: [111, 112, 113, 114, 115]
Records in Batch: 5

Processing Batch: 4
Employee IDs: [116, 117, 118, 119, 120]
Records in Batch: 5

Processing Batch: 5
Employee IDs: [121, 122, 123]
Records in Batch: 3

ALL BATCHES PROCESSED
```

### **What did we learn?**

The following statement is especially important:

```
batch = employee_ids[start:start + batch_size]
```

This is called list slicing.

It extracts a portion of the original list.

For example:

```
employee_ids = [101, 102, 103, 104, 105, 106]

print(employee_ids[0:3])
```

Output:

```plaintext
[101, 102, 103]
```

We will learn slicing in more detail in Day 4.

# **23\. Common Python Loop Errors and Troubleshooting**

Here are some common errors you may encounter when working with loops.

| Error | Reason | Solution |
| --- | --- | --- |
| Infinite loop | Condition never becomes False | Update loop variable |
| IndentationError | Incorrect indentation | Use consistent indentation |
| NameError | Variable not defined | Check variable names |
| TypeError | Incorrect data type | Verify data types |
| IndexError | Invalid list index | Check list length and index |
| KeyError | Missing dictionary key | Use `.get()` where appropriate |

### **Error 1: Infinite while loop**

Incorrect:

```
count = 1

while count <= 5:

    print(count)
```

The value of `count` never changes.

Correct:

```
count = 1

while count <= 5:

    print(count)

    count += 1
```

### **Error 2: Incorrect indentation**

Incorrect:

```
for i in range(5):
print(i)
```

Correct:

```
for i in range(5):
    print(i)
```

### **Error 3: IndexError**

Incorrect:

```
employees = ["Ramesh", "Suresh"]

print(employees[5])
```

Correct:

```
employees = ["Ramesh", "Suresh"]

for employee in employees:
    print(employee)
```

### **Error 4: KeyError**

Incorrect:

```
employee = {
    "id": 101,
    "name": "Ramesh"
}

print(employee["salary"])
```

There is no `salary` key.

Safer approach:

```
employee = {
    "id": 101,
    "name": "Ramesh"
}

print(employee.get("salary", "Not Available"))
```

Output:

```plaintext
Not Available
```

# **24\. Day 3 Hands-on Exercises**

Practice these programs on Ubuntu 24.04.

10 Practical Assignments

### **Exercise 1 – Print numbers**

Write a `for` loop to print numbers from 1 to 20.

### **Exercise 2 – Employee names**

Create a list containing five employee names. Print all names using a `for` loop.

### **Exercise 3 – Sum of numbers**

Calculate the sum of numbers from 1 to 100 using a `for` loop.

Expected result:

```plaintext
5050
```

### **Exercise 4 – While loop**

Write a `while` loop to print numbers from 10 to 1 in descending order.

### **Exercise 5 – Even numbers**

Print all even numbers between 1 and 50.

### **Exercise 6 – break statement**

Create an employee ID list:

```
employee_ids = [101, 102, 103, 104, 105]
```

Stop processing when the employee ID becomes 103.

### **Exercise 7 – continue statement**

Create a list:

```
numbers = [10, 20, 0, 30, 0, 40]
```

Skip zero values and print the remaining values.

### **Exercise 8 – Dictionary iteration**

Create an employee dictionary containing:

-   Employee ID

-   Employee name

-   Department

-   Salary

Print all key-value pairs using a loop.

### **Exercise 9 – Nested loop**

Create two lists:

```
departments = ["IT", "HR"]

employees = ["Ramesh", "Suresh", "Kiran"]
```

Use nested loops to display each employee alongside each department.

### **Exercise 10 – Azure Data Engineering batch processing**

Create a list containing 20 employee IDs.

Process five records in each batch and display:

-   Batch number.

-   Employee IDs.

-   Number of records in each batch.

-   Total number of batches.

## **Exercise Solutions**

Try completing the exercises before expanding the answers.

**Exercise 1 – Print numbers**

Show solution

**Exercise 2 – Employee names**

Show solution

**Exercise 3 – Sum of numbers**

Show solution

**Exercise 4 – While loop**

Show solution

**Exercise 5 – Even numbers**

Show solution

**Exercise 6 – Break statement**

Show solution

**Exercise 7 – Continue statement**

Show solution

**Exercise 8 – Dictionary iteration**

Show solution

**Exercise 9 – Nested loop**

Show solution

**Exercise 10 – Batch processing**

Show solution

# **25\. Day 3 Python Interview Questions and Answers**

These questions are useful for Python Developer and Azure Data Engineer interviews.

**Q1. What is a loop in Python?**

A loop repeatedly executes a block of code until its iteration or termination condition is satisfied.

**Q2. What are the two main types of loops in Python?**

-   for loop

-   while loop

**Q3. What is a for loop?**

A for loop iterates over an iterable such as a list, tuple, dictionary, string or range.

**Q4. What is a while loop?**

A while loop executes repeatedly as long as its condition remains True.

**Q5. What is the difference between for and while loops?**

A for loop iterates over an iterable. A while loop repeats based on a condition.

**Q6. What is range() in Python?**

`range()` generates a sequence of integers.

```
for i in range(1, 6):
    print(i)
```

**Q7. What is the difference between range(5) and range(1, 5)?**

-   `range(5)` generates 0, 1, 2, 3, 4.

-   `range(1, 5)` generates 1, 2, 3, 4.

**Q8. What is the break statement?**

It immediately terminates the nearest enclosing loop.

**Q9. What is the continue statement?**

It skips the current iteration and continues with the next one.

**Q10. What is the pass statement?**

It is a placeholder that performs no operation.

**Q11. What is a nested loop?**

A loop placed inside another loop.

**Q12. What is an infinite loop?**

A loop that does not terminate because its condition never becomes False or no exit is reached.

**Q13. What is enumerate()?**

It returns an iterable of index-value pairs.

**Q14. What is zip()?**

It combines elements from multiple iterables position by position.

**Q15. What is the difference between break and continue?**

`break` terminates the loop. `continue` skips only the current iteration.

**Q16. What is the difference between pass and continue?**

`pass` does nothing and the remaining statements execute normally. `continue` skips the remaining statements in the current iteration.

**Q17. How do you iterate through a dictionary?**

Use `items()` to access keys and values.

```
for key, value in employee.items():
    print(key, value)
```

**Q18. How are loops used in Data Engineering?**

Loops are used to process records, validate data, iterate over filenames, manage batch operations and perform repeated tasks.

**Q19. How do you process records in batches using Python?**

A common technique is to use `range()` with a step size and list slicing to select each batch.

**Q20. How would you skip invalid records during data processing?**

Use a conditional statement with `continue` to skip records that fail the required validation rules.

```
records = [101, 102, None, 104]

for record in records:

    if record is None:
        continue

    print("Processing:", record)
```

# **26\. Day 3 Knowledge Assessment**

Test your understanding of Python loops.

**Day 3 Python Quiz**

10 Questions

Select one answer for each question.

**1****.** **Which loop is commonly used to iterate over a list?**

if

for

break

pass

**2****.** **What is the output of range(5)?**

1,2,3,4,5

0,1,2,3,4

0,1,2,3,4,5

5

**3****.** **Which statement terminates a loop?**

continue

pass

break

range

**4****.** **Which statement skips the current iteration?**

break

continue

pass

return

**5****.** **What does pass do?**

Terminates loop

Skips current iteration

Does nothing

Repeats loop

**6****.** **What does enumerate() provide?**

Only values

Only indexes

Index and value

Unique elements

**7****.** **Which function combines multiple iterables?**

range()

zip()

len()

type()

**8****.** **Which loop can continue while a condition remains True?**

while

if

break

pass

**9****.** **What is a nested loop?**

A loop with no condition

A loop inside another loop

A loop that never ends

A loop with pass

**10****.** **What is a common use of loops in Data Engineering?**

Only designing websites

Repeated record processing

Only creating dashboards

Changing operating systems

Submit Quiz

# **27\. Day 3 Homework Checklist**

Complete the following tasks on your Ubuntu machine.

**Daily practical checklist**

0 of 11 completed

0%

Practice for loops and while loops

Practice range() with different start, stop and step values

Write programs using break, continue and pass

Practice nested loops

Iterate through lists, tuples, sets and dictionaries

Practice enumerate() and zip()

Complete Employee Record Processing project

Complete Batch Processing Simulator

Solve all 10 hands-on exercises

Revise 20 interview questions

Complete the Day 3 quiz

# **28\. What You Should Know After Day 3**

You should now be able to write Python programs that:

-   Process multiple employee records.

-   Iterate through CSV-style record collections.

-   Read dictionary-based JSON-style data.

-   Skip invalid records.

-   Stop processing when a condition is met.

-   Calculate record counts.

-   Process records in batches.

-   Generate processing summaries.

**Important career connection:** Loops are foundational, but professional Data Engineers should also learn when not to use them. Pandas vectorized operations and PySpark DataFrame transformations are often more efficient for large datasets. We will introduce these later.

# **29\. Day 4 Preview – Python Strings**

Next lesson

# **Day 4 – Python Strings, Indexing and Slicing**

[Python Sequence Data types in Brief | PDF](https://images.openai.com/static-rsc-4/AxfiZtpS2zzzLd8-H5bSer7XqNbVpNrO4VjLeTTrBT4ofGUXazKfeYnZxu0YiJtqzKXzPOWQfhiNo_gn39ziH-VL3PZRqIjq0gKtjnNXdslcimeg_1qCLUOyvUcC-UTB50M77PGfz_yqco1Flk5Sdmh05x9ajSUS9pZHc1ZKNO4?purpose=inline)

**Topics we will cover:**

1.  What are strings?

2.  Single, double and triple quotes.

3.  String indexing.

4.  Positive and negative indexing.

5.  String slicing.

6.  String concatenation.

7.  String repetition.

8.  Important string methods.

9.  Uppercase and lowercase conversions.

10.  Strip, split, join and replace.

11.  String formatting and f-strings.

12.  Regular expressions introduction.

13.  Real-time filename processing.

14.  Employee data cleaning mini-project.

15.  Interview questions and practical assignments.

**Day 4 practical goal**

Learn to clean, extract, format and validate text data received from APIs, CSV files and other source systems.

**My recommendation:** Before proceeding to Day 4, make sure you can independently write the Employee Record Processing and Batch Processing programs. These two exercises establish the programming foundation needed for later ETL pipeline development.

When ready, type **Day 4** to continue.
