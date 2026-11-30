# Student Management API

A RESTful backend application for managing students and their enrolled courses, built with **Spring Boot 4.1.1**, **Spring Data JPA**, **Spring Security**, **Bean Validation**, and **MySQL**.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Configuration & Database Setup](#configuration--database-setup)
- [Running the Application](#running-the-application)
- [Security & Authentication](#security--authentication)
- [Data Models](#data-models)
- [API Endpoints](#api-endpoints)
  - [General & Sample](#general--sample)
  - [Students](#students)
  - [Search, Pagination & Sorting](#search-pagination--sorting)
  - [Courses](#courses)
- [Validation & Error Handling](#validation--error-handling)
- [Example Requests (cURL)](#example-requests-curl)
- [Running Tests](#running-tests)
- [Building for Production / GraalVM Native](#building-for-production--graalvm-native)

---

## Features

- **Student CRUD Operations**: Create, retrieve, update, and delete student records persisted in MySQL.
- **Course Enrollment**: Associate multiple courses with a student via a one-to-many relationship (`CascadeType.ALL` with `orphanRemoval = true`).
- **Search, Pagination & Sorting**: Search students by exact name, partial name keyword, or email; retrieve paginated results or lists sorted by name.
- **Input Validation**: Bean Validation (`@NotBlank`, `@Email`) on student fields with structured JSON error responses via `@RestControllerAdvice`.
- **HTTP Basic Authentication**: Secures all endpoints except `GET /hello` using Spring Security.
- **GraalVM Native Support**: Configured with `native-maven-plugin` and `spring-boot-maven-plugin` for OCI container images or native executables.

---

## Tech Stack

| Component | Version / Artifact |
| :--- | :--- |
| **Language** | Java 17 |
| **Framework** | Spring Boot `4.1.1` (`spring-boot-starter-parent`) |
| **Web** | `spring-boot-starter-webmvc` |
| **Persistence** | `spring-boot-starter-data-jpa` (Hibernate) |
| **Database** | MySQL (`com.mysql:mysql-connector-j`) |
| **Validation** | `spring-boot-starter-validation` |
| **Security** | `spring-boot-starter-security` |
| **Developer Tools** | `spring-boot-devtools` (optional, runtime) |
| **Build Tool** | Apache Maven / Maven Wrapper (`mvnw`, `mvnw.cmd`) |
| **Testing** | `spring-boot-starter-webmvc-test` (JUnit 5 & MockMvc) |

---

## Project Structure

The repository root contains the nested Maven project directory `student-management/`:

```text
student-management/                        # Repository root
├── README.md
└── student-management/                    # Maven project root
    ├── HELP.md
    ├── mvnw
    ├── mvnw.cmd
    ├── pom.xml
    └── src/
        ├── main/
        │   ├── java/com/example/ucs067/studentmanagement/
        │   │   ├── StudentManagementApplication.java   # Application entry point
        │   │   ├── Student.java                        # Student JPA entity
        │   │   ├── Course.java                         # Course JPA entity
        │   │   ├── config/
        │   │   │   └── SecurityConfig.java             # Spring Security HTTP Basic config
        │   │   ├── controller/
        │   │   │   └── HelloController.java            # REST API endpoints
        │   │   ├── exception/
        │   │   │   └── GlobalExceptionHandler.java     # Validation exception handler
        │   │   └── repository/
        │   │       ├── StudentRepository.java          # Student JPA repository & queries
        │   │       └── CourseRepository.java           # Course JPA repository
        │   └── resources/
        │       └── application.properties              # Server, DB, JPA & security config
        └── test/
            └── java/com/example/ucs067/studentmanagement/
                └── StudentManagementApplicationTests.java
```

---

## Prerequisites

- **Java Development Kit (JDK) 17** or higher
- **MySQL Server** running on `localhost:3306`
- **Maven** (optional — the included Maven Wrapper `./mvnw` / `mvnw.cmd` can be used directly)

---

## Configuration & Database Setup

1. **Create the MySQL database**:

   ```sql
   CREATE DATABASE IF NOT EXISTS studentdb;
   ```

2. **Review `application.properties`** (`student-management/src/main/resources/application.properties`):

   ```properties
   spring.application.name=student-management
   server.port=8081

   spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
   spring.datasource.username=root
   spring.datasource.password=Mysql@9518
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true

   spring.security.user.name=admin
   spring.security.user.password=admin123
   ```

   Update `spring.datasource.username`, `spring.datasource.password`, and `spring.security.user.*` to match your local environment before running. Hibernate is configured with `ddl-auto=update`, so the `students` and `course` tables are created/updated automatically on startup.

---

## Running the Application

Navigate into the Maven project directory before running Maven Wrapper commands:

```bash
cd student-management
```

- **Windows (PowerShell / CMD):**

  ```powershell
  .\mvnw.cmd spring-boot:run
  ```

- **Linux / macOS:**

  ```bash
  ./mvnw spring-boot:run
  ```

The server starts on **`http://localhost:8081`**.

---

## Security & Authentication

Configured in `SecurityConfig.java`:

- **CSRF** is disabled for stateless REST API usage.
- **`GET /hello`** is publicly accessible without authentication.
- **All other endpoints** require **HTTP Basic** authentication.
- Default credentials configured in `application.properties`:
  - **Username:** `admin`
  - **Password:** `admin123`

> **Note:** Replace the default credentials and database password in `application.properties` (or override them via environment variables / external configuration) before deploying outside a local development environment.

---

## Data Models

### `Student` (`students` table)

| Field | Type | Constraints / Annotations |
| :--- | :--- | :--- |
| `id` | `Integer` | Primary key, auto-generated (`GenerationType.IDENTITY`) |
| `name` | `String` | `@NotBlank(message = "Student name is required")` |
| `email` | `String` | `@NotBlank(message = "Student email is required")`, `@Email(message = "Please provide a valid email address")` |
| `phone` | `String` | Optional |
| `website` | `String` | Optional |
| `courses` | `List<Course>` | `@OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true)`, `@JsonManagedReference` |

### `Course` (`course` table)

| Field | Type | Constraints / Annotations |
| :--- | :--- | :--- |
| `id` | `int` | Primary key, auto-generated (`GenerationType.IDENTITY`) |
| `courseName` | `String` | Course name |
| `credits` | `int` | Credit hours/value |
| `student` | `Student` | `@ManyToOne`, `@JsonBackReference` |

`@JsonManagedReference` and `@JsonBackReference` prevent infinite circular serialization between `Student` and `Course`.

---

## API Endpoints

Base URL: `http://localhost:8081`

### General & Sample

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/hello` | Public | Health/greeting check; returns `"Hello, Spring Boot!"` |
| `GET` | `/student` | Basic Auth | Returns a sample in-memory `Student` (`Rahul`, `rahul@example.com`) |

### Students

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/students` | Basic Auth | Retrieve all students |
| `POST` | `/students` | Basic Auth | Create a new student (validated with `@Valid`) |
| `GET` | `/students/{id}` | Basic Auth | Retrieve a student by `id` (`200 OK` or `404 Not Found`) |
| `PUT` | `/students/{id}` | Basic Auth | Update an existing student's `name` and `email` (`200 OK` or `404 Not Found`) |
| `DELETE` | `/students/{id}` | Basic Auth | Delete a student by `id` (`200 OK` with `"Student deleted successfully"` or `404 Not Found`) |

### Search, Pagination & Sorting

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/students/search/name/{name}` | Basic Auth | Find students matching exact `name` |
| `GET` | `/students/search/name/contains/{keyword}` | Basic Auth | Find students whose `name` contains `keyword` |
| `GET` | `/students/search/email/{email}` | Basic Auth | Find students matching exact `email` |
| `GET` | `/students/page` | Basic Auth | Paginated students (`Page<Student>`); supports `?page=0&size=10&sort=name,asc` |
| `GET` | `/students/sort/name` | Basic Auth | Retrieve all students sorted ascending by `name` |

### Courses

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/courses` | Basic Auth | Retrieve all courses |
| `POST` | `/students/{studentId}/courses` | Basic Auth | Add a course to the student with `studentId` (`200 OK` or `404 Not Found`) |

---

## Validation & Error Handling

`GlobalExceptionHandler` (`@RestControllerAdvice`) intercepts `MethodArgumentNotValidException` thrown when `@Valid` validation fails on request bodies (`POST /students` and `PUT /students/{id}`).

It returns **`400 Bad Request`** with a JSON object mapping each invalid field name to its validation message:

```json
{
  "name": "Student name is required",
  "email": "Please provide a valid email address"
}
```

---

## Example Requests (cURL)

**Public endpoint:**

```bash
curl http://localhost:8081/hello
```

**Create a student:**

```bash
curl -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Aarav Sharma",
    "email": "aarav@example.com",
    "phone": "9876543210",
    "website": "https://aarav.example.com"
  }'
```

**Get all students:**

```bash
curl -u admin:admin123 http://localhost:8081/students
```

**Get paginated and sorted students:**

```bash
curl -u admin:admin123 "http://localhost:8081/students/page?page=0&size=5&sort=name,asc"
```

**Add a course to student ID `1`:**

```bash
curl -u admin:admin123 -X POST http://localhost:8081/students/1/courses \
  -H "Content-Type: application/json" \
  -d '{
    "courseName": "Data Structures",
    "credits": 4
  }'
```

**Update a student (`name` and `email`):**

```bash
curl -u admin:admin123 -X PUT http://localhost:8081/students/1 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Aarav S.",
    "email": "aarav.s@example.com"
  }'
```

**Delete a student:**

```bash
curl -u admin:admin123 -X DELETE http://localhost:8081/students/1
```

---

## Running Tests

`StudentManagementApplicationTests` uses `@SpringBootTest` and `@AutoConfigureMockMvc` to verify:

- Spring application context loading (`contextLoads`)
- Public access to `GET /hello`
- Validation error handling on `POST /students` (`400 Bad Request` with field error JSON)
- HTTP Basic authentication enforcement on `/students` (unauthenticated `401`, wrong credentials `401`, valid credentials `200`)

Make sure MySQL is running and `studentdb` is accessible, then run from `student-management/`:

```powershell
.\mvnw.cmd test
```

*(On Linux/macOS, use `./mvnw test`.)*

---

## Building for Production / GraalVM Native

**Standard executable JAR:**

```bash
cd student-management
./mvnw clean package
java -jar target/student-management-0.0.1-SNAPSHOT.jar
```

**GraalVM Native / OCI Image** (see `student-management/HELP.md` for full details):

- Build an OCI container image (requires Docker):
  ```bash
  ./mvnw spring-boot:build-image -Pnative
  ```
- Compile a native executable (requires GraalVM 25+ with `native-image`):
  ```bash
  ./mvnw native:compile -Pnative
  ```
