# **Python for Azure Data Engineers – Day 21 of 30**

**Topic: Python Logging, Debugging, Exception Handling and Monitoring**

Intermediate Level

Hands-on Training

**Environment:** Ubuntu 24.04
**Python:** Python 3
**Workspace:** `~/azure-data-engineering/day21`

Welcome to Day 21!

In real-time Azure Data Engineering projects, Python scripts execute ETL jobs, extract records from databases, process files and transfer data to Azure Data Lake Storage.

Sometimes these jobs fail because of network problems, database connection errors, missing files, invalid data or authentication issues.

As a Data Engineer, you must understand:

-   Why did the job fail?

-   When did it fail?

-   Which operation failed?

-   What was the error message?

-   How can you troubleshoot and recover the job?

Today, you will learn Python logging, debugging and exception handling to build reliable ETL applications.

## **1\. Today's learning objectives**

By the end of today's lesson, you will understand:

1.  What logging is and why it is important.

2.  Difference between `print()` and logging.

3.  Python logging module.

4.  Logging levels: DEBUG, INFO, WARNING, ERROR and CRITICAL.

5.  How to write logs into files.

6.  How to create custom log messages.

7.  How to handle exceptions in ETL applications.

8.  How to create custom exceptions.

9.  How to debug Python applications.

10.  How to monitor ETL pipeline execution.

11.  How to build a practical Python ETL monitoring project.

## **2\. What is logging in Python?**

Logging means recording information about the execution of an application.

For example, suppose a Python ETL application executes these operations:

1.  Connect to SQL Server.

2.  Extract employee records.

3.  Transform employee data.

4.  Load data into Azure Data Lake.

5.  Complete the ETL process.

You can record each operation in a log file.

Example:

```plaintext
2026-12-22 09:00:00 INFO Starting ETL process
2026-12-22 09:00:02 INFO Database connection successful
2026-12-22 09:00:05 INFO Employee records extracted
2026-12-22 09:00:08 INFO Data transformation completed
2026-12-22 09:00:12 INFO ETL process completed
```

If an error occurs:

```plaintext
2026-12-22 09:00:12 ERROR Database connection failed
```

This information helps developers and administrators troubleshoot problems.

### **Real-time example**

Imagine an Azure Data Factory pipeline triggers a Python ETL script every morning.

The pipeline fails because the source database is unavailable.

Without logging, you may not know what happened.

With logging, you can identify:

-   Execution start time.

-   Database connection attempt.

-   Connection failure.

-   Exception details.

-   Execution failure status.

**Logging is one of the most important skills for production support and Data Engineering.**

## **3\. Difference between print() and logging**

| print() | logging |
| --- | --- |
| Displays messages on the screen | Records application events |
| Mainly used for simple output | Used for application monitoring |
| No built-in severity levels | Supports multiple severity levels |
| No built-in timestamp | Can automatically include timestamps |
| Not ideal for production monitoring | Commonly used in production applications |

Example using `print()`:

```
print("Application started")
print("Database connected")
print("ETL completed")
```

Example using logging:

```
import logging

logging.basicConfig(level=logging.INFO)

logging.info("Application started")
logging.info("Database connected")
logging.info("ETL completed")
```

## **4\. What is the Python logging module?**

Python provides a built-in module called `logging`.

You do not need to install an external library.

Import it:

```
import logging
```

Check the Python version:

```
python3 --version
```

Create your workspace:

```
cd ~/azure-data-engineering

mkdir -p day21

cd day21
```

Create a Python file:

```
nano logging_demo.py
```

Add:

```
import logging

logging.basicConfig(level=logging.DEBUG)

logging.debug("This is a debug message")
logging.info("This is an information message")
logging.warning("This is a warning message")
logging.error("This is an error message")
logging.critical("This is a critical message")
```

Run:

```
python logging_demo.py
```

Expected output:

```plaintext
DEBUG:root:This is a debug message
INFO:root:This is an information message
WARNING:root:This is a warning message
ERROR:root:This is an error message
CRITICAL:root:This is a critical message
```

## **5\. Understand Python logging levels**

Python provides five commonly used logging levels.

**Logging severity levels**

Lowest to highest severity

DEBUG – 10

Detailed information useful for troubleshooting application behaviour.

Example: Processing employee ID 101.

INFO – 20

Confirms normal application execution.

Example: Database connection successful.

WARNING – 30

Something unexpected happened, but the application can continue.

Example: Employee record has a missing optional field.

ERROR – 40

An operation failed.

Example: Database query failed.

CRITICAL – 50

A severe problem may prevent the application from continuing.

Example: Required configuration or service is unavailable.

### **Logging level behaviour**

If you configure:

```
logging.basicConfig(level=logging.INFO)
```

Python displays:

-   INFO

-   WARNING

-   ERROR

-   CRITICAL

DEBUG messages are not displayed because DEBUG has a lower severity.

## **6\. Configure logging with timestamps**

In production applications, timestamps are important.

Create:

```
nano logging_timestamp.py
```

Python code:

```
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S"
)

logging.info("Python ETL application started")
logging.info("Database connection successful")
logging.warning("Missing optional employee information")
logging.error("File processing failed")
```

Run:

```
python logging_timestamp.py
```

Expected output:

```plaintext
2026-12-22 10:00:00 - INFO - Python ETL application started
2026-12-22 10:00:01 - INFO - Database connection successful
2026-12-22 10:00:02 - WARNING - Missing optional employee information
2026-12-22 10:00:03 - ERROR - File processing failed
```

The timestamps will reflect your actual execution time.

## **7\. Write logs into a file**

In real-time applications, logs are often stored in files rather than only displayed in the terminal.

Create:

```
nano file_logging.py
```

Python code:

```
import logging

logging.basicConfig(
    filename="application.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logging.info("Application started")
logging.info("Reading employee data")
logging.info("Transforming employee records")
logging.info("Writing output file")
logging.info("Application completed")
```

Run:

```
python file_logging.py
```

Check the log file:

```
cat application.log
```

Expected output:

```plaintext
2026-12-22 10:00:00,000 - INFO - Application started
2026-12-22 10:00:01,000 - INFO - Reading employee data
2026-12-22 10:00:02,000 - INFO - Transforming employee records
2026-12-22 10:00:03,000 - INFO - Writing output file
2026-12-22 10:00:04,000 - INFO - Application completed
```

Your actual timestamps will be different.

## **8\. Difference between logging to console and file**

You can configure logging to send messages to both destinations.

Create:

```
nano console_file_logging.py
```

Code:

```
import logging

logger = logging.getLogger("ETLApplication")

logger.setLevel(logging.DEBUG)

formatter = logging.Formatter(
    "%(asctime)s - %(levelname)s - %(message)s"
)

console_handler = logging.StreamHandler()

file_handler = logging.FileHandler(
    "etl_application.log"
)

console_handler.setFormatter(formatter)
file_handler.setFormatter(formatter)

logger.addHandler(console_handler)
logger.addHandler(file_handler)

logger.info("ETL application started")
logger.debug("Reading source configuration")
logger.warning("One record has missing information")
logger.error("Source file not found")
```

Run:

```
python console_file_logging.py
```

You will see messages in the terminal and in `etl_application.log`.

**Important:** When creating more advanced logging applications, avoid adding duplicate handlers repeatedly. Configure your logger once, preferably during application startup.

## **9\. What is exception handling in Python?**

Exception handling means managing runtime errors so that an application can respond properly instead of terminating unexpectedly.

Python provides:

-   `try`

-   `except`

-   `else`

-   `finally`

-   `raise`

### **Basic syntax**

```
try:
    # Risky operation

except Exception:
    # Error handling

else:
    # Runs when no exception occurs

finally:
    # Runs whether an exception occurs or not
```

### **Example**

```
try:
    number = int(input("Enter a number: "))

    result = 100 / number

    print("Result:", result)

except ValueError:
    print("Please enter a valid number")

except ZeroDivisionError:
    print("Cannot divide by zero")

else:
    print("Calculation successful")

finally:
    print("Program execution completed")
```

Run:

```
python exception_demo.py
```

Example input:

```plaintext
Enter a number: 10
Result: 10.0
Calculation successful
Program execution completed
```

If the input is zero, the ZeroDivisionError handler runs instead.

## **10\. Understand try, except, else and finally**

| Keyword | Purpose |
| --- | --- |
| `try` | Executes code that may fail |
| `except` | Handles an exception |
| `else` | Executes if no exception occurred |
| `finally` | Executes whether an exception occurred or not |
| `raise` | Raises an exception explicitly |

### **Example using all four blocks**

```
try:
    file = open("employee.txt", "r")

except FileNotFoundError:
    print("File not found")

else:
    print(file.read())
    file.close()

finally:
    print("File processing completed")
```

For production code, a `with open(...)` statement is usually preferable because it closes the file automatically.

## **11\. Common Python exceptions**

| Exception | Meaning |
| --- | --- |
| `ValueError` | Invalid value |
| `TypeError` | Invalid data type operation |
| `NameError` | Variable not defined |
| `IndexError` | List index does not exist |
| `KeyError` | Dictionary key does not exist |
| `FileNotFoundError` | File not found |
| `ZeroDivisionError` | Division by zero |
| `PermissionError` | Insufficient file permissions |
| `ConnectionError` | Network connection problem |
| `TimeoutError` | Operation timed out |

### **Example: ValueError**

```
try:
    age = int("Python")

except ValueError as error:
    print("Invalid value:", error)
```

### **Example: FileNotFoundError**

```
try:
    with open("missing_file.txt", "r") as file:
        print(file.read())

except FileNotFoundError as error:
    print("File error:", error)
```

### **Example: KeyError**

```
employee = {
    "name": "Ravi",
    "department": "IT"
}

try:
    print(employee["salary"])

except KeyError:
    print("Salary field is missing")
```

## **12\. What is a custom exception?**

A custom exception is an exception created by the developer to handle application-specific errors.

For example, in an employee ETL pipeline, employee salary cannot be negative.

You can create a custom exception to handle this situation.

Create:

```
nano custom_exception.py
```

Python code:

```
class InvalidSalaryError(Exception):
    pass

def validate_salary(salary):

    if salary < 0:
        raise InvalidSalaryError(
            "Salary cannot be negative"
        )

    print("Salary is valid")

try:

    validate_salary(-5000)

except InvalidSalaryError as error:

    print("Validation error:", error)
```

Expected output:

```plaintext
Validation error: Salary cannot be negative
```

### **Why use custom exceptions?**

Custom exceptions help you:

-   Identify business validation failures.

-   Handle specific application problems.

-   Improve debugging.

-   Make error messages meaningful.

-   Build reliable ETL applications.

## **13\. What is debugging in Python?**

Debugging means identifying and fixing errors in a program.

Common Python problems include:

1.  Syntax errors.

2.  Runtime errors.

3.  Logical errors.

4.  Incorrect variable values.

5.  File handling problems.

6.  Database connection problems.

### **Example of a logical error**

Incorrect code:

```
salary = 50000

bonus = 10

total_salary = salary + bonus

print(total_salary)
```

Output:

```plaintext
50010
```

But if bonus is 10%, the correct result should be ₹55,000.

Correct code:

```
salary = 50000

bonus = 10

total_salary = salary + (salary * bonus / 100)

print(total_salary)
```

Output:

```plaintext
55000.0
```

### **Debugging using print()**

```
salary = 50000

print("Salary:", salary)

bonus = 10

print("Bonus percentage:", bonus)

total_salary = salary + (salary * bonus / 100)

print("Total salary:", total_salary)
```

### **Debugging using logging**

```
import logging

logging.basicConfig(level=logging.DEBUG)

salary = 50000

logging.debug("Salary: %s", salary)

bonus = 10

logging.debug("Bonus percentage: %s", bonus)

total_salary = salary + (salary * bonus / 100)

logging.info("Total salary: %s", total_salary)
```

## **14\. Debug Python using pdb**

Python provides a built-in debugger called `pdb`.

It allows you to:

-   Execute code step by step.

-   Inspect variable values.

-   Check program execution.

-   Identify logical errors.

Create:

```
nano debug_demo.py
```

Code:

```
import pdb

salary = 50000

bonus = 10

pdb.set_trace()

total_salary = salary + (salary * bonus / 100)

print("Total salary:", total_salary)
```

Run:

```
python debug_demo.py
```

When execution reaches `pdb.set_trace()`, Python enters debugger mode.

Useful commands:

| Command | Purpose |
| --- | --- |
| `n` | Execute next line |
| `s` | Step into function |
| `c` | Continue execution |
| `p variable` | Print variable value |
| `l` | Show surrounding code |
| `q` | Quit debugger |

Example:

```plaintext
(Pdb) p salary
50000

(Pdb) p bonus
10

(Pdb) n
```

This helps you inspect program execution step by step.

## **15\. What is log rotation?**

When applications run continuously, log files can become very large.

For example:

```plaintext
application.log
application.log.1
application.log.2
application.log.3
```

Log rotation manages log file size by creating backup files and starting new logs.

Python provides `RotatingFileHandler`.

Create:

```
nano log_rotation.py
```

Python code:

```
import logging
from logging.handlers import RotatingFileHandler

logger = logging.getLogger("ETLLogger")

logger.setLevel(logging.INFO)

handler = RotatingFileHandler(
    "etl_rotation.log",
    maxBytes=1024,
    backupCount=3
)

formatter = logging.Formatter(
    "%(asctime)s - %(levelname)s - %(message)s"
)

handler.setFormatter(formatter)

logger.addHandler(handler)

for i in range(1000):

    logger.info(
        "Processing employee record number %s",
        i
    )

print("Log rotation completed")
```

Run:

```
python log_rotation.py
```

Check generated files:

```
ls -lh etl_rotation.log*
```

Here:

-   `maxBytes=1024` limits each log file to approximately 1 KB.

-   `backupCount=3` keeps up to three rotated backup files in addition to the current log.

## **16\. How to monitor ETL pipeline execution**

A typical ETL application has three stages:

1.  Extract

2.  Transform

3.  Load

You should record the status of each stage.

Example:

```
import logging

logging.basicConfig(
    filename="etl_monitor.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

def extract():

    logging.info("Starting extraction")

    data = [
        {"id": 101, "name": "Ravi"},
        {"id": 102, "name": "Kumar"}
    ]

    logging.info(
        "Extracted %s employee records",
        len(data)
    )

    return data

def transform(data):

    logging.info("Starting transformation")

    for employee in data:
        employee["name"] = employee["name"].upper()

    logging.info("Transformation completed")

    return data

def load(data):

    logging.info("Starting load")

    for employee in data:
        print(employee)

    logging.info(
        "Loaded %s employee records",
        len(data)
    )

def main():

    try:

        logging.info("ETL pipeline started")

        data = extract()

        transformed_data = transform(data)

        load(transformed_data)

        logging.info("ETL pipeline completed successfully")

    except Exception:

        logging.exception("ETL pipeline failed")

        raise

if __name__ == "__main__":
    main()
```

Run:

```
python etl_monitor.py
```

Expected terminal output:

```plaintext
{'id': 101, 'name': 'RAVI'}
{'id': 102, 'name': 'KUMAR'}
```

Check logs:

```
cat etl_monitor.log
```

You should see the execution status of each stage.

**Important:** `logging.exception()` should be called inside an exception handler. It records the exception message and traceback.

# **17\. Mini Project – Python ETL Monitoring Framework**

Real-time practical project

Today, you will create a simple ETL monitoring framework.

**Project objective:**

Build a Python application that:

1.  Reads employee records from a CSV file.

2.  Validates employee information.

3.  Transforms employee names.

4.  Generates a processed CSV file.

5.  Records successful and failed operations.

6.  Creates a final execution report.

### **Project architecture**

**employees.csv**

Input employee data

**Python ETL Application**

Extract and transform employee records

**processed.csv**

Output data

**etl.log**

Execution logs

### **Step 1: Create project structure**

```
cd ~/azure-data-engineering/day21

mkdir -p input output logs

touch input/employees.csv

touch etl_monitoring.py
```

Your project structure:

```plaintext
day21/
│
├── input/
│   └── employees.csv
│
├── output/
│
├── logs/
│
└── etl_monitoring.py
```

### **Step 2: Create input CSV file**

```
nano input/employees.csv
```

Add:

```csv
EmployeeID,EmployeeName,Department,Salary
101,Ravi,IT,50000
102,Kumar,HR,45000
103,Suresh,Finance,60000
104,Mahesh,IT,55000
105,Prasad,Operations,40000
```

Save the file.

### **Step 3: Create the ETL monitoring script**

```
nano etl_monitoring.py
```

Add the following code:

```
import csv
import logging
import os
from datetime import datetime

# Create log directory

os.makedirs("logs", exist_ok=True)

os.makedirs("output", exist_ok=True)

# Configure logging

logging.basicConfig(
    filename="logs/etl.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

def extract_data():

    logging.info("Extraction started")

    input_file = "input/employees.csv"

    if not os.path.exists(input_file):

        raise FileNotFoundError(
            "Employee input file not found"
        )

    with open(input_file, "r", newline="") as file:

        reader = csv.DictReader(file)

        data = list(reader)

    logging.info(
        "Extracted %s records",
        len(data)
    )

    return data

def transform_data(data):

    logging.info("Transformation started")

    transformed = []

    for row in data:

        try:

            salary = float(row["Salary"])

            if salary < 0:
                raise ValueError("Negative salary")

            employee = {
                "EmployeeID": int(row["EmployeeID"]),
                "EmployeeName": row["EmployeeName"].strip().upper(),
                "Department": row["Department"].strip().upper(),
                "Salary": salary
            }

            transformed.append(employee)

        except (ValueError, KeyError) as error:

            logging.warning(
                "Skipping invalid record: %s",
                error
            )

    logging.info(
        "Transformed %s records",
        len(transformed)
    )

    return transformed

def load_data(data):

    logging.info("Loading started")

    output_file = "output/processed_employees.csv"

    with open(
        output_file,
        "w",
        newline=""
    ) as file:

        fieldnames = [
            "EmployeeID",
            "EmployeeName",
            "Department",
            "Salary"
        ]

        writer = csv.DictWriter(
            file,
            fieldnames=fieldnames
        )

        writer.writeheader()

        writer.writerows(data)

    logging.info(
        "Loaded %s records into output file",
        len(data)
    )

def main():

    start_time = datetime.now()

    logging.info("ETL pipeline started")

    try:

        data = extract_data()

        transformed_data = transform_data(data)

        load_data(transformed_data)

        end_time = datetime.now()

        duration = (
            end_time - start_time
        ).total_seconds()

        logging.info(
            "ETL pipeline completed successfully"
        )

        logging.info(
            "Total processing time: %s seconds",
            duration
        )

        print("ETL pipeline completed successfully")

        print(
            "Total records processed:",
            len(transformed_data)
        )

        print(
            "Processing time:",
            duration,
            "seconds"
        )

    except Exception:

        logging.exception(
            "ETL pipeline failed"
        )

        print("ETL pipeline failed. Check logs/etl.log")

        raise

if __name__ == "__main__":

    main()
```

### **Step 4: Execute the project**

```
python etl_monitoring.py
```

Expected output:

```plaintext
ETL pipeline completed successfully
Total records processed: 5
Processing time: 0.01 seconds
```

The processing time may differ.

### **Step 5: Verify output file**

```
cat output/processed_employees.csv
```

Expected output:

```csv
EmployeeID,EmployeeName,Department,Salary
101,RAVI,IT,50000.0
102,KUMAR,HR,45000.0
103,SURESH,FINANCE,60000.0
104,MAHESH,IT,55000.0
105,PRASAD,OPERATIONS,40000.0
```

### **Step 6: Check execution logs**

```
cat logs/etl.log
```

Example:

```plaintext
2026-12-22 10:00:00 - INFO - ETL pipeline started
2026-12-22 10:00:00 - INFO - Extraction started
2026-12-22 10:00:00 - INFO - Extracted 5 records
2026-12-22 10:00:00 - INFO - Transformation started
2026-12-22 10:00:00 - INFO - Transformed 5 records
2026-12-22 10:00:00 - INFO - Loading started
2026-12-22 10:00:00 - INFO - Loaded 5 records into output file
2026-12-22 10:00:00 - INFO - ETL pipeline completed successfully
```

### **Step 7: Test exception handling**

Temporarily rename the input file:

```
mv input/employees.csv input/employees_backup.csv
```

Run:

```
python etl_monitoring.py
```

Expected terminal output:

```plaintext
ETL pipeline failed. Check logs/etl.log
```

Check:

```
tail -20 logs/etl.log
```

You should find the `FileNotFoundError` and its traceback.

Restore the file:

```
mv input/employees_backup.csv input/employees.csv
```

Project completed

You have now built a basic Python ETL monitoring framework with extraction, transformation, loading, validation and error logging.

## **18\. How logging is used in Azure Data Engineering**

In a real-time Azure environment, logging is used across multiple services.

| Azure service | Logging / monitoring purpose |
| --- | --- |
| Azure Data Factory | Pipeline execution and activity failures |
| Azure Databricks | Notebook and job execution logs |
| Azure Functions | Function execution logs |
| Azure SQL Database | Database diagnostics and monitoring |
| Azure Monitor | Central monitoring and alerts |
| Log Analytics | Querying collected log data |
| Application Insights | Application performance and diagnostics |

### **Example production architecture**

```plaintext
          Azure Data Factory
                  |
                  v
          Python ETL Pipeline
                  |
           +------+------+
           |             |
           v             v
       ETL Process    Error Handling
           |             |
           +------+------+
                  |
                  v
             Log Files
                  |
                  v
          Azure Monitor
                  |
                  v
          Log Analytics
                  |
                  v
          Alerts / Reports
```

**Important:** A local Python log file does not automatically appear in Azure Monitor. In production, you must configure a suitable integration, such as Application Insights/OpenTelemetry, Azure Monitor Agent or another supported log collection method.

## **19\. Day 21 interview questions and answers**

**Q1. What is logging in Python?**

Logging records application events, execution details, warnings and errors for monitoring and troubleshooting.

**Q2. What is the difference between print() and logging?**

`print()` displays messages, whereas logging supports severity levels, timestamps, handlers and persistent log files.

**Q3. What are the five logging levels?**

DEBUG, INFO, WARNING, ERROR and CRITICAL.

**Q4. What is logging.basicConfig()?**

It provides a simple way to configure the root logger, including log level, format and output destination.

**Q5. What is an exception?**

An exception is an error event that occurs during program execution and interrupts the normal flow.

**Q6. What is the purpose of finally?**

The `finally` block executes whether an exception occurs or not. It is commonly used for cleanup operations.

**Q7. What is a custom exception?**

A custom exception is a developer-defined exception class used to represent application-specific errors.

**Q8. What is debugging?**

Debugging is the process of identifying and correcting errors in an application.

**Q9. What is pdb?**

`pdb` is Python's built-in debugger that allows step-by-step execution and inspection of variables.

**Q10. What is log rotation?**

Log rotation manages log file sizes by creating backup files and starting new log files.

**Q11. What is logging.exception()?**

It logs an ERROR-level message with exception information and traceback. It is normally used inside an `except` block.

**Q12. Why is logging important in ETL pipelines?**

It helps identify extraction, transformation and loading failures, monitor processing and investigate production issues.

**Q13. How do you monitor Azure Data Factory pipelines?**

Use the Azure Data Factory monitoring experience, Azure Monitor and configured diagnostic settings to track execution and failures.

**Q14. What is the difference between an error and a warning?**

A warning indicates an unexpected situation that may not stop processing. An error indicates an operation has failed.

**Q15. How can you prevent sensitive information from appearing in logs?**

Avoid logging passwords, access tokens, connection strings and personal confidential data. Mask sensitive fields and apply appropriate access controls.

## **20\. Practical exercises**

Try the following exercises yourself.

1.  Create a Python logging program using all five logging levels.

2.  Write log messages into `application.log`.

3.  Display logs in both the terminal and a file.

4.  Handle `ValueError` and `ZeroDivisionError`.

5.  Create a custom exception called `InvalidEmployeeIDError`.

6.  Debug a Python program using `pdb`.

7.  Implement log rotation.

8.  Create an ETL script with INFO and ERROR logs.

9.  Simulate a missing input file and investigate the failure.

10.  Add total records processed and execution duration to the log file.

## **21\. Interactive quiz**

**Day 21 knowledge check**

0/5 answered

**1****.** **Which module is used for logging in Python?**

os

logging

sys

csv

**2****.** **Which logging level has the highest severity?**

DEBUG

INFO

WARNING

CRITICAL

**3****.** **Which block executes whether an exception occurs or not?**

try

except

else

finally

**4****.** **Which Python tool provides step-by-step debugging?**

pdb

pip

json

csv

**5****.** **Which handler supports rotating log files based on file size?**

StreamHandler

FileHandler

RotatingFileHandler

NullHandler

Submit answers

## **22\. Day 21 homework**

Complete the following tasks on Ubuntu 24.04.

-   Create `logging_demo.py`.

-   Practise all five logging levels.

-   Create a log file using `FileHandler`.

-   Configure timestamps and logging formats.

-   Practise try, except, else and finally.

-   Create one custom exception.

-   Debug a Python program using `pdb`.

-   Implement log rotation.

-   Build the ETL monitoring framework.

-   Simulate a failure and troubleshoot it using logs.

## **23\. Day 21 completion checklist**

**Your learning progress**

## **0****%**

Understand Python logging

Understand all five logging levels

Write logs into files

Configure console and file handlers

Understand exception handling

Create custom exceptions

Debug using pdb

Implement log rotation

Build the ETL monitoring framework

## **24\. Day 22 – Next topic**

**Python for Azure Data Engineers – Day 22 of 30**

**Topic: Python Automation, Scheduling and Subprocess Management**

Upcoming topics:

1.  What is process automation?

2.  Python `subprocess` module.

3.  Execute Linux commands using Python.

4.  Capture command output and errors.

5.  Execute shell scripts from Python.

6.  Automate file and directory operations.

7.  Schedule Python jobs using Linux cron.

8.  Execute ETL scripts automatically.

9.  Build a Python automation project for Azure Data Engineering.

**Today's key takeaway:** Logging tells you what happened, exception handling helps your application respond to failures, and debugging helps you identify and fix the root cause. These three skills are essential for developing reliable production ETL pipelines.