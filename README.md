# University ERP System

## Overview

A lightweight University ERP (Enterprise Resource Planning) system developed as a desktop application using Java Swing and the H2 database. The system supports role-based access control for Administrators, Instructors, and Students while providing core academic management functionalities such as course management, enrollment, grading, and timetable management.

The application follows a layered architecture with clear separation between Domain, DAO, Service, and UI layers, ensuring maintainability and scalability.

---

## Features

### Administrator Module

* Role-based authentication
* Create and manage users
* Create courses and sections
* Assign instructors to sections
* View user records
* Toggle system maintenance mode

### Student Module

* Browse available course catalog
* Register for course sections
* Drop enrolled sections
* View academic timetable
* Access grades and performance records
* Registration restrictions during maintenance mode

### Instructor Module

* View assigned sections
* Manage enrollments
* Record assessment scores
* View student grades
* Update grading components such as quizzes, midterms, and finals

---

## Technology Stack

| Component      | Technology                  |
| -------------- | --------------------------- |
| Language       | Java 24                     |
| User Interface | Java Swing                  |
| Database       | H2 Database (File Mode)     |
| Data Access    | JDBC                        |
| Security       | SHA-256 Password Hashing    |
| Architecture   | Domain → DAO → Service → UI |

---

## System Architecture

The project follows a layered architecture:

### Domain Layer

Represents core entities:

* UserAuth
* Student
* Instructor
* Course
* Section
* Enrollment
* Grade
* Settings

### DAO Layer

Handles database interactions through JDBC:

* AuthDaoJdbc
* CourseDaoJdbc
* SectionDaoJdbc
* EnrollmentDaoJdbc
* GradeDaoJdbc
* SettingsDaoJdbc

### Service Layer

Contains business logic:

* AuthService
* AdminService
* StudentService
* InstructorService

### UI Layer

Provides role-specific interfaces:

* LoginFrame
* AdminDashboard
* StudentDashboard
* InstructorDashboard

---

## Database Design

The application uses an H2 relational database containing:

* auth_users
* students
* instructors
* courses
* sections
* enrollments
* grades
* settings

The database is automatically initialized on first launch using schema.sql and seeded with sample users, courses, sections, and enrollments.

---

## Security Features

* Passwords are never stored in plain text
* SHA-256 hashing with Base64 encoding
* Role-based access control
* Authentication through secure password verification
* Validation checks for:

  * Duplicate enrollment
  * Section capacity limits
  * Maintenance mode restrictions
  * Invalid user operations

---

## Project Highlights

* Implemented complete role-based access control
* Built using pure Java without external frameworks
* JDBC-based database operations
* Automated database initialization and seeding
* Modular architecture following software engineering principles
* Secure password storage and authentication

---

## Future Enhancements

* Attendance Management System
* Analytics and Reporting Dashboard
* Notification System
* Enhanced UI/UX Design
* Role-based Permission Management
* Cloud Database Deployment

---

## Team Members

* Aadi Singh
* Faizan Chaudhary

---

## How to Run

### Compile

```bash
javac -d out $(find src/main/java -name "*.java")
```

### Run

```bash
java -cp out:$(find ~/.m2/repository/com/h2database/h2 -name "*.jar") edu.univ.erp.AppMain
```

---

## Project Objective

The goal of this project was to design and implement a secure, role-based University ERP system that streamlines academic administration, student enrollment, instructor grading, and overall university workflow management through a structured and scalable software architecture.
