# Mrugesh Patil

### Backend Engineer | Java · Spring Boot · Distributed Systems

I’m a Computer Engineering student and aspiring Backend Engineer focused on designing **scalable, secure, and reliable backend systems**. I enjoy building production-oriented applications involving microservices, transactional consistency, event-driven architectures, and distributed infrastructure.

My primary stack includes **Java, Spring Boot, PostgreSQL, Apache Kafka, Redis, Docker, and React**. I’m particularly interested in backend architecture, system design, API engineering, and building systems that remain reliable under concurrent workloads.

- **Focus:** Backend Engineering, Microservices, Distributed Systems
- **Core Stack:** Java, Spring Boot, PostgreSQL, Kafka, Redis
- **Currently Building:** FinPay — a distributed digital wallet and transaction processing platform
- **Interests:** System Design, Event-Driven Architecture, Security, Performance Optimization
- **Location:** Pune, India

---

## Technical Skills

**Languages**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**Backend & Architecture**

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-005571?style=flat-square)

**Frontend Development**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Databases, Messaging & Infrastructure**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

## Featured Projects

### 01. FinPay — Distributed Digital Wallet

A microservices-based digital wallet designed around secure money movement, transactional integrity, and resilient service communication.

**Engineering Highlights**
- Designed a microservices architecture using Java 21, Spring Boot 3, and Spring Cloud.
- Implemented database-per-service isolation using PostgreSQL.
- Integrated Apache Kafka for event-driven inter-service communication.
- Implemented Redis-based idempotency to help prevent duplicate transaction processing.
- Used JPA optimistic locking to manage concurrent wallet updates.
- Implemented JWT authentication and Spring Security.
- Integrated Resilience4j circuit breakers for fault tolerance.
- Containerized supporting infrastructure using Docker.

**Stack:** `Java 21` `Spring Boot` `Spring Cloud` `PostgreSQL` `Kafka` `Redis` `Docker` `JWT` `Resilience4j`

[**Explore Repository →**](https://github.com/patilmrugesh/FinPay)

---

### 02. CloudVault — Secure File Storage & AI Document Intelligence

A secure file-storage platform combining encrypted object storage, resumable uploads, distributed processing, and retrieval-augmented document question answering.

**Engineering Highlights**
- Implemented AES-256-GCM encryption with unique per-file encryption keys.
- Developed chunked, resumable file uploads using 2 MB chunks.
- Used Java `CompletableFuture` for parallel file-processing workflows.
- Implemented SHA-256-based file deduplication.
- Integrated MinIO for object storage and PostgreSQL for metadata management.
- Used Redis for caching and supporting distributed operations.
- Implemented JWT authentication and role-based access control.
- Built a local RAG pipeline for document question answering using Ollama, embeddings, and pgvector.

**Stack:** `Java` `Spring Boot` `React` `TypeScript` `PostgreSQL` `MinIO` `Redis` `AES-256-GCM` `Ollama` `pgvector` `Docker`

[**Explore Repository →**](https://github.com/patilmrugesh/cloudvaultt)

---

### 03. ProctorX — Secure Online Assessment Platform

An online assessment platform supporting coding challenges, multiple-choice examinations, automated evaluation, and role-based administration.

**Engineering Highlights**
- Implemented authentication and role-based access control.
- Developed coding assessment workflows and automated grading.
- Integrated Docker-based code execution with Piston API fallback.
- Supported C++ and Python execution workflows.
- Implemented leaderboard functionality and payment integration.
- Designed REST APIs for assessment and evaluation workflows.

**Stack:** `Java` `Spring Boot` `React` `PostgreSQL` `Docker` `JWT` `REST APIs`

[**Explore Repository →**](https://github.com/patilmrugesh/ProctorX)

---

### 04. TweetSense — Information Retrieval & Sentiment Analysis

An end-to-end information retrieval and machine learning system designed to search, rank, and analyze sentiment across 74,000+ tweets using custom indexing, relevance-based ranking algorithms, and sentiment classification.

**Engineering Highlights**
- Built a custom inverted index with term frequencies and positional postings for efficient tweet retrieval.
- Implemented Okapi BM25 and TF-IDF cosine similarity for relevance-based document ranking.
- Developed Boolean search (`AND`, `OR`, `NOT`), exact phrase queries, and Rocchio pseudo-relevance feedback.
- Trained Logistic Regression, Multinomial Naive Bayes, and a soft-voting ensemble for positive and negative sentiment classification.
- Integrated sentiment-aware search with filtering, query-term highlighting, and sentiment distribution analytics.
- Evaluated retrieval performance using Precision@K, Recall, MAP, MRR, and nDCG@10.
- Built an interactive Streamlit dashboard and implemented automated testing with Pytest.

**Stack:** `Python` `Scikit-learn` `NLTK` `VADER` `NumPy` `SciPy` `Streamlit` `BM25` `TF-IDF` `Pytest`

[**Explore Repository →**](https://github.com/patilmrugesh/sentiment_analysis)

### 05. Evolvia CareerTwin AI — Personalized Career Guidance & Skill Assessment

I built Evolvia around a simple idea. Two students aiming for the same role can need very different learning plans. Evolvia assesses each student’s skills, compares the results with the requirements of their target role, and uses the gaps to build a personal roadmap.

**Engineering Highlights**

- Built skill assessments with per-skill scores and answer explanations so students can see which topics need work.
- Designed the career-matching logic to distinguish an unassessed skill from a measured score of zero. A role receives a match score only when enough of its required skills have been assessed.
- Used each student’s latest validated score for each skill, so reassessing one topic preserves their results in other areas.
- Generated roadmap tasks, learning resources, and tutoring prompts for specific skill gaps. Students can mark a task ready for reassessment, while assessed performance determines whether they meet the role’s requirement.
- Protected assessment submissions against concurrent updates and enforced student ownership of profiles, results, and roadmaps.

**Stack:** `Java 21` `Spring Boot` `Spring Security` `PostgreSQL` `Flyway` `React` `TypeScript` `Tailwind CSS` `Docker`

[**Explore Repository →**](https://github.com/patilmrugesh/evolvia-careertwin-ai)

---
---

## Current Focus

I’m continuously strengthening my engineering fundamentals and backend development capabilities, with particular emphasis on:

- Advanced Java, Spring Boot, and Spring Security
- Microservices architecture and service-to-service communication
- Kafka, asynchronous processing, and event-driven systems
- PostgreSQL, transaction management, and concurrency control
- Redis, caching, and distributed system fundamentals
- System design, reliability, and performance optimization
- Docker, deployment workflows, and infrastructure fundamentals
- Data structures and algorithms

---
---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/mrugesh-patil)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat-square&logo=vercel&logoColor=white)](https://mrugeshpatil.in)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/patilmrugesh)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:patilmrugesh84@gmail.com)

---

<div align="center">

**Engineering reliable systems. Designing for scale. Learning through building.**

</div>
