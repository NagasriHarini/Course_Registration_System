# 📚 Course Registration System

A Java-based console application for managing course registrations, built with core Object-Oriented Programming principles and classic data structures.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [OOP Concepts Used](#oop-concepts-used)
- [Data Structures Used](#data-structures-used)
- [How It Works](#how-it-works)
- [Getting Started](#getting-started)
- [Default Credentials](#default-credentials)

---

## Project Overview

The Course Registration System allows students to browse, register, and drop courses, while admins can manage the course catalog. It demonstrates real-world use of OOP principles, a Binary Search Tree (BST) for fast course lookup, and a LinkedList-based waiting list for full courses.

---

## Features

- 🔐 **User Authentication** — Login with ID and password validation
- 🎓 **Student Portal** — Register/drop courses, view enrolled courses
- 🛠️ **Admin Portal** — Add/remove courses, view all courses
- 🌳 **BST Course Catalog** — Fast O(log n) course search, insert, and delete
- 📋 **Waiting List** — Automatic enrollment when a seat opens up
- ✅ **Input Validation** — Name, phone, and password format checks
- 🔍 **Guest Course Search** — Search courses without logging in

---

## Project Structure

```
one/
├── Main.java        → Entry point; menus and user flow
├── User.java        → Base class with shared user attributes and validation
├── Admin.java       → Admin role; manages the course catalog (BST)
├── Student.java     → Student role; registers/drops courses
├── Course.java      → Course entity with enrolled students and waiting list
├── BST.java         → Binary Search Tree implementation for course storage
└── course_gui.java  → (GUI extension)
```

---

## OOP Concepts Used

### 1. 🧱 Classes and Objects
Every entity in the system is modeled as a class with its own state and behavior.

| Class | Responsibility |
|---|---|
| `User` | Stores common user data (name, ID, phone, password) |
| `Admin` | Manages the course catalog |
| `Student` | Handles course registration and dropping |
| `Course` | Holds course details, enrolled students, and waiting list |
| `BST` | Data structure for storing and retrieving courses |

```java
// Example: Creating a Course object
Course course1 = new Course(101, "Introduction to Programming", 10);
```

---

### 2. 🔗 Inheritance
`Admin` and `Student` both **extend** the `User` class, inheriting common fields (`name`, `userId`, `phone`, `password`) and the `verifyPassword()` method.

```
        User  (base class)
       /    \
   Admin   Student   (derived classes)
```

```java
class Admin extends User { ... }
class Student extends User { ... }
```

This avoids code duplication — shared logic like password verification and input validation lives only in `User`.

---

### 3. 🔒 Encapsulation
Sensitive and internal data is protected using access modifiers.

- `password` in `User` is a private-like field accessed only through `verifyPassword()`, never exposed directly.
- The BST's internal `BSTNode` class is **private** inside `BST`, hiding the tree's implementation details.
- `courseCatalog` in `Admin` is `private static`, ensuring it can't be tampered with from outside.

```java
// BST hides its node structure entirely
private class BSTNode {
    Course course;
    BSTNode left, right;
}
```

---

### 4. 🎭 Polymorphism
The `login()` method returns a `User` reference, which is then **cast** to either `Admin` or `Student` at runtime using `instanceof`. The correct menu is shown based on the actual type.

```java
User user = login();
if (user instanceof Admin) adminMenu((Admin) user);
else if (user instanceof Student) studentMenu((Student) user, defaultAdmin);
```

This lets the same variable (`user`) behave differently depending on what it actually is at runtime — a classic example of **runtime polymorphism**.

---

### 5. 🧩 Abstraction
The `User` class acts as an abstract blueprint. It defines *what* a user is (name, ID, validations) without dictating *how* admins or students operate. Each subclass adds its own specialized behavior:

- `Admin` → `addCourse()`, `removeCourse()`, `viewAllCourses()`
- `Student` → `registerCourse()`, `dropCourse()`, `viewRegisteredCourses()`

---

### 6. 🏗️ Composition
`Course` objects are **composed of** two `LinkedList<Student>` collections:

```java
LinkedList<Student> students;      // enrolled students
LinkedList<Student> waitingList;   // students waiting for a seat
```

`Admin` is **composed with** a `BST` (course catalog), and `Student` is **composed with** a `List<Course>` (registered courses). Each class owns and manages its internal objects.

---

## Data Structures Used

### 🌳 Binary Search Tree (BST) — Course Catalog
Courses are stored in a BST keyed by `courseId`. This gives:

| Operation | Time Complexity |
|---|---|
| Insert course | O(log n) average |
| Search by ID | O(log n) average |
| Delete course | O(log n) average |
| Display all (in-order) | O(n) |

In-order traversal of the BST displays courses sorted by `courseId` automatically.

```java
// BST delete uses in-order successor strategy
BSTNode temp = node;
node = min(temp.right);          // find in-order successor
node.right = deleteMin(temp.right);
node.left = temp.left;
```

### 🔗 LinkedList — Student & Waiting Lists
Each `Course` uses two `LinkedList<Student>` collections:
- **`students`** — currently enrolled; O(1) add, O(n) remove
- **`waitingList`** — queue of students waiting; FIFO order, first in line gets enrolled when a seat opens

```java
// When a student drops, the next on the waiting list is auto-enrolled
public void processWaitingList() {
    if (!waitingList.isEmpty() && availableSeats() > 0) {
        Student nextStudent = waitingList.remove(0);
        addStudent(nextStudent);
    }
}
```

### 📋 ArrayList — User Registry
`Main` uses `ArrayList<Admin>` and `ArrayList<Student>` to keep track of all registered users for login lookup.

---

## How It Works

### System Flow

```
Start
  │
  ├── Guest: Search a course by ID
  │
  ├── Register as Student / Admin
  │
  └── Login
        ├── Admin Menu
        │     ├── Add Course       → BST insert
        │     ├── Remove Course    → BST delete
        │     └── View All Courses → BST in-order traversal
        │
        └── Student Menu
              ├── Register for Course
              │     ├── Seat available? → Enroll directly
              │     └── Full?          → Add to waiting list
              ├── Drop Course       → Remove + trigger waiting list
              └── View Registered Courses
```

### Course Registration Logic

1. Student requests to register for a course by ID.
2. Admin's BST is searched for the course — O(log n).
3. If seats are available → student is added to `course.students` and `student.registeredCourses`.
4. If the course is full → student is added to `course.waitingList`.
5. When any student drops a course → `processWaitingList()` auto-enrolls the next waiting student.

### Validation Rules (in `User.java`)

| Field | Rules |
|---|---|
| Name | Letters and spaces only, max 20 characters |
| Phone | Exactly 10 digits, cannot start with 0 |
| Password | Min 8 chars, must include uppercase, digit, and special character |

---

## Getting Started

### Prerequisites
- Java JDK 8 or above
- Any Java IDE (IntelliJ, Eclipse, VS Code) or terminal

### Run the Project

```bash
# Compile all files
javac one/*.java

# Run the application
java one.Main
```

---

## Default Credentials

A default admin and student are pre-loaded on startup:

| Role | User ID | Password |
|---|---|---|
| Admin | `admin001` | `Admin@123` |
| Student | `student1` | `Student@123` |

### Pre-loaded Courses

| Course ID | Course Name | Seats |
|---|---|---|
| 101 | Introduction to Programming | 10 |
| 102 | Calculus | 10 |
| 103 | Basic Linear Algebra | 10 |
| 201 | Computational Physics | 10 |
| 202 | Quantum Physics | 10 |
| 301 | Introduction to C Language | 10 |
| 302 | Data Structures and Algorithms | 10 |
| 303 | System Design | 10 |
| 401 | Foundations of Indian Heritage | 10 |
| 402 | Glimpse of Glorious India | 10 |

---

## 👨‍💻 Author

Built as a Java OOP project demonstrating real-world application of inheritance, encapsulation, polymorphism, abstraction, and classic data structures.