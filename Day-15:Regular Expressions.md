# **Python for Azure Data Engineers – Day 15 of 30**

**Topic:** Python Logging and Debugging – Monitor and Troubleshoot Data Engineering Applications

**Level:** Beginner to Intermediate
**Environment:** Ubuntu 24.04, Python 3, VS Code
**Workspace:** `~/azure-data-engineering/day15`

Today, you will learn how to monitor Python applications, capture errors, maintain execution logs and troubleshoot failures.

Logging is extremely important in real-time Azure Data Engineering projects because data pipelines process large amounts of data, and engineers need to understand what happened during every execution.

## **1\. Day 15 learning objectives**

By the end of today's lesson, you will understand:

1.  What logging is and why it is important.

2.  Python `logging` module.

3.  Different logging levels.

4.  How to create log files.

5.  How to write messages into log files.

6.  How to capture exceptions and tracebacks.

7.  Difference between `print()` and `logging`.

8.  How to debug Python applications.

9.  How to monitor ETL pipeline execution.

10.  Build a practical Python ETL logging project.

## **2\. Create today's workspace**

Open Ubuntu terminal:

```
mkdir -p ~/azure-data-engineering/day15
cd ~/azure-data-engineering/day15
```

Create project directories:

```
mkdir -p input processed logs
```

Create Python file:

```
touch logging_example.py
```

Check Python version:

```
python3 --version
```

Project structure:

```plaintext
day15/
├── input/
├── processed/
├── logs/
└── logging_example.py
```

## **3\. What is logging in Python?**

Logging means recording information about the execution of a Python application.

For example, imagine an Azure Data Engineering pipeline processing employee records.

During execution, the following events may happen:

-   Application started.

-   Employee CSV file found.

-   1,000 employee records read.

-   950 valid records processed.

-   50 invalid records rejected.

-   Output file generated.

-   Pipeline completed successfully.

Instead of displaying all these messages using `print()`, we can save them into a log file.

Example:

```plaintext
2026-12-22 10:00:00 INFO Application started
2026-12-22 10:00:05 INFO Employee CSV file found
2026-12-22 10:00:10 INFO 1000 records read
2026-12-22 10:00:15 WARNING 50 invalid records found
2026-12-22 10:00:20 INFO Pipeline completed
```

This helps engineers troubleshoot application failures.

## **4\. What is the Python logging module?**

Python provides a built-in module called `logging`.

You do not need to install it separately.

Import:

```
import logging

print("Logging module imported successfully")
```

The logging module provides five commonly used severity levels.

## **5\. Understanding logging levels**

| Level | Number | Purpose |
| --- | --- | --- |
| DEBUG | 10 | Detailed debugging information |
| INFO | 20 | Normal application execution |
| WARNING | 30 | Something unexpected happened |
| ERROR | 40 | Application operation failed |
| CRITICAL | 50 | Serious application failure |

### **5.1 DEBUG**

Used to display detailed information during development and troubleshooting.

```
import logging

logging.basicConfig(level=logging.DEBUG)

logging.debug("Checking employee records")
```

### **5.2 INFO**

Used to record normal application events.

```
import logging

logging.basicConfig(level=logging.INFO)

logging.info("Application started successfully")
```

### **5.3 WARNING**

Used when something unexpected happens, but the application can continue.

```
import logging

logging.basicConfig(level=logging.WARNING)

logging.warning("Employee salary value is missing")
```

### **5.4 ERROR**

Used when an operation fails.

```
import logging

logging.basicConfig(level=logging.ERROR)

logging.error("Unable to read employee CSV file")
```

### **5.5 CRITICAL**

Used for serious failures that may prevent the application from operating.

```
import logging

logging.basicConfig(level=logging.CRITICAL)

logging.critical("Database connection failed")
```

## **6\. Configure logging using basicConfig()**

Create:

```
nano basic_logging.py
```

Add:

```
import logging

logging.basicConfig(
    level=logging.DEBUG,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logging.debug("This is a debug message")
logging.info("Application started")
logging.warning("Missing employee records")
logging.error("File processing failed")
logging.critical("Critical application failure")
```

Execute:

```
python3 basic_logging.py
```

Expected output will contain all five messages with timestamps and severity levels.

### **Explanation**

-   `level=logging.DEBUG`: Allows all five levels to be recorded.

-   `asctime`: Displays date and time.

-   `levelname`: Displays severity.

-   `message`: Displays the actual log message.

**Important:** Python's default logging threshold is WARNING. Configure the level explicitly when you want DEBUG and INFO messages.

## **7\. Writing logs into a file**

In production applications, logs are commonly written to files.

Create:

```
nano file_logging.py
```

Code:

```
import logging

logging.basicConfig(
    filename="logs/application.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logging.info("Application started")
logging.info("Reading employee data")
logging.warning("Some employee records are missing")
logging.error("Employee processing failed")

print("Logging completed")
```

Run:

```
python3 file_logging.py
```

Check the log file:

```
cat logs/application.log
```

Example:

```plaintext
2026-12-22 10:15:00 INFO Application started
2026-12-22 10:15:01 INFO Reading employee data
2026-12-22 10:15:02 WARNING Some employee records are missing
2026-12-22 10:15:03 ERROR Employee processing failed
```

## **8\. Difference between print() and logging**

| print() | logging |
| --- | --- |
| Displays messages on screen | Records application events |
| No severity levels | Supports five severity levels |
| No built-in timestamps | Can automatically include timestamps |
| Not designed for production monitoring | Useful for production monitoring |
| Difficult to filter by severity | Supports severity filtering |

Example:

```
import logging

print("Application started")

logging.basicConfig(level=logging.INFO)

logging.info("Application started")
```

**Real-time recommendation:** Use `logging` for production applications instead of depending only on `print()` statements.

## **9\. Logging exceptions using try and except**

Sometimes Python programs fail because of:

-   Missing files.

-   Invalid input data.

-   Database connection problems.

-   Permission issues.

-   Network failures.

We can capture these failures using exception handling and logging.

Create:

```
nano exception_logging.py
```

Code:

```
import logging

logging.basicConfig(
    filename="logs/error.log",
    level=logging.ERROR,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

try:
    with open("unknown_file.txt", "r") as file:
        data = file.read()

except FileNotFoundError:
    logging.error("File not found")

print("Application execution completed")
```

Run:

```
python3 exception_logging.py
```

Check:

```
cat logs/error.log
```

### **9.1 Using logging.exception()**

`logging.exception()` is especially useful inside an exception handler because it records the exception traceback.

```
import logging

logging.basicConfig(
    filename="logs/traceback.log",
    level=logging.ERROR,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

try:
    number = 10 / 0

except ZeroDivisionError:
    logging.exception("Division operation failed")
```

Check:

```
cat logs/traceback.log
```

You will see the error message and traceback information.

## **10\. Logging with different conditions**

Example: Employee salary validation.

```
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(levelname)s - %(message)s"
)

salary = 45000

if salary > 50000:
    logging.info("Employee salary is above 50000")

elif salary == 50000:
    logging.info("Employee salary is exactly 50000")

else:
    logging.warning("Employee salary is below 50000")
```

Expected output:

```plaintext
WARNING - Employee salary is below 50000
```

## **11\. Logging inside Python functions**

In real-time applications, logging is often added inside functions to track individual operations.

```
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

def extract_employee_data():

    logging.info("Starting employee data extraction")

    employees = [
        {"id": 101, "name": "Ravi"},
        {"id": 102, "name": "Kumar"}
    ]

    logging.info("Employee data extracted successfully")

    return employees

def process_employee_data(employees):

    logging.info("Starting employee data processing")

    for employee in employees:
        print(employee)

    logging.info("Employee processing completed")

data = extract_employee_data()

process_employee_data(data)
```

This makes it easier to identify which function failed during execution.

## **12\. Logging with file rotation**

In production, log files can grow very large.

For example:

```plaintext
application.log
application.log.1
application.log.2
application.log.3
```

Python provides `RotatingFileHandler` to manage log-file sizes.

Create:

```
nano rotating_logging.py
```

Code:

```
import logging
from logging.handlers import RotatingFileHandler

logger = logging.getLogger("EmployeePipeline")

logger.setLevel(logging.INFO)

handler = RotatingFileHandler(
    "logs/employee_pipeline.log",
    maxBytes=1024 * 1024,
    backupCount=5
)

formatter = logging.Formatter(
    "%(asctime)s - %(levelname)s - %(message)s"
)

handler.setFormatter(formatter)

logger.addHandler(handler)

for i in range(1000):
    logger.info(f"Processing employee record {i}")

print("Log rotation demonstration completed")
```

Run:

```
python3 rotating_logging.py
```

Explanation:

-   `maxBytes`: Maximum size of the current log file (1 MB).

-   `backupCount`: Number of backup log files to retain.

-   `RotatingFileHandler`: Rotates the file when the configured size is reached.

## **13\. What is debugging in Python?**

Debugging is the process of identifying and fixing problems in a Python program.

Common problems include:

1.  Syntax errors.

2.  Runtime errors.

3.  Logical errors.

4.  Incorrect input data.

5.  Missing variables.

6.  Incorrect file paths.

### **13.1 Syntax error**

Incorrect:

```
if 10 > 5
    print("True")
```

Problem: Missing colon.

Correct:

```
if 10 > 5:
    print("True")
```

### **13.2 Runtime error**

```
number = 10 / 0

print(number)
```

This generates:

```plaintext
ZeroDivisionError
```

### **13.3 Logical error**

```
salary = 50000

if salary < 50000:
    print("High salary")
else:
    print("Low salary")
```

The program executes, but the condition does not match the intended business rule.

Correct:

```
salary = 50000

if salary >= 50000:
    print("High salary")
else:
    print("Low salary")
```

## **14\. Debugging using print statements**

A simple debugging technique is to display variable values.

```
employees = [100, 200, 300]

total = 0

for salary in employees:

    print("Current salary:", salary)

    total = total + salary

    print("Running total:", total)

print("Final total:", total)
```

This helps you understand how variable values change during execution.

For more advanced debugging, Python provides the `pdb` module and VS Code also has a graphical debugger.

## **15\. Debugging using pdb**

`pdb` is Python's built-in debugger.

Create:

```
nano debug_example.py
```

Code:

```
import pdb

def calculate_salary(basic, bonus):

    total = basic + bonus

    pdb.set_trace()

    tax = total * 0.10

    final_salary = total - tax

    return final_salary

salary = calculate_salary(50000, 5000)

print("Final salary:", salary)
```

Run:

```
python3 debug_example.py
```

Execution will pause at `pdb.set_trace()`.

Useful debugger commands:

| Command | Purpose |
| --- | --- |
| `n` | Execute next line |
| `s` | Step into a function |
| `c` | Continue execution |
| `p variable` | Print variable value |
| `l` | Display nearby source code |
| `q` | Quit debugger |

Example:

```plaintext
(Pdb) p total
55000
(Pdb) p tax
*** NameError: name 'tax' is not defined
(Pdb) n
(Pdb) p tax
5500.0
```

## **16\. Practical project – Employee ETL pipeline with logging**

Hands-on project

### **Project objective**

Build a Python ETL program that:

1.  Reads employee information from CSV.

2.  Validates employee records.

3.  Calculates employee salary information.

4.  Saves valid records into a processed CSV file.

5.  Records invalid records.

6.  Generates execution logs.

7.  Handles errors using exception handling.

### **Step 1: Create input CSV**

```
nano input/employees.csv
```

Add:

```csv
employee_id,name,department,salary
101,Ravi,IT,50000
102,Kumar,HR,45000
103,Suresh,Finance,60000
104,Prasad,Operations,55000
105,Anil,IT,-1000
```

### **Step 2: Create the Python script**

```
nano employee_etl.py
```

Add:

```
import csv
import logging
from pathlib import Path

# Project directories
BASE_DIR = Path.cwd()

INPUT_FILE = BASE_DIR / "input" / "employees.csv"

PROCESSED_DIR = BASE_DIR / "processed"

LOG_DIR = BASE_DIR / "logs"

OUTPUT_FILE = PROCESSED_DIR / "valid_employees.csv"

INVALID_FILE = PROCESSED_DIR / "invalid_employees.csv"

# Create directories
PROCESSED_DIR.mkdir(exist_ok=True)
LOG_DIR.mkdir(exist_ok=True)

# Configure logging
logging.basicConfig(
    filename=LOG_DIR / "employee_etl.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

def extract_data():

    logging.info("Starting employee data extraction")

    employees = []

    with open(INPUT_FILE, "r", newline="") as file:

        reader = csv.DictReader(file)

        for row in reader:
            employees.append(row)

    logging.info(
        "Total employee records extracted: %s",
        len(employees)
    )

    return employees

def transform_data(employees):

    logging.info("Starting employee data validation")

    valid_employees = []
    invalid_employees = []

    for employee in employees:

        try:

            salary = float(employee["salary"])

            if salary < 0 or not employee["name"].strip():

                invalid_employees.append(employee)

                logging.warning(
                    "Invalid employee record: %s",
                    employee
                )

                continue

            employee["salary"] = salary

            valid_employees.append(employee)

        except (ValueError, KeyError) as error:

            invalid_employees.append(employee)

            logging.exception(
                "Employee record validation failed: %s",
                error
            )

    logging.info(
        "Valid employee records: %s",
        len(valid_employees)
    )

    logging.info(
        "Invalid employee records: %s",
        len(invalid_employees)
    )

    return valid_employees, invalid_employees

def load_data(valid_employees, invalid_employees):

    logging.info("Starting output file generation")

    fieldnames = [
        "employee_id",
        "name",
        "department",
        "salary"
    ]

    with open(OUTPUT_FILE, "w", newline="") as file:

        writer = csv.DictWriter(
            file,
            fieldnames=fieldnames
        )

        writer.writeheader()

        writer.writerows(valid_employees)

    with open(INVALID_FILE, "w", newline="") as file:

        writer = csv.DictWriter(
            file,
            fieldnames=fieldnames
        )

        writer.writeheader()

        writer.writerows(invalid_employees)

    logging.info("Output files generated successfully")

def main():

    logging.info("========== ETL PIPELINE STARTED ==========")

    try:

        employees = extract_data()

        valid, invalid = transform_data(employees)

        load_data(valid, invalid)

        logging.info("ETL PIPELINE COMPLETED SUCCESSFULLY")

        print("ETL processing completed")
        print("Valid records:", len(valid))
        print("Invalid records:", len(invalid))

    except FileNotFoundError:

        logging.exception("Input CSV file not found")

        print("Input file is missing")

    except PermissionError:

        logging.exception("Permission denied during ETL")

        print("Permission denied")

    except Exception:

        logging.exception("Unexpected ETL failure")

        print("ETL pipeline failed. Check application logs.")

    finally:

        logging.info("========== ETL PIPELINE FINISHED ==========")

if __name__ == "__main__":
    main()
```

### **Step 3: Execute the project**

```
python3 employee_etl.py
```

Expected output:

```plaintext
ETL processing completed
Valid records: 4
Invalid records: 1
```

### **Step 4: Check processed employee records**

```
cat processed/valid_employees.csv
```

Expected:

```csv
employee_id,name,department,salary
101,Ravi,IT,50000.0
102,Kumar,HR,45000.0
103,Suresh,Finance,60000.0
104,Prasad,Operations,55000.0
```

### **Step 5: Check invalid employee records**

```
cat processed/invalid_employees.csv
```

Expected:

```csv
employee_id,name,department,salary
105,Anil,IT,-1000
```

### **Step 6: Check execution logs**

```
cat logs/employee_etl.log
```

You should see messages showing:

-   ETL pipeline started.

-   Employee data extraction started.

-   Five records extracted.

-   Four valid records identified.

-   One invalid record identified.

-   Output files generated.

-   ETL pipeline completed successfully.

## **17\. How logging is used in Azure Data Engineering**

Logging is essential for monitoring data pipelines.

Consider this example:

## **Azure ETL monitoring architecture**

**Source data**

CSV / JSON / API / Database

**Python ETL application**

Extract, transform and load

**Azure Data Lake Storage Gen2**

Store raw and processed data

**Logging and monitoring**

Python logs, Azure Monitor and Log Analytics

**Alerts and troubleshooting**

Identify failed pipelines and investigate errors

In real-time Azure projects:

| Technology | Purpose |
| --- | --- |
| Python logging | Application-level logs |
| Azure Data Factory | Pipeline execution monitoring |
| Azure Monitor | Monitor Azure resources |
| Log Analytics | Query and analyze collected logs |
| Application Insights | Application telemetry and diagnostics |

## **18\. Important interview questions and answers**

**Q1. What is logging in Python?**

Logging is a mechanism for recording application events, execution details and errors.

**Q2. What are the five logging levels?**

DEBUG, INFO, WARNING, ERROR and CRITICAL.

**Q3. What is the default logging level?**

WARNING.

**Q4. What is** `logging.basicConfig()`**?**

It provides basic configuration for the logging system, including the severity level, output file and message format.

**Q5. What is the difference between** `logging.error()` **and** `logging.exception()`**?**

`logging.error()` records an error message. `logging.exception()` also includes exception traceback information when called inside an exception handler.

**Q6. Why is logging important in ETL pipelines?**

It helps monitor extraction, transformation and loading operations, identify failures and troubleshoot data-processing problems.

**Q7. What is debugging?**

Debugging is the process of finding and correcting errors in a program.

**Q8. What is PDB?**

PDB is Python's built-in interactive debugger.

**Q9. What is log rotation?**

Log rotation manages log-file growth by creating backup log files when the current log reaches a configured size or rotation condition.

**Q10. How do you monitor an Azure Data Factory pipeline?**

Use the monitoring features in Azure Data Factory and integrate Azure Monitor and Log Analytics for diagnostics and alerting.

## **19\. Practical exercises**

Complete these exercises yourself.

**Exercise 1:** Create a Python script that writes INFO messages into a log file.

**Exercise 2:** Generate all five logging levels.

**Exercise 3:** Create an error log using `logging.error()`.

**Exercise 4:** Capture `FileNotFoundError` using `logging.exception()`.

**Exercise 5:** Create a function that reads employee data and records the total number of employees.

**Exercise 6:** Create a log file containing the start and end time of an ETL process.

**Exercise 7:** Configure `RotatingFileHandler` with a 2 KB maximum file size.

**Exercise 8:** Debug a Python program using `pdb`.

**Exercise 9:** Create an employee CSV validation script with INFO, WARNING and ERROR messages.

**Exercise 10:** Modify the Day 15 mini-project to record the total execution time.

### **Exercise 10 solution**

Use Python's `time` module:

```
import time
import logging

logging.basicConfig(level=logging.INFO)

start_time = time.time()

logging.info("ETL process started")

# Simulate processing
time.sleep(2)

end_time = time.time()

execution_time = end_time - start_time

logging.info(
    "ETL process completed in %.2f seconds",
    execution_time
)

print("Execution time:", execution_time)
```

## **20\. Day 15 quiz**

**Test your understanding**

0/5 answered

**1****.** **What is the default logging level in Python?**

DEBUG

INFO

WARNING

CRITICAL

**2****.** **Which logging method captures exception traceback information?**

logging.info()

logging.warning()

logging.exception()

logging.debug()

**3****.** **Which module provides RotatingFileHandler?**

os

logging.handlers

shutil

csv

**4****.** **What is debugging?**

Creating files

Finding and fixing program errors

Copying files

Installing Python

**5****.** **Which command continues execution in PDB?**

n

q

c

p

Submit answers

## **21\. Day 15 homework**

Build a Python ETL monitoring application.

Requirements:

1.  Create input, processed and logs directories.

2.  Read employee data from CSV.

3.  Validate employee ID, name and salary.

4.  Record valid and invalid records.

5.  Write valid records into a processed CSV file.

6.  Record invalid records in a separate CSV file.

7.  Log the number of records extracted.

8.  Log the number of valid and invalid records.

9.  Capture exceptions with traceback information.

10.  Record total execution time.

11.  Implement rotating log files.

12.  Test your application with a missing input file.

## **22\. Day 15 completion checklist**

-   Understand Python logging.

-   Understand all five logging levels.

-   Configure logging using `basicConfig()`.

-   Write logs into a file.

-   Handle exceptions with logging.

-   Use `logging.exception()`.

-   Understand debugging.

-   Practice debugging using PDB.

-   Configure rotating log files.

-   Complete the employee ETL logging project.

## **Day 16 preview**

**Topic: Python Object-Oriented Programming (OOP) for Azure Data Engineers**

Tomorrow you will learn:

1.  What is Object-Oriented Programming?

2.  Classes and objects.

3.  Constructors (`__init__`).

4.  Instance variables and class variables.

5.  Methods and attributes.

6.  Inheritance.

7.  Encapsulation.

8.  Polymorphism.

9.  Building reusable Python ETL classes.

10.  Developing an employee data-processing application using OOP.

**Today's key takeaway:** Logging and debugging are essential for production-level Python development. A Data Engineer should be able to identify pipeline failures, understand error messages, maintain execution logs and troubleshoot problems systematically.
