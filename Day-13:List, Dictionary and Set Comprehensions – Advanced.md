# **Python for Azure Data Engineers – Day 13 of 30**

**Topic:** Python File Handling – Read, Write, Append and Process Files

**Level:** Beginner to Intermediate
**Environment:** Ubuntu 24.04, Python 3, VS Code
**Workspace:** `~/azure-data-engineering/day13`

Today, you will learn how to work with files using Python. File handling is an important skill for Azure Data Engineers because data pipelines frequently read files from APIs, local folders, ADLS Gen2, and other storage systems.

## **1\. Day 13 learning objectives**

By the end of today's lesson, you will understand:

1.  How Python file handling works.

2.  How to create, read, write and append files.

3.  Difference between `read()`, `readline()` and `readlines()`.

4.  How to use `with open()` safely.

5.  How to read and write CSV files.

6.  How to read and write JSON files.

7.  How to handle file-related exceptions.

8.  How to build an employee data-processing project.

## **2\. What is file handling in Python?**

File handling means using Python to create, open, read, write, append and close files.

For example, imagine an HR department provides employee data in a CSV file.

```plaintext
employee_id,name,department,salary
101,Ravi,IT,50000
102,Kumar,HR,45000
103,Suresh,Finance,60000
```

As a Data Engineer, you may need to:

-   Read employee records.

-   Validate employee information.

-   Remove invalid records.

-   Transform salary values.

-   Generate a processed CSV or JSON file.

-   Load the processed data into Azure SQL or ADLS Gen2.

## **3\. Create today's workspace**

Open Ubuntu terminal.

```
mkdir -p ~/azure-data-engineering/day13
cd ~/azure-data-engineering/day13
```

Create a Python file:

```
touch file_handling.py
```

Check your Python version:

```
python3 --version
```

## **4\. File opening modes**

Python provides different modes for opening files.

| Mode | Description |
| --- | --- |
| `r` | Read an existing file |
| `w` | Write; creates or overwrites a file |
| `a` | Append data to an existing file |
| `x` | Create a new file; fails if it exists |
| `r+` | Read and write |
| `w+` | Write and read; overwrites existing content |
| `a+` | Append and read |

**Important:** `w` removes the existing file content before writing. Use it carefully.

## **5\. Creating and writing a text file**

Create a Python file:

```
nano write_file.py
```

Add this code:

```
file = open("employees.txt", "w")

file.write("101,Ravi,IT,50000\n")
file.write("102,Kumar,HR,45000\n")
file.write("103,Suresh,Finance,60000\n")

file.close()

print("Employee data written successfully")
```

Run:

```
python3 write_file.py
```

Check the file:

```
cat employees.txt
```

Expected output:

```plaintext
101,Ravi,IT,50000
102,Kumar,HR,45000
103,Suresh,Finance,60000
```

### **Explanation**

-   `open()` opens or creates a file.

-   `"w"` opens it in write mode.

-   `write()` writes content into the file.

-   `\n` moves the next record to a new line.

-   `close()` closes the file and releases the resource.

## **6\. Reading a file using** `read()`

Create:

```
nano read_file.py
```

Code:

```
file = open("employees.txt", "r")

data = file.read()

print(data)

file.close()
```

Run:

```
python3 read_file.py
```

The `read()` method reads the entire file content as a string.

## **7\. Reading a file using** `readline()`

The `readline()` method reads one line at a time.

```
file = open("employees.txt", "r")

line1 = file.readline()
line2 = file.readline()

print("First line:", line1)
print("Second line:", line2)

file.close()
```

Expected output:

```plaintext
First line: 101,Ravi,IT,50000

Second line: 102,Kumar,HR,45000
```

## **8\. Reading a file using** `readlines()`

The `readlines()` method returns all lines as a list.

```
file = open("employees.txt", "r")

data = file.readlines()

print(data)

file.close()
```

Example output:

```
[
    '101,Ravi,IT,50000\n',
    '102,Kumar,HR,45000\n',
    '103,Suresh,Finance,60000\n'
]
```

## **9\. Using** `with open()` **– Recommended approach**

The `with open()` statement automatically closes the file when the block finishes, including when an exception occurs.

```
with open("employees.txt", "r") as file:
    data = file.read()
    print(data)
```

You do not need to call `file.close()` manually.

**Real-time recommendation:** Prefer `with open()` in production Python scripts.

## **10\. Appending data to a file**

Appending means adding new data without deleting existing content.

Create:

```
nano append_file.py
```

Code:

```
with open("employees.txt", "a") as file:
    file.write("104,Prasad,Operations,55000\n")

print("New employee record added")
```

Run:

```
python3 append_file.py
```

Verify:

```
cat employees.txt
```

The new employee record will appear at the end of the file.

## **11\. Reading a file line by line**

For large files, reading line by line is usually more memory-efficient than loading the entire file.

```
with open("employees.txt", "r") as file:
    for line in file:
        print(line.strip())
```

### **Explanation**

-   `for line in file` processes one line at a time.

-   `strip()` removes surrounding whitespace, including the newline character.

This approach is useful when processing large data files in an ETL pipeline.

## **12\. Working with CSV files**

CSV stands for Comma-Separated Values.

CSV files are commonly used to exchange structured data between applications.

Create:

```
nano employee_csv.py
```

Code:

```
import csv

employees = [
    ["employee_id", "name", "department", "salary"],
    [101, "Ravi", "IT", 50000],
    [102, "Kumar", "HR", 45000],
    [103, "Suresh", "Finance", 60000]
]

with open("employees.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerows(employees)

print("CSV file created successfully")
```

Run:

```
python3 employee_csv.py
```

Check:

```
cat employees.csv
```

### **12.1 Reading a CSV file**

```
import csv

with open("employees.csv", "r", newline="") as file:
    reader = csv.reader(file)

    for row in reader:
        print(row)
```

### **12.2 Reading CSV using** `DictReader`

`DictReader` reads each row as a dictionary using the CSV header names.

```
import csv

with open("employees.csv", "r", newline="") as file:
    reader = csv.DictReader(file)

    for employee in reader:
        print(employee["name"])
        print(employee["department"])
        print(employee["salary"])
```

This is useful when you want to access data using column names rather than column positions.

## **13\. Working with JSON files**

JSON stands for JavaScript Object Notation.

It is widely used for API responses, configuration files and data exchange.

### **13.1 Creating a JSON file**

Create:

```
nano employee_json.py
```

Code:

```
import json

employees = [
    {
        "employee_id": 101,
        "name": "Ravi",
        "department": "IT",
        "salary": 50000
    },
    {
        "employee_id": 102,
        "name": "Kumar",
        "department": "HR",
        "salary": 45000
    }
]

with open("employees.json", "w") as file:
    json.dump(employees, file, indent=4)

print("JSON file created successfully")
```

Run:

```
python3 employee_json.py
```

Check:

```
cat employees.json
```

### **13.2 Reading a JSON file**

```
import json

with open("employees.json", "r") as file:
    employees = json.load(file)

for employee in employees:
    print(employee["name"], employee["department"])
```

### **13.3 Difference between** `dump()` **and** `dumps()`

| Method | Purpose |
| --- | --- |
| `json.dump()` | Writes Python data into a file |
| `json.dumps()` | Converts Python data into a JSON string |
| `json.load()` | Reads JSON data from a file |
| `json.loads()` | Converts a JSON string into Python data |

Example:

```
import json

employee = {
    "name": "Ravi",
    "department": "IT"
}

json_string = json.dumps(employee)

print(json_string)
```

## **14\. File exception handling**

In real-time data pipelines, files may be missing, inaccessible or incorrectly formatted.

Python provides exception handling to manage these problems.

```
try:
    with open("unknown_file.txt", "r") as file:
        data = file.read()
        print(data)

except FileNotFoundError:
    print("Error: File does not exist")

except PermissionError:
    print("Error: Permission denied")

except OSError as error:
    print("File system error:", error)
```

Run:

```
python3 file_exception.py
```

Expected output if the file does not exist:

```plaintext
Error: File does not exist
```

### **Check file permissions in Linux**

```
ls -l employees.txt
```

Change permissions if appropriate:

```
chmod 644 employees.txt
```

Remember: changing permissions does not override ownership or directory access restrictions.

## **15\. Working with file paths using** `pathlib`

The `pathlib` module provides a convenient way to work with file and directory paths.

```
from pathlib import Path

file_path = Path("employees.txt")

if file_path.exists():
    print("File exists")
    print("File size:", file_path.stat().st_size)
else:
    print("File does not exist")
```

Create a directory:

```
from pathlib import Path

folder = Path("input")

folder.mkdir(exist_ok=True)

print("Directory created")
```

List files:

```
from pathlib import Path

folder = Path(".")

for file in folder.glob("*.csv"):
    print(file.name)
```

## **16\. Mini-project: Employee CSV to JSON conversion**

Hands-on project

**Project objective:** Read employee records from a CSV file, validate the data, and generate a JSON file containing valid employees.

### **Step 1: Create the input CSV file**

```
nano input_employees.csv
```

Add:

```csv
employee_id,name,department,salary
101,Ravi,IT,50000
102,Kumar,HR,45000
103,Suresh,Finance,60000
104,Prasad,Operations,55000
```

### **Step 2: Create the Python script**

```
nano csv_to_json.py
```

Add:

```
import csv
import json

input_file = "input_employees.csv"
output_file = "output_employees.json"

employees = []

try:
    with open(input_file, "r", newline="") as file:
        reader = csv.DictReader(file)

        for row in reader:
            try:
                employee = {
                    "employee_id": int(row["employee_id"]),
                    "name": row["name"].strip(),
                    "department": row["department"].strip(),
                    "salary": float(row["salary"])
                }

                if not employee["name"]:
                    print("Skipping employee with empty name")
                    continue

                if employee["salary"] < 0:
                    print("Skipping employee with invalid salary")
                    continue

                employees.append(employee)

            except (ValueError, KeyError) as error:
                print("Skipping invalid record:", error)

    with open(output_file, "w") as file:
        json.dump(employees, file, indent=4)

    print("Employee data processing completed")
    print("Total valid employees:", len(employees))

except FileNotFoundError:
    print("Input CSV file not found")

except PermissionError:
    print("Permission denied while accessing a file")

except OSError as error:
    print("File processing error:", error)
```

### **Step 3: Execute the project**

```
python3 csv_to_json.py
```

Expected output:

```plaintext
Employee data processing completed
Total valid employees: 4
```

### **Step 4: Verify the output**

```
cat output_employees.json
```

Example output:

```
[
    {
        "employee_id": 101,
        "name": "Ravi",
        "department": "IT",
        "salary": 50000.0
    },
    {
        "employee_id": 102,
        "name": "Kumar",
        "department": "HR",
        "salary": 45000.0
    }
]
```

The output will contain all four employee records from the input file.

## **17\. How file handling is used in Azure Data Engineering**

In a real Azure Data Engineering pipeline, the flow may look like this:

## **Azure employee data pipeline**

**HR System / REST API**

Employee source data

**Python File Handling**

Read CSV / JSON, validate and transform records

**Azure Data Lake Storage Gen2**

Store raw and processed files

**Azure Data Factory / Databricks**

Orchestrate and transform data

**Azure SQL / Reporting**

Load curated data for analytics

Python file handling helps prepare and validate data before it is uploaded to Azure storage or passed to downstream processing.

## **18\. Important interview questions and answers**

**Q1. What is file handling in Python?**

File handling is the process of creating, opening, reading, writing, appending and closing files using Python.

**Q2. What is the difference between** `r`**,** `w` **and** `a`**?**

-   `r`: Reads an existing file.

-   `w`: Writes and overwrites existing content.

-   `a`: Adds content at the end of a file.

**Q3. What is the difference between** `read()` **and** `readline()`**?**

-   `read()` reads the entire file or a specified number of characters.

-   `readline()` reads one line at a time.

**Q4. Why do we use** `with open()`**?**

It automatically closes the file after the block finishes, even if an exception occurs.

**Q5. What is the difference between CSV and JSON?**

CSV represents tabular data using rows and columns. JSON represents structured data using objects, arrays and key-value pairs.

**Q6. What is** `DictReader`**?**

`csv.DictReader` reads CSV rows as dictionaries, using the column headers as keys.

**Q7. What is** `json.load()`**?**

It reads JSON content from a file and converts it into Python objects.

**Q8. How do you handle a missing file?**

Use `try` and `except FileNotFoundError`.

**Q9. How do you process a large text file?**

Read it line by line using a `for` loop instead of loading the entire file into memory.

**Q10. How is Python file handling useful in Azure Data Engineering?**

It helps read source files, validate records, transform data and prepare files for Azure Data Lake Storage and downstream data pipelines.

## **19\. Practical exercises**

Try these exercises yourself before checking the solutions.

**Exercise 1:** Create a file called `students.txt` and write five student names.

**Exercise 2:** Read `students.txt` and print each student name separately.

**Exercise 3:** Append two more student names without removing existing data.

**Exercise 4:** Create an `employees.csv` file with these columns:

```plaintext
employee_id,name,department,salary
```

Add five employee records.

**Exercise 5:** Read the employee CSV file and print employees whose salary is greater than 50,000.

**Exercise 6:** Convert the employee CSV file into JSON format.

### **Exercise 5 solution**

```
import csv

with open("employees.csv", "r", newline="") as file:
    reader = csv.DictReader(file)

    for row in reader:
        salary = float(row["salary"])

        if salary > 50000:
            print(row["name"], salary)
```

### **Exercise 6 solution**

```
import csv
import json

employees = []

with open("employees.csv", "r", newline="") as file:
    reader = csv.DictReader(file)

    for row in reader:
        employees.append(row)

with open("employees.json", "w") as file:
    json.dump(employees, file, indent=4)

print("CSV converted to JSON successfully")
```

## **20\. Day 13 quiz**

**Test your understanding**

0/5 answered

**1****.** **Which mode is used to append data?**

r

w

a

x

**2****.** **Which method reads the complete file?**

read()

readline()

close()

write()

**3****.** **Which statement automatically closes a file?**

try

with open()

print()

import

**4****.** **Which Python module is used to work with CSV files?**

json

os

csv

sys

**5****.** **Which function reads JSON data from a file?**

json.dumps()

json.load()

json.write()

json.read()

Submit answers

## **21\. Day 13 homework**

Complete these tasks in Ubuntu:

1.  Create `students.txt` using Python.

2.  Write five student records.

3.  Read and display all records.

4.  Append two new records.

5.  Create an employee CSV file with ten employees.

6.  Read the CSV using `DictReader`.

7.  Filter employees with salary greater than ₹50,000.

8.  Convert the valid employee records into JSON.

9.  Add exception handling for missing files.

10.  Create a Python script that processes every CSV file in an `input` directory.

## **22\. Day 13 completion checklist**

-   Understand file modes.

-   Create and write text files.

-   Read files using three different methods.

-   Use `with open()`.

-   Append new records.

-   Read and write CSV files.

-   Read and write JSON files.

-   Handle file-related exceptions.

-   Understand `pathlib`.

-   Complete the CSV-to-JSON mini-project.

## **Day 14 preview**

**Topic: Python Modules for Data Engineering – OS, Pathlib, Shutil, Glob and File Automation**

You will learn how to:

1.  Work with operating-system functions.

2.  Create, rename and delete files and folders.

3.  Copy and move files.

4.  Search files using patterns.

5.  Automate file and directory management.

6.  Build a practical automated data-file management project.

**Today's key takeaway:** Python file handling is a foundation for building reliable ETL pipelines. Practice text, CSV and JSON processing until you can comfortably read, validate and transform data.
