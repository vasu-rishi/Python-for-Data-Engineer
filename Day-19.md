# **Python for Azure Data Engineers – Day 19 of 30**

**Topic: Python API Integration – REST APIs, HTTP Requests and JSON Data Processing**

**Day:** 19 of 30
**Level:** Beginner to Intermediate
**Environment:** Ubuntu 24.04
**Python Version:** Python 3
**Workspace:** `~/azure-data-engineering/day19`

## **1\. Today's learning objectives**

By the end of today's lesson, you will understand:

1.  What an API is.

2.  What a REST API is.

3.  How client-server communication works.

4.  HTTP methods: GET, POST, PUT, PATCH and DELETE.

5.  HTTP status codes.

6.  How to install and use the Python `requests` library.

7.  How to send GET and POST requests.

8.  How to process API responses.

9.  How to extract JSON data from APIs.

10.  API authentication basics.

11.  API error handling and timeouts.

12.  How to build an API-to-CSV employee extraction project.

13.  How API integration works in Azure Data Engineering.

## **2\. What is an API?**

API stands for **Application Programming Interface**.

An API allows two software applications to communicate and exchange data.

For example, imagine an employee management application that stores employee details in a database.

Another application wants to retrieve employee information.

Instead of directly accessing the database, it can communicate with the employee application through an API.

### **Real-time API examples**

| API | Purpose |
| --- | --- |
| Weather API | Get weather information |
| Banking API | Retrieve account information |
| Payment API | Process payments |
| Employee API | Retrieve employee records |
| Stock Market API | Get stock prices |
| Azure Storage API | Upload and download files |
| GitHub API | Retrieve repository information |

### **How API communication works**

**Python Application**

API client sends a request

HTTP Request

**REST API Server**

Validates and processes the request

JSON Response

**Python Application**

Processes the received data

Example:

A Python application sends a request to an employee API.

The API responds:

```
{
    "employee_id": 101,
    "name": "Ravi",
    "department": "IT",
    "salary": 40000
}
```

Python receives this information and can save it to a CSV file, database or Azure Data Lake Storage.

## **3\. What is a REST API?**

REST stands for **Representational State Transfer**.

A REST API is an API that follows REST architectural principles and commonly uses HTTP for communication.

REST APIs generally exchange data using JSON.

Example API URL:

```plaintext
https://api.example.com/employees
```

This URL represents an employee resource.

Another example:

```plaintext
https://api.example.com/employees/101
```

This URL represents employee ID 101.

### **Common HTTP methods**

| HTTP method | Purpose | Example |
| --- | --- | --- |
| GET | Retrieve data | Get employee records |
| POST | Create data | Add a new employee |
| PUT | Replace a resource | Replace employee details |
| PATCH | Partially update data | Update employee salary |
| DELETE | Delete a resource | Delete employee record |

### **Example URLs**

GET:

```plaintext
GET /employees
```

POST:

```plaintext
POST /employees
```

PUT:

```plaintext
PUT /employees/101
```

PATCH:

```plaintext
PATCH /employees/101
```

DELETE:

```plaintext
DELETE /employees/101
```

**Important:** These are examples of API operations. The actual endpoint, request format and permissions depend on the API provider.

## **4\. Understanding HTTP status codes**

When Python sends an API request, the server returns an HTTP status code.

| Status code | Meaning |
| --- | --- |
| 200 | OK – Request successful |
| 201 | Created – Resource created |
| 202 | Accepted – Request accepted for processing |
| 204 | No Content – Successful response without content |
| 301 | Moved Permanently |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 408 | Request Timeout |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### **Important interview question**

**What is the difference between 401 and 403?**

-   401: Authentication is missing or invalid.

-   403: The server understands the request but refuses access, commonly because of insufficient permissions.

## **5\. What is the Python requests library?**

The `requests` library is a popular third-party Python library used to communicate with HTTP and REST APIs.

It supports:

-   GET requests

-   POST requests

-   PUT requests

-   PATCH requests

-   DELETE requests

-   Authentication

-   Headers

-   Query parameters

-   JSON request and response processing

-   Timeouts

### **Step 1: Create workspace**

Open Ubuntu terminal:

```
mkdir -p ~/azure-data-engineering/day19

cd ~/azure-data-engineering/day19
```

### **Step 2: Create virtual environment**

```
python3 -m venv venv
```

Activate it:

```
source venv/bin/activate
```

### **Step 3: Install requests**

```
python -m pip install requests
```

Verify installation:

```
python -m pip show requests
```

Expected information includes:

```plaintext
Name: requests
Version: ...
Location: .../day19/venv/lib/...
```

## **6\. Python GET request**

A GET request retrieves information from an API.

For practice, we will use a public test API:

JSONPlaceholder

API endpoint:

```plaintext
https://jsonplaceholder.typicode.com/users
```

This endpoint returns sample user information.

### **Step 1: Create Python file**

```
nano get_request.py
```

Code:

```
import requests

url = "https://jsonplaceholder.typicode.com/users"

response = requests.get(url, timeout=15)

print("Status Code:", response.status_code)

print("Response Data:")

print(response.json())
```

Run:

```
python get_request.py
```

Expected status:

```plaintext
Status Code: 200
```

The response contains a JSON array of sample users.

### **Step 2: Retrieve specific employee information**

Create:

```
nano get_single_user.py
```

Code:

```
import requests

url = "https://jsonplaceholder.typicode.com/users/1"

response = requests.get(url, timeout=15)

if response.status_code == 200:

    user = response.json()

    print("User ID:", user["id"])

    print("Name:", user["name"])

    print("Email:", user["email"])

    print("City:", user["address"]["city"])

else:

    print("API request failed")

    print("Status Code:", response.status_code)
```

Expected output:

```plaintext
User ID: 1
Name: Leanne Graham
Email: Sincere@april.biz
City: Gwenborough
```

**Explanation:**

-   `requests.get()` sends a GET request.

-   `response.status_code` returns the HTTP status.

-   `response.json()` converts the JSON response into Python objects.

-   `user["name"]` accesses a field in the resulting dictionary.

## **7\. Understanding JSON API responses**

JSON stands for **JavaScript Object Notation**.

It is a common data exchange format used by REST APIs.

Example JSON:

```
{
    "employee_id": 101,
    "name": "Ravi",
    "department": "IT",
    "salary": 40000,
    "active": true
}
```

Python converts this JSON object into a dictionary.

Example:

```
employee = {
    "employee_id": 101,
    "name": "Ravi",
    "department": "IT",
    "salary": 40000,
    "active": True
}

print(employee["name"])

print(employee["department"])

print(employee["salary"])
```

Output:

```plaintext
Ravi
IT
40000
```

### **JSON arrays**

API responses can also contain arrays.

Example:

```
[
    {
        "id": 101,
        "name": "Ravi"
    },
    {
        "id": 102,
        "name": "Kiran"
    },
    {
        "id": 103,
        "name": "Suresh"
    }
]
```

Python code:

```
employees = [
    {"id": 101, "name": "Ravi"},
    {"id": 102, "name": "Kiran"},
    {"id": 103, "name": "Suresh"}
]

for employee in employees:

    print(employee["id"], employee["name"])
```

Output:

```plaintext
101 Ravi
102 Kiran
103 Suresh
```

## **8\. Extract API data using query parameters**

Many APIs allow filtering data through query parameters.

Example:

```plaintext
https://api.example.com/employees?department=IT
```

Here:

-   `department` is the query parameter.

-   `IT` is its value.

Python example:

```
import requests

url = "https://jsonplaceholder.typicode.com/comments"

params = {
    "postId": 1
}

response = requests.get(
    url,
    params=params,
    timeout=15
)

print("Final URL:", response.url)

print("Status Code:", response.status_code)

data = response.json()

for record in data:

    print("Comment ID:", record["id"])

    print("Email:", record["email"])
```

This retrieves comments associated with post ID 1.

**Real-time Azure application:** You may use query parameters to retrieve only records updated after a particular date or belonging to a specific department.

## **9\. Python POST request**

A POST request is generally used to create a new resource.

For practice, JSONPlaceholder supports simulated POST requests.

Create:

```
nano post_request.py
```

Code:

```
import requests

url = "https://jsonplaceholder.typicode.com/posts"

employee = {
    "title": "New Employee",
    "body": "Employee joined IT department",
    "userId": 101
}

response = requests.post(
    url,
    json=employee,
    timeout=15
)

print("Status Code:", response.status_code)

print("Response:")

print(response.json())
```

Expected status:

```plaintext
Status Code: 201
```

The response will include a simulated resource ID.

**Important:** JSONPlaceholder is a testing API. It does not permanently save the submitted data.

### **Difference between** `data` **and** `json`

```
requests.post(url, data=employee)
```

Sends form-style or encoded data depending on the supplied object.

```
requests.post(url, json=employee)
```

Serializes the Python object as JSON and sets the appropriate JSON content type.

For a JSON REST API, `json=` is generally the convenient option.

## **10\. Python PUT and PATCH requests**

### **PUT request**

PUT generally replaces the resource representation.

```
import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

data = {
    "id": 1,
    "title": "Updated Employee Details",
    "body": "Updated employee information",
    "userId": 101
}

response = requests.put(
    url,
    json=data,
    timeout=15
)

print("Status Code:", response.status_code)

print(response.json())
```

### **PATCH request**

PATCH generally updates only selected fields.

```
import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

data = {
    "title": "Updated Employee Title"
}

response = requests.patch(
    url,
    json=data,
    timeout=15
)

print("Status Code:", response.status_code)

print(response.json())
```

## **11\. Python DELETE request**

DELETE is used to request deletion of a resource.

```
import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

response = requests.delete(
    url,
    timeout=15
)

print("Status Code:", response.status_code)

print("Delete request completed")
```

Expected status:

```plaintext
Status Code: 200
```

The exact status and response depend on the API implementation. JSONPlaceholder simulates this operation.

## **12\. API authentication basics**

Many real-world APIs require authentication.

Authentication helps verify the identity of the client.

Common authentication methods include:

1.  API keys.

2.  Basic authentication.

3.  Bearer tokens.

4.  OAuth 2.0.

5.  Managed identity for Azure resources.

### **Example 1: API key authentication**

A provider may require an API key in a request header.

```
import requests

url = "https://api.example.com/employees"

headers = {
    "x-api-key": "YOUR_API_KEY"
}

response = requests.get(
    url,
    headers=headers,
    timeout=15
)

print(response.status_code)
```

`YOUR_API_KEY` is a placeholder. Replace it only with a valid key from the API provider.

### **Example 2: Bearer token authentication**

```
import requests

url = "https://api.example.com/employees"

token = "YOUR_ACCESS_TOKEN"

headers = {
    "Authorization": f"Bearer {token}"
}

response = requests.get(
    url,
    headers=headers,
    timeout=15
)

print(response.status_code)
```

Never commit real API keys or access tokens to GitHub.

For real applications, use environment variables or a secure secret-management service such as Azure Key Vault.

### **Example 3: Environment variable**

Set a test environment variable in Ubuntu:

```
export API_TOKEN="your_test_token"
```

Python code:

```
import os
import requests

token = os.getenv("API_TOKEN")

if not token:

    raise ValueError("API_TOKEN is not configured")

headers = {
    "Authorization": f"Bearer {token}"
}

response = requests.get(
    "https://api.example.com/employees",
    headers=headers,
    timeout=15
)

print(response.status_code)
```

The example API URL is illustrative; use your actual provider's endpoint.

## **13\. API error handling using try and except**

In real-time applications, API requests can fail for different reasons:

-   Network connectivity issues.

-   DNS resolution failures.

-   Invalid authentication.

-   API server unavailable.

-   Request timeout.

-   Invalid JSON response.

Python provides exception handling for these situations.

Create:

```
nano api_error_handling.py
```

Code:

```
import requests

url = "https://jsonplaceholder.typicode.com/users"

try:

    response = requests.get(
        url,
        timeout=15
    )

    response.raise_for_status()

    data = response.json()

    print("API request successful")

    print("Total users:", len(data))

except requests.exceptions.Timeout:

    print("API request timed out")

except requests.exceptions.ConnectionError:

    print("Network connection failed")

except requests.exceptions.HTTPError as error:

    print("HTTP error:", error)

except requests.exceptions.RequestException as error:

    print("API request failed:", error)

except ValueError:

    print("Invalid JSON response")
```

### **Important method:** `raise_for_status()`

```
response.raise_for_status()
```

This raises an HTTP-related exception when the response contains an unsuccessful HTTP status code, typically 4xx or 5xx.

This helps avoid processing failed API responses as if they were successful.

## **14\. API pagination**

Some APIs return only a limited number of records per request.

For example:

-   First request: Records 1–100.

-   Second request: Records 101–200.

-   Third request: Records 201–300.

This process is called **pagination**.

Two common approaches are:

-   Page-based pagination.

-   Cursor-based pagination.

### **Example: Page-based pagination**

```
import requests

url = "https://api.example.com/employees"

page = 1

while True:

    params = {
        "page": page,
        "limit": 100
    }

    response = requests.get(
        url,
        params=params,
        timeout=15
    )

    response.raise_for_status()

    data = response.json()

    if not data:

        break

    for employee in data:

        print(employee)

    page += 1
```

This is a general example. The API provider must support the `page` and `limit` parameters for it to work.

**Interview point:** Always check the API's pagination documentation. Some APIs use `next` links or continuation tokens instead of page numbers.

## **15\. Mini project: Extract API data and save to CSV**

Hands-on project

**Project objective:** Extract user information from a REST API and save the response into a CSV file.

We will use JSONPlaceholder as the test API.

### **Step 1: Create project directory**

```
cd ~/azure-data-engineering/day19
```

Create:

```
nano api_to_csv.py
```

### **Step 2: Add Python code**

```
import requests
import csv
import logging

# Configure logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s",
    handlers=[
        logging.FileHandler("api_etl.log"),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger("API_ETL")

# Extract data from API

def extract_api_data():

    url = "https://jsonplaceholder.typicode.com/users"

    try:

        logger.info("Starting API extraction")

        response = requests.get(
            url,
            timeout=15
        )

        response.raise_for_status()

        data = response.json()

        logger.info(
            "Successfully extracted %s records",
            len(data)
        )

        return data

    except requests.exceptions.RequestException:

        logger.exception("API extraction failed")

        raise

# Transform data

def transform_data(users):

    transformed_users = []

    for user in users:

        record = {
            "id": user["id"],
            "name": user["name"],
            "username": user["username"],
            "email": user["email"],
            "city": user["address"]["city"],
            "company": user["company"]["name"]
        }

        transformed_users.append(record)

    logger.info("Data transformation completed")

    return transformed_users

# Load data into CSV

def load_csv(users):

    filename = "employees_from_api.csv"

    fieldnames = [
        "id",
        "name",
        "username",
        "email",
        "city",
        "company"
    ]

    with open(
        filename,
        "w",
        newline="",
        encoding="utf-8"
    ) as file:

        writer = csv.DictWriter(
            file,
            fieldnames=fieldnames
        )

        writer.writeheader()

        writer.writerows(users)

    logger.info("CSV file created: %s", filename)

# Main ETL function

def main():

    logger.info("API ETL pipeline started")

    users = extract_api_data()

    transformed_users = transform_data(users)

    load_csv(transformed_users)

    logger.info("API ETL pipeline completed")

if __name__ == "__main__":

    main()
```

### **Step 3: Run the project**

Activate your virtual environment:

```
source venv/bin/activate
```

Install requests if not already installed:

```
python -m pip install requests
```

Run:

```
python api_to_csv.py
```

Expected output:

```plaintext
API ETL pipeline started
Starting API extraction
Successfully extracted 10 records
Data transformation completed
CSV file created: employees_from_api.csv
API ETL pipeline completed
```

The exact timestamps and logging format may vary.

### **Step 4: Verify CSV output**

```
cat employees_from_api.csv
```

The file will contain columns similar to:

```csv
id,name,username,email,city,company
1,Leanne Graham,Bret,Sincere@april.biz,Gwenborough,Romaguera-Crona
2,Ervin Howell,Antonette,Shanna@melissa.tv,Wisokyburgh,Deckow-Crist
```

The complete file contains all 10 sample users returned by the API.

### **Step 5: Verify log file**

```
cat api_etl.log
```

You should see extraction, transformation and loading messages.

## **16\. Understanding the API ETL architecture**

**REST API**

JSONPlaceholder / Employee API

**Python requests**

HTTP GET request and JSON extraction

**Transformation**

Data cleaning and field selection

**CSV Output**

employees\_from\_api.csv

### **How this connects to Azure Data Engineering**

In a real Azure project, the next step is to replace the local CSV output with Azure storage.

A typical architecture could be:

1.  Python extracts data from an external REST API.

2.  Python transforms the JSON records.

3.  The application uploads the raw JSON to ADLS Gen2.

4.  Processed data is stored in Parquet or CSV format.

5.  Azure Databricks or PySpark performs large-scale processing.

6.  Azure SQL Database stores curated data.

7.  Azure Data Factory schedules and monitors the pipeline.

## **17\. Important API troubleshooting commands**

When an API request fails, use the following Linux commands to investigate connectivity.

### **Check internet connectivity**

```
ping -c 4 google.com
```

### **Check DNS resolution**

```
nslookup jsonplaceholder.typicode.com
```

If `nslookup` is unavailable:

```
sudo apt install dnsutils -y
```

### **Test API using curl**

```
curl -I https://jsonplaceholder.typicode.com/users
```

### **Retrieve JSON response**

```
curl https://jsonplaceholder.typicode.com/users
```

### **Check HTTP response headers**

```
curl -v https://jsonplaceholder.typicode.com/users
```

These commands help distinguish Python coding issues from DNS, network, TLS and server-side problems.

## **18\. Important interview questions and answers**

**Q1. What is an API?**

An API is an interface that allows two software applications to communicate and exchange information.

**Q2. What is a REST API?**

A REST API is an API that follows REST architectural principles and commonly uses HTTP methods to access and manipulate resources.

**Q3. What is the difference between GET and POST?**

GET retrieves information. POST generally submits data to create a new resource.

**Q4. What is JSON?**

JSON is a lightweight data-interchange format commonly used for communication between applications.

**Q5. Which Python library is used to call REST APIs?**

The `requests` library is commonly used to send HTTP requests.

**Q6. What is the purpose of** `response.json()`**?**

It parses a JSON response into Python objects such as dictionaries and lists.

**Q7. What is the purpose of** `response.status_code`**?**

It provides the HTTP status code returned by the server.

**Q8. What is the difference between PUT and PATCH?**

PUT generally replaces a resource representation. PATCH applies partial updates.

**Q9. What is API authentication?**

API authentication verifies the identity of the client making the request.

**Q10. What is a Bearer token?**

A Bearer token is an access token sent in the HTTP Authorization header to authenticate or authorize API requests.

**Q11. What is API pagination?**

Pagination divides large API responses into smaller sets of records retrieved through multiple requests.

**Q12. Why should we use a timeout in API requests?**

A timeout prevents an application from waiting indefinitely for a response.

**Q13. What is the purpose of** `raise_for_status()`**?**

It raises an HTTP error for unsuccessful HTTP response status codes.

**Q14. How do you handle API failures in Python?**

Use `try`, `except`, suitable exception classes, timeouts and logging.

**Q15. How can Python API data be loaded into Azure Data Lake?**

Python can retrieve API data, transform the response and use the Azure Storage SDK to upload files into ADLS Gen2.

**Q16. What is OAuth 2.0?**

OAuth 2.0 is an authorization framework that allows applications to obtain limited access to protected resources using access tokens.

**Q17. What is the difference between authentication and authorization?**

Authentication verifies who you are. Authorization determines what you are allowed to access.

**Q18. How do you prevent API credentials from being exposed?**

Use environment variables, managed identity and secure secret storage such as Azure Key Vault. Never hardcode secrets in source code.

## **19\. Practical exercises**

Try these exercises yourself.

### **Exercise 1: GET request**

Call:

```plaintext
https://jsonplaceholder.typicode.com/posts
```

Print:

-   Post ID

-   Post title

-   User ID

### **Exercise 2: Retrieve a single record**

Call:

```plaintext
https://jsonplaceholder.typicode.com/users/2
```

Print:

-   Name

-   Email

-   City

-   Company name

### **Exercise 3: POST request**

Create a sample post with:

```
data = {
    "title": "Python Azure Data Engineering",
    "body": "Learning REST API integration",
    "userId": 101
}
```

Send it using POST.

### **Exercise 4: API error handling**

Write a program that handles:

-   Timeout errors.

-   Connection errors.

-   HTTP errors.

-   Invalid JSON responses.

### **Exercise 5: API-to-JSON project**

Extract users from the public API and save the complete response into:

```plaintext
users.json
```

### **Exercise 6: API-to-CSV project**

Extract user information and save selected fields into:

```plaintext
users.csv
```

### **Exercise 7: API pagination**

Write a generic pagination loop using page number and limit parameters.

### **Exercise 8: API authentication**

Create a sample Python script that reads a Bearer token from an environment variable.

## **20\. Day 19 knowledge check**

**Day 19 quiz**

0/6 answered

**1****.** **What does API stand for?**

Application Programming Interface

Application Python Integration

Advanced Program Interface

Application Processing Internet

**2****.** **Which HTTP method is generally used to retrieve data?**

POST

GET

DELETE

PATCH

**3****.** **Which Python method parses a JSON response?**

response.text()

response.read()

response.json()

response.csv()

**4****.** **What does HTTP 404 mean?**

Success

Unauthorized

Not Found

Server Created

**5****.** **Which argument sets a JSON request body in requests.post()?**

params=

headers=

json=

timeout=

**6****.** **Why should API requests use a timeout?**

To increase file size

To prevent waiting indefinitely

To delete records

To change HTTP methods

Submit answers

## **21\. Day 19 homework**

Complete the following tasks on Ubuntu 24.04:

-   Install the Python requests library.

-   Execute a GET request.

-   Execute a POST request.

-   Practice PUT and PATCH.

-   Practice DELETE.

-   Extract JSON response data.

-   Save API data into a JSON file.

-   Save API data into a CSV file.

-   Implement API error handling.

-   Implement API pagination.

-   Practice API authentication concepts.

-   Complete the API-to-CSV ETL project.

-   Explain how API data can be loaded into ADLS Gen2.

## **22\. Day 19 completion checklist**

You should now be comfortable with:

-   REST API fundamentals.

-   HTTP methods and status codes.

-   Python requests library.

-   GET and POST requests.

-   JSON response processing.

-   API authentication basics.

-   API error handling.

-   Pagination.

-   API-to-CSV extraction.

-   API integration concepts for Azure Data Engineering.

## **23\. Preview of Day 20**

**Topic: Python Database Connectivity – SQL Server, Azure SQL and CRUD Operations**

Tomorrow we will learn:

1.  Introduction to relational databases.

2.  SQL Server and Azure SQL Database.

3.  Python database connectivity.

4.  Installing `pyodbc`.

5.  Understanding database connection strings.

6.  Connecting Python to SQL Server.

7.  Executing SELECT queries.

8.  Inserting records using INSERT.

9.  Updating records using UPDATE.

10.  Deleting records using DELETE.

11.  Fetching data using `fetchone()` and `fetchall()`.

12.  Database transactions and commits.

13.  Exception handling in database operations.

14.  Building a Python Employee Database ETL project.

**Today's target:** Build a Python REST API integration application that extracts JSON data and saves it into CSV format.