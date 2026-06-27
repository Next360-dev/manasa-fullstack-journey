# PHASE 5 — Python

**Duration:** 3 weeks
**Goal:** You can write Python scripts that process data. You understand why Python exists alongside JavaScript.

---

## 📋 WHAT'S IN THIS PHASE

- [Python vs JavaScript — same ideas, different spelling](#concept-1-python-vs-javascript--same-ideas-different-spelling)
- [Variables, Lists, Dictionaries](#concept-2-variables-and-basic-types)
- [Functions & Classes](#concept-8-classes-in-python)
- [File I/O & CSV](#concept-7-file-reading-and-writing)
- [pip & Packages](#concept-9-pip-and-external-packages)
- [Deep Dives: Virtual Envs, Lambdas, Decorators, Generators](#-deep-dive-virtual-environments--keeping-projects-separate)
- [Tasks: Patient Manager → CSV Reports → Classes](#-tasks)
- [Common Errors](#-common-errors--how-to-fix-them)

---

## 🪝 THE HOOK

You know how you used JavaScript to build interactive web pages? Python is the other side of the coin. It's what runs in the background — processing data, generating reports, training AI models, automating boring tasks.

Python is:
- The #1 language for data science and AI
- The simplest language to read (it almost looks like English)
- Used by Instagram, Spotify, Netflix, Google, NASA

And by you, starting now.

---

## 🧠 THE ANALOGY

JavaScript is the restaurant **frontend** — what customers see, menus, ordering, the dining experience.
Python is the **kitchen** — prepping ingredients, running the dishwasher, managing inventory, everything that happens behind the scenes.

Both are kitchens. Both cook food. But they serve different purposes.

---

## 🛠️ THE CORE CONCEPTS

### Setup: Installing Python

Check if Python is installed:
```bash
python --version
# Should print: Python 3.x.x
```

If not installed, download from `https://www.python.org/downloads/` and install.

**Running Python scripts:**
```bash
python filename.py
```

---

### Concept 1: Python vs JavaScript — same ideas, different spelling

Everything you learned in JavaScript exists in Python. The concepts are identical. The syntax is just different.

| Concept | JavaScript | Python |
|---------|-----------|--------|
| Variable | `let name = "Manasa"` | `name = "Manasa"` |
| Print | `console.log("hi")` | `print("hi")` |
| Function | `function greet(name) {}` | `def greet(name):` |
| If | `if (x > 0) {}` | `if x > 0:` |
| For loop | `for (let x of arr) {}` | `for x in arr:` |
| Array/List | `[1, 2, 3]` | `[1, 2, 3]` |
| Object/Dict | `{ name: "Manasa" }` | `{ "name": "Manasa" }` |
| And/Or | `&&` \| `\|\|` | `and` \| `or` |
| Not equal | `!==` | `!=` |
| Comments | `// comment` | `# comment` |

**Key differences to remember:**
1. Python doesn't use `let`, `const`, or `var` — just assign directly
2. Python doesn't use curly braces `{}` for blocks — it uses **indentation** (4 spaces)
3. Python uses `:` after `if`, `for`, `def`, `class`
4. No semicolons at the end of lines (optional in JS, nonexistent in Python)

---

### Concept 2: Variables and basic types

```python
# No let, no const, no var — just assign
name = "Manasa"          # String
age = 25                  # Number (int)
height = 5.6              # Float (decimal)
is_student = True         # Boolean (capital T and F!)
favorite_food = None      # None = null/undefined

# Print
print("Hello, " + name)   # → Hello, Manasa

# f-strings — embed variables directly in strings (BEST way in Python)
print(f"Hello, {name}! You are {age} years old.")
# → Hello, Manasa! You are 25 years old.
```

---

### Concept 3: Lists (arrays) and dictionaries (objects)

```python
# Lists — same as JavaScript arrays
fruits = ["apple", "banana", "orange"]
print(fruits[0])           # → apple
fruits.append("grape")     # Add to end (like push in JS)
print(len(fruits))         # → 4 (length/size)

# Dictionaries — same as JavaScript objects
patient = {
    "name": "Priya Sharma",
    "age": 25,
    "blood_group": "A+"
}

# Reading values
print(patient["name"])      # → Priya Sharma
print(patient.get("name"))  # → Priya Sharma (safer — returns None if key doesn't exist)

# Updating values
patient["age"] = 26

# List of dictionaries — like array of objects in JS
patients = [
    {"name": "Priya", "age": 25, "blood_group": "A+"},
    {"name": "Rahul", "age": 32, "blood_group": "B+"},
    {"name": "Ananya", "age": 28, "blood_group": "O+"}
]
```

---

### Concept 4: Functions

```python
# Define a function
def greet(name):
    """This is a docstring — explains what the function does"""
    return f"Hello, {name}!"

# Call it
message = greet("Manasa")
print(message)   # → Hello, Manasa!

# Function with multiple parameters
def add(a, b):
    return a + b

print(add(5, 3))   # → 8

# Function with a default parameter
def greet_with_title(name, title="Mr"):
    return f"Hello, {title}. {name}!"

print(greet_with_title("Sharma"))          # → Hello, Mr. Sharma!
print(greet_with_title("Patel", "Dr"))     # → Hello, Dr. Patel!
```

---

### Concept 5: Conditions and loops

```python
# If/elif/else (no else if, it's elif!)
age = 20

if age >= 18:
    print("Adult")
elif age >= 13:
    print("Teenager")
else:
    print("Child")

# For loop — iterate through a list
fruits = ["apple", "banana", "orange"]

for fruit in fruits:
    print(fruit)

# For loop with index (use enumerate)
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")

# While loop
count = 0
while count < 5:
    print(count)
    count += 1   # No ++ in Python! Use += 1
```

---

### Concept 6: List comprehensions — Python's superpower

List comprehensions are a concise way to create lists. They look weird at first, then you'll love them.

```python
# Old way — for loop
numbers = [1, 2, 3, 4, 5]
doubled = []
for num in numbers:
    doubled.append(num * 2)
print(doubled)   # → [2, 4, 6, 8, 10]

# List comprehension — same thing, one line
doubled = [num * 2 for num in numbers]
print(doubled)   # → [2, 4, 6, 8, 10]

# With a condition — get only even numbers
evens = [num for num in numbers if num % 2 == 0]
print(evens)     # → [2, 4]

# Real example — get names of all patients over 30
patients = [
    {"name": "Priya", "age": 25},
    {"name": "Rahul", "age": 32},
    {"name": "Ananya", "age": 28},
    {"name": "Vikram", "age": 45}
]

over_30 = [p["name"] for p in patients if p["age"] > 30]
print(over_30)   # → ["Rahul", "Vikram"]
```

---

### Concept 7: File reading and writing

```python
# Reading a file
with open("patients.txt", "r") as file:
    content = file.read()
    print(content)

# Writing to a file
with open("report.txt", "w") as file:
    file.write("Hospital Report\n")
    file.write("-" * 20 + "\n")
    file.write("Total patients: 10\n")

# Reading a CSV file (comma-separated values)
# First, create patients.csv:
# name,age,blood_group
# Priya,25,A+
# Rahul,32,B+
# Ananya,28,O+

with open("patients.csv", "r") as file:
    for line in file:
        parts = line.strip().split(",")
        print(f"Name: {parts[0]}, Age: {parts[1]}")

# Using the csv module (better for real CSV files)
import csv

with open("patients.csv", "r") as file:
    reader = csv.DictReader(file)  # Reads the header row as keys
    for row in reader:
        print(f"{row['name']} is {row['age']} years old")
```

---

### Concept 8: Classes in Python

```python
class Patient:
    # Constructor — runs when you create a new Patient
    def __init__(self, name, age, blood_group):
        self.name = name          # self.name = the object's property
        self.age = age
        self.blood_group = blood_group

    # Method — a function that belongs to this class
    def display_info(self):
        return f"{self.name}, Age: {self.age}, Blood: {self.blood_group}"

    # Convert to dictionary (useful for JSON)
    def to_dict(self):
        return {
            "name": self.name,
            "age": self.age,
            "blood_group": self.blood_group
        }

    # String representation — what prints when you print the object
    def __str__(self):
        return f"Patient: {self.name} ({self.age})"

# Create a Patient
p1 = Patient("Priya Sharma", 25, "A+")
print(p1)                     # → Patient: Priya Sharma (25)
print(p1.display_info())      # → Priya Sharma, Age: 25, Blood: A+
print(p1.to_dict())           # → {"name": "Priya Sharma", "age": 25, "blood_group": "A+"}
```

---

### Concept 9: pip and external packages

`pip` is Python's package manager — like npm for Node.js.

```bash
# Install a package
pip install requests

# See what's installed
pip list
```

```python
# Now use it in your code
import requests

response = requests.get("https://api.open-meteo.com/v1/forecast?latitude=28.61&longitude=77.21&current_weather=true")
data = response.json()

print(f"Temperature: {data['current_weather']['temperature']}°C")
```

This is the **same API you called in JavaScript**. Same URL. Same response. Different language. Same concept.

---

### 🧠 Deep Dive: Virtual Environments — Keeping Projects Separate

When you install Python packages with `pip install`, they install **globally** — every Python project on your computer can see them. This causes problems when Project A needs version 1.0 of a library and Project B needs version 2.0.

**Virtual environments** solve this. Each project gets its own isolated set of packages.

```bash
# Create a virtual environment (run once per project)
python -m venv venv
# This creates a "venv" folder with its own Python and pip

# Activate it (run every time you work on this project)
source venv/bin/activate    # On Mac/Linux
venv\Scripts\activate       # On Windows (Git Bash)

# Now your prompt changes — you'll see (venv) at the start:
# (venv) $ → You're inside the virtual environment

# Installing packages now installs ONLY into this environment
pip install requests
# pip list → only shows packages you installed here

# When you're done working:
deactivate
# Back to normal. The (venv) prefix disappears.

# Share your project's dependencies:
pip freeze > requirements.txt
# This creates a file listing ALL installed packages with exact versions

# Someone else can recreate your environment:
pip install -r requirements.txt
```

**Real project structure with virtual env:**
```
project/
├── venv/                  ← Virtual environment (not committed to git)
├── src/
│   └── main.py
├── requirements.txt       ← List of dependencies (committed to git)
└── .gitignore             ← Contains "venv/"
```

---

### 🧠 Deep Dive: Lambda Functions — Small, Single-Use Functions

A **lambda** is a tiny anonymous function — write it on one line, use it once, forget it.

```python
# Regular function
def double(x):
    return x * 2

# Same thing as a lambda — one line, no def, no return
double = lambda x: x * 2

# Lambdas really shine when passed to other functions:
patients = [
    {"name": "Priya", "age": 25},
    {"name": "Rahul", "age": 32},
    {"name": "Ananya", "age": 28},
]

# Sort by age — using lambda as the sorting key
patients.sort(key=lambda p: p["age"])
# patients is now sorted by age: Priya(25), Ananya(28), Rahul(32)

# Sort by name length
patients.sort(key=lambda p: len(p["name"]))

# Filter with lambda
over_30 = list(filter(lambda p: p["age"] > 30, patients))
# [{"name": "Rahul", "age": 32}]

# Transform with lambda
doubled_ages = list(map(lambda p: {**p, "age": p["age"] * 2}, patients))
# Doubles every patient's age
```

**Lambda syntax:** `lambda parameters: expression`
- No `return` keyword — the expression IS the return value
- No multi-line — it's a single expression
- No statements — you can't use `if/else` blocks (but you can use the ternary: `lambda x: "adult" if x >= 18 else "minor"`)

---

### 🧠 Deep Dive: Decorators — Wrapping Functions with Superpowers

A **decorator** is a function that takes another function and extends its behavior without changing its code. It's like wrapping a gift — the gift inside stays the same, but now it looks fancier.

```python
# Decorator that logs when a function is called
def log_calls(func):
    def wrapper(*args, **kwargs):
        # *args = all positional arguments
        # **kwargs = all keyword arguments
        print(f"🔵 Calling {func.__name__} with {args} {kwargs}")
        result = func(*args, **kwargs)
        print(f"🟢 {func.__name__} returned {result}")
        return result
    return wrapper

# Apply the decorator with @syntax
@log_calls
def add(a, b):
    return a + b

@log_calls
def greet(name):
    return f"Hello, {name}!"

# When called:
print(add(3, 5))
# Output:
# 🔵 Calling add with (3, 5) {}
# 🟢 add returned 8
# 8

greet("Manasa")
# Output:
# 🔵 Calling greet with ('Manasa',) {}
# 🟢 greet returned Hello, Manasa!
# Hello, Manasa!

# The function itself wasn't changed. The decorator added behavior AROUND it.
```

**Practical decorator for hospital apps — timing functions:**
```python
import time

def timing(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"⏱ {func.__name__} took {end - start:.4f} seconds")
        return result
    return wrapper

@timing
def load_patients(filename):
    # Simulate loading a big file
    time.sleep(0.5)
    return ["patient1", "patient2"]

patients = load_patients("patients.csv")
# Output: ⏱ load_patients took 0.5001 seconds
```

**You don't need to write decorators often. But you'll USE them constantly:**
- Flask: `@app.route("/patients")`
- NestJS: `@Get()`, `@Post()`
- Testing: `@pytest.fixture`, `@pytest.mark.parametrize`

---

### 🧠 Deep Dive: Generators and Context Managers

**Generators** — functions that produce values one at a time, on demand, instead of all at once.

```python
# Regular function — creates ALL values at once, returns a list
def get_all_patients():
    patients = []
    for i in range(1000000):
        patients.append(f"patient_{i}")
    return patients
# This creates 1 million strings in memory at once. 💣

# Generator — yields one value at a time
def get_patients_generator():
    for i in range(1000000):
        yield f"patient_{i}"
    # yield = "pause and return this value, resume when asked for the next"

# Using it:
for patient in get_patients_generator():
    print(patient)
    if patient == "patient_5":
        break  # We only used 6 values. The other 999,994 were NEVER created.

# Generator expression — like list comprehension but lazy:
squares = (x * x for x in range(1000000))
# Notice the () instead of [] — this is a generator, not a list
# No values computed yet. Only when you iterate:
for sq in squares:
    if sq > 100:
        break
```

**Context managers (`with` statement)** — automatically set up and clean up resources.

```python
# You've used this already:
with open("file.txt", "r") as file:
    content = file.read()
# The file is automatically closed when the with block ends — even if an error occurs

# You can create your own context manager:
class Timer:
    def __enter__(self):
        self.start = time.time()
        return self  # The value assigned after "as"

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.end = time.time()
        print(f"Block took {self.end - self.start:.4f} seconds")
        # Return False to let exceptions propagate, True to suppress them

# Usage:
with Timer() as t:
    # Simulate some work
    sum(range(1000000))
# Output: Block took 0.0423 seconds
```

**Why context managers matter:** They ensure cleanup happens. Database connections get closed, files get saved, locks get released — even if your code crashes in the middle.

---

## ✅ MINI CHECK-IN

1. How do you define a function in Python? `def function_name():`
2. What's the difference between a list and a dictionary? (List = ordered items, dict = key-value pairs)
3. What does `pip install` do? (Installs a package from the internet)

---

## 📋 TASKS

### WEEK 1

---

### 🔴 Task 1: Patient manager (CLI menu)

**What to build:** A command-line program that manages patients — add, search, list all, delete.

**File path:** `05-python/patient_manager.py`

```python
# Patient manager — a menu-driven CLI program

# List of patients (starts empty)
patients = []

def show_menu():
    """Display the menu options"""
    print("\n=== PATIENT MANAGER ===")
    print("1. Add patient")
    print("2. Search patient")
    print("3. List all patients")
    print("4. Delete patient")
    print("5. Exit")

def add_patient():
    """Get patient details from user and add to list"""
    name = input("Name: ")
    age = int(input("Age: "))      # Convert to int
    blood_group = input("Blood Group: ")
    phone = input("Phone: ")

    patient = {
        "name": name,
        "age": age,
        "blood_group": blood_group,
        "phone": phone
    }

    patients.append(patient)
    print(f"✅ {name} added successfully!")

def search_patient():
    """Search for a patient by name"""
    name = input("Enter name to search: ").lower()

    found = [p for p in patients if name in p["name"].lower()]
    # List comprehension — filter matching patients

    if found:
        print(f"\nFound {len(found)} patient(s):")
        for p in found:
            print(f"  - {p['name']}, {p['age']}yo, {p['blood_group']}")
    else:
        print("❌ No patient found with that name.")

def list_all_patients():
    """Display all patients"""
    if not patients:
        print("No patients registered yet.")
        return

    print(f"\nTotal patients: {len(patients)}")
    for i, p in enumerate(patients, 1):
        # enumerate starts at 1 instead of 0
        print(f"{i}. {p['name']} | Age: {p['age']} | Blood: {p['blood_group']} | 📞 {p['phone']}")

def delete_patient():
    """Delete a patient by name"""
    name = input("Enter name to delete: ").lower()

    for i, p in enumerate(patients):
        if p["name"].lower() == name:
            patients.pop(i)
            print(f"✅ {p['name']} deleted.")
            return

    print("❌ Patient not found.")

# Main loop — runs until user chooses 5
while True:
    show_menu()
    choice = input("\nChoose an option (1-5): ")

    if choice == "1":
        add_patient()
    elif choice == "2":
        search_patient()
    elif choice == "3":
        list_all_patients()
    elif choice == "4":
        delete_patient()
    elif choice == "5":
        print("👋 Goodbye!")
        break
    else:
        print("❌ Invalid choice. Try again.")
```

**Success condition:** Run `python 05-python/patient_manager.py`. You see a menu. Add 3 patients. List them. Search by name. Delete one. List again — it's gone. Exit.

**Stuck? Ask freebuff:**
> "My patient manager runs but when I try to add a patient it gives this error: [paste error]. Here's my code: [paste code]"

---

### 🔴 Task 2: Calculator in Python

**What to do:** Rewrite your calculator from Phase 3 in Python.

**File path:** `05-python/calculator.py`

```python
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    # Use if/else to handle division by zero
    if b == 0:
        return "Cannot divide by zero"
    return a / b

# Test
print(add(10, 5))         # → 15
print(subtract(10, 5))    # → 5
print(multiply(10, 5))    # → 50
print(divide(10, 5))      # → 2.0 (Python gives you a float)
print(divide(10, 0))      # → "Cannot divide by zero"
```

**Success condition:** Running `python 05-python/calculator.py` shows correct results for all operations.

---

### 🟡 Task 3: Blood group counter

**What to build:** Given a list of patients, count how many have each blood group.

**File path:** `05-python/blood_group_counter.py`

```python
# Sample patient data
patients = [
    {"name": "Priya", "age": 25, "blood_group": "A+"},
    {"name": "Rahul", "age": 32, "blood_group": "B+"},
    {"name": "Ananya", "age": 28, "blood_group": "O+"},
    {"name": "Vikram", "age": 45, "blood_group": "A+"},
    {"name": "Kavita", "age": 35, "blood_group": "AB+"},
    {"name": "Arjun", "age": 29, "blood_group": "B+"},
    {"name": "Sneha", "age": 22, "blood_group": "O+"},
    {"name": "Rohit", "age": 40, "blood_group": "A-"}
]

# Count blood groups
# Create a dictionary to store counts
blood_group_counts = {}

for patient in patients:
    bg = patient["blood_group"]
    # If this blood group is already in the dict, increment it
    # If not, set it to 1
    if bg in blood_group_counts:
        blood_group_counts[bg] += 1
    else:
        blood_group_counts[bg] = 1

# Print the summary
print("\n=== Blood Group Distribution ===")
for bg, count in blood_group_counts.items():
    print(f"{bg}: {count} patients")

# Expected output:
# A+: 2 patients
# B+: 2 patients
# O+: 2 patients
# AB+: 1 patient
# A-: 1 patient
```

**Success condition:** Running the script prints the blood group counts correctly.

---

### WEEK 2

---

### 🔴 Task 4: Hospital report from CSV

**What to build:** Read a CSV file of patients, calculate stats, write a report to a .txt file.

**File path:** `05-python/hospital_report.py`

First, create the CSV file `05-python/patients.csv`:

```csv
name,age,blood_group,phone
Priya Sharma,25,A+,9876543210
Rahul Verma,32,B+,9123456789
Ananya Patel,28,O+,9988776655
Vikram Singh,45,A-,9554433221
Kavita Reddy,35,AB+,9777665544
Arjun Nair,29,B+,9666554433
Sneha Gupta,22,O+,9444332211
Rohit Mehta,40,A-,9333221100
Divya Joshi,31,AB+,9222110099
Aman Khan,27,O+,9111009988
```

Now write the script:

```python
import csv

def read_patients(filename):
    """Read patients from CSV file and return a list of dicts"""
    patients = []
    with open(filename, "r") as file:
        reader = csv.DictReader(file)
        for row in reader:
            row["age"] = int(row["age"])  # Convert age to int
            patients.append(row)
    return patients

def calculate_stats(patients):
    """Calculate statistics from patient data"""
    ages = [p["age"] for p in patients]  # List comprehension!

    total = len(patients)
    average_age = sum(ages) / total
    youngest = min(ages)
    oldest = max(ages)

    # Blood group breakdown
    blood_groups = {}
    for p in patients:
        bg = p["blood_group"]
        blood_groups[bg] = blood_groups.get(bg, 0) + 1

    return {
        "total": total,
        "average_age": round(average_age, 1),  # Round to 1 decimal
        "youngest": youngest,
        "oldest": oldest,
        "blood_groups": blood_groups,
        "patients": patients
    }

def write_report(stats, filename):
    """Write the report to a text file"""
    with open(filename, "w") as f:
        f.write("=" * 40 + "\n")
        f.write("🏥 MINI AYURVENA HOSPITAL REPORT\n")
        f.write("=" * 40 + "\n\n")

        f.write(f"Total Patients: {stats['total']}\n")
        f.write(f"Average Age: {stats['average_age']}\n")
        f.write(f"Youngest Patient: {stats['youngest']} years\n")
        f.write(f"Oldest Patient: {stats['oldest']} years\n\n")

        f.write("Blood Group Breakdown:\n")
        for bg, count in stats['blood_groups'].items():
            f.write(f"  {bg}: {count} patient(s)\n")

        f.write("\n--- Patient List ---\n")
        for p in stats['patients']:
            f.write(f"  {p['name']}, {p['age']}yo, {p['blood_group']}\n")

    print(f"✅ Report written to {filename}")

# Run it
patients = read_patients("05-python/patients.csv")
stats = calculate_stats(patients)
write_report(stats, "05-python/hospital_report.txt")
```

**Success condition:** Run the script. It creates `hospital_report.txt` with all the stats. Open the file — it looks like a real report.

**Stuck? Ask freebuff:**
> "My hospital report script can't read the CSV file. Here's the error: [paste error]. My CSV file is at: [path]"

---

### 🟡 Task 5: Appointment conflict checker

**What to build:** Given existing appointments and a new request, check if the doctor is free.

**File path:** `05-python/appointment_checker.py`

```python
# Existing appointments
appointments = [
    {"patient": "Priya", "doctor_id": 1, "date": "2026-07-10", "time": "10:00"},
    {"patient": "Rahul", "doctor_id": 1, "date": "2026-07-10", "time": "11:00"},
    {"patient": "Ananya", "doctor_id": 2, "date": "2026-07-10", "time": "10:00"},
    {"patient": "Vikram", "doctor_id": 1, "date": "2026-07-11", "time": "09:00"},
]

def is_doctor_available(doctor_id, date, time):
    """Check if a doctor is free at the given date and time"""
    for appointment in appointments:
        if (appointment["doctor_id"] == doctor_id and
            appointment["date"] == date and
            appointment["time"] == time):
            return False  # Doctor is booked at this time
    return True  # Doctor is free

# Test
print(is_doctor_available(1, "2026-07-10", "10:00"))   # → False (Priya has this slot)
print(is_doctor_available(1, "2026-07-10", "14:00"))   # → True (free slot)
print(is_doctor_available(2, "2026-07-10", "10:00"))   # → False (Ananya has this)
print(is_doctor_available(3, "2026-07-10", "10:00"))   # → True (doctor 3 has no appointments)
```

**Success condition:** The function correctly returns True/False for all test cases.

---

### WEEK 3

---

### 🔴 Task 6: Hospital classes

**What to build:** Patient, Doctor, and Appointment classes.

**File path:** `05-python/hospital_classes.py`

```python
class Patient:
    def __init__(self, id, name, age, blood_group, phone):
        self.id = id
        self.name = name
        self.age = age
        self.blood_group = blood_group
        self.phone = phone

    def to_dict(self):
        """Convert to dictionary (useful for JSON)"""
        return {
            "id": self.id,
            "name": self.name,
            "age": self.age,
            "blood_group": self.blood_group,
            "phone": self.phone
        }

    def __str__(self):
        return f"Patient #{self.id}: {self.name} ({self.age}yo, {self.blood_group})"


class Doctor:
    def __init__(self, id, name, specialization, fee):
        self.id = id
        self.name = name
        self.specialization = specialization
        self.fee = fee

    def to_dict(self):
        return {
            "id": self.id,
            "name": self.name,
            "specialization": self.specialization,
            "fee": self.fee
        }

    def __str__(self):
        return f"Dr. {self.name} — {self.specialization} (₹{self.fee})"


class Appointment:
    def __init__(self, id, patient, doctor, date, time):
        self.id = id
        self.patient = patient    # A Patient object
        self.doctor = doctor      # A Doctor object
        self.date = date
        self.time = time
        self.status = "PENDING"

    def confirm(self):
        self.status = "CONFIRMED"

    def cancel(self):
        self.status = "CANCELLED"

    def __str__(self):
        return f"Appointment #{self.id}: {self.patient.name} with {self.doctor.name} on {self.date} at {self.time} [{self.status}]"


# Create instances and test
p1 = Patient(1, "Priya Sharma", 25, "A+", "9876543210")
d1 = Doctor(1, "Sharma", "Cardiologist", 500)
a1 = Appointment(1, p1, d1, "2026-07-10", "10:00")

print(p1)       # → Patient #1: Priya Sharma (25yo, A+)
print(d1)       # → Dr. Sharma — Cardiologist (₹500)
print(a1)       # → Appointment #1: Priya Sharma with Dr. Sharma on 2026-07-10 at 10:00 [PENDING]

a1.confirm()
print(a1)       # → ... [CONFIRMED]

print(p1.to_dict())
# → {"id": 1, "name": "Priya Sharma", ...}
```

**Success condition:** Classes work. Objects print nicely. `to_dict()` returns a dictionary. `confirm()` and `cancel()` change status.

**Stuck? Ask freebuff:**
> "My Appointment class's confirm method doesn't change the status. Here's my code: [paste code]"

---

### 🟡 Task 7: Fetch weather in Python

**What to do:** Use `pip install requests` and fetch the weather API — same one you used in JavaScript.

**File path:** `05-python/weather.py`

```python
import requests

def get_weather():
    API_URL = "https://api.open-meteo.com/v1/forecast?latitude=28.61&longitude=77.21&current_weather=true"

    try:
        response = requests.get(API_URL)
        data = response.json()

        temp = data["current_weather"]["temperature"]
        wind = data["current_weather"]["windspeed"]

        print(f"\n🌤️ Delhi Weather Report")
        print(f"Temperature: {temp}°C")
        print(f"Wind Speed: {wind} km/h")

    except Exception as e:
        print(f"❌ Error fetching weather: {e}")

get_weather()
```

**Success condition:** `pip install requests` works. Running the script prints the current weather for Delhi.

**Stuck? Ask freebuff:**
> "I tried pip install requests but it says 'pip is not recognized'. What should I do?"

---

### 🟢 Task 8: Patient manager with file persistence

**What to do:** Extend the patient manager to save and load patients from a JSON file. Data survives between runs.

**File path:** Update `05-python/patient_manager.py`

```python
import json
import os

DATA_FILE = "05-python/patients_data.json"
patients = []

def load_patients():
    """Load patients from JSON file"""
    global patients
    if os.path.exists(DATA_FILE):         # Check if file exists
        with open(DATA_FILE, "r") as f:
            patients = json.load(f)        # Load data from file

def save_patients():
    """Save patients to JSON file"""
    with open(DATA_FILE, "w") as f:
        json.dump(patients, f, indent=2)   # Save with pretty formatting

# Add save_patients() call after every operation that modifies the list
# E.g., after add_patient() and delete_patient()

# Call load_patients() at the start of the script
load_patients()
```

**Success condition:** Add patients, exit the program, run it again — patients are still there. Delete a patient, exit, run again — that patient is gone.

---

## ⚠️ COMMON ERRORS & HOW TO FIX THEM

**Error 1: "IndentationError: unexpected indent"**
```
IndentationError: unexpected indent
```
**Fix:** Python uses spaces to define blocks (unlike JavaScript's curly braces). You mixed tabs and spaces, or used inconsistent indentation. Make sure ALL indentation is consistent — use 4 spaces everywhere. In VS Code, set "Editor: Render Whitespace" to see invisible spaces.

**Error 2: "NameError: name 'x' is not defined"**
```
NameError: name 'patients' is not defined
```
**Fix:** You're using a variable before it's created, or it was defined in a different scope. Check: did you define `patients` inside a function but try to use it outside? Variables defined inside functions are local to that function.

**Error 3: "ModuleNotFoundError: No module named 'requests'"**
```
ModuleNotFoundError: No module named 'requests'
```
**Fix:** You tried to `import requests` but didn't install it first. Run `pip install requests`. If that doesn't work, try `python -m pip install requests`.

**Error 4: "KeyError: 'name'"**
```
KeyError: 'name'
```
**Fix:** You tried to access a dictionary key that doesn't exist. Use `.get()` instead: `patient.get("name")` returns `None` instead of crashing. Or check with `if "name" in patient:` first.

**Error 5: CSV file not found**
```
FileNotFoundError: [Errno 2] No such file or directory: 'patients.csv'
```
**Fix:** Python looks for the file relative to where you're RUNNING the script, not where the script file is. Either use the full path (`05-python/patients.csv`) or `cd` into the `05-python/` directory before running.

---

## 🏥 THE PROJECT — Mini Ayurvena Gets Data Processing

By the end of Phase 5:

```
05-python/
├── patient_manager.py
├── calculator.py
├── blood_group_counter.py
├── patients.csv
├── hospital_report.py
├── hospital_report.txt
├── appointment_checker.py
├── hospital_classes.py
├── weather.py
└── patients_data.json (created when you run patient_manager with persistence)
```

**What Python has shown you:**
- A second language. Same concepts, different syntax.
- How to process data from CSV files
- How to write reports
- How to install and use packages
- How to save/load data from files

You now speak TWO programming languages. That's a real developer skill.

---

## 📚 WANT TO GO DEEPER?

- **Python.org Tutorial:** `https://docs.python.org/3/tutorial/` — Official Python tutorial. Start with "Using Python as a Calculator."
- **Automate the Boring Stuff:** `https://automatetheboringstuff.com/` — Free book. Practical Python for real tasks.
- **Real Python:** `https://realpython.com/` — Tutorials for every level.

---

## ✅ BEFORE YOU MOVE ON

- [ ] How do you define a function in Python? (`def function_name():`)
- [ ] What's the difference between a list and a dictionary? (List = ordered items by index, dict = key-value pairs)
- [ ] What does `self` mean in a Python class? (Refers to the current object/instance)
- [ ] What does `__init__` do? (Constructor — runs when creating a new object)
- [ ] What does `with open("file.txt", "r") as f:` do? (Opens a file for reading, auto-closes when done)
- [ ] What does `pip install requests` do? (Installs the requests package from PyPI)
- [ ] What does `json.load()` do? (Reads JSON from a file into Python)
- [ ] What does `json.dump(data, f)` do? (Writes Python data as JSON to a file)
- [ ] What's the difference between `=` and `==` in Python? (= assigns, == compares)
- [ ] What's a list comprehension? (Concise way to create/filter lists: `[x for x in list if condition]`)

If you got all 10 — you're ready for Phase 6.

---

## 📤 HOW TO SUBMIT

```bash
git add .
git commit -m "phase 5 complete: python scripts and data processing"
git push origin manasa
```

Then send the GitHub link to **Shivaganesh**.

---

## 👀 NEXT PHASE TEASER

**Phase 6: React + Next.js.** This is where you go from "person who writes code" to "person who builds real apps." You're going to rebuild everything you've built so far — but this time as a proper React application with components, state, and routing. When you're done, Mini Ayurvena will be a real single-page app.

Go to `06-REACT-NEXTJS.md` when you're ready.
