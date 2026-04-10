# Postman API Guide

## 📌 Overview

This Postman collection is created to test and document the Creator’s Platform API. It includes all endpoints required to perform authentication and CRUD operations on content.

---

## ⚙️ Setup Instructions

1. Open Postman Desktop App
2. Import the collection file:

   * `postman_collection.json`
3. Import the environment file:

   * `local_environment.json`
4. Select the environment:

   * **Local Development**

---

## 🌐 Environment Variables

| Variable  | Description                                           |
| --------- | ----------------------------------------------------- |
| baseURL   | Base URL of the API (e.g., http://localhost:5000/api) |
| authToken | JWT token (automatically stored after login/register) |
| creatorId | Stored after creating a creator                       |
| postId    | Stored after creating a post                          |

---

## 🔐 Authentication

All protected routes require:

Authorization: Bearer {{authToken}}

The token is automatically saved using Postman test scripts after Register/Login.

---

## 📂 Collection Structure

```
Creator's Platform API
├── Health
│   └── Health Check
│
├── Auth
│   ├── Register User
│   └── Login User
│
└── Posts
    ├── Create Creator
    ├── Get All Posts
    ├── Create Post
    ├── Update Post
    └── Delete Post
```

---

## ▶️ Order of Execution

Run requests in the following order:

1. Register User
2. Login User
3. Create Creator
4. Get All Posts
5. Create Post
6. Update Post
7. Delete Post

---

## 🧪 Test Scripts

Basic test scripts are added to validate:

* Status codes (200, 201, 204)
* Response structure
* Automatic saving of:

  * `authToken`
  * `creatorId`
  * `postId`

These tests help ensure the API is working correctly and simulate basic automated testing.

---

## 💡 Notes

* Ensure the backend server is running before testing.
* Do not restart the server between requests, as tokens may become invalid.
* All requests use `{{baseURL}}` for flexibility.
* Environment variables are used to simplify testing and avoid hardcoding values.

---

## 🎯 Purpose

This collection demonstrates:

* API testing using Postman
* Handling authentication with JWT
* Using environment variables
* Writing basic test scripts
* Organizing and documenting APIs professionally
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------