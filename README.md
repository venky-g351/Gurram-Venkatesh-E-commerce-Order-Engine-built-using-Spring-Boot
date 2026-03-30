# Gurram-Venkatesh-E-commerce-Order-Engine-built-using-Spring-Boot

# 🚀 E-Commerce Order Engine (Hackathon Project)

## 📌 Project Overview
This project is a backend-based E-commerce Order Engine developed using Spring Boot. It simulates real-world systems like Amazon/Flipkart by handling cart management, order processing, inventory control, payment simulation, and audit logging.

---

## ⚙️ Features Implemented

- 🛒 Cart Management (Add, View, Clear Cart)
- 📦 Order Placement System
- 💳 Payment Simulation
- 📉 Inventory Management (Reserve & Restore Stock)
- ⚠️ Low Stock Alert System
- ❌ Order Cancellation (Single & Bulk)
- 🔁 Return Product Feature
- 📊 Audit Logging System
- 🧪 Failure Mode Simulation
- 👥 Concurrent User Simulation

---

## 🧠 Design Approach

- Layered Architecture:
  - Controller Layer (API handling)
  - Service Layer (Business logic)
  - Repository Layer (Database access)

- Microservice-style separation of concerns
- Transaction management using `@Transactional`
- Stock reservation during cart/order flow
- Event-style logging using AuditService

---

## 📌 Assumptions

- Product price is fixed (can be extended later)
- Payment system is simulated (not real gateway)
- Single database used for simplicity
- No authentication implemented
- Stock is reduced during reservation

---

## ▶️ How to Run Project

### 1. Clone repository
