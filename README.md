# Student Management REST API

A RESTful web service for managing student records and course enrollments, developed using Spring Boot,
Spring Data JPA and MySQL, and secured with Spring Security.

I developed this project as part of the Enterprise Java Lab (UCS067). The application was built
incrementally over nine laboratory experiments, with each experiment introducing a new concept of
enterprise application development. It begins with a basic REST endpoint and progresses through database
persistence, query methods, entity relationships, input validation, automated testing and authentication.

## Features

- Create, retrieve, update and delete student records
- Search students by exact name, partial name or email address
- Retrieve student records with pagination and sorting
- Associate multiple courses with a single student
- Generate primary keys automatically at the database level
- Validate incoming request data and return field-specific error messages
- Handle validation exceptions centrally through a controller advice
- Restrict access to the API using HTTP Basic authentication
- Verify application behaviour through JUnit and MockMvc tests

## Technologies Used

- Java 21
- Spring Boot 4.1.1
- Spring Web MVC
- Spring Data JPA with Hibernate
- MySQL 8
- Jakarta Bean Validation
- Spring Security
- JUnit 5 and MockMvc
- Maven (through the included Maven Wrapper)
- IntelliJ IDEA

## Project Structure

```
student-management/
├── src/
│   ├── main/
│   │   ├── java/com/example/ucs067/studentmanagement/
│   │   │   ├── StudentManagementApplication.java    # Application entry point
│   │   │   ├── Student.java                         # Student entity
│   │   │   ├── Course.java                          # Course entity
│   │   │   ├── config/
│   │   │   │   └── SecurityConfig.java              # Security configuration
│   │   │   ├── controller/
│   │   │   │   └── HelloController.java             # REST endpoints
│   │   │   ├── exception/
│   │   │   │   └── GlobalExceptionHandler.java      # Validation error handling
│   │   │   └── repository/
│   │   │       ├── StudentRepository.java           # Student data access
│   │   │       └── CourseRepository.java            # Course data access
│   │   └── resources/
│   │       └── application.properties               # Server, database and security settings
│   └── test/java/com/example/ucs067/studentmanagement/
│       └── StudentManagementApplicationTests.java   # JUnit and MockMvc tests
├── mvnw, mvnw.cmd                                   # Maven Wrapper
├── pom.xml                                          # Maven dependencies
├── LICENSE
└── README.md
```

The application follows a layered structure. `Student` and `Course` are JPA entities that map to the
`students` and `course` tables respectively. `HelloController` defines all REST endpoints and delegates
data access to `StudentRepository` and `CourseRepository`, both of which extend `JpaRepository`.
`GlobalExceptionHandler` converts validation failures into structured error responses, and
`SecurityConfig` defines the authentication rules applied to incoming requests.

The relationship between the two entities is one-to-many: a student may be enrolled in several courses,
while each course record belongs to exactly one student. The `course` table holds a `student_id` foreign
key referencing `students.id`.

## Prerequisites

Before running the application, ensure that the following are installed:

- JDK 21 or later
- MySQL Server 8.0 or later, running on `localhost:3306`
- Git

A separate Maven installation is not required, as the project includes the Maven Wrapper.

## Installation and Setup

**1. Clone the repository**

```
git clone https://github.com/yash-kumarx/student-management.git
cd student-management
```

**2. Create the database**

Log in to MySQL and create the database used by the application:

```sql
CREATE DATABASE studentdb;
```

The tables are created automatically by Hibernate when the application starts for the first time.

**3. Set the database password**

Open `src/main/resources/application.properties` and replace `YOUR_MYSQL_PASSWORD` with the root password
created during the MySQL installation:

```properties
spring.datasource.password=YOUR_MYSQL_PASSWORD
```

**4. Run the application**

On Windows:

```
mvnw.cmd spring-boot:run
```

On macOS or Linux:

```
./mvnw spring-boot:run
```

Alternatively, the application can be started by running `StudentManagementApplication` from IntelliJ
IDEA. Once started, the service is available at `http://localhost:8081`.

## Configuration

The main settings are defined in `src/main/resources/application.properties`:

```properties
spring.application.name=student-management
server.port=8081
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.security.user.name=admin
spring.security.user.password=admin123
```

The `ddl-auto=update` setting allows Hibernate to create or alter tables as required without deleting
existing data. The credentials `admin` / `admin123` are intended only for local development and should be
changed before the application is deployed to any shared environment.

## API Endpoints

The base URL for all endpoints is `http://localhost:8081`. With the exception of `/hello`, every endpoint
requires authentication.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/hello` | Returns a test message (public) |
| GET | `/students` | Retrieves all students |
| GET | `/students/{id}` | Retrieves a student by ID |
| POST | `/students` | Creates a new student |
| PUT | `/students/{id}` | Updates an existing student |
| DELETE | `/students/{id}` | Deletes a student |
| GET | `/students/page?page={page}&size={size}` | Retrieves students in pages |
| GET | `/students/sort/name` | Retrieves students sorted by name |
| GET | `/students/search/name/{name}` | Searches students by exact name |
| GET | `/students/search/name/contains/{keyword}` | Searches students by partial name |
| GET | `/students/search/email/{email}` | Searches students by email |
| GET | `/courses` | Retrieves all courses |
| POST | `/students/{studentId}/courses` | Adds a course to a student |

## Usage Examples

The following examples use cURL syntax for macOS and Linux. On Windows Command Prompt, the JSON body must
be enclosed in double quotes, with the inner quotes escaped.

**Create a student**

```
curl -u admin:admin123 -X POST http://localhost:8081/students \
     -H "Content-Type: application/json" \
     -d '{"name": "Karan Verma", "email": "karan@example.com"}'
```

Response (`200 OK`):

```json
{
  "name": "Karan Verma",
  "email": "karan@example.com",
  "courses": [],
  "id": 11
}
```

**Retrieve a student**

```
curl -u admin:admin123 http://localhost:8081/students/11
```

**Update a student**

```
curl -u admin:admin123 -X PUT http://localhost:8081/students/11 \
     -H "Content-Type: application/json" \
     -d '{"name": "Karan Sharma", "email": "karan.sharma@example.com"}'
```

**Delete a student**

```
curl -u admin:admin123 -X DELETE http://localhost:8081/students/11
```

Response: `Student deleted successfully`

**Add a course to a student**

```
curl -u admin:admin123 -X POST http://localhost:8081/students/1/courses \
     -H "Content-Type: application/json" \
     -d '{"courseName": "Enterprise Java", "credits": 4}'
```

**Retrieve students with pagination**

```
curl -u admin:admin123 "http://localhost:8081/students/page?page=0&size=2"
```

## Validation and Error Handling

Incoming student data is validated before it is saved. The `name` field must not be blank, and the
`email` field must not be blank and must be a valid email address. When a request fails validation,
`GlobalExceptionHandler` intercepts the `MethodArgumentNotValidException` and returns `400 Bad Request`
with a message for each invalid field:

```json
{
  "name": "Student name is required",
  "email": "Please provide a valid email address"
}
```

The API returns the following status codes:

| Status Code | Meaning |
|-------------|---------|
| 200 OK | The request was processed successfully |
| 400 Bad Request | The request body failed validation |
| 401 Unauthorized | Credentials were missing or incorrect |
| 404 Not Found | The requested student does not exist |

## Authentication

The API is secured using Spring Security with HTTP Basic authentication. Clients must include valid
credentials with each request, for example by using the `-u` option in cURL. The `/hello` endpoint is
intentionally left public so that protected and unprotected endpoints can be compared.

CSRF protection has been disabled, since the API is stateless and is accessed through cURL rather than
through browser sessions that rely on cookies.

## Testing

The project includes automated tests written with JUnit 5 and MockMvc. They can be run with:

```
./mvnw test
```

The test suite contains the following cases:

- `contextLoads` verifies that the application context starts successfully.
- `helloEndpointReturnsMessage` verifies that `/hello` returns `200 OK` with the expected message.
- `invalidStudentDataReturnsBadRequest` verifies that invalid student data returns `400 Bad Request`.

The third test was written in Experiment 8, before authentication was introduced, and does not send
credentials. Since Spring Security was added in Experiment 9, this request is rejected with
`401 Unauthorized` before it reaches the validation logic, and the test therefore fails. The remaining
two tests pass.

In addition to the automated tests, I verified the complete create, read, update and delete cycle
manually with cURL, including the `404` response for a deleted record, the `400` response for invalid
input, and the `401` response for missing or incorrect credentials.

## Implementation Details

**Experiment 1: Environment Setup**
I installed the JDK, IntelliJ IDEA, Maven and MySQL, and studied the fundamentals of Spring Boot,
including starter dependencies and auto-configuration.

**Experiment 2: Project Creation**
I created the Spring Boot project, configured the server to run on port 8081, and implemented the first
REST endpoints using `@RestController` and `@GetMapping`.

**Experiment 3: CRUD Operations**
I implemented the create, read, update and delete operations using `@PostMapping`, `@GetMapping`,
`@PutMapping` and `@DeleteMapping`, and used `ResponseEntity` to return appropriate status codes.

**Experiment 4: Database Integration**
I connected the application to MySQL, annotated `Student` as a JPA entity, and created
`StudentRepository` by extending `JpaRepository` to perform database operations without writing SQL.

**Experiment 5: Spring Data JPA Repository**
I implemented derived query methods such as `findByName`, `findByNameContaining` and `findByEmail`, and
added pagination using `Pageable` and sorting using `Sort`.

**Experiment 6: One-to-Many Relationship**
I created the `Course` entity and mapped its relationship with `Student` using `@OneToMany` and
`@ManyToOne`. I used `@JsonManagedReference` and `@JsonBackReference` to prevent infinite recursion
during JSON serialization.

**Experiment 7: Validation and Exception Handling**
I applied `@NotBlank` and `@Email` constraints to the student fields, enabled them with `@Valid`, and
implemented `GlobalExceptionHandler` using `@RestControllerAdvice` and `@ExceptionHandler`.

**Experiment 8: API Testing**
I configured the student ID to be generated by the database using `@GeneratedValue`, tested all
endpoints with cURL, and wrote automated tests using `@SpringBootTest` and `MockMvc`.

**Experiment 9: Basic Authentication**
I added Spring Security, configured the user credentials, and defined a `SecurityFilterChain` that keeps
`/hello` public while requiring HTTP Basic authentication for all other endpoints.

## Key Concepts and Learning Outcomes

Through this project, I gained practical experience in building a layered enterprise application with
Spring Boot. The key concepts covered include:

- The structure and configuration of a Spring Boot application
- The design of RESTful APIs and the mapping of HTTP methods to CRUD operations
- The correct use of HTTP status codes through `ResponseEntity`
- Dependency injection through constructor injection
- Object-relational mapping with JPA and Hibernate
- Derived query methods, pagination and sorting in Spring Data JPA
- One-to-many relationships between entities
- Declarative validation and centralized exception handling
- Manual API testing with cURL and automated testing with JUnit and MockMvc
- Authentication with Spring Security and HTTP Basic

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Author

Yash
GitHub: [yash-kumarx](https://github.com/yash-kumarx)
