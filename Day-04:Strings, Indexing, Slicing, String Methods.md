# **Day 4 – Python Strings, Indexing, Slicing and String Methods**

Day 4 of 30

Beginner Level

**Today's topics:** Strings, String Indexing, Negative Indexing, Slicing, String Concatenation, String Methods, String Formatting, Escape Characters, Regular Expressions and Real-Time Data Cleaning.

Welcome to Day 4 of your Python for Azure Data Engineer course.

In the previous three days, we learned:

| Day | Topics |
| --- | --- |
| Day 1 | Python Introduction, Variables and Data Types |
| Day 2 | Operators and Conditional Statements |
| Day 3 | for Loops, while Loops and Batch Processing |
| **Day 4** | **Strings, Indexing, Slicing and String Methods** |

Today we will focus on an especially important Data Engineering skill: **cleaning and manipulating text data**.

## **1\. Why are Strings Important for Azure Data Engineers?**

Imagine that you are working on an Azure Data Engineering project.

Your organization receives employee information from different source systems.

Some incoming records may look like this:

```plaintext
"  RAMESH KUMAR  "
"ramesh@gmail.com "
" Hyderabad "
"IT department"
"employee_data_2026.csv"
```

Before loading these records into Azure Data Lake Storage, you may need to:

-   Remove unnecessary spaces.

-   Convert names into the correct format.

-   Extract file extensions.

-   Convert text to uppercase or lowercase.

-   Replace incorrect characters.

-   Split full names into separate fields.

-   Validate email or filename patterns.

-   Standardize source-system values.

Python strings provide methods to perform these operations.

**Real-time Data Engineering applications:**

| Requirement | Python string operation |
| --- | --- |
| Clean employee names | `strip()`, `title()` |
| Normalize departments | `upper()`, `lower()` |
| Extract filenames | Indexing, slicing |
| Split full names | `split()` |
| Combine text fields | `join()` |
| Replace incorrect values | `replace()` |
| Validate file extensions | `endswith()` |
| Search within source data | `find()`, `in` |
| Validate text patterns | Regular expressions |

# **2\. What is a String in Python?**

A string is a sequence of characters enclosed within quotation marks.

Python supports three common ways to define strings.

### **A. Single quotes**

```
employee_name = 'Ramesh'

print(employee_name)
```

Output:

```plaintext
Ramesh
```

### **B. Double quotes**

```
employee_name = "Ramesh"

print(employee_name)
```

Output:

```plaintext
Ramesh
```

### **C. Triple quotes**

Triple quotes are useful for multiline strings and documentation strings.

```
message = """Welcome
to Python
for Azure Data Engineering"""

print(message)
```

Output:

```plaintext
Welcome
to Python
for Azure Data Engineering
```

### **Difference between single, double and triple quotes**

| Type | Syntax | Common use |
| --- | --- | --- |
| Single quotes | `'Python'` | Simple strings |
| Double quotes | `"Python"` | Simple strings |
| Triple single quotes | `'''Python'''` | Multiline strings |
| Triple double quotes | `"""Python"""` | Multiline strings and docstrings |

All four forms create Python strings.

## **3\. Check String Data Type**

We learned about `type()` on Day 1.

Let's apply it to strings.

```
employee_name = "Ramesh"

print(employee_name)
print(type(employee_name))
```

Output:

```plaintext
Ramesh
<class 'str'>
```

The `str` represents the string data type.

### **Real-time example**

```
employee_name = "Ramesh"
department = "Data Engineering"
email = "ramesh@gmail.com"
file_name = "employee_data.csv"

print(type(employee_name))
print(type(department))
print(type(email))
print(type(file_name))
```

All four variables have the `str` data type.

# **4\. String Indexing in Python**

String indexing is used to access individual characters from a string.

Python supports:

1.  Positive indexing.

2.  Negative indexing.

Consider this string:

```
name = "PYTHON"
```

The characters have the following indexes.

**Positive and negative indexing**

# **P**

0

\-6

# **Y**

1

\-5

# **T**

2

\-4

# **H**

3

\-3

# **O**

4

\-2

# **N**

5

\-1

Positive indexes start at 0.Negative indexes start at -1.

### **A. Positive indexing**

Positive indexing starts from zero.

Example:

```
name = "PYTHON"

print(name[0])
print(name[1])
print(name[2])
print(name[3])
print(name[4])
print(name[5])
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

Explanation:

| Expression | Result |
| --- | --- |
| `name[0]` | P |
| `name[1]` | Y |
| `name[2]` | T |
| `name[3]` | H |
| `name[4]` | O |
| `name[5]` | N |

### **B. Negative indexing**

Negative indexing starts from the right-hand side.

Example:

```
name = "PYTHON"

print(name[-1])
print(name[-2])
print(name[-3])
print(name[-4])
print(name[-5])
print(name[-6])
```

Output:

```plaintext
N
O
H
T
Y
P
```

Explanation:

| Expression | Result |
| --- | --- |
| `name[-1]` | N |
| `name[-2]` | O |
| `name[-3]` | H |
| `name[-4]` | T |
| `name[-5]` | Y |
| `name[-6]` | P |

### **Real-time Data Engineering example**

Suppose you receive a file named:

```
file_name = "employee_data.csv"
```

You want to access the final character.

```
file_name = "employee_data.csv"

print(file_name[-1])
```

Output:

```plaintext
v
```

You can also access the previous characters:

```
print(file_name[-3:])
```

Output:

```plaintext
csv
```

We will understand this expression in the next section.

# **5\. String Slicing in Python**

String slicing is used to extract a portion of a string.

It is one of the most frequently used string operations.

### **Syntax**

```
string[start:end:step]
```

Where:

-   `start` is the starting index.

-   `end` is the stopping index, which is excluded.

-   `step` specifies the number of positions to move.

The default values are:

-   Start: 0

-   End: string length

-   Step: 1

### **A. Basic slicing**

```
name = "PYTHON"

print(name[0:3])
```

Output:

```plaintext
PYT
```

Explanation:

Python starts at index 0 and stops before index 3.

### **B. Slice from the beginning**

```
name = "PYTHON"

print(name[:3])
```

Output:

```plaintext
PYT
```

When the start value is omitted, Python starts at index zero.

### **C. Slice until the end**

```
name = "PYTHON"

print(name[2:])
```

Output:

```plaintext
THON
```

### **D. Complete string**

```
name = "PYTHON"

print(name[:])
```

Output:

```plaintext
PYTHON
```

### **E. Negative slicing**

```
name = "PYTHON"

print(name[-4:])
```

Output:

```plaintext
THON
```

### **F. Extract the file extension**

```
file_name = "employee_data.csv"

extension = file_name[-3:]

print(extension)
```

Output:

```plaintext
csv
```

This works for this specific three-character extension, but it is not a reliable general approach for filenames containing extensions of different lengths. We will use `pathlib` later.

### **G. String slicing with step**

```
name = "PYTHON"

print(name[::2])
```

Output:

```plaintext
PTO
```

Python takes every second character.

### **H. Reverse a string**

```
name = "PYTHON"

print(name[::-1])
```

Output:

```plaintext
NOHTYP
```

This is a common Python interview question.

### **More slicing examples**

```
name = "AZUREDATAENGINEERING"

print(name[0:5])
print(name[5:9])
print(name[9:20])
```

Output:

```plaintext
AZURE
DATA
ENGINEERING
```

**Important:** Strings are immutable in Python. You can access and slice strings, but you cannot change an individual character by assigning to an index.

Example:

```
name = "PYTHON"

# This raises TypeError:
# name[0] = "J"
```

You can create a new string instead:

```
name = "PYTHON"

name = "J" + name[1:]

print(name)
```

Output:

```plaintext
JYTHON
```

# **6\. String Length Using len()**

The `len()` function returns the number of characters in a string.

### **Syntax**

```
len(variable)
```

Example:

```
name = "PYTHON"

print(len(name))
```

Output:

```plaintext
6
```

### **Real-time Data Engineering example**

Suppose you receive employee names from an API. You want to check the length of each name.

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun"]

for employee in employees:

    print(employee, ":", len(employee))
```

Output:

```plaintext
Ramesh : 6
Suresh : 6
Kiran : 5
Arun : 4
```

You can use this to identify missing or unusually short text fields, although the appropriate validation rule depends on the business requirement.

# **7\. String Concatenation**

String concatenation means combining two or more strings.

Python uses the `+` operator for concatenation.

### **Example 1: Combine two strings**

```
first_name = "Ramesh"
last_name = "Kumar"

full_name = first_name + last_name

print(full_name)
```

Output:

```plaintext
RameshKumar
```

Notice that there is no space between the names.

### **Example 2: Combine strings with spaces**

```
first_name = "Ramesh"
last_name = "Kumar"

full_name = first_name + " " + last_name

print(full_name)
```

Output:

```plaintext
Ramesh Kumar
```

### **Example 3: Combine multiple variables**

```
employee_name = "Ramesh"
department = "IT"
location = "Hyderabad"

employee_details = employee_name + " " + department + " " + location

print(employee_details)
```

Output:

```plaintext
Ramesh IT Hyderabad
```

### **Real-time Data Engineering example**

Suppose you want to construct a filename using a date and source name.

```
source_name = "employee"
file_date = "2026-12-21"
extension = ".csv"

file_name = source_name + "_" + file_date + extension

print(file_name)
```

Output:

```plaintext
employee_2026-12-21.csv
```

For larger applications, f-strings are usually easier to read.

# **8\. String Repetition**

The multiplication operator `*` repeats a string a specified number of times.

Example:

```
message = "Python "

print(message * 3)
```

Output:

```plaintext
Python Python Python
```

Another example:

```
separator = "-"

print(separator * 30)
```

Output:

```plaintext
------------------------------
```

This can be useful for formatting console output and logs.

# **9\. Important Python String Methods**

Python provides many built-in string methods to clean and manipulate text.

This is one of the most important topics for Data Engineers.

Let's learn them individually with examples.

## **9.1 upper()**

Converts all alphabetic characters into uppercase.

```
name = "ramesh kumar"

result = name.upper()

print(result)
```

Output:

```plaintext
RAMESH KUMAR
```

### **Data Engineering example**

```
department = "it"

department = department.upper()

print(department)
```

Output:

```plaintext
IT
```

This is useful when standardizing department names received from different source systems.

## **9.2 lower()**

Converts alphabetic characters into lowercase.

```
email = "RAMESH@GMAIL.COM"

result = email.lower()

print(result)
```

Output:

```plaintext
ramesh@gmail.com
```

### **Real-time example**

```
email = "RAMESH@GMAIL.COM"

email = email.strip().lower()

print(email)
```

Output:

```plaintext
ramesh@gmail.com
```

Notice that we can combine multiple methods.

## **9.3 capitalize()**

Converts the first character to uppercase and the remaining characters to lowercase.

```
name = "rAMESH kumar"

print(name.capitalize())
```

Output:

```plaintext
Ramesh kumar
```

## **9.4 title()**

Converts the first character of each word to uppercase.

```
name = "ramesh kumar"

print(name.title())
```

Output:

```plaintext
Ramesh Kumar
```

### **Real-time Data Engineering example**

```
employee_name = "  rAMESH kUMAR "

employee_name = employee_name.strip().title()

print(employee_name)
```

Output:

```plaintext
Ramesh Kumar
```

## **9.5 strip()**

Removes leading and trailing whitespace.

Example:

```
name = "   Ramesh Kumar   "

print(name.strip())
```

Output:

```plaintext
Ramesh Kumar
```

This is extremely useful when cleaning CSV and API data.

### **Real-time example**

```
employee_name = "   Ramesh   "

clean_name = employee_name.strip()

print(clean_name)
```

Output:

```plaintext
Ramesh
```

## **9.6 lstrip()**

Removes whitespace from the left side.

```
name = "   Ramesh   "

print(name.lstrip())
```

Output:

```plaintext
Ramesh
```

## **9.7 rstrip()**

Removes whitespace from the right side.

```
name = "   Ramesh   "

print(name.rstrip())
```

Output:

```plaintext
   Ramesh
```

### **Difference between strip(), lstrip() and rstrip()**

| Method | What it removes |
| --- | --- |
| `strip()` | Both leading and trailing whitespace |
| `lstrip()` | Leading whitespace |
| `rstrip()` | Trailing whitespace |

These methods return new strings. The original string is not modified.

## **9.8 replace()**

Replaces one text value with another.

Syntax:

```
string.replace(old_value, new_value)
```

Example:

```
department = "Data Science"

result = department.replace("Science", "Engineering")

print(result)
```

Output:

```plaintext
Data Engineering
```

### **Real-time Data Engineering example**

Suppose a source system sends a department value with an incorrect abbreviation.

```
department = "IT Dept."

department = department.replace("Dept.", "Department")

print(department)
```

Output:

```plaintext
IT Department
```

You can also limit the number of replacements.

```
text = "Python Python Python"

print(text.replace("Python", "Azure", 1))
```

Output:

```plaintext
Azure Python Python
```

## **9.9 split()**

Splits a string into a list based on a separator.

Syntax:

```
string.split(separator)
```

Example:

```
full_name = "Ramesh Kumar"

result = full_name.split()

print(result)
```

Output:

```plaintext
['Ramesh', 'Kumar']
```

### **Split using a comma**

```
data = "101,Ramesh,IT,65000"

result = data.split(",")

print(result)
```

Output:

```plaintext
['101', 'Ramesh', 'IT', '65000']
```

### **Real-time Data Engineering example**

Suppose employee information arrives as comma-separated text.

```
employee_data = "101,Ramesh,IT,65000"

employee_details = employee_data.split(",")

employee_id = employee_details[0]
employee_name = employee_details[1]
department = employee_details[2]
salary = employee_details[3]

print("Employee ID:", employee_id)
print("Employee Name:", employee_name)
print("Department:", department)
print("Salary:", salary)
```

Output:

```plaintext
Employee ID: 101
Employee Name: Ramesh
Department: IT
Salary: 65000
```

**Important:** `split(",")` is a basic illustration. For real CSV files containing quoted fields, commas inside values, or escaped quotes, use Python's built-in `csv` module. We will study file handling later.

## **9.10 join()**

The `join()` method combines multiple strings into one string.

Syntax:

```
separator.join(iterable)
```

Example:

```
employees = ["Ramesh", "Suresh", "Kiran"]

result = ",".join(employees)

print(result)
```

Output:

```plaintext
Ramesh,Suresh,Kiran
```

### **Join using a hyphen**

```
departments = ["IT", "HR", "Finance"]

result = "-".join(departments)

print(result)
```

Output:

```plaintext
IT-HR-Finance
```

### **Real-time Data Engineering example**

```
file_parts = ["employee", "data", "2026", "csv"]

file_name = "_".join(file_parts)

print(file_name)
```

Output:

```plaintext
employee_data_2026_csv
```

All elements supplied to `join()` must be strings. Convert non-string elements first when necessary.

## **9.11 find()**

The `find()` method returns the index of the first occurrence of a substring.

If the substring is not found, it returns `-1`.

Example:

```
message = "Python for Data Engineering"

result = message.find("Data")

print(result)
```

Output:

```plaintext
11
```

Another example:

```
message = "Python for Data Engineering"

print(message.find("Azure"))
```

Output:

```plaintext
-1
```

## **9.12 index()**

The `index()` method also finds a substring.

Example:

```
message = "Python for Data Engineering"

print(message.index("Data"))
```

Output:

```plaintext
11
```

### **Difference between find() and index()**

| Method | Substring not found |
| --- | --- |
| `find()` | Returns `-1` |
| `index()` | Raises `ValueError` |

Example:

```
message = "Python for Data Engineering"

print(message.find("Azure"))
```

Output:

```plaintext
-1
```

## **9.13 count()**

Counts how many times a substring appears.

```
message = "Python is useful for Python Data Engineering"

print(message.count("Python"))
```

Output:

```plaintext
2
```

### **Real-time example**

```
file_names = "employee.csv,customer.csv,orders.json"

print(file_names.count(".csv"))
```

Output:

```plaintext
2
```

## **9.14 startswith()**

Checks whether a string begins with specified text.

```
file_name = "employee_data.csv"

print(file_name.startswith("employee"))
```

Output:

```plaintext
True
```

## **9.15 endswith()**

Checks whether a string ends with specified text.

```
file_name = "employee_data.csv"

print(file_name.endswith(".csv"))
```

Output:

```plaintext
True
```

### **Real-time Data Engineering example**

```
file_name = "employee_data.parquet"

if file_name.endswith(".parquet"):
    print("Parquet file detected")
else:
    print("Different file format")
```

Output:

```plaintext
Parquet file detected
```

## **9.16 isdigit()**

Checks whether all characters are digits.

```
employee_id = "101"

print(employee_id.isdigit())
```

Output:

```plaintext
True
```

Example with text:

```
employee_id = "ABC101"

print(employee_id.isdigit())
```

Output:

```plaintext
False
```

This is useful when validating numeric identifiers stored as strings.

Note that `isdigit()` does not mean a string is a valid integer in every programming context. For example, some Unicode digit characters are also considered digits.

## **9.17 isalpha()**

Checks whether all characters are alphabetic.

```
employee_name = "Ramesh"

print(employee_name.isalpha())
```

Output:

```plaintext
True
```

A value containing spaces is not entirely alphabetic:

```
employee_name = "Ramesh Kumar"

print(employee_name.isalpha())
```

Output:

```plaintext
False
```

## **9.18 isalnum()**

Checks whether every character is alphabetic or numeric, with no spaces or punctuation.

```
employee_code = "EMP101"

print(employee_code.isalnum())
```

Output:

```plaintext
True
```

## **9.19 isspace()**

Checks whether all characters are whitespace.

```
value = "   "

print(value.isspace())
```

Output:

```plaintext
True
```

Example:

```
value = "Ramesh"

print(value.isspace())
```

Output:

```plaintext
False
```

## **9.20 partition()**

Splits a string into three parts around the first occurrence of a separator.

```
email = "ramesh@gmail.com"

result = email.partition("@")

print(result)
```

Output:

```plaintext
('ramesh', '@', 'gmail.com')
```

This is useful when extracting components from structured text.

# **10\. Important String Methods – Quick Reference**

Here is a consolidated reference for the string methods we learned.

| Method | Purpose | Example |
| --- | --- | --- |
| `upper()` | Convert to uppercase | `"python".upper()` |
| `lower()` | Convert to lowercase | `"PYTHON".lower()` |
| `capitalize()` | Capitalize first character | `"hello".capitalize()` |
| `title()` | Capitalize each word | `"hello world".title()` |
| `strip()` | Remove whitespace at both ends | `" x ".strip()` |
| `lstrip()` | Remove whitespace from left | `" x".lstrip()` |
| `rstrip()` | Remove whitespace from right | `"x ".rstrip()` |
| `replace()` | Replace text | `"IT".replace("IT","HR")` |
| `split()` | Split into a list | `"a,b".split(",")` |
| `join()` | Join strings | `",".join(["a","b"])` |
| `find()` | Find substring | `"Python".find("th")` |
| `index()` | Find substring | `"Python".index("th")` |
| `count()` | Count occurrences | `"aabb".count("a")` |
| `startswith()` | Check starting text | `"abc".startswith("a")` |
| `endswith()` | Check ending text | `"abc".endswith("c")` |
| `isdigit()` | Check digit characters | `"123".isdigit()` |
| `isalpha()` | Check alphabetic characters | `"abc".isalpha()` |
| `isalnum()` | Check alphanumeric characters | `"abc123".isalnum()` |
| `isspace()` | Check whitespace | `" ".isspace()` |
| `partition()` | Split into three parts | `"a@b".partition("@")` |

**Practical advice:** Do not try to memorize every string method in one day. Understand what each method does and practice the ones that appear most often in data cleaning: `strip()`, `lower()`, `upper()`, `replace()`, `split()`, `join()` and `startswith()`.

# **11\. String Formatting in Python**

String formatting is used to insert variable values into a text message.

Python provides three commonly used approaches.

1.  Using `+` concatenation.

2.  Using the `format()` method.

3.  Using f-strings.

## **11.1 String formatting using concatenation**

```
employee_name = "Ramesh"
department = "IT"

message = "Employee Name: " + employee_name + ", Department: " + department

print(message)
```

Output:

```plaintext
Employee Name: Ramesh, Department: IT
```

This works, but concatenating many values can become difficult to read.

## **11.2 Using format()**

The `format()` method inserts values into placeholders.

Example:

```
employee_name = "Ramesh"
department = "IT"

message = "Employee Name: {}, Department: {}".format(
    employee_name,
    department
)

print(message)
```

Output:

```plaintext
Employee Name: Ramesh, Department: IT
```

You can also use named placeholders:

```
message = "Employee: {name}, Department: {dept}".format(
    name="Ramesh",
    dept="IT"
)

print(message)
```

## **11.3 Using f-strings**

An f-string is a simple and readable method of inserting variable values into strings.

It was introduced in Python 3.6.

Syntax:

```
f"Text {variable}"
```

Example:

```
employee_name = "Ramesh"
department = "IT"

message = f"Employee Name: {employee_name}, Department: {department}"

print(message)
```

Output:

```plaintext
Employee Name: Ramesh, Department: IT
```

### **Real-time Data Engineering example**

```
source_name = "Employee_API"
target_name = "ADLS_Gen2"
record_count = 10000

message = f"Loaded {record_count} records from {source_name} to {target_name}"

print(message)
```

Output:

```plaintext
Loaded 10000 records from Employee_API to ADLS_Gen2
```

### **F-string with calculations**

```
total_records = 1000
processed_records = 950

remaining_records = total_records - processed_records

print(f"Remaining Records: {remaining_records}")
```

Output:

```plaintext
Remaining Records: 50
```

### **F-string with decimal formatting**

```
salary = 65000.5678

print(f"Salary: {salary:.2f}")
```

Output:

```plaintext
Salary: 65000.57
```

### **F-string with expressions**

```
source_count = 1000
target_count = 950

print(f"Count Difference: {source_count - target_count}")
```

Output:

```plaintext
Count Difference: 50
```

**Recommendation:** Use f-strings in your Python Data Engineering projects. They are readable and convenient for logs, messages and dynamically generated filenames.

# **12\. Escape Characters in Python Strings**

Escape characters are special characters that begin with a backslash (`\`).

They allow you to include special formatting inside a string.

| Escape character | Meaning |
| --- | --- |
| `\n` | New line |
| `\t` | Tab |
| `\\` | Backslash |
| `\'` | Single quote |
| `\"` | Double quote |

### **A. Newline –** `\n`

```
message = "Welcome to Python\nAzure Data Engineering"

print(message)
```

Output:

```plaintext
Welcome to Python
Azure Data Engineering
```

### **B. Tab –** `\t`

```
message = "Employee\tDepartment\tSalary"

print(message)
```

Output:

```plaintext
Employee    Department    Salary
```

### **C. Backslash –** `\\`

```
file_path = "C:\\Users\\Data\\employee.csv"

print(file_path)
```

Output:

```plaintext
C:\Users\Data\employee.csv
```

### **D. Single quote –** `\'`

```
message = 'Employee\'s details'

print(message)
```

Output:

```plaintext
Employee's details
```

### **Real-time Data Engineering example**

```
source_name = "HR_API"
target_name = "Azure_Data_Lake"
record_count = 1000

message = (
    f"Source: {source_name}\n"
    f"Target: {target_name}\n"
    f"Records: {record_count}"
)

print(message)
```

Output:

```plaintext
Source: HR_API
Target: Azure_Data_Lake
Records: 1000
```

# **13\. Raw Strings in Python**

A raw string tells Python not to interpret ordinary backslashes as escape sequences.

Use `r` before the opening quotation mark.

Example:

```
path = r"C:\Users\Data\employee.csv"

print(path)
```

Output:

```plaintext
C:\Users\Data\employee.csv
```

Raw strings are especially useful when working with:

-   Windows file paths.

-   Regular expressions.

-   Text patterns containing backslashes.

For Ubuntu paths, normal forward slashes are generally sufficient:

```
path = "/home/data/employee.csv"
```

# **14\. Regular Expressions (Regex) – Introduction**

Regular expressions are patterns used to search, match and replace text.

Python provides the built-in `re` module for regular expressions.

### **Why do Data Engineers use Regex?**

Common use cases include:

-   Validating text patterns.

-   Identifying email-like strings.

-   Extracting employee IDs.

-   Finding dates inside log messages.

-   Checking filename formats.

-   Removing unwanted text.

-   Extracting specific values from source data.

### **Step 1: Import the regex module**

```
import re
```

### **Step 2: Understand common regex symbols**

| Pattern | Meaning |
| --- | --- |
| `.` | Any character except newline by default |
| `\d` | A digit |
| `\D` | A non-digit |
| `\w` | A word character |
| `\s` | Whitespace |
| `\S` | Non-whitespace |
| `^` | Start of string |
| `$` | End of string |
| `+` | One or more repetitions |
| `*` | Zero or more repetitions |
| `?` | Zero or one occurrence |
| `{3}` | Exactly three repetitions |
| `[A-Z]` | Any uppercase English letter |
| `[0-9]` | Any digit from 0 to 9 |

### **Example 1: Find digits**

```
import re

text = "Employee ID is 101"

result = re.findall(r"\d", text)

print(result)
```

Output:

```plaintext
['1', '0', '1']
```

### **Example 2: Extract a complete number**

```
import re

text = "Employee ID is 101 and salary is 65000"

result = re.findall(r"\d+", text)

print(result)
```

Output:

```plaintext
['101', '65000']
```

Explanation:

-   `\d` matches a digit.

-   `+` matches one or more consecutive occurrences.

-   `findall()` returns all matching occurrences as a list.

### **Example 3: Search for a pattern**

```
import re

text = "Welcome to Azure Data Engineering"

result = re.search(r"Azure", text)

if result:
    print("Azure found")
else:
    print("Azure not found")
```

Output:

```plaintext
Azure found
```

### **Example 4: Replace text using Regex**

```
import re

text = "Employee ID: 101"

result = re.sub(r"\d+", "XXX", text)

print(result)
```

Output:

```plaintext
Employee ID: XXX
```

### **Example 5: Validate a simple date pattern**

```
import re

date = "2026-12-21"

pattern = r"^\d{4}-\d{2}-\d{2}$"

if re.fullmatch(pattern, date):
    print("Date matches the YYYY-MM-DD pattern")
else:
    print("Invalid date format")
```

Output:

```plaintext
Date matches the YYYY-MM-DD pattern
```

**Important:** This checks the format only. It does not prove that the date exists on the calendar. For actual date validation, use Python's `datetime` module.

### **Important Regex functions**

| Function | Purpose |
| --- | --- |
| `re.search()` | Finds the first matching location |
| `re.match()` | Checks for a match at the beginning |
| `re.fullmatch()` | Checks whether the entire string matches |
| `re.findall()` | Returns all matches |
| `re.sub()` | Replaces matching text |
| `re.split()` | Splits text using a pattern |

We will learn advanced Regex applications later in the course.

# **15\. Real-Time Data Engineering – Filename Processing**

One common responsibility of an Azure Data Engineer is processing files received from different source systems.

For example, your ADLS Gen2 landing folder may receive:

```plaintext
employee_data.csv
customer_data.json
orders_2026.parquet
sales_report.xlsx
```

You need to identify the file format before processing each file.

We can use Python strings to inspect filenames.

### **Example 1: Check file extensions**

```
file_names = [
    "employee_data.csv",
    "customer_data.json",
    "orders_2026.parquet",
    "sales_report.xlsx"
]

for file_name in file_names:

    if file_name.endswith(".csv"):
        print(file_name, "is a CSV file")

    elif file_name.endswith(".json"):
        print(file_name, "is a JSON file")

    elif file_name.endswith(".parquet"):
        print(file_name, "is a Parquet file")

    else:
        print(file_name, "has an unsupported format")
```

Output:

```plaintext
employee_data.csv is a CSV file
customer_data.json is a JSON file
orders_2026.parquet is a Parquet file
sales_report.xlsx has an unsupported format
```

### **Example 2: Extract filename using slicing**

```
file_name = "employee_data.csv"

print(file_name[:13])
```

Output:

```plaintext
employee_data
```

This works for this particular filename, but fixed positions are unreliable when filename lengths differ.

### **Better approach: Use Python pathlib**

Python provides the `pathlib` module to handle file paths and extensions more reliably.

```
from pathlib import Path

file_name = "employee_data.csv"

path = Path(file_name)

print("File Name:", path.name)
print("File Stem:", path.stem)
print("File Extension:", path.suffix)
```

Output:

```plaintext
File Name: employee_data.csv
File Stem: employee_data
File Extension: .csv
```

### **Example 3: Process multiple filenames**

```
from pathlib import Path

file_names = [
    "employee_data.csv",
    "customer_data.json",
    "orders_2026.parquet",
    "sales_report.xlsx"
]

supported_formats = [".csv", ".json", ".parquet"]

for file_name in file_names:

    extension = Path(file_name).suffix.lower()

    if extension in supported_formats:
        print("Supported:", file_name)

    else:
        print("Unsupported:", file_name)
```

**Azure connection:** In a real project, the filenames would come from an ADLS Gen2 directory listing rather than a hardcoded Python list. Azure SDK integration will be covered in Day 25 and Day 26.

# **16\. Mini Project 1 – Employee Data Cleaning Using Python Strings**

Day 4 Main Practical Project

**Project name:** Employee Data Cleaning and Standardization

### **Business scenario**

You are working as an Azure Data Engineer.

Your HR application sends employee records to the data lake.

However, the incoming data contains inconsistent formatting.

Example:

```plaintext
" RAMESH KUMAR "
"ramesh@gmail.com "
" it "
"65000"
```

You need to standardize the records before loading them into the next stage.

### **Project requirements**

1.  Remove leading and trailing spaces.

2.  Standardize employee names.

3.  Convert email addresses into lowercase.

4.  Convert departments into uppercase.

5.  Convert salary into a numeric value.

6.  Check missing employee names.

7.  Check invalid employee IDs.

8.  Separate valid and rejected records.

9.  Display processing statistics.

## **Step 1: Create the Ubuntu project directory**

```
mkdir -p ~/azure-data-engineering/day4
cd ~/azure-data-engineering/day4
```

## **Step 2: Create Python file**

```
nano employee_data_cleaning.py
```

## **Step 3: Write the complete Python program**

```
# Employee Data Cleaning Project
# Python for Azure Data Engineering

import re

print("EMPLOYEE DATA CLEANING")
print("======================")

# Raw employee data received from source system

employees = [
    {
        "id": "101",
        "name": "  RAMESH KUMAR  ",
        "email": " RAMESH@GMAIL.COM ",
        "department": " it ",
        "salary": "65000"
    },
    {
        "id": "102",
        "name": " suresh kumar ",
        "email": "SURESH@GMAIL.COM",
        "department": " hr ",
        "salary": "55000"
    },
    {
        "id": "ABC",
        "name": "Kiran",
        "email": "kiran@gmail.com",
        "department": "Finance",
        "salary": "60000"
    },
    {
        "id": "104",
        "name": "  ",
        "email": "arun@gmail.com",
        "department": "IT",
        "salary": "45000"
    },
    {
        "id": "105",
        "name": "Arun Kumar",
        "email": "arun@gmail.com",
        "department": " sales ",
        "salary": "50000"
    }
]

# Create result collections

cleaned_employees = []
rejected_employees = []

# Process employee records

for employee in employees:

    # Clean employee ID
    employee_id = employee["id"].strip()

    # Clean employee name
    employee_name = employee["name"].strip().title()

    # Clean email
    email = employee["email"].strip().lower()

    # Clean department
    department = employee["department"].strip().upper()

    # Clean salary
    salary_text = employee["salary"].strip()

    # Validate employee ID
    if not employee_id.isdigit():

        rejected_employees.append({
            "id": employee_id,
            "reason": "Invalid Employee ID"
        })

        continue

    # Validate employee name
    if not employee_name:

        rejected_employees.append({
            "id": employee_id,
            "reason": "Missing Employee Name"
        })

        continue

    # Validate email pattern (simple example)
    if not re.fullmatch(r"[^@\s]+@[^@\s]+\.[^@\s]+", email):

        rejected_employees.append({
            "id": employee_id,
            "reason": "Invalid Email Format"
        })

        continue

    # Validate salary
    if not salary_text.isdigit():

        rejected_employees.append({
            "id": employee_id,
            "reason": "Invalid Salary"
        })

        continue

    # Convert salary to integer
    salary = int(salary_text)

    # Create cleaned record
    cleaned_employee = {
        "id": int(employee_id),
        "name": employee_name,
        "email": email,
        "department": department,
        "salary": salary
    }

    cleaned_employees.append(cleaned_employee)

# Display cleaned data

print("\nCLEANED EMPLOYEE DATA")
print("=====================")

for employee in cleaned_employees:

    print(employee)

# Display rejected records

print("\nREJECTED EMPLOYEE RECORDS")
print("=========================")

for employee in rejected_employees:

    print(employee)

# Display final summary

print("\nPROCESSING SUMMARY")
print("==================")

print("Total Records:", len(employees))

print("Cleaned Records:", len(cleaned_employees))

print("Rejected Records:", len(rejected_employees))
```

## **Step 4: Execute the program**

```
python3 employee_data_cleaning.py
```

Expected output:

```plaintext
EMPLOYEE DATA CLEANING
======================

CLEANED EMPLOYEE DATA
=====================
{'id': 101, 'name': 'Ramesh Kumar',
 'email': 'ramesh@gmail.com',
 'department': 'IT', 'salary': 65000}

{'id': 102, 'name': 'Suresh Kumar',
 'email': 'suresh@gmail.com',
 'department': 'HR', 'salary': 55000}

{'id': 105, 'name': 'Arun Kumar',
 'email': 'arun@gmail.com',
 'department': 'SALES', 'salary': 50000}

REJECTED EMPLOYEE RECORDS
=========================
{'id': 'ABC', 'reason': 'Invalid Employee ID'}
{'id': '104', 'reason': 'Missing Employee Name'}

PROCESSING SUMMARY
==================
Total Records: 5
Cleaned Records: 3
Rejected Records: 2
```

## **Step 5: Understand the project architecture**

## **Text cleaning workflow**

**Raw HR Source Data**

Employee API or CSV file

**Python String Processing**

strip, title, lower, upper, replace and Regex

**Clean Data**

3 records

**Rejected Data**

2 records

**Future Azure Data Lake Storage**

Clean records and rejected records stored separately

### **Important concepts used in the project**

| Python concept | Project usage |
| --- | --- |
| `strip()` | Remove spaces |
| `title()` | Standardize employee names |
| `lower()` | Normalize email |
| `upper()` | Standardize department |
| `isdigit()` | Validate employee ID and salary |
| `re.fullmatch()` | Check basic email-like pattern |
| `int()` | Convert salary and ID |
| `for` loop | Process employee records |
| `continue` | Skip rejected records |
| `append()` | Store cleaned and rejected records |
| `len()` | Calculate processing statistics |

**Production consideration:** This project uses a deliberately simple email pattern and a basic list of dictionaries. Real production data cleansing needs stronger validation, explicit handling of null values, business-specific rules, appropriate logging, and duplicate detection. Also, `.title()` is not suitable for every personal name or naming convention.

# **17\. Mini Project 2 – File Format Identification**

**Scenario:** Your data lake receives several files, and you need to identify which ones can be processed.

### **Complete Python program**

Create:

```
nano file_format_check.py
```

Code:

```
from pathlib import Path

print("FILE FORMAT IDENTIFICATION")
print("==========================")

file_names = [
    "employee_data.csv",
    "customer_data.json",
    "orders_data.parquet",
    "sales_data.xlsx",
    "transactions.csv",
    "employee_data.txt"
]

supported_formats = [
    ".csv",
    ".json",
    ".parquet"
]

supported_files = []
unsupported_files = []

for file_name in file_names:

    extension = Path(file_name).suffix.lower()

    if extension in supported_formats:

        print(file_name, "- Supported")

        supported_files.append(file_name)

    else:

        print(file_name, "- Unsupported")

        unsupported_files.append(file_name)

print("\nFINAL SUMMARY")

print("Total Files:", len(file_names))

print("Supported Files:", len(supported_files))

print("Unsupported Files:", len(unsupported_files))
```

Run:

```
python3 file_format_check.py
```

Expected output:

```plaintext
FILE FORMAT IDENTIFICATION
==========================
employee_data.csv - Supported
customer_data.json - Supported
orders_data.parquet - Supported
sales_data.xlsx - Unsupported
transactions.csv - Supported
employee_data.txt - Unsupported

FINAL SUMMARY
Total Files: 6
Supported Files: 4
Unsupported Files: 2
```

**Azure connection:** This type of logic can be used after retrieving filenames from ADLS Gen2. Later, we will replace the sample filenames with actual files retrieved through the Azure SDK.

# **18\. Common String Errors and Troubleshooting**

Here are some common Python string errors.

| Error | Reason | Solution |
| --- | --- | --- |
| `IndexError` | Invalid string index | Check string length |
| `TypeError` | Trying to modify an immutable string | Create a new string |
| `AttributeError` | Calling a string method on the wrong data type | Check data type |
| `ValueError` | Invalid conversion | Validate before conversion |
| `TypeError` | Combining strings and numbers incorrectly | Use `str()` or f-strings |

### **Error 1: Invalid string indexing**

Incorrect:

```
name = "Python"

print(name[10])
```

This raises:

```plaintext
IndexError: string index out of range
```

Correct:

```
name = "Python"

if len(name) > 10:
    print(name[10])
else:
    print("Index does not exist")
```

### **Error 2: Modifying an immutable string**

Incorrect:

```
name = "PYTHON"

name[0] = "J"
```

This raises:

```plaintext
TypeError
```

Correct:

```
name = "PYTHON"

name = "J" + name[1:]

print(name)
```

### **Error 3: String and integer concatenation**

Incorrect:

```
employee_id = 101

message = "Employee ID: " + employee_id
```

This raises:

```plaintext
TypeError
```

Correct approach 1:

```
employee_id = 101

message = "Employee ID: " + str(employee_id)

print(message)
```

Correct approach 2:

```
employee_id = 101

print(f"Employee ID: {employee_id}")
```

### **Error 4: Calling string methods on an integer**

Incorrect:

```
employee_id = 101

print(employee_id.strip())
```

This raises an `AttributeError` because integers do not have a `strip()` method.

Correct:

```
employee_id = "101"

print(employee_id.strip())
```

# **19\. Day 4 Hands-on Practice Exercises**

Complete these exercises without immediately looking at the solutions.

10 Practical Assignments

### **Exercise 1 – String creation**

Create a string containing:

```
message = "Python for Azure Data Engineering"
```

Print the string and its data type.

### **Exercise 2 – Positive and negative indexing**

Using the following string:

```
name = "PYTHON"
```

Print:

-   First character.

-   Last character.

-   Third character.

-   Second-last character.

### **Exercise 3 – String slicing**

Using:

```
message = "AZUREDATAENGINEERING"
```

Extract:

-   `AZURE`

-   `DATA`

-   `ENGINEERING`

### **Exercise 4 – Reverse a string**

Reverse:

```
name = "PYTHON"
```

Expected output:

```plaintext
NOHTYP
```

### **Exercise 5 – String cleaning**

Clean the following employee name:

```
employee_name = "   rAMESH kUMAR   "
```

Expected output:

```plaintext
Ramesh Kumar
```

### **Exercise 6 – String splitting**

Convert:

```
employee_data = "101,Ramesh,IT,65000"
```

Into a list using `split()`.

Expected output:

```plaintext
['101', 'Ramesh', 'IT', '65000']
```

### **Exercise 7 – String joining**

Create the following list:

```
departments = ["IT", "HR", "Finance"]
```

Combine them using a hyphen.

Expected output:

```plaintext
IT-HR-Finance
```

### **Exercise 8 – File extension validation**

Create a Python program to check whether a filename ends with `.csv`, `.json` or `.parquet`.

### **Exercise 9 – Regex**

Extract all numbers from the following string:

```
text = "Employee ID 101 and Salary 65000"
```

Expected output:

```plaintext
['101', '65000']
```

### **Exercise 10 – Employee data cleaning**

Create a program that:

-   Removes extra spaces.

-   Converts employee names into title case.

-   Converts email addresses into lowercase.

-   Standardizes department names into uppercase.

-   Displays cleaned records.

## **Exercise Solutions**

Try solving each problem before opening its solution.

**Exercise 1 – String creation**

Show solution

**Exercise 2 – String indexing**

Show solution

**Exercise 3 – String slicing**

Show solution

**Exercise 4 – Reverse string**

Show solution

**Exercise 5 – Clean employee name**

Show solution

**Exercise 6 – String splitting**

Show solution

**Exercise 7 – String joining**

Show solution

**Exercise 8 – File extension validation**

Show solution

**Exercise 9 – Regex**

Show solution

**Exercise 10 – Employee data cleaning**

Show solution

# **20\. Day 4 Python Interview Questions and Answers**

These questions are useful for Python Developer and Azure Data Engineer interviews.

**Q1. What is a string in Python?**

A string is a sequence of Unicode characters enclosed within quotation marks.

**Q2. How do you create a string in Python?**

Using single, double or triple quotes.

```
name = "Python"
```

**Q3. Are Python strings mutable or immutable?**

Strings are immutable. Their characters cannot be changed in place after creation.

**Q4. What is string indexing?**

Indexing accesses individual characters using their positions.

**Q5. What is the difference between positive and negative indexing?**

Positive indexing starts at zero from the left. Negative indexing starts at -1 from the right.

**Q6. What is string slicing?**

Slicing extracts a portion of a string using start, end and step values.

```
name = "PYTHON"
print(name[0:3])
```

Output: `PYT`

**Q7. What is the purpose of len()?**

It returns the number of characters in a string.

**Q8. What is string concatenation?**

It combines multiple strings using the `+` operator.

**Q9. What is the difference between upper() and lower()?**

-   `upper()` converts alphabetic characters to uppercase.

-   `lower()` converts alphabetic characters to lowercase.

**Q10. What is the difference between strip(), lstrip() and rstrip()?**

-   `strip()` removes whitespace from both ends.

-   `lstrip()` removes whitespace from the left.

-   `rstrip()` removes whitespace from the right.

**Q11. What is the purpose of replace()?**

It replaces specified text with other text.

**Q12. What is the purpose of split()?**

It splits a string into a list based on a separator.

**Q13. What is the purpose of join()?**

It combines an iterable of strings into one string using a separator.

**Q14. What is the difference between find() and index()?**

`find()` returns -1 when no match is found. `index()` raises `ValueError`.

**Q15. What is the difference between startswith() and endswith()?**

-   `startswith()` checks the beginning of a string.

-   `endswith()` checks the ending of a string.

**Q16. What is an f-string?**

An f-string allows variable values and expressions to be inserted into a string.

```
name = "Ramesh"
print(f"Employee: {name}")
```

**Q17. What is Regex?**

Regex means Regular Expression. It is used to search, match, extract and replace text patterns.

**Q18. What is the purpose of the re module?**

Python's built-in `re` module provides functions for working with regular expressions.

**Q19. How do you extract numbers from a string using Python?**

```
import re

text = "Employee 101"

print(re.findall(r"\d+", text))
```

**Q20. How do you clean employee names received from an API?**

```
employee_name = "  rAMESH kUMAR  "

clean_name = employee_name.strip().title()

print(clean_name)
```

Output: `Ramesh Kumar`

# **21\. Day 4 Knowledge Assessment**

Test your understanding with 10 questions.

**Day 4 Python Quiz**

10 Questions

Choose one answer for each question.

**1****.** **Which data type represents text in Python?**

int

float

str

bool

**2****.** **What is the first index of a Python string?**

1

\-1

0

2

**3****.** **What does name\[-1\] return?**

First character

Last character

Second character

String length

**4****.** **Which expression reverses a string?**

name\[::-1\]

name\[0\]

name\[-1\]

name\[1:\]

**5****.** **Which method removes leading and trailing spaces?**

upper()

replace()

strip()

split()

**6****.** **Which method converts a string into a list based on a separator?**

join()

split()

find()

count()

**7****.** **Which method combines strings using a separator?**

strip()

split()

join()

index()

**8****.** **Which method checks whether a filename ends with .csv?**

startswith()

endswith()

find()

title()

**9****.** **Which Regex pattern matches one or more digits?**

\\w+

\\s+

\\d+

\[A-Z\]

**10****.** **Which module is used for regular expressions?**

csv

json

re

os

Submit Quiz

# **22\. Day 4 Homework Checklist**

Complete these tasks on your Ubuntu 24.04 environment.

**Daily practical checklist**

0 of 16 completed

0%

Practice single, double and triple quotes

Practice positive and negative indexing

Practice string slicing and reversing

Practice len() and concatenation

Practice upper(), lower(), title() and capitalize()

Practice strip(), lstrip() and rstrip()

Practice replace(), split() and join()

Practice find(), index() and count()

Practice startswith(), endswith() and isdigit()

Practice f-strings and escape characters

Practice Regex using the re module

Complete Employee Data Cleaning project

Complete File Format Identification project

Complete all 10 hands-on exercises

Revise 20 interview questions

Complete the Day 4 knowledge assessment

# **23\. What You Should Know After Day 4**

After completing today's training, you should be able to:

-   Extract individual characters from strings.

-   Extract portions of text using slicing.

-   Clean employee names and email addresses.

-   Standardize department information.

-   Split and combine source data.

-   Identify CSV, JSON and Parquet filenames.

-   Use regular expressions to find text patterns.

-   Create basic employee data cleaning programs.

These skills will help you later when working with Pandas, REST APIs, CSV files, JSON data and Azure Data Lake Storage.

# **24\. Day 5 Preview – Python Lists**

Next lesson

# **Day 5 – Python Lists and List Methods**

[Python Programming for Beginners – Day 8 - DEV Community](https://images.openai.com/static-rsc-4/ndqSwZqdJyKftIboeQS9JeQb15DCY7ZYU-caL32rnpkw0RPnQeSX_It-HxmwcsydzJnvLq5xrapno5ZeBW5eUmFQTHX3CXsAKz5gncfasoECdplCeLO2_LLpOKUFZmsNMT3gYFChmmGX3AUbzLNL8UOT4CTDy1HveyzpUs8eE2A?purpose=inline)

**Topics we will cover:**

1.  What are Python lists?

2.  Creating lists.

3.  Accessing list elements.

4.  Positive and negative indexing.

5.  List slicing.

6.  Updating list elements.

7.  Adding elements – append(), insert(), extend().

8.  Removing elements – remove(), pop(), clear().

9.  Sorting and reversing lists.

10.  List concatenation.

11.  Nested lists.

12.  Looping through lists.

13.  List comprehensions.

14.  Real-time employee record management.

15.  List-based data transformation mini-project.

16.  Interview questions and practical assignments.

**Day 5 practical goal**

Learn to manage collections of employee records, source files, database values and data pipeline configurations using Python lists.

**My recommendation:** Give extra attention to `strip()`, `split()`, `join()`, `replace()` and f-strings. These are particularly useful when handling inconsistent source data. Also, practice the employee cleaning project independently rather than simply copying the code.

When ready, type **Day 5** to continue your 30-day Python for Azure Data Engineer course.
