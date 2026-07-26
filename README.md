# 🎓 School Management System

![Java](https://img.shields.io/badge/Java-17-orange.svg)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen.svg)
![React](https://img.shields.io/badge/React-19-blue.svg)
![Material UI](https://img.shields.io/badge/Material%20UI-MUI-blue.svg)
![MySQL](https://img.shields.io/badge/MySQL-8.x-blue.svg)
![Vercel](https://img.shields.io/badge/Vercel-Frontend-black.svg)
![Render](https://img.shields.io/badge/Render-Backend-46E3B7.svg)

---

# 📌 Overview

The **School Management System** is a full-stack web application that streamlines academic management through a modern web interface. It enables administrators to manage students, subjects, examinations, marks, and reports efficiently.

The application uses a **React** frontend with **Material UI**, a **Spring Boot REST API** backend, and **MySQL** hosted on **Aiven**. The frontend is deployed on **Vercel**, while the backend is deployed on **Render**, providing a scalable and cloud-based solution.

---

# 🎯 Key Features

- Student Management
- Subject Management
- Examination Management
- Marks Management
- Performance Reports
- RESTful APIs
- Responsive Material UI
- Cloud MySQL Database
- Secure Frontend–Backend Communication
- CRUD Operations
- Cloud Deployment using Render & Vercel

# ✨ Features

The School Management System provides a complete solution for managing academic records through an intuitive and responsive web interface.

## 👨‍🎓 Student Management

- Add new student records
- View all registered students
- Update student information
- Delete student records
- Search and filter students
- Responsive student data table

---

## 📚 Subject Management

- Add and manage subjects
- Edit subject details
- Delete subjects
- View complete subject list

---

## 📝 Examination Management

- Create examination records
- Schedule exams
- Update examination details
- Remove outdated examinations
- View all examinations

---

## 📊 Marks Management

- Assign marks to students
- Update marks
- Delete incorrect entries
- View marks by student
- Calculate academic performance

---

## 📈 Performance Reports

- Generate student performance reports
- View overall academic progress
- Display subject-wise performance
- Easy-to-read dashboard statistics

---

## 🔐 Authentication

- User Login
- User Registration
- Protected Routes
- Session Management
- Logout Functionality

---

## 🎨 User Interface

- Responsive Material UI Design
- Modern Dashboard Layout
- Mobile-Friendly Interface
- Simple Navigation
- Interactive Forms
- Validation Messages

---

## 🔄 CRUD Operations

The application supports complete CRUD functionality for:

- Students
- Subjects
- Examinations
- Marks
- Performance
- Reports

---

## 🌐 REST API Integration

- React communicates with Spring Boot using REST APIs
- Axios handles all HTTP requests
- JSON-based data exchange
- Centralized API configuration

---

## ☁️ Cloud Deployment

- Frontend deployed on **Vercel**
- Backend deployed on **Render**
- Database hosted on **Aiven MySQL**
- Environment variables used for secure configuration

# 🏗️ System Architecture

The application follows a three-tier architecture, separating the presentation layer, business logic, and database for better scalability and maintainability.

```text
                   User
                     │
                     ▼
        React + Material UI Frontend
               (Hosted on Vercel)
                     │
             Axios HTTP Requests
                     │
                     ▼
        Spring Boot REST API Backend
              (Hosted on Render)
                     │
         Spring Data JPA + Hibernate
                     │
                     ▼
            MySQL Database (Aiven)
```

---

# 📂 Project Structure

```text
School-Management-System/
│
├── School-Management-System-Frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── app/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── features/
│   │   ├── layouts/
│   │   ├── pages/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── store/
│   │   ├── theme/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── package.json
│   ├── vite.config.js
│   └── .env
│
├── School-Management-System-Backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── entity/
│   │   │   │   ├── dto/
│   │   │   │   ├── config/
│   │   │   │   └── exception/
│   │   │   │
│   │   │   └── resources/
│   │   │       ├── application.properties
│   │   │       └── static/
│   │
│   ├── pom.xml
│   └── .env
│
└── README.md
```

---

# 📁 Folder Description

| Folder | Description |
|----------|-------------|
| **Frontend** | React application containing UI components and pages |
| **Backend** | Spring Boot REST API project |
| **components** | Reusable UI components |
| **pages** | Application pages and screens |
| **features** | Redux Toolkit slices and business logic |
| **api/services** | Axios configuration and API requests |
| **store** | Redux store configuration |
| **controller** | REST API endpoints |
| **service** | Business logic implementation |
| **repository** | Database access using Spring Data JPA |
| **entity** | MySQL database entities |
| **config** | Security, CORS, and application configuration |
| **resources** | Application properties and configuration files |

---

# 🔄 Application Workflow

```text
User Action
      │
      ▼
React Component
      │
      ▼
Redux Toolkit
      │
      ▼
Axios API Request
      │
      ▼
Spring Boot Controller
      │
      ▼
Service Layer
      │
      ▼
Repository Layer
      │
      ▼
MySQL (Aiven)
      │
      ▼
Response
      │
      ▼
React UI Update
```

# 🛠️ Technology Stack

## Frontend

| Technology | Purpose |
|------------|---------|
| React.js | User Interface Development |
| Vite | Frontend Build Tool |
| Material UI (MUI) | Responsive UI Components |
| Redux Toolkit | State Management |
| React Router DOM | Client-side Routing |
| Axios | REST API Communication |
| React Icons | Application Icons |

---

## Backend

| Technology | Purpose |
|------------|---------|
| Java 17 | Programming Language |
| Spring Boot | REST API Development |
| Spring Data JPA | Database Operations |
| Hibernate | ORM Framework |
| Maven | Dependency Management |

---

## Database

| Technology | Purpose |
|------------|---------|
| MySQL | Relational Database |
| Aiven MySQL | Cloud Database Hosting |

---

## Deployment

| Platform | Purpose |
|----------|---------|
| Vercel | Frontend Deployment |
| Render | Backend Deployment |
| GitHub | Version Control & Source Code |

---

# 📋 Prerequisites

Before running the project, ensure the following software is installed on your system.

| Software | Recommended Version |
|----------|---------------------|
| Java JDK | 17 or above |
| Node.js | 22 LTS or above |
| npm | Latest |
| Maven | 3.9+ |
| Git | Latest |
| MySQL | 8.0+ (Optional for Local Development) |
| VS Code / IntelliJ IDEA | Latest |

---

# 📦 Required Accounts

Create the following free accounts before deployment.

- GitHub
- Vercel
- Render
- Aiven (MySQL)

---

# 📥 Clone the Repository

```bash
git clone <repository-url>

cd School-Management-System
```

---

# ⚙️ Development Tools

Recommended IDEs:

- Visual Studio Code (Frontend)
- IntelliJ IDEA / Eclipse (Backend)
- MySQL Workbench (Database)

Recommended VS Code Extensions:

- ES7+ React Snippets
- Java Extension Pack
- Spring Boot Extension Pack
- Prettier
- ESLint
- Thunder Client / REST Client

# ⚙️ Backend Setup (Spring Boot)

The backend is developed using **Spring Boot** and exposes RESTful APIs for managing students, subjects, examinations, marks, reports, and authentication.

---

## 📁 Backend Project Structure

```text
School-Management-System-Backend/
│
├── src/
│   └── main/
│       ├── java/
│       │   ├── controller/
│       │   ├── service/
│       │   ├── repository/
│       │   ├── entity/
│       │   ├── dto/
│       │   ├── config/
│       │   ├── exception/
│       │   └── SchoolManagementApplication.java
│       │
│       └── resources/
│           ├── application.properties
│           └── static/
│
├── pom.xml
└── mvnw
```

---

# 🚀 Create the Spring Boot Project

You can create the backend project using **Spring Initializr**.

### Project Configuration

| Property | Value |
|----------|-------|
| Project | Maven |
| Language | Java |
| Spring Boot | 3.x |
| Java Version | 17 |
| Packaging | Jar |

---

# 📦 Required Dependencies

Include the following dependencies while creating the project.

- Spring Web
- Spring Data JPA
- MySQL Driver
- Validation
- Lombok *(Optional)*
- Spring Boot DevTools *(Optional)*

---

# ⚙️ Configure Database

Open:

```text
src/main/resources/application.properties
```

### Local MySQL Configuration

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/school_management
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect
```

---

### Aiven MySQL Configuration

```properties
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect
```

> **Note:** Use environment variables in production instead of storing database credentials in the project.

---

# 🗄️ Package Responsibilities

| Package | Purpose |
|---------|---------|
| controller | REST API endpoints |
| service | Business logic |
| repository | Database operations |
| entity | Database entities |
| dto | Request & response objects |
| config | CORS and application configuration |
| exception | Global exception handling |

---

# ▶️ Run the Backend

### Using Maven

```bash
mvn spring-boot:run
```

or

```bash
./mvnw spring-boot:run
```

---

After successful startup, the backend will be available at:

```text
http://localhost:8080
```

If your APIs use a common prefix, for example:

```text
http://localhost:8080/api
```

the React frontend should use that base URL for all API requests.

---

# ✅ Verify Backend

Before starting the frontend, make sure:

- Java 17 is installed.
- Maven dependencies are downloaded successfully.
- MySQL/Aiven database is connected.
- The Spring Boot application starts without errors.
- Required database tables are created automatically.

# 💻 Frontend Setup (React + Vite)

The frontend is built using **React** and **Vite**, providing a fast, responsive, and modern user interface for managing school data.

---

# 📁 Frontend Project Structure

```text
School-Management-System-Frontend/
│
├── public/
├── src/
│   ├── api/
│   ├── app/
│   ├── assets/
│   ├── components/
│   ├── features/
│   ├── layouts/
│   ├── pages/
│   ├── routes/
│   ├── services/
│   ├── store/
│   ├── theme/
│   ├── utils/
│   ├── App.jsx
│   └── main.jsx
│
├── package.json
├── vite.config.js
├── .env
└── index.html
```

---

# 🚀 Create the React Project

Create the frontend using Vite.

```bash
npm create vite@latest School-Management-System-Frontend
```

Choose:

```text
Framework : React
Variant   : JavaScript
```

Navigate into the project:

```bash
cd School-Management-System-Frontend
```

---

# 📦 Install Dependencies

Install all required packages.

```bash
npm install
```

Or install manually:

```bash
npm install react-router-dom
npm install axios
npm install @reduxjs/toolkit
npm install react-redux
npm install @mui/material
npm install @emotion/react
npm install @emotion/styled
npm install @mui/icons-material
npm install react-icons
```

---

# ⚙️ Environment Variables

Create a **.env** file in the project root.

```env
VITE_API_URL=http://localhost:8080/api
```

For production:

```env
VITE_API_URL=https://your-backend.onrender.com/api
```

Access the variable in your application:

```javascript
const API_URL = import.meta.env.VITE_API_URL;
```

---

# 🌐 Configure Axios

Create a reusable Axios instance.

```javascript
import axios from "axios";

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
});

export default api;
```

This allows all API requests to use a single configurable base URL.

---

# 🔄 State Management

Redux Toolkit is used to manage application state.

Typical store modules include:

- Authentication
- Dashboard
- Students
- Subjects
- Examinations
- Marks
- Reports

---

# 🎨 UI Components

Material UI is used to build a responsive interface.

Common components include:

- AppBar
- Drawer
- Cards
- Tables
- Forms
- Buttons
- Dialogs
- Data Grid
- Snackbar
- Icons

---

# ▶️ Run the Frontend

Start the development server.

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:5173
```

---

# ✅ Verify Frontend

Before using the application, ensure:

- Node.js is installed.
- All npm packages are installed.
- `.env` contains the correct backend URL.
- Spring Boot backend is running.
- API requests are successfully received.
- No CORS errors appear in the browser console.

# 🗄️ Database Setup

The backend uses **MySQL** as the relational database. During development, you can use a local MySQL server, while **Aiven MySQL** is recommended for production deployment.

---

# 📌 Option 1: Local MySQL Setup

## Step 1: Create Database

Open MySQL Workbench or MySQL CLI and execute:

```sql
CREATE DATABASE school_management;
```

---

## Step 2: Configure Spring Boot

Update `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/school_management
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect
```

---

## Step 3: Start the Backend

```bash
mvn spring-boot:run
```

Hibernate automatically creates the required tables.

---

# ☁️ Option 2: Aiven MySQL Setup

## Step 1: Create an Aiven Service

1. Sign in to Aiven.
2. Create a new **MySQL** service.
3. Wait until the service status is **Running**.

---

## Step 2: Obtain Connection Details

Copy the following details from the Aiven dashboard:

- Host
- Port
- Database Name
- Username
- Password

---

## Step 3: Configure Spring Boot

Use environment variables instead of hardcoding credentials.

```properties
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect
```

---

# 🔐 Environment Variables

| Variable | Description |
|----------|-------------|
| DB_URL | MySQL connection URL |
| DB_USERNAME | Database username |
| DB_PASSWORD | Database password |

---

# 🧪 Verify Database Connection

After starting the backend:

- Database connection is established.
- Tables are created automatically.
- No SQL connection errors appear in the console.
- CRUD operations work successfully.

# 🔗 Frontend–Backend Integration

The frontend communicates with the Spring Boot backend through REST APIs using **Axios**. All API requests are sent to the backend using a configurable base URL stored in environment variables.

---

# 📁 Frontend Environment Variables

Create a `.env` file in the frontend project root.

### Development

```env
VITE_API_URL=http://localhost:8080/api
```

### Production

```env
VITE_API_URL=https://your-backend-name.onrender.com/api
```

Access the variable anywhere in the application:

```javascript
const API_URL = import.meta.env.VITE_API_URL;
```

---

# 📡 Configure Axios

Create a reusable Axios instance.

```javascript
import axios from "axios";

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  headers: {
    "Content-Type": "application/json",
  },
});

export default api;
```

Use this instance for all API requests.

---

# 🌐 Backend CORS Configuration

Allow requests from the React frontend.

```java
@Configuration
public class CorsConfig {

    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurer() {

            @Override
            public void addCorsMappings(CorsRegistry registry) {
                registry.addMapping("/**")
                        .allowedOrigins(
                            "http://localhost:5173",
                            "https://your-frontend.vercel.app"
                        )
                        .allowedMethods("*")
                        .allowedHeaders("*");
            }
        };
    }
}
```

---

# 🔄 Application Flow

```text
User
   │
   ▼
React Component
   │
   ▼
Axios Request
   │
   ▼
Spring Boot REST API
   │
   ▼
Service Layer
   │
   ▼
Repository Layer
   │
   ▼
MySQL Database
   │
   ▼
JSON Response
   │
   ▼
React UI
```

---

# 🌍 Development & Production URLs

| Environment | Frontend | Backend |
|-------------|----------|----------|
| Development | http://localhost:5173 | http://localhost:8080/api |
| Production | Vercel | Render |

---

# ✅ Integration Checklist

Before running the application, verify:

- Backend server is running.
- Frontend server is running.
- `.env` file contains the correct API URL.
- CORS is configured correctly.
- Backend APIs return successful responses.
- Frontend receives and displays data correctly.

# ▶️ Running the Project Locally

Follow the steps below to run the complete application on your local machine.

---

# Step 1: Clone the Repository

```bash
git clone <repository-url>
```

Navigate to the project directory.

```bash
cd School-Management-System
```

---

# Step 2: Start the Backend

Navigate to the backend folder.

```bash
cd School-Management-System-Backend
```

Install Maven dependencies and run the application.

```bash
mvn clean install
mvn spring-boot:run
```

Backend URL:

```text
http://localhost:8080
```

---

# Step 3: Start the Frontend

Open a new terminal.

Navigate to the frontend folder.

```bash
cd School-Management-System-Frontend
```

Install project dependencies.

```bash
npm install
```

Start the development server.

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

---

# Step 4: Verify Database Connection

Ensure:

- MySQL server is running.
- Database is created.
- Spring Boot connects successfully.
- Required tables are created automatically.

---

# Step 5: Open the Application

Visit the frontend URL:

```text
http://localhost:5173
```

The React application will communicate with the Spring Boot backend and display data stored in the MySQL database.

---

# 📋 Local Development Workflow

```text
Start MySQL
      │
      ▼
Run Spring Boot Backend
      │
      ▼
Run React Frontend
      │
      ▼
Open Browser
      │
      ▼
Test CRUD Operations
```

---

# ✅ Verify the Application

After both servers are running, verify the following:

- Backend starts without errors.
- Frontend loads successfully.
- API requests return data.
- Database operations (Create, Read, Update, Delete) work correctly.
- No CORS or network errors appear in the browser console.

---

# 🧪 Build for Production

### Frontend

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

### Backend

Create the executable JAR file.

```bash
mvn clean package
```

The generated JAR file will be available in:

```text
target/
```

Run the packaged application:

```bash
java -jar target/<application-name>.jar
```