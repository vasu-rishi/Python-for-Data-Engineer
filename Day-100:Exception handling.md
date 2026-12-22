# **Python for Azure Data Engineers – Day 9 of 30**

**Topic: Python Exception Handling – try, except, else, finally, raise and Custom Exceptions**

Beginner to Intermediate

Hands-on Training

**Environment:** Ubuntu 24.04
**Language:** Python 3
**Workspace:** `~/azure-data-engineering/day9`
**Course:** Python for Azure Data Engineers

## **1\. Today's learning objectives**

By the end of Day 9, you will understand:

1.  What exceptions are and why they occur.

2.  How to use `try` and `except`.

3.  How to handle multiple exceptions.

4.  How to use `else` and `finally`.

5.  How to raise exceptions using `raise`.

6.  How to create custom exceptions.

7.  How to handle errors in CSV, JSON and file processing.

8.  How to log errors in data engineering pipelines.

9.  How to build a robust employee data processing application.

## **2\. What is exception handling?**

Exception handling is a Python mechanism used to handle runtime errors without abruptly stopping the entire program.

For example, consider this program:

```
a = 10
b = 0

result = a / b

print(result)
```

Output:

```plaintext
ZeroDivisionError: division by zero
```

The program stops because Python cannot divide a number by zero.

We can handle this error using `try` and `except`.

```
a = 10
b = 0

try:
    result = a / b
    print(result)

except ZeroDivisionError:
    print("Cannot divide by zero")

print("Program completed")
```

Output:

```plaintext
Cannot divide by zero
Program completed
```

**Real-time Azure Data Engineering example:**

Suppose your Python application reads employee data from ADLS Gen2. If a file is missing or contains invalid JSON, exception handling helps your application record the error and handle the failure appropriately.

## **3\. Common Python exceptions**

| Exception | When it occurs |
| --- | --- |
| `ZeroDivisionError` | Dividing by zero |
| `ValueError` | Invalid value conversion |
| `TypeError` | Incorrect data type operation |
| `NameError` | Undefined variable |
| `IndexError` | Invalid list index |
| `KeyError` | Missing dictionary key |
| `FileNotFoundError` | File does not exist |
| `PermissionError` | Insufficient file permissions |
| `ImportError` | Import operation fails |
| `ModuleNotFoundError` | Module not found |
| `JSONDecodeError` | Invalid JSON format |

Example:

```
# ValueError
age = int("abc")

# IndexError
employees = ["Ravi", "Kiran"]
print(employees[5])

# KeyError
employee = {"name": "Ravi"}
print(employee["salary"])
```

Each example produces a different exception.

## **4\. Understanding try and except**

The `try` block contains code that might generate an exception.

The `except` block handles the exception.

Syntax:

```
try:
    # Risky code

except ExceptionType:
    # Error handling
```

Example:

```
try:
    number = int(input("Enter a number: "))
    print("Number:", number)

except ValueError:
    print("Please enter a valid integer")
```

Sample output:

```plaintext
Enter a number: abc
Please enter a valid integer
```

Try entering `100` and then `abc` to understand the difference.

## **5\. Handling multiple exceptions**

A program can generate different types of exceptions.

Example:

```
try:
    a = int(input("Enter first number: "))
    b = int(input("Enter second number: "))

    result = a / b

    print("Result:", result)

except ValueError:
    print("Please enter numeric values")

except ZeroDivisionError:
    print("Second number cannot be zero")
```

Sample outputs:

```plaintext
Enter first number: abc
Please enter numeric values
```

Or:

```plaintext
Enter first number: 10
Enter second number: 0
Second number cannot be zero
```

**Important:** Use specific exception types wherever possible. Avoid catching every error with a broad `except Exception` unless you have a clear reason.

## **6\. Using else with exception handling**

The `else` block executes only when the `try` block completes successfully.

Syntax:

```
try:
    # Code

except:
    # Error handling

else:
    # Executes if no exception occurs
```

Example:

```
try:
    number = int(input("Enter a number: "))

except ValueError:
    print("Invalid number")

else:
    print("Successfully converted:", number)
```

Output for valid input:

```plaintext
Enter a number: 50
Successfully converted: 50
```

Output for invalid input:

```plaintext
Enter a number: abc
Invalid number
```

## **7\. Using finally**

The `finally` block executes whether an exception occurs or not.

It is commonly used for cleanup operations.

Example:

```
try:
    file = open("employee.txt", "r")
    print(file.read())

except FileNotFoundError:
    print("File not found")

finally:
    print("File processing completed")
```

Output:

```plaintext
File not found
File processing completed
```

**Real-time usage:**

-   Closing database connections.

-   Releasing resources.

-   Cleaning temporary files.

-   Recording pipeline completion or failure.

For file operations, Python's `with open(...)` is generally preferred because it closes the file automatically.

## **8\. Understanding the complete try-except-else-finally structure**

```
try:
    number = int(input("Enter a number: "))

except ValueError:
    print("Invalid input")

else:
    print("Valid number:", number)

finally:
    print("Execution completed")
```

Execution order:

**try**

Execute the main operation

**Success**

`else` executes

**Exception**

`except` executes

**finally**

Executes in either case

## **9\. Using raise keyword**

The `raise` keyword allows us to generate an exception manually.

Example:

```
age = 15

if age < 18:
    raise ValueError("Age must be 18 or above")

print("Eligible")
```

Output:

```plaintext
ValueError: Age must be 18 or above
```

Another example using employee salary:

```
salary = -5000

if salary < 0:
    raise ValueError("Salary cannot be negative")

print("Salary:", salary)
```

**Azure Data Engineering use case:** You can use `raise` when an input record does not meet your business validation rules.

## **10\. Custom exceptions**

Python allows us to create our own exception classes.

This is useful when developing large data pipelines.

Example:

```
class InvalidSalaryError(Exception):
    pass

salary = -1000

try:
    if salary < 0:
        raise InvalidSalaryError("Salary cannot be negative")

except InvalidSalaryError as error:
    print("Validation Error:", error)
```

Output:

```plaintext
Validation Error: Salary cannot be negative
```

Another example:

```
class InvalidEmployeeError(Exception):
    pass

def validate_employee(name, salary):

    if not name:
        raise InvalidEmployeeError("Employee name is missing")

    if salary < 0:
        raise InvalidEmployeeError("Invalid employee salary")

    return True

try:
    validate_employee("Ravi", -5000)

except InvalidEmployeeError as error:
    print(error)
```

Output:

```plaintext
Invalid employee salary
```

## **11\. Exception handling with files**

In data engineering, file processing is a common operation.

Sometimes the expected file may not exist.

Example:

```
try:
    with open("employees.txt", "r") as file:
        data = file.read()

    print(data)

except FileNotFoundError:
    print("Employee file does not exist")

except PermissionError:
    print("Permission denied")
```

This is useful when processing files from:

-   Azure Data Lake Storage Gen2.

-   Azure Blob Storage.

-   Local staging folders.

-   Data pipeline input directories.

## **12\. Exception handling with JSON**

Suppose you receive employee data from an API or a JSON file.

Valid JSON:

```
{
    "id": 101,
    "name": "Ravi",
    "salary": 50000
}
```

Invalid JSON:

```
{
    "id": 101,
    "name": "Ravi",
    "salary": 50000
```

Python example:

```
import json

json_data = '{"id": 101, "name": "Ravi"}'

try:
    employee = json.loads(json_data)

    print("Employee Name:", employee["name"])

except json.JSONDecodeError:
    print("Invalid JSON format")

except KeyError:
    print("Required employee field is missing")
```

Output:

```plaintext
Employee Name: Ravi
```

If the JSON is malformed, the `JSONDecodeError` handler runs.

## **13\. Exception handling with CSV data**

CSV files may contain missing or invalid values.

Example:

```
import csv

try:
    with open("employees.csv", "r") as file:

        reader = csv.DictReader(file)

        for row in reader:

            try:
                salary = int(row["salary"])
                print(row["name"], salary)

            except (ValueError, KeyError) as error:
                print("Invalid employee record:", error)

except FileNotFoundError:
    print("CSV file not found")
```

Notice that the inner `try` handles individual bad records, while the outer `try` handles file-level errors.

This allows the pipeline to continue processing other records when one record is invalid.

## **14\. Exception handling with logging**

In production data pipelines, printing errors is not enough.

We should use Python's `logging` module.

Example:

```
import logging

logging.basicConfig(
    filename="pipeline.log",
    level=logging.ERROR,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

try:
    number = int("abc")

except ValueError:
    logging.exception("Invalid number conversion")
```

Check the log:

```
cat pipeline.log
```

Example log:

```plaintext
2026-12-22 11:00:00 - ERROR - Invalid number conversion
Traceback (most recent call last):
...
ValueError: invalid literal for int()
```

`logging.exception()` should be called inside an exception handler. It records the traceback as well as the message.

## **15\. Exception handling with API requests**

Azure Data Engineering applications frequently retrieve data from APIs.

Install the requests package:

```
python3 -m venv venv
source venv/bin/activate
python -m pip install requests
```

Example:

```
import requests

url = "https://api.example.com/employees"

try:
    response = requests.get(url, timeout=10)

    response.raise_for_status()

    employees = response.json()

    print(employees)

except requests.exceptions.Timeout:
    print("API request timed out")

except requests.exceptions.HTTPError as error:
    print("HTTP error:", error)

except requests.exceptions.RequestException as error:
    print("API request failed:", error)

except ValueError:
    print("API returned invalid JSON")
```

Note: `api.example.com` is a placeholder URL, not a real employee API.

**Production considerations:**

-   Configure connection and read timeouts.

-   Check HTTP status codes.

-   Log failed requests.

-   Use controlled retry policies for temporary failures.

-   Avoid retrying permanent errors such as invalid credentials or malformed requests indefinitely.

## **16\. Mini Project – Employee Data Validation Pipeline**

Hands-on Project

**Project objective:** Build a Python application that reads employee JSON records, validates them, processes valid records and separates invalid records.

### **Step 1: Create the project directory**

```
mkdir -p ~/azure-data-engineering/day9
cd ~/azure-data-engineering/day9
```

Create the files:

```
touch main.py
touch employees.json
touch pipeline.log
```

### **Step 2: Add sample employee data**

Open the file:

```
nano employees.json
```

Add:

```
[
    {
        "id": 101,
        "name": "Ravi",
        "salary": 50000
    },
    {
        "id": 102,
        "name": "Kiran",
        "salary": 65000
    },
    {
        "id": 103,
        "name": "Suresh",
        "salary": -1000
    },
    {
        "id": 104,
        "name": "Priya",
        "salary": 70000
    },
    {
        "id": 105,
        "name": "",
        "salary": 45000
    }
]
```

Save the file.

### **Step 3: Create the Python application**

Open:

```
nano main.py
```

Add the following code:

```
import json
import logging

logging.basicConfig(
    filename="pipeline.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

class InvalidEmployeeError(Exception):
    pass

def validate_employee(employee):

    if not isinstance(employee, dict):
        raise InvalidEmployeeError("Employee record must be a dictionary")

    if not employee.get("id"):
        raise InvalidEmployeeError("Employee ID is missing")

    if not employee.get("name"):
        raise InvalidEmployeeError("Employee name is missing")

    if "salary" not in employee:
        raise InvalidEmployeeError("Employee salary is missing")

    try:
        salary = float(employee["salary"])
    except (ValueError, TypeError) as error:
        raise InvalidEmployeeError("Salary must be numeric") from error

    if salary < 0:
        raise InvalidEmployeeError("Salary cannot be negative")

    return True

def main():

    valid_records = []
    rejected_records = []

    try:

        with open("employees.json", "r") as file:
            employees = json.load(file)

        for employee in employees:

            try:

                validate_employee(employee)

                valid_records.append(employee)

            except InvalidEmployeeError as error:

                logging.error(
                    "Rejected employee %s: %s",
                    employee.get("id", "UNKNOWN")
                    if isinstance(employee, dict) else "UNKNOWN",
                    error
                )

                rejected_records.append({
                    "employee": employee,
                    "error": str(error)
                })

        with open("valid_employees.json", "w") as file:
            json.dump(valid_records, file, indent=4)

        with open("rejected_employees.json", "w") as file:
            json.dump(rejected_records, file, indent=4)

        logging.info("Employee processing completed")

        print("Total records:", len(employees))
        print("Valid records:", len(valid_records))
        print("Rejected records:", len(rejected_records))

    except FileNotFoundError:

        logging.exception("Employee input file not found")
        print("Employee file not found")

    except json.JSONDecodeError:

        logging.exception("Invalid JSON file")
        print("Invalid JSON format")

    except OSError:

        logging.exception("File processing error")
        print("File processing failed")

if __name__ == "__main__":
    main()
```

### **Step 4: Execute the application**

```
python3 main.py
```

Expected output:

```plaintext
Total records: 5
Valid records: 3
Rejected records: 2
```

### **Step 5: Check generated files**

```
ls -l
```

You should see:

```plaintext
employees.json
main.py
pipeline.log
valid_employees.json
rejected_employees.json
```

### **Step 6: Check valid employee records**

```
cat valid_employees.json
```

Expected valid employees:

-   Ravi – ₹50,000

-   Kiran – ₹65,000

-   Priya – ₹70,000

### **Step 7: Check rejected employee records**

```
cat rejected_employees.json
```

Rejected records:

-   Suresh – negative salary.

-   Employee 105 – missing employee name.

### **Step 8: Check application logs**

```
cat pipeline.log
```

You should see the validation errors and successful processing message.

### **Project architecture**

**Input: employees.json**

**Python JSON ingestion**

**Exception handling and validation**

**Valid records**

`valid_employees.json`

**Rejected records**

`rejected_employees.json`

**pipeline.log**

Processing and error tracking

**Real-time Azure implementation:** In a production pipeline, the input could come from ADLS Gen2, valid records could be written to a curated ADLS folder, and rejected records could be stored in a separate quarantine folder. Azure Data Factory could orchestrate the processing.

## **17\. Hands-on exercises**

Try these exercises yourself before looking at the solutions.

**Exercise 1:** Write a program to handle division by zero.

**Exercise 2:** Convert user input into an integer and handle invalid input.

**Exercise 3:** Read a file and handle `FileNotFoundError`.

**Exercise 4:** Create a program to handle missing dictionary keys.

**Exercise 5:** Use `try`, `except`, `else` and `finally` in one program.

**Exercise 6:** Create a custom exception for negative employee salary.

**Exercise 7:** Read JSON data and handle invalid JSON.

**Exercise 8:** Read a CSV file and handle invalid salary values.

**Exercise 9:** Write a program that validates employee name and salary.

**Exercise 10:** Write errors into a log file using Python logging.

### **Solutions**

**Exercise 1**

```
try:
    print(10 / 0)

except ZeroDivisionError:
    print("Cannot divide by zero")
```

**Exercise 2**

```
try:
    number = int(input("Enter number: "))
    print(number)

except ValueError:
    print("Invalid integer")
```

**Exercise 3**

```
try:
    with open("data.txt", "r") as file:
        print(file.read())

except FileNotFoundError:
    print("File not found")
```

**Exercise 4**

```
employee = {"name": "Ravi"}

try:
    print(employee["salary"])

except KeyError:
    print("Salary key is missing")
```

**Exercise 5**

```
try:
    number = int(input("Enter number: "))

except ValueError:
    print("Invalid input")

else:
    print("Success:", number)

finally:
    print("Program completed")
```

**Exercise 6**

```
class InvalidSalaryError(Exception):
    pass

try:
    salary = -1000

    if salary < 0:
        raise InvalidSalaryError("Negative salary")

except InvalidSalaryError as error:
    print(error)
```

## **18\. Python exception handling – Interview questions and answers**

**1\. What is an exception in Python?**

An exception is an error that occurs during program execution and interrupts the normal flow.

**2\. What is exception handling?**

It is a mechanism for detecting and handling runtime errors using `try`, `except` and related keywords.

**3\. What is the purpose of try?**

It contains code that may generate an exception.

**4\. What is the purpose of except?**

It handles an exception raised inside the associated `try` block.

**5\. What is the difference between syntax errors and exceptions?**

Syntax errors occur when Python code violates language syntax. Exceptions occur during execution.

**6\. What is ZeroDivisionError?**

It occurs when a number is divided by zero.

**7\. What is ValueError?**

It occurs when an operation receives a value of the correct general type but an invalid value, such as `int("abc")`.

**8\. What is the purpose of finally?**

It executes whether the `try` block succeeds or raises an exception.

**9\. What is the purpose of else?**

It executes when the associated `try` block finishes without an exception.

**10\. What is the raise keyword?**

It is used to explicitly raise an exception.

**11\. What is a custom exception?**

A user-defined exception class, usually created by inheriting from `Exception`.

**12\. What is the difference between except and finally?**

`except` handles errors; `finally` is used for cleanup code that should run regardless of success or failure.

**13\. What is FileNotFoundError?**

It occurs when Python attempts to access a file that does not exist at the specified location.

**14\. What is KeyError?**

It occurs when a dictionary is accessed using a key that is not present.

**15\. Why should we avoid bare except?**

It can catch unexpected exceptions, including exceptions that should not be silently swallowed. Specific exception handling is easier to debug.

**16\. How do you log exceptions?**

Use Python's logging module and `logging.exception()` inside an exception handler.

**17\. How do you handle invalid JSON?**

Catch `json.JSONDecodeError` around JSON parsing operations.

**18\. How do you handle API timeout errors?**

Use a request timeout and catch the relevant timeout exception.

**19\. Why is exception handling important in data engineering?**

It helps pipelines handle invalid data, missing files, API failures and processing errors in a controlled way.

**20\. How do you separate valid and invalid records?**

Validate each record, process valid records, and send rejected records to a separate output or quarantine location.

## **19\. Day 9 knowledge test**

**Day 9 quiz**

0/8 answered

**1****.** **Which keyword is used to handle exceptions?**

try

except

for

while

**2****.** **Which exception occurs when dividing by zero?**

ValueError

TypeError

ZeroDivisionError

KeyError

**3****.** **Which block executes whether an exception occurs or not?**

else

finally

raise

import

**4****.** **Which keyword manually raises an exception?**

throw

error

raise

except

**5****.** **Which exception occurs when a file is missing?**

KeyError

FileNotFoundError

IndexError

NameError

**6****.** **Which exception handles malformed JSON?**

JSONDecodeError

ValueError only

ImportError

OSError

**7****.** **When does else execute in try-except?**

Always

Only when try succeeds

Only when try fails

Never

**8****.** **How do you define a custom exception?**

Inherit from Exception

Inherit from list

Use print()

Use import

Submit answers

## **20\. Day 9 homework**

Complete these practical tasks on Ubuntu 24.04:

1.  Create a Python program that reads employee records from JSON.

2.  Handle missing files using `FileNotFoundError`.

3.  Handle invalid JSON using `JSONDecodeError`.

4.  Validate employee ID, name and salary.

5.  Create a custom exception named `InvalidEmployeeError`.

6.  Store valid records in `valid_employees.json`.

7.  Store rejected records in `rejected_employees.json`.

8.  Record all processing errors in `pipeline.log`.

## **21\. Day 9 revision**

| Concept | Important keyword |
| --- | --- |
| Exception handling | `try` |
| Error handling | `except` |
| Successful execution | `else` |
| Cleanup | `finally` |
| Manually generate exception | `raise` |
| Custom exception | `class` |
| Error logging | `logging` |
| JSON parsing errors | `JSONDecodeError` |

## **22\. Day 10 preview**

**Topic: Python File Handling – Read, Write, Append, Create and Process Files**

Tomorrow's lesson will cover:

1.  File handling fundamentals.

2.  Opening and closing files.

3.  Reading text files.

4.  Writing and appending data.

5.  Working with CSV files.

6.  Working with JSON files.

7.  File and directory management.

8.  Processing employee data files.

9.  Building a practical file-processing pipeline.

**Today's recommendation:** Complete the employee validation mini-project and run it with both valid and invalid input data. Exception handling is an important foundation for building reliable Azure Data Engineering pipelines.
