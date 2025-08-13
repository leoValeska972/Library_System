# Library Management System – JavaFX & MySQL Project

This repository contains my learning project from the [**Amazon Junior Software Developer**](https://www.coursera.org/programs/eightfold-pliic/professional-certificates/amazon-junior-software-developer) certification courses on Coursera. This project demonstrates my ability to combine database management, graphical user interface design, and CRUD operations to create a fully functional book management system.

---

## Course

This project is based on the following Coursera course:

- [**Database Management with Java and SQL**](https://www.coursera.org/learn/database-management-with-java-and-sql/)

---

## Project Overview

This project involves developing a **Library Management System** that allows library administrators to efficiently handle large collections of books. It includes:

- Reading and writing book data from a **MySQL database**
- Implementing **CRUD operations** (Create, Read, Update, Delete) through a JavaFX interface
- Searching and sorting records based on user criteria
- Ensuring **data integrity** across books, borrowers, and loan records
- Providing a **user-friendly GUI** for smooth library operations

---

## Key Features

- **Data Retrieval:** Display books in a JavaFX TableView with live updates.
- **Data Insertion:** Add new book records to the MySQL database.
- **Search Function:** Find books by title or keyword.
- **Data Updating:** Modify and save changes to book details.
- **Data Deletion:** Remove book entries while keeping the database consistent.
- **Sorting:** Sort book lists by title, author, or other attributes.
- **User-Friendly Interface:** All operations accessible through an intuitive JavaFX GUI.

---

## What I Learned

- How to **set up and connect** a MySQL database to a Java application using JDBC
- Designing a **JavaFX interface** for displaying and interacting with database records
- Writing **SQL queries** for insertion, updating, searching, sorting, and deletion
- Handling **user input validation** and preventing errors in database operations
- Maintaining **consistent and accurate data** in relational databases

---

## Notes

- Run the SQL script located at: `\resources\database\query_to_run.sql` to create the database and required tables.
- Before running, update the **username** and **password** in the `LibraryUI` class to match your MySQL setup.
- IDE-specific files (`.iml`, `.idea`) and build outputs are excluded from version control.

to create the database and required tables.

- Before running, update the **username** and **password** in the `LibraryUI` class to match your MySQL setup.
- IDE-specific files (`.iml`, `.idea`) and build outputs are excluded from version control.

---

## Usage

1. **Set up the database**
- Run `\resources\database\query_to_run.sql` in your MySQL environment.
2. **Configure database connection**
- In `LibraryUI.java`, replace the `username` and `password` with your own MySQL credentials.
3. **Run the program**
- Open the project in your preferred Java IDE.
- Execute the `LibraryUI` main class to launch the application.
