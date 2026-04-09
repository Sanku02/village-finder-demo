# 📍 All India Villages API - Capstone Project

### **Project Overview**
This project is a **Production-Grade Software-as-a-Service (SaaS)** platform designed to provide standardized, hierarchical address data for the entirety of India. It bridges the gap between raw MDDS (Ministry of Drinking Water and Sanitation) datasets and B2B applications that require high-speed, reliable geographical data for logistics, e-commerce, and form-autocomplete functionality.

### **The Problem Statement**
Businesses building Indian e-commerce or logistics platforms face significant challenges: 
- **Fragmented Data**: No standardized, reliable source for village-level address data exists publicly.
- **High Maintenance**: Maintaining local geographical databases requires constant updates and complex validation logic.
- **Inconsistent UX**: Address formats vary wildly across different regions, leading to poor data quality at entry.

---

## 🏗️ Technical Architecture & System Design
This project follows a "Real-World Simulation" approach to build industry-ready infrastructure.

### **1. Data Layer (Data Analysis & ETL)**
As a **Data Analyst Specialist**, the foundation of this project was a rigorous ETL process:
- **Normalization**: Structured the database to **Third Normal Form (3NF)** to ensure zero data redundancy and maximum integrity.
- **Database**: Utilized **NeonDB (PostgreSQL)** for serverless scalability and professional-grade data storage.
- **Fuzzy Search Optimization**: Implemented **Trigram indexing** on the Village table to support high-performance, error-tolerant text searches.
- **Scale**: Successfully cleaned and imported data for 30 Indian States/UTs, totaling 445,000+ unique village records.

### **2. Backend Layer (API Infrastructure)**
- **Runtime**: Developed with Node.js and Express.js for high-throughput I/O operations.
- **Security**: Implemented custom header-based authentication requiring **X-API-Key** and **X-API-Secret**.
- **Algorithmic Sorting**: Engineered custom SQL logic to prioritize **Exact Matches** and **Prefix Matches**, ensuring superior search relevance.

### **3. Frontend Layer (B2B Demo Client)**
- **Interface**: A responsive "Demo Client" built with Vanilla JS and CSS for zero-latency interactions.
- **Optimized Search**: Integrated **Debouncing** (300ms) to reduce redundant API calls and improve server efficiency.
- **Visual Feedback**: Real-time term highlighting and Google Maps integration via hierarchical address strings.

---

## 📈 Portfolio Highlights & Success Criteria

### **🥇 Professional Engineering Mindset**
Built a production-ready solution that moves beyond "learning tasks" into a real-world simulation of a professional product team. This project demonstrates an ability to build modular, scalable, and optimized systems.

### **📊 End-to-End Data Lifecycle Mastery**
Proven ability to manage the entire data journey: from raw, messy MDDS Excel/CSV files to a cleaned, normalized SQL database, and finally into a secure API consumed by a frontend application.

### **⚡ Performance-First Design**
Achieved sub-100ms API response times by leveraging database indexing and efficient system design. This ensures the platform can scale to meet the success criteria of 1M+ daily API requests.

### **🤝 B2B Value Creation**
Developed a "Zero-Friction" implementation that provides immediate business value to B2B clients. The platform eliminates the need for clients to maintain their own geographical data, allowing them to focus on their core business.

---

## 🛠️ Setup & Installation
- **Repository**: Clone this repository to view the full source code.
- **Frontend**: Hosted via GitHub Pages for an interactive, live demonstration.
- **Backend**: Deployed on **Render** with connection pooling to maintain high database efficiency.

*Built as part of a Professional Capstone Project simulation.*
