# **Python for Azure Data Engineers – Day 22 of 30**

**Topic: Python Automation, Scheduling and Subprocess Management**

Intermediate Level

Hands-on Training

**Environment:** Ubuntu 24.04
**Python:** Python 3
**Workspace:** `~/azure-data-engineering/day22`

Welcome to Day 22!

In real-time Azure Data Engineering projects, many tasks need to execute automatically without manual intervention.

For example:

-   Extract employee data every morning.

-   Execute Python ETL scripts.

-   Run Linux shell commands.

-   Check whether files exist.

-   Monitor application processes.

-   Execute database backup scripts.

-   Schedule data-processing jobs.

Python provides automation capabilities through modules such as `subprocess`, `os`, `shutil` and `pathlib`.

Today, you will learn how to automate Linux operations and schedule Python ETL jobs.

## **1\. Today's learning objectives**

By the end of today's lesson, you will understand:

1.  What process automation means.

2.  What the Python subprocess module is.

3.  How to execute Linux commands using Python.

4.  How to capture command output.

5.  How to handle command execution errors.

6.  How to execute shell scripts from Python.

7.  How to automate file and directory operations.

8.  How to schedule Python scripts using Linux cron.

9.  How to automate ETL jobs.

10.  How to build a practical Python automation framework.

## **2\. What is process automation?**

Process automation means executing repetitive tasks automatically using scripts or software.

Consider a Data Engineering project where employee records must be extracted every day.

Without automation:

1.  Open the terminal.

2.  Navigate to the project directory.

3.  Execute the Python script.

4.  Check the output.

5.  Verify whether the job completed.

With automation:

1.  Schedule the Python script.

2.  The system executes it automatically.

3.  Logs are generated.

4.  Output files are created.

5.  Failures are recorded for troubleshooting.

### **Manual execution vs automation**

| Manual execution | Automated execution |
| --- | --- |
| User starts the job | Scheduler starts the job |
| Repetitive work | Reduced manual work |
| Easy to forget | Executes according to schedule |
| Manual monitoring | Logs and monitoring |
| More human intervention | Less human intervention |

## **3\. What is subprocess in Python?**

`subprocess` is a built-in Python module used to execute external commands and applications.

Using subprocess, Python can execute Linux commands such as:

-   `ls`

-   `pwd`

-   `date`

-   `whoami`

-   `df`

-   `free`

-   `ps`

-   `ping`

-   Shell scripts

-   Other Python programs

Example:

```
import subprocess

subprocess.run(["ls", "-l"])
```

Python executes the Linux `ls -l` command.

### **How subprocess works**

**Python Application**

**subprocess module**

Executes external commands

**Ubuntu Linux**

Executes Linux commands and applications

**Command output and exit status**

## **4\. Create your Day 22 workspace**

Open Ubuntu terminal.

```
cd ~/azure-data-engineering

mkdir -p day22

cd day22
```

Check Python:

```
python3 --version
```

Create a virtual environment:

```
python3 -m venv venv
```

Activate it:

```
source venv/bin/activate
```

Check your directory:

```
pwd
```

Expected output:

```plaintext
/home/yourusername/azure-data-engineering/day22
```

**Note:** The subprocess module is part of Python's standard library. No separate installation is required.

## **5\. Execute Linux commands using subprocess**

Create a file:

```
nano subprocess_demo.py
```

Add:

```
import subprocess

subprocess.run(["pwd"])

subprocess.run(["date"])

subprocess.run(["whoami"])

subprocess.run(["ls", "-l"])
```

Execute:

```
python subprocess_demo.py
```

Expected output will display:

-   Current directory.

-   Current date and time.

-   Linux username.

-   Files and directories.

### **Explanation**

```
subprocess.run(["pwd"])
```

This executes the Linux `pwd` command.

```
subprocess.run(["ls", "-l"])
```

This executes `ls -l`.

**Important:** Prefer passing commands as a list of arguments instead of building shell command strings.

## **6\. What is subprocess.run()?**

`subprocess.run()` is the recommended high-level interface for running external commands.

Syntax:

```
subprocess.run(
    command,
    capture_output=True,
    text=True,
    check=True
)
```

Important parameters:

| Parameter | Purpose |
| --- | --- |
| `capture_output=True` | Captures standard output and error |
| `text=True` | Returns output as text |
| `check=True` | Raises an exception if command fails |
| `timeout=10` | Limits execution time to 10 seconds |
| `cwd` | Sets the working directory |
| `env` | Supplies environment variables |
| `shell=True` | Executes command through a shell; use cautiously |

## **7\. Capture command output**

Create:

```
nano capture_output.py
```

Python code:

```
import subprocess

result = subprocess.run(
    ["ls", "-l"],
    capture_output=True,
    text=True
)

print("Command output:")

print(result.stdout)

print("Return code:")

print(result.returncode)
```

Run:

```
python capture_output.py
```

Expected output:

```plaintext
Command output:
total 12
-rw-r--r-- 1 user user 150 subprocess_demo.py

Return code:
0
```

Your actual output depends on the files in your directory.

### **What is returncode?**

Every external command returns an exit status.

-   `0` generally means success.

-   Non-zero means failure.

Example:

```
import subprocess

result = subprocess.run(
    ["ls", "missing_directory"],
    capture_output=True,
    text=True
)

print("Exit status:", result.returncode)

print("Error:", result.stderr)
```

Expected result:

```plaintext
Exit status: 2
Error: ls: cannot access 'missing_directory': No such file or directory
```

## **8\. Execute commands using check=True**

When `check=True` is used, Python raises `CalledProcessError` if the command returns a non-zero exit status.

Example:

```
import subprocess

try:

    result = subprocess.run(
        ["ls", "-l"],
        capture_output=True,
        text=True,
        check=True
    )

    print(result.stdout)

    print("Command executed successfully")

except subprocess.CalledProcessError as error:

    print("Command execution failed")

    print(error.stderr)
```

This is useful in automation because you can detect command failures.

## **9\. Handle subprocess exceptions**

Common subprocess-related exceptions:

| Exception | Meaning |
| --- | --- |
| `FileNotFoundError` | Command executable not found |
| `CalledProcessError` | Command returned a non-zero status with `check=True` |
| `TimeoutExpired` | Command exceeded the timeout |
| `OSError` | Operating-system-level execution problem |

Example:

```
import subprocess

try:

    subprocess.run(
        ["unknown_command"],
        check=True,
        capture_output=True,
        text=True
    )

except FileNotFoundError:

    print("Command not found")

except subprocess.CalledProcessError as error:

    print("Command failed:", error)

except subprocess.TimeoutExpired:

    print("Command timed out")

except OSError as error:

    print("Operating system error:", error)
```

Expected output:

```plaintext
Command not found
```

## **10\. Execute Linux system monitoring commands**

Python can execute Linux monitoring commands and collect their output.

### **A. Check disk usage**

```
import subprocess

result = subprocess.run(
    ["df", "-h"],
    capture_output=True,
    text=True,
    check=True
)

print(result.stdout)
```

### **B. Check memory usage**

```
import subprocess

result = subprocess.run(
    ["free", "-h"],
    capture_output=True,
    text=True,
    check=True
)

print(result.stdout)
```

### **C. Check CPU and processes**

```
import subprocess

result = subprocess.run(
    ["ps", "aux"],
    capture_output=True,
    text=True,
    check=True
)

print(result.stdout)
```

### **D. Check hostname**

```
import subprocess

result = subprocess.run(
    ["hostname"],
    capture_output=True,
    text=True
)

print("Hostname:", result.stdout.strip())
```

These operations are useful for Linux server monitoring and DevOps automation.

## **11\. What is subprocess.Popen()?**

`subprocess.Popen()` provides more control over running processes.

It is useful when you need to:

-   Start a process without waiting immediately.

-   Check whether a process is still running.

-   Read output while it runs.

-   Manage long-running processes.

Example:

```
import subprocess

process = subprocess.Popen(
    ["sleep", "5"]
)

print("Process started")

print("Process ID:", process.pid)

process.wait()

print("Process completed")
```

Run:

```
python popen_demo.py
```

Expected output:

```plaintext
Process started
Process ID: 12345
Process completed
```

The process ID will differ.

### **Difference between run() and Popen()**

| subprocess.run() | subprocess.Popen() |
| --- | --- |
| High-level interface | Lower-level process interface |
| Waits for completion | Allows asynchronous process management |
| Simpler for most commands | More control over process lifecycle |
| Returns CompletedProcess | Returns Popen object |

**Interview tip:** Use `subprocess.run()` for ordinary command execution. Use `Popen()` when you need more detailed process management.

## **12\. Execute shell scripts using Python**

In real-time projects, Python often executes Linux shell scripts.

First, create a shell script:

```
nano system_info.sh
```

Add:

```
#!/bin/bash

echo "System Information"

echo "Hostname:"
hostname

echo "Current User:"
whoami

echo "Disk Usage:"
df -h

echo "Memory Usage:"
free -h
```

Save the file.

Give execution permission:

```
chmod +x system_info.sh
```

Execute manually:

```
./system_info.sh
```

Now execute the shell script using Python.

Create:

```
nano execute_shell.py
```

Python code:

```
import subprocess

try:

    result = subprocess.run(
        ["bash", "system_info.sh"],
        capture_output=True,
        text=True,
        check=True
    )

    print(result.stdout)

except subprocess.CalledProcessError as error:

    print("Shell script execution failed")

    print(error.stderr)
```

Run:

```
python execute_shell.py
```

Python will execute the shell script and display its output.

## **13\. Execute another Python script using subprocess**

You can execute one Python script from another Python program.

Create `child.py`:

```
print("Child Python script executed")
```

Create `parent.py`:

```
import subprocess
import sys

result = subprocess.run(
    [sys.executable, "child.py"],
    capture_output=True,
    text=True,
    check=True
)

print("Child output:")
print(result.stdout)
```

Run:

```
python parent.py
```

Expected output:

```plaintext
Child output:
Child Python script executed
```

Using `sys.executable` ensures that the child script uses the same Python interpreter as the parent script.

## **14\. Automate file and directory operations**

Python provides several modules for file automation.

| Module | Purpose |
| --- | --- |
| `os` | Operating-system operations |
| `shutil` | Copy, move and delete files |
| `pathlib` | Object-oriented file paths |
| `glob` | Search files using patterns |

### **A. Create directories using os**

```
import os

os.makedirs("data/input", exist_ok=True)

print("Directories created")
```

### **B. List files using os**

```
import os

files = os.listdir(".")

for file in files:

    print(file)
```

### **C. Copy files using shutil**

```
import shutil

shutil.copy(
    "system_info.sh",
    "system_info_backup.sh"
)

print("File copied successfully")
```

### **D. Move files using shutil**

```
import shutil

shutil.move(
    "system_info_backup.sh",
    "data/"
)

print("File moved successfully")
```

### **E. Work with files using pathlib**

```
from pathlib import Path

file_path = Path("employees.csv")

print("File exists:", file_path.exists())

print("File name:", file_path.name)

print("File extension:", file_path.suffix)
```

### **F. Find CSV files using glob**

```
import glob

files = glob.glob("*.csv")

for file in files:

    print(file)
```

These operations are useful for automatically managing incoming files in data pipelines.

## **15\. What is cron in Linux?**

Cron is a Linux job scheduler used to execute commands or scripts automatically at specified times.

Examples:

-   Every day at 6 AM.

-   Every hour.

-   Every Monday.

-   Every five minutes.

-   On a specific date and time.

### **Cron architecture**

**Linux Cron Scheduler**

Checks scheduled tasks

**Python ETL Script**

Automatically starts at scheduled time

**Output and Logs**

Processed data and execution status

## **16\. Understand cron syntax**

Cron uses five time fields.

```plaintext
* * * * * command
| | | | |
| | | | +---- Day of week
| | | +------ Month
| | +-------- Day of month
| +---------- Hour
+------------ Minute
```

### **Cron examples**

| Schedule | Cron expression |
| --- | --- |
| Every minute | `* * * * *` |
| Every 5 minutes | `*/5 * * * *` |
| Every 15 minutes | `*/15 * * * *` |
| Every hour | `0 * * * *` |
| Every day at 6 AM | `0 6 * * *` |
| Every day at midnight | `0 0 * * *` |
| Every Sunday at 8 AM | `0 8 * * 0` |
| First day of every month at 7 AM | `0 7 1 * *` |

## **17\. Configure a cron job for Python**

First, identify the full Python interpreter path.

```
which python
```

Example:

```plaintext
/home/yourusername/azure-data-engineering/day22/venv/bin/python
```

Identify your project directory:

```
pwd
```

Example:

```plaintext
/home/yourusername/azure-data-engineering/day22
```

Open the cron configuration:

```
crontab -e
```

Add this example:

```
* * * * * cd /home/yourusername/azure-data-engineering/day22 && /home/yourusername/azure-data-engineering/day22/venv/bin/python automation_demo.py >> /home/yourusername/azure-data-engineering/day22/cron.log 2>&1
```

This executes `automation_demo.py` every minute and redirects standard output and errors to `cron.log`.

Save the file.

Check configured cron jobs:

```
crontab -l
```

Wait for the next minute and check:

```
cat cron.log
```

**Important:** Replace `yourusername` with your actual Linux username. Cron has a limited environment, so use absolute paths and explicitly configure required environment variables.

For production ETL jobs, do not schedule overlapping executions accidentally. Consider locking, execution monitoring and retry strategies.

Remove your test cron job after practising:

```
crontab -e
```

Delete the test entry and save.

## **18\. What is the difference between cron and Azure Data Factory?**

| Linux Cron | Azure Data Factory |
| --- | --- |
| Linux job scheduler | Cloud data orchestration service |
| Runs on a configured Linux host | Managed Azure service |
| Suitable for simple scheduled scripts | Suitable for complex data pipelines |
| Limited built-in monitoring | Pipeline monitoring and activity tracking |
| Requires host management | Managed cloud infrastructure |
| Local scheduling | Cloud-based orchestration |

**Real-time recommendation:** Cron is useful for basic Linux automation. For enterprise Azure Data Engineering pipelines, Azure Data Factory or another suitable orchestrator is generally more appropriate.

# **19\. Mini Project – Python Linux Automation Framework**

Practical Project

**Project objective:** Create a Python automation framework that:

1.  Checks system hostname.

2.  Collects disk usage.

3.  Collects memory usage.

4.  Checks application files.

5.  Executes a shell script.

6.  Records execution details.

7.  Generates an automation report.

### **Project architecture**

**Python Automation Framework**

**System checks**

**File checks**

**Shell execution**

**Logging**

**Automation Report**

System information and execution status

### **Step 1: Create project structure**

```
cd ~/azure-data-engineering/day22

mkdir -p scripts logs reports

touch automation_framework.py

touch scripts/system_check.sh
```

Project structure:

```plaintext
day22/
│
├── automation_framework.py
│
├── scripts/
│   └── system_check.sh
│
├── logs/
│
└── reports/
```

### **Step 2: Create shell script**

```
nano scripts/system_check.sh
```

Add:

```
#!/bin/bash

echo "SYSTEM CHECK STARTED"

echo "Hostname:"
hostname

echo "Current User:"
whoami

echo "Disk Usage:"
df -h /

echo "Memory Usage:"
free -h

echo "SYSTEM CHECK COMPLETED"
```

Give execution permission:

```
chmod +x scripts/system_check.sh
```

Test:

```
bash scripts/system_check.sh
```

### **Step 3: Create Python automation script**

```
nano automation_framework.py
```

Add:

```
import subprocess
import logging
import os
import platform
from datetime import datetime
from pathlib import Path

# Create directories

BASE_DIR = Path(__file__).resolve().parent

LOG_DIR = BASE_DIR / "logs"

REPORT_DIR = BASE_DIR / "reports"

SCRIPT_PATH = BASE_DIR / "scripts" / "system_check.sh"

LOG_DIR.mkdir(exist_ok=True)

REPORT_DIR.mkdir(exist_ok=True)

# Configure logging

logging.basicConfig(
    filename=LOG_DIR / "automation.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

def execute_command(command):

    try:

        result = subprocess.run(
            command,
            capture_output=True,
            text=True,
            check=True,
            timeout=30
        )

        logging.info(
            "Command executed: %s",
            command
        )

        return result.stdout.strip()

    except subprocess.CalledProcessError as error:

        logging.error(
            "Command failed: %s",
            error.stderr
        )

        raise

    except subprocess.TimeoutExpired:

        logging.error(
            "Command timed out: %s",
            command
        )

        raise

def system_information():

    logging.info("Collecting system information")

    hostname = execute_command(["hostname"])

    current_user = execute_command(["whoami"])

    disk_usage = execute_command(["df", "-h", "/"])

    memory_usage = execute_command(["free", "-h"])

    return {
        "hostname": hostname,
        "user": current_user,
        "disk": disk_usage,
        "memory": memory_usage
    }

def execute_shell_script():

    logging.info("Executing shell script")

    if not SCRIPT_PATH.exists():

        raise FileNotFoundError(
            "System check script not found"
        )

    output = execute_command(
        ["bash", str(SCRIPT_PATH)]
    )

    return output

def generate_report(system_data, script_output):

    report_file = REPORT_DIR / "automation_report.txt"

    with open(report_file, "w") as file:

        file.write("PYTHON AUTOMATION REPORT\n")

        file.write("========================\n\n")

        file.write(
            f"Date: {datetime.now()}\n"
        )

        file.write(
            f"Operating System: {platform.system()}\n\n"
        )

        file.write(
            f"Hostname: {system_data['hostname']}\n\n"
        )

        file.write(
            f"User: {system_data['user']}\n\n"
        )

        file.write("DISK USAGE:\n")

        file.write(system_data["disk"])

        file.write("\n\nMEMORY USAGE:\n")

        file.write(system_data["memory"])

        file.write("\n\nSHELL SCRIPT OUTPUT:\n")

        file.write(script_output)

    logging.info("Automation report generated")

    print("Report generated:", report_file)

def main():

    logging.info("Automation started")

    try:

        system_data = system_information()

        script_output = execute_shell_script()

        generate_report(
            system_data,
            script_output
        )

        logging.info(
            "Automation completed successfully"
        )

        print("Automation completed successfully")

    except Exception:

        logging.exception(
            "Automation execution failed"
        )

        print(
            "Automation failed. Check logs/automation.log"
        )

        raise

if __name__ == "__main__":

    main()
```

### **Step 4: Execute the automation framework**

```
python automation_framework.py
```

Expected output:

```plaintext
Report generated: /home/yourusername/azure-data-engineering/day22/reports/automation_report.txt

Automation completed successfully
```

### **Step 5: Verify the generated report**

```
cat reports/automation_report.txt
```

The report should contain:

-   Execution date.

-   Operating system.

-   Hostname.

-   Current Linux user.

-   Disk usage.

-   Memory usage.

-   Shell script output.

### **Step 6: Verify application logs**

```
cat logs/automation.log
```

Example:

```plaintext
2026-12-22 10:00:00 - INFO - Automation started
2026-12-22 10:00:00 - INFO - Collecting system information
2026-12-22 10:00:00 - INFO - Command executed: ['hostname']
2026-12-22 10:00:00 - INFO - Command executed: ['whoami']
2026-12-22 10:00:00 - INFO - Executing shell script
2026-12-22 10:00:00 - INFO - Automation report generated
2026-12-22 10:00:00 - INFO - Automation completed successfully
```

Your actual timestamps and system details will be different.

Project completed

You have created a basic Python automation framework using Linux commands, shell scripts, subprocess, logging and report generation.

## **20\. Azure Data Engineering – Real-time automation example**

Consider a project where employee data must be extracted from Azure SQL every morning.

A typical workflow:

1.  Azure Data Factory triggers a pipeline.

2.  A Python script connects to Azure SQL.

3.  Employee records are extracted.

4.  Python transforms the data.

5.  Processed files are written into ADLS Gen2.

6.  Execution status is logged.

7.  Failures are reported to the monitoring system.

### **Production architecture**

```plaintext
          Azure Data Factory
                  |
                  v
           Python ETL Script
                  |
                  v
           Azure SQL Database
                  |
                  v
           Data Extraction
                  |
                  v
            Transformation
                  |
                  v
        Azure Data Lake Gen2
                  |
                  v
          Logging and Monitoring
                  |
                  v
             Azure Monitor
```

### **Where Python automation is useful**

| Task | Python capability |
| --- | --- |
| Execute Linux commands | subprocess |
| Monitor directories | pathlib / os |
| Copy data files | shutil |
| Execute shell scripts | subprocess |
| Run scheduled jobs | cron or orchestrator |
| Generate execution reports | csv / logging |
| Handle failed commands | Exception handling |

**Production note:** Avoid using `shell=True` with untrusted input. It can introduce command-injection vulnerabilities. Prefer command argument lists, validate inputs, and never pass passwords or secrets in command-line arguments.

## **21\. Day 22 interview questions and answers**

**Q1. What is subprocess in Python?**

The subprocess module allows Python applications to execute external commands and applications.

**Q2. What is subprocess.run()?**

It executes a command and waits for it to finish, returning a CompletedProcess object.

**Q3. What is subprocess.Popen()?**

It provides more control over starting and managing external processes.

**Q4. What is the difference between run() and Popen()?**

`run()` waits for command completion. `Popen()` allows more flexible process management, including asynchronous execution.

**Q5. What is capture****\_****output=True?**

It captures standard output and standard error from the executed command.

**Q6. What is returncode?**

It is the exit status returned by the external process. Zero usually indicates success.

**Q7. What is check=True?**

It tells `subprocess.run()` to raise `CalledProcessError` when the command returns a non-zero exit status.

**Q8. What is cron?**

Cron is a Linux scheduler used to execute commands and scripts automatically at specified times.

**Q9. How do you execute a shell script using Python?**

Use `subprocess.run()` and pass the script path to the shell executable, for example `["bash", "script.sh"]`.

**Q10. What is the purpose of shutil?**

It provides high-level file operations such as copying, moving and deleting files and directories.

**Q11. What is pathlib?**

It provides an object-oriented way to work with file and directory paths.

**Q12. Why do we use Python automation in Data Engineering?**

It reduces manual operations, automates data extraction, handles file processing and supports ETL pipeline execution.

**Q13. What is command injection?**

Command injection is a security vulnerability where untrusted input influences a shell command and causes unintended commands to execute.

**Q14. How do you handle subprocess timeouts?**

Use the `timeout` parameter and handle `subprocess.TimeoutExpired`.

**Q15. What is the difference between cron and Azure Data Factory?**

Cron schedules jobs on Linux systems. Azure Data Factory orchestrates cloud-based data integration and ETL workflows.

## **22\. Practical exercises**

Complete these exercises yourself.

1.  Execute `pwd`, `date` and `whoami` using Python.

2.  Capture output using `capture_output=True`.

3.  Check command return codes.

4.  Handle `CalledProcessError`.

5.  Execute a Linux shell script using Python.

6.  Execute one Python program from another.

7.  Check disk usage and memory usage using subprocess.

8.  Create directories using `os.makedirs()`.

9.  Copy and move files using `shutil`.

10.  Create a cron job that executes a Python script every five minutes.

11.  Generate a system monitoring report.

12.  Create an automation log file.

## **23\. Interactive quiz**

**Day 22 knowledge check**

0/5 answered

**1****.** **Which Python module executes Linux commands?**

csv

subprocess

json

datetime

**2****.** **Which parameter captures standard output and standard error?**

check=True

capture\_output=True

timeout=10

cwd

**3****.** **Which method allows more flexible process management?**

subprocess.Popen()

os.getcwd()

shutil.copy()

pathlib.Path()

**4****.** **What is the default meaning of a return code of zero?**

Command failed

Command timed out

Command succeeded

Command not found

**5****.** **Which Linux tool schedules jobs?**

grep

cron

chmod

mkdir

Submit answers

## **24\. Day 22 homework**

-   Install and configure Python virtual environment.

-   Execute Linux commands using subprocess.

-   Capture command output.

-   Handle command execution failures.

-   Execute shell scripts using Python.

-   Practise subprocess.Popen().

-   Automate file and directory operations.

-   Create a cron job.

-   Build the Linux Automation Framework.

-   Generate automation reports.

-   Review the execution logs.

## **25\. Day 22 completion checklist**

**Your learning progress**

## **0****%**

Understand subprocess module

Execute Linux commands using Python

Capture output and return codes

Handle subprocess exceptions

Execute shell scripts

Understand Popen()

Automate files and directories

Understand cron scheduling

Build Python automation framework

Generate logs and reports

## **26\. Day 23 – Next topic**

**Python for Azure Data Engineers – Day 23 of 30**

**Topic: Python Data Processing – NumPy, Pandas and Data Analysis**

Upcoming topics:

1.  Introduction to NumPy.

2.  NumPy arrays.

3.  Python lists vs NumPy arrays.

4.  NumPy array operations.

5.  Introduction to Pandas.

6.  Series and DataFrames.

7.  Read CSV, JSON and Excel files.

8.  Data cleaning and transformation.

9.  Missing values and duplicate records.

10.  Grouping, filtering and aggregation.

11.  Practical employee data processing project.

**Today's key takeaway:** You learned how to execute Linux commands using Python, manage external processes, automate shell scripts, schedule tasks using cron and build a basic system automation framework.

These skills are useful for Python-based ETL automation, Linux production support and Azure Data Engineering projects.