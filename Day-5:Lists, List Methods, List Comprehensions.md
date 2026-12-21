# **Day 5 – Python Lists and List Methods for Azure Data Engineer**

Day 5 of 30

Beginner Level

**Today's topics:** Python Lists, Creating Lists, Indexing, Slicing, Updating Elements, Adding Elements, Removing Elements, Sorting, Reversing, Nested Lists, List Operations, List Comprehensions and Real-Time Data Engineering Projects.

Welcome to Day 5 of your Python for Azure Data Engineer course.

During the previous four days, we covered:

| Day | Topics |
| --- | --- |
| Day 1 | Python Introduction, Variables and Data Types |
| Day 2 | Operators and Conditional Statements |
| Day 3 | Loops and Batch Processing |
| Day 4 | Strings, Indexing, Slicing and String Methods |
| **Day 5** | **Lists and List Methods** |

Today, we will learn how to store, access, update, add, remove and process multiple values using Python lists.

## **1\. Why Are Python Lists Important for Azure Data Engineers?**

Imagine that you are working on an Azure Data Engineering project.

Your organization receives employee information from multiple source systems.

You need to:

1.  Store multiple employee IDs.

2.  Store employee names and departments.

3.  Process multiple filenames.

4.  Identify duplicate records.

5.  Remove invalid records.

6.  Sort employee information.

7.  Process records in batches.

8.  Prepare data for further transformation.

Python lists help you manage collections of values.

**Real-time Data Engineering applications:**

| Requirement | Python list operation |
| --- | --- |
| Store employee IDs | List creation |
| Access employee records | Indexing |
| Extract records | Slicing |
| Add incoming records | `append()` |
| Add multiple records | `extend()` |
| Insert a record at a position | `insert()` |
| Remove invalid records | `remove()`, `pop()` |
| Remove all records | `clear()` |
| Sort employee data | `sort()`, `sorted()` |
| Reverse records | `reverse()` |
| Remove duplicates | List processing |
| Transform records | List comprehensions |

# **2\. What is a List in Python?**

A list is a built-in Python data type used to store multiple values in a single variable.

Lists are:

1.  Ordered.

2.  Mutable (changeable).

3.  Allow duplicate values.

4.  Able to store different data types.

### **Example**

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun"]

print(employees)
```

Output:

```plaintext
['Ramesh', 'Suresh', 'Kiran', 'Arun']
```

Here, we have stored four employee names in one variable.

### **Characteristics of Python Lists**

| Property | Description |
| --- | --- |
| Ordered | Elements maintain their sequence |
| Mutable | Elements can be changed |
| Duplicates | Duplicate values are allowed |
| Data types | Different types can be stored |
| Indexing | Supports positive and negative indexing |
| Slicing | Supports extracting portions of a list |

### **Example: Different data types in one list**

```
employee = [
    101,
    "Ramesh",
    65000.50,
    True
]

print(employee)
```

Output:

```plaintext
[101, 'Ramesh', 65000.5, True]
```

Here:

-   `101` is an integer.

-   `"Ramesh"` is a string.

-   `65000.50` is a float.

-   `True` is a Boolean.

**Important:** Lists are mutable, unlike tuples and strings.

# **3\. Creating Lists in Python**

Lists are created using square brackets `[]`.

### **Example 1: Create an empty list**

```
employees = []

print(employees)
```

Output:

```plaintext
[]
```

### **Example 2: Create a list of employee names**

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun"]

print(employees)
```

### **Example 3: Create a list of employee IDs**

```
employee_ids = [101, 102, 103, 104, 105]

print(employee_ids)
```

### **Example 4: Create a list of salaries**

```
salaries = [40000, 50000, 60000, 70000, 80000]

print(salaries)
```

### **Example 5: Create a mixed-data list**

```
employee = [101, "Ramesh", "IT", 65000, True]

print(employee)
```

### **Example 6: Create a nested list**

```
employees = [
    [101, "Ramesh", "IT"],
    [102, "Suresh", "HR"],
    [103, "Kiran", "Finance"]
]

print(employees)
```

A nested list means a list containing other lists.

We will study nested lists in more detail later.

# **4\. Check List Data Type Using type()**

We learned the `type()` function on Day 1.

Let's check the list data type.

```
employees = ["Ramesh", "Suresh", "Kiran"]

print(type(employees))
```

Output:

```plaintext
<class 'list'>
```

### **Check whether an object is a list**

Python provides `isinstance()`.

```
employees = ["Ramesh", "Suresh"]

print(isinstance(employees, list))
```

Output:

```plaintext
True
```

This is useful when validating incoming data structures.

# **5\. Accessing List Elements – Positive Indexing**

Python lists support indexing to access individual elements.

Indexing starts from zero.

Consider:

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun", "Raj"]
```

**Python list indexing**

## **0**

**Ramesh**

\-5

## **1**

**Suresh**

\-4

## **2**

**Kiran**

\-3

## **3**

**Arun**

\-2

## **4**

**Raj**

\-1

Positive indexNegative index

### **Example**

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun", "Raj"]

print(employees[0])
print(employees[1])
print(employees[2])
print(employees[3])
print(employees[4])
```

Output:

```plaintext
Ramesh
Suresh
Kiran
Arun
Raj
```

### **Practical example: Access employee IDs**

```
employee_ids = [101, 102, 103, 104, 105]

print("First Employee:", employee_ids[0])
print("Third Employee:", employee_ids[2])
print("Last Position:", employee_ids[4])
```

Output:

```plaintext
First Employee: 101
Third Employee: 103
Last Position: 105
```

**Real-time use case:** When you process a collection of employee records, indexing allows you to retrieve individual records from the list.

# **6\. Negative Indexing in Lists**

Negative indexing starts from the right side.

Example:

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun", "Raj"]

print(employees[-1])
print(employees[-2])
print(employees[-3])
print(employees[-4])
print(employees[-5])
```

Output:

```plaintext
Raj
Arun
Kiran
Suresh
Ramesh
```

### **Practical example**

```
file_names = [
    "employee.csv",
    "customer.json",
    "orders.parquet"
]

print("Latest list entry:", file_names[-1])
```

Output:

```plaintext
Latest list entry: orders.parquet
```

# **7\. List Slicing**

List slicing extracts multiple elements from a list.

### **Syntax**

```
list_name[start:end:step]
```

Where:

-   `start` specifies the starting index.

-   `end` specifies the stopping index (excluded).

-   `step` specifies how many positions to move.

### **Example 1: Basic slicing**

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun", "Raj"]

print(employees[0:3])
```

Output:

```plaintext
['Ramesh', 'Suresh', 'Kiran']
```

### **Example 2: Start from the beginning**

```
print(employees[:3])
```

Output:

```plaintext
['Ramesh', 'Suresh', 'Kiran']
```

### **Example 3: Slice until the end**

```
print(employees[2:])
```

Output:

```plaintext
['Kiran', 'Arun', 'Raj']
```

### **Example 4: Extract the last three records**

```
print(employees[-3:])
```

Output:

```plaintext
['Kiran', 'Arun', 'Raj']
```

### **Example 5: Extract every second element**

```
numbers = [10, 20, 30, 40, 50, 60]

print(numbers[::2])
```

Output:

```plaintext
[10, 30, 50]
```

### **Example 6: Reverse a list using slicing**

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun"]

print(employees[::-1])
```

Output:

```plaintext
['Arun', 'Kiran', 'Suresh', 'Ramesh']
```

### **Real-time Data Engineering example: Batch extraction**

Suppose you have 1,000 employee IDs and want to extract the first 100 records.

```
employee_ids = list(range(101, 1101))

batch = employee_ids[0:100]

print(batch)
print("Batch Size:", len(batch))
```

This extracts the first 100 employee IDs.

**Important:** Slicing returns a new list. It does not remove the selected elements from the original list.

# **8\. Updating List Elements**

Python lists are mutable. This means you can modify existing elements after creating a list.

### **Example 1: Update one element**

```
employees = ["Ramesh", "Suresh", "Kiran"]

employees[1] = "Arun"

print(employees)
```

Output:

```plaintext
['Ramesh', 'Arun', 'Kiran']
```

Here, the element at index 1 is changed from `Suresh` to `Arun`.

### **Example 2: Update multiple elements using slicing**

```
departments = ["IT", "HR", "Finance", "Sales"]

departments[1:3] = ["Marketing", "Operations"]

print(departments)
```

Output:

```plaintext
['IT', 'Marketing', 'Operations', 'Sales']
```

### **Example 3: Update employee information**

```
employee = ["Ramesh", "IT", 50000]

employee[1] = "Data Engineering"
employee[2] = 65000

print(employee)
```

Output:

```plaintext
['Ramesh', 'Data Engineering', 65000]
```

**Real-time use case:** You may need to update records during data standardization or transformation. For production employee records, dictionaries are usually more readable than lists with fixed field positions.

# **9\. Adding Elements to Lists**

Python provides three important methods for adding elements:

1.  `append()`

2.  `insert()`

3.  `extend()`

## **9.1 append()**

The `append()` method adds one element at the end of a list.

### **Syntax**

```
list_name.append(element)
```

Example:

```
employees = ["Ramesh", "Suresh"]

employees.append("Kiran")

print(employees)
```

Output:

```plaintext
['Ramesh', 'Suresh', 'Kiran']
```

### **Example: Add an employee ID**

```
employee_ids = [101, 102, 103]

employee_ids.append(104)

print(employee_ids)
```

Output:

```plaintext
[101, 102, 103, 104]
```

### **Example: Append a dictionary**

```
employees = []

employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT"
}

employees.append(employee)

print(employees)
```

Output:

```plaintext
[{'id': 101, 'name': 'Ramesh', 'department': 'IT'}]
```

### **Real-time Data Engineering scenario**

Suppose you receive one employee record at a time from an API.

You can append each record to a list:

```
employees = []

employees.append({"id": 101, "name": "Ramesh"})
employees.append({"id": 102, "name": "Suresh"})
employees.append({"id": 103, "name": "Kiran"})

print(employees)
```

## **9.2 insert()**

The `insert()` method adds an element at a specified position.

### **Syntax**

```
list_name.insert(index, element)
```

Example:

```
employees = ["Ramesh", "Suresh", "Kiran"]

employees.insert(1, "Arun")

print(employees)
```

Output:

```plaintext
['Ramesh', 'Arun', 'Suresh', 'Kiran']
```

The new employee is inserted at index 1.

### **Example: Insert a new record**

```
employee_ids = [101, 102, 104, 105]

employee_ids.insert(2, 103)

print(employee_ids)
```

Output:

```plaintext
[101, 102, 103, 104, 105]
```

**Important:** Inserting elements near the beginning of a large Python list can be expensive because existing elements need to be shifted.

## **9.3 extend()**

The `extend()` method adds multiple elements from another iterable.

### **Syntax**

```
list_name.extend(iterable)
```

Example:

```
employees = ["Ramesh", "Suresh"]

new_employees = ["Kiran", "Arun"]

employees.extend(new_employees)

print(employees)
```

Output:

```plaintext
['Ramesh', 'Suresh', 'Kiran', 'Arun']
```

### **Real-time Data Engineering example**

Suppose two source systems send employee records.

You want to combine them into one list.

```
source1 = [101, 102, 103]

source2 = [104, 105, 106]

source1.extend(source2)

print(source1)
```

Output:

```plaintext
[101, 102, 103, 104, 105, 106]
```

## **9.4 Difference between append() and extend()**

This is an important Python interview question.

### **Using append()**

```
employees = ["Ramesh", "Suresh"]

employees.append(["Kiran", "Arun"])

print(employees)
```

Output:

```plaintext
['Ramesh', 'Suresh', ['Kiran', 'Arun']]
```

The entire second list becomes one nested element.

### **Using extend()**

```
employees = ["Ramesh", "Suresh"]

employees.extend(["Kiran", "Arun"])

print(employees)
```

Output:

```plaintext
['Ramesh', 'Suresh', 'Kiran', 'Arun']
```

The individual elements are added to the original list.

| append() | extend() |
| --- | --- |
| Adds one object | Adds each element from an iterable |
| Can create a nested list | Adds multiple individual elements |
| One argument required | One iterable argument required |

# **10\. Removing Elements from Lists**

Python provides several methods to remove elements.

The important methods are:

1.  `remove()`

2.  `pop()`

3.  `clear()`

4.  `del`

## **10.1 remove()**

The `remove()` method removes the first occurrence of a specified value.

### **Syntax**

```
list_name.remove(value)
```

Example:

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun"]

employees.remove("Suresh")

print(employees)
```

Output:

```plaintext
['Ramesh', 'Kiran', 'Arun']
```

### **Example: Remove an invalid employee ID**

```
employee_ids = [101, 102, 0, 104, 105]

employee_ids.remove(0)

print(employee_ids)
```

Output:

```plaintext
[101, 102, 104, 105]
```

**Important:** If the specified value does not exist, `remove()` raises a `ValueError`.

Safer approach:

```
employee_ids = [101, 102, 103]

if 105 in employee_ids:
    employee_ids.remove(105)
else:
    print("Employee ID not found")
```

## **10.2 pop()**

The `pop()` method removes and returns an element.

### **Syntax**

```
list_name.pop(index)
```

Example:

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun"]

removed_employee = employees.pop()

print("Removed:", removed_employee)
print("Remaining:", employees)
```

Output:

```plaintext
Removed: Arun
Remaining: ['Ramesh', 'Suresh', 'Kiran']
```

By default, `pop()` removes the last element.

### **Remove an element at a specified index**

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun"]

removed_employee = employees.pop(1)

print("Removed:", removed_employee)
print(employees)
```

Output:

```plaintext
Removed: Suresh
['Ramesh', 'Kiran', 'Arun']
```

### **Real-time Data Engineering example**

```
pending_records = [101, 102, 103, 104, 105]

record = pending_records.pop(0)

print("Processing Record:", record)
print("Remaining Records:", pending_records)
```

This simulates taking the first record from a pending list. For very large queue-like workloads, Python's `collections.deque` is generally more efficient than repeatedly using `pop(0)`.

## **10.3 clear()**

The `clear()` method removes all elements from a list.

Example:

```
employees = ["Ramesh", "Suresh", "Kiran"]

employees.clear()

print(employees)
```

Output:

```plaintext
[]
```

The list still exists, but it is empty.

## **10.4 del**

The `del` statement deletes an element or a section of a list.

### **Delete one element**

```
employees = ["Ramesh", "Suresh", "Kiran"]

del employees[1]

print(employees)
```

Output:

```plaintext
['Ramesh', 'Kiran']
```

### **Delete multiple elements**

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun", "Raj"]

del employees[1:3]

print(employees)
```

Output:

```plaintext
['Ramesh', 'Arun', 'Raj']
```

### **Delete the entire variable**

```
employees = ["Ramesh", "Suresh", "Kiran"]

del employees
```

The variable name is removed.

# **11\. Sorting Lists**

Sorting means arranging list elements in a particular order.

Python provides:

1.  `sort()`

2.  `sorted()`

## **11.1 sort()**

The `sort()` method modifies the original list.

Example:

```
employee_names = ["Ramesh", "Arun", "Kiran", "Suresh"]

employee_names.sort()

print(employee_names)
```

Output:

```plaintext
['Arun', 'Kiran', 'Ramesh', 'Suresh']
```

The list is sorted in ascending alphabetical order.

### **Sort numbers**

```
salaries = [60000, 40000, 80000, 50000]

salaries.sort()

print(salaries)
```

Output:

```plaintext
[40000, 50000, 60000, 80000]
```

### **Sort in descending order**

```
salaries = [60000, 40000, 80000, 50000]

salaries.sort(reverse=True)

print(salaries)
```

Output:

```plaintext
[80000, 60000, 50000, 40000]
```

## **11.2 sorted()**

The `sorted()` function returns a new sorted list and keeps the original list unchanged.

Example:

```
employees = ["Ramesh", "Arun", "Kiran", "Suresh"]

result = sorted(employees)

print("Original:", employees)
print("Sorted:", result)
```

Output:

```plaintext
Original: ['Ramesh', 'Arun', 'Kiran', 'Suresh']
Sorted: ['Arun', 'Kiran', 'Ramesh', 'Suresh']
```

### **Difference between sort() and sorted()**

| sort() | sorted() |
| --- | --- |
| List method | Built-in function |
| Modifies original list | Returns a new list |
| Returns `None` | Returns sorted list |
| Used with lists | Works with any iterable |

### **Real-time Data Engineering example: Sort salaries**

```
salaries = [65000, 45000, 75000, 55000]

sorted_salaries = sorted(salaries, reverse=True)

print(sorted_salaries)
```

Output:

```plaintext
[75000, 65000, 55000, 45000]
```

## **11.3 Sorting dictionaries inside a list**

This is particularly important for Data Engineers.

```
employees = [
    {"id": 101, "name": "Ramesh", "salary": 65000},
    {"id": 102, "name": "Suresh", "salary": 45000},
    {"id": 103, "name": "Kiran", "salary": 75000}
]

sorted_employees = sorted(
    employees,
    key=lambda employee: employee["salary"]
)

for employee in sorted_employees:
    print(employee)
```

Output:

```plaintext
{'id': 102, 'name': 'Suresh', 'salary': 45000}
{'id': 101, 'name': 'Ramesh', 'salary': 65000}
{'id': 103, 'name': 'Kiran', 'salary': 75000}
```

Here:

-   `sorted()` creates a new sorted list.

-   `key` tells Python which value to sort by.

-   `lambda` is a small anonymous function. We will study it in detail on Day 7.

# **12\. Reversing Lists**

Python provides two common approaches to reverse a list.

## **12.1 reverse()**

The `reverse()` method reverses the original list in place.

Example:

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun"]

employees.reverse()

print(employees)
```

Output:

```plaintext
['Arun', 'Kiran', 'Suresh', 'Ramesh']
```

## **12.2 Using slicing**

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun"]

result = employees[::-1]

print(result)
```

Output:

```plaintext
['Arun', 'Kiran', 'Suresh', 'Ramesh']
```

Unlike `reverse()`, slicing creates a new list.

# **13\. Finding Elements in Lists**

Python provides the following useful list operations.

### **A. index()**

Returns the index of the first occurrence of a value.

```
employees = ["Ramesh", "Suresh", "Kiran"]

print(employees.index("Suresh"))
```

Output:

```plaintext
1
```

### **B. count()**

Returns the number of occurrences of a value.

```
departments = ["IT", "HR", "IT", "Finance", "IT"]

print(departments.count("IT"))
```

Output:

```plaintext
3
```

### **C. Membership using in**

```
employees = ["Ramesh", "Suresh", "Kiran"]

print("Ramesh" in employees)
print("Arun" in employees)
```

Output:

```plaintext
True
False
```

### **Real-time example: Find duplicate departments**

```
departments = ["IT", "HR", "IT", "Finance", "HR"]

for department in departments:

    if departments.count(department) > 1:
        print(department, "is repeated")
```

This works but prints repeated values more than once. It also repeatedly scans the list. We will learn more efficient duplicate detection using sets and dictionaries in the next lessons.

# **14\. Copying Lists**

Python supports copying lists in different ways.

This topic is important because lists are mutable.

### **Example 1: Assignment is not a copy**

```
employees = ["Ramesh", "Suresh", "Kiran"]

new_employees = employees

new_employees.append("Arun")

print(employees)
print(new_employees)
```

Output:

```plaintext
['Ramesh', 'Suresh', 'Kiran', 'Arun']
['Ramesh', 'Suresh', 'Kiran', 'Arun']
```

Why?

Both variables refer to the same list object.

### **Example 2: Using copy()**

```
employees = ["Ramesh", "Suresh", "Kiran"]

new_employees = employees.copy()

new_employees.append("Arun")

print("Original:", employees)
print("Copied:", new_employees)
```

Output:

```plaintext
Original: ['Ramesh', 'Suresh', 'Kiran']
Copied: ['Ramesh', 'Suresh', 'Kiran', 'Arun']
```

### **Example 3: Using slicing to copy**

```
employees = ["Ramesh", "Suresh", "Kiran"]

new_employees = employees[:]

print(new_employees)
```

### **Important: Shallow copy**

`copy()` and slicing create shallow copies.

When a list contains nested mutable objects, those inner objects are still shared.

Example:

```
employees = [
    ["Ramesh", 65000],
    ["Suresh", 55000]
]

new_employees = employees.copy()

new_employees[0][1] = 70000

print(employees)
```

Output:

```plaintext
[['Ramesh', 70000], ['Suresh', 55000]]
```

The inner list was shared.

To create an independent nested copy, you can use:

```
import copy

new_employees = copy.deepcopy(employees)
```

We will not need deep copying frequently in basic Data Engineering pipelines, but you should understand the difference.

# **15\. List Concatenation**

List concatenation combines two or more lists.

The `+` operator is used.

Example:

```
source1 = [101, 102, 103]

source2 = [104, 105, 106]

combined = source1 + source2

print(combined)
```

Output:

```plaintext
[101, 102, 103, 104, 105, 106]
```

### **Real-time Data Engineering example**

Suppose two departments send employee IDs.

```
it_employees = [101, 102, 103]

hr_employees = [201, 202, 203]

all_employees = it_employees + hr_employees

print(all_employees)
```

Output:

```plaintext
[101, 102, 103, 201, 202, 203]
```

**Difference between** `+` **and** `extend()`**:**

-   `+` creates a new combined list.

-   `extend()` modifies the existing list.

# **16\. Nested Lists in Python**

A nested list is a list containing one or more lists.

Example:

```
employees = [
    ["Ramesh", 65000, "IT"],
    ["Suresh", 55000, "HR"],
    ["Kiran", 75000, "Finance"]
]

print(employees)
```

### **Access individual nested-list elements**

```
print(employees[0])
```

Output:

```plaintext
['Ramesh', 65000, 'IT']
```

Access the employee name:

```
print(employees[0][0])
```

Output:

```plaintext
Ramesh
```

Access the salary:

```
print(employees[0][1])
```

Output:

```plaintext
65000
```

Access the department:

```
print(employees[0][2])
```

Output:

```plaintext
IT
```

### **Iterate through a nested list**

```
employees = [
    ["Ramesh", 65000, "IT"],
    ["Suresh", 55000, "HR"],
    ["Kiran", 75000, "Finance"]
]

for employee in employees:

    print("Name:", employee[0])

    print("Salary:", employee[1])

    print("Department:", employee[2])

    print("----------------")
```

### **Real-time Data Engineering example**

Nested lists can represent simple tabular data:

```
employee_data = [
    ["ID", "Name", "Department"],
    [101, "Ramesh", "IT"],
    [102, "Suresh", "HR"],
    [103, "Kiran", "Finance"]
]

for record in employee_data:
    print(record)
```

However, for real employee datasets, a list of dictionaries is usually more readable because each field has a named key.

# **17\. List Comprehensions**

List comprehensions are a concise way to create lists using an iterable and an optional condition.

This is an important Python concept for Data Engineering.

### **Normal for loop**

Suppose you want to create a list of numbers from 1 to 5.

```
numbers = []

for i in range(1, 6):

    numbers.append(i)

print(numbers)
```

Output:

```plaintext
[1, 2, 3, 4, 5]
```

### **Same program using list comprehension**

```
numbers = [i for i in range(1, 6)]

print(numbers)
```

Output:

```plaintext
[1, 2, 3, 4, 5]
```

### **Syntax**

```
new_list = [expression for item in iterable]
```

There are three important parts:

-   Expression: What value should be stored.

-   Item: The current element.

-   Iterable: The source collection.

## **17.1 List comprehension with conditions**

Example: Generate even numbers.

Normal loop:

```
even_numbers = []

for number in range(1, 11):

    if number % 2 == 0:
        even_numbers.append(number)

print(even_numbers)
```

Using list comprehension:

```
even_numbers = [
    number for number in range(1, 11)
    if number % 2 == 0
]

print(even_numbers)
```

Output:

```plaintext
[2, 4, 6, 8, 10]
```

### **Example: Generate odd numbers**

```
odd_numbers = [
    number for number in range(1, 11)
    if number % 2 != 0
]

print(odd_numbers)
```

Output:

```plaintext
[1, 3, 5, 7, 9]
```

## **17.2 List comprehension with string operations**

Example:

```
employees = ["ramesh", "suresh", "kiran", "arun"]

cleaned_names = [
    employee.title() for employee in employees
]

print(cleaned_names)
```

Output:

```plaintext
['Ramesh', 'Suresh', 'Kiran', 'Arun']
```

## **17.3 List comprehension with filtering**

Suppose you want only active employees.

```
employees = [
    {"name": "Ramesh", "active": True},
    {"name": "Suresh", "active": False},
    {"name": "Kiran", "active": True},
    {"name": "Arun", "active": False}
]

active_employees = [
    employee for employee in employees
    if employee["active"]
]

print(active_employees)
```

Output:

```plaintext
[
    {'name': 'Ramesh', 'active': True},
    {'name': 'Kiran', 'active': True}
]
```

## **17.4 List comprehension with calculations**

```
salaries = [40000, 50000, 60000, 70000]

updated_salaries = [
    salary + 5000 for salary in salaries
]

print(updated_salaries)
```

Output:

```plaintext
[45000, 55000, 65000, 75000]
```

## **17.5 List comprehension with if-else**

Suppose you want to classify employee salaries.

```
salaries = [30000, 45000, 60000, 80000]

result = [
    "High" if salary >= 50000 else "Low"
    for salary in salaries
]

print(result)
```

Output:

```plaintext
['Low', 'Low', 'High', 'High']
```

## **17.6 Nested list comprehension**

Example:

```
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

result = [
    number
    for row in matrix
    for number in row
]

print(result)
```

Output:

```plaintext
[1, 2, 3, 4, 5, 6, 7, 8, 9]
```

### **Real-time Azure Data Engineering example**

Suppose you receive a list of employee records and need to extract only employee IDs.

```
employees = [
    {"id": 101, "name": "Ramesh"},
    {"id": 102, "name": "Suresh"},
    {"id": 103, "name": "Kiran"}
]

employee_ids = [
    employee["id"] for employee in employees
]

print(employee_ids)
```

Output:

```plaintext
[101, 102, 103]
```

**Important:** List comprehensions are concise and useful for simple transformations. For complicated validation or processing logic, normal for loops are often easier to understand and troubleshoot.

# **18\. Important Python List Methods – Quick Reference**

Here is a summary of the important list methods we learned today.

| Method | Purpose |
| --- | --- |
| `append()` | Add one element at the end |
| `insert()` | Add an element at a specified index |
| `extend()` | Add multiple elements |
| `remove()` | Remove the first matching value |
| `pop()` | Remove and return an element |
| `clear()` | Remove all elements |
| `sort()` | Sort the original list |
| `reverse()` | Reverse the original list |
| `index()` | Find the first matching position |
| `count()` | Count occurrences |
| `copy()` | Create a shallow copy |

Other important built-in operations:

| Function | Purpose |
| --- | --- |
| `len()` | Get number of elements |
| `max()` | Get maximum value |
| `min()` | Get minimum value |
| `sum()` | Calculate sum |
| `sorted()` | Return a new sorted list |
| `reversed()` | Return a reverse iterator |
| `list()` | Convert an iterable into a list |
| `any()` | Check whether at least one element is truthy |
| `all()` | Check whether every element is truthy |

### **Example using built-in functions**

```
salaries = [40000, 50000, 60000, 70000, 80000]

print("Total:", sum(salaries))

print("Maximum:", max(salaries))

print("Minimum:", min(salaries))

print("Number of Records:", len(salaries))
```

Output:

```plaintext
Total: 300000
Maximum: 80000
Minimum: 40000
Number of Records: 5
```

# **19\. List vs Tuple vs Set vs Dictionary**

This is a very important interview topic.

| Feature | List | Tuple | Set | Dictionary |
| --- | --- | --- | --- | --- |
| Syntax | `[]` | `()` | `{}` | `{key:value}` |
| Ordered | Yes | Yes | No guaranteed order | Yes (insertion order) |
| Mutable | Yes | No | Yes | Yes |
| Duplicates | Yes | Yes | No | Keys must be unique |
| Indexing | Yes | Yes | No | Access using keys |
| Main purpose | Collections | Fixed collections | Unique values | Key-value records |

### **Examples**

```
employees = ["Ramesh", "Suresh"]

departments = ("IT", "HR")

unique_departments = {"IT", "HR"}

employee = {
    "id": 101,
    "name": "Ramesh"
}
```

**Data Engineering perspective:**

-   Lists: Store collections of records.

-   Tuples: Store fixed groups of values.

-   Sets: Handle uniqueness and membership.

-   Dictionaries: Represent structured JSON-like records.

We will study tuples, sets and dictionaries in detail on Day 6.

# **20\. Mini Project 1 – Employee Record Management Using Lists**

Day 5 Main Practical Project

**Project name:** Employee Record Management and Data Transformation

### **Business scenario**

You are working as an Azure Data Engineer.

Your HR application sends employee records.

Your responsibility is to:

1.  Store incoming employee records.

2.  Add new employees.

3.  Remove invalid employees.

4.  Update employee details.

5.  Sort employees by salary.

6.  Extract employee IDs.

7.  Generate a final employee summary.

We will use lists and dictionaries together.

## **Step 1: Create your Ubuntu project directory**

```
mkdir -p ~/azure-data-engineering/day5
cd ~/azure-data-engineering/day5
```

## **Step 2: Create the Python file**

```
nano employee_management.py
```

## **Step 3: Write the complete Python program**

```
# Employee Record Management Project
# Python for Azure Data Engineering

print("EMPLOYEE RECORD MANAGEMENT")
print("==========================")

# Step 1: Create employee records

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
        "salary": 55000
    },

    {
        "id": 103,
        "name": "Kiran",
        "department": "Finance",
        "salary": 75000
    },

    {
        "id": 104,
        "name": "Arun",
        "department": "Sales",
        "salary": 45000
    }
]

# Step 2: Display incoming records

print("\nINCOMING EMPLOYEE RECORDS")

for employee in employees:

    print(employee)

# Step 3: Add a new employee

new_employee = {
    "id": 105,
    "name": "Raj",
    "department": "IT",
    "salary": 60000
}

employees.append(new_employee)

print("\nAFTER ADDING NEW EMPLOYEE")

for employee in employees:

    print(employee)

# Step 4: Update an employee salary

for employee in employees:

    if employee["id"] == 102:

        employee["salary"] = 62000

print("\nAFTER UPDATING SALARY")

for employee in employees:

    print(employee)

# Step 5: Identify and remove invalid employee records

valid_employees = []

invalid_employees = []

for employee in employees:

    if employee["id"] <= 0:

        invalid_employees.append(employee)

    else:

        valid_employees.append(employee)

# Step 6: Sort employees by salary

sorted_employees = sorted(
    valid_employees,
    key=lambda employee: employee["salary"],
    reverse=True
)

print("\nEMPLOYEES SORTED BY SALARY")

for employee in sorted_employees:

    print(employee)

# Step 7: Extract employee IDs using list comprehension

employee_ids = [
    employee["id"] for employee in valid_employees
]

print("\nEMPLOYEE IDS")

print(employee_ids)

# Step 8: Calculate statistics

total_employees = len(valid_employees)

total_salary = sum(
    employee["salary"] for employee in valid_employees
)

average_salary = (
    total_salary / total_employees
    if total_employees > 0
    else 0
)

print("\nFINAL EMPLOYEE SUMMARY")

print("Total Employees:", total_employees)

print("Invalid Employees:", len(invalid_employees))

print("Total Salary:", total_salary)

print("Average Salary:", average_salary)
```

## **Step 4: Execute the program**

```
python3 employee_management.py
```

Expected final summary:

```plaintext
FINAL EMPLOYEE SUMMARY

Total Employees: 5
Invalid Employees: 0
Total Salary: 317000
Average Salary: 63400.0
```

## **Step 5: Understand the project**

| Python concept | Usage |
| --- | --- |
| List | Stores multiple employee records |
| Dictionary | Stores employee fields |
| `append()` | Adds a new employee |
| for loop | Processes employees |
| `if` | Checks employee IDs |
| `sorted()` | Sorts employees by salary |
| List comprehension | Extracts employee IDs |
| `len()` | Calculates number of employees |
| `sum()` | Calculates total salaries |

### **Real-time Azure Data Engineering connection**

## **Employee data transformation architecture**

**HR Source System**

Employee API / CSV / JSON

**Python List Processing**

Add, update, filter and sort records

**Transformed Employee Records**

Cleaned and structured information

**Future ADLS Gen2 Integration**

Storage and downstream processing

**Important:** This is an in-memory learning project. In a real production environment, employee records would usually be read from files, databases or APIs, and large datasets would generally be transformed using Pandas or PySpark rather than repeatedly manipulated as Python lists.

# **21\. Mini Project 2 – Duplicate Employee ID Detection**

**Scenario:** Your company receives records from two HR source systems.

Some employee IDs are repeated. You need to identify unique and duplicate IDs.

### **Step 1: Create Python file**

```
nano duplicate_detection.py
```

### **Step 2: Write the program**

```
# Duplicate Employee ID Detection

employee_ids = [
    101, 102, 103, 104, 102,
    105, 106, 101, 107, 108
]

unique_ids = []

duplicate_ids = []

for employee_id in employee_ids:

    if employee_id in unique_ids:

        if employee_id not in duplicate_ids:
            duplicate_ids.append(employee_id)

    else:

        unique_ids.append(employee_id)

print("Original Employee IDs:")
print(employee_ids)

print("\nUnique Employee IDs:")
print(unique_ids)

print("\nDuplicate Employee IDs:")
print(duplicate_ids)

print("\nTotal Records:", len(employee_ids))

print("Unique Records:", len(unique_ids))

print("Duplicate IDs:", len(duplicate_ids))
```

### **Step 3: Run the program**

```
python3 duplicate_detection.py
```

Expected output:

```plaintext
Original Employee IDs:
[101, 102, 103, 104, 102, 105, 106, 101, 107, 108]

Unique Employee IDs:
[101, 102, 103, 104, 105, 106, 107, 108]

Duplicate Employee IDs:
[102, 101]

Total Records: 10
Unique Records: 8
Duplicate IDs: 2
```

### **Understanding the business logic**

This project uses the `in` membership operator to check whether an employee ID already exists.

For a small dataset, this approach is easy to understand.

For large datasets, repeated list membership checks can become slow. Python sets are generally more efficient for duplicate detection. We will cover sets on Day 6.

# **22\. Mini Project 3 – Batch Processing Using List Slicing**

**Scenario:** You receive 23 employee IDs, but you can only process five records at a time.

### **Complete program**

```
# Employee Batch Processing

employee_ids = list(range(101, 124))

batch_size = 5

total_records = len(employee_ids)

batch_number = 1

print("TOTAL RECORDS:", total_records)

for start in range(0, total_records, batch_size):

    batch = employee_ids[start:start + batch_size]

    print("\nBATCH NUMBER:", batch_number)

    print("EMPLOYEE IDS:", batch)

    print("RECORD COUNT:", len(batch))

    batch_number += 1

print("\nTOTAL BATCHES:", batch_number - 1)
```

### **Expected output**

```plaintext
TOTAL RECORDS: 23

BATCH NUMBER: 1
EMPLOYEE IDS: [101, 102, 103, 104, 105]
RECORD COUNT: 5

BATCH NUMBER: 2
EMPLOYEE IDS: [106, 107, 108, 109, 110]
RECORD COUNT: 5

BATCH NUMBER: 3
EMPLOYEE IDS: [111, 112, 113, 114, 115]
RECORD COUNT: 5

BATCH NUMBER: 4
EMPLOYEE IDS: [116, 117, 118, 119, 120]
RECORD COUNT: 5

BATCH NUMBER: 5
EMPLOYEE IDS: [121, 122, 123]
RECORD COUNT: 3

TOTAL BATCHES: 5
```

**Azure connection:** This illustrates the batch boundaries commonly used in data ingestion. Actual Azure pipelines need additional code to retrieve, transform and persist each batch.

# **23\. Common List Errors and Troubleshooting**

| Error | Reason | Solution |
| --- | --- | --- |
| `IndexError` | Accessing an invalid index | Check the list length |
| `ValueError` | Removing an element that does not exist | Check membership first |
| `TypeError` | Performing incompatible operations | Check data types |
| `AttributeError` | Calling a list method on the wrong type | Check the object type |
| Unexpected mutation | Multiple variables reference the same list | Use an appropriate copy |

### **Error 1: List index out of range**

Incorrect:

```
employees = ["Ramesh", "Suresh"]

print(employees[5])
```

Correct:

```
employees = ["Ramesh", "Suresh"]

if len(employees) > 5:
    print(employees[5])
else:
    print("Index does not exist")
```

### **Error 2: Removing an element that does not exist**

Incorrect:

```
employees = ["Ramesh", "Suresh"]

employees.remove("Kiran")
```

Correct:

```
employees = ["Ramesh", "Suresh"]

if "Kiran" in employees:
    employees.remove("Kiran")
else:
    print("Employee not found")
```

### **Error 3: Confusing append() and extend()**

Incorrect when you intend to add separate elements:

```
employees = ["Ramesh", "Suresh"]

employees.append(["Kiran", "Arun"])

print(employees)
```

Correct:

```
employees = ["Ramesh", "Suresh"]

employees.extend(["Kiran", "Arun"])

print(employees)
```

### **Error 4: Assigning the result of sort()**

Incorrect:

```
employees = ["Ramesh", "Arun", "Kiran"]

employees = employees.sort()

print(employees)
```

Output:

```plaintext
None
```

Why? The `sort()` method modifies the original list and returns `None`.

Correct:

```
employees = ["Ramesh", "Arun", "Kiran"]

employees.sort()

print(employees)
```

Or use:

```
employees = ["Ramesh", "Arun", "Kiran"]

sorted_employees = sorted(employees)

print(sorted_employees)
```

# **24\. Day 5 Hands-on Practice Exercises**

Complete these exercises on your Ubuntu 24.04 machine.

15 Practical Assignments

### **Exercise 1 – Create a list**

Create a list containing five employee names and print it.

### **Exercise 2 – List indexing**

Create:

```
employees = ["Ramesh", "Suresh", "Kiran", "Arun", "Raj"]
```

Print:

-   First employee.

-   Last employee.

-   Third employee.

-   Second-last employee.

### **Exercise 3 – List slicing**

Using the same employee list, extract the first three and last two employees.

### **Exercise 4 – Update elements**

Create:

```
departments = ["IT", "HR", "Finance"]
```

Change `HR` to `Sales`.

### **Exercise 5 – append()**

Create an employee ID list and add a new employee ID using `append()`.

### **Exercise 6 – insert()**

Insert employee ID `103` at index 2.

```
employee_ids = [101, 102, 104, 105]
```

### **Exercise 7 – extend()**

Combine two lists using `extend()`.

### **Exercise 8 – remove()**

Remove employee ID `103` from the following list:

```
employee_ids = [101, 102, 103, 104, 105]
```

### **Exercise 9 – pop()**

Remove the last employee from a list and display the removed employee.

### **Exercise 10 – Sorting**

Sort the following salaries in ascending and descending order.

```
salaries = [65000, 45000, 75000, 55000]
```

### **Exercise 11 – count()**

Count how many times `IT` appears in the following list.

```
departments = ["IT", "HR", "IT", "Finance", "IT"]
```

### **Exercise 12 – List comprehension**

Generate all even numbers from 1 to 50 using list comprehension.

### **Exercise 13 – Filter active employees**

Given:

```
employees = [
    {"name": "Ramesh", "active": True},
    {"name": "Suresh", "active": False},
    {"name": "Kiran", "active": True}
]
```

Extract only active employees using list comprehension.

### **Exercise 14 – Duplicate detection**

Identify duplicate employee IDs:

```
employee_ids = [101, 102, 103, 102, 104, 101, 105]
```

### **Exercise 15 – Azure batch processing**

Create 25 employee IDs and process five records per batch. Display:

-   Batch number.

-   Employee IDs.

-   Number of records per batch.

-   Total batch count.

## **Exercise Solutions**

Try solving each exercise before expanding the answer.

**Exercise 1 – Create a list**

Show solution

**Exercise 2 – List indexing**

Show solution

**Exercise 3 – List slicing**

Show solution

**Exercise 4 – Update elements**

Show solution

**Exercise 5 – append()**

Show solution

**Exercise 6 – insert()**

Show solution

**Exercise 7 – extend()**

Show solution

**Exercise 8 – remove()**

Show solution

**Exercise 9 – pop()**

Show solution

**Exercise 10 – Sorting**

Show solution

**Exercise 11 – count()**

Show solution

**Exercise 12 – Even numbers**

Show solution

**Exercise 13 – Active employees**

Show solution

**Exercise 14 – Duplicate detection**

Show solution

**Exercise 15 – Batch processing**

Show solution

# **25\. Day 5 Python Interview Questions and Answers**

These questions are relevant for Python Developer and Azure Data Engineer interviews.

**Q1. What is a list in Python?**

A list is an ordered, mutable collection that can store multiple elements.

**Q2. How do you create a list?**

Using square brackets.

```
employees = ["Ramesh", "Suresh"]
```

**Q3. Are lists mutable or immutable?**

Lists are mutable. Their elements can be modified after creation.

**Q4. Can a list contain duplicate values?**

Yes. Python lists allow duplicate values.

**Q5. Can a list contain different data types?**

Yes. A list can contain integers, strings, floats, Booleans and other objects.

**Q6. What is list indexing?**

Indexing is used to access individual list elements using their positions.

**Q7. What is list slicing?**

Slicing extracts a portion of a list using start, end and step values.

**Q8. What is the difference between append() and extend()?**

`append()` adds one object, whereas `extend()` adds the elements of an iterable individually.

**Q9. What is the difference between insert() and append()?**

`append()` adds an element at the end. `insert()` adds an element at a specified index.

**Q10. What is the difference between remove() and pop()?**

`remove()` removes the first occurrence of a specified value. `pop()` removes and returns an element by index, or the last element by default.

**Q11. What is the purpose of clear()?**

It removes all elements from a list.

**Q12. What is the difference between sort() and sorted()?**

`sort()` modifies the original list. `sorted()` returns a new sorted list.

**Q13. What is the purpose of reverse()?**

It reverses the order of elements in the original list.

**Q14. What is the difference between index() and count()?**

`index()` returns the first matching element's position. `count()` returns how many times the value appears.

**Q15. What is list comprehension?**

List comprehension is a concise way to create a list using an expression and an iterable, optionally with a condition.

**Q16. What is a nested list?**

A list that contains other lists as elements.

**Q17. How do you copy a list?**

Use `copy()` or slicing to create a shallow copy.

**Q18. What happens when you write list2 = list1?**

Both variables refer to the same list object. Changes made through either variable affect the same list.

**Q19. How are lists useful in Azure Data Engineering?**

They can store filenames, source records, employee information, configuration values and processing results.

**Q20. How do you remove duplicate elements from a list while maintaining their original order?**

One approach is to use a set to track seen elements and a list to preserve order.

```
employee_ids = [101, 102, 103, 102, 104, 101]

unique_ids = []
seen = set()

for employee_id in employee_ids:
    if employee_id not in seen:
        unique_ids.append(employee_id)
        seen.add(employee_id)

print(unique_ids)
```

Output:

```plaintext
[101, 102, 103, 104]
```

This works for hashable elements, such as integers and strings.

# **26\. Day 5 Knowledge Assessment**

Test your understanding with these 10 questions.

**Day 5 Python Quiz**

10 Questions

Select one answer for every question.

**1****.** **Which brackets are used to create a Python list?**

{}

\[\]

()

<>

**2****.** **Are Python lists mutable?**

Yes

No

Only strings

Only numbers

**3****.** **Which method adds one element at the end?**

insert()

extend()

append()

remove()

**4****.** **Which method adds elements from another iterable?**

append()

extend()

remove()

pop()

**5****.** **Which method removes the last element and returns it?**

clear()

remove()

pop()

sort()

**6****.** **Which method sorts the original list?**

sorted()

sort()

reverse()

index()

**7****.** **Which method counts the occurrences of an element?**

count()

index()

find()

len()

**8****.** **What does employees\[::-1\] do?**

Sorts the list

Deletes the list

Reverses the list into a new list

Duplicates the last item

**9****.** **What is list comprehension used for?**

Deleting variables

Creating lists concisely

Creating databases

Installing packages

**10****.** **What happens with list2 = list1?**

Independent copy

Both refer to the same list

List is sorted

List is cleared

Submit Quiz

# **27\. Day 5 Homework Checklist**

Complete these tasks on Ubuntu 24.04.

**Daily practical checklist**

0 of 18 completed

0%

Create employee lists and employee ID lists

Practice positive and negative indexing

Practice list slicing

Update existing list elements

Practice append(), insert() and extend()

Practice remove(), pop() and clear()

Practice sort() and sorted()

Practice reverse()

Practice index() and count()

Practice copying lists

Practice nested lists

Practice list comprehensions

Complete Employee Record Management project

Complete Duplicate Employee ID Detection project

Complete Batch Processing project

Solve all 15 exercises

Revise all 20 interview questions

Complete Day 5 knowledge assessment

# **28\. What You Should Know After Day 5**

After completing today's training, you should be able to:

-   Create and manipulate Python lists.

-   Access individual elements using indexing.

-   Extract records using slicing.

-   Add and remove employee records.

-   Sort employee records by salary.

-   Identify duplicate records.

-   Combine records from different sources.

-   Process data using list comprehensions.

-   Create batch-processing programs.

-   Work with lists of dictionaries.

**Career connection:** Lists are an important Python foundation, but they are not a replacement for distributed data processing. In real Azure Data Engineering projects, you will eventually use Pandas DataFrames and PySpark DataFrames for large datasets.

# **29\. Day 6 Preview – Python Tuples, Sets and Dictionaries**

Next lesson

# **Day 6 – Python Tuples, Sets and Dictionaries**

[Python part 3: Working With Data: Lists, Dictionaries, Tuples, and Sets | by Amit kumar | Medium](https://images.openai.com/static-rsc-4/qmJOq-GXUMmYgdg_WIkP9RpCnL7BaHy2TuNaWYuxd0e5E1SsM1eDetgBBpASQJ1FUvzkjhHxXuY6Ix31EK9WsT5Y9VLC9ds0DxogUjmoD-KXgIxMzmSL1929J1BFoRvTM-AhFJAzCJwfqmrhp-YY4gXG-DA_MA9rNxti0DUfFmc?purpose=inline)

[amitkumar2211.medium.com](https://amitkumar2211.medium.com/python-part-3-working-with-data-lists-dictionaries-tuples-and-sets-504b4fb01d47?utm_source=chatgpt.com)

**Topics we will cover:**

**Module A – Tuples**

1.  What are tuples?

2.  Creating tuples.

3.  Tuple indexing and slicing.

4.  Tuple packing and unpacking.

5.  Tuple methods.

6.  Tuple vs List.

**Module B – Sets**
7\. What are sets?
8\. Creating sets.
9\. Adding and removing elements.
10\. Union and intersection.
11\. Difference and symmetric difference.
12\. Duplicate removal using sets.

**Module C – Dictionaries**
13\. What are dictionaries?
14\. Creating dictionaries.
15\. Accessing values.
16\. Adding and updating key-value pairs.
17\. Removing dictionary elements.
18\. `keys()`, `values()`, `items()` and `get()`.
19\. Nested dictionaries.
20\. Dictionary comprehensions.

**Module D – Azure Data Engineering**
21\. Employee JSON data processing.
22\. API response handling.
23\. Removing duplicate employee records.
24\. Real-time Data Engineering mini-projects.
25\. Interview questions and practical exercises.

**Day 6 practical goal**

Learn how to store structured employee records, handle JSON-style API responses, manage unique values and manipulate key-value data using Python.

**My recommendation:** Before moving to Day 6, independently complete the Employee Record Management and Duplicate Employee ID Detection projects. Pay particular attention to the difference between `append()`, `extend()`, `remove()`, `pop()`, `sort()` and `sorted()`. These are common practical interview topics.

When ready, type **Day 6** to continue your 30-day Python for Azure Data Engineer course.
