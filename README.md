# Library Management System

A Java-based Library Management System developed using JDBC and Oracle Database.
This project helps manage books, librarians, and issued books efficiently.

---

## Features

* Add new books
* View available books
* Delete books
* Issue books to students
* Return issued books
* Manage librarian records
* Librarian authentication/login
* Oracle Database connectivity using JDBC

---

## Technologies Used

* Java
* JDBC
* Oracle Database
* SQL
* NetBeans / Eclipse IDE

---

## Project Structure

```bash
src/
│
├── beans/
│   ├── BookBean.java
│   ├── IssueBookBean.java
│   └── LibrarianBean.java
│
├── dao/
│   ├── BookDao.java
│   ├── LibrarianDao.java
│   └── DB.java
```

---

## Database Tables

### e_book

Stores book details.

### e_issuebook

Stores issued book records.

### e_librarian

Stores librarian information.

---

## Setup Instructions

1. Clone the repository

```bash
git clone <repository-url>
```

2. Open the project in your IDE

3. Configure Oracle Database credentials in `DB.java`

```java
String user = "your_username";
String pass = "your_password";
```

4. Add Oracle JDBC Driver to the project

5. Run the application

---

## Learning Outcomes

* JDBC connectivity
* CRUD operations
* Database management
* Java backend development
* DAO design pattern

---

## Author

Developed by Harsh Bajpai

---
