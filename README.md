![Java](https://img.shields.io/badge/Java-17-blue)
![Spring Boot](https://img.shields.io/badge/SpringBoot-3.x-brightgreen)
![Docker](https://img.shields.io/badge/Docker-Enabled-blue)
![CI/CD](https://img.shields.io/badge/CI/CD-GitHub_Actions-orange)
# 🚀 Linexa – TOEIC Learning Platform

## 📌 Overview

**Linexa** is a backend-driven TOEIC learning platform designed to deliver a structured, scalable, and personalized learning experience.
The system focuses on vocabulary building, practice tests, and progress tracking, while demonstrating production-level backend engineering practices. 

This project is built to simulate a real-world system used in modern EdTech products, covering authentication, performance optimization, asynchronous processing, and deployment.

---

## 🎯 Key Features

### 👤 Authentication & Authorization

* JWT-based authentication (Access Token + Refresh Token)
* Role-based access control (ADMIN, USER)

---

### 📚 Course Management

* TOEIC course creation and management
* Hierarchical structure: Course → Chapter → Lesson

---

### 🧠 Vocabulary Learning

* TOEIC word lists (word, meaning, phonetic, example)
* Track learning status (learned / not learned)
* Optimized retrieval using caching

---

### 🔄 Flashcard System

* Interactive vocabulary learning
* Flip-based learning mechanism
* User progress tracking

---

### 📝 Practice & Testing TOEIC exam

* Multiple choice questions
* Submit answers and calculate score
* Store user results for analytics

---

### 📊 Progress Tracking

* Track course completion percentage
* Vocabulary learning statistics
* Learning history

---

### ⚡ Performance Optimization

* Redis caching for frequently accessed data (courses, vocabulary)
* Efficient database querying with JPA/Hibernate

---

### 🔔 Asynchronous Processing

* RabbitMQ for background jobs:

  * Sending email notifications
  * Learning reminders

---

### 📂 File Handling

* Upload course thumbnails / media files

---

### 📖 API Documentation

* Swagger/OpenAPI integration for API exploration

---

## 🏗️ System Architecture

```
Controller → Service → Repository → Database
                ↓
             Redis (Cache)
                ↓
            RabbitMQ (Async)
```

---

## 🧰 Tech Stack

### Backend

* Java 17
* Spring Boot
* Spring Security (JWT)
* Spring Data JPA (Hibernate)

### Database

* MySQL / PostgreSQL

### Infrastructure

* Redis (Caching)
* RabbitMQ (Message Queue)
* Docker & Docker Compose

### DevOps

* GitHub Actions (CI/CD)
* Nginx (Reverse Proxy)
* VPS Deployment (AWS / DigitalOcean / Vultr)

---

## 🗄️ Database Design (Simplified)

* `users`
* `roles`
* `courses`
* `chapters`
* `lessons`
* `words`
* `user_words`
* `questions`
* `answers`
* `user_results`

---

## 🚀 Getting Started

### 1. Clone repository

```bash
git clone https://github.com/NgXuanBach/linexa.git
cd linexa
```

### 2. Run with Docker

```bash
docker-compose up -d
```

### 3. Access services

* API: `http://localhost:8080`
* Swagger: `http://localhost:8080/swagger-ui`

---

## 🔄 CI/CD Pipeline

* Trigger on push to main branch
* Run tests
* Build Docker image
* Deploy to VPS automatically

---

## 🧪 Testing

* Unit tests for service layer
* Basic integration tests for authentication

---

## 📈 Future Improvements

* AI-based personalized learning path
* Recommendation system
* Listening practice module
* Advanced analytics dashboard

---

## 🎯 Project Goals

This project demonstrates:

* Clean architecture and maintainable code structure
* Real-world backend development practices
* System design thinking for scalability
* Deployment and DevOps integration

---

## 👨‍💻 Author

**Nguyen Xuan Bach**
Backend Java Developer

---

## ⭐ Note

This project is built for learning and portfolio purposes, aiming to meet industry-level backend development standards.
