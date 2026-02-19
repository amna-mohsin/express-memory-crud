
# 🚀 Express.js In-Memory CRUD API

A high-performance, lightweight RESTful API built with **Node.js** and **Express.js**. This project implements full **CRUD** functionality using an optimized in-memory data structure, designed for rapid testing and development without the overhead of a traditional database.

##  Features

### API Capabilities

* **Full CRUD Support**: Create, Read, Update, and Delete data seamlessly.
* **JSON Powered**: Native support for accepting and returning structured JSON data.
* **In-Memory Storage**: Uses a fast local array for data persistence during the server session.
* **RESTful Architecture**: Follows standard HTTP method conventions and status codes.

### Technical Implementation

* **Dynamic Routing**: URL parameter handling for fetching and modifying specific records.
* **Error Handling**: Built-in 404 logic for missing resources.
* **Express Middleware**: Utilizes `express.json()` for seamless request body parsing.

---

## API Endpoints & Testing

### 1. Read Data (GET)

Fetches the complete list of users stored in memory.

* **URL**: `http://localhost:3000/users`
* **Method**: `GET`
* **Response**: `200 OK`
* **Postman View**:

<img width="722" height="449" alt="Screenshot from 2026-02-19 12-58-18" src="https://github.com/user-attachments/assets/0aa31790-e9b8-478c-a12f-779c7c7eeb1f" />


### 2. Create Data (POST)

Adds a new user to the system.

* **URL**: `http://localhost:3000/users`
* **Method**: `POST`
* **Body**: `{"name": "Hania"}`
* **Response**: `201 Created`
* **Postman View**:

<img width="722" height="449" alt="Screenshot from 2026-02-19 12-59-56" src="https://github.com/user-attachments/assets/8a135815-efc4-4086-958b-a934dce5da82" />


### 3. Update Data (PUT)

Modifies an existing user's details by their ID.

* **URL**: `http://localhost:3000/users/:id`
* **Method**: `PUT`
* **Body**: `{"name": "Amna"}`
* **Response**: `200 OK`
* **Postman View**:

<img width="722" height="449" alt="Screenshot from 2026-02-19 13-00-32" src="https://github.com/user-attachments/assets/83a21288-1054-4348-a33b-fd41cb5e39a6" />


### 4. Delete Data (DELETE)

Removes a specific user from the memory array.

* **URL**: `http://localhost:3000/users/:id`
* **Method**: `DELETE`
* **Response**: `200 OK`
* **Postman View**:

<img width="722" height="449" alt="Screenshot from 2026-02-19 13-01-36" src="https://github.com/user-attachments/assets/be12ad62-012c-4386-b5af-d9af6abc8230" />


---

## Postman Guide for Testing

### 1. Setup

1. **Download Postman**: [postman.com/downloads](https://www.postman.com/downloads/)
2. **Launch**: Open Postman on your OS (Windows/Mac/Linux).
3. **Start Server**: Ensure your terminal is running `node index.js`.

### 2. Testing Procedures

* **GET (All Users)**: Set method to **GET** → URL: `http://localhost:3000/users` → Click **Send**.
* **GET (By ID)**: Set method to **GET** → URL: `http://localhost:3000/users/1` → Click **Send**.

* **POST (Create)**:
1. Method: **POST**
2. URL: `http://localhost:3000/users`
3. Tab: **Body** → **raw** → Select **JSON**.
4. Data: `{"name": "Charlie"}`


* **PUT (Update)**:
1. Method: **PUT**
2. URL: `http://localhost:3000/users/2`
3. Tab: **Body** → **raw** → Select **JSON**.
4. Data: `{"name": "Bobby"}`


* **DELETE**: Method: **DELETE** → URL: `http://localhost:3000/users/1` → Click **Send**.

---

## 🚀 Getting Started

### Installation

1. **Prepare Folder**:
```bash
mkdir express-memory-crud
cd express-memory-crud

```


2. **Install**:
```bash
npm init -y
npm install express

```


3. **Run**:
```bash
node index.js

```



---

## 🛠 Tech Stack

* **Runtime**: Node.js
* **Framework**: Express.js
* **Testing**: Postman
* **Data Store**: JavaScript Array (In-Memory)

---

## Final Output State

After performing all operations and deleting records, the final state of the API is captured below:

**Final GET Request after Deletion:**
<img width="817" height="300" alt="image" src="https://github.com/user-attachments/assets/3fe1ea5f-b5c9-42eb-8d88-d86dec47a0c9" />


---

## Owner

* Developed by **Amna Mohsin**
* Connect on [LinkedIn](https://www.linkedin.com/in/amna-m98/)

---

## License

This project is **open-source** and free to use.
