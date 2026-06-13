# AI-Powered Student Placement and Career Recommendation System

## 📌 Project Overview

The AI-Powered Student Placement and Career Recommendation System is a backend-based application developed to streamline campus placement activities and provide intelligent job recommendations to students based on their skills and qualifications.

The system manages student records, company information, job postings, and placement applications while offering a recommendation mechanism that matches student skills with job requirements.

---

## 🎯 Objectives

* Manage student placement information efficiently.
* Maintain company and job records.
* Track student job applications.
* Implement CRUD operations for all entities.
* Establish relationships among students, companies, jobs, and applications.
* Recommend suitable job opportunities based on student skills.
* Provide REST APIs for seamless integration and testing.

---

## 🛠️ Tech Stack

### Backend

* Java
* Spring Boot

### Database

* MongoDB

### API Testing

* Postman

### API Documentation

* Swagger

### Build Tool

* Maven

### IDE

* Eclipse IDE

### Version Control

* Git & GitHub

---

## 📂 Project Structure

```text
PlacementSystem
│
├── src/main/java/com/placement
│   ├── controller
│   ├── service
│   ├── repository
│   ├── model
│   └── config
│
├── src/main/resources
│   └── application.properties
│
└── pom.xml
```

---

## 📊 Database Collections

### Student

```json
{
  "id": "S101",
  "name": "Priya Kumari",
  "email": "priya@gmail.com",
  "cgpa": 8.5,
  "skills": ["Java", "Spring Boot", "MongoDB"]
}
```

### Company

```json
{
  "id": "C101",
  "companyName": "TCS",
  "location": "Bangalore"
}
```

### Job

```json
{
  "id": "J101",
  "role": "Java Developer",
  "requiredSkills": [
    "Java",
    "Spring Boot",
    "MongoDB"
  ],
  "companyId": "C101"
}
```

### Application

```json
{
  "id": "A101",
  "studentId": "S101",
  "jobId": "J101",
  "status": "Applied"
}
```

---

## 🔗 Database Relationships

### One-to-Many

* Company → Jobs
* Student → Applications

### Many-to-One

* Jobs → Company

### Many-to-Many

* Students ↔ Jobs (through Applications)

---

## 🚀 Features

### Student Management

* Add Student
* View Student
* Update Student
* Delete Student

### Company Management

* Add Company
* View Company
* Update Company
* Delete Company

### Job Management

* Add Job
* View Job
* Update Job
* Delete Job

### Application Management

* Apply for Job
* View Applications
* Update Application Status
* Delete Application

### AI Recommendation Module

* Skill-based Job Recommendation
* Match Score Calculation
* Career Suggestions

---

## 📡 REST API Endpoints

### Student APIs

```http
POST   /students
GET    /students
GET    /students/{id}
PUT    /students/{id}
DELETE /students/{id}
```

### Company APIs

```http
POST   /companies
GET    /companies
GET    /companies/{id}
PUT    /companies/{id}
DELETE /companies/{id}
```

### Job APIs

```http
POST   /jobs
GET    /jobs
GET    /jobs/{id}
PUT    /jobs/{id}
DELETE /jobs/{id}
```

### Application APIs

```http
POST   /applications
GET    /applications
GET    /applications/{id}
PUT    /applications/{id}
DELETE /applications/{id}
```

### Recommendation API

```http
GET /recommendations/{studentId}
```

---

## ⚙️ Installation & Setup

### Clone Repository

```bash
git clone https://github.com/your-username/AI-Placement-System.git
```

### Navigate to Project

```bash
cd AI-Placement-System
```

### Configure MongoDB

Update `application.properties`:

```properties
spring.data.mongodb.uri=mongodb://localhost:27017/placementdb
```

### Run Application

```bash
mvn spring-boot:run
```

---

## 🧪 API Testing

The APIs can be tested using:

* Postman
* Swagger UI

Swagger URL:

```text
http://localhost:8080/swagger-ui/index.html
```

---

## 📈 Future Enhancements

* Resume Upload and Analysis
* Machine Learning-Based Placement Prediction
* Email Notifications
* Interview Scheduling
* Web Frontend Dashboard
* Analytics and Reports

---

## 👨‍💻 Author

**Priya Kumari**

B.Tech Student | VIT Bhopal

---

## 📜 License

This project is developed for educational and academic purposes.
