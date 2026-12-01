# ShopSmart AI – AI-Powered E-Commerce Platform

ShopSmart AI is a full-stack e-commerce web application designed to provide a modern and intelligent online shopping experience. It combines secure user authentication, product management, shopping cart functionality, and an AI-powered shopping assistant.

The application uses a React-based frontend and a Java Spring Boot backend, with MySQL for data persistence. It also integrates Spring AI with Ollama to provide conversational shopping assistance using locally hosted AI models.

## Project Overview

ShopSmart AI is designed to demonstrate the development of a modern e-commerce application using Java full-stack technologies and AI integration.

The platform supports two main user roles:

- **Customer:** Can register, log in, browse products, manage a shopping cart, and interact with the AI shopping assistant.
- **Administrator:** Can manage product information through protected administrative functionality.

## Key Features

### 1. User Authentication
- Customer registration and login.
- Secure password encryption.
- JWT-based authentication.
- Role-based authorization.
- Protected application endpoints.

### 2. Product Management
- Browse available products.
- View individual product details.
- Create new products.
- Update existing product information.
- Delete products through administrative functionality.

### 3. Shopping Cart
- Add products to the shopping cart.
- View cart contents.
- Remove products from the cart.
- Maintain cart information for authenticated users.

### 4. AI Shopping Assistant
- Conversational AI integration.
- Shopping-related assistance.
- Product discovery support.
- Integration with locally hosted language models through Ollama.

### 5. Frontend Interface
- Responsive React application.
- TypeScript-based frontend development.
- Tailwind CSS styling.
- Dedicated authentication, shopping cart, and AI assistant interfaces.

### 6. API Documentation
- RESTful API development.
- Swagger / OpenAPI documentation.
- Organized backend endpoints.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Java 21 |
| Backend Framework | Spring Boot |
| Security | Spring Security |
| Authentication | JWT, BCrypt |
| ORM | Spring Data JPA, Hibernate |
| Database | MySQL 8 |
| Database Migration | Flyway |
| Build Tool | Apache Maven |
| Frontend | React 18 |
| Frontend Language | TypeScript |
| Styling | Tailwind CSS |
| AI Integration | Spring AI |
| Local AI Runtime | Ollama |
| API Documentation | Swagger / OpenAPI |
| Version Control | Git, GitHub |

## Application Architecture

The application follows a layered architecture that separates frontend presentation, backend business logic, security, and database operations.

### Frontend
The React frontend provides the user interface and communicates with the backend through REST APIs.

### Backend
The Spring Boot backend handles:
- HTTP requests and responses.
- Application business logic.
- User authentication and authorization.
- Product and shopping cart operations.
- AI assistant integration.

### Database
MySQL stores application information, while Spring Data JPA manages database interactions and Flyway handles schema migrations.

### AI Integration
Spring AI connects the backend with Ollama to support conversational AI functionality.

## Project Structure

```text
ShopSmart-AI/
│
├── backend/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       └── resources/
│   └── pom.xml
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── scripts/
│   └── Development setup scripts
│
└── README.md
```

## Installation and Setup

### Prerequisites
- Java Development Kit 21
- Apache Maven
- Node.js and npm
- MySQL Server 8
- Git
- Ollama (optional, for AI functionality)



### Configure the Database

Start your local MySQL Server and configure the application database using the project's development setup instructions.

### Run the Application

For Windows PowerShell, use the provided development startup script:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\scripts\start-dev.ps1
```

The script helps launch the backend and frontend development environments.

## Application Modules

| Module | Description |
|---|---|
| Authentication | User registration, login, and access control |
| Product Management | Product browsing and administration |
| Shopping Cart | Cart operations and item management |
| AI Assistant | Conversational shopping assistance |
| Database | Persistent application data management |
| API Documentation | REST API documentation |

## Future Enhancements

- Complete order placement and order history.
- Payment gateway integration.
- Product reviews and ratings.
- Wishlist functionality.
- Advanced product search and filtering.
- Inventory and stock management.
- Personalized AI product recommendations.
- AI-powered product search.
- Admin dashboard and sales analytics.
- Email notifications and order updates.
- Unit and integration testing.
- Cloud deployment.

## Learning Objectives

This project demonstrates practical experience with:

- Java and Spring Boot development.
- RESTful API design and development.
- Spring Security and JWT authentication.
- Role-based access control.
- MySQL database integration.
- Hibernate and Spring Data JPA.
- Database migration using Flyway.
- React and TypeScript development.
- Frontend and backend integration.
- AI integration using Spring AI.
- Git and GitHub version control.

## Project Status

**MVP / Development**

ShopSmart AI provides a development foundation for authentication, product management, shopping cart operations, and AI chat integration.

Additional e-commerce capabilities, including complete payment processing, order management, reviews, and production-grade testing, are planned for future development.

⭐ If you find this project interesting, consider giving the repository a star!
