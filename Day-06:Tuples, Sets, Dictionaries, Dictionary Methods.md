# **Day 6 – Python Tuples, Sets and Dictionaries for Azure Data Engineer**

Day 6 of 30

Beginner to Intermediate

**Today's topics:** Tuples, Tuple Methods, Tuple Packing and Unpacking, Sets, Set Methods, Set Operations, Dictionaries, Dictionary Methods, Nested Dictionaries, Dictionary Comprehensions, JSON Data Processing and Real-Time Azure Data Engineering Projects.

Welcome to Day 6 of your Python for Azure Data Engineer course.

During the previous five days, we learned:

| Day | Topics |
| --- | --- |
| Day 1 | Python Introduction, Variables and Data Types |
| Day 2 | Operators and Conditional Statements |
| Day 3 | Loops and Batch Processing |
| Day 4 | Strings and String Methods |
| Day 5 | Lists and List Comprehensions |
| **Day 6** | **Tuples, Sets and Dictionaries** |

Today is particularly important because dictionaries and lists are heavily used when working with REST APIs, JSON files, employee records, and Azure service configurations.

# **1\. Why Do Azure Data Engineers Need Tuples, Sets and Dictionaries?**

Imagine that your organization receives employee data from three different systems.

**HR application:**

-   Employee ID

-   Employee name

-   Department

-   Salary

**Finance application:**

-   Employee ID

-   Department

-   Monthly salary

-   Bonus

**IT application:**

-   Employee ID

-   Email address

-   Technology skills

-   Account status

As a Data Engineer, you may need to:

1.  Store fixed configuration values.

2.  Remove duplicate employee IDs.

3.  Compare records from different source systems.

4.  Store employee information in key-value pairs.

5.  Process API responses.

6.  Extract information from JSON files.

7.  Transform nested employee records.

8.  Validate source data before loading it into Azure Data Lake Storage Gen2.

Python provides three useful data structures:

**Tuple**

## **()**

Ordered, immutable

**Set**

## **{}**

Unique elements

**Dictionary**

## **key:value**

Key-value pairs

# **MODULE 1 – PYTHON TUPLES**

# **2\. What is a Tuple in Python?**

A tuple is a built-in Python data type used to store multiple values in a single variable.

Tuples have the following properties:

1.  Ordered.

2.  Immutable (cannot be changed after creation).

3.  Allow duplicate values.

4.  Can store different data types.

5.  Support positive and negative indexing.

6.  Support slicing.

### **Example**

```
employee = (101, "Ramesh", "IT", 65000)

print(employee)
```

Output:

```plaintext
(101, 'Ramesh', 'IT', 65000)
```

### **Tuple syntax**

```
tuple_name = (value1, value2, value3)
```

### **Tuple vs List**

| Feature | List | Tuple |
| --- | --- | --- |
| Syntax | `[]` | `()` |
| Ordered | Yes | Yes |
| Mutable | Yes | No |
| Duplicate values | Allowed | Allowed |
| Indexing | Yes | Yes |
| Slicing | Yes | Yes |
| Adding elements | Supported | Not supported directly |
| Removing elements | Supported | Not supported directly |

**Real-time Data Engineering use case:** Tuples are useful for storing fixed groups of values, such as database connection parameters, coordinate pairs, configuration values and records that should not be modified.

# **3\. Creating Tuples in Python**

There are several ways to create tuples.

### **Example 1: Basic tuple**

```
employees = ("Ramesh", "Suresh", "Kiran")

print(employees)
```

Output:

```plaintext
('Ramesh', 'Suresh', 'Kiran')
```

### **Example 2: Tuple containing numbers**

```
employee_ids = (101, 102, 103, 104, 105)

print(employee_ids)
```

### **Example 3: Mixed data types**

```
employee = (101, "Ramesh", 65000.50, True)

print(employee)
```

### **Example 4: Empty tuple**

```
data = ()

print(data)
print(type(data))
```

Output:

```plaintext
()
<class 'tuple'>
```

### **Example 5: Single-element tuple**

This is an important Python concept.

Incorrect:

```
employee = (101)

print(type(employee))
```

Output:

```plaintext
<class 'int'>
```

Correct:

```
employee = (101,)

print(type(employee))
```

Output:

```plaintext
<class 'tuple'>
```

The comma is required to create a single-element tuple.

### **Example 6: Tuple without parentheses**

Python also allows tuple packing without parentheses.

```
employee = 101, "Ramesh", "IT"

print(employee)
print(type(employee))
```

Output:

```plaintext
(101, 'Ramesh', 'IT')
<class 'tuple'>
```

# **4\. Accessing Tuple Elements – Indexing**

Just like lists and strings, tuples support indexing.

Consider:

```
employees = ("Ramesh", "Suresh", "Kiran", "Arun", "Raj")
```

### **Positive indexing**

```
print(employees[0])
print(employees[1])
print(employees[2])
print(employees[3])
```

Output:

```plaintext
Ramesh
Suresh
Kiran
Arun
```

### **Negative indexing**

```
print(employees[-1])
print(employees[-2])
print(employees[-3])
```

Output:

```plaintext
Raj
Arun
Kiran
```

### **Real-time example**

```
database_details = (
    "AzureSQL",
    "EmployeeDB",
    "localhost",
    1433
)

database_name = database_details[1]

port = database_details[3]

print("Database:", database_name)
print("Port:", port)
```

Output:

```plaintext
Database: EmployeeDB
Port: 1433
```

This is a learning example. Real connection strings and credentials should be managed securely rather than stored in hardcoded tuples.

# **5\. Tuple Slicing**

Tuples support slicing just like Python lists.

Syntax:

```
tuple_name[start:end:step]
```

Example:

```
employees = ("Ramesh", "Suresh", "Kiran", "Arun", "Raj")

print(employees[0:3])
```

Output:

```plaintext
('Ramesh', 'Suresh', 'Kiran')
```

### **Extract the first two employees**

```
print(employees[:2])
```

Output:

```plaintext
('Ramesh', 'Suresh')
```

### **Extract the last two employees**

```
print(employees[-2:])
```

Output:

```plaintext
('Arun', 'Raj')
```

### **Reverse a tuple**

```
print(employees[::-1])
```

Output:

```plaintext
('Raj', 'Arun', 'Kiran', 'Suresh', 'Ramesh')
```

**Important:** Slicing returns a new tuple. It does not modify the original tuple.

# **6\. Tuple Immutability**

One of the most important characteristics of tuples is immutability.

Once a tuple is created, you cannot directly add, remove or modify its elements.

### **Example: Trying to update a tuple**

```
employees = ("Ramesh", "Suresh", "Kiran")

employees[1] = "Arun"
```

This raises:

```plaintext
TypeError: 'tuple' object does not support item assignment
```

### **How to create a modified tuple**

You can convert the tuple into a list, modify the list and convert it back.

```
employees = ("Ramesh", "Suresh", "Kiran")

employee_list = list(employees)

employee_list[1] = "Arun"

employees = tuple(employee_list)

print(employees)
```

Output:

```plaintext
('Ramesh', 'Arun', 'Kiran')
```

### **Why is tuple immutability useful?**

Consider a configuration containing supported file formats.

```
supported_formats = (
    "csv",
    "json",
    "parquet"
)
```

You want this configuration to remain fixed during a program's execution.

Using a tuple communicates that intention.

**Important technical detail:** A tuple can contain a mutable object, such as a list. The tuple's element reference cannot be replaced, but the contained list can still be modified.

Example:

```
data = (101, ["IT", "HR"])

data[1].append("Finance")

print(data)
```

Output:

```plaintext
(101, ['IT', 'HR', 'Finance'])
```

The tuple is still immutable, but its nested list is mutable.

# **7\. Tuple Methods**

Tuples have only two commonly available data-specific methods.

### **A. count()**

Counts how many times a value occurs.

```
departments = ("IT", "HR", "IT", "Finance", "IT")

print(departments.count("IT"))
```

Output:

```plaintext
3
```

### **B. index()**

Returns the index of the first occurrence of a value.

```
employees = ("Ramesh", "Suresh", "Kiran", "Arun")

print(employees.index("Kiran"))
```

Output:

```plaintext
2
```

If the value is not found, `index()` raises `ValueError`.

### **Other useful operations**

```
numbers = (10, 20, 30, 40, 50)

print(len(numbers))
print(max(numbers))
print(min(numbers))
print(sum(numbers))
```

Output:

```plaintext
5
50
10
150
```

# **8\. Tuple Packing and Unpacking**

Tuple packing and unpacking are useful Python features.

### **A. Tuple packing**

Packing means storing multiple values into a single tuple.

```
employee = 101, "Ramesh", "IT", 65000

print(employee)
```

Output:

```plaintext
(101, 'Ramesh', 'IT', 65000)
```

### **B. Tuple unpacking**

Unpacking means assigning tuple elements to individual variables.

```
employee = (101, "Ramesh", "IT", 65000)

employee_id, employee_name, department, salary = employee

print(employee_id)
print(employee_name)
print(department)
print(salary)
```

Output:

```plaintext
101
Ramesh
IT
65000
```

### **C. Unpacking using an asterisk**

You can use `*` to collect multiple remaining elements into a list.

```
employee = (
    101,
    "Ramesh",
    "IT",
    "Hyderabad",
    65000
)

employee_id, name, *details = employee

print(employee_id)
print(name)
print(details)
```

Output:

```plaintext
101
Ramesh
['IT', 'Hyderabad', 65000]
```

### **D. Swapping variables using tuple unpacking**

```
a = 100
b = 200

a, b = b, a

print(a)
print(b)
```

Output:

```plaintext
200
100
```

### **Real-time Data Engineering example**

Suppose a database query returns a row as a tuple.

```
employee_record = (101, "Ramesh", "IT", 65000)

employee_id, name, department, salary = employee_record

print(f"Employee: {name}")
print(f"Department: {department}")
print(f"Salary: {salary}")
```

This demonstrates how tuple unpacking can make database records easier to process.

# **9\. Iterating Through Tuples Using Loops**

You can iterate through tuples using `for` loops.

```
employees = ("Ramesh", "Suresh", "Kiran", "Arun")

for employee in employees:

    print(employee)
```

Output:

```plaintext
Ramesh
Suresh
Kiran
Arun
```

### **Iterate through employee records**

```
employees = (
    (101, "Ramesh", "IT"),
    (102, "Suresh", "HR"),
    (103, "Kiran", "Finance")
)

for employee in employees:

    employee_id, name, department = employee

    print("ID:", employee_id)
    print("Name:", name)
    print("Department:", department)

    print("----------------")
```

This is useful when processing fixed-format records from a query result or another data source.

# **MODULE 2 – PYTHON SETS**

# **10\. What is a Set in Python?**

A set is a built-in Python data type used to store unique elements.

The main characteristics of sets are:

1.  They do not store duplicate elements.

2.  They are mutable.

3.  They do not support indexing.

4.  They do not support slicing.

5.  They are useful for membership testing.

6.  They support mathematical set operations such as union and intersection.

### **Example**

```
departments = {"IT", "HR", "Finance", "IT"}

print(departments)
```

Output contains:

```plaintext
{'IT', 'HR', 'Finance'}
```

Notice that `IT` appears only once.

The display order is not guaranteed.

### **Set syntax**

```
set_name = {value1, value2, value3}
```

### **Real-time Data Engineering use cases**

-   Removing duplicate employee IDs.

-   Finding records present in one source but missing from another.

-   Identifying common customer IDs across systems.

-   Validating unique department codes.

-   Comparing source and target values.

-   Checking whether a value exists in a collection.

# **11\. Creating Sets in Python**

### **Example 1: Basic set**

```
employees = {"Ramesh", "Suresh", "Kiran"}

print(employees)
```

### **Example 2: Set with duplicate values**

```
employee_ids = {101, 102, 103, 101, 102}

print(employee_ids)
```

Output contains only:

```plaintext
{101, 102, 103}
```

### **Example 3: Empty set**

This is an important Python interview question.

Incorrect:

```
data = {}

print(type(data))
```

Output:

```plaintext
<class 'dict'>
```

Correct:

```
data = set()

print(type(data))
```

Output:

```plaintext
<class 'set'>
```

An empty `{}` creates a dictionary, not a set.

### **Example 4: Convert a list into a set**

```
employee_ids = [101, 102, 103, 101, 104, 102]

unique_ids = set(employee_ids)

print(unique_ids)
```

Example output:

```plaintext
{101, 102, 103, 104}
```

This is one of the easiest approaches to remove duplicates from a collection of hashable values.

### **Example 5: Create a set from a string**

```
text = "PYTHON"

characters = set(text)

print(characters)
```

The set contains the unique characters. Their display order is not guaranteed.

# **12\. Adding Elements to Sets**

Python provides two important methods for adding elements.

### **A. add()**

Adds one element to a set.

```
employees = {"Ramesh", "Suresh"}

employees.add("Kiran")

print(employees)
```

The resulting set contains all three names.

### **B. update()**

Adds elements from another iterable.

```
employees = {"Ramesh", "Suresh"}

new_employees = ["Kiran", "Arun", "Raj"]

employees.update(new_employees)

print(employees)
```

The resulting set contains all five unique names.

### **Difference between add() and update()**

| add() | update() |
| --- | --- |
| Adds one element | Adds elements from an iterable |
| Example: `add("Ramesh")` | Example: `update(["Ramesh", "Suresh"])` |
| One object is inserted | Multiple elements may be inserted |

### **Real-time Data Engineering example**

Suppose you receive employee IDs from two systems.

```
system1_ids = {101, 102, 103}

system2_ids = {104, 105, 106}

system1_ids.update(system2_ids)

print(system1_ids)
```

The updated set contains employee IDs from both systems without duplicates.

# **13\. Removing Elements from Sets**

Python provides four important set removal methods.

### **A. remove()**

Removes the specified element.

```
departments = {"IT", "HR", "Finance"}

departments.remove("HR")

print(departments)
```

Output contains:

```plaintext
{'IT', 'Finance'}
```

If the specified element does not exist, `remove()` raises `KeyError`.

### **B. discard()**

Removes an element if present.

```
departments = {"IT", "HR", "Finance"}

departments.discard("Sales")

print(departments)
```

No error is raised when `Sales` does not exist.

### **C. pop()**

Removes and returns an arbitrary element.

```
departments = {"IT", "HR", "Finance"}

removed = departments.pop()

print("Removed:", removed)
print("Remaining:", departments)
```

Because sets do not provide positional ordering, you should not expect a particular element to be removed.

### **D. clear()**

Removes all elements.

```
departments = {"IT", "HR", "Finance"}

departments.clear()

print(departments)
```

Output:

```plaintext
set()
```

### **Comparison**

| Method | Behavior |
| --- | --- |
| `remove()` | Removes element; raises `KeyError` if absent |
| `discard()` | Removes element; no error if absent |
| `pop()` | Removes and returns an arbitrary element |
| `clear()` | Removes everything |

# **14\. Set Operations in Python**

This is one of the most important topics in today's lesson.

Python sets support mathematical operations.

We will learn:

1.  Union.

2.  Intersection.

3.  Difference.

4.  Symmetric Difference.

5.  Subset.

6.  Superset.

7.  Disjoint.

Consider two employee ID collections:

```
source1 = {101, 102, 103, 104}

source2 = {103, 104, 105, 106}
```

**Visual representation of set operations**

**Source 1**

101

102

103

104

**Source 2**

103

104

105

106

Shared elements: 103 and 104

**Union**

**101–106**

All unique IDs

**Intersection**

**103, 104**

Common IDs

**Difference**

**101, 102**

Source 1 only

**Symmetric difference**

**101, 102, 105, 106**

Not shared

## **14.1 Union**

Union combines all unique elements from two sets.

Operator: `|`

Method: `union()`

Example:

```
source1 = {101, 102, 103, 104}

source2 = {103, 104, 105, 106}

result = source1.union(source2)

print(result)
```

Output:

```plaintext
{101, 102, 103, 104, 105, 106}
```

Using the operator:

```
result = source1 | source2

print(result)
```

### **Real-time Data Engineering example**

Combine employee IDs received from different applications.

```
hr_ids = {101, 102, 103}

finance_ids = {103, 104, 105}

all_ids = hr_ids | finance_ids

print(all_ids)
```

This creates the collection of all unique employee IDs from both systems.

## **14.2 Intersection**

Intersection returns elements common to both sets.

Operator: `&`

Method: `intersection()`

Example:

```
source1 = {101, 102, 103, 104}

source2 = {103, 104, 105, 106}

result = source1.intersection(source2)

print(result)
```

Output:

```plaintext
{103, 104}
```

### **Real-time Data Engineering example**

Find employees present in both HR and Finance systems.

```
hr_ids = {101, 102, 103, 104}

finance_ids = {103, 104, 105, 106}

common_ids = hr_ids & finance_ids

print(common_ids)
```

Output contains:

```plaintext
{103, 104}
```

## **14.3 Difference**

Difference returns elements that exist in the first set but not in the second.

Operator: `-`

Method: `difference()`

Example:

```
source1 = {101, 102, 103, 104}

source2 = {103, 104, 105, 106}

result = source1.difference(source2)

print(result)
```

Output:

```plaintext
{101, 102}
```

Reverse the operation:

```
print(source2.difference(source1))
```

Output:

```plaintext
{105, 106}
```

### **Real-time Data Engineering example**

Identify employees available in the source system but missing from the target system.

```
source_ids = {101, 102, 103, 104, 105}

target_ids = {101, 102, 104}

missing_ids = source_ids - target_ids

print("Missing IDs:", missing_ids)
```

Output:

```plaintext
Missing IDs: {103, 105}
```

This is a basic source-target reconciliation technique.

## **14.4 Symmetric Difference**

Returns elements that exist in either set, but not in both.

Operator: `^`

Method: `symmetric_difference()`

Example:

```
source1 = {101, 102, 103, 104}

source2 = {103, 104, 105, 106}

result = source1.symmetric_difference(source2)

print(result)
```

Output:

```plaintext
{101, 102, 105, 106}
```

### **Real-time Data Engineering example**

Identify records that do not exist in both source systems.

```
system1_ids = {101, 102, 103}

system2_ids = {103, 104, 105}

different_ids = system1_ids ^ system2_ids

print(different_ids)
```

Output:

```plaintext
{101, 102, 104, 105}
```

## **14.5 Subset**

A set is a subset of another set if every one of its elements exists in the other set.

Method: `issubset()`

Example:

```
source_ids = {101, 102, 103, 104, 105}

target_ids = {101, 102}

print(target_ids.issubset(source_ids))
```

Output:

```plaintext
True
```

All target IDs exist in the source set.

## **14.6 Superset**

A set is a superset if it contains every element of another set.

Method: `issuperset()`

```
source_ids = {101, 102, 103, 104, 105}

target_ids = {101, 102}

print(source_ids.issuperset(target_ids))
```

Output:

```plaintext
True
```

## **14.7 Disjoint**

Two sets are disjoint if they do not have any common elements.

Method: `isdisjoint()`

Example:

```
it_ids = {101, 102, 103}

hr_ids = {201, 202, 203}

print(it_ids.isdisjoint(hr_ids))
```

Output:

```plaintext
True
```

### **Set operation reference**

| Operation | Operator | Method |
| --- | --- | --- |
| Union | `\\|` | `union()` |
| Intersection | `&` | `intersection()` |
| Difference | `-` | `difference()` |
| Symmetric difference | `^` | `symmetric_difference()` |
| Subset | `<=` | `issubset()` |
| Superset | `>=` | `issuperset()` |
| Disjoint | — | `isdisjoint()` |

# **15\. Removing Duplicate Records Using Sets**

This is one of the most useful set applications in Data Engineering.

### **Scenario**

Your company receives employee IDs from different systems.

Some employee IDs are repeated.

You want to identify unique employee IDs.

Example:

```
employee_ids = [
    101, 102, 103, 101, 104,
    102, 105, 103, 106
]

unique_ids = set(employee_ids)

print(unique_ids)
```

The resulting set contains:

```plaintext
{101, 102, 103, 104, 105, 106}
```

### **Preserve original order while removing duplicates**

Sets do not preserve the original input order as an ordering guarantee.

To preserve order, use a set for checking and a list for storing:

```
employee_ids = [
    101, 102, 103, 101, 104, 102
]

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

This technique is useful when you want both efficient membership checking and predictable output ordering.

# **MODULE 3 – PYTHON DICTIONARIES**

# **16\. What is a Dictionary in Python?**

A dictionary is a built-in Python data type that stores information as key-value pairs.

It is one of the most important data structures for Data Engineers.

### **Syntax**

```
dictionary_name = {
    "key1": "value1",
    "key2": "value2"
}
```

### **Example**

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT",
    "salary": 65000
}

print(employee)
```

Output:

```plaintext
{
    'id': 101,
    'name': 'Ramesh',
    'department': 'IT',
    'salary': 65000
}
```

### **Dictionary characteristics**

1.  Stores key-value pairs.

2.  Mutable.

3.  Maintains insertion order in modern Python.

4.  Keys must be unique.

5.  Values may contain duplicates.

6.  Supports nested dictionaries and lists.

7.  Keys must be hashable.

**Important:** Dictionary keys are not necessarily strings. They can also be immutable, hashable types such as integers and tuples. In JSON, object keys are strings.

### **Real-time Data Engineering use cases**

-   Processing JSON API responses.

-   Storing employee records.

-   Managing configuration settings.

-   Mapping source columns to target columns.

-   Tracking record counts.

-   Maintaining pipeline metadata.

-   Extracting values from nested JSON data.

# **17\. Creating Dictionaries**

### **Example 1: Employee dictionary**

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT"
}

print(employee)
```

### **Example 2: Empty dictionary**

```
employee = {}

print(employee)
print(type(employee))
```

Output:

```plaintext
{}
<class 'dict'>
```

### **Example 3: Dictionary using dict()**

```
employee = dict(
    id=101,
    name="Ramesh",
    department="IT"
)

print(employee)
```

Output:

```plaintext
{'id': 101, 'name': 'Ramesh', 'department': 'IT'}
```

### **Example 4: Dictionary with different data types**

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "salary": 65000.50,
    "active": True,
    "skills": ["Python", "SQL", "Azure"]
}

print(employee)
```

### **Example 5: Dictionary with numeric keys**

```
data = {
    1: "Python",
    2: "SQL",
    3: "Azure"
}

print(data[1])
```

Output:

```plaintext
Python
```

### **Check the dictionary data type**

```
employee = {"id": 101, "name": "Ramesh"}

print(type(employee))
```

Output:

```plaintext
<class 'dict'>
```

# **18\. Accessing Dictionary Values**

There are two common ways to retrieve dictionary values:

1.  Using square brackets `[]`.

2.  Using `get()`.

## **18.1 Access using square brackets**

Example:

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT",
    "salary": 65000
}

print(employee["name"])
print(employee["department"])
print(employee["salary"])
```

Output:

```plaintext
Ramesh
IT
65000
```

**Important:** If a key does not exist, using square brackets raises `KeyError`.

## **18.2 Access using get()**

The `get()` method retrieves the value associated with a key.

Example:

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT"
}

print(employee.get("name"))
```

Output:

```plaintext
Ramesh
```

### **What happens when a key is missing?**

```
print(employee.get("salary"))
```

Output:

```plaintext
None
```

No error is raised.

### **Specify a default value**

```
print(employee.get("salary", 0))
```

Output:

```plaintext
0
```

### **Difference between \[\] and get()**

| `dictionary[key]` | `dictionary.get(key)` |
| --- | --- |
| Retrieves the key's value | Retrieves the key's value |
| Raises `KeyError` when missing | Returns `None` when missing |
| Does not accept a default | Supports a default value |

**Real-time Data Engineering recommendation:** Use `get()` when processing API fields that might be missing. For required fields, explicitly validate their presence instead of silently accepting defaults.

# **19\. Adding and Updating Dictionary Elements**

Dictionaries are mutable, so you can add new key-value pairs and update existing ones.

### **Example 1: Add a new key**

```
employee = {
    "id": 101,
    "name": "Ramesh"
}

employee["department"] = "IT"

print(employee)
```

Output:

```plaintext
{'id': 101, 'name': 'Ramesh', 'department': 'IT'}
```

### **Example 2: Update an existing value**

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "salary": 50000
}

employee["salary"] = 65000

print(employee)
```

Output:

```plaintext
{'id': 101, 'name': 'Ramesh', 'salary': 65000}
```

### **Example 3: Add multiple key-value pairs using update()**

```
employee = {
    "id": 101,
    "name": "Ramesh"
}

employee.update({
    "department": "IT",
    "salary": 65000,
    "location": "Hyderabad"
})

print(employee)
```

### **Example 4: Update department and salary**

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT",
    "salary": 50000
}

employee.update({
    "department": "Data Engineering",
    "salary": 70000
})

print(employee)
```

### **Real-time Data Engineering example**

Suppose you receive employee details from one source and additional department information from another source.

```
employee = {
    "id": 101,
    "name": "Ramesh"
}

department_details = {
    "department": "IT",
    "location": "Hyderabad"
}

employee.update(department_details)

print(employee)
```

This combines information from two dictionaries.

# **20\. Removing Dictionary Elements**

Python provides several ways to remove dictionary entries.

### **A. pop()**

Removes the specified key and returns its value.

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT",
    "salary": 65000
}

removed_salary = employee.pop("salary")

print("Removed:", removed_salary)
print(employee)
```

Output:

```plaintext
Removed: 65000
```

### **B. popitem()**

Removes and returns the last inserted key-value pair.

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT"
}

removed = employee.popitem()

print(removed)
print(employee)
```

Output:

```plaintext
('department', 'IT')
```

### **C. del**

Deletes a specific key-value pair.

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT"
}

del employee["department"]

print(employee)
```

### **D. clear()**

Removes all dictionary elements.

```
employee = {
    "id": 101,
    "name": "Ramesh"
}

employee.clear()

print(employee)
```

Output:

```plaintext
{}
```

### **Comparison**

| Method | Purpose |
| --- | --- |
| `pop()` | Remove specified key and return its value |
| `popitem()` | Remove and return last inserted pair |
| `del` | Delete a specified key or variable |
| `clear()` | Remove all dictionary entries |

# **21\. Important Dictionary Methods**

Now let's understand the most frequently used dictionary methods.

## **21.1 keys()**

Returns a view of all dictionary keys.

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT"
}

print(employee.keys())
```

Output:

```plaintext
dict_keys(['id', 'name', 'department'])
```

## **21.2 values()**

Returns a view of all dictionary values.

```
print(employee.values())
```

Output:

```plaintext
dict_values([101, 'Ramesh', 'IT'])
```

## **21.3 items()**

Returns key-value pairs.

```
print(employee.items())
```

Output:

```plaintext
dict_items([('id', 101), ('name', 'Ramesh'), ('department', 'IT')])
```

## **21.4 get()**

Retrieves a value safely using a key.

```
print(employee.get("name"))
```

## **21.5 update()**

Adds or updates multiple key-value pairs.

```
employee.update({"salary": 65000})
```

## **21.6 setdefault()**

Returns the value associated with a key. If the key does not exist, it adds that key with the specified default value.

```
employee = {
    "id": 101,
    "name": "Ramesh"
}

result = employee.setdefault("department", "IT")

print(result)
print(employee)
```

Output:

```plaintext
IT
{'id': 101, 'name': 'Ramesh', 'department': 'IT'}
```

## **21.7 copy()**

Creates a shallow copy of the dictionary.

```
employee = {
    "id": 101,
    "name": "Ramesh"
}

new_employee = employee.copy()

new_employee["name"] = "Suresh"

print("Original:", employee)
print("Copied:", new_employee)
```

## **21.8 fromkeys()**

Creates a new dictionary using a list of keys and a common initial value.

```
departments = ["IT", "HR", "Finance"]

department_status = dict.fromkeys(
    departments,
    "Active"
)

print(department_status)
```

Output:

```plaintext
{'IT': 'Active', 'HR': 'Active', 'Finance': 'Active'}
```

**Important:** Methods like `keys()`, `values()` and `items()` return dictionary views, not ordinary lists. You can convert them to lists when needed.

```
keys = list(employee.keys())

print(keys)
```

# **22\. Iterating Through Dictionaries Using Loops**

Dictionary iteration is extremely important when processing JSON API responses.

Let's learn the three common approaches.

### **A. Iterate through keys**

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT",
    "salary": 65000
}

for key in employee:

    print(key)
```

Output:

```plaintext
id
name
department
salary
```

### **B. Iterate through values**

```
for value in employee.values():

    print(value)
```

Output:

```plaintext
101
Ramesh
IT
65000
```

### **C. Iterate through keys and values**

```
for key, value in employee.items():

    print(key, ":", value)
```

Output:

```plaintext
id : 101
name : Ramesh
department : IT
salary : 65000
```

### **Real-time Data Engineering example**

Suppose you receive employee information through a REST API.

```
api_response = {
    "employee_id": 101,
    "employee_name": "Ramesh",
    "department": "IT",
    "salary": 65000,
    "location": "Hyderabad"
}

for key, value in api_response.items():

    print(f"Column: {key}")

    print(f"Value: {value}")

    print("----------------")
```

This is useful for inspecting API response fields before transforming the records.

# **23\. Nested Dictionaries**

A nested dictionary is a dictionary containing another dictionary as a value.

This is commonly seen in complex JSON API responses.

### **Example 1: Basic nested dictionary**

```
employee = {

    "id": 101,

    "personal_details": {
        "name": "Ramesh",
        "age": 30,
        "location": "Hyderabad"
    },

    "job_details": {
        "department": "IT",
        "salary": 65000,
        "designation": "Data Engineer"
    }
}

print(employee)
```

### **Access nested dictionary values**

Access employee name:

```
print(employee["personal_details"]["name"])
```

Output:

```plaintext
Ramesh
```

Access salary:

```
print(employee["job_details"]["salary"])
```

Output:

```plaintext
65000
```

Access designation:

```
print(employee["job_details"]["designation"])
```

Output:

```plaintext
Data Engineer
```

### **Example 2: Multiple nested employee records**

```
employees = {

    "employee1": {
        "id": 101,
        "name": "Ramesh",
        "department": "IT"
    },

    "employee2": {
        "id": 102,
        "name": "Suresh",
        "department": "HR"
    },

    "employee3": {
        "id": 103,
        "name": "Kiran",
        "department": "Finance"
    }

}
```

Access employee 2:

```
print(employees["employee2"])
```

Access employee 2's name:

```
print(employees["employee2"]["name"])
```

Output:

```plaintext
Suresh
```

### **Iterate through nested dictionaries**

```
for employee_key, employee_details in employees.items():

    print("Employee Record:", employee_key)

    for key, value in employee_details.items():

        print(key, ":", value)

    print("----------------")
```

This is an important pattern when processing nested JSON structures.

# **24\. Dictionary Comprehensions**

Dictionary comprehension is a concise way to create dictionaries from iterables.

### **Syntax**

```
new_dictionary = {
    key_expression: value_expression
    for item in iterable
}
```

### **Example 1: Create a dictionary from a range**

```
numbers = range(1, 6)

squares = {
    number: number ** 2
    for number in numbers
}

print(squares)
```

Output:

```plaintext
{1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

### **Example 2: Create employee dictionary**

```
employee_ids = [101, 102, 103]

employee_names = ["Ramesh", "Suresh", "Kiran"]

employees = {
    employee_ids[i]: employee_names[i]
    for i in range(len(employee_ids))
}

print(employees)
```

Output:

```plaintext
{101: 'Ramesh', 102: 'Suresh', 103: 'Kiran'}
```

A cleaner approach for matching two equally sized collections is using `zip()`:

```
employees = {
    employee_id: name
    for employee_id, name in zip(employee_ids, employee_names)
}

print(employees)
```

### **Example 3: Dictionary comprehension with conditions**

```
salaries = {
    "Ramesh": 65000,
    "Suresh": 45000,
    "Kiran": 75000,
    "Arun": 35000
}

high_salary = {
    name: salary
    for name, salary in salaries.items()
    if salary >= 60000
}

print(high_salary)
```

Output:

```plaintext
{'Ramesh': 65000, 'Kiran': 75000}
```

### **Example 4: Convert dictionary values**

```
departments = {
    "employee1": "it",
    "employee2": "hr",
    "employee3": "finance"
}

cleaned_departments = {
    key: value.upper()
    for key, value in departments.items()
}

print(cleaned_departments)
```

Output:

```plaintext
{
    'employee1': 'IT',
    'employee2': 'HR',
    'employee3': 'FINANCE'
}
```

### **Real-time Data Engineering example**

Suppose an API returns employee records and you only want to retain employee IDs and names.

```
employees = [
    {"id": 101, "name": "Ramesh", "salary": 65000},
    {"id": 102, "name": "Suresh", "salary": 55000},
    {"id": 103, "name": "Kiran", "salary": 75000}
]

employee_mapping = {
    employee["id"]: employee["name"]
    for employee in employees
}

print(employee_mapping)
```

Output:

```plaintext
{
    101: 'Ramesh',
    102: 'Suresh',
    103: 'Kiran'
}
```

This is a useful way to create lookup dictionaries for record validation.

# **25\. Combining Lists, Tuples, Sets and Dictionaries**

In real-world Data Engineering projects, you will frequently use multiple Python data structures together.

Example:

```
employees = [
    {
        "id": 101,
        "name": "Ramesh",
        "department": "IT"
    },
    {
        "id": 102,
        "name": "Suresh",
        "department": "HR"
    },
    {
        "id": 103,
        "name": "Kiran",
        "department": "IT"
    },
    {
        "id": 104,
        "name": "Arun",
        "department": "Finance"
    }
]
```

Here:

-   The outer structure is a list.

-   Each employee record is a dictionary.

### **Extract all departments using a set**

```
departments = {
    employee["department"]
    for employee in employees
}

print(departments)
```

Output contains the unique departments:

```plaintext
{'IT', 'HR', 'Finance'}
```

### **Extract employee IDs using a list comprehension**

```
employee_ids = [
    employee["id"]
    for employee in employees
]

print(employee_ids)
```

Output:

```plaintext
[101, 102, 103, 104]
```

### **Extract employee name and department as tuples**

```
employee_details = [
    (employee["name"], employee["department"])
    for employee in employees
]

print(employee_details)
```

Output:

```plaintext
[
    ('Ramesh', 'IT'),
    ('Suresh', 'HR'),
    ('Kiran', 'IT'),
    ('Arun', 'Finance')
]
```

### **When should you use each structure?**

| Data Engineering requirement | Recommended structure |
| --- | --- |
| Collection of employee records | List |
| Fixed group of configuration values | Tuple |
| Unique employee IDs | Set |
| Individual employee record | Dictionary |
| Employee ID to employee name mapping | Dictionary |
| Unique departments | Set |
| Ordered collection of fixed values | Tuple |

# **26\. Understanding JSON in Python**

This is one of the most important topics for Azure Data Engineers.

JSON stands for JavaScript Object Notation.

It is a lightweight data interchange format commonly used by REST APIs and applications.

Python provides a built-in module called `json`.

### **Step 1: Import the JSON module**

```
import json
```

### **Step 2: Create a Python dictionary**

```
employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT",
    "salary": 65000
}
```

### **Step 3: Convert dictionary into JSON**

Use `json.dumps()`.

```
json_data = json.dumps(employee)

print(json_data)
```

Output:

```
{"id": 101, "name": "Ramesh", "department": "IT", "salary": 65000}
```

`dumps()` converts a Python object into a JSON-formatted string.

### **Step 4: Convert JSON into a Python dictionary**

Use `json.loads()`.

```
import json

json_data = '{"id": 101, "name": "Ramesh", "department": "IT"}'

employee = json.loads(json_data)

print(employee)

print(employee["name"])
```

Output:

```plaintext
{'id': 101, 'name': 'Ramesh', 'department': 'IT'}
Ramesh
```

### **Important JSON functions**

| Method | Purpose |
| --- | --- |
| `json.dumps()` | Python object to JSON string |
| `json.loads()` | JSON string to Python object |
| `json.dump()` | Write JSON to a file |
| `json.load()` | Read JSON from a file |

### **Python dictionary vs JSON**

| Python dictionary | JSON |
| --- | --- |
| Python data structure | Data interchange format |
| Uses Python objects | Uses JSON-defined data types |
| Can have non-string keys | Object keys must be strings |
| Uses `None` | Uses `null` |
| Uses `True` and `False` | Uses `true` and `false` |
| Python representation uses single quotes commonly | JSON strings use double quotes |

**Important:** A Python dictionary and a JSON object are related but are not the same thing. Use `json.dumps()` and `json.loads()` when converting between them.

# **27\. Working with JSON Files Using Python**

We will cover complete file handling on Day 9. However, let's understand the basic JSON file operations now.

### **A. Create and write a JSON file**

```
import json

employee = {
    "id": 101,
    "name": "Ramesh",
    "department": "IT",
    "salary": 65000
}

with open("employee.json", "w") as file:

    json.dump(employee, file, indent=4)

print("JSON file created successfully")
```

### **B. Read a JSON file**

```
import json

with open("employee.json", "r") as file:

    employee = json.load(file)

print(employee)

print("Employee Name:", employee["name"])
```

### **Expected JSON file contents**

```
{
    "id": 101,
    "name": "Ramesh",
    "department": "IT",
    "salary": 65000
}
```

The `indent=4` parameter makes the JSON file easier to read.

# **28\. Complete JSON API Response Example**

Imagine that an HR API returns employee information in JSON format.

Example response:

```
{
    "status": "success",
    "total_records": 3,
    "employees": [
        {
            "id": 101,
            "name": "Ramesh",
            "department": "IT"
        },
        {
            "id": 102,
            "name": "Suresh",
            "department": "HR"
        },
        {
            "id": 103,
            "name": "Kiran",
            "department": "Finance"
        }
    ]
}
```

### **Python program to process this response**

```
import json

api_response = """
{
    "status": "success",
    "total_records": 3,
    "employees": [
        {
            "id": 101,
            "name": "Ramesh",
            "department": "IT"
        },
        {
            "id": 102,
            "name": "Suresh",
            "department": "HR"
        },
        {
            "id": 103,
            "name": "Kiran",
            "department": "Finance"
        }
    ]
}
"""

# Convert JSON string to Python dictionary

data = json.loads(api_response)

# Access response status

print("API Status:", data["status"])

# Access total records

print("Total Records:", data["total_records"])

# Extract employee records

employees = data["employees"]

# Process employee records

for employee in employees:

    print("Employee ID:", employee["id"])

    print("Employee Name:", employee["name"])

    print("Department:", employee["department"])

    print("----------------")
```

This demonstrates the common structure of Python-based API ingestion.

**Azure connection:** Later in this course, we will fetch actual API responses using Python's `requests` library, process JSON data and store it in Azure Data Lake Storage Gen2.

# **29\. Mini Project 1 – Employee JSON Data Processing**

Day 6 Main Practical Project

**Project name:** Employee JSON Data Extraction and Transformation

### **Business scenario**

You are working as an Azure Data Engineer.

The HR application provides employee records in JSON format.

Your responsibility is to:

1.  Read employee information.

2.  Extract employee IDs.

3.  Extract employee names.

4.  Identify unique departments.

5.  Find missing employee records.

6.  Calculate salary statistics.

7.  Create a new employee lookup dictionary.

8.  Generate a processing summary.

## **Step 1: Create the Ubuntu project directory**

```
mkdir -p ~/azure-data-engineering/day6
cd ~/azure-data-engineering/day6
```

## **Step 2: Create the Python file**

```
nano employee_json_processing.py
```

## **Step 3: Write the complete Python program**

```
# Employee JSON Data Processing Project
# Python for Azure Data Engineering

import json

print("EMPLOYEE JSON DATA PROCESSING")
print("=============================")

# Sample JSON response

api_response = """
{
    "status": "success",
    "total_records": 6,
    "employees": [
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
            "department": "IT",
            "salary": 60000
        },
        {
            "id": 105,
            "name": "Raj",
            "department": "HR",
            "salary": 50000
        },
        {
            "id": 106,
            "name": "Vijay",
            "department": "Finance",
            "salary": 80000
        }
    ]
}
"""

# Step 1: Convert JSON into Python dictionary

data = json.loads(api_response)

# Step 2: Extract employee list

employees = data["employees"]

# Step 3: Create empty collections

employee_ids = []

employee_names = []

departments = set()

salary_list = []

# Step 4: Process employee records

for employee in employees:

    employee_ids.append(employee["id"])

    employee_names.append(employee["name"])

    departments.add(employee["department"])

    salary_list.append(employee["salary"])

# Step 5: Create employee lookup dictionary

employee_lookup = {
    employee["id"]: employee["name"]
    for employee in employees
}

# Step 6: Display employee IDs

print("\nEMPLOYEE IDS")

print(employee_ids)

# Step 7: Display employee names

print("\nEMPLOYEE NAMES")

print(employee_names)

# Step 8: Display unique departments

print("\nUNIQUE DEPARTMENTS")

print(departments)

# Step 9: Display employee lookup

print("\nEMPLOYEE LOOKUP")

print(employee_lookup)

# Step 10: Calculate salary statistics

total_salary = sum(salary_list)

average_salary = (
    total_salary / len(salary_list)
    if salary_list
    else 0
)

maximum_salary = max(salary_list) if salary_list else 0

minimum_salary = min(salary_list) if salary_list else 0

# Step 11: Display final summary

print("\nFINAL PROCESSING SUMMARY")

print("API Status:", data.get("status"))

print("Total Records:", len(employees))

print("Unique Departments:", len(departments))

print("Total Salary:", total_salary)

print("Average Salary:", average_salary)

print("Maximum Salary:", maximum_salary)

print("Minimum Salary:", minimum_salary)
```

## **Step 4: Execute the program**

```
python3 employee_json_processing.py
```

Expected output:

```plaintext
EMPLOYEE JSON DATA PROCESSING
=============================

EMPLOYEE IDS
[101, 102, 103, 104, 105, 106]

EMPLOYEE NAMES
['Ramesh', 'Suresh', 'Kiran', 'Arun', 'Raj', 'Vijay']

UNIQUE DEPARTMENTS
{'IT', 'HR', 'Finance'}

EMPLOYEE LOOKUP
{
  101: 'Ramesh',
  102: 'Suresh',
  103: 'Kiran',
  104: 'Arun',
  105: 'Raj',
  106: 'Vijay'
}

FINAL PROCESSING SUMMARY
API Status: success
Total Records: 6
Unique Departments: 3
Total Salary: 385000
Average Salary: 64166.666666666664
Maximum Salary: 80000
Minimum Salary: 50000
```

The ordering of set elements and dictionary display formatting can vary.

## **Step 5: Understand the project**

| Python structure | Project usage |
| --- | --- |
| Dictionary | Holds JSON response |
| List | Stores employee IDs and names |
| Set | Stores unique departments |
| List of dictionaries | Stores employee records |
| Dictionary comprehension | Creates employee lookup |
| JSON module | Converts JSON into Python data |
| Loop | Processes employee records |

### **Real-time Azure Data Engineering architecture**

[Azure Storage & ADLS Gen2: Where Does Your Data Actually Live? | recode hive](https://images.openai.com/static-rsc-4/0OnDJpxU0zhz2XEzLiHGKPkjLb6Uzj9jCjthkT1pfUpLaC_GnB_0ZLkQD7LwpwyI32g9LeUueoX1yijJzs3HiUi0HZawyldkzJvlLcXPBJo3znrqlmxYmvL-JdE3bLhFPjmKCKDnpb_U7pcHzw5QVkaDE6UnRi1DbGIyJnBQzhA?purpose=inline)

[recodehive.com](https://www.recodehive.com/blog/azure-storage-options?utm_source=chatgpt.com)

The eventual architecture will be:

1.  HR REST API provides JSON records.

2.  Python retrieves the response.

3.  Python dictionaries and lists process the records.

4.  Python sets help identify unique values.

5.  Transformation rules clean and validate the data.

6.  Processed JSON or Parquet data is stored in ADLS Gen2.

7.  Azure Databricks and PySpark process larger datasets.

# **30\. Mini Project 2 – Source and Target Employee Reconciliation**

Data Engineering Practical

### **Business scenario**

You receive employee IDs from two different systems.

The HR system contains:

```plaintext
101, 102, 103, 104, 105, 106
```

The Azure SQL target contains:

```plaintext
101, 102, 104, 105
```

You need to identify:

-   Employee IDs present in both systems.

-   Employee IDs missing in the target.

-   Employee IDs present only in the target.

-   Total source records.

-   Total target records.

### **Step 1: Create Python file**

```
nano employee_reconciliation.py
```

### **Step 2: Write the program**

```
# Employee Source and Target Reconciliation
# Python for Azure Data Engineering

print("EMPLOYEE DATA RECONCILIATION")
print("===========================")

# Source system employee IDs

source_ids = {
    101, 102, 103, 104, 105, 106
}

# Target system employee IDs

target_ids = {
    101, 102, 104, 105, 107
}

# Step 1: Common employee IDs

common_ids = source_ids.intersection(target_ids)

# Step 2: Missing IDs in target

missing_in_target = source_ids.difference(target_ids)

# Step 3: Extra IDs in target

extra_in_target = target_ids.difference(source_ids)

# Step 4: All unique IDs

all_employee_ids = source_ids.union(target_ids)

# Step 5: Symmetric difference

different_ids = source_ids.symmetric_difference(target_ids)

# Display results

print("\nSOURCE EMPLOYEE IDS")

print(sorted(source_ids))

print("\nTARGET EMPLOYEE IDS")

print(sorted(target_ids))

print("\nCOMMON EMPLOYEE IDS")

print(sorted(common_ids))

print("\nMISSING IN TARGET")

print(sorted(missing_in_target))

print("\nEXTRA IN TARGET")

print(sorted(extra_in_target))

print("\nALL UNIQUE EMPLOYEE IDS")

print(sorted(all_employee_ids))

print("\nDIFFERENT IDS")

print(sorted(different_ids))

# Final summary

print("\nRECONCILIATION SUMMARY")

print("Source Count:", len(source_ids))

print("Target Count:", len(target_ids))

print("Common IDs:", len(common_ids))

print("Missing in Target:", len(missing_in_target))

print("Extra in Target:", len(extra_in_target))
```

### **Step 3: Execute**

```
python3 employee_reconciliation.py
```

Expected output:

```plaintext
EMPLOYEE DATA RECONCILIATION
===========================

SOURCE EMPLOYEE IDS
[101, 102, 103, 104, 105, 106]

TARGET EMPLOYEE IDS
[101, 102, 104, 105, 107]

COMMON EMPLOYEE IDS
[101, 102, 104, 105]

MISSING IN TARGET
[103, 106]

EXTRA IN TARGET
[107]

ALL UNIQUE EMPLOYEE IDS
[101, 102, 103, 104, 105, 106, 107]

DIFFERENT IDS
[103, 106, 107]

RECONCILIATION SUMMARY
Source Count: 6
Target Count: 5
Common IDs: 4
Missing in Target: 2
Extra in Target: 1
```

### **Why is this important?**

In Azure Data Engineering projects, source-target reconciliation is a common data validation requirement.

For example:

-   Source: HR application.

-   Target: Azure SQL Database.

-   Staging: ADLS Gen2.

-   Processing: Azure Databricks.

Sets provide convenient operations for identifying missing and extra identifiers.

**Production note:** Sets eliminate duplicate IDs. If duplicates matter for reconciliation, retain the original record counts and perform separate duplicate analysis. This example compares unique IDs, not complete record equality.

# **31\. Mini Project 3 – Nested JSON Employee Processing**

Advanced Practical Exercise

### **Scenario**

Your HR API sends nested employee information.

Example:

```
{
    "employee": {
        "id": 101,
        "personal_details": {
            "name": "Ramesh",
            "location": "Hyderabad"
        },
        "job_details": {
            "department": "IT",
            "salary": 65000
        }
    }
}
```

You need to extract individual fields.

### **Complete Python program**

```
import json

api_response = """
{
    "employee": {
        "id": 101,
        "personal_details": {
            "name": "Ramesh",
            "location": "Hyderabad"
        },
        "job_details": {
            "department": "IT",
            "salary": 65000
        }
    }
}
"""

# Convert JSON to dictionary

data = json.loads(api_response)

# Extract employee details

employee = data["employee"]

employee_id = employee["id"]

name = employee["personal_details"]["name"]

location = employee["personal_details"]["location"]

department = employee["job_details"]["department"]

salary = employee["job_details"]["salary"]

# Print extracted information

print("EMPLOYEE DETAILS")

print("ID:", employee_id)

print("Name:", name)

print("Location:", location)

print("Department:", department)

print("Salary:", salary)
```

Expected output:

```plaintext
EMPLOYEE DETAILS

ID: 101
Name: Ramesh
Location: Hyderabad
Department: IT
Salary: 65000
```

This is very similar to how Data Engineers process nested JSON API responses.

# **32\. Common Errors and Troubleshooting**

| Error | Reason | Solution |
| --- | --- | --- |
| `TypeError` | Trying to update a tuple | Create a new tuple |
| `KeyError` | Missing dictionary key | Validate keys or use `get()` |
| `IndexError` | Invalid tuple index | Check tuple length |
| `KeyError` in sets | Missing value with `remove()` | Use `discard()` or check membership |
| `JSONDecodeError` | Invalid JSON text | Validate JSON syntax |
| `TypeError` | Using unhashable set elements | Use hashable values |

### **Error 1: Updating a tuple**

Incorrect:

```
employee = (101, "Ramesh")

employee[1] = "Suresh"
```

Correct:

```
employee = (101, "Ramesh")

employee = (employee[0], "Suresh")

print(employee)
```

### **Error 2: Missing dictionary key**

Incorrect:

```
employee = {
    "id": 101,
    "name": "Ramesh"
}

print(employee["salary"])
```

Correct:

```
print(employee.get("salary", "Not Available"))
```

### **Error 3: Removing a missing set element**

Incorrect:

```
departments = {"IT", "HR"}

departments.remove("Sales")
```

Correct:

```
departments = {"IT", "HR"}

departments.discard("Sales")

print(departments)
```

### **Error 4: Creating a set with a list**

Incorrect:

```
data = {
    [101, 102, 103]
}
```

This raises a `TypeError` because lists are not hashable.

Correct:

```
data = {
    (101, 102, 103)
}

print(data)
```

Tuples containing only hashable elements can be set elements.

### **Error 5: Invalid JSON**

Incorrect:

```
import json

data = '{"name": "Ramesh", "id": 101,}'

employee = json.loads(data)
```

The trailing comma makes this invalid JSON.

Correct:

```
import json

data = '{"name": "Ramesh", "id": 101}'

employee = json.loads(data)

print(employee)
```

# **33\. Day 6 Hands-on Practice Exercises**

15 Practical Assignments

Complete these exercises on your Ubuntu 24.04 environment.

## **Module A – Tuple Exercises**

**Exercise 1 – Create a tuple**

Create a tuple containing:

-   Employee ID

-   Employee name

-   Department

-   Salary

Print all values.

**Exercise 2 – Tuple indexing**

Create:

```
employees = ("Ramesh", "Suresh", "Kiran", "Arun", "Raj")
```

Print the first, last and third elements.

**Exercise 3 – Tuple slicing**

Extract the first three and last two elements.

**Exercise 4 – Tuple unpacking**

Create:

```
employee = (101, "Ramesh", "IT", 65000)
```

Assign the values into four separate variables.

**Exercise 5 – Tuple count and index**

Create:

```
departments = ("IT", "HR", "IT", "Finance", "IT")
```

Find how many times `IT` appears and its first index.

## **Module B – Set Exercises**

**Exercise 6 – Duplicate removal**

Remove duplicates from:

```
employee_ids = [101, 102, 103, 101, 104, 102]
```

**Exercise 7 – Adding elements**

Create a set and add one employee ID using `add()` and multiple IDs using `update()`.

**Exercise 8 – Set union**

Find all unique IDs from:

```
source1 = {101, 102, 103}
source2 = {103, 104, 105}
```

**Exercise 9 – Set intersection**

Find employee IDs that are present in both source systems.

**Exercise 10 – Set difference**

Find records present in the source but missing in the target.

## **Module C – Dictionary Exercises**

**Exercise 11 – Employee dictionary**

Create an employee dictionary with:

-   ID

-   Name

-   Department

-   Salary

Print each value.

**Exercise 12 – Dictionary update**

Add a location field and update the salary.

**Exercise 13 – Dictionary iteration**

Use `items()` to print all key-value pairs.

**Exercise 14 – Nested dictionary**

Create an employee dictionary containing personal details and job details as nested dictionaries.

**Exercise 15 – Dictionary comprehension**

Create a dictionary containing employee IDs as keys and employee names as values.

## **Exercise Solutions**

Try solving these problems before checking the answers.

**Exercise 1 – Create tuple**

Show solution

**Exercise 2 – Tuple indexing**

Show solution

**Exercise 3 – Tuple slicing**

Show solution

**Exercise 4 – Tuple unpacking**

Show solution

**Exercise 5 – Tuple methods**

Show solution

**Exercise 6 – Duplicate removal**

Show solution

**Exercise 7 – Set addition**

Show solution

**Exercise 8 – Set union**

Show solution

**Exercise 9 – Set intersection**

Show solution

**Exercise 10 – Set difference**

Show solution

**Exercise 11 – Employee dictionary**

Show solution

**Exercise 12 – Dictionary update**

Show solution

**Exercise 13 – Dictionary iteration**

Show solution

**Exercise 14 – Nested dictionary**

Show solution

**Exercise 15 – Dictionary comprehension**

Show solution

# **34\. Day 6 Python Interview Questions and Answers**

These questions are important for Python Developer and Azure Data Engineer interviews.

## **Tuple Interview Questions**

**Q1. What is a tuple in Python?**

A tuple is an ordered and immutable collection that stores multiple values.

**Q2. How do you create a tuple?**

Using parentheses:

```
employee = (101, "Ramesh", "IT")
```

**Q3. Are tuples mutable?**

No. Tuples are immutable, meaning their elements cannot be reassigned.

**Q4. Can tuples contain duplicate elements?**

Yes. Duplicate values are allowed.

**Q5. How do you create a single-element tuple?**

Use a trailing comma.

```
data = (101,)
```

**Q6. What is tuple unpacking?**

Tuple unpacking assigns tuple elements to separate variables.

```
employee = (101, "Ramesh", "IT")

employee_id, name, department = employee
```

**Q7. How many built-in tuple methods are commonly used?**

Two: `count()` and `index()`.

**Q8. Why use tuples instead of lists?**

Use tuples for ordered groups of values that should not be modified. Their immutability also makes them suitable as dictionary keys when all elements are hashable.

## **Set Interview Questions**

**Q9. What is a set in Python?**

A set is a mutable collection of unique, hashable elements.

**Q10. Do sets allow duplicate elements?**

No. Duplicate elements are eliminated.

**Q11. How do you create an empty set?**

Using:

```
data = set()
```

**Q12. What is the difference between add() and update()?**

`add()` inserts one element. `update()` adds elements from an iterable.

**Q13. What is the difference between remove() and discard()?**

`remove()` raises `KeyError` if the value is missing. `discard()` does not.

**Q14. What is set union?**

Union combines unique elements from two or more sets.

**Q15. What is set intersection?**

Intersection identifies elements common to multiple sets.

**Q16. How do you remove duplicate values from a list?**

Convert the list into a set if the elements are hashable:

```
numbers = [10, 20, 10, 30]

unique_numbers = set(numbers)
```

Use a set alongside a list if original order must be preserved.

## **Dictionary Interview Questions**

**Q17. What is a dictionary in Python?**

A dictionary stores data as key-value pairs.

**Q18. Are dictionary keys unique?**

Yes. Each key is unique. Assigning a value to an existing key updates that key's value.

**Q19. What is the difference between get() and square bracket access?**

`get()` returns a default or `None` when the key is missing. Square bracket access raises `KeyError`.

**Q20. What are keys(), values() and items()?**

-   `keys()` returns dictionary keys.

-   `values()` returns dictionary values.

-   `items()` returns key-value pairs.

**Q21. What is a nested dictionary?**

A dictionary containing another dictionary as a value.

**Q22. What is dictionary comprehension?**

A concise way to create dictionaries using expressions and iterables.

**Q23. What does update() do?**

It adds or updates key-value pairs.

**Q24. What does pop() do in a dictionary?**

It removes a specified key and returns its associated value.

**Q25. What is the difference between pop() and popitem()?**

`pop()` removes a specified key. `popitem()` removes the last inserted key-value pair.

## **Azure Data Engineering Interview Questions**

**Q26. Why are dictionaries important in Data Engineering?**

They represent structured records and JSON API responses using key-value pairs.

**Q27. How do you convert a Python dictionary into JSON?**

Use:

```
import json

employee = {"id": 101, "name": "Ramesh"}

json_data = json.dumps(employee)
```

**Q28. How do you convert JSON into a Python dictionary?**

Use `json.loads()`.

**Q29. How can sets help with source-target reconciliation?**

Use intersection to identify common records and difference to identify missing records.

**Q30. Which Python data structure would you use to store multiple employee JSON records?**

A list of dictionaries is a common and readable choice.

```
employees = [
    {"id": 101, "name": "Ramesh"},
    {"id": 102, "name": "Suresh"}
]
```

# **35\. Day 6 Knowledge Assessment**

Test your understanding with these 10 questions.

**Day 6 Python Quiz**

10 Questions

Select one answer for each question.

**1****.** **Which Python data structure is immutable?**

List

Dictionary

Tuple

Set

**2****.** **How do you create a single-element tuple?**

(101)

\[101\]

{101}

(101,)

**3****.** **Which data structure automatically removes duplicates?**

List

Tuple

Set

Dictionary

**4****.** **How do you create an empty set?**

{}

\[\]

set()

()

**5****.** **Which set operation returns common elements?**

Union

Intersection

Difference

Symmetric difference

**6****.** **Which dictionary method safely retrieves a potentially missing key?**

remove()

get()

popitem()

clear()

**7****.** **Which method returns dictionary key-value pairs?**

keys()

values()

items()

get()

**8****.** **Which Python function converts a JSON string into Python objects?**

json.dumps()

json.loads()

json.dump()

json.load()

**9****.** **Which data structure is commonly used to represent one employee record?**

Set

Dictionary

String

Range

**10****.** **How do you find IDs present in source but missing from target?**

source | target

source & target

source - target

source ^ target

Submit Quiz

# **36\. Day 6 Homework Checklist**

Complete the following tasks on your Ubuntu 24.04 environment.

**Daily practical checklist**

0 of 22 completed

0%

Practice tuple creation and indexing

Practice tuple slicing and unpacking

Understand tuple immutability

Practice tuple count() and index()

Create and modify Python sets

Practice add(), update(), remove() and discard()

Practice union and intersection

Practice difference and symmetric difference

Remove duplicate employee IDs using sets

Create employee dictionaries

Practice dictionary get(), update() and pop()

Practice keys(), values() and items()

Create nested dictionaries

Practice dictionary comprehensions

Convert dictionaries into JSON strings

Read and write JSON files

Complete Employee JSON Processing project

Complete Source and Target Reconciliation project

Complete Nested JSON Employee Processing project

Complete 15 hands-on assignments

Revise 30 interview questions

Complete Day 6 quiz

# **37\. What You Should Know After Day 6**

After completing today's lesson, you should be able to:

-   Store fixed information using tuples.

-   Understand tuple packing and unpacking.

-   Remove duplicate values using sets.

-   Compare source and target employee IDs.

-   Perform union, intersection and difference operations.

-   Store structured information using dictionaries.

-   Access and update dictionary elements.

-   Process nested dictionaries.

-   Create dictionaries using comprehensions.

-   Convert JSON strings into Python objects.

-   Process JSON-style employee records.

-   Build basic reconciliation programs.

**Important career connection:** Today's dictionary and set concepts are particularly important for REST API ingestion, data quality checks and source-to-target validation. These will appear repeatedly in your future Azure Data Factory, Python and Databricks projects.

# **38\. Day 7 Preview – Python Functions**

Next lesson

# **Day 7 – Python Functions, Arguments, Return and Lambda**

[Python Functions Tutorial for Beginners | AIML EP-5 | CHiPSET Tech Articles | CHIPSET SRM University Ramapuram](https://images.openai.com/static-rsc-4/7iX7jCKTFr4MtSpGYWiDVB6MKaufptPx191spAsi0tm5-gztsG13zaZMujn2j2x3llOg345VX-uDVydhL2H5MCqlShMCKr3023aSA2xLsFmP8-Dt0sf__UUWQW5HrfJoWqYJF5NXv6qYyBdWF0KdDvOd2y60DUmzS0wsPWmt2fA?purpose=inline)

**Topics we will cover:**

1.  What are functions?

2.  Why functions are important.

3.  Defining functions using `def`.

4.  Calling functions.

5.  Function parameters and arguments.

6.  Positional arguments.

7.  Keyword arguments.

8.  Default arguments.

9.  Variable-length arguments: `*args`.

10.  Keyword variable-length arguments: `**kwargs`.

11.  Return statements.

12.  Local and global variables.

13.  Lambda functions.

14.  Recursive functions.

15.  map(), filter() and reduce().

16.  Real-time ETL functions.

17.  Employee Data Transformation project.

18.  Interview questions and practical exercises.

**Day 7 practical goal**

Learn to write reusable Python functions for data extraction, transformation, validation and loading. This is an essential foundation for developing maintainable ETL pipelines.

**My recommendation:** Spend extra time on dictionaries and sets. Learn to process nested JSON records independently and understand how set difference identifies missing employee IDs between two systems. These are directly relevant to practical Azure Data Engineering work.

When ready, type **Day 7** to continue your 30-day Python for Azure Data Engineer course.
