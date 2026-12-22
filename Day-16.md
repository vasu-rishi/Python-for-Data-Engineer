# **Python for Azure Data Engineers – Day 16 of 30**

**Topic:** Object-Oriented Programming (OOP) – Classes, Objects, Constructors, Inheritance, Encapsulation and Polymorphism

**Level:** Beginner to Intermediate
**Environment:** Ubuntu 24.04, Python 3, VS Code
**Workspace:** `~/azure-data-engineering/day16`

Today, you will learn Object-Oriented Programming (OOP) in Python. OOP is an important programming concept used to develop reusable, maintainable and scalable applications.

In Azure Data Engineering, OOP helps you create reusable ETL components, database connection classes, data validation frameworks and pipeline automation applications.

## **1\. Day 16 learning objectives**

By the end of today's lesson, you will understand:

1.  What is Object-Oriented Programming?

2.  What are classes and objects?

3.  What are attributes and methods?

4.  What is a constructor (`__init__`)?

5.  Difference between instance and class variables.

6.  What is inheritance?

7.  What is encapsulation?

8.  What is polymorphism?

9.  What is abstraction?

10.  How to create reusable ETL classes.

11.  Build a practical employee data-processing project using OOP.

## **2\. Create today's workspace**

Open Ubuntu terminal:

```
mkdir -p ~/azure-data-engineering/day16
cd ~/azure-data-engineering/day16
```

Create Python file:

```
touch oop_intro.py
```

Check Python:

```
python3 --version
```

## **3\. What is Object-Oriented Programming?**

Object-Oriented Programming is a programming approach based on **classes and objects**.

It allows us to organize code into reusable components.

For example, consider an employee management application.

An employee has:

-   Employee ID

-   Employee name

-   Department

-   Salary

An employee can perform operations such as:

-   Display employee information.

-   Calculate salary.

-   Update department.

-   Generate employee reports.

We can represent these properties and operations using a Python class.

### **Real-time example**

| Real-world concept | Python OOP concept |
| --- | --- |
| Employee design/template | Class |
| Individual employee | Object |
| Employee name | Attribute |
| Display employee details | Method |
| Creating employee | Constructor |

## **4\. What is a class in Python?**

A class is a blueprint or template used to create objects.

Syntax:

```
class ClassName:

    variable = "value"

    def method_name(self):
        print("This is a method")
```

Example:

```
class Employee:

    employee_name = "Ravi"
    department = "IT"

    def display(self):
        print("Employee Name:", self.employee_name)
        print("Department:", self.department)
```

Here:

-   `Employee` is the class.

-   `employee_name` and `department` are attributes.

-   `display()` is a method.

-   `self` refers to the current object.

## **5\. What is an object in Python?**

An object is an instance of a class.

A class defines the structure, and objects contain individual data.

Example:

```
class Employee:

    name = "Ravi"
    department = "IT"

emp1 = Employee()

print(emp1.name)
print(emp1.department)
```

Output:

```plaintext
Ravi
IT
```

Here:

-   `Employee` is a class.

-   `emp1` is an object.

-   `name` and `department` are attributes.

### **Create multiple objects**

```
class Employee:

    def display(self):
        print("Employee information")

emp1 = Employee()
emp2 = Employee()
emp3 = Employee()

emp1.display()
emp2.display()
emp3.display()
```

Each object is a separate instance of the same class.

## **6\. What is an attribute?**

An attribute is a variable associated with a class or object.

There are two common types:

1.  Instance attributes.

2.  Class attributes.

### **6.1 Instance attributes**

Instance attributes belong to individual objects.

```
class Employee:

    def __init__(self, name, department):

        self.name = name
        self.department = department

emp1 = Employee("Ravi", "IT")

emp2 = Employee("Kumar", "HR")

print(emp1.name)
print(emp1.department)

print(emp2.name)
print(emp2.department)
```

Output:

```plaintext
Ravi
IT
Kumar
HR
```

Each object has its own attribute values.

### **6.2 Class attributes**

Class attributes are defined inside the class but outside instance methods.

They are shared through the class unless an object overrides the attribute.

```
class Employee:

    company = "ABC Technologies"

    def __init__(self, name):

        self.name = name

emp1 = Employee("Ravi")
emp2 = Employee("Kumar")

print(emp1.company)
print(emp2.company)
```

Output:

```plaintext
ABC Technologies
ABC Technologies
```

## **7\. What is a method?**

A method is a function defined inside a class.

Example:

```
class Employee:

    def display(self):

        print("Employee details")

    def calculate_salary(self, basic, bonus):

        total = basic + bonus

        return total

emp1 = Employee()

emp1.display()

salary = emp1.calculate_salary(50000, 5000)

print("Total salary:", salary)
```

Output:

```plaintext
Employee details
Total salary: 55000
```

### **Difference between function and method**

| Function | Method |
| --- | --- |
| Defined independently | Defined inside a class |
| Called using its name | Usually called through an object or class |
| Does not automatically receive an instance | Instance methods receive `self` |
| Example: `calculate()` | Example: `emp.calculate()` |

## **8\. What is a constructor in Python?**

A constructor is a special method that initializes an object when it is created.

In Python, `__init__()` is commonly called the initializer.

Example:

```
class Employee:

    def __init__(self, employee_id, name, salary):

        self.employee_id = employee_id
        self.name = name
        self.salary = salary

        print("Employee object initialized")

emp1 = Employee(101, "Ravi", 50000)

print(emp1.employee_id)
print(emp1.name)
print(emp1.salary)
```

Output:

```plaintext
Employee object initialized
101
Ravi
50000
```

### **Explanation**

-   `__init__()` runs automatically when an object is created.

-   `self` refers to the current instance.

-   `employee_id`, `name` and `salary` are parameters.

-   `self.employee_id`, `self.name` and `self.salary` are instance attributes.

**Interview point:** Technically, `__new__()` creates an instance, while `__init__()` initializes it.

## **9\. Understanding self in Python**

`self` represents the current instance of the class.

Example:

```
class Employee:

    def __init__(self, name):

        self.name = name

    def display(self):

        print("Employee name:", self.name)

emp1 = Employee("Ravi")

emp1.display()
```

When you call:

```
emp1.display()
```

Python automatically passes `emp1` as the first argument to the instance method.

You do not normally pass `self` manually.

## **10\. Types of methods in Python**

Python commonly supports three method types.

### **10.1 Instance method**

Works with individual object data.

```
class Employee:

    def __init__(self, name):

        self.name = name

    def display(self):

        print(self.name)

emp1 = Employee("Ravi")

emp1.display()
```

### **10.2 Class method**

Works with class-level information.

Uses the `@classmethod` decorator and `cls`.

```
class Employee:

    company = "ABC Technologies"

    @classmethod
    def company_name(cls):

        print("Company:", cls.company)

Employee.company_name()
```

### **10.3 Static method**

A static method does not automatically receive `self` or `cls`.

It is useful for related utility operations.

```
class Employee:

    @staticmethod
    def calculate_bonus(salary):

        return salary * 0.10

bonus = Employee.calculate_bonus(50000)

print("Bonus:", bonus)
```

Output:

```plaintext
Bonus: 5000.0
```

## **11\. What is inheritance?**

Inheritance allows one class to reuse attributes and methods from another class.

The existing class is called the parent or base class.

The new class is called the child or derived class.

### **Example**

```
class Employee:

    def employee_details(self):

        print("Employee information")

class DataEngineer(Employee):

    def data_engineering(self):

        print("Working on Azure Data Engineering")

emp = DataEngineer()

emp.employee_details()

emp.data_engineering()
```

Output:

```plaintext
Employee information
Working on Azure Data Engineering
```

The `DataEngineer` class inherits the `employee_details()` method from `Employee`.

### **11.1 Inheritance with constructor**

```
class Employee:

    def __init__(self, name):

        self.name = name

    def display(self):

        print("Employee:", self.name)

class DataEngineer(Employee):

    def __init__(self, name, technology):

        super().__init__(name)

        self.technology = technology

    def show_technology(self):

        print("Technology:", self.technology)

emp = DataEngineer("Ravi", "Azure Data Engineering")

emp.display()

emp.show_technology()
```

Output:

```plaintext
Employee: Ravi
Technology: Azure Data Engineering
```

### **What is super()?**

`super()` allows a child class to access methods from its parent class.

In the above example:

```
super().__init__(name)
```

Calls the parent class initializer.

## **12\. Types of inheritance**

Python supports different inheritance patterns.

### **12.1 Single inheritance**

One child class inherits from one parent class.

```
class Employee:
    pass

class Developer(Employee):
    pass
```

### **12.2 Multilevel inheritance**

A class inherits from a child class, forming multiple levels.

```
class Company:
    def company_info(self):
        print("Company information")

class Employee(Company):
    def employee_info(self):
        print("Employee information")

class DataEngineer(Employee):
    def project_info(self):
        print("Azure Data Engineering project")

obj = DataEngineer()

obj.company_info()
obj.employee_info()
obj.project_info()
```

### **12.3 Multiple inheritance**

A child class inherits from more than one parent class.

```
class Python:
    def python_skill(self):
        print("Python programming")

class Azure:
    def azure_skill(self):
        print("Azure cloud")

class DataEngineer(Python, Azure):
    pass

obj = DataEngineer()

obj.python_skill()
obj.azure_skill()
```

### **12.4 Hierarchical inheritance**

Multiple child classes inherit from the same parent class.

```
class Employee:
    def details(self):
        print("Employee details")

class Developer(Employee):
    pass

class Administrator(Employee):
    pass

dev = Developer()
admin = Administrator()

dev.details()
admin.details()
```

## **13\. What is encapsulation?**

Encapsulation means grouping data and related methods inside a class and controlling how that data is accessed.

Python uses naming conventions to indicate different access intentions:

| Naming | Meaning |
| --- | --- |
| `name` | Public attribute |
| `_name` | Protected by convention |
| `__name` | Name-mangled attribute |

Python does not enforce strict private access like some other languages.

### **Example: Encapsulation**

```
class Employee:

    def __init__(self, name, salary):

        self.name = name
        self.__salary = salary

    def get_salary(self):

        return self.__salary

    def set_salary(self, salary):

        if salary >= 0:

            self.__salary = salary

        else:

            print("Invalid salary")

emp = Employee("Ravi", 50000)

print(emp.name)

print("Salary:", emp.get_salary())

emp.set_salary(60000)

print("Updated salary:", emp.get_salary())
```

Output:

```plaintext
Ravi
Salary: 50000
Updated salary: 60000
```

Here:

-   `name` is public.

-   `__salary` is name-mangled.

-   `get_salary()` reads salary.

-   `set_salary()` validates salary before updating it.

### **Using property decorators**

A more Pythonic approach is to use `@property`.

```
class Employee:

    def __init__(self, salary):

        self.salary = salary

    @property
    def salary(self):

        return self.__salary

    @salary.setter
    def salary(self, value):

        if value < 0:
            raise ValueError("Salary cannot be negative")

        self.__salary = value

emp = Employee(50000)

print(emp.salary)

emp.salary = 60000

print(emp.salary)
```

## **14\. What is polymorphism?**

Polymorphism means different objects can respond to the same method name in different ways.

### **Example**

```
class Developer:

    def work(self):

        print("Developer writes Python code")

class DataEngineer:

    def work(self):

        print("Data Engineer builds ETL pipelines")

class Administrator:

    def work(self):

        print("Administrator manages cloud infrastructure")

employees = [
    Developer(),
    DataEngineer(),
    Administrator()
]

for employee in employees:

    employee.work()
```

Output:

```plaintext
Developer writes Python code
Data Engineer builds ETL pipelines
Administrator manages cloud infrastructure
```

The same method name `work()` behaves differently depending on the object.

### **Practical example using inheritance**

```
class DataPipeline:

    def execute(self):

        print("Executing generic pipeline")

class CSVPipeline(DataPipeline):

    def execute(self):

        print("Processing CSV data")

class JSONPipeline(DataPipeline):

    def execute(self):

        print("Processing JSON data")

pipelines = [
    CSVPipeline(),
    JSONPipeline()
]

for pipeline in pipelines:

    pipeline.execute()
```

This is useful when designing reusable ETL frameworks.

## **15\. What is abstraction?**

Abstraction means hiding implementation details and exposing only the required functionality.

Python supports abstraction through the `abc` module.

Example:

```
from abc import ABC, abstractmethod

class DataPipeline(ABC):

    @abstractmethod
    def extract(self):
        pass

    @abstractmethod
    def transform(self):
        pass

    @abstractmethod
    def load(self):
        pass

class EmployeePipeline(DataPipeline):

    def extract(self):

        print("Extracting employee data")

    def transform(self):

        print("Transforming employee data")

    def load(self):

        print("Loading employee data")

pipeline = EmployeePipeline()

pipeline.extract()
pipeline.transform()
pipeline.load()
```

Output:

```plaintext
Extracting employee data
Transforming employee data
Loading employee data
```

The abstract class defines what a pipeline must implement, while the child class provides the actual implementation.

## **16\. Difference between OOP concepts**

| Concept | Meaning | Example |
| --- | --- | --- |
| Class | Blueprint | `Employee` |
| Object | Instance of class | `emp1` |
| Attribute | Data associated with object/class | `name` |
| Method | Function inside class | `display()` |
| Constructor | Initializes object | `__init__()` |
| Inheritance | Reuses parent functionality | `DataEngineer(Employee)` |
| Encapsulation | Controls access to data | `__salary` |
| Polymorphism | Same interface, different behavior | `work()` |
| Abstraction | Exposes required interface | `ABC` |

## **17\. Mini-project – Employee Management System using OOP**

Hands-on project

### **Project objective**

Build an employee management application using Python classes and objects.

The application should:

1.  Create employee objects.

2.  Store employee information.

3.  Display employee details.

4.  Calculate employee bonus.

5.  Update employee salary.

6.  Validate employee salary.

7.  Create multiple employee objects.

### **Step 1: Create Python file**

```
nano employee_management.py
```

### **Step 2: Add the following code**

```
class Employee:

    company = "ABC Technologies"

    def __init__(self, employee_id, name, department, salary):

        self.employee_id = employee_id
        self.name = name
        self.department = department
        self.salary = salary

    def display_details(self):

        print("\nEmployee Information")

        print("Employee ID:", self.employee_id)
        print("Name:", self.name)
        print("Department:", self.department)
        print("Salary:", self.salary)
        print("Company:", self.company)

    def calculate_bonus(self):

        bonus = self.salary * 0.10

        return bonus

    def update_salary(self, new_salary):

        if new_salary < 0:

            print("Invalid salary")

        else:

            self.salary = new_salary

            print("Salary updated successfully")

# Create employee objects

emp1 = Employee(101, "Ravi", "IT", 50000)

emp2 = Employee(102, "Kumar", "HR", 45000)

emp3 = Employee(103, "Suresh", "Finance", 60000)

# Display employee details

emp1.display_details()

emp2.display_details()

emp3.display_details()

# Calculate employee bonus

print("\nEmployee Bonus")

print("Ravi Bonus:", emp1.calculate_bonus())

print("Kumar Bonus:", emp2.calculate_bonus())

print("Suresh Bonus:", emp3.calculate_bonus())

# Update salary

emp1.update_salary(55000)

print("Updated salary:", emp1.salary)
```

### **Step 3: Execute the application**

```
python3 employee_management.py
```

Expected output includes:

```plaintext
Employee Information

Employee ID: 101
Name: Ravi
Department: IT
Salary: 50000
Company: ABC Technologies

Employee Bonus

Ravi Bonus: 5000.0
Kumar Bonus: 4500.0
Suresh Bonus: 6000.0

Salary updated successfully
Updated salary: 55000
```

## **18\. Advanced mini-project – OOP-based ETL pipeline**

Now let's connect OOP concepts to Azure Data Engineering.

### **Project architecture**

## **Reusable Python ETL framework**

**BasePipeline**

Abstract base classextract() · transform() · load()

**CSV Pipeline**

Read CSV records

**JSON Pipeline**

Read JSON records

**Validation and transformation**

Validate employee data and clean records

**Output layer**

Processed CSV / JSON / ADLS Gen2

### **Step 1: Create project directories**

```
mkdir -p input processed logs
```

### **Step 2: Create employee CSV**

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

### **Step 3: Create ETL Python application**

```
nano oop_etl_project.py
```

Add:

```
import csv
import logging
from pathlib import Path
from abc import ABC, abstractmethod

BASE_DIR = Path.cwd()

INPUT_FILE = BASE_DIR / "input" / "employees.csv"

OUTPUT_FILE = BASE_DIR / "processed" / "valid_employees.csv"

LOG_DIR = BASE_DIR / "logs"

OUTPUT_FILE.parent.mkdir(parents=True, exist_ok=True)

LOG_DIR.mkdir(parents=True, exist_ok=True)

logging.basicConfig(
    filename=LOG_DIR / "oop_etl.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

# Abstract base class

class BasePipeline(ABC):

    @abstractmethod
    def extract(self):
        pass

    @abstractmethod
    def transform(self, data):
        pass

    @abstractmethod
    def load(self, data):
        pass

# Employee ETL implementation

class EmployeePipeline(BasePipeline):

    def extract(self):

        logging.info("Extracting employee data")

        employees = []

        with open(INPUT_FILE, "r", newline="") as file:

            reader = csv.DictReader(file)

            for row in reader:

                employees.append(row)

        logging.info("Records extracted: %s", len(employees))

        return employees

    def transform(self, employees):

        logging.info("Transforming employee data")

        valid_employees = []

        for employee in employees:

            try:

                salary = float(employee["salary"])

                name = employee["name"].strip()

                if salary < 0 or not name:

                    logging.warning(
                        "Invalid employee: %s",
                        employee
                    )

                    continue

                employee["name"] = name

                employee["salary"] = salary

                valid_employees.append(employee)

            except (ValueError, KeyError):

                logging.exception(
                    "Employee validation failed"
                )

        logging.info(
            "Valid records: %s",
            len(valid_employees)
        )

        return valid_employees

    def load(self, employees):

        logging.info("Loading processed employee data")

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

            writer.writerows(employees)

        logging.info("Output file generated successfully")

    def run(self):

        logging.info("ETL pipeline started")

        try:

            data = self.extract()

            transformed_data = self.transform(data)

            self.load(transformed_data)

            print("ETL completed successfully")

            print("Valid records:", len(transformed_data))

        except FileNotFoundError:

            logging.exception("Input file not found")

            print("Input file missing")

        except OSError:

            logging.exception("File operation failed")

            print("File processing failed")

        except Exception:

            logging.exception("Unexpected ETL error")

            print("ETL failed. Check logs.")

        finally:

            logging.info("ETL pipeline execution finished")

# Create object

pipeline = EmployeePipeline()

# Execute pipeline

pipeline.run()
```

### **Step 4: Run the project**

```
python3 oop_etl_project.py
```

Expected output:

```plaintext
ETL completed successfully
Valid records: 4
```

### **Step 5: Verify output**

```
cat processed/valid_employees.csv
```

### **Step 6: Verify logs**

```
cat logs/oop_etl.log
```

### **What did you learn from this project?**

| OOP concept | Project implementation |
| --- | --- |
| Class | `EmployeePipeline` |
| Object | `pipeline` |
| Inheritance | `EmployeePipeline(BasePipeline)` |
| Abstraction | `BasePipeline` |
| Methods | `extract()`, `transform()`, `load()` |
| Encapsulation | Pipeline operations grouped in a class |
| Exception handling | `try` and `except` |
| Logging | ETL execution tracking |

**Azure connection:** Later, you can replace the local CSV extraction and output operations with Azure Blob Storage or ADLS Gen2 SDK operations while keeping the same pipeline structure.

## **19\. Important OOP interview questions and answers**

**Q1. What is OOP?**

OOP is a programming paradigm based on classes and objects.

**Q2. What is a class?**

A class is a blueprint used to create objects.

**Q3. What is an object?**

An object is an instance of a class.

**Q4. What is** `self`**?**

`self` represents the current instance of a class.

**Q5. What is** `__init__()`**?**

It is the initializer method automatically called when an object is created.

**Q6. What is inheritance?**

Inheritance allows a child class to reuse functionality from a parent class.

**Q7. What is encapsulation?**

Encapsulation groups data and related methods together and provides controlled access to data.

**Q8. What is polymorphism?**

Polymorphism allows different objects to respond to the same method or interface in different ways.

**Q9. What is abstraction?**

Abstraction hides implementation details and exposes the required interface.

**Q10. What is the difference between class and instance variables?**

Class variables are associated with the class and shared by instances unless overridden. Instance variables belong to individual objects.

**Q11. What is the difference between** `@staticmethod` **and** `@classmethod`**?**

-   Static methods do not automatically receive an instance or class reference.

-   Class methods receive the class through `cls`.

**Q12. What is the purpose of** `super()`**?**

It allows a child class to call methods from its parent class.

**Q13. Can Python support multiple inheritance?**

Yes. A Python class can inherit from multiple parent classes.

**Q14. What is method overriding?**

Method overriding happens when a child class provides its own implementation of a method inherited from its parent.

**Q15. Why is OOP useful in Data Engineering?**

It helps develop reusable ETL frameworks, data-processing components, connectors and maintainable applications.

## **20\. Practical exercises**

Complete the following exercises.

**Exercise 1:** Create a class named `Student` with student ID, name and marks.

**Exercise 2:** Create three student objects and display their details.

**Exercise 3:** Create a class named `BankAccount` with deposit and withdrawal methods.

**Exercise 4:** Create a parent class named `Employee` and child class named `Developer`.

**Exercise 5:** Implement encapsulation for employee salary.

**Exercise 6:** Implement polymorphism using `Developer`, `DataEngineer` and `Administrator`.

**Exercise 7:** Create an abstract class named `DatabaseConnection` with a `connect()` method.

**Exercise 8:** Create a class named `CSVReader` with a method that reads CSV records.

**Exercise 9:** Create a class named `EmployeeValidator` that validates employee records.

**Exercise 10:** Create a complete OOP-based employee ETL application.

### **Exercise 3 solution – BankAccount**

```
class BankAccount:

    def __init__(self, account_holder, balance):

        self.account_holder = account_holder
        self.balance = balance

    def deposit(self, amount):

        if amount > 0:

            self.balance += amount

            print("Deposit successful")

        else:

            print("Invalid deposit amount")

    def withdraw(self, amount):

        if amount <= 0:

            print("Invalid withdrawal amount")

        elif amount <= self.balance:

            self.balance -= amount

            print("Withdrawal successful")

        else:

            print("Insufficient balance")

    def display_balance(self):

        print("Current balance:", self.balance)

account = BankAccount("Ravi", 10000)

account.deposit(5000)

account.withdraw(2000)

account.display_balance()
```

Expected output:

```plaintext
Deposit successful
Withdrawal successful
Current balance: 13000
```

## **21\. Day 16 quiz**

**Test your understanding**

0/5 answered

**1****.** **What is a class in Python?**

A loop

A blueprint for creating objects

A Python package

A variable

**2****.** **Which method initializes an object?**

start()

main()

\_\_init\_\_()

\_\_class\_\_()

**3****.** **Which keyword is used for inheritance?**

extends

inherits

class

super

**4****.** **Which decorator defines a class method?**

@staticmethod

@classmethod

@property

@abstractmethod

**5****.** **What is polymorphism?**

Creating directories

Same interface with different behavior

Deleting objects

Reading files

Submit answers

## **22\. Day 16 homework**

Build a reusable employee ETL framework using OOP.

Your application should:

1.  Create an abstract class named `BasePipeline`.

2.  Create a child class named `EmployeePipeline`.

3.  Implement `extract()`, `transform()` and `load()`.

4.  Read employee data from CSV.

5.  Validate employee records.

6.  Reject invalid salary values.

7.  Write valid records into a new CSV file.

8.  Write invalid records into a separate file.

9.  Implement exception handling.

10.  Add logging.

11.  Create multiple employee objects.

12.  Execute the ETL pipeline using a class object.

## **23\. Day 16 completion checklist**

-   Understand Object-Oriented Programming.

-   Understand classes and objects.

-   Understand attributes and methods.

-   Understand constructors.

-   Understand `self`.

-   Understand class and instance variables.

-   Practice inheritance.

-   Practice encapsulation.

-   Practice polymorphism.

-   Understand abstraction.

-   Complete employee management project.

-   Complete OOP-based ETL project.

## **Day 17 preview**

**Topic: Python Advanced Concepts – Iterators, Generators, Decorators and Context Managers**

Tomorrow you will learn:

1.  Iterators and the iterator protocol.

2.  `iter()` and `next()`.

3.  Generator functions.

4.  The `yield` keyword.

5.  Difference between generators and normal functions.

6.  Python decorators.

7.  Creating custom decorators.

8.  Context managers.

9.  Using generators for large datasets.

10.  Building a memory-efficient data-processing application.

**Today's key takeaway:** OOP helps you build reusable and maintainable Python applications. Understanding classes, objects, inheritance, encapsulation, polymorphism and abstraction will help you design professional Azure Data Engineering projects.