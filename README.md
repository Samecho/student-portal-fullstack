# Full-Stack Student Information System

A modern web application for managing student records, built with a **React** frontend and a **Spring Boot** backend. This project demonstrates a complete CRUD implementation, RESTful API design, and database persistence.

## 🛠️ Tech Stack

### Frontend

* **React.js:** Functional components and Hooks (`useState`, `useEffect`) for state management.
* **Tailwind CSS:** Responsive UI design and utility-first styling.
* **React Router:** Client-side routing for seamless navigation.
* **Axios:** Handling asynchronous API requests to the backend.

### Backend

* **Java Spring Boot:** Robust framework for building the REST API.
* **Spring Data JPA:** Abstracting the data access layer for MySQL interactions.
* **Hibernate:** ORM for mapping Java objects to database tables.
* **MySQL:** Relational database for persistent storage.

## ✨ Key Features

* **Complete CRUD:** Add, View, Update, and Delete student records.
* **Form Validation:** Frontend and backend validation to ensure data integrity.
* **RESTful Design:** Clean API endpoints following standard HTTP methods.
* **Responsive Design:** Fully optimized for mobile and desktop viewing.

## 🚀 Getting Started

### Backend Setup

1. Ensure you have **JDK 17+** and **Maven** installed.
2. Create a MySQL database named `student_db`.
3. Update `src/main/resources/application.properties` with your MySQL credentials.
4. Run the application:
```bash
mvn spring-boot:run

```



### Frontend Setup

1. Navigate to the frontend directory.
2. Install dependencies:
```bash
npm install

```


3. Start the development server:
```bash
npm start

```



## 📝 Learning Objectives

This project was developed to practice:

* Integrating a React frontend with a Spring Boot backend.
* Implementing the **DAO (Data Access Object) pattern** using Spring Data JPA.
* Managing state across multiple components in a React application.
* Handling Cross-Origin Resource Sharing (CORS) between different ports.

---

## Part 4: Upload to your GitHub

1. Go to your GitHub and create a **new empty repository** named `student-portal-fullstack`.
2. Copy the URL of your new repo.
3. In your terminal (inside the project folder), run:
```powershell
git remote add origin https://github.com/YourUsername/student-portal-fullstack.git
git branch -M main
git push -u origin main
