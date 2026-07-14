# Spring Employee Management System

A simple Employee Management System developed using **Spring Boot**, **Spring MVC**, **Spring Data JPA**, **MySQL**, and **Thymeleaf**. This application allows users to perform CRUD (Create, Read, Update, Delete) operations on employee records.

---

## 🚀 Features

- Add a new employee
- View all employees
- Update employee details
- Delete employee records
- Responsive user interface using Thymeleaf
- MySQL database integration
- Spring Data JPA for database operations

---

## 🛠️ Technologies Used

- Java 17
- Spring Boot
- Spring MVC
- Spring Data JPA
- Hibernate
- MySQL
- Thymeleaf
- Maven
- Eclipse IDE

---

## 📁 Project Structure

```
employee-spring
│── src
│   ├── main
│   │   ├── java
│   │   │   └── com.example.demo
│   │   │       ├── controller
│   │   │       ├── entity
│   │   │       ├── repository
│   │   │       ├── service
│   │   │       └── EmployeeSpringApplication.java
│   │   ├── resources
│   │   │   ├── templates
│   │   │   ├── static
│   │   │   └── application.properties
│── pom.xml
```

---

## ⚙️ Prerequisites

Before running the project, ensure you have:

- Java 17 or later
- Maven
- MySQL Server
- Eclipse IDE / IntelliJ IDEA
- Git

---

## 🗄️ Database Configuration

Create a MySQL database.

```sql
CREATE DATABASE employee_db;
```

Update `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/employee_db
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

server.port=8080
```

---

## ▶️ Running the Application

Clone the repository:

```bash
git clone https://github.com/Ragunath-1506/Spring_Employee.git
```

Go to the project directory:

```bash
cd Spring_Employee
```

Run using Maven:

```bash
mvn spring-boot:run
```

Or run the main class:

```
EmployeeSpringApplication.java
```

Open your browser:

```
http://localhost:8080/
```

---

## 📷 Application Modules

- Employee List
- Add Employee
- Edit Employee
- Delete Employee

---

## 📚 CRUD Operations

| Operation | Description |
|-----------|-------------|
| Create | Add a new employee |
| Read | Display all employees |
| Update | Modify employee details |
| Delete | Remove employee from database |

---

## 👨‍💻 Author

**Ragunath M**

- GitHub: https://github.com/Ragunath-1506
- Email: ragunathmuthukaruppan@gmail.com

---

## ⭐ Future Enhancements

- Employee Search
- Pagination
- Authentication & Authorization
- REST API
- Docker Deployment
- Unit Testing
- Cloud Deployment

---

## 📄 License

This project is developed for learning and educational purposes.
