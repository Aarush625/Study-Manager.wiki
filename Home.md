# 📚 Todo & Book Tracker with MongoDB and Custom Express.js API

This project is a personal productivity tool combining a todo list and a book logging application. It features a robust backend built with Express.js, a MongoDB database for data persistence, and a custom-built authentication system with password hashing for secure user management. The entire application comprises approximately 4162 lines of meticulously crafted code.

## ✨ Features

* **📝 Todo List:**
    * Create, read, update, and delete tasks.
    * Mark tasks as completed.
    * Organize tasks efficiently.
* **📖 Book Logging:**
    * Add books with details like title, author, and status (e.g., "To Read," "Reading," "Finished").
    * Track your reading progress.
    * Maintain a digital library of your books.
* **💾 MongoDB Integration:**
    * Utilizes MongoDB for persistent storage of todo tasks and book information.
* **⚙️ Custom Express.js API:**
    * All backend logic and API endpoints are developed from scratch using Express.js.
    * Provides a well-structured and efficient API for the frontend to interact with.
* **🔒 Custom Authentication System:**
    * Secure user registration and login.
    * Implements password hashing for enhanced security of user credentials.

## 🚀 Technologies Used

* **Backend:** Node.js, Express.js
* **Database:** MongoDB
* **Security:** Password Hashing

## Endpoints

Here are some example API endpoints you might find in this application:

* `POST /registeruser`: Register a new user.
* `POST /loginuser`: Log in an existing user and receive an authentication token.
* `GET /getTodos`: Get all todo tasks for the authenticated user.
* `POST /addTodo`: Create a new todo task.
* `DELETE /deleteTodo`: Delete a todo task.

**(Note:** This is a general example; the actual endpoints and their functionalities might differ in your specific implementation.)

## 🤝 Contributing

As this is a personal project, contributions are not currently being actively solicited. However, feel free to reach out if you have any suggestions or feedback!

## 🧑‍💻 Author

[Aarush A. Ranjan]