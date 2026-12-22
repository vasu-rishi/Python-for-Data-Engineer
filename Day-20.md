# **Python for Azure Data Engineers – Day 20 of 30**

**Topic: Python Database Connectivity – SQL Server, Azure SQL and CRUD Operations**

Intermediate Level

Hands-on Training

**Environment:** Ubuntu 24.04
**Python:** Python 3
**Database:** Microsoft SQL Server / Azure SQL Database
**Workspace:** `~/azure-data-engineering/day20`

Welcome to Day 20!

Today, you will learn how to connect Python applications to SQL Server and Azure SQL databases. You will practise retrieving, inserting, updating and deleting employee records using Python.

These skills are important for real-time Azure Data Engineering projects because Python frequently extracts data from databases, transforms it and loads it into data lakes or other databases.

## **1\. Today's learning objectives**

By the end of this lesson, you will understand:

1.  What database connectivity means.

2.  What SQL Server and Azure SQL Database are.

3.  How Python connects to a database.

4.  What `pyodbc` is and how to install it.

5.  How to execute SQL queries from Python.

6.  How to retrieve records using `fetchone()` and `fetchall()`.

7.  How to insert, update and delete records.

8.  How `commit()` and `rollback()` work.

9.  How to handle database connection errors.

10.  How to build a practical Employee Database ETL project.

## **2\. What is database connectivity?**

Database connectivity means connecting a programming language such as Python to a database to perform operations.

For example:

-   Python connects to SQL Server.

-   Python retrieves employee records.

-   Python processes employee information.

-   Python writes the processed data into an Azure Data Lake.

**Real-time example:**

Suppose your company has an employee database containing:

| Employee ID | Name | Department | Salary |
| --- | --- | --- | --- |
| 101 | Ravi | IT | 50000 |
| 102 | Kumar | HR | 45000 |
| 103 | Suresh | Finance | 60000 |

Python can retrieve these records and export them into CSV or Parquet files for further processing.

### **Database connectivity architecture**

**Python Application**

ETL scripts and business logic

pyodbc / ODBC Driver

**SQL Server / Azure SQL**

Employee tables and database records

**Azure Data Lake Storage Gen2**

CSV / JSON / Parquet files

## **3\. What is SQL Server?**

Microsoft SQL Server is a relational database management system (RDBMS).

It stores data in tables consisting of rows and columns.

Examples of database objects:

-   Databases

-   Tables

-   Views

-   Stored procedures

-   Functions

-   Indexes

-   Triggers

**Azure SQL Database** is Microsoft's managed cloud relational database service.

| SQL Server | Azure SQL Database |
| --- | --- |
| Can run on-premises or in a VM | Managed Azure cloud service |
| Server administration is your responsibility | Microsoft manages much of the infrastructure |
| You manage backups and patching | Managed backup and platform maintenance |
| Can use Windows or Linux | Azure-managed platform |

## **4\. What is pyodbc?**

`pyodbc` is a Python library used to connect Python applications to databases through ODBC drivers.

ODBC means **Open Database Connectivity**.

Python uses `pyodbc`, and `pyodbc` communicates with the installed database driver.

Examples:

-   Microsoft SQL Server

-   Azure SQL Database

-   Other databases that provide compatible ODBC drivers

### **Connection flow**

```plaintext
Python Application
       |
       v
    pyodbc
       |
       v
 Microsoft ODBC Driver
       |
       v
 SQL Server / Azure SQL
```

## **5\. Create your Day 20 workspace**

Open Ubuntu terminal.

```
cd ~/azure-data-engineering

mkdir -p day20

cd day20
```

Check Python version:

```
python3 --version
```

Check your current directory:

```
pwd
```

Expected output:

```plaintext
/home/yourusername/azure-data-engineering/day20
```

## **6\. Create a Python virtual environment**

Create the virtual environment:

```
python3 -m venv venv
```

Activate it:

```
source venv/bin/activate
```

Upgrade pip:

```
python -m pip install --upgrade pip
```

Install pyodbc:

```
pip install pyodbc
```

Verify installation:

```
pip show pyodbc
```

Test the import:

```
python
```

```
import pyodbc

print("pyodbc installed successfully")
print(pyodbc.version)
```

Exit:

```
exit()
```

**Important:** Installing `pyodbc` alone is not sufficient. You also need a compatible Microsoft ODBC Driver installed on Ubuntu and access to a configured SQL Server or Azure SQL instance.

## **7\. Install Microsoft ODBC Driver on Ubuntu**

For a real SQL Server connection, install Microsoft's ODBC Driver 18.

Follow Microsoft's official Ubuntu installation instructions for your Ubuntu release:

[Microsoft ODBC Driver installation guide](https://learn.microsoft.com/en-us/sql/connect/odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server?utm_source=chatgpt.com)

After installation, check available drivers:

```
odbcinst -q -d
```

Expected driver entry:

```plaintext
[ODBC Driver 18 for SQL Server]
```

Check the driver configuration:

```
cat /etc/odbcinst.ini
```

## **8\. Understand database connection parameters**

To connect Python to SQL Server, you generally need:

| Parameter | Description | Example |
| --- | --- | --- |
| Driver | ODBC driver name | ODBC Driver 18 for SQL Server |
| Server | Database hostname | localhost,1433 |
| Database | Database name | EmployeeDB |
| UID | Database username | dbuser |
| PWD | Database password | Your password |
| Encrypt | Enable encryption | yes |
| TrustServerCertificate | Certificate validation | no |

A typical SQL Server connection string looks like this:

```
connection_string = (
    "DRIVER={ODBC Driver 18 for SQL Server};"
    "SERVER=your-server-name,1433;"
    "DATABASE=EmployeeDB;"
    "UID=your-username;"
    "PWD=your-password;"
    "Encrypt=yes;"
    "TrustServerCertificate=no;"
)
```

Do not use real credentials directly in Python source code. We will use environment variables later.

## **9\. Understand Python database connection**

The `pyodbc.connect()` method establishes a connection to the database.

Example:

```
import pyodbc

connection_string = (
    "DRIVER={ODBC Driver 18 for SQL Server};"
    "SERVER=your-server-name,1433;"
    "DATABASE=EmployeeDB;"
    "UID=your-username;"
    "PWD=your-password;"
    "Encrypt=yes;"
    "TrustServerCertificate=no;"
)

conn = pyodbc.connect(connection_string)

print("Database connected successfully")

conn.close()
```

Connection prerequisite

This example works only after replacing the placeholders with valid connection information and ensuring the server, driver, network and authentication are configured.

### **Important database methods**

| Method | Purpose |
| --- | --- |
| `pyodbc.connect()` | Connect to database |
| `conn.cursor()` | Create SQL cursor |
| `cursor.execute()` | Execute SQL query |
| `cursor.fetchone()` | Retrieve one record |
| `cursor.fetchall()` | Retrieve all remaining records |
| `cursor.fetchmany()` | Retrieve a batch of records |
| `conn.commit()` | Save transaction changes |
| `conn.rollback()` | Undo uncommitted changes |
| `conn.close()` | Close connection |

## **10\. Create an Employee Database**

Before executing Python queries, create a database and table in SQL Server.

Run this SQL using SQL Server Management Studio, Azure Data Studio or another SQL client:

```
CREATE DATABASE EmployeeDB;
GO

USE EmployeeDB;
GO

CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    EmployeeName VARCHAR(100),
    Department VARCHAR(50),
    Salary DECIMAL(10,2),
    Location VARCHAR(50)
);
GO
```

Insert sample records:

```
INSERT INTO Employees
(EmployeeID, EmployeeName, Department, Salary, Location)
VALUES
(101, 'Ravi', 'IT', 50000, 'Hyderabad'),
(102, 'Kumar', 'HR', 45000, 'Bangalore'),
(103, 'Suresh', 'Finance', 60000, 'Chennai'),
(104, 'Mahesh', 'IT', 55000, 'Hyderabad'),
(105, 'Prasad', 'Operations', 40000, 'Pune');
```

Check records:

```
SELECT * FROM Employees;
```

Expected result:

| EmployeeID | EmployeeName | Department | Salary | Location |
| --- | --- | --- | --- | --- |
| 101 | Ravi | IT | 50000 | Hyderabad |
| 102 | Kumar | HR | 45000 | Bangalore |
| 103 | Suresh | Finance | 60000 | Chennai |
| 104 | Mahesh | IT | 55000 | Hyderabad |
| 105 | Prasad | Operations | 40000 | Pune |

## **11\. Store database credentials securely**

Instead of writing your username and password in Python code, set environment variables.

For practice, use:

```
export DB_SERVER="your-server-name,1433"
export DB_NAME="EmployeeDB"
export DB_USER="your-username"
export DB_PASSWORD="your-password"
```

Verify that the variables are available:

```
echo "$DB_SERVER"
echo "$DB_NAME"
```

Do not print the password.

Create `db_config.py`:

```
import os

DB_SERVER = os.getenv("DB_SERVER")
DB_NAME = os.getenv("DB_NAME")
DB_USER = os.getenv("DB_USER")
DB_PASSWORD = os.getenv("DB_PASSWORD")

if not all([DB_SERVER, DB_NAME, DB_USER, DB_PASSWORD]):
    raise RuntimeError("Database environment variables are missing")

CONNECTION_STRING = (
    "DRIVER={ODBC Driver 18 for SQL Server};"
    f"SERVER={DB_SERVER};"
    f"DATABASE={DB_NAME};"
    f"UID={DB_USER};"
    f"PWD={DB_PASSWORD};"
    "Encrypt=yes;"
    "TrustServerCertificate=no;"
)
```

For production Azure environments, prefer Microsoft Entra authentication and managed identities where supported. Store secrets in Azure Key Vault rather than plain text configuration files.

## **12\. Python SELECT query – Retrieve records**

Create a file:

```
nano select_employee.py
```

Python code:

```
import pyodbc
from db_config import CONNECTION_STRING

try:
    conn = pyodbc.connect(CONNECTION_STRING)
    cursor = conn.cursor()

    cursor.execute("SELECT * FROM Employees")

    records = cursor.fetchall()

    for row in records:
        print(row)

except pyodbc.Error as error:
    print("Database error:", error)

finally:
    if "conn" in locals():
        conn.close()
```

Run:

```
python select_employee.py
```

Expected output:

```plaintext
(101, 'Ravi', 'IT', 50000.00, 'Hyderabad')
(102, 'Kumar', 'HR', 45000.00, 'Bangalore')
(103, 'Suresh', 'Finance', 60000.00, 'Chennai')
(104, 'Mahesh', 'IT', 55000.00, 'Hyderabad')
(105, 'Prasad', 'Operations', 40000.00, 'Pune')
```

## **13\. Understand fetchone(), fetchall() and fetchmany()**

These methods retrieve records from a query result.

### **A. fetchone()**

Retrieves one record at a time.

```
cursor.execute("SELECT * FROM Employees")

record = cursor.fetchone()

print(record)
```

Expected output:

```plaintext
(101, 'Ravi', 'IT', 50000.00, 'Hyderabad')
```

### **B. fetchall()**

Retrieves all remaining records.

```
cursor.execute("SELECT * FROM Employees")

records = cursor.fetchall()

for record in records:
    print(record)
```

### **C. fetchmany()**

Retrieves a specified number of records.

```
cursor.execute("SELECT * FROM Employees")

records = cursor.fetchmany(2)

for record in records:
    print(record)
```

Expected output:

```plaintext
(101, 'Ravi', 'IT', 50000.00, 'Hyderabad')
(102, 'Kumar', 'HR', 45000.00, 'Bangalore')
```

**Data Engineering tip:** For large datasets, avoid loading every row into memory using `fetchall()`. Process records in batches with `fetchmany()`.

## **14\. INSERT operation – Add employee records**

Create:

```
nano insert_employee.py
```

Python code:

```
import pyodbc
from db_config import CONNECTION_STRING

try:
    conn = pyodbc.connect(CONNECTION_STRING)
    cursor = conn.cursor()

    query = """
    INSERT INTO Employees
    (EmployeeID, EmployeeName, Department, Salary, Location)
    VALUES (?, ?, ?, ?, ?)
    """

    employee = (
        106,
        "Arun",
        "IT",
        65000,
        "Hyderabad"
    )

    cursor.execute(query, employee)

    conn.commit()

    print("Employee inserted successfully")

except pyodbc.Error as error:
    if "conn" in locals():
        conn.rollback()

    print("Insert failed:", error)

finally:
    if "conn" in locals():
        conn.close()
```

Run:

```
python insert_employee.py
```

Expected output:

```plaintext
Employee inserted successfully
```

**Important:** The question marks (`?`) are parameter placeholders. They help prevent SQL injection and ensure that values are passed separately from SQL statements.

## **15\. UPDATE operation – Modify employee records**

Create:

```
nano update_employee.py
```

Python code:

```
import pyodbc
from db_config import CONNECTION_STRING

try:
    conn = pyodbc.connect(CONNECTION_STRING)
    cursor = conn.cursor()

    query = """
    UPDATE Employees
    SET Salary = ?
    WHERE EmployeeID = ?
    """

    cursor.execute(query, (70000, 106))

    conn.commit()

    print("Employee salary updated successfully")

except pyodbc.Error as error:
    if "conn" in locals():
        conn.rollback()

    print("Update failed:", error)

finally:
    if "conn" in locals():
        conn.close()
```

Run:

```
python update_employee.py
```

Expected output:

```plaintext
Employee salary updated successfully
```

Verify:

```
SELECT * FROM Employees WHERE EmployeeID = 106;
```

## **16\. DELETE operation – Remove employee records**

Create:

```
nano delete_employee.py
```

Python code:

```
import pyodbc
from db_config import CONNECTION_STRING

try:
    conn = pyodbc.connect(CONNECTION_STRING)
    cursor = conn.cursor()

    query = """
    DELETE FROM Employees
    WHERE EmployeeID = ?
    """

    cursor.execute(query, (106,))

    conn.commit()

    print("Employee deleted successfully")

except pyodbc.Error as error:
    if "conn" in locals():
        conn.rollback()

    print("Delete failed:", error)

finally:
    if "conn" in locals():
        conn.close()
```

Run:

```
python delete_employee.py
```

Expected output:

```plaintext
Employee deleted successfully
```

**Production tip:** Always check the `WHERE` condition before executing an UPDATE or DELETE. A missing condition can modify or delete every row in a table.

## **17\. What are commit() and rollback()?**

These methods control database transactions.

### **commit()**

Saves the changes permanently.

```
cursor.execute(
    "UPDATE Employees SET Salary = ? WHERE EmployeeID = ?",
    (75000, 101)
)

conn.commit()
```

### **rollback()**

Cancels changes that have not yet been committed.

```
try:
    cursor.execute(
        "UPDATE Employees SET Salary = ? WHERE EmployeeID = ?",
        (75000, 101)
    )

    raise RuntimeError("Simulated failure")

    conn.commit()

except Exception:
    conn.rollback()
    print("Transaction rolled back")
```

Expected output:

```plaintext
Transaction rolled back
```

**Remember:**

-   `commit()` = save transaction.

-   `rollback()` = undo uncommitted transaction.

-   Closing a connection is not a replacement for explicitly managing transactions.

## **18\. SQL queries with WHERE, ORDER BY and GROUP BY**

Python can execute normal SQL queries.

### **WHERE condition**

```
cursor.execute(
    "SELECT * FROM Employees WHERE Department = ?",
    ("IT",)
)

for row in cursor.fetchall():
    print(row)
```

### **ORDER BY**

```
cursor.execute(
    "SELECT * FROM Employees ORDER BY Salary DESC"
)

for row in cursor.fetchall():
    print(row)
```

### **GROUP BY**

```
cursor.execute("""
    SELECT Department, COUNT(*) AS EmployeeCount,
           AVG(Salary) AS AverageSalary
    FROM Employees
    GROUP BY Department
""")

for row in cursor.fetchall():
    print(row)
```

Expected output will contain department names, employee counts and average salaries based on your current table records.

## **19\. Python database error handling**

Database applications can encounter different errors.

| Error | Meaning |
| --- | --- |
| Login failed | Invalid credentials or authentication issue |
| Timeout | Server did not respond in time |
| Connection refused | Server or port is unavailable |
| Database not found | Incorrect database name |
| Invalid object name | Table does not exist or wrong schema |
| Duplicate key | Primary key already exists |
| Permission denied | Database user lacks required permissions |

Example:

```
import pyodbc
from db_config import CONNECTION_STRING

try:
    conn = pyodbc.connect(
        CONNECTION_STRING,
        timeout=10
    )

    cursor = conn.cursor()

    cursor.execute("SELECT COUNT(*) FROM Employees")

    count = cursor.fetchone()[0]

    print("Total employees:", count)

except pyodbc.Error as error:
    print("SQL Server connection/query error:", error)

finally:
    if "conn" in locals():
        conn.close()
```

## **20\. Mini Project – Employee Database Extraction Using Python**

Practical Project

**Project objective:** Extract employee data from SQL Server and generate a CSV report.

### **Project architecture**

**SQL Server / Azure SQL**

Employee source table

**Python Extraction**

pyodbc and SQL SELECT

**Transformation**

Filter and format employee records

**CSV Output**

employee\_report.csv

### **Step 1: Create project files**

```
cd ~/azure-data-engineering/day20

touch employee_etl.py
touch db_config.py
```

### **Step 2: Write ETL script**

Open:

```
nano employee_etl.py
```

Add:

```
import pyodbc
import csv
import logging

from db_config import CONNECTION_STRING

logging.basicConfig(
    filename="employee_etl.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

def extract_employees():

    conn = None

    try:
        conn = pyodbc.connect(CONNECTION_STRING)

        cursor = conn.cursor()

        query = """
        SELECT EmployeeID,
               EmployeeName,
               Department,
               Salary,
               Location
        FROM Employees
        ORDER BY EmployeeID
        """

        cursor.execute(query)

        with open(
            "employee_report.csv",
            "w",
            newline=""
        ) as file:

            writer = csv.writer(file)

            writer.writerow([
                "EmployeeID",
                "EmployeeName",
                "Department",
                "Salary",
                "Location"
            ])

            while True:
                records = cursor.fetchmany(100)

                if not records:
                    break

                for row in records:

                    employee = [
                        row.EmployeeID,
                        row.EmployeeName,
                        row.Department,
                        float(row.Salary),
                        row.Location
                    ]

                    writer.writerow(employee)

        logging.info("Employee extraction completed")

        print("Employee ETL completed successfully")

    except pyodbc.Error as error:

        logging.exception("Database operation failed")

        print("Database error:", error)

    except OSError as error:

        logging.exception("CSV file operation failed")

        print("File error:", error)

    finally:

        if conn:
            conn.close()

if __name__ == "__main__":
    extract_employees()
```

### **Step 3: Execute ETL project**

```
python employee_etl.py
```

Expected output:

```plaintext
Employee ETL completed successfully
```

### **Step 4: Verify CSV file**

```
cat employee_report.csv
```

Expected output:

```csv
EmployeeID,EmployeeName,Department,Salary,Location
101,Ravi,IT,50000.0,Hyderabad
102,Kumar,HR,45000.0,Bangalore
103,Suresh,Finance,60000.0,Chennai
104,Mahesh,IT,55000.0,Hyderabad
105,Prasad,Operations,40000.0,Pune
```

Your output will also contain any additional employee records currently present in your database.

### **Step 5: Check the log file**

```
cat employee_etl.log
```

Example:

```plaintext
2026-12-22 10:00:00 - INFO - Employee extraction completed
```

## **21\. Azure Data Engineering – Real-time use case**

In an Azure Data Engineering project, the database extraction process may look like this:

1.  Python connects to Azure SQL Database.

2.  Python executes SQL queries.

3.  Employee records are extracted.

4.  Python transforms the data.

5.  Data is written into ADLS Gen2.

6.  Azure Data Factory schedules the pipeline.

7.  Databricks or PySpark processes the data.

8.  Processed data is loaded into Azure SQL or another reporting platform.

**Example architecture:**

```plaintext
Azure SQL Database
        |
        v
Python ETL Script
        |
        v
Azure Data Lake Storage Gen2
        |
        v
Azure Data Factory
        |
        v
Azure Databricks / PySpark
        |
        v
Processed Data
        |
        v
Azure SQL / Power BI
```

### **Azure SQL production considerations**

-   Configure the Azure SQL firewall to allow the required connection.

-   Use Microsoft Entra authentication where possible.

-   Prefer managed identities for Azure-hosted workloads.

-   Store secrets in Azure Key Vault.

-   Use encrypted database connections.

-   Use parameterized SQL queries.

-   Implement retry and logging mechanisms.

-   Extract large datasets in batches.

-   Use incremental extraction where appropriate.

## **22\. Day 20 interview questions and answers**

**Q1. What is pyodbc?**

`pyodbc` is a Python library used to connect to databases using ODBC drivers.

**Q2. What is ODBC?**

ODBC stands for Open Database Connectivity. It provides a standard interface for connecting applications to databases.

**Q3. What is a database cursor?**

A cursor is an object used to execute SQL queries and retrieve query results.

**Q4. Difference between fetchone() and fetchall()?**

-   `fetchone()` retrieves one row.

-   `fetchall()` retrieves all remaining rows.

**Q5. What is commit()?**

`commit()` permanently saves the current transaction's changes.

**Q6. What is rollback()?**

`rollback()` cancels uncommitted transaction changes.

**Q7. What is SQL injection?**

SQL injection is an attack where malicious SQL input is used to manipulate database queries. Parameterized queries help prevent it.

**Q8. Why do we use parameterized queries?**

They separate SQL commands from user-supplied values, improving security and handling data types correctly.

**Q9. How do you connect Python to Azure SQL?**

Install `pyodbc` and the Microsoft ODBC Driver, configure the server and database, authenticate securely, and establish a connection using `pyodbc.connect()`.

**Q10. How do you process millions of database records?**

Use batch extraction with `fetchmany()`, process records incrementally and write output in batches rather than loading the entire dataset into memory.

**Q11. What is the difference between SQL Server and Azure SQL Database?**

SQL Server is a database platform that can be self-managed. Azure SQL Database is a managed cloud database service.

**Q12. How do you secure database credentials?**

Use environment variables for local practice and Azure Key Vault with managed identity or appropriate Entra authentication in production.

## **23\. Practical exercises**

Try these exercises yourself.

**Exercise 1:** Connect Python to SQL Server and display a successful connection message.

**Exercise 2:** Retrieve all employee records using `fetchall()`.

**Exercise 3:** Retrieve only IT department employees.

**Exercise 4:** Insert a new employee with EmployeeID 107.

**Exercise 5:** Update employee 107's salary to ₹75,000.

**Exercise 6:** Delete employee 107.

**Exercise 7:** Export all employees into a CSV file.

**Exercise 8:** Add logging and exception handling to your ETL script.

## **24\. Interactive quiz**

**Day 20 knowledge check**

0/5 answered

**1****.** **Which Python library is commonly used to connect to SQL Server through ODBC?**

pandas

pyodbc

requests

flask

**2****.** **Which method saves transaction changes?**

fetchall()

rollback()

commit()

close()

**3****.** **Which method retrieves one row?**

fetchone()

fetchall()

fetchmany()

execute()

**4****.** **Which method cancels uncommitted changes?**

commit()

rollback()

connect()

cursor()

**5****.** **What is the recommended way to pass values into SQL queries?**

String concatenation

Parameterized queries

Manual SQL replacement

Shell commands

Submit answers

## **25\. Day 20 homework**

Complete the following practical work on Ubuntu 24.04:

-   Install `pyodbc`.

-   Install Microsoft ODBC Driver 18.

-   Configure a SQL Server or Azure SQL connection.

-   Create `EmployeeDB`.

-   Create the `Employees` table.

-   Insert five employee records.

-   Retrieve records using Python.

-   Practise INSERT, UPDATE and DELETE.

-   Implement `commit()` and `rollback()`.

-   Create `employee_etl.py`.

-   Export employee data to CSV.

-   Implement logging and exception handling.

## **26\. Day 20 completion checklist**

**Your progress**

## **0****%**

Understand Python database connectivity

Understand pyodbc and ODBC drivers

Connect Python to SQL Server / Azure SQL

Execute SELECT queries

Practise INSERT, UPDATE and DELETE

Understand commit() and rollback()

Handle database exceptions

Complete Employee Database ETL project

## **27\. Day 21 – Next topic**

**Python for Azure Data Engineers – Day 21**

Topic: Python Logging, Debugging, Exception Handling and Monitoring.

Upcoming concepts:

1.  Python logging module.

2.  Logging levels: DEBUG, INFO, WARNING, ERROR and CRITICAL.

3.  File-based logging.

4.  Exception handling in ETL pipelines.

5.  Custom exceptions.

6.  Debugging Python applications.

7.  Log rotation.

8.  Monitoring ETL jobs.

9.  Practical Azure Data Engineering logging project.

**Today's key takeaway:** You learned how Python connects to SQL Server and Azure SQL, performs CRUD operations, handles transactions and extracts database records for an ETL pipeline.