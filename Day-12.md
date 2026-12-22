# **Python for Azure Data Engineer – Day 12 of 30**

**Topic: Object-Oriented Programming (OOP) – Inheritance, Encapsulation, Polymorphism and Abstraction**

**Level:** Beginner to Intermediate
**Environment:** Ubuntu 24.04
**Workspace:** `~/azure-data-engineering/day12`

Today, we will learn four important OOP concepts in Python. These concepts help you write reusable, secure, maintainable and scalable Python applications for Azure Data Engineering projects.

## **1\. Day 12 learning objectives**

By the end of today's lesson, you will understand:

1.  What inheritance is and how to reuse parent-class functionality.

2.  What encapsulation is and how to protect data.

3.  What polymorphism is and how different classes can use the same method name.

4.  What abstraction is and how to define common rules for classes.

5.  How to implement these concepts in a real-time Azure Data Engineering project.

## **2\. What is Object-Oriented Programming?**

Object-Oriented Programming (OOP) is a programming approach based on classes and objects.

A **class** is a blueprint, and an **object** is an instance of a class.

Example:

```
class Employee:

    def employee_details(self):
        print("Employee Name: Ramesh")
        print("Employee ID: 101")

emp1 = Employee()

emp1.employee_details()
```

**Output:**

```plaintext
Employee Name: Ramesh
Employee ID: 101
```

In this example:

-   `Employee` is a class.

-   `emp1` is an object.

-   `employee_details()` is a method.

## **3\. Inheritance in Python**

### **What is inheritance?**

Inheritance allows one class to reuse the properties and methods of another class.

The class providing functionality is called the **parent class** or **base class**.

The class receiving functionality is called the **child class** or **derived class**.

### **Real-time example**

Suppose an Azure Data Engineering project has different types of employees:

-   Data Engineer

-   Azure Data Engineer

-   DevOps Engineer

All employees have common information such as employee name and ID. Instead of writing the same code repeatedly, we can use inheritance.

### **Example 1: Basic inheritance**

Create a Python file:

```
cd ~/azure-data-engineering/day12
nano inheritance.py
```

Python code:

```
class Employee:

    def employee_details(self):
        print("Employee Name: Ramesh")
        print("Employee ID: 101")

class DataEngineer(Employee):

    def data_engineering(self):
        print("Working on Azure Data Engineering")

emp = DataEngineer()

emp.employee_details()
emp.data_engineering()
```

Run:

```
python3 inheritance.py
```

**Output:**

```plaintext
Employee Name: Ramesh
Employee ID: 101
Working on Azure Data Engineering
```

**Explanation:**

-   `Employee` is the parent class.

-   `DataEngineer` is the child class.

-   `DataEngineer(Employee)` inherits from `Employee`.

-   The child class can access the parent's method.

### **Example 2: Inheritance using constructors**

```
class Employee:

    def __init__(self, name, emp_id):
        self.name = name
        self.emp_id = emp_id

    def display(self):
        print("Employee Name:", self.name)
        print("Employee ID:", self.emp_id)

class AzureDataEngineer(Employee):

    def __init__(self, name, emp_id, technology):
        super().__init__(name, emp_id)
        self.technology = technology

    def project_details(self):
        print("Technology:", self.technology)

emp = AzureDataEngineer(
    "Ramesh",
    101,
    "Azure Data Factory"
)

emp.display()
emp.project_details()
```

**Output:**

```plaintext
Employee Name: Ramesh
Employee ID: 101
Technology: Azure Data Factory
```

**Important concept:** `super()`

`super()` calls methods from the parent class.

Here:

```
super().__init__(name, emp_id)
```

It calls the parent class constructor and initializes employee information.

### **Types of inheritance**

Python supports five commonly discussed inheritance patterns.

[Python Inheritance: Best Practices for Reusable Code | DataCamp](https://images.openai.com/static-rsc-4/Ue3wNpv2qGTVM5SgxQRHiuBVbhe7UFJ3UlNZms2FVymBIa7UUG7ldwX56jKLFB6MhYb6zLKaOzsxFQnhU5rJ_7G1gPtNcNdyQDF4F9HOIup9lpZIoOM4MwybavUmOIS1fJL0hP3Jk_DsJnEqKAO4ilerezrHOPeOCLaEIVRWw_4?purpose=inline)

**1\. Single inheritance**

One child class inherits from one parent class.

[What is Multiple Inheritance in Python? - Scaler Topics](https://images.openai.com/static-rsc-4/5-C7a8LrYMg1MREw9IrOiC5Y3B_WzuUNs_H1cndnmtbXGwEm_NvhToTredzLkU1ocAxFvwv-3yrJTUKmXgPRR1Q_l71exa8v7Uw69B9jLC45_6r2SJvzmkxlPJlLpiMUZqfKMKxRx--iNglRZiXbf0Vp_YHa5-2iLYR094KylNw?purpose=inline)

**2\. Multiple inheritance**

One child class inherits from multiple parent classes.

[Exploring Inheritance in Python: A Guide to Types of Inheritance | by Majjuri Kanaka Mahalakshmi | Medium](https://images.openai.com/static-rsc-4/4Z387I6j7W23BIne6nYqF8KizPf_QYDyD4vShcmhNYH5j7XBSgOBo4vyZCJ_JvVoZctjendC49b6xW2H9bGOQc1M-uRtMGkb_w-xTqLDGpw54MsLZSkeVRqWkxeoOYZUfxo89r5M3ZR6aHOHLHdQ5ghBw_aJkjm55C4FhrRnVXY?purpose=inline)

**3\. Multilevel inheritance**

A child class inherits from another child class.

[PPT - 04. Review OOP with Java PowerPoint Presentation, free download - ID:6499063](https://images.openai.com/static-rsc-4/_4hMArq1xrbambEuTRRiG3Qvdah4UkXApIsQKGrjdz0dCUWi176F1tjzqQ0f0AR_9YHYbApTsFMwwePgoDctz4bAEIQRhK47oMlNZfKTxyvhpfQVPCRm70tKfNzYQoKHo90hxZGO_Eb0tWam-oSq7S9CkXYxqcl1VxeMTjoA6Zw?purpose=inline)

**4\. Hierarchical inheritance**

Multiple child classes inherit from one parent class.

[Python Types Of Inheritance](https://images.openai.com/static-rsc-4/V__igchUZ3qa14CvqYvf1_Gl95SW7BhfHCPfsxaj_sOO-m94Nl3x5ZOmQ52fmQE0w7mbcR_uqtpgYnHZPQkk_u5YNdlqCYqRR3NWJViGaTawR_vGfxKwKwivZF6ca7mmyoe4GBWhAZxYmgknzPTwM4_vgtRi8BcFCLSebMf4TM0?purpose=inline)

**5\. Hybrid inheritance**

A combination of two or more inheritance patterns.

### **Example 3: Multiple inheritance**

```
class Azure:
    def azure_service(self):
        print("Working with Azure services")

class Python:
    def python_skill(self):
        print("Working with Python programming")

class DataEngineer(Azure, Python):
    def project(self):
        print("Developing Azure Data Engineering project")

emp = DataEngineer()

emp.azure_service()
emp.python_skill()
emp.project()
```

**Output:**

```plaintext
Working with Azure services
Working with Python programming
Developing Azure Data Engineering project
```

## **4\. Encapsulation in Python**

### **What is encapsulation?**

Encapsulation means combining data and methods inside a class and controlling how the data is accessed or modified.

It helps protect important information from accidental changes.

Python commonly uses these naming conventions:

| Type | Syntax | Meaning |
| --- | --- | --- |
| Public | `name` | Accessible normally |
| Protected | `_name` | Intended for internal or subclass use |
| Private | `__name` | Name-mangled to discourage direct access |

Note: Python does not enforce strict private access like some other programming languages.

### **Example 1: Public variable**

```
class Employee:

    def __init__(self):
        self.name = "Ramesh"

emp = Employee()

print(emp.name)
```

**Output:**

```plaintext
Ramesh
```

The public variable can be accessed directly.

### **Example 2: Private variable**

```
class Employee:

    def __init__(self):
        self.__salary = 50000

    def display_salary(self):
        print("Salary:", self.__salary)

emp = Employee()

emp.display_salary()
```

**Output:**

```plaintext
Salary: 50000
```

Direct access like this normally raises an `AttributeError`:

```
print(emp.__salary)
```

### **Example 3: Encapsulation using getter and setter**

A getter reads a value, and a setter validates and updates it.

```
class Employee:

    def __init__(self, salary):
        self.__salary = salary

    def get_salary(self):
        return self.__salary

    def set_salary(self, salary):

        if salary > 0:
            self.__salary = salary
        else:
            print("Invalid salary")

emp = Employee(50000)

print("Old Salary:", emp.get_salary())

emp.set_salary(60000)

print("Updated Salary:", emp.get_salary())

emp.set_salary(-1000)
```

**Output:**

```plaintext
Old Salary: 50000
Updated Salary: 60000
Invalid salary
```

### **Example 4: Encapsulation using Python property**

The `@property` decorator provides a convenient way to access a controlled attribute.

```
class Employee:

    def __init__(self, salary):
        self.__salary = salary

    @property
    def salary(self):
        return self.__salary

    @salary.setter
    def salary(self, value):

        if value > 0:
            self.__salary = value
        else:
            raise ValueError("Salary must be positive")

emp = Employee(50000)

print(emp.salary)

emp.salary = 70000

print(emp.salary)
```

**Output:**

```plaintext
50000
70000
```

**Azure Data Engineering use case:**

Encapsulation can help validate database connection settings, storage configuration, employee information and pipeline parameters before using them.

## **5\. Polymorphism in Python**

### **What is polymorphism?**

Polymorphism means **one interface, many forms**.

Different classes can have methods with the same name but perform different operations.

### **Example 1: Basic polymorphism**

```
class AzureDataFactory:

    def execute(self):
        print("Executing Azure Data Factory pipeline")

class Databricks:

    def execute(self):
        print("Executing Databricks notebook")

class AzureFunction:

    def execute(self):
        print("Executing Azure Function")

services = [
    AzureDataFactory(),
    Databricks(),
    AzureFunction()
]

for service in services:
    service.execute()
```

**Output:**

```plaintext
Executing Azure Data Factory pipeline
Executing Databricks notebook
Executing Azure Function
```

**Explanation:**

All three classes have the same method name, `execute()`.

However, each class performs a different operation.

### **Example 2: Polymorphism using inheritance**

```
class Employee:

    def work(self):
        print("Employee is working")

class DataEngineer(Employee):

    def work(self):
        print("Developing data pipelines")

class DevOpsEngineer(Employee):

    def work(self):
        print("Managing CI/CD pipelines")

emp1 = DataEngineer()
emp2 = DevOpsEngineer()

emp1.work()
emp2.work()
```

**Output:**

```plaintext
Developing data pipelines
Managing CI/CD pipelines
```

This is method overriding: child classes provide their own implementation of a parent method.

### **Example 3: Polymorphism in an ETL project**

```
class CSVLoader:

    def load_data(self):
        print("Loading data from CSV file")

class JSONLoader:

    def load_data(self):
        print("Loading data from JSON file")

class DatabaseLoader:

    def load_data(self):
        print("Loading data from database")

loaders = [
    CSVLoader(),
    JSONLoader(),
    DatabaseLoader()
]

for loader in loaders:
    loader.load_data()
```

**Output:**

```plaintext
Loading data from CSV file
Loading data from JSON file
Loading data from database
```

**Real-time Azure Data Engineering use case:**

A pipeline can use a common method such as `load_data()` for different source types:

-   CSV files from ADLS Gen2.

-   JSON files from REST APIs.

-   Records from Azure SQL Database.

-   Parquet files from a data lake.

## **6\. Abstraction in Python**

### **What is abstraction?**

Abstraction means hiding implementation details and exposing only the essential functionality.

For example, when you use an Azure Data Factory pipeline, you start or monitor the pipeline without needing to understand every internal operation.

Python supports abstraction using the `abc` module.

### **Important terms**

-   `ABC`: Abstract Base Class.

-   `abstractmethod`: Defines a method that child classes must implement.

-   Abstract classes cannot be instantiated while they have unimplemented abstract methods.

### **Example 1: Basic abstraction**

```
from abc import ABC, abstractmethod

class DataPipeline(ABC):

    @abstractmethod
    def extract_data(self):
        pass

    @abstractmethod
    def transform_data(self):
        pass

    @abstractmethod
    def load_data(self):
        pass

class EmployeePipeline(DataPipeline):

    def extract_data(self):
        print("Extracting employee data")

    def transform_data(self):
        print("Transforming employee data")

    def load_data(self):
        print("Loading employee data")

pipeline = EmployeePipeline()

pipeline.extract_data()
pipeline.transform_data()
pipeline.load_data()
```

**Output:**

```plaintext
Extracting employee data
Transforming employee data
Loading employee data
```

**Explanation:**

-   `DataPipeline` is an abstract class.

-   It defines three required methods.

-   `EmployeePipeline` implements all three methods.

-   We create an object of `EmployeePipeline`, not the incomplete abstract class.

### **Example 2: Abstraction with multiple data sources**

```
from abc import ABC, abstractmethod

class DataExtractor(ABC):

    @abstractmethod
    def extract(self):
        pass

class APIExtractor(DataExtractor):

    def extract(self):
        print("Extracting data from REST API")

class DatabaseExtractor(DataExtractor):

    def extract(self):
        print("Extracting data from Azure SQL")

class FileExtractor(DataExtractor):

    def extract(self):
        print("Extracting data from ADLS Gen2")

extractors = [
    APIExtractor(),
    DatabaseExtractor(),
    FileExtractor()
]

for extractor in extractors:
    extractor.extract()
```

**Output:**

```plaintext
Extracting data from REST API
Extracting data from Azure SQL
Extracting data from ADLS Gen2
```

Here, the abstract class defines the required interface, while each child class implements the actual extraction logic.

## **7\. Difference between the four OOP concepts**

| Concept | Meaning | Main purpose |
| --- | --- | --- |
| Inheritance | Reusing parent-class functionality | Code reuse |
| Encapsulation | Controlling access to data | Data protection |
| Polymorphism | Same method, different behaviour | Flexibility |
| Abstraction | Hiding implementation details | Simplification |

**Easy way to remember:**

-   Inheritance = Reuse.

-   Encapsulation = Protect.

-   Polymorphism = Different behaviours.

-   Abstraction = Hide complexity.

## **8\. Real-time Azure Data Engineering mini-project**

Now combine all four OOP concepts in one project.

**Project:** Employee Data ETL Framework

**Project architecture**

**Employee Data Sources**

CSV · REST API · Azure SQL

**Python OOP ETL Framework**

Inheritance · Encapsulation · Polymorphism · Abstraction

**Azure Data Lake Storage Gen2**

Raw → Transformed → Curated

**Azure SQL / Power BI**

Reporting and analytics

### **Step 1: Create project directory**

```
mkdir -p ~/azure-data-engineering/day12
cd ~/azure-data-engineering/day12
```

### **Step 2: Create Python file**

```
nano employee_etl.py
```

### **Step 3: Complete Python program**

```
from abc import ABC, abstractmethod

# Abstraction
class DataLoader(ABC):

    @abstractmethod
    def load(self, data):
        pass

# Inheritance
class EmployeeLoader(DataLoader):

    def __init__(self, destination):
        self.__destination = destination

    # Encapsulation
    @property
    def destination(self):
        return self.__destination

    def load(self, data):
        print("Loading employee records...")
        print("Destination:", self.__destination)
        print("Records:", len(data))

# Polymorphism
class ADLSLoader(DataLoader):

    def load(self, data):
        print("Loading records into ADLS Gen2")
        print("Records:", len(data))

class SQLLoader(DataLoader):

    def load(self, data):
        print("Loading records into Azure SQL")
        print("Records:", len(data))

# Employee data
employees = [
    {"id": 101, "name": "Ramesh", "department": "IT"},
    {"id": 102, "name": "Suresh", "department": "HR"},
    {"id": 103, "name": "Mahesh", "department": "Finance"}
]

# Objects
loader1 = EmployeeLoader("Employee Data Storage")
loader2 = ADLSLoader()
loader3 = SQLLoader()

# Execute
loader1.load(employees)
loader2.load(employees)
loader3.load(employees)
```

Run:

```
python3 employee_etl.py
```

**Expected output:**

```plaintext
Loading employee records...
Destination: Employee Data Storage
Records: 3
Loading records into ADLS Gen2
Records: 3
Loading records into Azure SQL
Records: 3
```

This is a learning example: the loaders print messages rather than actually connecting to Azure. Real Azure storage and database operations require SDKs, authentication, network access and appropriate permissions.

## **9\. Interview questions and answers**

**Q1. What is inheritance in Python?**

Inheritance allows a child class to reuse the properties and methods of a parent class.

**Q2. What is the difference between a parent class and a child class?**

A parent class provides functionality. A child class inherits and can extend or override that functionality.

**Q3. What is** `super()`**?**

`super()` allows a child class to call methods from its parent class.

**Q4. What is encapsulation?**

Encapsulation combines data and methods inside a class and controls access to the data.

**Q5. What is the difference between public, protected and private variables?**

-   Public: accessible normally.

-   Protected: intended for internal or subclass use.

-   Private: name-mangled using double underscores.

**Q6. What is polymorphism?**

Polymorphism allows different classes to implement the same method name with different behaviours.

**Q7. What is method overriding?**

Method overriding occurs when a child class provides its own implementation of a method inherited from its parent class.

**Q8. What is abstraction?**

Abstraction hides implementation details and exposes essential functionality.

**Q9. Which module supports abstraction in Python?**

The `abc` module.

**Q10. Can we create an object of an abstract class?**

Not while it has unimplemented abstract methods.

**Q11. What is the difference between abstraction and encapsulation?**

Abstraction hides implementation complexity. Encapsulation controls access to data and methods.

**Q12. Where can OOP be used in Azure Data Engineering?**

OOP can organize ETL pipelines, API integrations, data validation, database connections, storage loaders and reusable data-processing components.

## **10\. Hands-on exercises**

Try these exercises on Ubuntu.

**Exercise 1 – Inheritance**

Create a parent class `Employee` with:

-   Employee name

-   Employee ID

-   Display method

Create a child class `DataEngineer` with a method to display the technology.

**Exercise 2 – Encapsulation**

Create a `BankAccount` class.

-   Create a private balance variable.

-   Create a deposit method.

-   Create a withdrawal method.

-   Do not allow a negative balance.

**Exercise 3 – Polymorphism**

Create three classes:

-   CSVReader

-   JSONReader

-   APIReader

Each class must have a method named `read_data()`.

**Exercise 4 – Abstraction**

Create an abstract class called `DataSource`.

Define an abstract method `extract_data()`.

Create child classes:

-   AzureSQL

-   ADLS

-   RESTAPI

Implement the extraction method in each class.

## **11\. Day 12 knowledge test**

**Day 12 quiz**

0/5 answered

**1****.** **Which OOP concept allows a child class to reuse a parent class?**

Encapsulation

Inheritance

Abstraction

**2****.** **What does \_\_salary represent in a Python class?**

Private-style attribute

Public method

Class variable

**3****.** **One method name with different class behaviours is called?**

Polymorphism

Inheritance

Compilation

**4****.** **Which module supports abstract base classes?**

os

abc

json

**5****.** **What does super() do?**

Creates a new class

Calls parent-class functionality

Deletes an object

Submit answers

## **12\. Day 12 homework**

1.  Write a Python program demonstrating single inheritance.

2.  Write a program using private variables and getter/setter methods.

3.  Create three classes with the same method name to demonstrate polymorphism.

4.  Create an abstract class with two abstract methods.

5.  Build a small Employee ETL program using all four OOP concepts.

## **13\. Day 12 completion checklist**

-   Understand classes and objects.

-   Understand inheritance and `super()`.

-   Understand the five inheritance patterns.

-   Understand encapsulation and private attributes.

-   Understand polymorphism and method overriding.

-   Understand abstraction using `abc`.

-   Complete the Employee ETL mini-project.

-   Practise the interview questions.

**Next lesson – Day 13:** Python Exception Handling – `try`, `except`, `else`, `finally`, custom exceptions and error handling in Azure Data Engineering pipelines.