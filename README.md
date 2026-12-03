# Student Management System

## Overview

The **Student Management System** is a backend application developed using Spring Boot that provides RESTful services for handling student records and their associated courses. It allows users to perform database operations, manage student information, and maintain course details through HTTP requests.

This project was implemented as part of the Enterprise Java laboratory work, with the objective of understanding modern Java backend development, database connectivity, REST API design, and application security.

## Technologies Used

The application is built using the following technologies:

- **Java 25** – Core programming language.
- **Spring Boot 4.1.1** – Backend application framework.
- **Maven Wrapper** – Project build and dependency management.
- **Spring Web MVC** – Development of REST endpoints.
- **Spring Data JPA** – Database interaction and ORM functionality.
- **MySQL 8** – Relational database for storing records.
- **MySQL Connector/J** – Database connectivity.
- **Jakarta Validation** – Validation of incoming student data.
- **Spring Security** – Authentication and endpoint protection.
- **JUnit and MockMvc** – Testing application functionality.

## Main Functionalities

The project provides several features for managing student and course information.

### 1. Student Operations
- Register new students with automatically assigned IDs.
- Display all registered students.
- Fetch individual student details using their ID.
- Modify existing student information.
- Remove student records from the database.

### 2. Student Search and Filtering
- Find students using their complete name.
- Search records using partial name matches.
- Retrieve students through their email addresses.
- Display records in pages to handle larger datasets.
- Arrange student records alphabetically by name.

### 3. Course Management
- Create and associate courses with existing students.
- View all available courses.
- Maintain a one-to-many relationship between students and courses.
- Store student references through foreign-key constraints.

### 4. Input Validation
- Prevent submission of empty student names.
- Verify email address formats.
- Return meaningful validation messages.
- Send HTTP 400 responses when submitted information is invalid.

### 5. Authentication and Security
- Implements HTTP Basic Authentication.
- Protects API resources from unauthorized access.
- Keeps the `/hello` endpoint publicly accessible.
- Requires valid login credentials for other API endpoints.

## Project Directory Structure

The application follows a modular structure to separate different responsibilities.

| File / Directory | Description |
|---|---|
| `Student.java` | Defines the student entity |
| `Course.java` | Represents course information |
| `repository/` | Contains database repository interfaces |
| `controller/` | Handles incoming API requests |
| `HelloController.java` | Defines REST API operations |
| `GlobalExceptionHandler.java` | Manages application exceptions |
| `SecurityConfig.java` | Configures authentication rules |
| `application.properties` | Contains database and server settings |
| `src/test/` | Contains application test cases |

**Base package:** `com.example.uit067.studentmanagement`

## Installation and Configuration

Follow these steps to execute the project on a local machine.

### Step 1: Install Required Software

Make sure the following are installed:

- JDK 25
- MySQL Server 8
- IntelliJ IDEA or another Java IDE
- Maven Wrapper (already included in the project)

### Step 2: Create the Database

Open MySQL Workbench or the MySQL command line and execute:

```sql
CREATE DATABASE IF NOT EXISTS studentdb;
```

### Step 3: Configure Database Credentials

Inside `src/main/resources/`, create a file named `application-local.properties`.

Add your own credentials:

```properties
spring.datasource.password=YOUR_MYSQL_PASSWORD
spring.security.user.password=YOUR_LOCAL_API_PASSWORD
```

The default project configuration uses:

- Database: `studentdb`
- Database username: `root`
- Database host: `localhost`
- Database port: `3306`
- API username: `admin`
- Application port: `8081`

Keep your passwords private and use credentials unique to this application.

### Step 4: Start the Application

Open the terminal in the main project directory and execute:

```powershell
.\mvnw.cmd spring-boot:run
```

Alternatively, import the project through its `pom.xml` file into IntelliJ IDEA and run `StudentManagementApplication`.

Once the application starts successfully, Spring Boot establishes the database connection and Hibernate creates or updates the required tables.

### Step 5: Verify the Application

Open the following URL in your browser:

`http://localhost:8081/hello`

A successful response confirms that the server is running.

## REST API Reference

The following endpoints are available in the application:

| HTTP Method | API Endpoint | Description |
|---|---|---|
| GET | `/hello` | Returns a welcome message |
| GET | `/student` | Returns a sample student object |
| GET | `/students` | Displays all students |
| POST | `/students` | Adds a new student |
| GET | `/students/{id}` | Retrieves student information |
| PUT | `/students/{id}` | Updates student details |
| DELETE | `/students/{id}` | Deletes a student |
| GET | `/students/search/name/{name}` | Searches by exact name |
| GET | `/students/search/name/contains/{keyword}` | Searches by partial name |
| GET | `/students/search/email/{email}` | Finds a student by email |
| GET | `/students/page?page=0&size=2` | Retrieves paginated records |
| GET | `/students/sort/name` | Sorts students alphabetically |
| GET | `/courses` | Displays all courses |
| POST | `/students/{studentId}/courses` | Assigns a course to a student |

**Note:** The `/student` endpoint returns a predefined sample object. It does not retrieve information from MySQL.

## Testing API Requests

The application can be tested using Postman or Windows PowerShell.

For example, to check the public endpoint:

```powershell
Invoke-RestMethod 'http://localhost:8081/hello'
```

To authenticate and create a student:

```powershell
$credential = Get-Credential -UserName admin

$student = @{
    name = 'Karan Verma'
    email = 'karan@example.com'
} | ConvertTo-Json

$created = Invoke-RestMethod `
    -Uri 'http://localhost:8081/students' `
    -Method Post `
    -Credential $credential `
    -ContentType 'application/json' `
    -Body $student

$created
```

To retrieve the newly created student:

```powershell
Invoke-RestMethod `
    -Uri "http://localhost:8081/students/$($created.id)" `
    -Credential $credential
```

The application automatically generates a unique ID for every newly registered student.

### Sample Course Request

A course can be associated with a student using:

```json
{
    "courseName": "Enterprise Java",
    "credits": 4
}
```

Use the following endpoint:

`POST /students/{studentId}/courses`

## Error Handling

The application handles common API errors and returns appropriate HTTP status codes.

| Status Code | Meaning |
|---|---|
| 200 | Request completed successfully |
| 201 | Resource created successfully |
| 400 | Invalid input or validation failure |
| 401 | Authentication required or invalid credentials |
| 404 | Requested student does not exist |

## Running Automated Tests

To execute the test cases, ensure that MySQL is running and the local configuration is available.

Run the following command:

```powershell
.\mvnw.cmd test
```

The testing module uses Spring Boot and MockMvc to verify application behavior, including:

- Successful application context initialization.
- Availability of the public greeting endpoint.
- Validation of student information.
- Correct handling of invalid requests.
- Expected HTTP response statuses.

## Enterprise Java Laboratory Coverage

This project combines concepts practiced across multiple laboratory experiments.

| Experiment | Work Completed | Learning Objective |
|---|---|---|
| Lab 3 | Student CRUD implementation | REST API development and HTTP operations |
| Lab 4 | MySQL and JPA integration | Database connectivity and persistence |
| Lab 5 | Search, pagination, and sorting | Advanced repository queries |
| Lab 6 | Student and course mapping | Entity relationships and foreign keys |
| Lab 7 | Input validation and exception handling | Data integrity and error management |
| Lab 8 | Generated IDs and API testing | CRUD verification and automated tests |
| Lab 9 | Spring Security implementation | Authentication and access control |

## Conclusion

The Student Management System demonstrates how a Java-based backend application can be developed using the Spring Boot ecosystem. It combines RESTful web services, relational database management, object-relational mapping, validation, and authentication into a single application.

Through this project, practical experience was gained in designing backend services, organizing Java applications, handling database relationships, testing APIs, and implementing basic security mechanisms.
