# Student Management System

A RESTful Student Management System built with **Java 21**, **Spring Boot**, **Spring Data JPA**, **Spring Security**, and **MySQL**. The application provides APIs to create, view, search, update, and delete students, as well as manage courses associated with students.

## Features

- Create and retrieve student records
- Retrieve a student by ID
- Search students by exact name, partial name, or email
- Retrieve students using pagination
- Retrieve students sorted by name
- Update and delete student records
- View all courses
- Add a course to a student
- Validate student names and email addresses
- Handle request validation errors
- Protect API endpoints with HTTP Basic authentication

## Technology Stack

- Java 21
- Spring Boot 4.1.1
- Spring Web MVC
- Spring Data JPA / Hibernate
- MySQL
- Spring Security
- Jakarta Bean Validation
- Maven

## Project Structure

```text
student-management/
├── src/
│   ├── main/
│   │   ├── java/com/example/ucs067/studentmanagement/
│   │   │   ├── config/          # Security configuration
│   │   │   ├── controller/      # REST API endpoints
│   │   │   ├── exception/       # Global validation exception handler
│   │   │   ├── repository/      # JPA repositories
│   │   │   ├── Course.java      # Course entity
│   │   │   ├── Student.java     # Student entity
│   │   │   └── StudentManagementApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── pom.xml
├── mvnw
└── mvnw.cmd
```

## Prerequisites

Make sure you have the following installed:

- JDK 21
- MySQL Server
- Git (optional, for cloning the repository)
- IntelliJ IDEA or another Java IDE (optional)

## Database Setup

1. Start your MySQL server.
2. Create the database:

```sql
CREATE DATABASE studentdb;
```

3. Open `src/main/resources/application.properties`.
4. Configure the database connection with your own MySQL username and password. For example:

```properties
spring.application.name=student-management
server.port=8081

spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.security.user.name=admin
spring.security.user.password=CHANGE_THIS_PASSWORD
```

Do not commit real database passwords or production credentials to GitHub. Use environment variables or a separate local configuration for secrets.

## Run the Application

### Using Maven Wrapper

On macOS/Linux:

```bash
./mvnw spring-boot:run
```

On Windows:

```bat
mvnw.cmd spring-boot:run
```

### Using Maven

```bash
mvn spring-boot:run
```

The application runs at:

```text
http://localhost:8081
```

The public health-style greeting endpoint is:

```text
GET http://localhost:8081/hello
```

It returns:

```text
Hello, Spring Boot!
```

## API Endpoints

All endpoints below use the base URL `http://localhost:8081`.

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| GET | `/hello` | Returns a greeting | Not required |
| GET | `/student` | Returns a sample student | Required |
| GET | `/students` | Gets all students | Required |
| POST | `/students` | Creates a student | Required |
| GET | `/students/{id}` | Gets a student by ID | Required |
| PUT | `/students/{id}` | Updates a student | Required |
| DELETE | `/students/{id}` | Deletes a student | Required |
| GET | `/students/search/name/{name}` | Searches by exact name | Required |
| GET | `/students/search/name/contains/{keyword}` | Searches names containing a keyword | Required |
| GET | `/students/search/email/{email}` | Searches by email | Required |
| GET | `/students/page` | Gets a paginated list of students | Required |
| GET | `/students/sort/name` | Gets students sorted by name | Required |
| GET | `/courses` | Gets all courses | Required |
| POST | `/students/{studentId}/courses` | Adds a course to a student | Required |

### Pagination

Spring Data's `Pageable` parameters can be supplied as query parameters. For example:

```text
GET /students/page?page=0&size=5&sort=name,asc
```

### Example Requests

The following examples use the configured HTTP Basic credentials. Replace the example password with the password configured in your local application.

**Create a student**

```bash
curl -u admin:YOUR_PASSWORD   -X POST http://localhost:8081/students   -H "Content-Type: application/json"   -d '{"name":"Rahul","email":"rahul@example.com"}'
```

**Get all students**

```bash
curl -u admin:YOUR_PASSWORD http://localhost:8081/students
```

**Get a student by ID**

```bash
curl -u admin:YOUR_PASSWORD http://localhost:8081/students/1
```

**Update a student**

```bash
curl -u admin:YOUR_PASSWORD   -X PUT http://localhost:8081/students/1   -H "Content-Type: application/json"   -d '{"name":"Rahul Kumar","email":"rahulkumar@example.com"}'
```

**Delete a student**

```bash
curl -u admin:YOUR_PASSWORD   -X DELETE http://localhost:8081/students/1
```

**Add a course to a student**

```bash
curl -u admin:YOUR_PASSWORD   -X POST http://localhost:8081/students/1/courses   -H "Content-Type: application/json"   -d '{"courseName":"Java Programming","credits":4}'
```

## Data Model

### Student

A student has:

- `id` — auto-generated identifier
- `name` — required, non-blank name
- `email` — required, non-blank, valid email address
- `courses` — courses associated with the student

### Course

A course has:

- `id` — auto-generated identifier
- `courseName` — course name
- `credits` — number of credits
- `student` — the student associated with the course

A student can have multiple courses. The student-course relationship is mapped as a one-to-many relationship, with each course belonging to a student.

## Validation and Error Handling

Student creation and update requests validate that:

- The name is not blank.
- The email is not blank.
- The email has a valid email format.

Validation failures are handled by the global exception handler and return HTTP `400 Bad Request` with a JSON object containing the relevant field errors. Requests for student IDs that do not exist return HTTP `404 Not Found`.

## Security

The application uses Spring Security with HTTP Basic authentication. Only `GET /hello` is configured as publicly accessible; other requests require authentication.

The credentials shown in the local properties file are development defaults. Change them before sharing or deploying the application. For production, use HTTPS and securely managed credentials.

## Running Tests

Run the test suite with:

```bash
./mvnw test
```

On Windows:

```bat
mvnw.cmd test
```

## Future Improvements

Possible enhancements include adding role-based access, API documentation with Swagger/OpenAPI, frontend integration, more comprehensive tests, and deployment configuration.

## Author

**K. Gnanaprakash**

---

*This README describes the functionality present in the project source code. Configure your own local database credentials before running the application.*
