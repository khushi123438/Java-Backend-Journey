Student Management CRUD Project

This is a practical implementation of the coding concepts from Lectures 11–13, with the request-processing architecture from Lectures 14–15 explained alongside it.

**Stack:** Java 21, Spring Boot, Spring Web, Spring Data JPA, Hibernate, MySQL, Maven.

> Note: The screenshot of the GitHub repository shows a `Spring-Boot` folder but does not show the files inside it. So this file is a complete reference implementation to compare with your existing folder; it is not a verified list of files missing from your repository.

---

## 1. Project structure

```text
student-management/
├── pom.xml
└── src/
    └── main/
        ├── java/
        │   └── com/example/student/
        │       ├── StudentApplication.java
        │       ├── controller/
        │       │   └── StudentController.java
        │       ├── entity/
        │       │   └── Student.java
        │       ├── repository/
        │       │   └── StudentRepository.java
        │       └── service/
        │           └── StudentService.java
        └── resources/
            └── application.properties
```

## 2. `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>student-management</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.0</version>
        <relativePath/>
    </parent>

    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <scope>runtime</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

## 3. Create the MySQL database

Run this in MySQL:

```sql
CREATE DATABASE student_db;
```

## 4. `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_db
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

server.port=8080
```

Replace `YOUR_MYSQL_PASSWORD` with your local MySQL password.

## 5. Main class — `StudentApplication.java`

```java
package com.example.student;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class StudentApplication {

    public static void main(String[] args) {
        SpringApplication.run(StudentApplication.class, args);
    }
}
```

## 6. Entity — `Student.java`

An entity is a Java class mapped to a database table.

```java
package com.example.student.entity;

import jakarta.persistence.*;

@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String email;
    private int age;

    @Column(name = "is_deleted", nullable = false)
    private boolean deleted = false;

    public Student() {
    }

    public Student(String name, String email, int age) {
        this.name = name;
        this.email = email;
        this.age = age;
        this.deleted = false;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getEmail() {
        return email;
    }

    public int getAge() {
        return age;
    }

    public boolean isDeleted() {
        return deleted;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public void setAge(int age) {
        this.age = age;
    }

    public void setDeleted(boolean deleted) {
        this.deleted = deleted;
    }
}
```

### Important annotations

| Annotation | Purpose |
|---|---|
| `@Entity` | Marks the class as a JPA entity |
| `@Table` | Specifies the database table |
| `@Id` | Marks the primary key |
| `@GeneratedValue` | Configures ID generation |
| `@Column` | Configures a database column |

## 7. Repository — `StudentRepository.java`

`JpaRepository` provides common database operations without requiring us to write their implementations.

```java
package com.example.student.repository;

import com.example.student.entity.Student;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;
import java.util.Optional;

public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByDeletedFalse();

    Optional<Student> findByIdAndDeletedFalse(Long id);
}
```

Useful inherited methods:

| Method | Purpose |
|---|---|
| `save(student)` | Insert or update |
| `findAll()` | Fetch all records |
| `findById(id)` | Find a record by ID |
| `deleteById(id)` | Permanently delete a record |
| `existsById(id)` | Check whether an ID exists |

The two methods declared in this interface are Spring Data JPA derived query methods. Spring derives their queries from the entity property names.

## 8. Service — `StudentService.java`

The service layer contains application/business logic and calls the repository.

```java
package com.example.student.service;

import com.example.student.entity.Student;
import com.example.student.repository.StudentRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
public class StudentService {

    private final StudentRepository studentRepository;

    public StudentService(StudentRepository studentRepository) {
        this.studentRepository = studentRepository;
    }

    public Student addStudent(Student student) {
        student.setDeleted(false);
        return studentRepository.save(student);
    }

    public List<Student> getAllStudents() {
        return studentRepository.findByDeletedFalse();
    }

    public Student getStudentById(Long id) {
        return studentRepository.findByIdAndDeletedFalse(id)
                .orElseThrow(() ->
                        new RuntimeException("Student not found with id: " + id));
    }

    @Transactional
    public Student updateStudent(Long id, Student updatedStudent) {
        Student existingStudent = getStudentById(id);

        existingStudent.setName(updatedStudent.getName());
        existingStudent.setEmail(updatedStudent.getEmail());
        existingStudent.setAge(updatedStudent.getAge());

        return studentRepository.save(existingStudent);
    }

    @Transactional
    public void softDeleteStudent(Long id) {
        Student student = getStudentById(id);
        student.setDeleted(true);
        studentRepository.save(student);
    }
}
```

**Soft Delete:** Instead of physically removing a row, we set `deleted = true`. The normal read methods filter out deleted records.

## 9. Controller — `StudentController.java`

The controller exposes HTTP endpoints and delegates work to the service.

```java
package com.example.student.controller;

import com.example.student.entity.Student;
import com.example.student.service.StudentService;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/students")
public class StudentController {

    private final StudentService studentService;

    public StudentController(StudentService studentService) {
        this.studentService = studentService;
    }

    @PostMapping
    public Student addStudent(@RequestBody Student student) {
        return studentService.addStudent(student);
    }

    @GetMapping
    public List<Student> getAllStudents() {
        return studentService.getAllStudents();
    }

    @GetMapping("/{id}")
    public Student getStudentById(@PathVariable Long id) {
        return studentService.getStudentById(id);
    }

    @PutMapping("/{id}")
    public Student updateStudent(
            @PathVariable Long id,
            @RequestBody Student student) {
        return studentService.updateStudent(id, student);
    }

    @DeleteMapping("/{id}")
    public String deleteStudent(@PathVariable Long id) {
        studentService.softDeleteStudent(id);
        return "Student soft-deleted successfully";
    }
}
```

## 10. Run the application

From the project root:

```bash
mvn spring-boot:run
```

The application starts at:

```text
http://localhost:8080
```

## 11. Test the API in Postman

Base URL: `http://localhost:8080/students`

### Add a student

**POST** `/students`

Body → raw → JSON:

```json
{
  "name": "Khushi",
  "email": "khushi@example.com",
  "age": 21
}
```

### Get all active students

**GET** `/students`

### Get one student

**GET** `/students/1`

### Update a student

**PUT** `/students/1`

Body:

```json
{
  "name": "Khushi Pandey",
  "email": "khushi.pandey@example.com",
  "age": 22
}
```

### Soft-delete a student

**DELETE** `/students/1`

The row remains in MySQL, but its `is_deleted` column becomes `true`. The normal GET methods do not return it.

---

# Lecture 14–15: Architecture Notes

These lectures explain what happens behind the code above. They do not require separate classes in this REST project.

## 12. Servlet and Tomcat (Lecture 14)

- A Servlet is a Java server-side component that handles HTTP requests and responses.
- Tomcat is a Servlet Container that manages servlet execution.
- `HttpServletRequest` provides access to request information.
- `HttpServletResponse` is used to construct the response.
- Servlet lifecycle methods include `init()`, `service()` and `destroy()`. `HttpServlet` dispatches requests to methods such as `doGet()` and `doPost()`.
- Spring Boot commonly runs with embedded Tomcat.
- A JAR can run with its embedded server; a WAR can be deployed to a compatible external servlet container.

Modern Tomcat 10+ uses `jakarta.servlet.*`. Older Tomcat 9 applications use `javax.servlet.*`.

## 13. Spring MVC request flow (Lecture 15)

For a request such as `GET /students/1`:

```text
Client / Postman
       |
       v
Tomcat (Servlet Container)
       |
       v
DispatcherServlet
       |
       v
HandlerMapping
       |
       v
HandlerAdapter
       |
       v
StudentController
       |
       v
StudentService
       |
       v
StudentRepository
       |
       v
MySQL Database
```

The response travels back to the client.

### Important components

| Component | Responsibility |
|---|---|
| DispatcherServlet | Front Controller; coordinates request processing |
| HandlerMapping | Finds the matching controller handler |
| HandlerAdapter | Invokes the selected handler |
| Argument resolvers | Resolve controller method parameters |
| HttpMessageConverter | Reads/writes HTTP request and response bodies |
| Jackson | Common JSON serialization/deserialization library |
| ViewResolver | Resolves logical view names to actual views, such as JSP |

### Request parameter annotations

```java
@GetMapping("/search")
public String search(@RequestParam String name) {
    return name;
}
```

`@RequestParam` reads query parameters such as `/students/search?name=Khushi`.

```java
@GetMapping("/{id}")
public Student get(@PathVariable Long id) {
    return studentService.getStudentById(id);
}
```

`@PathVariable` reads values from the URL path.

```java
@PostMapping
public Student add(@RequestBody Student student) {
    return studentService.addStudent(student);
}
```

`@RequestBody` reads the HTTP request body and converts JSON into a Java object.

### `@Controller` vs `@RestController`

- `@Controller` is commonly used when returning a view name.
- `@RestController` is commonly used for REST APIs and writes returned objects to the response body.
- `@RestController` combines `@Controller` and `@ResponseBody`.

### JSP and ViewResolver

In a traditional MVC application, a controller may return a logical view name:

```java
@Controller
public class HomeController {

    @GetMapping("/home")
    public String home() {
        return "home";
    }
}
```

A ViewResolver can map `home` to a JSP such as `/WEB-INF/views/home.jsp`. JSP renders HTML for the browser.

This JSP flow is separate from the JSON response flow used by the Student REST API above.

---

## 14. Lecture coverage checklist

- [x] Lecture 11: CRUD application structure and API architecture
- [x] Lecture 12: MySQL, JPA entity and Spring Data repository methods
- [x] Lecture 13: Soft Delete and custom derived query methods
- [x] Lecture 14: Servlet, Tomcat, lifecycle, JAR/WAR and embedded server concepts
- [x] Lecture 15: DispatcherServlet, HandlerMapping, HandlerAdapter, request mapping and JSP/ViewResolver concepts
- [ ] Lecture 16: DTOs and validation — intentionally not included

## 15. Important learning notes

1. This is a learning project, not a production-ready API.
2. It intentionally does not include DTOs, validation, centralized exception handling, authentication or authorization; those are later topics.
3. For a real application, use a proper exception such as a custom `StudentNotFoundException` and return suitable HTTP status codes instead of exposing generic runtime errors.
4. Keep database credentials out of public repositories. Use environment variables or a local, untracked configuration file.
5. Do not use `deleteById()` for the soft-delete endpoint; it physically deletes the row.
