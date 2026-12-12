
# Student Management REST API Using Spring Boot

## 1. Project Overview

The **Student Management REST API** is a simple RESTful web application developed using Java and Spring Boot. This project provides basic CRUD (Create, Read, Update, Delete) operations to manage student information through REST API endpoints.

The application allows users to add new students, retrieve all students, search for a student by ID, update student information, and delete student records.

This project is developed as part of a Spring Boot assignment to understand RESTful web services and API development.

## 2. Technologies Used

- **Programming Language:** Java
- **Framework:** Spring Boot
- **Build Tool:** Maven
- **Dependency:** Spring Web
- **Data Storage:** ArrayList / HashMap (In-memory storage)
- **API Testing Tool:** Postman
- **IDE:** IntelliJ IDEA

## 3. Project Features

The application provides the following functionalities:

1. Add a new student.
2. Retrieve all students.
3. Retrieve a student by ID.
4. Update existing student information.
5. Delete a student by ID.
6. Handle student records through JSON requests and responses.
7. Return appropriate HTTP status codes for API operations.

## 4. Student Information

Each student record contains the following information:

| Field | Description |
|---|---|
| id | Unique student ID |
| name | Student name |
| email | Student email address |
| department | Student department |
| semester | Current semester |

## 5. REST API Endpoints

Base URL:

`http://localhost:8080/api/students`

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/api/students` | Add a new student |
| GET | `/api/students` | Retrieve all students |
| GET | `/api/students/{id}` | Retrieve student by ID |
| PUT | `/api/students/{id}` | Update student information |
| DELETE | `/api/students/{id}` | Delete student by ID |

## 6. Sample JSON Request

### Add Student (POST)

**URL:** `http://localhost:8080/api/students`

```json
{
  "id": 101,
  "name": "Rahim Ahmed",
  "email": "rahim@gmail.com",
  "department": "CSE",
  "semester": "5th"
}
```

### Sample JSON Response

```json
{
  "id": 101,
  "name": "Rahim Ahmed",
  "email": "rahim@gmail.com",
  "department": "CSE",
  "semester": "5th"
}
```

## 7. How to Run the Project

### Prerequisites

Make sure the following software is installed:

- JDK 17 or later
- IntelliJ IDEA
- Maven
- Postman

### Step 1: Clone the Repository

Open the terminal and execute:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Alternatively, download the project ZIP file and extract it.

### Step 2: Open the Project in IntelliJ IDEA

1. Open IntelliJ IDEA.
2. Select **File → Open**.
3. Select the extracted project folder.
4. Wait for Maven dependencies to download.
5. Make sure the project SDK is configured correctly.

### Step 3: Run the Application

Find the main Spring Boot application class and run it.

Alternatively, open the terminal inside the project directory and execute:

```bash
mvn spring-boot:run
```

If everything is configured correctly, the application will start at:

`http://localhost:8080`

### Step 4: Test APIs Using Postman

Open Postman and test all five REST API operations.

**1. Add Student**
- Method: POST
- URL: `http://localhost:8080/api/students`
- Body: Select raw → JSON.
- Enter the sample JSON request.

**2. Get All Students**
- Method: GET
- URL: `http://localhost:8080/api/students`

**3. Get Student by ID**
- Method: GET
- URL: `http://localhost:8080/api/students/101`

**4. Update Student**
- Method: PUT
- URL: `http://localhost:8080/api/students/101`
- Body: Select raw → JSON.

```json
{
  "id": 101,
  "name": "Rahim Ahmed Updated",
  "email": "rahim.updated@gmail.com",
  "department": "CSE",
  "semester": "6th"
}
```

**5. Delete Student**
- Method: DELETE
- URL: `http://localhost:8080/api/students/101`

## 8. Expected HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 OK | Request completed successfully |
| 201 Created | Student created successfully |
| 204 No Content | Student deleted successfully |
| 400 Bad Request | Invalid request data |
| 404 Not Found | Student does not exist |

*Actual status codes depend on the implementation.*

## 9. Project Structure

```text
StudentManagementAPI/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/studentmanagement/
│   │   │       ├── StudentManagementApplication.java
│   │   │       ├── controller/
│   │   │       │   └── StudentController.java
│   │   │       ├── model/
│   │   │       │   └── Student.java
│   │   │       └── service/
│   │   │           └── StudentService.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── pom.xml
└── README.md
```

## 10. Testing

The application should be tested using Postman.

The following five operations must be tested:

1. POST – Add Student.
2. GET – Get All Students.
3. GET – Get Student by ID.
4. PUT – Update Student.
5. DELETE – Delete Student.

Take screenshots of the successful Postman responses and include them in the assignment report.

## 11. Important Notes

- This project uses in-memory data storage.
- Student information is not permanently stored in a database.
- All student records are lost when the application restarts.
- The student ID must be unique.
- The application runs on port 8080 by default.

## 12. Learning Outcomes

After completing this project, I learned:

- How to create a Spring Boot application.
- How to develop REST APIs using `@RestController`.
- How to handle HTTP methods such as GET, POST, PUT, and DELETE.
- How to exchange data using JSON.
- How to implement CRUD operations.
- How to test REST APIs using Postman.
- How to organize a Spring Boot project using Maven.

## 13. Conclusion

The Student Management REST API successfully demonstrates the fundamental concepts of RESTful web service development using Java and Spring Boot.

Through this assignment, I gained practical experience in creating REST endpoints, implementing CRUD operations, handling HTTP requests and responses, and testing APIs using Postman.

This project provides a foundation for developing more advanced Spring Boot applications with database integration and additional features.

---

**Project Title:** Student Management REST API Using Spring Boot

**Framework:** Spring Boot

**Language:** Java

**Build Tool:** Maven

**Testing Tool:** Postman
