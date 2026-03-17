# Hi, I'm Yuju Heo 👋

Backend Engineer

Building reliable backend systems for enterprise data processing, search, and production stability.

Spring Boot · MSA · Excel Data Pipeline · OpenSearch · Transaction Architecture

---

## About Me

I am a backend engineer working in a Spring Boot-based MSA environment.

Rather than focusing only on feature implementation, I care about designing systems that consider **data flow, transaction boundaries, and production stability**.

My main interests include:

- Transaction architecture design
- Enterprise data processing systems
- Search architecture using OpenSearch
- Production issue analysis and system improvement

---

## Tech Stack

### Backend

- Java
- Spring Boot
- REST API
- MSA Architecture

### Database

- MySQL
- MariaDB
- Oracle

### Search / Data

- OpenSearch
- Apache POI
- Excel Data Processing

### Infrastructure

- Linux
- Jenkins
- AWS S3

---

## Engineering Highlights

### Transaction Architecture Improvement

Analyzed a production incident where a failure in a post-processing task caused the entire transaction to roll back.

Improved system stability by separating transaction boundaries using **Spring Transaction Propagation**, allowing non-critical failures without impacting core data operations.

---

### Excel Data Processing Pipeline

Implemented an Excel upload and validation pipeline using **Apache POI**.

The pipeline includes:

Excel Upload  
→ POI Parsing  
→ Header Mapping  
→ Data Validation  
→ Database Insert  

This automated previously manual data processing workflows and improved data reliability.

---

### OpenSearch Search Architecture

Designed a search architecture using **OpenSearch** to overcome limitations of DB-based query performance.

Search flow:

Database  
→ AWS S3  
→ OpenSearch Index  
→ Search API  

This separated **data storage and search responsibilities**, improving scalability and query performance.

---

## Case Study

### Production Incident Analysis & Transaction Architecture Improvement

**Problem**

A failure in a post-processing task caused the entire service transaction to roll back, including critical data operations.

**Solution**

Redesigned transaction boundaries using **Spring Transaction Propagation** to separate core data operations from secondary processes.

**Result**

Reduced the impact scope of failures and improved production system stability.

---

### Excel Data Processing System

Designed a structured Excel data pipeline that handles:

- dynamic header mapping
- data validation
- structured database insertion

This improved reliability and reduced manual processing in enterprise data workflows.

---

### OpenSearch-based Search System

Introduced OpenSearch to handle complex search requirements that were difficult to support using traditional database queries.

This enabled:

- flexible filtering
- scalable search performance
- separation of storage and search architecture

---

## Engineering Philosophy

I believe backend development is not only about implementing features,  
but about **designing systems that operate reliably in production environments**.

I focus on:

- Data flow oriented design
- Clear transaction boundaries
- Production stability
- Practical problem solving

---

## Contact

LinkedIn  
https://www.linkedin.com/in/yuju-heo-068648202

Email  
yujjuu22@gmail.com

---

## Tech Badges

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java)
![Spring](https://img.shields.io/badge/SpringBoot-6DB33F?style=for-the-badge&logo=springboot)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=for-the-badge)
