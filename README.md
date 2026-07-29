# 💳 E-Wallet Application

A secure and scalable **Digital Wallet Application** built using **Java Spring Boot Microservices** and **React.js**. The application enables users to securely register, authenticate, manage wallet balances, transfer money, view transaction history, and analyze expenses through an intuitive web interface.

---

# 📚 Table of Contents

- Overview
- Features
- System Architecture
- Technologies Used
- Project Structure
- Prerequisites
- Clone the Repository
- Backend Setup
- Frontend Setup
- Running the Application
- Application Workflow
- Microservices Description
- Advantages
- Limitations
- Future Enhancements
- Contributors
- License

---

# 📖 Overview

The E-Wallet Application is designed using a **Microservices Architecture**, where each business functionality is implemented as an independent Spring Boot service.

The application provides:

- Secure user authentication using JWT
- Wallet creation and management
- Credit and debit operations
- Money transfer between users
- Transaction history
- Expense categorization and analytics
- Service discovery using Eureka
- Centralized request routing through API Gateway
- Asynchronous communication using RabbitMQ

---

# ✨ Features

- 🔐 User Registration
- 🔑 User Login
- 🔒 JWT Authentication
- 👤 User Profile Management
- 💰 Wallet Creation
- 💵 Credit Wallet Balance
- 💸 Transfer Money
- 📜 Transaction History
- 📊 Expense Analysis
- 📂 Category-wise Expenses
- 🔄 RabbitMQ Messaging
- 🌐 API Gateway Routing
- 🔍 Eureka Service Discovery
- ⚡ OpenFeign Communication

---

# 🏗️ System Architecture

```
                           React Frontend
                                  │
                                  ▼
                           API Gateway
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        ▼                         ▼                         ▼
  Auth Service             User Service             Wallet Service
        │                                               │
        │                                               ▼
        │                                      Transaction Service
        │
        ▼
     RabbitMQ
        │
        ▼
   User Service

               Eureka Discovery Server
      (Service Registration & Discovery)
```

---

# 🛠 Technologies Used

## Backend

- Java
- Spring Boot
- Spring Security
- Spring Data JPA
- JWT Authentication
- Spring Cloud Gateway
- Eureka Discovery Server
- OpenFeign
- RabbitMQ
- Maven

## Database

- H2 Database

## Frontend

- React.js
- JavaScript
- HTML
- CSS
- Axios

## Development Tools

- IntelliJ IDEA
- Visual Studio Code
- Git
- GitHub
- Postman

---

# 📁 Project Structure

```
Ewallet-final/
│
├── backend/
│   ├── api-gateway (2)/
│   │      └── api-gateway/
│   │
│   ├── auth-service/
│   │      └── auth-service/
│   │
│   ├── eureka-server/
│   │      └── eureka-server/
│   │
│   ├── transaction-service/
│   │      └── transaction-service/
│   │
│   ├── user-service/
│   │      └── user-service/
│   │
│   └── wallet-service/
│          └── wallet-service/
│
├── frontend/
│      └── React-main/
│            └── React-main/
│                  └── frontend-main/
│
├── docs/
│
└── README.md
```

---

# 📋 Prerequisites

Install the following software before running the project.

- Java 17 or above
- Maven
- Node.js
- npm
- RabbitMQ
- Git
- IntelliJ IDEA
- Visual Studio Code

Verify installation:

```bash
java -version
mvn -version
node -v
npm -v
git --version
```

---

# 📥 Clone the Repository

```bash
git clone https://github.com/<your-username>/Ewallet-final.git
```

Navigate to the project:

```bash
cd Ewallet-final
```

---

# ⚙️ Backend Setup

> **Important:** Each microservice is an independent Spring Boot project. Open each inner project (where the `pom.xml` file exists) in IntelliJ IDEA or run it using Maven.

---

## Step 1: Start RabbitMQ

Ensure RabbitMQ Server is running.

RabbitMQ Dashboard:

```
http://localhost:15672
```

Default Credentials

```
Username : guest
Password : guest
```

---

## Step 2: Start Eureka Discovery Server

Project Path

```
backend/eureka-server/eureka-server
```

Run

```
src/main/java/com/ewallet/eureka_server/EurekaServerApplication.java
```

or

```bash
cd backend/eureka-server/eureka-server

mvn clean install

mvn spring-boot:run
```

Eureka Dashboard

```
http://localhost:8761
```

---

## Step 3: Start API Gateway

Project Path

```
backend/api-gateway (2)/api-gateway
```

Run

```
src/main/java/com/ewallet/api_gateway/ApiGatewayApplication.java
```

or

```bash
cd "backend/api-gateway (2)/api-gateway"

mvn clean install

mvn spring-boot:run
```

---

## Step 4: Start Auth Service

Project Path

```
backend/auth-service/auth-service
```

Run

```
src/main/java/com/ewallet/auth_service/AuthServiceApplication.java
```

or

```bash
cd backend/auth-service/auth-service

mvn clean install

mvn spring-boot:run
```

---

## Step 5: Start User Service

Project Path

```
backend/user-service/user-service
```

Run

```
src/main/java/com/ewallet/user_service/UserServiceApplication.java
```

or

```bash
cd backend/user-service/user-service

mvn clean install

mvn spring-boot:run
```

---

## Step 6: Start Wallet Service

Project Path

```
backend/wallet-service/wallet-service
```

Run

```
src/main/java/com/ewallet/wallet_service/WalletServiceApplication.java
```

or

```bash
cd backend/wallet-service/wallet-service

mvn clean install

mvn spring-boot:run
```

---

## Step 7: Start Transaction Service

Project Path

```
backend/transaction-service/transaction-service
```

Run

```
src/main/java/com/ewallet/transaction_service/TransactionServiceApplication.java
```

or

```bash
cd backend/transaction-service/transaction-service

mvn clean install

mvn spring-boot:run
```

---

# 🌐 Frontend Setup

Navigate to the React project

```bash
cd frontend/React-main/React-main/frontend-main
```

Install dependencies

```bash
npm install
```

Start the application

```bash
npm start
```

The application will be available at

```
http://localhost:3000
```

---

# ▶ Running the Application

Start the services in the following order:

1. RabbitMQ
2. Eureka Discovery Server
3. API Gateway
4. Auth Service
5. User Service
6. Wallet Service
7. Transaction Service
8. React Frontend

Once all services are running, open

```
http://localhost:3000
```

to access the application.

---

# 🔄 Application Workflow

1. User registers through the React application.
2. Auth Service validates user credentials.
3. Password is encrypted using BCrypt.
4. JWT Token is generated.
5. Registration details are sent to RabbitMQ.
6. User Service receives the message and creates the user profile.
7. User logs in.
8. API Gateway validates the JWT Token.
9. Wallet operations are routed to Wallet Service.
10. Wallet Service communicates with Transaction Service using OpenFeign.
11. Transaction history is stored and displayed.
12. Expense analytics are generated from categorized transactions.

---

# 🧩 Microservices Description

### Eureka Discovery Server

- Registers all services
- Enables service discovery

### API Gateway

- Single entry point
- JWT validation
- Request routing
- Load balancing

### Auth Service

- Registration
- Login
- Password encryption
- JWT generation

### User Service

- User profile management
- Account information

### Wallet Service

- Wallet creation
- Credit
- Debit
- Balance management

### Transaction Service

- Transaction history
- Expense categorization
- Transaction validation

---

# 🔒 Security

- JWT Authentication
- Spring Security
- BCrypt Password Encryption
- PIN Verification
- Gateway Authentication

---

# ✅ Advantages

- Secure Authentication
- Independent Microservices
- Easy Scalability
- Fast Transactions
- Service Discovery
- API Gateway
- RabbitMQ Messaging
- Expense Analytics
- Modular Architecture

---

# ⚠ Limitations

- Requires RabbitMQ setup
- Internet connection required
- H2 Database is suitable for development only
- Multiple services increase deployment complexity

---

# 🚀 Future Enhancements

- PostgreSQL/MySQL Support
- Docker Deployment
- Kubernetes
- QR Payments
- UPI Integration
- Multi-Factor Authentication
- Mobile Application
- Real-time Notifications
- AI Expense Prediction
- Cloud Deployment

---

# 👨‍💻 Contributors

**Sanjana Vinu**

---

# 📄 License

This project is developed for educational and learning purposes.
