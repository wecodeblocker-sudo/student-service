The Student Registration Microservice is a Spring Boot–based REST API designed to manage B.Tech student details such as roll number, name, email, branch, year of study, and state. The application follows a clean layered architecture where the controller handles HTTP requests, the service layer manages business logic, and the repository layer interacts with the database using Spring Data JPA. This structure ensures better code organization, maintainability, and scalability.

The microservice exposes RESTful endpoints to register students and retrieve student information either by roll number or as a complete list. Spring Boot’s auto-configuration and dependency injection simplify development, while JPA handles object–relational mapping without writing SQL queries. An H2 in-memory database is used for quick development and testing, with automatic table creation and a web console for data verification.

Overall, this project demonstrates real-world backend development practices, including REST API design, microservice concepts, and clean architecture. It can be easily extended with features like validation, exception handling, authentication, or integration with a production database such as MySQL, making it suitable for both learning and professional use.


How to Create the Project (Correct Order)

When building a Spring Boot project, files should be created in this order to maintain clarity and structure:

Model → Repository → Service → Service Implementation → Controller → Configuration

File-by-File Importance & Usage
Student.java (Model / Entity)

This file represents the student data structure and maps Java fields to database columns using JPA annotations. It defines what data is stored and ensures consistency between the application and database. Every database operation in the project is based on this entity.

StudentRepository.java (Repository Layer)

This file handles all database operations such as saving and fetching student records. By extending JpaRepository, it provides built-in CRUD functionality without writing SQL queries. It acts as a bridge between the service layer and the database.

StudentService.java (Service Interface)

This file defines the business operations of the application without implementation details. It ensures loose coupling between the controller and business logic. Using an interface makes the application easier to maintain, test, and extend.

StudentServiceImpl.java (Service Implementation)

This file contains the actual business logic defined in the service interface. It interacts with the repository layer to perform database operations. Separating implementation from interface follows industry standards and improves code flexibility.

StudentController.java (Controller Layer)

This file exposes REST APIs and handles HTTP requests and responses. It acts as the entry point of the application and communicates with the service layer. The controller should never contain business logic, only request handling.

StudentServiceApplication.java (Main Class)

This is the entry point of the Spring Boot application. It bootstraps the application and starts the embedded server. Without this file, the application cannot run.

application.properties (Configuration File)

This file stores external configuration such as server port and database details. Keeping configuration separate from code makes the application flexible and environment-independent.

Recommended File Creation Flow (One by One)

Create Student entity (decide data fields)

Create Repository (database access)

Create Service interface (define operations)

Create Service implementation (business logic)

Create Controller (REST APIs)

Configure application.properties

Test APIs using Postman


Student Entity Class – Textbook Explanation
1. Package Declaration
package com.studentservice.www.model;

Explanation

This statement defines the package to which the class belongs.

Purpose

Groups related classes together

Follows layered architecture (model layer)

Improves project organization and maintainability

Prevents class name conflicts

2. Import Statements
import java.time.LocalDateTime;

Explanation

Imports the LocalDateTime class from the Java Time API.

Purpose

Used to store date and time values

Represents timestamps without timezone

Suitable for database audit fields such as creation and update times

import jakarta.persistence.*;

Explanation

Imports annotations required for Java Persistence API (JPA).

Purpose

Enables Object Relational Mapping (ORM)

Allows Java objects to be mapped to database tables

Required for Hibernate and Spring Data JPA

3. @Entity Annotation
@Entity

Explanation

Marks the class as a JPA entity.

Purpose

Indicates that the class represents a database table

Enables persistence operations such as insert, update, delete, and select

Mandatory for Hibernate to manage the class

4. @Table Annotation
@Table(name = "btech_students")

Explanation

Specifies the name of the database table.

Purpose

Overrides default table naming

Ensures correct mapping to an existing or planned table

Improves clarity in database design

5. Class Declaration
public class Student {

Explanation

Defines a public Java class.

Purpose

Represents a student entity in the system

Acts as a data carrier between application layers

Used by repository, service, and controller layers

6. Primary Key Definition
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long studentId;

Explanation

Defines the primary key of the entity.

Purpose

@Id marks the field as the primary key

@GeneratedValue enables automatic ID generation

IDENTITY strategy allows the database to handle auto-increment

7. Column Mapping – Roll Number
@Column(nullable = false, unique = true)
private String rollNumber;

Explanation

Maps the field to a database column with constraints.

Purpose

nullable = false ensures the value is mandatory

unique = true prevents duplicate roll numbers

Enforces data integrity at the database level

8. Column Mapping – First Name
@Column(nullable = false)
private String firstName;

Explanation

Defines a required column.

Purpose

Ensures every student has a first name

Prevents null values in the database

9. Optional Fields
private String lastName;
private String gender;

Explanation

Fields without column constraints.

Purpose

Optional information

Allows flexibility in data entry

Stored as nullable columns by default

10. Unique Email Constraint
@Column(nullable = false, unique = true)
private String email;

Explanation

Maps email with mandatory and uniqueness constraints.

Purpose

Ensures each student has a valid email

Prevents duplicate email registrations

Useful for authentication and communication

11. Phone Number Field
@Column(nullable = false)
private String phoneNumber;

Explanation

Defines a required contact field.

Purpose

Ensures contact information is always present

Stored as String to support country codes and formatting

12. Academic Information
private String branch;
private Integer yearOfStudy;

Explanation

Stores academic details.

Purpose

Branch represents the department or specialization

Year of study indicates academic progress

Used for filtering and reporting

13. Default State Value
@Column(columnDefinition = "VARCHAR(50) DEFAULT 'Andhra Pradesh'")
private String state;

Explanation

Defines a database-level default value.

Purpose

Automatically assigns a default state if not provided

Reduces need for manual initialization

Enforces consistency at database level

14. Status Field
private String status;

Explanation

Represents the current state of the student.

Purpose

Used to indicate active, inactive, or graduated status

Supports soft deletion and filtering

15. Audit Fields
private LocalDateTime createdAt;
private LocalDateTime updatedAt;

Explanation

Stores timestamps for record tracking.

Purpose

createdAt records when the entry was created

updatedAt records last modification time

Useful for auditing and debugging

16. No-Argument Constructor
public Student() {}

Explanation

Default constructor.

Purpose

Required by JPA and Hibernate

Enables object creation via reflection

Mandatory for entity lifecycle management

17. Getters and Setters
public Long getStudentId() { ... }
public void setStudentId(Long studentId) { ... }

Explanation

Accessor and mutator methods.

Purpose

Encapsulates class fields

Allows controlled access to data

Required by frameworks for data binding and serialization

18. Encapsulation Principle
Explanation

All fields are private and accessed via getters and setters.

Purpose

Protects internal data

Maintains object integrity

Follows object-oriented programming principles





StudentRepository Interface – Textbook Explanation
1. Package Declaration
package com.studentservice.www.repository;

Explanation

This statement defines the package where the repository interface is placed.

Purpose

Organizes data access layer components

Clearly separates repository logic from model, service, and controller layers

Follows layered architecture standards used in Spring Boot applications

2. Importing the Student Entity
import com.studentservice.www.model.Student;

Explanation

Imports the Student entity class.

Purpose

Establishes a connection between the repository and the entity

Allows the repository to perform database operations on Student objects

Required because repositories always work with entity classes

3. Importing JpaRepository
import org.springframework.data.jpa.repository.JpaRepository;

Explanation

Imports the JpaRepository interface from Spring Data JPA.

Purpose

Provides built-in CRUD operations

Eliminates the need to write boilerplate database code

Automatically implements methods such as save, findAll, findById, deleteById

4. Importing Optional
import java.util.Optional;

Explanation

Imports the Optional class from Java.

Purpose

Represents a value that may or may not be present

Helps avoid NullPointerException

Encourages safe handling of missing database records

5. Interface Declaration
public interface StudentRepository extends JpaRepository<Student, Long> {

Explanation

Defines a repository interface that extends JpaRepository.

Purpose

Student specifies the entity type

Long specifies the type of the primary key

Automatically connects the repository to the Student table

Enables Spring to generate the implementation at runtime

6. Role of JpaRepository<Student, Long>
Explanation

JpaRepository is a generic interface.

Purpose

By extending it, this repository automatically gets:

save() – insert or update records

findAll() – fetch all records

findById() – fetch record by primary key

deleteById() – delete record by ID

count() – count records

No implementation code is required.

7. Custom Query Method Declaration
Optional<Student> findByRollNumber(String rollNumber);

Explanation

Declares a custom finder method using Spring Data JPA naming conventions.

Purpose

Searches for a student using roll number

findBy tells Spring to generate a SELECT query

RollNumber matches the entity field name

No SQL or JPQL query is required

Spring automatically generates:

SELECT * FROM student WHERE roll_number = ?

8. Use of Optional<Student>
Explanation

The method returns Optional<Student> instead of Student.

Purpose

Indicates the result may or may not exist

Forces the developer to handle absence safely

Prevents runtime null pointer exceptions

Encourages better error handling in service layer

9. Why Repository Is an Interface, Not a Class
Explanation

Spring Data JPA generates the implementation automatically.

Purpose

Reduces boilerplate code

Improves maintainability

Allows focus on business logic instead of database logic

Implementation is created at runtime using proxies

10. Layer Responsibility
Explanation

This repository belongs to the data access layer.

Purpose

Handles only database operations

Does not contain business logic

Keeps the application modular and clean

Used by the service layer to interact with the database







StudentService Class – Textbook Explanation
1. Package Declaration
package com.studentservice.www.service;

Explanation

This statement defines the package to which the service class belongs.

Purpose

Organizes the service layer separately from controller, repository, and model layers

Follows standard layered architecture in Spring Boot

Enhances maintainability and readability

2. Import Statements
import com.studentservice.www.model.Student;
import com.studentservice.www.repository.StudentRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import java.time.LocalDateTime;
import java.util.List;

Explanation

Student – required to perform operations on student objects

StudentRepository – required to access database methods

@Autowired – enables dependency injection

@Service – marks the class as a Spring-managed service component

LocalDateTime – used for timestamps

List – represents collections of students

Purpose

Provides all necessary classes and annotations for service logic and database interaction

Ensures modular and structured code

3. Service Annotation
@Service

Explanation

Marks the class as a service layer component in Spring Boot.

Purpose

Enables Spring to automatically detect and manage it as a bean

Facilitates dependency injection in other layers (e.g., controller)

Follows separation of concerns: keeps business logic separate from controllers

4. Dependency Injection
@Autowired
private StudentRepository studentRepository;

Explanation

Injects the repository dependency into the service.

Purpose

Allows the service to call database methods without manual object creation

Supports loose coupling

Enables Spring to manage the repository lifecycle automatically

5. Register Student Method
public Student registerStudent(Student student) {
    student.setStatus("ACTIVE");
    student.setCreatedAt(LocalDateTime.now());
    student.setUpdatedAt(LocalDateTime.now());
    return studentRepository.save(student);
}

Explanation of Each Line

student.setStatus("ACTIVE");

Sets the default status of a student when registering

Ensures consistency in database records

student.setCreatedAt(LocalDateTime.now());

Records the timestamp when the student is created

Useful for auditing and tracking

student.setUpdatedAt(LocalDateTime.now());

Sets the timestamp of the last update

Initially same as creation time; can be updated on future edits

return studentRepository.save(student);

Saves the student object to the database

save() method inserts or updates the record depending on the entity state

Purpose

Handles business logic for student registration

Ensures all necessary fields (status, timestamps) are set before saving

Encapsulates database interaction for the controller layer

6. Get Student by Roll Number
public Student getStudentByRollNumber(String rollNumber) {
    return studentRepository.findByRollNumber(rollNumber)
            .orElseThrow(() -> new RuntimeException("Student not found"));
}

Explanation of Each Part

studentRepository.findByRollNumber(rollNumber)

Queries the database to find a student by roll number

Uses the custom repository method defined earlier

.orElseThrow(() -> new RuntimeException("Student not found"))

Throws an exception if the student does not exist

Ensures the service never returns null

Forces error handling in the controller layer

Purpose

Provides safe and reliable retrieval of student data

Implements business rule: every query must return a valid student or error

7. Get All Students
public List<Student> getAllStudents() {
    return studentRepository.findAll();
}

Explanation

Uses findAll() to retrieve all student records from the database

Returns a List<Student> containing all students

Purpose

Provides functionality for listing all students

Supports administrative features such as reporting or bulk display

8. Role of Service Layer
Explanation

The service layer acts as an intermediary between the controller and repository.

Purpose

Encapsulates business logic

Manages data validation, default values, timestamps, and error handling

Keeps controller simple and focused on HTTP requests

Maintains modular and scalable application design














StudentController Class – Textbook Explanation
1. Package Declaration
package com.studentservice.www.controller;

Explanation

This statement defines the package where the controller class resides.

Purpose

Organizes the controller layer separately from model, service, and repository layers

Improves maintainability and readability

Follows the standard layered architecture in Spring Boot applications

2. Import Statements
import java.util.List;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
import com.studentservice.www.model.Student;
import com.studentservice.www.service.StudentService;

Explanation

List – used for returning multiple student records

@Autowired – enables dependency injection of service layer

@RestController, @RequestMapping, @PostMapping, @GetMapping, @RequestBody, @PathVariable – Spring Web annotations for handling HTTP requests

Student – entity class representing student data

StudentService – service layer class containing business logic

Purpose

Provides necessary classes and annotations for the REST controller

Ensures the controller can process HTTP requests and interact with the service layer

3. Controller and Request Mapping Annotations
@RestController
@RequestMapping("/api/students")

Explanation

@RestController marks the class as a REST controller, which handles HTTP requests and returns JSON responses

@RequestMapping("/api/students") defines the base URL for all endpoints in this controller

Purpose

Enables the class to act as a RESTful API endpoint

Organizes all student-related API paths under a single base URL

4. Dependency Injection of Service Layer
@Autowired
private StudentService studentService;

Explanation

Injects the StudentService into the controller using Spring’s dependency injection.

Purpose

Allows the controller to call business logic methods without creating new service objects

Promotes loose coupling and improves testability

Ensures the controller only focuses on HTTP requests, not business logic

5. Register Student Endpoint
@PostMapping
public Student registerStudent(@RequestBody Student student) {
    return studentService.registerStudent(student);
}

Explanation

@PostMapping maps HTTP POST requests to this method

@RequestBody converts incoming JSON data to a Student object

The method calls the service layer’s registerStudent method to save the student and returns the saved object

Purpose

Handles student registration via API

Accepts student details in JSON format

Delegates business logic to the service layer

6. Get Student by Roll Number Endpoint
@GetMapping("/{rollNumber}")
public Student getStudentByRollNumber(@PathVariable String rollNumber) {
    return studentService.getStudentByRollNumber(rollNumber);
}

Explanation

@GetMapping("/{rollNumber}") maps HTTP GET requests with a roll number path variable

@PathVariable extracts the roll number from the URL

Calls service layer method to fetch a specific student

Purpose

Retrieves a single student based on roll number

Provides a RESTful endpoint for querying student data

Ensures clean separation of controller and service responsibilities

7. Get All Students Endpoint
@GetMapping
public List<Student> getAllStudents() {
    return studentService.getAllStudents();
}

Explanation

@GetMapping without a path maps HTTP GET requests to this method

Returns a list of all student objects by calling the service layer

Purpose

Provides an endpoint to fetch all student records

Useful for displaying student lists in applications or reports

Delegates all data access and business logic to the service layer

8. Role of Controller Layer
Explanation

The controller layer is the entry point for HTTP requests in the application.

Purpose

Handles incoming client requests and maps them to service layer methods

Converts data to and from JSON format

Keeps business logic separate from HTTP handling

Provides a clean API interface for web or mobile clients

Conclusion

The StudentController class serves as the REST API layer of the Student Registration Microservice. It defines endpoints for:

Registering new students

Retrieving a student by roll number

Retrieving all students

By delegating all business logic to the StudentService class and using Spring Web annotations, the controller ensures:

Separation of concerns

Clean and maintainable code

Easy expansion for additional endpoints or functionality

This controller is essential for exposing the backend functionality as RESTful services for client applications.


















application.properties – Textbook Explanation
1. Application Configuration
spring.application.name=student-service
server.port=8081

Explanation

spring.application.name defines the name of the Spring Boot application.

server.port sets the port on which the application runs.

Purpose

spring.application.name is used internally for logging, monitoring, and service registration in microservice architectures.

server.port allows the application to run on a custom port (here 8081) instead of the default 8080. This is useful when multiple services are running simultaneously on the same machine.

2. H2 Database Configuration
spring.datasource.url=jdbc:h2:mem:studentdb
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

Explanation

spring.datasource.url defines the JDBC URL for the H2 in-memory database. The database is named studentdb.

spring.datasource.driver-class-name specifies the database driver class for H2.

spring.datasource.username and spring.datasource.password define credentials to access the database.

Purpose

Enables the application to connect to an in-memory H2 database for development and testing.

In-memory databases provide fast access and are automatically cleared when the application stops.

Simplifies development as no external database installation is required.

3. JPA / Hibernate Configuration
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

Explanation

spring.jpa.database-platform specifies the SQL dialect Hibernate should use for H2.

spring.jpa.hibernate.ddl-auto=update automatically creates or updates database tables according to entity definitions.

spring.jpa.show-sql=true enables logging of SQL statements generated by Hibernate.

spring.jpa.properties.hibernate.format_sql=true formats SQL output for readability in logs.

Purpose

ddl-auto=update ensures the database schema matches entity classes without manual SQL scripts.

show-sql and format_sql help developers debug queries and understand ORM operations.

Ensures smooth integration of Hibernate with the H2 database.

4. H2 Console Configuration
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console

Explanation

spring.h2.console.enabled=true enables the H2 web console.

spring.h2.console.path=/h2-console defines the URL path to access the console.

Purpose

Allows developers to visually inspect the database contents during development.

Provides a convenient interface to run SQL queries and verify table structures.

Essential for testing and debugging without external database tools.

5. Summary

This configuration file provides all necessary settings for a Spring Boot application using H2 database:

Defines application name and server port.

Configures an in-memory H2 database with credentials and JDBC URL.

Sets up JPA and Hibernate for automatic schema creation and query logging.

Enables H2 web console for development and debugging.

Overall Purpose:
It ensures the application is fully configured for development, with a lightweight database, automatic schema management, and easy monitoring and testing capabilities.
