# Anti-Money-Laundry-App

🚨 FinCompliance Platform
Cloud-Native AML & Fraud Detection System

FinCompliance Platform is a cloud-native, real-time financial transaction monitoring system designed to detect suspicious activities such as money laundering and fraud. The platform combines rule-based detection with AI-driven graph analysis to identify complex laundering patterns that traditional systems often miss.

Built using an enterprise-grade microservices architecture, FinCompliance simulates how modern banks and fintech organizations monitor high-volume transaction streams, investigate alerts, and make compliance decisions in real time.

🧠 Key Capabilities

Real-Time Transaction Streaming
Continuously ingests transaction data and processes it asynchronously using a message broker.

Rule-Based AML Detection
Implements configurable anti-money laundering rules (e.g., smurfing, high-value transfers, rapid movement of funds).

AI-Powered Fraud Detection (GNN)
Uses a Graph Neural Network to analyze transaction networks and detect hidden relationships between accounts involved in suspicious activity.

Unified Alert Management
Aggregates alerts from both rule-based and AI engines, assigns severity levels, and maintains an audit trail for investigations.

Interactive Monitoring Dashboard
Provides a React-based UI with:

Live transaction feed

Fraud alerts & investigation workflow

Network graph visualization of suspicious account clusters

Analytics and trend insights

Cloud-Native & Containerized
All services are containerized with Docker and orchestrated using Docker Compose (Kubernetes-ready).

🏗️ System Architecture
Transaction Producer
        |
Message Broker (Kafka / RabbitMQ)
        |
   -------------------------
   |                       |
Rule Engine (Java)     ML Engine (Python GNN)
   |                       |
   -----------+-------------
               |
        Alert Manager (Java)
               |
          PostgreSQL
               |
        React Dashboard

🛠️ Tech Stack
Backend

Java (Spring Boot) – Microservices, REST APIs, rule engine

Python (FastAPI / Flask) – Graph Neural Network fraud detection

PostgreSQL – Transaction, alert, and audit storage

Streaming & Messaging

Kafka (or RabbitMQ) – Real-time transaction streaming

Frontend

React.js – Real-time dashboard and visualization

D3.js / Cytoscape.js / Chart.js – Graph and analytics visualization

DevOps

Docker & Docker Compose – Containerization and local orchestration

🎯 Use Cases

Detecting money laundering patterns such as smurfing, layering, and circular fund movement

Monitoring high-risk customers and accounts in real time

Investigating suspicious transaction networks using graph visualization

Demonstrating enterprise-grade compliance workflows for fintech systems

📌 Project Highlights

Real-world fintech compliance use case (not a CRUD app)

Combines rule-based logic + AI/ML

Demonstrates event-driven microservices architecture

Designed with scalability, explainability, and auditability in mind
