# 🟦 Project: Python Full-Stack User CRUD with REST API, Web UI, and Automated Testing

## 📌 Project Goal

The goal of this project is to build a **Python-based frontend and backend stack** that demonstrates a complete CRUD (Create, Read, Update, Delete) workflow for user management. The solution provides a REST API, a lightweight web interface, and automated testing for both frontend and backend services.

This project is designed as a **private distribution** and follows best practices for error handling, code documentation, and modular design.

---

## 📌 Solution Architecture

* **Development Language:** Python
* **Libraries Used:**

  * `Flask` – REST API & Web interface
  * `pymysql` – Database connectivity (MySQL)
  * `requests` – REST API client for testing
  * `json` – JSON request/response handling
  * `selenium` – Web UI automation testing (WebDriver)

---

## 📌 General Guidelines

* All code blocks are protected with **error handling** where necessary.
* Each method is documented with **docstrings and inline comments**.
* Implementation follows the **specifications document** provided.

---

## 📌 High-Level System Diagram

```
        ┌────────────┐         ┌───────────────┐
        │  Web App   │ <-----> │   REST API    │ <-----> MySQL Database
        │ (Flask UI) │         │ (Flask + DB)  │
        └────────────┘         └───────────────┘
               ▲                          ▲
               │                          │
         Selenium UI Test           API + DB Tests
```

---

## 📌 REST API (rest\_app.py)

**Gateway:** `127.0.0.1:5000/users/<USER_ID>`

Supported methods:

1. **POST** → Create new user

   * Payload: `{ "user_name": "<USER_NAME>" }`
   * Inserts into DB with given ID (unique).
   * Success:

     ```json
     { "status": "ok", "user_added": "john" }
     ```
   * Error:

     ```json
     { "status": "error", "reason": "id already exists" }
     ```

2. **GET** → Retrieve user by ID

   * Example: `127.0.0.1:5000/users/1`
   * Success:

     ```json
     { "status": "ok", "user_name": "john" }
     ```
   * Error:

     ```json
     { "status": "error", "reason": "no such id" }
     ```

3. **PUT** → Update existing user’s name

   * Payload: `{ "user_name": "george" }`
   * Success:

     ```json
     { "status": "ok", "user_updated": "george" }
     ```

4. **DELETE** → Delete user by ID

   * Success:

     ```json
     { "status": "ok", "user_deleted": 1 }
     ```

---

## 📌 Database (db\_connector.py)

* **Engine:** Remote MySQL service

* **Table:** `users`

* **Schema:**

  ```sql
  CREATE TABLE users (
      user_id INT PRIMARY KEY NOT NULL,
      user_name VARCHAR(50) NOT NULL,
      creation_date VARCHAR(50)
  );
  ```

* Example:

  | user\_id | user\_name | creation\_date      |
  | -------- | ---------- | ------------------- |
  | 1        | John       | 2020-08-01 13:10:36 |
  | 2        | Jack       | 2021-01-02 10:04:10 |

---

## 📌 Web Interface (web\_app.py)

**Gateway:** `127.0.0.1:5001/users/get_user_data/<USER_ID>`

* Displays user name in **HTML format** with testable locators.
* Example:

  ```html
  <h1 id="user">John</h1>
  ```
* On error:

  ```html
  <h1 id="error">no such user: 99</h1>
  ```

---

## 📌 Testing Modules

### 🔹 Frontend Testing (`frontend_testing.py`)

* Uses Selenium WebDriver
* Navigates to Web UI with a valid user ID
* Verifies user name element exists & prints it

### 🔹 Backend Testing (`backend_testing.py`)

* Sends POST request to add user
* Sends GET request to validate creation
* Confirms DB entry exists in `users` table

### 🔹 Combined Testing (`combined_testing.py`)

* Posts new user via REST API
* Validates response via GET
* Verifies DB entry with PyMySQL
* Opens Web UI with Selenium and checks correct name is displayed
* Any failure raises:

  ```python
  raise Exception("test failed")
  ```

---

## 📌 Extras (Optional Enhancements)

* **PyDoc** → Generate HTML documentation
* **Prepared statements** for secure MySQL queries
* Store **creation\_date** as `DATETIME` instead of `VARCHAR`
* Add **config table** in DB for storing:

  * API Gateway URL
  * Browser type (e.g., Chrome)
  * Default test user
* Auto-resolve duplicate IDs by assigning a free fallback ID (e.g., 999).
* Use **PyPika query builder** for database abstraction.

