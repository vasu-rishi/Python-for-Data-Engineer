# **Python for Azure Data Engineers – Day 10 of 30**

**Topic: Python File Handling – Read, Write, Append, Create and Process Files**

Beginner to Intermediate

Practical Training

**Environment:** Ubuntu 24.04
**Language:** Python 3
**Workspace:** `~/azure-data-engineering/day10`
**Course:** Python for Azure Data Engineers

## **1\. Today's learning objectives**

By the end of Day 10, you will understand:

1.  What file handling is and why it is important.

2.  How to create files using Python.

3.  How to read files.

4.  How to write and append data.

5.  Difference between file modes.

6.  How to work with CSV files.

7.  How to work with JSON files.

8.  How to check whether files and directories exist.

9.  How to process multiple files using Python.

10.  How file handling is used in Azure Data Engineering projects.

## **2\. What is file handling in Python?**

File handling means creating, reading, writing, updating and deleting files using Python programs.

In real-time data engineering, files are commonly used to exchange and process data.

Examples:

-   Employee data in CSV format.

-   Customer information in JSON format.

-   Sales transactions in text files.

-   Application logs.

-   Data exported from databases.

-   Files received from APIs.

-   Data stored in Azure Data Lake Storage Gen2.

A typical data engineering workflow:

**Source data**

CSV / JSON / TXT

**Python file processing**

Read, validate and transform

**Processed data**

Clean CSV / JSON / Parquet

**Azure Data Lake Storage Gen2**

## **3\. Create your Day 10 workspace**

Open Ubuntu terminal.

```
mkdir -p ~/azure-data-engineering/day10
cd ~/azure-data-engineering/day10
```

Check your current directory:

```
pwd
```

Expected output:

```plaintext
/home/yourusername/azure-data-engineering/day10
```

Create sample files:

```
touch employee.txt
touch employee.csv
touch employee.json
```

Check files:

```
ls -l
```

## **4\. Python open() function**

Python uses the built-in `open()` function to work with files.

Syntax:

```
file = open("filename", "mode")
```

Example:

```
file = open("employee.txt", "r")
```

Here:

-   `employee.txt` is the filename.

-   `r` is the reading mode.

### **Important file modes**

| Mode | Description |
| --- | --- |
| `r` | Read an existing file |
| `w` | Write; creates or overwrites a file |
| `a` | Append data to an existing file or create it |
| `x` | Create a new file; fails if it already exists |
| `r+` | Read and write an existing file |
| `w+` | Read and write; overwrites existing content |
| `a+` | Read and append |
| `rb` | Read binary data |
| `wb` | Write binary data |

**Important:** Using `w` deletes the previous contents of an existing file. Be careful when using it in production.

## **5\. Creating a file using Python**

Example:

```
file = open("employee.txt", "w")

file.write("Welcome to Python File Handling")

file.close()

print("File created successfully")
```

Run:

```
python3 main.py
```

You can verify the file:

```
cat employee.txt
```

Output:

```plaintext
Welcome to Python File Handling
```

### **Alternative: Using context manager**

Recommended approach:

```
with open("employee.txt", "w") as file:
    file.write("Welcome to Azure Data Engineering")

print("File created successfully")
```

Why use `with`?

-   Automatically closes the file.

-   Reduces resource leaks.

-   Makes code easier to maintain.

-   Recommended for production applications.

## **6\. Writing data into a file**

Example:

```
with open("employee.txt", "w") as file:

    file.write("Employee ID: 101\n")
    file.write("Employee Name: Ravi\n")
    file.write("Salary: 50000\n")

print("Employee data written successfully")
```

Check the contents:

```
cat employee.txt
```

Output:

```plaintext
Employee ID: 101
Employee Name: Ravi
Salary: 50000
```

The `\n` character adds a new line.

## **7\. Reading a file using Python**

Example:

```
with open("employee.txt", "r") as file:

    data = file.read()

    print(data)
```

Output:

```plaintext
Employee ID: 101
Employee Name: Ravi
Salary: 50000
```

### **Different ways to read files**

**Method 1: read()**

Reads the entire file as one string.

```
with open("employee.txt", "r") as file:
    data = file.read()

print(data)
```

**Method 2: readline()**

Reads one line at a time.

```
with open("employee.txt", "r") as file:

    line = file.readline()

    print(line)
```

**Method 3: readlines()**

Returns all lines as a list.

```
with open("employee.txt", "r") as file:

    lines = file.readlines()

    print(lines)
```

Example output:

```plaintext
[
'Employee ID: 101\n',
'Employee Name: Ravi\n',
'Salary: 50000\n'
]
```

**Method 4: Using a for loop**

Useful for processing large files line by line.

```
with open("employee.txt", "r") as file:

    for line in file:
        print(line.strip())
```

`strip()` removes leading and trailing whitespace, including newline characters.

## **8\. Appending data to a file**

Append mode adds new data without removing the existing contents.

Example:

```
with open("employee.txt", "a") as file:

    file.write("Department: IT\n")
    file.write("Location: Hyderabad\n")

print("Data appended successfully")
```

Check:

```
cat employee.txt
```

Previous data remains, and new data is added at the end.

**Real-time usage:** Appending application logs, processing status and audit records.

## **9\. Difference between write and append**

| Feature | Write (`w`) | Append (`a`) |
| --- | --- | --- |
| Creates a file | Yes | Yes |
| Overwrites existing data | Yes | No |
| Adds data at the end | No | Yes |
| Preserves previous content | No | Yes |

Example:

```
# Write mode
with open("test.txt", "w") as file:
    file.write("First record\n")

# Append mode
with open("test.txt", "a") as file:
    file.write("Second record\n")
```

Output:

```plaintext
First record
Second record
```

## **10\. File pointer and seek()**

Python maintains a file position called a file pointer.

You can inspect and change the position using `tell()` and `seek()`.

Example:

```
with open("employee.txt", "r") as file:

    print("Position:", file.tell())

    data = file.read(10)

    print(data)

    print("Position:", file.tell())

    file.seek(0)

    print("After seek:", file.tell())
```

Explanation:

-   `tell()` returns the current position.

-   `seek(0)` moves the position to the beginning.

This is useful when you need to read a file again.

## **11\. Working with CSV files**

CSV means Comma-Separated Values.

Example:

```plaintext
id,name,department,salary
101,Ravi,IT,50000
102,Kiran,HR,65000
103,Priya,Finance,70000
```

CSV files are frequently used in data engineering to exchange data between applications and systems.

### **Step 1: Create employee.csv**

```
nano employee.csv
```

Add:

```csv
id,name,department,salary
101,Ravi,IT,50000
102,Kiran,HR,65000
103,Priya,Finance,70000
104,Suresh,IT,55000
```

Save the file.

### **Step 2: Read CSV using Python**

```
import csv

with open("employee.csv", "r", newline="", encoding="utf-8") as file:

    reader = csv.reader(file)

    for row in reader:
        print(row)
```

Output:

```plaintext
['id', 'name', 'department', 'salary']
['101', 'Ravi', 'IT', '50000']
['102', 'Kiran', 'HR', '65000']
['103', 'Priya', 'Finance', '70000']
['104', 'Suresh', 'IT', '55000']
```

### **Step 3: Read CSV using DictReader**

`DictReader` reads each row as a dictionary using the column names as keys.

```
import csv

with open("employee.csv", "r", newline="", encoding="utf-8") as file:

    reader = csv.DictReader(file)

    for employee in reader:

        print("ID:", employee["id"])
        print("Name:", employee["name"])
        print("Salary:", employee["salary"])
```

### **Step 4: Write CSV using DictWriter**

```
import csv

employees = [
    {"id": 101, "name": "Ravi", "salary": 50000},
    {"id": 102, "name": "Kiran", "salary": 65000},
    {"id": 103, "name": "Priya", "salary": 70000}
]

with open("output.csv", "w", newline="", encoding="utf-8") as file:

    fieldnames = ["id", "name", "salary"]

    writer = csv.DictWriter(file, fieldnames=fieldnames)

    writer.writeheader()

    writer.writerows(employees)

print("CSV file created successfully")
```

Verify:

```
cat output.csv
```

## **12\. Working with JSON files**

JSON means JavaScript Object Notation.

JSON is widely used for:

-   API responses.

-   Employee records.

-   Application configuration.

-   Data exchange between services.

-   Azure data ingestion.

Example JSON:

```
{
    "id": 101,
    "name": "Ravi",
    "department": "IT",
    "salary": 50000
}
```

### **Step 1: Create employee.json**

```
nano employee.json
```

Add:

```
{
    "id": 101,
    "name": "Ravi",
    "department": "IT",
    "salary": 50000
}
```

### **Step 2: Read JSON using Python**

```
import json

with open("employee.json", "r", encoding="utf-8") as file:

    employee = json.load(file)

print(employee)

print("Employee Name:", employee["name"])
print("Salary:", employee["salary"])
```

Output:

```plaintext
{'id': 101, 'name': 'Ravi', 'department': 'IT', 'salary': 50000}
Employee Name: Ravi
Salary: 50000
```

### **Step 3: Write JSON data**

```
import json

employee = {
    "id": 102,
    "name": "Kiran",
    "department": "HR",
    "salary": 65000
}

with open("employee_output.json", "w", encoding="utf-8") as file:

    json.dump(employee, file, indent=4)

print("JSON file created successfully")
```

### **Step 4: Convert Python dictionary into JSON string**

```
import json

employee = {
    "name": "Ravi",
    "salary": 50000
}

json_data = json.dumps(employee, indent=4)

print(json_data)
```

Difference:

| Function | Purpose |
| --- | --- |
| `json.load()` | Read JSON from a file |
| `json.loads()` | Convert JSON string into Python object |
| `json.dump()` | Write Python object into a JSON file |
| `json.dumps()` | Convert Python object into JSON string |

## **13\. File and directory operations using os**

The `os` module helps Python interact with the operating system.

Example:

```
import os

print("Current directory:", os.getcwd())

print("Files:", os.listdir("."))

print("File exists:", os.path.exists("employee.csv"))

print("Is file:", os.path.isfile("employee.csv"))

print("Is directory:", os.path.isdir("."))
```

### **Create a directory**

```
import os

os.makedirs("data/input", exist_ok=True)

print("Directory created")
```

### **Rename a file**

```
import os

os.rename("employee.txt", "employee_backup.txt")
```

### **Delete a file**

```
import os

if os.path.exists("employee_backup.txt"):
    os.remove("employee_backup.txt")
    print("File deleted")
```

**Warning:** `os.remove()` permanently removes the specified file. Check the path before deleting anything.

## **14\. Exception handling with file operations**

File processing can fail for many reasons:

-   File not found.

-   Permission denied.

-   Invalid JSON.

-   Incorrect file path.

-   Storage unavailable.

Example:

```
import json

try:

    with open("employee.json", "r", encoding="utf-8") as file:
        employee = json.load(file)

    print(employee)

except FileNotFoundError:
    print("Employee file not found")

except json.JSONDecodeError:
    print("Invalid JSON format")

except PermissionError:
    print("Permission denied")

except OSError as error:
    print("File operation failed:", error)
```

For production systems, log the exception with its traceback instead of only printing it.

## **15\. Processing multiple files using Python**

In real-time data engineering, you may receive hundreds or thousands of files.

Python can process multiple files using `glob`.

Example:

```
import glob

files = glob.glob("*.csv")

for filename in files:

    print("Processing:", filename)
```

This lists all CSV files in the current directory.

### **Read multiple CSV files**

```
import csv
import glob

for filename in glob.glob("*.csv"):

    print("Reading file:", filename)

    with open(filename, "r", newline="", encoding="utf-8") as file:

        reader = csv.DictReader(file)

        for row in reader:
            print(row)
```

**Azure use case:** Process all daily employee CSV files downloaded into a staging directory before uploading the cleaned data to ADLS Gen2.

## **16\. File handling with pathlib**

`pathlib` is a modern and convenient way to work with file paths.

Example:

```
from pathlib import Path

file_path = Path("employee.csv")

print("Exists:", file_path.exists())

print("File name:", file_path.name)

print("Extension:", file_path.suffix)

print("Absolute path:", file_path.resolve())
```

### **Create directories using pathlib**

```
from pathlib import Path

data_folder = Path("data/input")

data_folder.mkdir(parents=True, exist_ok=True)

print("Directory created")
```

### **Read and write using pathlib**

```
from pathlib import Path

file_path = Path("message.txt")

file_path.write_text("Welcome to Azure Data Engineering", encoding="utf-8")

data = file_path.read_text(encoding="utf-8")

print(data)
```

For large files, use `open()` and process them incrementally rather than loading everything into memory.

## **17\. Mini Project – Employee File Processing Pipeline**

Real-time Practical Project

### **Project objective**

Build a Python application that:

1.  Reads employee information from CSV.

2.  Validates employee records.

3.  Calculates annual salary.

4.  Separates valid and invalid records.

5.  Writes processed records into JSON.

6.  Generates a processing log.

### **Step 1: Create project structure**

```
cd ~/azure-data-engineering/day10

mkdir -p input output logs

touch input/employees.csv
touch main.py
touch logs/pipeline.log
```

Project structure:

```plaintext
day10/
│
├── main.py
│
├── input/
│   └── employees.csv
│
├── output/
│   ├── valid_employees.json
│   └── rejected_employees.json
│
└── logs/
    └── pipeline.log
```

### **Step 2: Add input employee data**

Open:

```
nano input/employees.csv
```

Add:

```csv
id,name,department,monthly_salary
101,Ravi,IT,50000
102,Kiran,HR,65000
103,Priya,Finance,70000
104,Suresh,IT,-1000
105,,Finance,45000
106,Arun,IT,55000
```

### **Step 3: Create the Python application**

Open:

```
nano main.py
```

Add:

```
import csv
import json
import logging
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent

INPUT_FILE = BASE_DIR / "input" / "employees.csv"

OUTPUT_DIR = BASE_DIR / "output"

LOG_DIR = BASE_DIR / "logs"

OUTPUT_DIR.mkdir(parents=True, exist_ok=True)
LOG_DIR.mkdir(parents=True, exist_ok=True)

logging.basicConfig(
    filename=LOG_DIR / "pipeline.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

def validate_employee(employee):

    if not employee.get("id"):
        raise ValueError("Employee ID is missing")

    if not employee.get("name", "").strip():
        raise ValueError("Employee name is missing")

    try:
        monthly_salary = float(employee["monthly_salary"])
    except (ValueError, TypeError, KeyError) as error:
        raise ValueError("Invalid monthly salary") from error

    if monthly_salary < 0:
        raise ValueError("Salary cannot be negative")

    return monthly_salary

def process_employees():

    valid_records = []
    rejected_records = []

    try:

        with INPUT_FILE.open(
            "r",
            newline="",
            encoding="utf-8"
        ) as file:

            reader = csv.DictReader(file)

            for row in reader:

                try:

                    monthly_salary = validate_employee(row)

                    row["monthly_salary"] = monthly_salary

                    row["annual_salary"] = monthly_salary * 12

                    valid_records.append(row)

                except ValueError as error:

                    rejected_records.append({
                        "employee": row,
                        "error": str(error)
                    })

                    logging.warning(
                        "Rejected record %s: %s",
                        row.get("id", "UNKNOWN"),
                        error
                    )

        with (OUTPUT_DIR / "valid_employees.json").open(
            "w",
            encoding="utf-8"
        ) as file:

            json.dump(valid_records, file, indent=4)

        with (OUTPUT_DIR / "rejected_employees.json").open(
            "w",
            encoding="utf-8"
        ) as file:

            json.dump(rejected_records, file, indent=4)

        logging.info(
            "Processing completed. Valid: %s, Rejected: %s",
            len(valid_records),
            len(rejected_records)
        )

        print("Total records:", len(valid_records) + len(rejected_records))
        print("Valid records:", len(valid_records))
        print("Rejected records:", len(rejected_records))

    except FileNotFoundError:

        logging.exception("Input CSV file not found")
        print("Input file not found")

    except PermissionError:

        logging.exception("Permission denied")
        print("Permission denied while processing files")

    except OSError:

        logging.exception("File processing error")
        print("File processing failed")

if __name__ == "__main__":
    process_employees()
```

### **Step 4: Execute the project**

```
python3 main.py
```

Expected output:

```plaintext
Total records: 6
Valid records: 4
Rejected records: 2
```

### **Step 5: Check valid employees**

```
cat output/valid_employees.json
```

Expected records:

| ID | Name | Monthly salary | Annual salary |
| --- | --- | --- | --- |
| 101 | Ravi | 50,000 | 600,000 |
| 102 | Kiran | 65,000 | 780,000 |
| 103 | Priya | 70,000 | 840,000 |
| 106 | Arun | 55,000 | 660,000 |

### **Step 6: Check rejected records**

```
cat output/rejected_employees.json
```

Rejected records:

-   Suresh – negative salary.

-   Employee 105 – missing name.

### **Step 7: Check logs**

```
cat logs/pipeline.log
```

You should see rejected record details and the final processing summary.

### **Step 8: Verify output directory**

```
find . -maxdepth 3 -type f
```

### **Project architecture**

**Input folder**

`employees.csv`

**Python CSV reader**

**Validation and transformation**

Calculate annual salary

**Valid records**

JSON output

**Rejected records**

JSON output

**Logs folder**

`pipeline.log`

## **18\. How is file handling used in Azure Data Engineering?**

In an Azure project, Python file handling is commonly combined with these services:

| Azure service | File handling use |
| --- | --- |
| ADLS Gen2 | Store raw, processed and curated files |
| Azure Blob Storage | Upload and download files |
| Azure Data Factory | Orchestrate file ingestion pipelines |
| Azure Databricks | Process large CSV, JSON and Parquet datasets |
| Azure SQL | Load transformed records into database tables |
| Azure Functions | Trigger file-processing operations |

Typical project example:

**Scenario:** Daily employee data arrives from an HR application.

1.  HR system generates a CSV file.

2.  File is uploaded to ADLS Gen2 raw container.

3.  Azure Data Factory triggers a pipeline.

4.  Python validates and processes the data.

5.  Invalid records go to a rejected folder.

6.  Valid records are transformed and stored in a curated folder.

7.  Processed data is loaded into Azure SQL or used by reporting applications.

[help need with hierarchy in data lake - Microsoft Q&A](https://images.openai.com/static-rsc-4/8SG4XoPWcLVmnl0qfz7AI8xjXJ0oJtUEO49dJLMTCI7gFYt6k5Pdrd3FcSkAUWE1WPr615IVYebm3Vo1wGJ6tx6lNiPjywjEFq7ByButfkw4fI4S7kRn5WJ2ir82yIQrq_ydwOSrhSz6HpTO_PyEj0nO9a9I3rKne4MV82ZgtmM?purpose=inline)

[What Is Azure Data Factory (ADF)?](https://images.openai.com/static-rsc-4/inq04at8mP3Oygib6yoDzGfUyKcKPxl2884AVquWceAD6L0OdaW1Q5fidDp3LU8VehWN0PgrGEirnpLWJoAnibJ6NaTsHB8Lb_tXNggoa227zlKTUCF8iqrprflu3G4TOPGRzQCsC-7tkgGxaCr0jdIYUCy11ZSu9lVmbziqEJ0?purpose=inline)

[Building an end-to-end data pipeline using Azure Databricks (Part-6) | by Alonso Medina Donayre | Medium](https://images.openai.com/static-rsc-4/7L1sNKTRoatXjw4AJKvTJjxUxEUiblgyaLHQObpS5nekv8mUYZs0v6qypYerGh8B-TGnqSp2k9o7x78AQUbRU4RK-B21rL-kdyaCqQDEEBs49LS0tDpiJRsu8zLxpEE-e5ki5Xd76Apcasbo0vysD5SHZzrQYNr0vZ9min8VkI4?purpose=inline)

9

**Important:** The mini-project today runs locally on Ubuntu. In a real Azure implementation, you would replace local file access with ADLS Gen2 SDK operations or Spark file processing.

## **19\. Hands-on exercises**

Try these exercises yourself.

1.  Create a file called `student.txt` and write five student names.

2.  Read the file using `read()`.

3.  Read the file using `readline()`.

4.  Read the file using `readlines()`.

5.  Append two more student names.

6.  Create a new CSV file containing five employee records.

7.  Read the CSV file using `csv.DictReader`.

8.  Write employee records into a JSON file.

9.  Check whether a file exists using `os.path.exists()`.

10.  Create a directory using `pathlib`.

11.  Read all CSV files in a directory using `glob`.

12.  Handle missing files using `FileNotFoundError`.

### **Exercise solutions**

**Exercise 1 – Create and write a file**

```
with open("student.txt", "w") as file:
    file.write("Ravi\n")
    file.write("Kiran\n")
    file.write("Priya\n")
    file.write("Arun\n")
    file.write("Suresh\n")
```

**Exercise 2 – Read a file**

```
with open("student.txt", "r") as file:
    print(file.read())
```

**Exercise 3 – Read one line**

```
with open("student.txt", "r") as file:
    print(file.readline())
```

**Exercise 4 – Read all lines**

```
with open("student.txt", "r") as file:
    print(file.readlines())
```

**Exercise 5 – Append data**

```
with open("student.txt", "a") as file:
    file.write("Ramesh\n")
    file.write("Sita\n")
```

**Exercise 6 – Write CSV**

```
import csv

students = [
    ["Ravi", 80],
    ["Kiran", 90],
    ["Priya", 85]
]

with open("students.csv", "w", newline="") as file:

    writer = csv.writer(file)

    writer.writerow(["Name", "Marks"])

    writer.writerows(students)
```

**Exercise 7 – Read CSV**

```
import csv

with open("students.csv", "r", newline="") as file:

    reader = csv.DictReader(file)

    for row in reader:
        print(row)
```

**Exercise 8 – Write JSON**

```
import json

student = {
    "name": "Ravi",
    "marks": 80
}

with open("student.json", "w") as file:
    json.dump(student, file, indent=4)
```

**Exercise 9 – Check file exists**

```
import os

if os.path.exists("student.txt"):
    print("File exists")
else:
    print("File not found")
```

**Exercise 10 – Create directory**

```
from pathlib import Path

Path("student_data").mkdir(exist_ok=True)

print("Directory created")
```

## **20\. Python file handling – Interview questions and answers**

**1\. What is file handling in Python?**

File handling is the process of creating, reading, writing, appending and managing files using Python.

**2\. What is the open() function?**

It opens a file in a specified mode.

**3\. What is the difference between** `r` **and** `w`**?**

`r` reads an existing file, while `w` writes and overwrites an existing file.

**4\. What is append mode?**

Append mode adds new content at the end without removing existing content.

**5\. What is the purpose of close()?**

It closes an open file and releases its associated resources.

**6\. Why use the with statement?**

It automatically manages file closing, even when an exception occurs.

**7\. What is the difference between read() and readline()?**

`read()` reads the entire file or a specified number of characters. `readline()` reads one line.

**8\. What is readlines()?**

It returns the file's lines as a list.

**9\. What is CSV?**

CSV is a text format used to store tabular data separated by delimiters, commonly commas.

**10\. What is DictReader?**

It reads CSV rows as dictionaries using the header names as keys.

**11\. What is DictWriter?**

It writes dictionaries into CSV files.

**12\. What is JSON?**

JSON is a lightweight data interchange format used to exchange structured data.

**13\. Difference between json.load() and json.loads()?**

`load()` reads JSON from a file-like object; `loads()` parses a JSON string.

**14\. What is pathlib?**

It is a Python module that provides object-oriented filesystem path handling.

**15\. What is glob?**

It finds files matching a specified filename pattern.

**16\. How do you check whether a file exists?**

Use `os.path.exists()` or `Path.exists()`.

**17\. What is FileNotFoundError?**

It occurs when the requested file cannot be found.

**18\. How do you process multiple CSV files?**

Use `glob.glob("*.csv")` and loop through the matching filenames.

**19\. Why is file handling important in Azure Data Engineering?**

It helps ingest, validate, transform and export data files between applications and storage services.

**20\. How do you process large files efficiently?**

Read the file incrementally, for example, line by line or in chunks, instead of loading the complete file into memory.

## **21\. Day 10 knowledge test**

**Day 10 quiz**

0/8 answered

**1****.** **Which mode is used to append data?**

r

w

a

x

**2****.** **Which function reads an entire file?**

read()

write()

close()

seek()

**3****.** **Which module is used for CSV operations?**

json

csv

os

math

**4****.** **Which function reads JSON from a file?**

json.loads()

json.dump()

json.load()

json.dumps()

**5****.** **Which method adds a new line to text output?**

\\n

\\t

\\r only

\\0

**6****.** **Which statement automatically closes a file?**

if

while

with

for

**7****.** **Which module helps find files using patterns?**

glob

random

math

sys

**8****.** **Which mode fails if a file already exists?**

w

a

x

r

Submit answers

## **22\. Day 10 homework**

Complete the following tasks on Ubuntu 24.04:

-   Create a directory named `employee_project`.

-   Create an employee CSV file with at least 10 records.

-   Read the CSV file using Python.

-   Validate employee names and salaries.

-   Calculate annual salary.

-   Write valid records to a JSON file.

-   Write rejected records to another JSON file.

-   Create a log file containing processing information.

-   Process multiple CSV files using `glob`.

-   Handle missing files and invalid data.

## **23\. Day 10 revision**

| Topic | Python function/module |
| --- | --- |
| Open a file | `open()` |
| Read file | `read()` |
| Read one line | `readline()` |
| Read all lines | `readlines()` |
| Write file | `write()` |
| Append file | `open(..., "a")` |
| CSV operations | `csv` |
| JSON operations | `json` |
| File operations | `os` |
| Path operations | `pathlib` |
| Find multiple files | `glob` |
| Handle file errors | `try-except` |

## **24\. Day 11 preview**

**Topic: Python Object-Oriented Programming (OOP) – Classes, Objects, Constructors and Methods**

You will learn:

1.  What is Object-Oriented Programming?

2.  Classes and objects.

3.  Attributes and methods.

4.  The `__init__()` constructor.

5.  The `self` keyword.

6.  Instance and class variables.

7.  Inheritance.

8.  Encapsulation and polymorphism.

9.  Building an Employee Management application.

10.  Applying OOP concepts in Azure Data Engineering projects.

**Practical target:** By Day 10, you should be comfortable reading and writing CSV and JSON files, validating records, handling file errors and building a small data-processing pipeline on Ubuntu.
