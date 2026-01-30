# User Management CRUD API

A beginner-friendly backend project built using **Node.js, Express, and PostgreSQL**. This project demonstrates how to create simple REST APIs with basic CRUD (Create, Read, Update, Delete) operations. It is designed for freshers who want to understand backend fundamentals and API development.

---

## 📌 Project Overview

This project provides APIs to manage users. You can:

* Add a new user
* Get all users
* Get a user by ID
* Update user details
* Delete a user

The APIs follow REST principles and return JSON responses. All endpoints are tested using Postman.

---

## 🛠 Tech Stack

* **Node.js** – Backend runtime
* **Express.js** – Web framework
* **PostgreSQL** – Relational database
* **JavaScript** – Programming language
* **Postman** – API testing tool

---

## 📂 Project Structure

```
project-root/
│
├── src/
│   ├── routes/        # API routes
│   ├── controllers/   # Request handling logic
│   ├── db/            # Database connection
│   └── index.js       # Entry point
│
├── package.json
├── .env
└── README.md
```

---

## ⚙️ Setup Instructions

### 1. Clone the Repository

```bash
git clone <repository-url>
cd user-management-crud-api
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory and add:

```
PORT=3000
DB_HOST=localhost
DB_USER=postgres
DB_PASSWORD=your_password
DB_NAME=userdb
```

---

## 🗄 Database Setup

Create a PostgreSQL database and a `users` table:

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(100),
  age INT
);
```

---

## ▶️ Run the Project

```bash
npm start
```

Server will run on:

```
http://localhost:3000
```

---

## 🔗 API Endpoints

### Create User

**POST** `/users`

```json
{
  "name": "John",
  "email": "john@example.com",
  "age": 25
}
```

### Get All Users

**GET** `/users`

### Get User by ID

**GET** `/users/:id`

### Update User

**PUT** `/users/:id`

### Delete User

**DELETE** `/users/:id`

---

## 🧪 API Testing

All APIs are tested using **Postman** by sending HTTP requests and verifying responses and status codes.

---

## 🎯 Learning Outcomes

* Understanding backend project structure
* Building RESTful APIs
* Performing CRUD operations
* Connecting Node.js with PostgreSQL
* Testing APIs using Postman

---

## 👨‍💻 Author

**Md Afak Alam**
Entry-Level Backend Developer

---

## 📌 Note

This is a beginner-level project created for learning purposes and interview preparation.
