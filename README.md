# Expense Sharing Backend (Splitwise-like System)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="Expense Sharing: equal, exact and percentage split types shown as split bars.">
  </picture>
</p>

A **Splitwise-inspired Expense Sharing Backend** built using **Spring Boot** and **PostgreSQL**. This project allows users to create groups, add members, record shared expenses, split expenses among group members, and view simplified balances (who owes whom and how much).

This project follows **clean layered architecture** and is designed to be **beginner-friendly, interview-ready, and production-aligned**.

---

## 🚀 Tech Stack

* **Backend:** Java 25, Spring Boot 3.5.9
* **Database:** PostgreSQL
* **ORM:** Spring Data JPA (Hibernate)
* **API Testing:** Postman
* **Build Tool:** Maven
* **Architecture:** Monolithic, Layered Architecture

---

## 🏗️ Project Structure

```
expense-sharing
│
├── src/main/java/com/klef/expense_sharing
│   ├── controller        # REST Controllers (API Layer)
│   ├── service           # Business Logic Layer
│   ├── repository        # Data Access Layer (JPA Repositories)
│   ├── entity            # JPA Entities (Database Models)
│   ├── dto               # Request / Response DTOs
│   └── ExpenseSharingApplication.java
│
├── src/main/resources
│   └── application.properties
│
├── pom.xml
├── SystemDesign.jpg      # System Architecture Diagram
├── DataBaseDesign.jpg    # Database ER Diagram
└── README.md
```

---

## 🧩 System Architecture Overview

### 📐 System Architecture Diagram

![System Architecture](SystemDesign.jpg)

### Layered Architecture

```
Client (Postman)
   ↓
Controller Layer
   ↓
Service Layer
   ↓
Repository Layer
   ↓
PostgreSQL Database
```

### Layer Responsibilities

#### 1️⃣ Client Layer

* Postman is used to test and verify all APIs
* Sends HTTP requests and receives JSON responses

#### 2️⃣ Controller Layer

Handles HTTP requests and responses.

Controllers:

* `UserController`
* `GroupController`
* `ExpenseController`
* `BalanceController`

#### 3️⃣ Service Layer

Contains core business logic:

* Expense splitting (EQUAL / EXACT / PERCENTAGE)
* Balance calculation
* Data validation

Services:

* `UserService`
* `GroupService`
* `ExpenseService`
* `BalanceService`

#### 4️⃣ Repository Layer

Handles database operations using Spring Data JPA.

Repositories:

* `UserRepository`
* `GroupRepository`
* `GroupMemberRepository`
* `ExpenseRepository`
* `ExpenseSplitRepository`
* `BalanceRepository`

#### 5️⃣ Database Layer

* PostgreSQL database
* Tables designed using relational modeling

---

## 🗄️ Database Design

### 📐 Database ER Diagram

![Database Design](DataBaseDesign.jpg)

The database schema is designed **exactly according to the implemented JPA entities** in this project.

### Tables (Actual Project Schema)

#### **users**

* `id` (BIGSERIAL, PK)
* `name` (VARCHAR)
* `email` (VARCHAR)

#### **groups**

* `id` (BIGSERIAL, PK)
* `name` (VARCHAR)

#### **group_members**

* `id` (BIGSERIAL, PK)
* `group_id` (FK → groups.id)
* `user_id` (FK → users.id)

> This table represents the **many-to-many relationship** between users and groups.

#### **expenses**

* `id` (BIGSERIAL, PK)
* `amount` (DOUBLE)
* `split_type` (VARCHAR)
* `paid_by` (FK → users.id)
* `group_id` (FK → groups.id)

#### **expense_split**

* `id` (BIGSERIAL, PK)
* `expense_id` (FK → expenses.id)
* `user_id` (FK → users.id)
* `amount_owed` (DOUBLE)

#### **balance**

* `id` (BIGSERIAL, PK)
* `from_user` (FK → users.id)
* `to_user` (FK → users.id)
* `amount` (DOUBLE)

> The **balance** table stores one running amount per (from user, to user) pair. `BalanceService.simplifyBalance` can net opposite balances, but `ExpenseService` does not call it yet.

---

## 🔄 Data Flow Example (Add Expense)

```
POST /expenses
  ↓
ExpenseController
  ↓
ExpenseService (split calculation + balance update)
  ↓
ExpenseRepository / ExpenseSplitRepository / BalanceRepository
  ↓
PostgreSQL
```

---

## 📡 API Endpoints

### User APIs

* `POST /users` → Create user

### Group APIs

* `POST /groups` → Create group
* `POST /groups/{groupId}/members` → Add member to group

### Expense APIs

* `POST /expenses` → Add expense

### Balance APIs

* `GET /balances/user/{userId}` → Balances where the user is the one who owes

---

## 🧪 API Testing (Postman)

All APIs are tested using Postman.

### 🔗 Public Postman Collection

```
https://www.postman.com/nayeemshaik-1572/workspace/expense_sharing~692ddc8b-72ca-459c-96a1-5709845aeaaa/collection/29980217-4347eaca-342a-49ba-8065-cf73f4000636
```

Interviewers can directly verify endpoints using this link.

---

## ▶️ How to Run the Project

### Prerequisites

* JDK 25 (set in `pom.xml`)
* PostgreSQL
* Maven (the project includes `mvnw`)

### Steps

1. Clone the repository and go to the project folder:

   ```bash
   git clone https://github.com/Nayeemshaik29/CredResolve-Assignment.git
   cd CredResolve-Assignment/expense-sharing
   ```
2. Create the PostgreSQL database:

   ```sql
   CREATE DATABASE expense_sharing;
   ```
3. Set your own database user and password in `src/main/resources/application.properties`. The port is `8089`.
4. Run the application:

   ```bash
   ./mvnw spring-boot:run
   ```
5. The API is at `http://localhost:8089`. For example, create a user:

   ```bash
   curl -X POST http://localhost:8089/users -H 'Content-Type: application/json' \
     -d '{"name":"Asha","email":"asha@example.com"}'
   ```

---




## ✅ Project Highlights

* Clean layered architecture
* Proper relational database design
* Balances stored per pair of users (who owes whom)
* Public Postman collection for API verification
* Beginner-friendly yet interview-ready

---

## 📌 Future Enhancements

* Authentication & Authorization (JWT)
* Expense settlement feature
* Pagination & filtering
* Swagger API documentation

---

## Known gaps

- Money amounts are `double`, which can drift by fractions of a cent. `BigDecimal` is the usual fix.
- Netting opposite balances (`simplifyBalance`) is written but not wired into adding an expense.
- `src/main/resources/application.properties` holds the database password as a literal. Use an environment variable and change it if it is in use anywhere.
- There are no unit tests yet, only the default context test.

---

### 👤 Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
