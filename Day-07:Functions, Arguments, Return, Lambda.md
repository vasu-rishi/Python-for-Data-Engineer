# **Python for Azure Data Engineers – Day 7**

Day 7 of 30

Beginner to Intermediate

**Today's Topic: Python Functions, Arguments, Return Statements and Lambda Functions**

**Environment:** Ubuntu 24.04, Python 3, VS Code
**Workspace:** `~/azure-data-engineering/day7`

Welcome to Day 7 of your Python for Azure Data Engineer course.

Today, we will learn one of the most important concepts in Python: **Functions**.

In real-time Azure Data Engineering projects, we use functions to:

1.  Extract data from APIs.

2.  Read CSV and JSON files.

3.  Validate employee records.

4.  Clean and transform datasets.

5.  Connect to Azure Data Lake Storage (ADLS Gen2).

6.  Automate ETL operations.

7.  Reuse Python code across multiple data pipelines.

By the end of today, you will understand how to write reusable Python functions and build a small employee data-processing application.

## **1\. What is a Function in Python?**

A function is a reusable block of code that performs a specific task.

Instead of writing the same code multiple times, we can write it once inside a function and call it whenever required.

### **Without a function**

```
print("Welcome to Azure Data Engineering")
print("Welcome to Azure Data Engineering")
print("Welcome to Azure Data Engineering")
```

Here, we are repeating the same code three times.

### **With a function**

```
def welcome():
    print("Welcome to Azure Data Engineering")

welcome()
welcome()
welcome()
```

Output:

```plaintext
Welcome to Azure Data Engineering
Welcome to Azure Data Engineering
Welcome to Azure Data Engineering
```

**Explanation:**

-   `def` – Keyword used to define a function.

-   `welcome` – Function name.

-   `()` – Parentheses used for parameters.

-   `:` – Starts the function body.

-   Indented code – Statements inside the function.

-   `welcome()` – Calls or executes the function.

## **2\. Why Do Data Engineers Use Functions?**

Imagine you are developing an employee ETL pipeline.

You need to perform these operations:

-   Extract employee data.

-   Validate employee ID.

-   Calculate employee salary.

-   Clean employee names.

-   Load records into Azure Data Lake.

Instead of writing everything in one large program, we can create separate functions.

**Employee ETL pipeline using Python functions**

**extract****\_****employee****\_****data()**

Extract data from HR API

**validate****\_****employee****\_****data()**

Validate employee records

**transform****\_****employee****\_****data()**

Clean and transform data

**load****\_****to****\_****adls()**

Load data into Azure Data Lake

Benefits of functions:

1.  Code reusability.

2.  Easy debugging.

3.  Better code organization.

4.  Less code duplication.

5.  Easy maintenance.

6.  Useful for building ETL pipelines.

## **3\. Function Syntax**

Basic syntax:

```
def function_name():
    statements
```

Example:

```
def addition():
    a = 10
    b = 20
    result = a + b
    print("Addition:", result)

addition()
```

Output:

```plaintext
Addition: 30
```

### **Step-by-step execution**

1.  Python reads the function definition.

2.  Python stores the function for later use.

3.  When `addition()` is called, Python executes its statements.

4.  The result is printed.

**Important:** Defining a function does not execute its body. You must call it.

## **4\. Function with Parameters**

A parameter is a variable declared inside the function definition.

Parameters allow us to pass different values to the same function.

Example:

```
def welcome(name):
    print("Welcome", name)

welcome("Ramesh")
welcome("Suresh")
welcome("Kiran")
```

Output:

```plaintext
Welcome Ramesh
Welcome Suresh
Welcome Kiran
```

Here:

-   `name` is the parameter.

-   `"Ramesh"` is an argument.

-   `"Suresh"` is an argument.

-   `"Kiran"` is an argument.

### **Real-time employee example**

```
def employee_details(employee_name, department):
    print("Employee Name:", employee_name)
    print("Department:", department)

employee_details("Ramesh", "IT")
employee_details("Suresh", "HR")
```

Output:

```plaintext
Employee Name: Ramesh
Department: IT
Employee Name: Suresh
Department: HR
```

## **5\. Types of Function Arguments**

Python supports different ways of passing arguments.

### **A. Positional Arguments**

Arguments are passed according to their position.

```
def employee(name, age, department):
    print("Name:", name)
    print("Age:", age)
    print("Department:", department)

employee("Ramesh", 30, "IT")
```

Output:

```plaintext
Name: Ramesh
Age: 30
Department: IT
```

The order matters.

### **B. Keyword Arguments**

Arguments are passed using parameter names.

```
def employee(name, age, department):
    print("Name:", name)
    print("Age:", age)
    print("Department:", department)

employee(department="IT", name="Ramesh", age=30)
```

Output:

```plaintext
Name: Ramesh
Age: 30
Department: IT
```

The order does not matter when all arguments are supplied by keyword.

### **C. Default Arguments**

A default argument has a predefined value.

If the caller does not provide a value, Python uses the default.

```
def employee(name, department="IT"):
    print("Employee:", name)
    print("Department:", department)

employee("Ramesh")
employee("Suresh", "HR")
```

Output:

```plaintext
Employee: Ramesh
Department: IT
Employee: Suresh
Department: HR
```

### **D. Variable-Length Arguments (**`*args`**)**

`*args` allows a function to accept multiple positional arguments.

Example:

```
def total_salary(*salaries):
    total = sum(salaries)
    print("Total Salary:", total)

total_salary(30000, 40000, 50000)
```

Output:

```plaintext
Total Salary: 120000
```

Explanation:

-   `*args` collects positional arguments into a tuple.

-   We can pass any number of positional arguments.

### **E. Keyword Variable-Length Arguments (**`**kwargs`**)**

`**kwargs` allows a function to accept multiple keyword arguments.

Example:

```
def employee_details(**details):
    print(details)

employee_details(
    name="Ramesh",
    department="IT",
    salary=65000,
    location="Hyderabad"
)
```

Output:

```plaintext
{'name': 'Ramesh', 'department': 'IT', 'salary': 65000, 'location': 'Hyderabad'}
```

Explanation:

-   `**kwargs` collects keyword arguments into a dictionary.

-   Useful when working with dynamic employee records and configuration values.

## **6\. Return Statement in Python**

The `return` statement sends a result from a function back to the caller.

Example:

```
def addition(a, b):
    result = a + b
    return result

output = addition(10, 20)

print("Result:", output)
```

Output:

```plaintext
Result: 30
```

### **Difference between print() and return**

| print() | return |
| --- | --- |
| Displays output on the screen | Sends a value back to the caller |
| Mainly used for displaying information | Used for further processing |
| Does not automatically provide a reusable result | Allows the caller to store and use the result |

Example:

```
def calculate_salary(salary, bonus):
    return salary + bonus

total = calculate_salary(50000, 10000)

print("Total Salary:", total)
print("After adding 5000:", total + 5000)
```

Output:

```plaintext
Total Salary: 60000
After adding 5000: 65000
```

### **Real-time Data Engineering example**

```
def calculate_employee_salary(basic_salary, bonus):
    total_salary = basic_salary + bonus
    return total_salary

employee_salary = calculate_employee_salary(65000, 5000)

print("Employee Total Salary:", employee_salary)
```

Output:

```plaintext
Employee Total Salary: 70000
```

## **7\. Function Returning Multiple Values**

Python allows a function to return multiple values.

Example:

```
def employee():
    name = "Ramesh"
    age = 30
    salary = 65000

    return name, age, salary

name, age, salary = employee()

print(name)
print(age)
print(salary)
```

Output:

```plaintext
Ramesh
30
65000
```

Python returns these values as a tuple.

### **Data Engineering example**

```
def process_employee():
    employee_id = 101
    employee_name = "Ramesh"
    salary = 65000

    return employee_id, employee_name, salary

emp_id, emp_name, emp_salary = process_employee()

print("ID:", emp_id)
print("Name:", emp_name)
print("Salary:", emp_salary)
```

## **8\. Lambda Functions in Python**

A lambda function is a small anonymous function.

Anonymous means a function without a regular declared function name.

Syntax:

```
lambda arguments: expression
```

Example:

```
addition = lambda a, b: a + b

print(addition(10, 20))
```

Output:

```plaintext
30
```

### **Normal function vs Lambda function**

Normal function:

```
def addition(a, b):
    return a + b

print(addition(10, 20))
```

Lambda function:

```
addition = lambda a, b: a + b

print(addition(10, 20))
```

Both produce:

```plaintext
30
```

### **Lambda with one argument**

```
square = lambda number: number * number

print(square(5))
```

Output:

```plaintext
25
```

### **Lambda with multiple arguments**

```
total_salary = lambda salary, bonus: salary + bonus

print(total_salary(50000, 5000))
```

Output:

```plaintext
55000
```

### **Real-time Data Engineering example**

```
employee_salary = [30000, 40000, 50000, 60000]

updated_salary = list(map(lambda salary: salary + 5000, employee_salary))

print(updated_salary)
```

Output:

```plaintext
[35000, 45000, 55000, 65000]
```

Lambda functions are particularly useful with `map()`, `filter()` and `sorted()`.

## **9\. Lambda with map()**

The `map()` function applies a function to every item in an iterable.

Syntax:

```
map(function, iterable)
```

Example:

```
numbers = [1, 2, 3, 4, 5]

result = list(map(lambda x: x * 2, numbers))

print(result)
```

Output:

```plaintext
[2, 4, 6, 8, 10]
```

### **Data Engineering example**

Increase all employee salaries by 10%.

```
salaries = [30000, 40000, 50000, 60000]

updated_salaries = list(map(lambda salary: salary * 1.10, salaries))

print(updated_salaries)
```

Output:

```plaintext
[33000.0, 44000.0, 55000.0, 66000.0]
```

## **10\. Lambda with filter()**

The `filter()` function selects items that satisfy a condition.

Syntax:

```
filter(function, iterable)
```

Example:

```
numbers = [10, 15, 20, 25, 30]

result = list(filter(lambda x: x > 20, numbers))

print(result)
```

Output:

```plaintext
[25, 30]
```

### **Data Engineering example**

Find employees whose salary is greater than 50,000.

```
salaries = [30000, 45000, 55000, 65000, 75000]

high_salary = list(filter(lambda salary: salary > 50000, salaries))

print(high_salary)
```

Output:

```plaintext
[55000, 65000, 75000]
```

## **11\. Lambda with sorted()**

The `sorted()` function sorts data.

Example:

```
numbers = [50, 20, 40, 10, 30]

result = sorted(numbers)

print(result)
```

Output:

```plaintext
[10, 20, 30, 40, 50]
```

### **Sort employee records by salary**

```
employees = [
    {"name": "Ramesh", "salary": 65000},
    {"name": "Suresh", "salary": 45000},
    {"name": "Kiran", "salary": 75000}
]

result = sorted(employees, key=lambda emp: emp["salary"])

print(result)
```

Output:

```plaintext
[
    {'name': 'Suresh', 'salary': 45000},
    {'name': 'Ramesh', 'salary': 65000},
    {'name': 'Kiran', 'salary': 75000}
]
```

## **12\. Local and Global Variables**

Python variables can have different scopes.

### **Local variable**

A variable created inside a function is generally local to that function.

```
def employee():
    name = "Ramesh"
    print(name)

employee()
```

Output:

```plaintext
Ramesh
```

### **Global variable**

A variable created outside a function is global to the module.

```
company = "ABC Technologies"

def employee():
    print(company)

employee()
```

Output:

```plaintext
ABC Technologies
```

### **Using global keyword**

If you need to reassign a module-level global variable inside a function, use `global`.

```
count = 10

def update_count():
    global count
    count = 20

update_count()

print(count)
```

Output:

```plaintext
20
```

**Best practice:** Avoid unnecessary global variables in production ETL projects. Prefer passing values as function arguments and returning results.

## **13\. Function with Real-Time Data Validation**

In Data Engineering, source data must be validated before loading it into the destination.

For example:

-   Employee ID must be greater than zero.

-   Employee name must not be empty.

-   Salary must not be negative.

Create a program:

```
def validate_employee(employee_id, name, salary):

    if employee_id <= 0:
        return "Invalid Employee ID"

    if not name:
        return "Employee Name is missing"

    if salary < 0:
        return "Invalid Salary"

    return "Employee Record is Valid"

result = validate_employee(101, "Ramesh", 65000)

print(result)
```

Output:

```plaintext
Employee Record is Valid
```

Try invalid data:

```
result = validate_employee(0, "", -500)

print(result)
```

Output:

```plaintext
Invalid Employee ID
```

**Important:** The function returns the first validation error it encounters. Later validations run only if earlier checks pass.

## **14\. Practical – Create a Python Functions Project on Ubuntu**

Let's create today's workspace.

### **Step 1: Create project directory**

```
mkdir -p ~/azure-data-engineering/day7
cd ~/azure-data-engineering/day7
```

### **Step 2: Verify Python**

```
python3 --version
```

### **Step 3: Create Python file**

```
nano functions.py
```

### **Step 4: Write the following program**

```
# Python Functions Practical

# Function 1: Welcome message
def welcome():
    print("Welcome to Azure Data Engineering")

# Function 2: Employee details
def employee_details(name, department):
    print("Employee Name:", name)
    print("Department:", department)

# Function 3: Salary calculation
def calculate_salary(salary, bonus):
    return salary + bonus

# Function 4: Employee validation
def validate_employee(employee_id):
    if employee_id > 0:
        return "Valid Employee ID"
    else:
        return "Invalid Employee ID"

# Function 5: Lambda function
square = lambda number: number * number

# Main program
welcome()

employee_details("Ramesh", "IT")

total_salary = calculate_salary(65000, 5000)
print("Total Salary:", total_salary)

status = validate_employee(101)
print("Employee Status:", status)

print("Square:", square(5))
```

### **Step 5: Execute the program**

```
python3 functions.py
```

Expected output:

```plaintext
Welcome to Azure Data Engineering
Employee Name: Ramesh
Department: IT
Total Salary: 70000
Employee Status: Valid Employee ID
Square: 25
```

### **Step 6: Verify files**

```
ls -l
```

You should see:

```plaintext
functions.py
```

## **15\. Mini Project – Employee Data Processing Using Functions**

Day 7 practical project

### **Project scenario**

You are working as an Azure Data Engineer.

The HR department provides employee records. Your responsibility is to:

1.  Store employee information.

2.  Validate employee records.

3.  Calculate total salary.

4.  Identify high-salary employees.

5.  Sort employees by salary.

6.  Display processed employee information.

### **Step 1: Create project file**

```
cd ~/azure-data-engineering/day7
nano employee_processing.py
```

### **Step 2: Write the complete program**

```
# Employee Data Processing Project
# Python for Azure Data Engineering - Day 7

# Employee records
employees = [
    {
        "id": 101,
        "name": "Ramesh",
        "department": "IT",
        "salary": 65000
    },
    {
        "id": 102,
        "name": "Suresh",
        "department": "HR",
        "salary": 45000
    },
    {
        "id": 103,
        "name": "Kiran",
        "department": "Finance",
        "salary": 75000
    },
    {
        "id": 104,
        "name": "Anil",
        "department": "IT",
        "salary": 55000
    }
]

# Function 1: Display welcome message
def welcome():
    print("EMPLOYEE DATA PROCESSING")
    print("========================")

# Function 2: Validate employee records
def validate_employee(employee):

    if employee["id"] <= 0:
        return False

    if not employee["name"]:
        return False

    if employee["salary"] < 0:
        return False

    return True

# Function 3: Calculate total salary
def calculate_total_salary(employee_list):

    total = 0

    for employee in employee_list:
        total += employee["salary"]

    return total

# Function 4: Filter high-salary employees
def high_salary_employees(employee_list):

    return list(
        filter(
            lambda emp: emp["salary"] > 50000,
            employee_list
        )
    )

# Function 5: Sort employees by salary
def sort_employees(employee_list):

    return sorted(
        employee_list,
        key=lambda emp: emp["salary"]
    )

# Main program
welcome()

# Validate records
valid_employees = list(
    filter(validate_employee, employees)
)

print("\nVALID EMPLOYEE RECORDS")
print("======================")

for employee in valid_employees:
    print(employee)

# Calculate salary
total_salary = calculate_total_salary(valid_employees)

print("\nTOTAL SALARY:", total_salary)

# Find high-salary employees
high_salary = high_salary_employees(valid_employees)

print("\nHIGH SALARY EMPLOYEES")
print("=====================")

for employee in high_salary:
    print(employee["name"], employee["salary"])

# Sort employee records
sorted_employees = sort_employees(valid_employees)

print("\nEMPLOYEES SORTED BY SALARY")
print("==========================")

for employee in sorted_employees:
    print(employee["name"], employee["salary"])
```

### **Step 3: Execute the project**

```
python3 employee_processing.py
```

### **Step 4: Expected output**

```plaintext
EMPLOYEE DATA PROCESSING
========================

VALID EMPLOYEE RECORDS
======================
{'id': 101, 'name': 'Ramesh', 'department': 'IT', 'salary': 65000}
{'id': 102, 'name': 'Suresh', 'department': 'HR', 'salary': 45000}
{'id': 103, 'name': 'Kiran', 'department': 'Finance', 'salary': 75000}
{'id': 104, 'name': 'Anil', 'department': 'IT', 'salary': 55000}

TOTAL SALARY: 240000

HIGH SALARY EMPLOYEES
=====================
Ramesh 65000
Kiran 75000
Anil 55000

EMPLOYEES SORTED BY SALARY
==========================
Suresh 45000
Anil 55000
Ramesh 65000
Kiran 75000
```

### **Step 5: Understand the Azure Data Engineering connection**

In a real Azure project, this program can be extended as follows:

| Function | Real-time responsibility |
| --- | --- |
| `extract_data()` | Read employee data from an API |
| `validate_employee()` | Validate source records |
| `transform_data()` | Clean and transform records |
| `calculate_salary()` | Perform business calculations |
| `load_to_adls()` | Upload processed files to ADLS Gen2 |

The next step in your learning is to connect these Python functions with CSV files, JSON files, APIs and Azure SDK.

## **16\. Common Function Errors and Troubleshooting**

| Error | Reason | Solution |
| --- | --- | --- |
| `NameError` | Function name is incorrect or undefined | Check function name |
| `TypeError` | Incorrect number or type of arguments | Check function parameters |
| `IndentationError` | Incorrect indentation | Use consistent indentation |
| `SyntaxError` | Missing colon or brackets | Check syntax |
| `UnboundLocalError` | Local variable used before assignment | Initialize the variable |
| `AttributeError` | Incorrect method or attribute | Check object and method |

### **Example 1: Missing argument**

Incorrect:

```
def employee(name, age):
    print(name, age)

employee("Ramesh")
```

Error:

```plaintext
TypeError: missing required positional argument
```

Correct:

```
def employee(name, age):
    print(name, age)

employee("Ramesh", 30)
```

### **Example 2: Incorrect return usage**

Incorrect:

```
def addition(a, b):
    print(a + b)

result = addition(10, 20)

print(result)
```

Output:

```plaintext
30
None
```

Why?

Because `print()` displays the result but the function does not return it.

Correct:

```
def addition(a, b):
    return a + b

result = addition(10, 20)

print(result)
```

Output:

```plaintext
30
```

### **Example 3: Incorrect lambda syntax**

Incorrect:

```
addition = lambda a, b: return a + b
```

Correct:

```
addition = lambda a, b: a + b

print(addition(10, 20))
```

Output:

```plaintext
30
```

## **17\. Day 7 Hands-on Exercises**

Complete these exercises yourself.

**Exercise 1:** Create a function that prints:

```plaintext
Welcome to Python Programming
```

**Exercise 2:** Create a function that accepts two numbers and prints their addition.

**Exercise 3:** Create a function that accepts employee name and department.

**Exercise 4:** Create a function that accepts salary and bonus and returns total salary.

**Exercise 5:** Create a function using default arguments for employee department.

**Exercise 6:** Create a function using `*args` to calculate the total of five numbers.

**Exercise 7:** Create a function using `**kwargs` to display employee information.

**Exercise 8:** Create a lambda function to calculate the square of a number.

**Exercise 9:** Use `map()` to increase all employee salaries by 10%.

**Exercise 10:** Use `filter()` to find employees whose salary is greater than 50,000.

**Exercise 11:** Use `sorted()` and lambda to sort employees by salary.

**Exercise 12:** Create a function to validate employee ID and salary.

### **Exercise solutions**

## **18\. Day 7 – Interview Questions and Answers**

Here are 20 important Python interview questions for Azure Data Engineers.

**Q1. What is a function in Python?**

A function is a reusable block of code designed to perform a specific task.

**Q2. Which keyword is used to define a function?**

The `def` keyword.

**Q3. What is a function parameter?**

A parameter is a variable specified in the function definition.

**Q4. What is an argument?**

An argument is an actual value passed to a function when calling it.

**Q5. What is the difference between parameter and argument?**

-   Parameter: Variable in the function definition.

-   Argument: Value passed during the function call.

**Q6. What is a return statement?**

The `return` statement sends a value back to the function caller.

**Q7. What is the difference between print() and return?**

`print()` displays output. `return` sends a value back to the caller.

**Q8. What are positional arguments?**

Arguments passed according to their position.

**Q9. What are keyword arguments?**

Arguments passed using parameter names.

**Q10. What are default arguments?**

Arguments that have predefined values in the function definition.

**Q11. What is** `*args`**?**

It collects multiple positional arguments into a tuple.

**Q12. What is** `**kwargs`**?**

It collects multiple keyword arguments into a dictionary.

**Q13. What is a lambda function?**

A lambda function is a small anonymous function defined using the `lambda` keyword.

**Q14. What is the syntax of lambda?**

```
lambda arguments: expression
```

**Q15. What is the difference between normal and lambda functions?**

Normal functions use `def` and can contain multiple statements. Lambda functions contain a single expression.

**Q16. What is map()?**

`map()` applies a function to every item in an iterable.

**Q17. What is filter()?**

`filter()` selects items that satisfy a specified condition.

**Q18. What is the difference between map() and filter()?**

-   `map()` transforms each item.

-   `filter()` selects items based on a condition.

**Q19. What is a global variable?**

A global variable is defined outside a function and can be accessed within functions in the same module, subject to Python scope rules.

**Q20. Why are functions important in Azure Data Engineering?**

Functions help organize reusable ETL operations such as data extraction, validation, transformation and loading into Azure services.

## **19\. Day 7 Knowledge Assessment**

Test your understanding.

**Day 7 Python Quiz**

8 Questions

Select one answer for each question.

**1****.** **Which keyword defines a Python function?**

function

def

define

func

**2****.** **What does return do?**

Displays output only

Stops Python permanently

Sends a value back to the caller

Creates a variable

**3****.** **What does \*args collect?**

A list

A tuple

A dictionary

A string

**4****.** **What does \*\*kwargs collect?**

A tuple

A list

A dictionary

An integer

**5****.** **Which function applies an operation to every item?**

filter()

map()

input()

type()

**6****.** **Which function selects items based on a condition?**

map()

print()

filter()

return()

**7****.** **What is a lambda function?**

A loop

An anonymous function

A class

A module

**8****.** **What happens when a function has no explicit return statement?**

Returns 0

Returns False

Returns None

Returns an empty list

Submit answers

0 of 8 answered

## **20\. Day 7 Homework and Assignment**

Complete the following practical tasks on Ubuntu 24.04.

-   Create the Day 7 project directory.

-   Write five different Python functions.

-   Practise positional and keyword arguments.

-   Practise default arguments.

-   Write a function using `*args`.

-   Write a function using `**kwargs`.

-   Practise return statements.

-   Create three lambda functions.

-   Practise `map()`, `filter()` and `sorted()`.

-   Complete the employee data-processing mini-project.

-   Answer all 20 interview questions.

-   Complete the Day 7 quiz.

## **Day 7 Completion Checklist**

**What you learned today**

-   Python function creation

-   Function parameters and arguments

-   Positional, keyword and default arguments

-   `*args` and `**kwargs`

-   `return` statements

-   Lambda functions

-   `map()`, `filter()` and `sorted()`

-   Local and global variables

-   Employee data-processing project

-   Azure Data Engineering use cases

**My recommendation:** Practise writing functions without looking at the examples. Functions are essential for developing reusable Python ETL pipelines, API integrations and Azure automation.

When ready, type **Day 8** to continue your 30-day Python for Azure Data Engineer training.
