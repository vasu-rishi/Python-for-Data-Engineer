# **Python for Azure Data Engineers – Day 12 of 30**

**Topic: Lambda Functions,** `map()`**,** `filter()` **and** `reduce()`

Beginner to Intermediate

Hands-on Training

**Environment:** Ubuntu 24.04
**Language:** Python 3
**Workspace:** `~/azure-data-engineering/day12`
**Course:** Python for Azure Data Engineers

## **1\. Today's learning objectives**

By the end of Day 12, you will understand:

1.  What lambda functions are.

2.  Difference between normal functions and lambda functions.

3.  How to use `map()`.

4.  How to use `filter()`.

5.  How to use `reduce()`.

6.  How to combine lambda with lists and dictionaries.

7.  How to sort employee records using lambda.

8.  How to filter employee data based on salary.

9.  How to transform employee records using `map()`.

10.  How to build an employee data transformation application.

## **2\. What is a lambda function?**

A lambda function is a small anonymous function that can contain a single expression.

Unlike a normal function, it does not require the `def` keyword or a function name.

**Syntax:**

```
lambda arguments: expression
```

Example:

```
result = lambda a, b: a + b

print(result(10, 20))
```

Output:

```plaintext
30
```

Explanation:

-   `lambda` defines an anonymous function.

-   `a, b` are arguments.

-   `a + b` is the expression.

-   `result(10, 20)` executes the function.

### **Normal function vs lambda function**

**Normal function:**

```
def add(a, b):

    return a + b

print(add(10, 20))
```

**Lambda function:**

```
add = lambda a, b: a + b

print(add(10, 20))
```

Both produce:

```plaintext
30
```

### **Difference**

| Normal function | Lambda function |
| --- | --- |
| Uses `def` | Uses `lambda` |
| Has a function name | Usually anonymous |
| Can contain multiple statements | Contains one expression |
| Can use multiple return paths | Returns the expression value |
| Better for complex logic | Better for short operations |

**When should you use lambda?**

Use lambda when you need a short function for sorting, filtering or transforming data.

Avoid lambda when the logic becomes complicated. Use a normal function for readability.

## **3\. Lambda function with different examples**

### **Example 1: Addition**

```
add = lambda a, b: a + b

print(add(10, 20))
```

Output:

```plaintext
30
```

### **Example 2: Multiplication**

```
multiply = lambda a, b: a * b

print(multiply(10, 5))
```

Output:

```plaintext
50
```

### **Example 3: Square of a number**

```
square = lambda x: x * x

print(square(5))
```

Output:

```plaintext
25
```

### **Example 4: Check even or odd**

```
check = lambda x: "Even" if x % 2 == 0 else "Odd"

print(check(10))
print(check(7))
```

Output:

```plaintext
Even
Odd
```

### **Example 5: Find the largest number**

```
largest = lambda a, b: a if a > b else b

print(largest(100, 200))
```

Output:

```plaintext
200
```

### **Example 6: Calculate employee annual salary**

```
annual_salary = lambda salary: salary * 12

print(annual_salary(50000))
```

Output:

```plaintext
600000
```

**Azure Data Engineering use case:** You can use a lambda expression to calculate derived values such as annual salary, tax estimates or transaction totals while transforming records.

## **4\. What is map() in Python?**

The `map()` function applies a function to every item in an iterable.

It returns a map iterator, which can be converted into a list or another iterable.

**Syntax:**

```
map(function, iterable)
```

### **Example 1: Square all numbers**

```
numbers = [1, 2, 3, 4, 5]

result = map(lambda x: x * x, numbers)

print(list(result))
```

Output:

```plaintext
[1, 4, 9, 16, 25]
```

Explanation:

-   `numbers` contains five values.

-   `lambda x: x * x` calculates the square.

-   `map()` applies the function to every value.

-   `list()` converts the iterator into a list.

### **Example 2: Add 10 to every number**

```
numbers = [10, 20, 30, 40, 50]

result = map(lambda x: x + 10, numbers)

print(list(result))
```

Output:

```plaintext
[20, 30, 40, 50, 60]
```

### **Example 3: Convert employee names to uppercase**

```
employees = ["ravi", "kiran", "priya", "arun"]

result = map(lambda name: name.upper(), employees)

print(list(result))
```

Output:

```plaintext
['RAVI', 'KIRAN', 'PRIYA', 'ARUN']
```

### **Example 4: Calculate annual salaries**

```
salaries = [30000, 40000, 50000, 60000]

result = map(lambda salary: salary * 12, salaries)

print(list(result))
```

Output:

```plaintext
[360000, 480000, 600000, 720000]
```

### **Example 5: Map with two lists**

You can pass multiple iterables to `map()` when the function accepts the corresponding number of arguments.

```
list1 = [10, 20, 30]

list2 = [1, 2, 3]

result = map(lambda a, b: a + b, list1, list2)

print(list(result))
```

Output:

```plaintext
[11, 22, 33]
```

**Important:** When multiple iterables are passed, `map()` stops when the shortest iterable is exhausted.

## **5\. What is filter() in Python?**

The `filter()` function selects items from an iterable based on a condition.

It returns only those items for which the function evaluates to `True`.

**Syntax:**

```
filter(function, iterable)
```

### **Example 1: Filter even numbers**

```
numbers = [1, 2, 3, 4, 5, 6, 7, 8]

result = filter(lambda x: x % 2 == 0, numbers)

print(list(result))
```

Output:

```plaintext
[2, 4, 6, 8]
```

### **Example 2: Filter odd numbers**

```
numbers = [1, 2, 3, 4, 5, 6, 7, 8]

result = filter(lambda x: x % 2 != 0, numbers)

print(list(result))
```

Output:

```plaintext
[1, 3, 5, 7]
```

### **Example 3: Filter employees earning more than ₹50,000**

```
salaries = [30000, 45000, 50000, 65000, 80000]

result = filter(lambda salary: salary > 50000, salaries)

print(list(result))
```

Output:

```plaintext
[65000, 80000]
```

### **Example 4: Filter employee names**

```
employees = ["Ravi", "Kiran", "Priya", "Arun"]

result = filter(lambda name: len(name) > 4, employees)

print(list(result))
```

Output:

```plaintext
['Kiran', 'Priya']
```

### **Example 5: Filter active employees**

```
employees = [
    {"name": "Ravi", "status": "active"},
    {"name": "Kiran", "status": "inactive"},
    {"name": "Priya", "status": "active"},
    {"name": "Arun", "status": "inactive"}
]

result = filter(
    lambda emp: emp["status"] == "active",
    employees
)

print(list(result))
```

Output:

```plaintext
[
    {'name': 'Ravi', 'status': 'active'},
    {'name': 'Priya', 'status': 'active'}
]
```

**Azure Data Engineering use case:** Filtering is useful for selecting valid records, active employees, completed transactions or records that meet business conditions.

## **6\. Difference between map() and filter()**

This is an important Python interview question.

| map() | filter() |
| --- | --- |
| Transforms each item | Selects matching items |
| Applies a function to all items | Keeps items where condition is true |
| Output can have one result per input | Output can contain fewer items |
| Example: calculate annual salary | Example: select salary above ₹50,000 |

### **Compare both functions**

```
numbers = [1, 2, 3, 4, 5, 6]

# Map: square each number

result1 = map(lambda x: x * x, numbers)

print("Map:", list(result1))

# Filter: select even numbers

result2 = filter(lambda x: x % 2 == 0, numbers)

print("Filter:", list(result2))
```

Output:

```plaintext
Map: [1, 4, 9, 16, 25, 36]

Filter: [2, 4, 6]
```

## **7\. What is reduce() in Python?**

The `reduce()` function repeatedly applies a function to items in an iterable and combines them into a single result.

It is available in the `functools` module.

**Syntax:**

```
from functools import reduce

reduce(function, iterable)
```

### **Example 1: Add all numbers**

```
from functools import reduce

numbers = [10, 20, 30, 40, 50]

result = reduce(lambda a, b: a + b, numbers)

print(result)
```

Output:

```plaintext
150
```

Explanation:

```plaintext
10 + 20 = 30

30 + 30 = 60

60 + 40 = 100

100 + 50 = 150
```

### **Example 2: Multiply all numbers**

```
from functools import reduce

numbers = [1, 2, 3, 4, 5]

result = reduce(lambda a, b: a * b, numbers)

print(result)
```

Output:

```plaintext
120
```

### **Example 3: Find the largest number**

```
from functools import reduce

numbers = [10, 50, 20, 80, 30]

result = reduce(
    lambda a, b: a if a > b else b,
    numbers
)

print(result)
```

Output:

```plaintext
80
```

### **Example 4: Calculate total employee salary**

```
from functools import reduce

salaries = [30000, 40000, 50000, 60000]

total = reduce(
    lambda a, b: a + b,
    salaries,
    0
)

print("Total Salary:", total)
```

Output:

```plaintext
Total Salary: 180000
```

The third argument `0` is the initial accumulator value.

**Best practice:** For a simple sum, Python's built-in `sum()` is generally clearer than `reduce()`.

```
salaries = [30000, 40000, 50000, 60000]

print(sum(salaries))
```

## **8\. Difference between map(), filter() and reduce()**

| Function | Purpose | Example |
| --- | --- | --- |
| `map()` | Transform values | Multiply salary by 12 |
| `filter()` | Select values | Salary above ₹50,000 |
| `reduce()` | Combine values | Calculate total salary |

### **Simple example using all three**

```
from functools import reduce

numbers = [10, 20, 30, 40, 50, 60]

# Transform all values

mapped = list(
    map(lambda x: x * 2, numbers)
)

print("Map:", mapped)

# Select values greater than 50

filtered = list(
    filter(lambda x: x > 50, mapped)
)

print("Filter:", filtered)

# Calculate total

total = reduce(
    lambda a, b: a + b,
    filtered,
    0
)

print("Reduce:", total)
```

Output:

```plaintext
Map: [20, 40, 60, 80, 100, 120]

Filter: [60, 80, 100, 120]

Reduce: 360
```

## **9\. Lambda with Python dictionaries**

In data engineering, employee and transaction records are often represented as dictionaries.

Example:

```
employees = [
    {"id": 101, "name": "Ravi", "salary": 50000},
    {"id": 102, "name": "Kiran", "salary": 65000},
    {"id": 103, "name": "Priya", "salary": 70000},
    {"id": 104, "name": "Arun", "salary": 40000}
]
```

### **Example 1: Extract employee names using map()**

```
names = list(
    map(lambda emp: emp["name"], employees)
)

print(names)
```

Output:

```plaintext
['Ravi', 'Kiran', 'Priya', 'Arun']
```

### **Example 2: Filter employees with salary above ₹50,000**

```
high_salary = list(
    filter(lambda emp: emp["salary"] > 50000, employees)
)

print(high_salary)
```

Output:

```plaintext
[
    {'id': 102, 'name': 'Kiran', 'salary': 65000},
    {'id': 103, 'name': 'Priya', 'salary': 70000}
]
```

### **Example 3: Calculate annual salary using map()**

```
annual = list(
    map(
        lambda emp: {
            "name": emp["name"],
            "annual_salary": emp["salary"] * 12
        },
        employees
    )
)

for emp in annual:
    print(emp)
```

Output:

```plaintext
{'name': 'Ravi', 'annual_salary': 600000}
{'name': 'Kiran', 'annual_salary': 780000}
{'name': 'Priya', 'annual_salary': 840000}
{'name': 'Arun', 'annual_salary': 480000}
```

### **Example 4: Sort employees by salary**

```
sorted_employees = sorted(
    employees,
    key=lambda emp: emp["salary"]
)

for emp in sorted_employees:
    print(emp)
```

Output:

```plaintext
{'id': 104, 'name': 'Arun', 'salary': 40000}
{'id': 101, 'name': 'Ravi', 'salary': 50000}
{'id': 102, 'name': 'Kiran', 'salary': 65000}
{'id': 103, 'name': 'Priya', 'salary': 70000}
```

### **Sort in descending order**

```
sorted_employees = sorted(
    employees,
    key=lambda emp: emp["salary"],
    reverse=True
)

for emp in sorted_employees:
    print(emp)
```

Output:

```plaintext
{'id': 103, 'name': 'Priya', 'salary': 70000}
{'id': 102, 'name': 'Kiran', 'salary': 65000}
{'id': 101, 'name': 'Ravi', 'salary': 50000}
{'id': 104, 'name': 'Arun', 'salary': 40000}
```

## **10\. Understanding list comprehensions vs map() and filter()**

Python provides another way to transform and filter data: list comprehensions.

### **Using map()**

```
numbers = [1, 2, 3, 4, 5]

result = list(
    map(lambda x: x * 2, numbers)
)

print(result)
```

### **Using list comprehension**

```
numbers = [1, 2, 3, 4, 5]

result = [x * 2 for x in numbers]

print(result)
```

Both produce:

```plaintext
[2, 4, 6, 8, 10]
```

### **Using filter()**

```
numbers = [1, 2, 3, 4, 5, 6]

result = list(
    filter(lambda x: x % 2 == 0, numbers)
)

print(result)
```

### **Using list comprehension**

```
numbers = [1, 2, 3, 4, 5, 6]

result = [x for x in numbers if x % 2 == 0]

print(result)
```

Both produce:

```plaintext
[2, 4, 6]
```

**Interview point:** List comprehensions are often easier to read for straightforward transformations and filtering. `map()` and `filter()` are useful when working with reusable functions or functional programming patterns.

# **11\. Mini Project – Employee Data Transformation System**

Real-time Data Engineering Project

### **Project objective**

Build an employee data transformation application using:

-   Lambda functions.

-   `map()`.

-   `filter()`.

-   `reduce()`.

-   Python dictionaries.

-   JSON file handling.

### **Application requirements**

1.  Store employee records.

2.  Extract employee names.

3.  Calculate annual salary.

4.  Filter high-salary employees.

5.  Calculate total salary.

6.  Calculate average salary.

7.  Sort employees by salary.

8.  Save transformed data to JSON.

### **Step 1: Create project directory**

```
cd ~/azure-data-engineering/day12

mkdir -p employee_transformation

cd employee_transformation
```

Create files:

```
touch main.py
touch employees.json
```

Project structure:

```plaintext
employee_transformation/
│
├── main.py
└── employees.json
```

### **Step 2: Create employees.json**

```
nano employees.json
```

Add:

```
[
    {
        "id": 101,
        "name": "Ravi",
        "department": "IT",
        "salary": 50000
    },
    {
        "id": 102,
        "name": "Kiran",
        "department": "HR",
        "salary": 65000
    },
    {
        "id": 103,
        "name": "Priya",
        "department": "Finance",
        "salary": 70000
    },
    {
        "id": 104,
        "name": "Arun",
        "department": "IT",
        "salary": 40000
    },
    {
        "id": 105,
        "name": "Suresh",
        "department": "Operations",
        "salary": 80000
    }
]
```

### **Step 3: Create main.py**

```
nano main.py
```

Add:

```
import json

from functools import reduce

# Step 1: Read employee data

with open("employees.json", "r", encoding="utf-8") as file:

    employees = json.load(file)

# Step 2: Extract employee names

names = list(
    map(lambda emp: emp["name"], employees)
)

print("\nEmployee Names:")

print(names)

# Step 3: Calculate annual salaries

annual_salary = list(
    map(
        lambda emp: {
            "name": emp["name"],
            "annual_salary": emp["salary"] * 12
        },
        employees
    )
)

print("\nAnnual Salaries:")

for emp in annual_salary:

    print(emp)

# Step 4: Filter employees with salary above 50000

high_salary = list(
    filter(
        lambda emp: emp["salary"] > 50000,
        employees
    )
)

print("\nHigh Salary Employees:")

for emp in high_salary:

    print(emp)

# Step 5: Calculate total salary

total_salary = reduce(
    lambda a, b: a + b,
    map(lambda emp: emp["salary"], employees),
    0
)

print("\nTotal Monthly Salary:", total_salary)

# Step 6: Calculate average salary

average_salary = total_salary / len(employees)

print("Average Monthly Salary:", average_salary)

# Step 7: Sort employees by salary

sorted_employees = sorted(
    employees,
    key=lambda emp: emp["salary"],
    reverse=True
)

print("\nEmployees Sorted by Salary:")

for emp in sorted_employees:

    print(emp)

# Step 8: Save transformed employee data

with open("transformed_employees.json", "w", encoding="utf-8") as file:

    json.dump(
        annual_salary,
        file,
        indent=4
    )

print("\nTransformed data saved successfully")
```

### **Step 4: Execute the project**

```
python3 main.py
```

### **Expected output**

```plaintext
Employee Names:

['Ravi', 'Kiran', 'Priya', 'Arun', 'Suresh']

Annual Salaries:

{'name': 'Ravi', 'annual_salary': 600000}
{'name': 'Kiran', 'annual_salary': 780000}
{'name': 'Priya', 'annual_salary': 840000}
{'name': 'Arun', 'annual_salary': 480000}
{'name': 'Suresh', 'annual_salary': 960000}

High Salary Employees:

{'id': 102, 'name': 'Kiran', 'department': 'HR', 'salary': 65000}
{'id': 103, 'name': 'Priya', 'department': 'Finance', 'salary': 70000}
{'id': 105, 'name': 'Suresh', 'department': 'Operations', 'salary': 80000}

Total Monthly Salary: 305000

Average Monthly Salary: 61000.0

Transformed data saved successfully
```

### **Step 5: Verify output JSON**

```
cat transformed_employees.json
```

Expected:

```
[
    {
        "name": "Ravi",
        "annual_salary": 600000
    },
    {
        "name": "Kiran",
        "annual_salary": 780000
    },
    {
        "name": "Priya",
        "annual_salary": 840000
    },
    {
        "name": "Arun",
        "annual_salary": 480000
    },
    {
        "name": "Suresh",
        "annual_salary": 960000
    }
]
```

### **Step 6: Verify project files**

```
ls -l
```

Expected:

```plaintext
employees.json
main.py
transformed_employees.json
```

## **12\. How these functions are used in Azure Data Engineering**

Consider a real-time employee data pipeline.

Your organization receives employee data from an HR API and stores it in Azure Data Lake Storage Gen2.

You need to:

1.  Read employee records.

2.  Convert employee names to uppercase.

3.  Calculate annual salary.

4.  Filter employees based on business rules.

5.  Calculate total salary.

6.  Save processed records to ADLS Gen2.

### **Data pipeline architecture**

**HR System / REST API**

**Python Data Ingestion**

**map()**

Transform

**filter()**

Select

**reduce()**

Aggregate

**Azure Data Lake Storage Gen2**

Store transformed data

**Azure Data Factory / Analytics**

### **Example: Python transformation logic**

```
employees = [
    {"name": "Ravi", "salary": 50000},
    {"name": "Kiran", "salary": 65000},
    {"name": "Priya", "salary": 70000}
]

# Transform employee names

names = list(
    map(
        lambda emp: emp["name"].upper(),
        employees
    )
)

# Filter high-salary employees

high_salary = list(
    filter(
        lambda emp: emp["salary"] > 50000,
        employees
    )
)

print("Employee Names:", names)

print("High Salary:", high_salary)
```

Output:

```plaintext
Employee Names: ['RAVI', 'KIRAN', 'PRIYA']

High Salary: [
    {'name': 'Kiran', 'salary': 65000},
    {'name': 'Priya', 'salary': 70000}
]
```

**Important Azure concept:** These are Python data transformation techniques. In large-scale data engineering projects, you may use PySpark DataFrame transformations for distributed processing rather than loading an entire large dataset into a Python list.

## **13\. Common mistakes and troubleshooting**

| Mistake | Reason | Solution |
| --- | --- | --- |
| Forgetting `list()` | `map()` returns an iterator | Use `list(map(...))` to display all results |
| Forgetting `functools` | `reduce()` is not a built-in | Import using `from functools import reduce` |
| Using `=` instead of `==` | Incorrect comparison | Use `==` inside conditions |
| Missing dictionary key | Key does not exist | Validate data or use `.get()` |
| Using complicated lambda | Difficult to maintain | Use a normal function |
| Dividing by zero | Empty employee list | Check `if employees` before calculating average |

### **Example: Avoid division by zero**

```
employees = []

if employees:

    average = sum(
        emp["salary"] for emp in employees
    ) / len(employees)

    print(average)

else:

    print("No employee records available")
```

Output:

```plaintext
No employee records available
```

## **14\. Hands-on exercises**

Complete these exercises independently.

1.  Create a lambda function to subtract two numbers.

2.  Create a lambda function to calculate the cube of a number.

3.  Use `map()` to multiply all numbers by 5.

4.  Use `map()` to convert employee names into uppercase.

5.  Use `filter()` to select even numbers.

6.  Use `filter()` to select salaries greater than ₹60,000.

7.  Use `reduce()` to calculate the sum of all numbers.

8.  Use `reduce()` to find the largest number.

9.  Sort employee records by salary in ascending order.

10.  Sort employee records by name alphabetically.

11.  Use `map()` to calculate annual salaries.

12.  Use `filter()` to select employees from the IT department.

13.  Combine `map()` and `filter()` to extract annual salaries for high-paid employees.

14.  Use `reduce()` to calculate total monthly employee salary.

15.  Save transformed employee records into a JSON file.

### **Exercise solutions**

**Exercise 1 – Subtract two numbers**

```
subtract = lambda a, b: a - b

print(subtract(50, 20))
```

Output:

```plaintext
30
```

**Exercise 2 – Cube of a number**

```
cube = lambda x: x ** 3

print(cube(5))
```

Output:

```plaintext
125
```

**Exercise 3 – Multiply values by 5**

```
numbers = [1, 2, 3, 4, 5]

result = list(
    map(lambda x: x * 5, numbers)
)

print(result)
```

Output:

```plaintext
[5, 10, 15, 20, 25]
```

**Exercise 4 – Select even numbers**

```
numbers = [1, 2, 3, 4, 5, 6]

result = list(
    filter(lambda x: x % 2 == 0, numbers)
)

print(result)
```

Output:

```plaintext
[2, 4, 6]
```

**Exercise 5 – Calculate sum using reduce()**

```
from functools import reduce

numbers = [10, 20, 30, 40]

result = reduce(
    lambda a, b: a + b,
    numbers,
    0
)

print(result)
```

Output:

```plaintext
100
```

**Exercise 6 – Sort employee salaries**

```
employees = [
    {"name": "Ravi", "salary": 50000},
    {"name": "Kiran", "salary": 65000},
    {"name": "Priya", "salary": 70000}
]

result = sorted(
    employees,
    key=lambda emp: emp["salary"]
)

print(result)
```

**Exercise 7 – Filter IT employees**

```
employees = [
    {"name": "Ravi", "department": "IT"},
    {"name": "Kiran", "department": "HR"},
    {"name": "Priya", "department": "IT"}
]

result = list(
    filter(
        lambda emp: emp["department"] == "IT",
        employees
    )
)

print(result)
```

Output:

```plaintext
[
    {'name': 'Ravi', 'department': 'IT'},
    {'name': 'Priya', 'department': 'IT'}
]
```

## **15\. Python interview questions and answers**

**1\. What is a lambda function?**

A lambda function is an anonymous function that contains a single expression.

**2\. What is the syntax of lambda?**

```
lambda arguments: expression
```

**3\. What is the difference between lambda and def?**

`def` defines a named function with a statement block, while lambda creates an anonymous function with a single expression.

**4\. What is map()?**

`map()` applies a function to each item in an iterable.

**5\. What is filter()?**

`filter()` selects items that satisfy a given condition.

**6\. What is reduce()?**

`reduce()` repeatedly combines iterable elements into one accumulated result.

**7\. Which module contains reduce()?**

The `functools` module.

**8\. What does map() return?**

A map iterator.

**9\. What does filter() return?**

A filter iterator.

**10\. Can lambda contain multiple statements?**

No. A lambda function contains a single expression, although that expression can be complex.

**11\. Can lambda be used with map()?**

Yes. Lambda is commonly used with map to transform values.

**12\. Can lambda be used with filter()?**

Yes. Lambda can define the condition used by filter.

**13\. What is the difference between map and filter?**

Map transforms items; filter selects items.

**14\. What is the difference between filter and reduce?**

Filter selects matching items; reduce combines items into an accumulated result.

**15\. How do you sort a list using lambda?**

Use the `key` argument of `sorted()`:

```
sorted(numbers, key=lambda x: x)
```

**16\. How do you sort employee dictionaries by salary?**

```
sorted(
    employees,
    key=lambda emp: emp["salary"]
)
```

**17\. Can map() accept multiple lists?**

Yes. The function must accept the corresponding number of arguments. Processing stops at the shortest iterable.

**18\. What happens when filter() returns no matching records?**

It returns an empty filter iterator.

**19\. Why use list() with map() and filter()?**

To materialize their results as a list that can be displayed, indexed or reused.

**20\. How are map and filter useful in Azure Data Engineering?**

They help transform and select records during Python-based data ingestion and processing.

## **16\. Day 12 knowledge test**

**Day 12 quiz**

0/8 answered

**1****.** **Which keyword creates an anonymous function?**

def

lambda

class

return

**2****.** **Which function transforms every item in an iterable?**

filter()

reduce()

map()

sorted()

**3****.** **Which function selects records based on a condition?**

map()

filter()

reduce()

sum()

**4****.** **Where is reduce() available?**

os

sys

functools

json

**5****.** **What does map() return?**

A map iterator

An integer

A dictionary

A string

**6****.** **Which expression calculates the square of x?**

lambda x: x + x

lambda x: x \* x

lambda x: x / x

lambda x: x - x

**7****.** **Which function sorts employee dictionaries by salary?**

filter()

reduce()

sorted() with key

print()

**8****.** **What does reduce() normally produce?**

A filtered list

An accumulated result

A class

A file

Submit answers

## **17\. Day 12 homework**

**Assignment: Employee Salary Analytics Using Python**

Create an application that processes employee records.

Input data:

```
employees = [
    {"id": 101, "name": "Ravi", "department": "IT", "salary": 50000},
    {"id": 102, "name": "Kiran", "department": "HR", "salary": 65000},
    {"id": 103, "name": "Priya", "department": "IT", "salary": 70000},
    {"id": 104, "name": "Arun", "department": "Finance", "salary": 40000},
    {"id": 105, "name": "Suresh", "department": "IT", "salary": 80000}
]
```

Your application should:

1.  Display all employee names using `map()`.

2.  Convert employee names into uppercase using `map()`.

3.  Filter employees from the IT department.

4.  Filter employees with salaries above ₹60,000.

5.  Calculate annual salary using `map()`.

6.  Sort employees by salary in descending order.

7.  Calculate total salary using `reduce()`.

8.  Calculate average salary.

9.  Find the highest-paid employee.

10.  Save the final transformed data into a JSON file.

**Expected result:**

-   Total monthly salary: ₹305,000.

-   Average monthly salary: ₹61,000.

-   Highest-paid employee: Suresh.

-   Highest monthly salary: ₹80,000.

## **18\. Day 12 revision**

| Topic | Key point |
| --- | --- |
| Lambda | Anonymous function |
| `map()` | Transform every item |
| `filter()` | Select matching items |
| `reduce()` | Combine items into one result |
| `sorted()` | Sort iterable values |
| `key` | Defines the sorting criterion |
| `reverse=True` | Sort in descending order |
| `functools` | Module containing reduce |
| List comprehension | Concise transformation and filtering |

## **19\. Day 13 preview**

**Topic: Python File Handling – Advanced Read, Write, Append and Process Files**

Tomorrow's topics:

1.  Understanding file handling in Python.

2.  Opening and closing files.

3.  Read, write and append modes.

4.  Using `open()` and `with open()`.

5.  Reading text files line by line.

6.  Processing CSV files.

7.  Processing JSON files.

8.  Reading and writing employee records.

9.  Handling missing files and file permissions.

10.  Building a practical employee data file-processing project.

**Day 12 practical target**

Before moving to Day 13, make sure you can independently:

-   Write lambda functions.

-   Transform records using `map()`.

-   Filter records using `filter()`.

-   Aggregate values using `reduce()`.

-   Sort employee dictionaries using `sorted()`.

-   Build the Employee Data Transformation project.

**Recommended practice:** Modify the mini-project to filter employees earning above ₹70,000 and calculate their combined annual salary.
