# Eureka Service Registry

A Spring Boot Microservices Service Registry built using **Netflix Eureka** for the PayPal Integration Platform. This service enables automatic registration and discovery of microservices, eliminating the need for hardcoded service URLs.

## 🚀 Features

- Service Discovery using Netflix Eureka
- Automatic Microservice Registration
- Health Monitoring
- Centralized Service Registry
- Spring Cloud Integration
- REST-based Dashboard
- Scalable Microservices Architecture

---

## 🛠️ Tech Stack

- Java 17
- Spring Boot 3.x
- Spring Cloud Netflix Eureka
- Maven
- REST APIs

---

## 📂 Project Structure

```
eureka-service
│── src
│   ├── main
│   │   ├── java
│   │   └── resources
│── pom.xml
│── mvnw
│── mvnw.cmd
└── README.md
```

---

## ⚙️ Configuration

### application.yml

```yaml
server:
  port: 8761

spring:
  application:
    name: eureka-service

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
```

---

## ▶️ Running the Project

Clone the repository

```bash
git clone https://github.com/yashpatilin/eureka-service.git
```

Navigate into the project

```bash
cd eureka-service
```

Build the project

```bash
mvn clean install
```

Run the application

```bash
mvn spring-boot:run
```

---

## 🌐 Eureka Dashboard

After starting the application, open:

```
http://localhost:8761
```

The dashboard displays all registered microservices and their current status.

---

## 🏗️ Architecture

```
                   +--------------------+
                   | Eureka Server      |
                   | Port : 8761        |
                   +---------+----------+
                             |
      -------------------------------------------------
      |                 |                 |            |
+-------------+  +--------------+  +--------------+  +--------------+
| API Gateway |  | User Service |  | Payment      |  | Provider     |
|             |  |              |  | Service      |  | Service      |
+-------------+  +--------------+  +--------------+  +--------------+

        All services register themselves with Eureka Server
```

---

## 📌 Service Registration

Each microservice should include:

```yaml
spring:
  application:
    name: user-service

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

---

## 📖 Dependencies

- Spring Boot Starter Web
- Spring Cloud Starter Netflix Eureka Server
- Spring Boot Actuator

---

## Future Enhancements

- High Availability Eureka Cluster
- Docker Support
- Kubernetes Deployment
- Spring Cloud Config Integration
- API Gateway Integration
- Distributed Tracing
- Monitoring with Prometheus & Grafana

---

## 👨‍💻 Author

**Yash Patil**

GitHub: https://github.com/yashpatilin

---

## ⭐ If you found this project useful, consider giving it a star.
