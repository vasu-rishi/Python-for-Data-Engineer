# **Python for Azure Data Engineers – Day 14 of 30**

**Topic:** Python Modules for Data Engineering – `os`, `pathlib`, `shutil`, `glob` and File Automation

**Level:** Beginner to Intermediate
**Environment:** Ubuntu 24.04, Python 3, VS Code
**Workspace:** `~/azure-data-engineering/day14`

Today, you will learn how to automate file and directory management using Python. These skills are useful when building ETL pipelines that receive, organize, validate, archive and process files.

## **1\. Day 14 learning objectives**

By the end of today's lesson, you will understand:

1.  Python `os` module.

2.  Python `pathlib` module.

3.  Python `shutil` module.

4.  Python `glob` module.

5.  Creating and deleting directories.

6.  Copying, moving and renaming files.

7.  Searching files using patterns.

8.  Checking file and directory information.

9.  Automating data-file management.

10.  Building a practical file automation project.

## **2\. Create today's workspace**

Open Ubuntu terminal:

```
mkdir -p ~/azure-data-engineering/day14
cd ~/azure-data-engineering/day14
```

Check Python version:

```
python3 --version
```

Create the project directories:

```
mkdir -p input processed archive logs
```

Your directory structure:

```plaintext
day14/
├── input/
├── processed/
├── archive/
├── logs/
└── file_automation.py
```

## **3\. Introduction to Python modules**

A Python module is a file containing reusable Python code, such as functions, classes and variables.

Python provides many built-in modules.

| Module | Purpose |
| --- | --- |
| `os` | Operating system operations |
| `pathlib` | File and directory paths |
| `shutil` | Copying and moving files |
| `glob` | Searching files using patterns |
| `csv` | Reading and writing CSV files |
| `json` | Reading and writing JSON files |
| `logging` | Recording application logs |

Today, we will focus on the first four modules.

## **4\. Python** `os` **module**

The `os` module allows Python programs to interact with the operating system.

It is useful for directory management, environment variables and file-system operations.

### **4.1 Import the os module**

```
import os

print("OS module imported successfully")
```

### **4.2 Get the current working directory**

```
import os

current_directory = os.getcwd()

print("Current directory:", current_directory)
```

Expected output:

```plaintext
Current directory: /home/username/azure-data-engineering/day14
```

Your username and path will differ.

### **4.3 Create a directory**

```
import os

os.mkdir("reports")

print("Directory created successfully")
```

Check:

```
ls -l
```

`os.mkdir()` creates one directory. It raises an error if the directory already exists.

### **4.4 Create nested directories**

```
import os

os.makedirs("data/input/employee", exist_ok=True)

print("Nested directories created")
```

`exist_ok=True` prevents an error when the directory already exists.

### **4.5 List files and directories**

```
import os

items = os.listdir(".")

for item in items:
    print(item)
```

### **4.6 Check whether a file exists**

```
import os

file_name = "employees.csv"

if os.path.exists(file_name):
    print("File exists")
else:
    print("File does not exist")
```

### **4.7 Check whether a path is a file or directory**

```
import os

path = "input"

if os.path.isfile(path):
    print("It is a file")

elif os.path.isdir(path):
    print("It is a directory")

else:
    print("Path does not exist")
```

### **4.8 Rename a file**

```
import os

os.rename("old_file.txt", "new_file.txt")

print("File renamed successfully")
```

This example requires `old_file.txt` to exist.

### **4.9 Delete a file**

```
import os

if os.path.exists("new_file.txt"):
    os.remove("new_file.txt")
    print("File deleted")
else:
    print("File not found")
```

**Important:** `os.remove()` deletes a file, not a directory.

## **5\. Python** `pathlib` **module**

`pathlib` provides an object-oriented way to work with file and directory paths.

It is generally a clean and readable approach for modern Python applications.

### **5.1 Import pathlib**

```
from pathlib import Path

print("Pathlib imported successfully")
```

### **5.2 Get the current directory**

```
from pathlib import Path

current_directory = Path.cwd()

print(current_directory)
```

### **5.3 Create a directory**

```
from pathlib import Path

folder = Path("reports")

folder.mkdir(exist_ok=True)

print("Directory created")
```

### **5.4 Create nested directories**

```
from pathlib import Path

folder = Path("data/input/employees")

folder.mkdir(parents=True, exist_ok=True)

print("Nested directory created")
```

### **5.5 Check whether a file exists**

```
from pathlib import Path

file_path = Path("employees.csv")

if file_path.exists():
    print("File exists")
else:
    print("File does not exist")
```

### **5.6 Read file information**

```
from pathlib import Path

file_path = Path("employees.csv")

if file_path.is_file():
    print("File name:", file_path.name)
    print("File extension:", file_path.suffix)
    print("File size:", file_path.stat().st_size, "bytes")
else:
    print("File not found")
```

### **5.7 Write and read a file using pathlib**

```
from pathlib import Path

file_path = Path("sample.txt")

file_path.write_text("Welcome to Python Data Engineering")

data = file_path.read_text()

print(data)
```

For simple text files, `read_text()` and `write_text()` are convenient. For large files, use streaming with `open()` instead.

## **6\. Python** `shutil` **module**

The `shutil` module is used for high-level file operations such as copying, moving and deleting directory trees.

### **6.1 Copy a file**

First create a sample file:

```
echo "Employee data file" > employee.txt
```

Python code:

```
import shutil

shutil.copy("employee.txt", "processed/employee.txt")

print("File copied successfully")
```

### **6.2 Copy a file with metadata**

```
import shutil

shutil.copy2("employee.txt", "archive/employee.txt")

print("File copied with metadata")
```

`copy2()` attempts to preserve file metadata such as modification times.

### **6.3 Move a file**

```
import shutil

shutil.move("employee.txt", "processed/employee.txt")

print("File moved successfully")
```

This example assumes the source file exists and the destination is available.

### **6.4 Copy an entire directory**

```
import shutil

shutil.copytree(
    "input",
    "input_backup",
    dirs_exist_ok=True
)

print("Directory copied successfully")
```

### **6.5 Delete a directory and its contents**

```
import shutil

shutil.rmtree("input_backup")

print("Directory deleted successfully")
```

Be careful

`shutil.rmtree()` permanently removes the specified directory tree. Always verify the target path before running it.

## **7\. Python** `glob` **module**

The `glob` module searches for files using wildcard patterns.

It is useful when processing multiple files automatically.

### **7.1 Search all CSV files**

Create sample files:

```
touch input/employee1.csv
touch input/employee2.csv
touch input/employee3.csv
touch input/student.txt
```

Python code:

```
import glob

files = glob.glob("input/*.csv")

for file in files:
    print(file)
```

Expected output:

```plaintext
input/employee1.csv
input/employee2.csv
input/employee3.csv
```

### **7.2 Search all text files**

```
import glob

files = glob.glob("input/*.txt")

for file in files:
    print(file)
```

### **7.3 Search files recursively**

```
import glob

files = glob.glob("**/*.csv", recursive=True)

for file in files:
    print(file)
```

### **7.4 Common wildcard patterns**

| Pattern | Meaning |
| --- | --- |
| `*.csv` | All CSV files |
| `*.txt` | All text files |
| `employee*.csv` | CSV files starting with employee |
| `data_2026*.csv` | Files starting with data\_2026 |
| `**/*.csv` | CSV files in nested directories |

## **8\. Difference between os, pathlib, shutil and glob**

| Module | Main responsibility | Example |
| --- | --- | --- |
| `os` | OS and file-system operations | `os.listdir()` |
| `pathlib` | File and directory paths | `Path.exists()` |
| `shutil` | Copy, move and remove | `shutil.copy2()` |
| `glob` | Search files by pattern | `glob.glob()` |

**Interview tip:** `pathlib` is convenient for path operations, `shutil` handles file copying and moving, and `glob` finds files matching patterns.

## **9\. Practical project – Automated data-file management**

Real-time Data Engineering project

### **Project objective**

Build a Python script that:

1.  Checks an input directory.

2.  Finds all CSV files.

3.  Copies CSV files into a processed directory.

4.  Moves original files into an archive directory.

5.  Creates a processing log.

6.  Handles missing files and file-system errors.

### **Step 1: Create project directories**

```
mkdir -p input processed archive logs
```

### **Step 2: Create sample CSV files**

```
echo "employee_id,name,department" > input/employees1.csv
echo "101,Ravi,IT" >> input/employees1.csv

echo "employee_id,name,department" > input/employees2.csv
echo "102,Kumar,HR" >> input/employees2.csv

echo "employee_id,name,department" > input/employees3.csv
echo "103,Suresh,Finance" >> input/employees3.csv
```

Check:

```
ls -l input/
```

### **Step 3: Create the automation script**

```
nano file_automation.py
```

Add the following code:

```
import shutil
import logging
from pathlib import Path

# Define project directories
BASE_DIR = Path.cwd()

INPUT_DIR = BASE_DIR / "input"
PROCESSED_DIR = BASE_DIR / "processed"
ARCHIVE_DIR = BASE_DIR / "archive"
LOG_DIR = BASE_DIR / "logs"

# Create required directories
for directory in [
    INPUT_DIR,
    PROCESSED_DIR,
    ARCHIVE_DIR,
    LOG_DIR
]:
    directory.mkdir(parents=True, exist_ok=True)

# Configure logging
logging.basicConfig(
    filename=LOG_DIR / "file_processing.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

def process_files():

    csv_files = list(INPUT_DIR.glob("*.csv"))

    if not csv_files:
        print("No CSV files found")
        logging.warning("No CSV files found")
        return

    for source_file in csv_files:

        try:
            processed_file = PROCESSED_DIR / source_file.name
            archived_file = ARCHIVE_DIR / source_file.name

            # Copy file to processed directory
            shutil.copy2(source_file, processed_file)

            # Move original file to archive
            shutil.move(source_file, archived_file)

            print(f"Processed: {source_file.name}")

            logging.info(
                f"Successfully processed {source_file.name}"
            )

        except (OSError, shutil.Error) as error:

            print(f"Failed: {source_file.name}")

            logging.exception(
                f"Error processing {source_file.name}: {error}"
            )

if __name__ == "__main__":
    process_files()
```

### **Step 4: Execute the project**

```
python3 file_automation.py
```

Expected output:

```plaintext
Processed: employees1.csv
Processed: employees2.csv
Processed: employees3.csv
```

### **Step 5: Verify processed files**

```
ls -l processed/
```

Expected:

```plaintext
employees1.csv
employees2.csv
employees3.csv
```

### **Step 6: Verify archived files**

```
ls -l archive/
```

Expected:

```plaintext
employees1.csv
employees2.csv
employees3.csv
```

### **Step 7: Check the processing log**

```
cat logs/file_processing.log
```

You should see entries similar to:

```plaintext
INFO - Successfully processed employees1.csv
INFO - Successfully processed employees2.csv
INFO - Successfully processed employees3.csv
```

**Important production note:** This project is a learning example. In a production pipeline, you should validate file contents, handle duplicate filenames, use unique run IDs, and avoid moving the original file until processing has been verified successfully.

## **10\. Real-time Azure Data Engineering use cases**

The file-management techniques learned today can be applied to Azure projects.

| Python concept | Azure Data Engineering use |
| --- | --- |
| `os` | Inspect local processing environment |
| `pathlib` | Build reliable file paths |
| `shutil` | Copy and archive local files |
| `glob` | Identify incoming CSV files |
| `logging` | Record ETL execution details |

### **Example Azure pipeline architecture**

## **Automated file ingestion pipeline**

**Source system**

HR application / API / CSV files

**Python file automation**

Find, validate, organize and process files

**ADLS Gen2**

Raw / Processed / Archive containers or folders

**Azure Data Factory / Azure Databricks**

Orchestration and large-scale transformation

**Azure SQL / Power BI**

Reporting and analytics

Note: `os`, `pathlib`, `shutil` and `glob` primarily manage local or mounted file systems. To interact directly with ADLS Gen2, you will later learn Azure Storage SDKs and authentication.

## **11\. Important interview questions and answers**

**Q1. What is the** `os` **module?**

The `os` module provides functions to interact with the operating system, including directory operations and environment variables.

**Q2. What is the** `pathlib` **module?**

`pathlib` provides an object-oriented approach to working with file and directory paths.

**Q3. What is the difference between** `os.mkdir()` **and** `os.makedirs()`**?**

-   `os.mkdir()` creates one directory.

-   `os.makedirs()` can create nested directories.

**Q4. What is the purpose of the** `shutil` **module?**

It provides high-level file and directory operations such as copying, moving and deleting.

**Q5. What is the difference between** `shutil.copy()` **and** `shutil.copy2()`**?**

`copy2()` attempts to preserve additional file metadata, such as modification times, while `copy()` primarily copies file content and basic permissions.

**Q6. What is the** `glob` **module?**

It searches for files using wildcard patterns such as `*.csv`.

**Q7. How do you find all CSV files in a directory?**

```
from pathlib import Path

files = Path("input").glob("*.csv")

for file in files:
    print(file)
```

**Q8. How do you check whether a directory exists?**

```
from pathlib import Path

folder = Path("input")

if folder.is_dir():
    print("Directory exists")
```

**Q9. How do you copy an entire directory?**

```
import shutil

shutil.copytree("source", "destination")
```

**Q10. Why is file automation important in Azure Data Engineering?**

It helps organize incoming data, identify files for processing, archive completed files and support repeatable data-ingestion workflows.

## **12\. Practical exercises**

Complete these exercises in Ubuntu.

**Exercise 1:** Create a directory named `sales_data`.

**Exercise 2:** Create five CSV files inside the directory.

**Exercise 3:** Use `glob` to find all CSV files.

**Exercise 4:** Use `pathlib` to display each file's name and size.

**Exercise 5:** Copy all CSV files into a directory named `backup`.

**Exercise 6:** Move two CSV files into an `archive` directory.

**Exercise 7:** Create a script that checks whether the input directory exists.

**Exercise 8:** Create a script that automatically creates `raw`, `processed` and `archive` folders.

**Exercise 9:** Create a log file and record the names of processed files.

**Exercise 10:** Modify the mini-project to process only CSV files larger than 1 KB.

### **Exercise 5 solution**

```
from pathlib import Path
import shutil

source_dir = Path("sales_data")
backup_dir = Path("backup")

backup_dir.mkdir(exist_ok=True)

for file in source_dir.glob("*.csv"):
    shutil.copy2(file, backup_dir / file.name)

print("Backup completed")
```

### **Exercise 7 solution**

```
from pathlib import Path

input_dir = Path("input")

if input_dir.exists() and input_dir.is_dir():
    print("Input directory exists")
else:
    print("Input directory is missing")
```

## **13\. Day 14 quiz**

**Test your understanding**

0/5 answered

**1****.** **Which module is used to copy files?**

os

shutil

glob

json

**2****.** **Which function returns the current working directory?**

os.listdir()

os.getcwd()

os.mkdir()

os.remove()

**3****.** **Which pattern searches all CSV files?**

\*.txt

\*.json

\*.csv

\*.py

**4****.** **Which pathlib method checks whether a path is a directory?**

is\_file()

is\_dir()

exists\_file()

check\_dir()

**5****.** **Which function removes a directory tree?**

os.remove()

shutil.rmtree()

glob.remove()

Path.read\_text()

Submit answers

## **14\. Day 14 homework**

Build a small automated file-management application.

Requirements:

1.  Create `input`, `processed`, `archive` and `logs` folders.

2.  Create at least five sample CSV files.

3.  Find all CSV files using `glob` or `pathlib`.

4.  Check the size of every file.

5.  Copy valid files to `processed`.

6.  Move successfully processed originals to `archive`.

7.  Record successful and failed operations in a log.

8.  Handle missing directories and permission errors.

9.  Test the application with an empty input directory.

10.  Run the project twice and observe how your script handles existing destination files.

## **15\. Day 14 completion checklist**

-   Understand Python modules.

-   Use the `os` module.

-   Use the `pathlib` module.

-   Use the `shutil` module.

-   Use the `glob` module.

-   Create and delete directories.

-   Copy and move files.

-   Search for multiple CSV files.

-   Check file sizes and extensions.

-   Build the automated file-management project.

## **Day 15 preview**

**Topic: Python Logging and Debugging for Azure Data Engineering**

You will learn:

1.  What logging is and why it is important.

2.  Python `logging` module.

3.  DEBUG, INFO, WARNING, ERROR and CRITICAL levels.

4.  Writing logs into files.

5.  Logging exceptions and tracebacks.

6.  Debugging Python scripts.

7.  Building an ETL pipeline monitoring and logging project.

**Today's key takeaway:** A Data Engineer should be able to automate file discovery, organize files, copy and archive data, and maintain processing logs. These are essential skills for reliable ETL workflows.
