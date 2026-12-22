# **Python for Azure Data Engineers – Day 11 of 30**

**Topic: Object-Oriented Programming (OOP) – Classes, Objects, Constructors, Methods, Inheritance and Polymorphism**

Beginner to Intermediate

Hands-on Training

**Environment:** Ubuntu 24.04
**Language:** Python 3
**Workspace:** `~/azure-data-engineering/day11`
**Course:** Python for Azure Data Engineers

## **1\. Today's learning objectives**

By the end of Day 11, you will understand:

1.  What Object-Oriented Programming (OOP) is.

2.  Difference between classes and objects.

3.  How to create classes and objects.

4.  What attributes and methods are.

5.  How to use the `self` keyword.

6.  How to use the `__init__()` constructor.

7.  Difference between instance and class variables.

8.  What inheritance is.

9.  What encapsulation is.

10.  What polymorphism is.

11.  What abstraction is.

12.  How to develop an Employee Management application using OOP.

13.  How OOP is used in real-time Azure Data Engineering projects.

## **2\. What is Object-Oriented Programming?**

Object-Oriented Programming (OOP) is a programming approach that organizes code using **classes and objects**.

It helps developers build reusable, maintainable and organized applications.

In Python, OOP is commonly used for:

-   Employee management systems.

-   Banking applications.

-   Data processing frameworks.

-   API integrations.

-   Database connections.

-   Azure automation applications.

-   ETL and data pipeline development.

### **Real-time example**

Consider an employee management application.

Each employee has:

-   Employee ID.

-   Employee name.

-   Department.

-   Salary.

Each employee can perform operations such as:

-   Display employee details.

-   Calculate annual salary.

-   Update salary.

-   Change department.

We can represent an employee using a Python class.

## **3\. What is a class?**

A class is a blueprint or template used to create objects.

Example:

```
class Employee:

    def display(self):
        print("Employee details")
```

Here:

-   `class` is a Python keyword.

-   `Employee` is the class name.

-   `display()` is a method.

### **Create a file**

```
cd ~/azure-data-engineering/day11
nano main.py
```

Add:

```
class Employee:

    def display(self):
        print("Welcome to Employee Management System")

emp = Employee()

emp.display()
```

Run:

```
python3 main.py
```

Output:

```plaintext
Welcome to Employee Management System
```

Explanation:

-   `Employee` is the class.

-   `emp` is an object.

-   `Employee()` creates an object.

-   `emp.display()` calls the class method.

## **4\. What is an object?**

An object is an instance of a class.

A single class can create multiple objects.

Example:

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

Output:

```plaintext
Employee information
Employee information
Employee information
```

Here, `emp1`, `emp2` and `emp3` are three different objects of the same class.

**Real-time example:**

An employee management application can create thousands of employee objects using one Employee class.

## **5\. What are attributes?**

Attributes are variables associated with an object or class.

Example:

```
class Employee:

    def display(self):

        self.emp_id = 101
        self.name = "Ravi"
        self.department = "IT"
        self.salary = 50000

        print("Employee ID:", self.emp_id)
        print("Name:", self.name)
        print("Department:", self.department)
        print("Salary:", self.salary)

emp = Employee()

emp.display()
```

Output:

```plaintext
Employee ID: 101
Name: Ravi
Department: IT
Salary: 50000
```

In this example:

-   `emp_id` is an attribute.

-   `name` is an attribute.

-   `department` is an attribute.

-   `salary` is an attribute.

The keyword `self` refers to the current object.

## **6\. Understanding self keyword**

The `self` keyword represents the current instance of the class.

It allows methods to access attributes and other methods belonging to that object.

Example:

```
class Employee:

    def display(self, name, salary):

        self.name = name
        self.salary = salary

        print("Name:", self.name)
        print("Salary:", self.salary)

emp1 = Employee()

emp1.display("Ravi", 50000)
```

Output:

```plaintext
Name: Ravi
Salary: 50000
```

Another example with two objects:

```
class Employee:

    def display(self, name, salary):

        self.name = name
        self.salary = salary

        print(self.name, self.salary)

emp1 = Employee()
emp2 = Employee()

emp1.display("Ravi", 50000)
emp2.display("Kiran", 65000)
```

Output:

```plaintext
Ravi 50000
Kiran 65000
```

Each object maintains its own instance attributes.

**Important:** `self` is a naming convention, not a reserved Python keyword. However, you should use `self` for instance methods.

## **7\. What is the** **init****() constructor?**

The `__init__()` method is automatically called when an object is created.

It initializes the object's attributes.

Example:

```
class Employee:

    def __init__(self, emp_id, name, salary):

        self.emp_id = emp_id
        self.name = name
        self.salary = salary

    def display(self):

        print("Employee ID:", self.emp_id)
        print("Name:", self.name)
        print("Salary:", self.salary)

emp1 = Employee(101, "Ravi", 50000)

emp1.display()
```

Output:

```plaintext
Employee ID: 101
Name: Ravi
Salary: 50000
```

Explanation:

-   `__init__()` initializes an object.

-   `self.emp_id` stores employee ID.

-   `self.name` stores employee name.

-   `self.salary` stores salary.

-   `Employee(101, "Ravi", 50000)` creates the object and passes values to the constructor.

### **Create multiple employees**

```
class Employee:

    def __init__(self, emp_id, name, department, salary):

        self.emp_id = emp_id
        self.name = name
        self.department = department
        self.salary = salary

    def display(self):

        print("ID:", self.emp_id)
        print("Name:", self.name)
        print("Department:", self.department)
        print("Salary:", self.salary)

emp1 = Employee(101, "Ravi", "IT", 50000)

emp2 = Employee(102, "Kiran", "HR", 65000)

emp3 = Employee(103, "Priya", "Finance", 70000)

emp1.display()
emp2.display()
emp3.display()
```

Output:

```plaintext
ID: 101
Name: Ravi
Department: IT
Salary: 50000

ID: 102
Name: Kiran
Department: HR
Salary: 65000

ID: 103
Name: Priya
Department: Finance
Salary: 70000
```

## **8\. What are methods?**

Methods are functions defined inside a class.

They describe the operations an object can perform.

Example:

```
class Employee:

    def __init__(self, name, salary):

        self.name = name
        self.salary = salary

    def display(self):

        print("Name:", self.name)

    def annual_salary(self):

        return self.salary * 12

    def update_salary(self, new_salary):

        self.salary = new_salary

emp = Employee("Ravi", 50000)

emp.display()

print("Annual Salary:", emp.annual_salary())

emp.update_salary(60000)

print("Updated Salary:", emp.salary)
```

Output:

```plaintext
Name: Ravi
Annual Salary: 600000
Updated Salary: 60000
```

### **Common types of methods**

| Method type | Description |
| --- | --- |
| Instance method | Works with object attributes using `self` |
| Class method | Works with class-level data using `cls` |
| Static method | Utility method that does not need `self` or `cls` |

## **9\. Instance variables and class variables**

### **Instance variables**

Instance variables belong to individual objects.

Example:

```
class Employee:

    def __init__(self, name, salary):

        self.name = name
        self.salary = salary

emp1 = Employee("Ravi", 50000)

emp2 = Employee("Kiran", 65000)

print(emp1.name)
print(emp2.name)
```

Each object stores its own employee information.

### **Class variables**

Class variables are shared through the class and are normally used for common information.

Example:

```
class Employee:

    company = "ABC Technologies"

    def __init__(self, name, salary):

        self.name = name
        self.salary = salary

emp1 = Employee("Ravi", 50000)

emp2 = Employee("Kiran", 65000)

print(emp1.company)
print(emp2.company)
```

Output:

```plaintext
ABC Technologies
ABC Technologies
```

### **Difference**

| Instance variable | Class variable |
| --- | --- |
| Belongs to an object | Belongs to the class |
| Usually defined using `self` | Defined directly inside the class |
| Each object can have different values | Shared as a class attribute |
| Example: employee name | Example: company name |

## **10\. What is inheritance?**

Inheritance allows one class to reuse attributes and methods from another class.

The existing class is called the parent class or base class.

The new class is called the child class or derived class.

Example:

```
class Employee:

    def display(self):
        print("Employee details")

class Manager(Employee):

    def manage_team(self):
        print("Managing employee team")

manager = Manager()

manager.display()

manager.manage_team()
```

Output:

```plaintext
Employee details
Managing employee team
```

Here:

-   `Employee` is the parent class.

-   `Manager` is the child class.

-   `Manager` inherits the `display()` method.

### **Inheritance with constructors**

```
class Employee:

    def __init__(self, name, salary):

        self.name = name
        self.salary = salary

    def display(self):

        print("Name:", self.name)
        print("Salary:", self.salary)

class Manager(Employee):

    def __init__(self, name, salary, department):

        super().__init__(name, salary)

        self.department = department

    def show_department(self):

        print("Department:", self.department)

manager = Manager("Ravi", 90000, "IT")

manager.display()

manager.show_department()
```

Output:

```plaintext
Name: Ravi
Salary: 90000
Department: IT
```

`super()` is used to call methods from the parent class.

### **Types of inheritance**

| Type | Description |
| --- | --- |
| Single | One child inherits from one parent |
| Multiple | One child inherits from multiple parents |
| Multilevel | A class inherits from a child class |
| Hierarchical | Multiple child classes inherit from one parent |
| Hybrid | Combination of inheritance types |

### **Single inheritance example**

```
class Parent:

    def show(self):
        print("Parent class")

class Child(Parent):

    def display(self):
        print("Child class")

obj = Child()

obj.show()
obj.display()
```

### **Multiple inheritance example**

```
class Employee:

    def employee_info(self):
        print("Employee information")

class Department:

    def department_info(self):
        print("IT Department")

class Manager(Employee, Department):

    def manager_info(self):
        print("Manager information")

obj = Manager()

obj.employee_info()
obj.department_info()
obj.manager_info()
```

## **11\. What is encapsulation?**

Encapsulation means grouping data and methods together inside a class and controlling access to internal data.

Python uses naming conventions to indicate different levels of access.

Example:

```
class Employee:

    def __init__(self):

        self.name = "Ravi"
        self._department = "IT"
        self.__salary = 50000

    def display_salary(self):

        print("Salary:", self.__salary)

emp = Employee()

print(emp.name)

print(emp._department)

emp.display_salary()
```

Output:

```plaintext
Ravi
IT
Salary: 50000
```

Explanation:

| Variable | Convention |
| --- | --- |
| `name` | Public |
| `_department` | Protected-style convention |
| `__salary` | Private-style name mangling |

**Important:** Python does not enforce strict private access like some other languages. A double underscore triggers name mangling, but it does not make data completely inaccessible.

### **Practical encapsulation example**

```
class BankAccount:

    def __init__(self, balance):

        self.__balance = balance

    def deposit(self, amount):

        if amount > 0:
            self.__balance += amount

    def get_balance(self):

        return self.__balance

account = BankAccount(10000)

account.deposit(5000)

print("Balance:", account.get_balance())
```

Output:

```plaintext
Balance: 15000
```

## **12\. What is polymorphism?**

Polymorphism means one interface or method name can have different behavior depending on the object.

Example:

```
class Employee:

    def work(self):
        print("Employee is working")

class Developer:

    def work(self):
        print("Developer is writing code")

class DataEngineer:

    def work(self):
        print("Data Engineer is building pipelines")

employees = [
    Employee(),
    Developer(),
    DataEngineer()
]

for employee in employees:

    employee.work()
```

Output:

```plaintext
Employee is working
Developer is writing code
Data Engineer is building pipelines
```

The same method name `work()` behaves differently for different objects.

### **Polymorphism with inheritance**

```
class DataPipeline:

    def run(self):
        print("Running generic data pipeline")

class AzurePipeline(DataPipeline):

    def run(self):
        print("Running Azure data pipeline")

class AWSDataPipeline(DataPipeline):

    def run(self):
        print("Running AWS data pipeline")

pipelines = [
    AzurePipeline(),
    AWSDataPipeline()
]

for pipeline in pipelines:
    pipeline.run()
```

Output:

```plaintext
Running Azure data pipeline
Running AWS data pipeline
```

## **13\. What is abstraction?**

Abstraction means hiding implementation details and exposing only the necessary interface.

Python supports abstraction using the `abc` module.

Example:

```
from abc import ABC, abstractmethod

class DataSource(ABC):

    @abstractmethod
    def connect(self):
        pass

class AzureDataLake(DataSource):

    def connect(self):
        print("Connecting to Azure Data Lake")

class LocalFile(DataSource):

    def connect(self):
        print("Connecting to local file")

source1 = AzureDataLake()

source2 = LocalFile()

source1.connect()

source2.connect()
```

Output:

```plaintext
Connecting to Azure Data Lake
Connecting to local file
```

Here:

-   `DataSource` is an abstract class.

-   `connect()` is an abstract method.

-   Child classes implement their own connection logic.

You cannot directly instantiate `DataSource` because it contains an abstract method that has not been implemented.

## **14\. Static methods and class methods**

### **Static method**

A static method does not need access to instance or class variables.

Example:

```
class Employee:

    @staticmethod
    def company_policy():

        print("Employees must follow company policies")

Employee.company_policy()
```

### **Class method**

A class method receives the class itself as the first argument, conventionally named `cls`.

Example:

```
class Employee:

    company = "ABC Technologies"

    @classmethod
    def show_company(cls):

        print("Company:", cls.company)

Employee.show_company()
```

### **Difference**

| Static method | Class method |
| --- | --- |
| Uses `@staticmethod` | Uses `@classmethod` |
| Does not automatically receive `self` or `cls` | Receives `cls` |
| Useful for independent utility logic | Useful for class-level operations |

## **15\. What is method overriding?**

Method overriding happens when a child class provides its own implementation of a method inherited from the parent class.

Example:

```
class Employee:

    def salary_details(self):
        print("Employee salary information")

class Manager(Employee):

    def salary_details(self):
        print("Manager salary information")

emp = Employee()

manager = Manager()

emp.salary_details()

manager.salary_details()
```

Output:

```plaintext
Employee salary information
Manager salary information
```

The child class overrides the parent's method.

# **16\. Mini Project – Employee Management System Using OOP**

Real-time Practical Project

### **Project objective**

Build an employee management application using Python OOP concepts.

Application features:

1.  Create employee records.

2.  Display employee details.

3.  Calculate annual salary.

4.  Update employee salary.

5.  Display department details.

6.  Create multiple employee objects.

7.  Use inheritance for employee roles.

8.  Store employee information in JSON.

### **Step 1: Create project directory**

```
cd ~/azure-data-engineering/day11

mkdir -p employee_project

cd employee_project
```

Create files:

```
touch main.py
touch employee.py
touch employees.json
```

Project structure:

```plaintext
employee_project/
│
├── main.py
├── employee.py
└── employees.json
```

### **Step 2: Create employee.py**

```
nano employee.py
```

Add:

```
class Employee:

    company = "ABC Technologies"

    def __init__(self, emp_id, name, department, salary):

        self.emp_id = emp_id
        self.name = name
        self.department = department
        self.salary = salary

    def display(self):

        print("\nEmployee ID:", self.emp_id)
        print("Name:", self.name)
        print("Department:", self.department)
        print("Salary:", self.salary)

    def annual_salary(self):

        return self.salary * 12

    def update_salary(self, new_salary):

        if new_salary < 0:
            raise ValueError("Salary cannot be negative")

        self.salary = new_salary

    def to_dict(self):

        return {
            "emp_id": self.emp_id,
            "name": self.name,
            "department": self.department,
            "salary": self.salary,
            "annual_salary": self.annual_salary()
        }

class Manager(Employee):

    def __init__(
        self,
        emp_id,
        name,
        department,
        salary,
        team_size
    ):

        super().__init__(
            emp_id,
            name,
            department,
            salary
        )

        self.team_size = team_size

    def display(self):

        super().display()

        print("Role: Manager")
        print("Team Size:", self.team_size)

class Developer(Employee):

    def display(self):

        super().display()

        print("Role: Developer")
```

### **Step 3: Create main.py**

```
nano main.py
```

Add:

```
import json

from employee import Employee, Manager, Developer

employees = []

def create_employees():

    emp1 = Employee(
        101,
        "Ravi",
        "IT",
        50000
    )

    emp2 = Manager(
        102,
        "Kiran",
        "Management",
        90000,
        10
    )

    emp3 = Developer(
        103,
        "Priya",
        "Development",
        70000
    )

    employees.extend([emp1, emp2, emp3])

def display_employees():

    for employee in employees:

        employee.display()

        print(
            "Annual Salary:",
            employee.annual_salary()
        )

def update_employee_salary():

    try:

        emp_id = int(input("Enter Employee ID: "))

        new_salary = float(
            input("Enter new monthly salary: ")
        )

        for employee in employees:

            if employee.emp_id == emp_id:

                employee.update_salary(new_salary)

                print("Salary updated successfully")

                return

        print("Employee not found")

    except ValueError as error:

        print("Invalid input:", error)

def save_employees():

    data = [
        employee.to_dict()
        for employee in employees
    ]

    with open("employees.json", "w", encoding="utf-8") as file:

        json.dump(data, file, indent=4)

    print("Employee data saved successfully")

def main():

    create_employees()

    while True:

        print("\n===== EMPLOYEE MANAGEMENT SYSTEM =====")

        print("1. Display Employees")
        print("2. Update Employee Salary")
        print("3. Save Employee Data")
        print("4. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":

            display_employees()

        elif choice == "2":

            update_employee_salary()

        elif choice == "3":

            save_employees()

        elif choice == "4":

            print("Application closed")

            break

        else:

            print("Invalid choice")

if __name__ == "__main__":

    main()
```

### **Step 4: Execute the application**

```
python3 main.py
```

Expected menu:

```plaintext
===== EMPLOYEE MANAGEMENT SYSTEM =====

1. Display Employees
2. Update Employee Salary
3. Save Employee Data
4. Exit

Enter your choice:
```

### **Step 5: Display employee details**

Select:

```plaintext
1
```

Expected output:

```plaintext
Employee ID: 101
Name: Ravi
Department: IT
Salary: 50000
Annual Salary: 600000

Employee ID: 102
Name: Kiran
Department: Management
Salary: 90000
Role: Manager
Team Size: 10
Annual Salary: 1080000

Employee ID: 103
Name: Priya
Department: Development
Salary: 70000
Role: Developer
Annual Salary: 840000
```

### **Step 6: Update employee salary**

Select:

```plaintext
2
```

Enter:

```plaintext
Enter Employee ID: 101
Enter new monthly salary: 60000
```

Output:

```plaintext
Salary updated successfully
```

### **Step 7: Save employee information**

Select:

```plaintext
3
```

Output:

```plaintext
Employee data saved successfully
```

Check the JSON file:

```
cat employees.json
```

You should see employee records with their monthly and annual salaries.

### **Step 8: Verify project structure**

```
ls -l
```

Expected:

```plaintext
employee.py
employees.json
main.py
```

### **Project architecture**

**Employee Management Application**

**Employee Base Class**

**Manager**

Inherits Employee

**Developer**

Inherits Employee

**Main application**

Create, display and update records

**employees.json**

Persistent employee data

## **17\. How OOP is used in Azure Data Engineering**

OOP is useful when developing reusable data ingestion and processing frameworks.

For example, suppose you need to ingest data from:

-   Local CSV files.

-   Azure Data Lake Storage Gen2.

-   REST APIs.

-   Azure SQL Database.

Instead of writing all logic in one large Python script, you can create reusable classes.

### **Example: Data source classes**

```
from abc import ABC, abstractmethod

class DataSource(ABC):

    @abstractmethod
    def read_data(self):
        pass

class CSVDataSource(DataSource):

    def read_data(self):

        print("Reading data from CSV file")

class AzureDataLakeSource(DataSource):

    def read_data(self):

        print("Reading data from Azure Data Lake")

class APIDataSource(DataSource):

    def read_data(self):

        print("Reading data from REST API")

sources = [
    CSVDataSource(),
    AzureDataLakeSource(),
    APIDataSource()
]

for source in sources:

    source.read_data()
```

Output:

```plaintext
Reading data from CSV file
Reading data from Azure Data Lake
Reading data from REST API
```

Here, the same `read_data()` interface is implemented differently for each source.

This demonstrates abstraction, inheritance and polymorphism.

**Real-time Azure project architecture:**

**Python OOP Data Ingestion Framework**

**CSV Reader**

**API Reader**

**ADLS Reader**

**SQL Reader**

**Transformation Class**

Clean and validate data

**Azure Data Lake Gen2**

Store processed data

In a real implementation, Azure authentication should use secure identity mechanisms such as Microsoft Entra ID and managed identities. Do not hardcode passwords or access keys in Python source code.

## **18\. Hands-on exercises**

Complete these exercises independently.

1.  Create an Employee class with employee ID, name and salary.

2.  Create three employee objects.

3.  Create an `__init__()` constructor.

4.  Create a method to calculate annual salary.

5.  Create a method to update employee salary.

6.  Create a class variable for company name.

7.  Create a Manager class that inherits Employee.

8.  Create a Developer class that inherits Employee.

9.  Implement method overriding.

10.  Create a BankAccount class using encapsulation.

11.  Create an abstract DataSource class.

12.  Create CSVDataSource and JSONDataSource child classes.

### **Solutions**

**Exercise 1 – Employee class**

```
class Employee:

    def __init__(self, emp_id, name, salary):

        self.emp_id = emp_id
        self.name = name
        self.salary = salary

emp = Employee(101, "Ravi", 50000)

print(emp.name)
print(emp.salary)
```

**Exercise 2 – Three objects**

```
class Employee:

    def __init__(self, name):

        self.name = name

emp1 = Employee("Ravi")
emp2 = Employee("Kiran")
emp3 = Employee("Priya")

print(emp1.name)
print(emp2.name)
print(emp3.name)
```

**Exercise 3 – Annual salary method**

```
class Employee:

    def __init__(self, salary):

        self.salary = salary

    def annual_salary(self):

        return self.salary * 12

emp = Employee(50000)

print(emp.annual_salary())
```

**Exercise 4 – Inheritance**

```
class Employee:

    def display(self):

        print("Employee details")

class Manager(Employee):

    def manage(self):

        print("Managing team")

obj = Manager()

obj.display()
obj.manage()
```

**Exercise 5 – Polymorphism**

```
class CSV:

    def read(self):
        print("Reading CSV")

class JSON:

    def read(self):
        print("Reading JSON")

for source in [CSV(), JSON()]:

    source.read()
```

**Exercise 6 – Encapsulation**

```
class BankAccount:

    def __init__(self, balance):

        self.__balance = balance

    def get_balance(self):

        return self.__balance

account = BankAccount(10000)

print(account.get_balance())
```

## **19\. Python OOP – Interview questions and answers**

**1\. What is OOP in Python?**

OOP is a programming approach that organizes code using classes and objects.

**2\. What is a class?**

A class is a blueprint used to create objects.

**3\. What is an object?**

An object is an instance of a class.

**4\. What is self?**

`self` refers to the current object instance.

**5\. What is the** **init****() method?**

It is an initializer automatically called when a new object is created.

**6\. What are attributes?**

Attributes are variables associated with classes or objects.

**7\. What are methods?**

Methods are functions defined inside a class.

**8\. What is inheritance?**

Inheritance allows a child class to reuse and extend functionality from a parent class.

**9\. What is encapsulation?**

Encapsulation groups data and related methods and provides controlled access to internal data.

**10\. What is polymorphism?**

Polymorphism allows different objects to provide different implementations of a common interface.

**11\. What is abstraction?**

Abstraction hides implementation details and exposes essential functionality.

**12\. What is super()?**

`super()` provides access to methods in the parent class or the next class in the method resolution order.

**13\. What is method overriding?**

It occurs when a child class provides its own implementation of an inherited method.

**14\. What is a class variable?**

A class variable is an attribute defined on the class and shared through the class.

**15\. What is an instance variable?**

An instance variable belongs to a particular object.

**16\. What is a static method?**

A method declared with `@staticmethod` that does not automatically receive `self` or `cls`.

**17\. What is a class method?**

A method declared with `@classmethod` that receives the class as `cls`.

**18\. What is multiple inheritance?**

It allows a class to inherit from more than one parent class.

**19\. What is the difference between a function and a method?**

A function is defined independently, while a method is defined inside a class and is associated with the class or its objects.

**20\. Why is OOP important in data engineering?**

It helps build reusable, modular and maintainable data ingestion, transformation and storage components.

## **20\. Day 11 knowledge test**

**Day 11 quiz**

0/8 answered

**1****.** **What is a class?**

A variable

A blueprint for creating objects

A loop

A module

**2****.** **What is an object?**

An instance of a class

A function

A keyword

A package

**3****.** **Which method initializes object attributes?**

start()

main()

\_\_init\_\_()

init()

**4****.** **What does self represent?**

Parent class

Current object

Module

Function

**5****.** **Which concept allows a child class to reuse a parent class?**

Polymorphism

Encapsulation

Inheritance

Abstraction

**6****.** **Which decorator defines a class method?**

@staticmethod

@classmethod

@abstractmethod

@property

**7****.** **Which concept hides implementation details?**

Abstraction

Looping

Iteration

File handling

**8****.** **Which function helps call parent class methods?**

parent()

base()

super()

self()

Submit answers

## **21\. Day 11 homework**

Complete the following practical assignment.

**Project: Employee and Department Management System**

Requirements:

1.  Create an Employee class.

2.  Add employee ID, name, department and salary.

3.  Create a constructor using `__init__()`.

4.  Create a method to display employee details.

5.  Create a method to calculate annual salary.

6.  Create a method to update salary.

7.  Create a Manager child class.

8.  Create a Developer child class.

9.  Implement method overriding.

10.  Save employee records into JSON.

11.  Read employee records from JSON.

12.  Handle invalid salary using exception handling.

## **22\. Day 11 revision**

| Concept | Meaning |
| --- | --- |
| Class | Blueprint |
| Object | Instance of a class |
| Attribute | Variable associated with an object or class |
| Method | Function inside a class |
| `self` | Current instance |
| `__init__()` | Object initializer |
| Inheritance | Reusing parent class functionality |
| Encapsulation | Organizing and controlling access to data |
| Polymorphism | Different implementations of a common interface |
| Abstraction | Hiding implementation details |
| `super()` | Access parent/next class methods |
| `@staticmethod` | Static utility method |
| `@classmethod` | Class-level method |

## **23\. Day 12 preview**

**Topic: Advanced Python Functions – Lambda, Map, Filter and Reduce**

Tomorrow you will learn:

1.  What lambda functions are.

2.  Difference between normal and lambda functions.

3.  How `map()` works.

4.  How `filter()` works.

5.  How `reduce()` works.

6.  Using lambda with lists and dictionaries.

7.  Sorting employee records using lambda.

8.  Filtering employee data based on salary.

9.  Transforming employee records using map.

10.  Building a practical employee data transformation application.

**Today's practical target**

By completing Day 11, you should be able to create Python classes, build objects, use constructors, implement inheritance and develop reusable data-processing components.

**Recommended practice:** Run the Employee Management System and experiment with adding a new employee role, such as `DataEngineer`, using inheritance.
