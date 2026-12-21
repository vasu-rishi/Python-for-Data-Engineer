# **Day 2 – Python Operators and Conditional Statements**

Day 2 of 30

Beginner Level

**Today's topics:** Arithmetic Operators, Comparison Operators, Logical Operators, Assignment Operators, Membership Operators, Identity Operators, and Conditional Statements.

Welcome to Day 2 of your Python for Azure Data Engineer course.

Yesterday, we learned Python installation, variables, data types, type conversion and employee data collection.

Today, we will learn how to perform calculations, compare values, make decisions and execute code based on conditions.

These concepts are important in real-time Data Engineering because data pipelines frequently need to:

-   Validate incoming records.

-   Check whether source data is available.

-   Compare source and target record counts.

-   Identify duplicate or missing values.

-   Check data quality.

-   Determine whether a pipeline should continue or stop.

# **1\. What are Python Operators?**

Operators are special symbols or keywords used to perform operations on variables and values.

Example:

```
a = 10
b = 20

result = a + b

print(result)
```

Output:

```plaintext
30
```

Here:

-   `a` and `b` are operands.

-   `+` is an operator.

-   `30` is the result.

## **2\. Types of Python Operators**

Python provides several categories of operators.

| Operator category | Purpose |
| --- | --- |
| Arithmetic | Perform mathematical calculations |
| Comparison | Compare two values |
| Logical | Combine multiple conditions |
| Assignment | Assign or update variable values |
| Membership | Check whether a value exists in a collection |
| Identity | Check whether two references point to the same object |
| Bitwise | Perform operations on binary representations |

We will focus on the six categories most frequently used in everyday data engineering code.

# **3\. Arithmetic Operators**

Arithmetic operators perform mathematical operations.

| Operator | Name | Example | Result |
| --- | --- | --- | --- |
| `+` | Addition | `10 + 5` | 15 |
| `-` | Subtraction | `10 - 5` | 5 |
| `*` | Multiplication | `10 * 5` | 50 |
| `/` | Division | `10 / 5` | 2.0 |
| `//` | Floor division | `10 // 3` | 3 |
| `%` | Modulus | `10 % 3` | 1 |
| `**` | Exponentiation | `2 ** 3` | 8 |

### **Example 1: Addition**

```
a = 100
b = 200

result = a + b

print("Addition:", result)
```

Output:

```plaintext
Addition: 300
```

### **Example 2: Subtraction**

```
source_records = 1000
processed_records = 800

remaining_records = source_records - processed_records

print("Remaining Records:", remaining_records)
```

Output:

```plaintext
Remaining Records: 200
```

### **Example 3: Multiplication**

```
price = 100
quantity = 5

total_amount = price * quantity

print("Total Amount:", total_amount)
```

### **Example 4: Division**

```
total_records = 1000
batch_size = 100

number_of_batches = total_records / batch_size

print(number_of_batches)
```

Output:

```plaintext
10.0
```

Notice that `/` returns a float, even when the result is mathematically a whole number.

### **Example 5: Floor Division**

Floor division returns the quotient rounded down to the nearest integer.

```
total_records = 1050
batch_size = 100

batches = total_records // batch_size

print("Complete Batches:", batches)
```

Output:

```plaintext
Complete Batches: 10
```

### **Example 6: Modulus Operator**

The modulus operator returns the remainder.

```
total_records = 1050
batch_size = 100

remaining_records = total_records % batch_size

print("Remaining Records:", remaining_records)
```

Output:

```plaintext
Remaining Records: 50
```

**Real-time Data Engineering scenario**

Suppose you have 1,050 records and want to process them in batches of 100.

-   Complete batches: 10

-   Remaining records: 50

The floor division and modulus operators help calculate batch processing information.

### **Example 7: Exponentiation**

```
number = 2

result = number ** 3

print(result)
```

Output:

```plaintext
8
```

# **4\. Comparison Operators**

Comparison operators compare two values.

The result is always a Boolean value: `True` or `False`.

| Operator | Meaning |
| --- | --- |
| `==` | Equal to |
| `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

### **Example 1: Equal to**

```
a = 100
b = 100

print(a == b)
```

Output:

```plaintext
True
```

### **Example 2: Not equal to**

```
source_count = 1000
target_count = 900

print(source_count != target_count)
```

Output:

```plaintext
True
```

### **Example 3: Greater than**

```
salary = 65000

print(salary > 50000)
```

Output:

```plaintext
True
```

### **Example 4: Less than**

```
age = 25

print(age < 18)
```

Output:

```plaintext
False
```

### **Example 5: Greater than or equal to**

```
processed_records = 1000
expected_records = 1000

print(processed_records >= expected_records)
```

Output:

```plaintext
True
```

### **Example 6: Less than or equal to**

```
failed_records = 5

print(failed_records <= 10)
```

Output:

```plaintext
True
```

## **Real-time Data Engineering example: Source and Target Validation**

Suppose you extract 1,000 records from a source system and load them into a target system.

You need to compare the record counts.

```
source_count = 1000
target_count = 1000

print("Source Count:", source_count)
print("Target Count:", target_count)

print("Counts Matching:", source_count == target_count)
```

Output:

```plaintext
Source Count: 1000
Target Count: 1000
Counts Matching: True
```

The same comparison will become part of more advanced data quality checks later in this course.

# **5\. Logical Operators**

Logical operators are used to combine multiple conditions.

Python provides three main logical operators:

| Operator | Meaning |
| --- | --- |
| `and` | Both conditions must be True |
| `or` | At least one condition must be True |
| `not` | Reverses the Boolean result |

### **A. AND operator**

The `and` operator returns True only when both conditions are True.

| Condition 1 | Condition 2 | Result |
| --- | --- | --- |
| True | True | True |
| True | False | False |
| False | True | False |
| False | False | False |

Example:

```
age = 25
salary = 60000

result = age > 18 and salary > 40000

print(result)
```

Output:

```plaintext
True
```

Both conditions are satisfied.

### **Real-time Data Engineering example**

A data pipeline can continue when:

-   Source data is available.

-   The source record count is greater than zero.

```
source_available = True
record_count = 1000

if source_available and record_count > 0:
    print("Data ingestion can start")
else:
    print("Data ingestion cannot start")
```

### **B. OR operator**

The `or` operator returns True when at least one condition is True.

Example:

```
department = "IT"
location = "Hyderabad"

result = department == "IT" or location == "Hyderabad"

print(result)
```

Output:

```plaintext
True
```

### **Real-time Data Engineering example**

Suppose you want to process data when the source is either a CSV file or a JSON file.

```
file_format = "CSV"

if file_format == "CSV" or file_format == "JSON":
    print("Supported file format")
else:
    print("Unsupported file format")
```

Output:

```plaintext
Supported file format
```

### **C. NOT operator**

The `not` operator reverses a Boolean condition.

Example:

```
pipeline_failed = False

print(not pipeline_failed)
```

Output:

```plaintext
True
```

Real-time example:

```
data_available = False

if not data_available:
    print("No source data available")
```

Output:

```plaintext
No source data available
```

# **6\. Assignment Operators**

Assignment operators assign values to variables or update existing variables.

| Operator | Example | Equivalent |
| --- | --- | --- |
| `=` | `a = 10` | Assign 10 |
| `+=` | `a += 5` | `a = a + 5` |
| `-=` | `a -= 5` | `a = a - 5` |
| `*=` | `a *= 5` | `a = a * 5` |
| `/=` | `a /= 5` | `a = a / 5` |
| `//=` | `a //= 5` | `a = a // 5` |
| `%=` | `a %= 5` | `a = a % 5` |
| `**=` | `a **= 2` | `a = a ** 2` |

### **Example 1: Basic assignment**

```
employee_id = 101

print(employee_id)
```

### **Example 2: Addition assignment**

```
total_records = 100

total_records += 50

print(total_records)
```

Output:

```plaintext
150
```

### **Example 3: Subtraction assignment**

```
pending_records = 1000

pending_records -= 200

print(pending_records)
```

Output:

```plaintext
800
```

### **Example 4: Multiplication assignment**

```
batch_size = 100

batch_size *= 2

print(batch_size)
```

Output:

```plaintext
200
```

### **Real-time Data Engineering example**

Imagine processing records in multiple batches and maintaining a running record count.

```
total_records = 0

total_records += 100
total_records += 200
total_records += 300

print("Total Records Processed:", total_records)
```

Output:

```plaintext
Total Records Processed: 600
```

# **7\. Membership Operators**

Membership operators check whether a value exists in a collection such as a string, list, tuple, set or dictionary.

Python provides two membership operators:

| Operator | Meaning |
| --- | --- |
| `in` | Checks whether an element exists |
| `not in` | Checks whether an element does not exist |

### **Example 1: Using** `in` **with a list**

```
employees = ["Ramesh", "Suresh", "Kiran"]

print("Ramesh" in employees)
```

Output:

```plaintext
True
```

### **Example 2: Using** `not in`

```
departments = ["IT", "HR", "Finance"]

print("Sales" not in departments)
```

Output:

```plaintext
True
```

### **Example 3: Using** `in` **with a string**

```
file_name = "employee_data.csv"

if ".csv" in file_name:
    print("CSV file detected")
else:
    print("Different file format")
```

### **Real-time Data Engineering example: File format validation**

Suppose your ingestion pipeline supports CSV, JSON and Parquet files.

```
supported_formats = ["csv", "json", "parquet"]

file_format = "csv"

if file_format in supported_formats:
    print("Supported file format")
else:
    print("Unsupported file format")
```

Output:

```plaintext
Supported file format
```

### **Membership with dictionaries**

For dictionaries, `in` checks keys by default.

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT"
}

print("name" in employee)
print("salary" in employee)
```

Output:

```plaintext
True
False
```

This is useful when validating whether required fields exist in API responses.

# **8\. Identity Operators**

Identity operators check whether two variables refer to the same object in memory.

Python has two identity operators:

| Operator | Meaning |
| --- | --- |
| `is` | Both references point to the same object |
| `is not` | References point to different objects |

### **Example 1: Using** `is`

```
a = None
b = None

print(a is b)
```

Output:

```plaintext
True
```

### **Example 2: Using** `is not`

```
data = None

print(data is not None)
```

Output:

```plaintext
False
```

### **Difference between** `==` **and** `is`

This is an important Python interview topic.

-   `==` compares values.

-   `is` compares object identity.

Example:

```
a = [10, 20, 30]
b = [10, 20, 30]

print(a == b)
print(a is b)
```

Output:

```plaintext
True
False
```

The lists contain the same values, but they are separate objects.

### **Real-time Data Engineering example**

Suppose an API response contains a field that might be missing or empty.

```
source_data = None

if source_data is None:
    print("Source data is missing")
else:
    print("Source data is available")
```

**Best practice:** Use `is None` and `is not None` when checking for Python's `None` value. Use `==` when comparing values.

# **9\. Operator Precedence**

Operator precedence determines which operation Python performs first when an expression contains multiple operators.

Example:

```
result = 10 + 5 * 2

print(result)
```

Output:

```plaintext
20
```

Multiplication happens before addition.

### **Common precedence order**

| Priority | Operators |
| --- | --- |
| 1 | Parentheses `()` |
| 2 | Exponentiation `**` |
| 3 | Multiplication, division, floor division, modulus |
| 4 | Addition, subtraction |
| 5 | Comparison operators |
| 6 | `not` |
| 7 | `and` |
| 8 | `or` |

Example:

```
result = (10 + 5) * 2

print(result)
```

Output:

```plaintext
30
```

**Recommendation:** Use parentheses when an expression contains multiple operations. It makes your code easier to read and reduces mistakes.

# **10\. Conditional Statements in Python**

Now we come to one of the most important topics in Python.

A conditional statement allows Python to make decisions based on conditions.

Example:

Imagine an Azure Data Engineer wants to check whether a pipeline completed successfully.

-   If successful, print a success message.

-   If failed, print a failure message.

Python uses conditional statements for this.

There are four common forms we will study:

1.  `if`

2.  `if-else`

3.  `if-elif-else`

4.  Nested `if`

## **10.1 if statement**

An `if` statement executes a block of code only when its condition evaluates to True.

Syntax:

```
if condition:
    statement
```

Example:

```
age = 25

if age >= 18:
    print("Eligible")
```

Output:

```plaintext
Eligible
```

Explanation:

-   `age >= 18` checks the condition.

-   If the condition is True, Python executes the indented statement.

-   If the condition is False, Python skips that block.

### **Real-time Data Engineering example**

```
record_count = 1000

if record_count > 0:
    print("Source data is available")
```

This is a simple check before starting a data ingestion operation.

## **10.2 if-else statement**

An `if-else` statement selects one of two execution paths.

Syntax:

```
if condition:
    statement_1
else:
    statement_2
```

Example:

```
pipeline_status = "SUCCESS"

if pipeline_status == "SUCCESS":
    print("Pipeline completed successfully")
else:
    print("Pipeline failed")
```

Output:

```plaintext
Pipeline completed successfully
```

Change the value:

```
pipeline_status = "FAILED"

if pipeline_status == "SUCCESS":
    print("Pipeline completed successfully")
else:
    print("Pipeline failed")
```

Output:

```plaintext
Pipeline failed
```

### **Real-time Data Engineering example: Source and target count validation**

```
source_count = 1000
target_count = 1000

if source_count == target_count:
    print("Data validation successful")
else:
    print("Data validation failed")
```

Output:

```plaintext
Data validation successful
```

Now change `target_count` to 950. The program should display:

```plaintext
Data validation failed
```

This illustrates how conditional logic supports data quality checks.

## **10.3 if-elif-else statement**

Use `elif` when there are multiple conditions to evaluate.

Syntax:

```
if condition_1:
    statement_1

elif condition_2:
    statement_2

elif condition_3:
    statement_3

else:
    default_statement
```

Python evaluates the conditions from top to bottom and executes the first matching branch.

### **Example: Employee department**

```
department = "IT"

if department == "IT":
    print("IT Department")

elif department == "HR":
    print("Human Resources Department")

elif department == "Finance":
    print("Finance Department")

else:
    print("Unknown Department")
```

Output:

```plaintext
IT Department
```

### **Real-time Data Engineering example: Pipeline status**

```
pipeline_status = "RUNNING"

if pipeline_status == "SUCCESS":
    print("Pipeline completed successfully")

elif pipeline_status == "FAILED":
    print("Pipeline failed")

elif pipeline_status == "RUNNING":
    print("Pipeline is currently running")

else:
    print("Unknown pipeline status")
```

Output:

```plaintext
Pipeline is currently running
```

Note that this is a simulated pipeline status. In an actual Azure project, you would obtain the status from Azure Data Factory or another orchestration service.

## **10.4 Nested if statements**

A nested `if` means placing one conditional statement inside another conditional statement.

Syntax:

```
if condition_1:

    if condition_2:
        statement_1

    else:
        statement_2

else:
    statement_3
```

### **Example**

```
employee_active = True
salary = 65000

if employee_active:

    if salary >= 50000:
        print("Employee record passed the example checks")

    else:
        print("Salary is below the example threshold")

else:
    print("Employee is inactive")
```

Output:

```plaintext
Employee record passed the example checks
```

### **Real-time Data Engineering example: Data validation**

Suppose you receive an employee record from an API.

Before processing, check:

1.  Is the employee active?

2.  Does the employee have a valid employee ID?

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "active": True
}

if employee["active"]:

    if employee["id"] > 0:
        print("Employee data is valid")

    else:
        print("Invalid Employee ID")

else:
    print("Inactive employee")
```

Output:

```plaintext
Employee data is valid
```

# **11\. Combining Operators with Conditional Statements**

This is where Python starts becoming useful for actual data pipeline development.

### **Example 1: AND with if**

```
source_available = True
record_count = 1000

if source_available and record_count > 0:
    print("Start data ingestion")
else:
    print("Skip data ingestion")
```

### **Example 2: OR with if**

```
file_format = "json"

if file_format == "csv" or file_format == "json":
    print("File format supported")
else:
    print("File format not supported")
```

### **Example 3: NOT with if**

```
data_available = False

if not data_available:
    print("No data available")
else:
    print("Continue processing")
```

### **Example 4: Multiple conditions**

```
source_count = 1000
target_count = 1000
failed_records = 0

if source_count == target_count and failed_records == 0:
    print("Data quality validation passed")
else:
    print("Data quality validation failed")
```

Output:

```plaintext
Data quality validation passed
```

## **12\. Conditional expression (ternary operator)**

Python also supports a compact way to write a simple conditional expression.

Syntax:

```
value_if_true if condition else value_if_false
```

Example:

```
record_count = 1000

status = "SUCCESS" if record_count > 0 else "NO DATA"

print(status)
```

Output:

```plaintext
SUCCESS
```

This is useful for simple decisions, but use normal `if-else` statements when the logic becomes complicated.

# **13\. Understanding Truthy and Falsy Values**

Python evaluates certain values as True or False in conditions.

Common falsy values include:

-   `False`

-   `None`

-   `0`

-   `0.0`

-   `""` (empty string)

-   (empty list)

-   `{}` (empty dictionary)

-   `set()` (empty set)

Most other values are truthy.

Example:

```
employee_names = []

if employee_names:
    print("Employee records available")
else:
    print("Employee list is empty")
```

Output:

```plaintext
Employee list is empty
```

### **Real-time Data Engineering example**

When an API returns an empty list, you may want to skip downstream processing.

```
api_records = []

if api_records:
    print("Process API records")
else:
    print("No records received from API")
```

This is a useful pattern in data ingestion programs.

# **14\. Mini Project – Data Pipeline Validation Using Python**

Day 2 Practical Project

**Project name:** Source and Target Data Validation

**Scenario:**

You are working as an Azure Data Engineer.

Your organization receives employee data from an HR application. The data must be processed and loaded into Azure Data Lake Storage.

Before moving forward, you must verify:

1.  Is the source system available?

2.  Are records available?

3.  Is the file format supported?

4.  Do source and target record counts match?

5.  Are there any failed records?

We will implement this logic using Python operators and conditional statements.

## **Step 1: Create the project directory**

```
mkdir -p ~/azure-data-engineering/day2
cd ~/azure-data-engineering/day2
```

## **Step 2: Create a Python file**

```
nano pipeline_validation.py
```

## **Step 3: Write the program**

```
# Azure Data Engineering
# Source and Target Data Validation

print("DATA PIPELINE VALIDATION")
print("========================")

# Source information
source_available = True
source_count = 1000

# Target information
target_count = 1000

# Data processing information
file_format = "csv"
failed_records = 0

# Supported file formats
supported_formats = ["csv", "json", "parquet"]

print("Source Count:", source_count)
print("Target Count:", target_count)
print("File Format:", file_format)
print("Failed Records:", failed_records)

print("\nVALIDATION RESULTS")
print("==================")

# Check source availability
if not source_available:
    print("FAILED: Source system is unavailable")

# Check whether source records exist
elif source_count == 0:
    print("FAILED: No source records available")

# Check supported file format
elif file_format not in supported_formats:
    print("FAILED: Unsupported file format")

# Compare source and target records
elif source_count != target_count:
    print("FAILED: Source and target counts do not match")

# Check failed records
elif failed_records > 0:
    print("FAILED: Some records failed processing")

else:
    print("SUCCESS: All validation checks passed")

    if source_count == target_count:
        print("Source and target counts matched")

    if failed_records == 0:
        print("No failed records found")

    print("Data pipeline is ready for the next stage")
```

## **Step 4: Execute the program**

```
python3 pipeline_validation.py
```

Expected output:

```plaintext
DATA PIPELINE VALIDATION
========================
Source Count: 1000
Target Count: 1000
File Format: csv
Failed Records: 0

VALIDATION RESULTS
==================
SUCCESS: All validation checks passed
Source and target counts matched
No failed records found
Data pipeline is ready for the next stage
```

## **Step 5: Test different scenarios**

Now change the values in your program.

**Scenario A: Source system unavailable**

```
source_available = False
```

Expected result:

```plaintext
FAILED: Source system is unavailable
```

**Scenario B: No source records**

```
source_available = True
source_count = 0
```

Expected result:

```plaintext
FAILED: No source records available
```

**Scenario C: Unsupported file format**

```
file_format = "xml"
```

Expected result:

```plaintext
FAILED: Unsupported file format
```

**Scenario D: Source and target counts mismatch**

```
source_count = 1000
target_count = 900
```

Expected result:

```plaintext
FAILED: Source and target counts do not match
```

**Scenario E: Failed records found**

```
source_count = 1000
target_count = 1000
failed_records = 10
```

Expected result:

```plaintext
FAILED: Some records failed processing
```

## **Step 6: Understand the real Azure connection**

[Building My First End-to-End Data Engineering Project on Azure | by Harishankar Giri | Medium](https://images.openai.com/static-rsc-4/QAi-3djbEbsLh83l_y7PIIXAnr2RJNizuq48kPab6RI89l9lumn67RKZeMKuvVsgV5mj2G8dF-GaLxAHyRWorqY52X_2xRJXDsWDtjzUelpzop1VO2SDZl5yMDud3md_nkvE6KdzLUweGC945bjBLjUGY8q-ydYr7uTh-rC36lU?purpose=inline)

[medium.com](https://medium.com/%40hsgiri/building-my-first-end-to-end-data-engineering-project-on-azure-olist-e-commerce-case-study-aaeb210398e0?utm_source=chatgpt.com)

In a real Azure Data Engineering project:

| Python variable | Real-world source |
| --- | --- |
| `source_available` | Source connectivity or pipeline status |
| `source_count` | Source database or ingestion metadata |
| `target_count` | Target table or ADLS processing metadata |
| `file_format` | Incoming file metadata |
| `failed_records` | Data quality or processing results |
| `supported_formats` | Pipeline configuration |

Our project simulates these values. In a production environment, Python would retrieve them from databases, files, Azure SDKs or monitoring APIs.

**Important:** Equal source and target counts alone do not prove that data is correct. Production validation should also check keys, duplicates, missing values and business rules.

# **15\. Common Python Errors and Troubleshooting**

| Error | Reason | Solution |
| --- | --- | --- |
| `SyntaxError` | Incorrect syntax | Check operators and colons |
| `IndentationError` | Incorrect indentation | Maintain consistent indentation |
| `NameError` | Variable is not defined | Check the variable name |
| `TypeError` | Incompatible data types | Check types before comparing |
| Unexpected result | Incorrect logical condition | Review `and`, `or` and `not` |

### **Error 1: Incorrect assignment operator**

Incorrect:

```
age == 25
```

This compares values rather than assigning one.

Correct:

```
age = 25
```

### **Error 2: Comparing different data types**

Incorrect:

```
salary = "65000"

if salary > 50000:
    print("High salary")
```

This raises a `TypeError` because a string and integer cannot be ordered this way.

Correct:

```
salary = "65000"

if int(salary) > 50000:
    print("High salary")
```

### **Error 3: Missing colon**

Incorrect:

```
if age > 18
    print("Eligible")
```

Correct:

```
if age > 18:
    print("Eligible")
```

### **Error 4: Incorrect indentation**

Incorrect:

```
if age > 18:
print("Eligible")
```

Correct:

```
if age > 18:
    print("Eligible")
```

Python uses indentation to identify code blocks. This is not optional.

# **16\. Hands-on Practice Exercises**

Complete these exercises without looking at the solutions first.

Day 2 Assignments

### **Exercise 1 – Arithmetic operators**

Create two variables:

```
a = 100
b = 20
```

Perform addition, subtraction, multiplication, division and modulus.

### **Exercise 2 – Comparison operators**

Create:

```
source_count = 1000
target_count = 900
```

Check:

-   Whether both counts are equal.

-   Whether source count is greater than target count.

-   Whether target count is less than source count.

### **Exercise 3 – Logical operators**

Create:

```
source_available = True
record_count = 500
```

Check whether source availability is True AND record count is greater than zero.

### **Exercise 4 – Assignment operators**

Create a variable:

```
total_records = 100
```

Increase the value by 50, decrease by 20 and multiply by 2 using assignment operators.

### **Exercise 5 – Membership operators**

Create a list:

```
supported_formats = ["csv", "json", "parquet"]
```

Check whether `csv` and `xml` exist in the list.

### **Exercise 6 – Identity operators**

Create:

```
data = None
```

Check whether data is None and whether it is not None.

### **Exercise 7 – if-else**

Create a program to check whether source and target record counts match.

### **Exercise 8 – if-elif-else**

Create a program to identify the pipeline status:

-   SUCCESS

-   FAILED

-   RUNNING

-   UNKNOWN

### **Exercise 9 – Nested if**

Create a program that checks:

-   Whether an employee is active.

-   Whether the employee ID is greater than zero.

### **Exercise 10 – Real-time project**

Build a file format validation program that supports CSV, JSON and Parquet files. Print an error for unsupported file formats.

## **Exercise Solutions**

**Exercise 1**

Show solution

**Exercise 2**

Show solution

**Exercise 3**

Show solution

**Exercise 4**

Show solution

**Exercise 5**

Show solution

**Exercise 6**

Show solution

**Exercise 7**

Show solution

**Exercise 8**

Show solution

**Exercise 9**

Show solution

**Exercise 10**

Show solution

# **17\. Day 2 – Python Interview Questions and Answers**

These questions are important for Python Developer and Azure Data Engineer interviews.

**Q1. What are operators in Python?**

Operators are symbols or keywords used to perform operations on values and variables.

**Q2. What are arithmetic operators?**

Arithmetic operators perform calculations such as addition, subtraction, multiplication and division.

**Q3. What is the difference between** `/` **and** `//`**?**

-   `/` performs division and returns a float.

-   `//` performs floor division.

**Q4. What is the modulus operator?**

The `%` operator returns the remainder of a division.

```
print(10 % 3)
```

Output: `1`

**Q5. What are comparison operators?**

They compare two values and return True or False.

Examples: `==`, `!=`, `>`, `<`, `>=`, `<=`.

**Q6. What are logical operators?**

Python provides `and`, `or` and `not` to combine or reverse conditions.

**Q7. What is the difference between AND and OR?**

-   AND requires both conditions to be True.

-   OR requires at least one condition to be True.

**Q8. What are assignment operators?**

They assign or update variable values, such as `=`, `+=`, `-=`, `*=`, `/=`.

**Q9. What is the difference between** `=` **and** `==`**?**

`=` assigns a value; `==` compares two values.

**Q10. What are membership operators?**

`in` and `not in` check whether an element exists in a collection.

**Q11. What are identity operators?**

`is` and `is not` check whether two references point to the same object.

**Q12. What is the difference between** `is` **and** `==`**?**

`==` compares values. `is` compares object identity.

**Q13. What is an if statement?**

An if statement executes a block when a condition is True.

**Q14. What is an if-else statement?**

It executes one block when the condition is True and another when it is False.

**Q15. What is an if-elif-else statement?**

It evaluates multiple conditions in sequence and executes the first matching branch.

**Q16. What is a nested if statement?**

A conditional statement placed inside another conditional statement.

**Q17. What is indentation in Python?**

Indentation defines code blocks. Python commonly uses four spaces for each indentation level.

**Q18. What is the purpose of the break statement?**

`break` immediately terminates a loop. We will practice this on Day 3.

**Q19. How can operators be used in Data Engineering?**

They can compare record counts, validate data, calculate batch sizes, check file formats and determine pipeline status.

**Q20. How do you validate source and target record counts using Python?**

```
source_count = 1000
target_count = 1000

if source_count == target_count:
    print("Validation successful")
else:
    print("Validation failed")
```

# **18\. Day 2 Knowledge Assessment**

Test your understanding with this quiz.

**Day 2 Python Quiz**

10 Questions

Choose one answer for every question.

**1****.** **Which operator returns the remainder?**

/

//

%

\*\*

**2****.** **What is the result of 10 // 3?**

3.33

3

1

4

**3****.** **Which operator checks equality?**

\=

\==

!=

is not

**4****.** **Which logical operator requires both conditions to be True?**

or

not

and

in

**5****.** **Which operator checks whether a value exists in a list?**

is

\==

in

not

**6****.** **Which operator checks object identity?**

\==

is

\=

!=

**7****.** **Which statement supports multiple conditions?**

if

if-else

if-elif-else

print

**8****.** **What happens when an if condition is False and there is no else block?**

Program always stops

The if block is skipped

Python raises an error

It becomes True

**9****.** **Which operator reverses a Boolean value?**

and

or

not

in

**10****.** **Which check is best practice for testing whether a value is None?**

data == False

data is None

data = None

data in None

Submit quiz

# **19\. Day 2 Homework Checklist**

Complete the following practical work on Ubuntu 24.04.

-   Practice all arithmetic operators.

-   Practice comparison operators.

-   Practice logical operators.

-   Practice assignment operators.

-   Practice membership operators.

-   Practice identity operators.

-   Write programs using if statements.

-   Write programs using if-else statements.

-   Practice nested if statements.

-   Complete all 10 exercises.

-   Build the pipeline validation mini-project.

-   Revise all 20 interview questions.

-   Complete the Day 2 quiz.

## **20\. Day 3 Preview**

Next lesson

# **Day 3 – Python Loops**

**Topics we will cover:**

1.  What are loops?

2.  for loop

3.  while loop

4.  range() function

5.  break statement

6.  continue statement

7.  pass statement

8.  Nested loops

9.  Looping through lists and dictionaries

10.  Processing multiple employee records

11.  Batch processing using Python loops

12.  Mini-project: Employee Record Processing

     **Day 3 practical goal**

     Learn to process multiple records automatically instead of writing separate code for every employee or data record.

**My advice:** Spend enough time writing the Day 2 programs yourself. Memorizing operators is not enough. You should be able to look at a business requirement, convert it into a condition and write the corresponding Python code.

When ready, type **Day 3** to continue the course.
