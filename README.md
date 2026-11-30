# Real-Time Fraud Detection Platform (Microservices Architecture)

![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen)
![Test Coverage](https://img.shields.io/badge/Coverage-95%25-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)

A scalable, event-driven fraud detection system built to evaluate **100M+ daily transactions** in real time. The platform ingests live transaction streams and combines deterministic business rules, machine learning inference, and graph-based entity linking to compute dynamic risk scores with sub-second latency.

---

## 🏗️ System Architecture

Designed around decoupled microservices, the system uses **Apache Kafka** for high-throughput asynchronous event streaming and **gRPC** for low-latency synchronous service-to-service communication. Every service is containerized with **Docker** and structured for multi-environment deployment on **Kubernetes**.

### End-to-End Processing Pipeline
1. **Ingress & Validation:** External payment events enter through the **API Gateway** and are schema-validated and normalized by the **Transaction Service**.
2. **Real-Time Velocity Metrics:** The **Stream Processor** computes sliding-window transaction velocity and behavioral aggregations on the fly.
3. **Parallel Risk Evaluation:** The **Fraud Orchestrator** fans out requests asynchronously across three specialized scoring engines:
   - **Rule Engine** (deterministic thresholds & business heuristics)
   - **ML Scoring Service** (anomaly detection & fraud probability inference)
   - **Graph Analysis Service** (entity resolution & fraud-ring detection)
4. **Decisioning & Response:** When the combined risk score exceeds configured thresholds, the **Alert Service** flags the event, routes it to **Case Management** for analyst investigation, and triggers downstream alerts via the **Notification Service**.

---

## 🚀 Microservices Breakdown

| Service | Responsibility |
| :--- | :--- |
| **API Gateway** | Handles external ingress, authentication, rate limiting, and distributed trace correlation IDs. |
| **Transaction Service** | Validates, enriches, and routes incoming transaction payloads into the streaming pipeline. |
| **Stream Processor** | Computes real-time velocity features and rolling aggregations over live event streams. |
| **Fraud Orchestrator** | Coordinates asynchronous scoring calls and consolidates outputs
