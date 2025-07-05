# 🫁 Lung Cancer Detection — Backend Architecture (Spring Boot)

This document outlines the backend architecture for a full-stack deep learning application that detects lung cancer from CT scans. The backend is built using **Spring Boot**, a popular Java framework for building RESTful APIs.

---

## 🔧 Tech Stack (Backend)

| Purpose                  | Technology                          |
|--------------------------|--------------------------------------|
| Web Framework            | **Spring Boot**                      |
| REST APIs                | **Spring MVC (Web)**                 |
| File Upload Support      | **MultipartFile API**                |
| JSON Processing          | **Jackson**                          |
| Dependency Management    | **Maven / Gradle**                   |
| Authentication (Optional)| **Spring Security / JWT / OAuth2**  |
| Storage (Optional)       | **Amazon S3 / Local Storage**        |
| Data Store (Optional)    | **PostgreSQL / MongoDB**             |
| Logging                  | **SLF4J + Logback**                  |
| ML Model Integration     | **Python via REST or JEP / Py4J**    |
| Containerization         | **Docker**                           |
| Unit Testing             | **JUnit + Mockito**                  |
| API Documentation        | **SpringDoc OpenAPI / Swagger**      |

---

## 🌐 REST API Endpoints

| Endpoint             | Method | Description                          |
|----------------------|--------|--------------------------------------|
| `/api/predict`       | POST   | Uploads image and returns prediction |
| `/api/history`       | GET    | Retrieves all past predictions       |
| `/api/result/{id}`   | GET    | Retrieves detailed result by ID      |
| `/api/auth/register` | POST   | Registers a new user                 |
| `/api/auth/login`    | POST   | Logs in and returns JWT              |

---

## 📁 Project Structure

```
src/main/java/com/example/lungcancer/
├── controller/         # REST Controllers
│   ├── PredictionController.java
│   └── AuthController.java
├── service/            # Business logic
│   ├── PredictionService.java
│   └── AuthService.java
├── model/              # DTOs and Entities
│   ├── PredictionResult.java
│   ├── User.java
│   └── UploadRequest.java
├── repository/         # JPA Repositories (Optional)
│   ├── PredictionRepository.java
│   └── UserRepository.java
├── config/             # Configurations (Security, CORS)
├── LungCancerApp.java  # Spring Boot application entry point
```

---

## 🔄 Backend Workflow

1. **User uploads image** via `/api/predict`
2. **Backend validates** file (type, size)
3. **Image sent to ML model** for inference (via HTTP call to Python server or internal JEP bridge)
4. **Model returns prediction** (e.g., cancer, confidence score, heatmap)
5. **Backend stores** result in DB (optional)
6. **Returns response** to frontend with result, confidence, and heatmap

---

## 🔐 Authentication (Optional)

- JWT-based stateless auth
- Role-based access control (admin/user)
- Token expiration and refresh flow

---

## 🧠 ML Model Integration Options

| Method               | Description                                                                 |
|----------------------|-----------------------------------------------------------------------------|
| **Python REST API**  | Model hosted via Flask/FastAPI and called via HTTP                         |
| **JEP**              | Java Embedded Python to directly run Python code in JVM                     |
| **Py4J**             | Use gateway bridge to call Python model from Java                           |
| **gRPC (Advanced)**  | High-performance model communication between Java and Python (binary proto) |

---

## 🧪 Testing Strategy

| Layer       | Tools             |
|-------------|-------------------|
| Unit Tests  | **JUnit 5 + Mockito** |
| Integration | **MockMvc**       |
| Auth Tests  | **Spring Security Test** |
| REST Docs   | **Spring RestDocs or Swagger** |

---

## 🐳 Deployment & DevOps

| Task            | Tool              |
|------------------|-------------------|
| Containerization | **Docker**        |
| CI/CD            | **GitHub Actions / Jenkins** |
| Hosting          | **Heroku / AWS EC2 / Azure** |
| Monitoring       | **Spring Actuator + Prometheus + Grafana** |

---

## 📌 Next Steps

- [ ] Scaffold Spring Boot project
- [ ] Implement `/api/predict` file upload endpoint
- [ ] Integrate ML model call (REST or JEP)
- [ ] Setup Swagger for API documentation
- [ ] Add JWT-based authentication (optional)
- [ ] Connect to DB and persist results (optional)
- [ ] Write unit/integration tests

---

This backend serves as the core service layer that interacts with both the frontend and the deep learning model. It demonstrates real-world Spring Boot architecture with extensibility for full-stack AI applications.
