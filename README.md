# Library Management System

A comprehensive web-based library management system built with Spring Boot, featuring JWT authentication, role-based access control, and book management capabilities.

## 📚 Overview

This Library Management System is designed to streamline library operations by providing a secure, user-friendly platform for managing books, users, and borrowing activities. The system supports different user roles with varying levels of access and provides a RESTful API for all operations.

## ✨ Key Features

- **User Authentication & Authorization**: Secure JWT-based authentication with role-based access control
- **Book Management**: Complete CRUD operations for books with categorization
- **User Management**: User registration, role assignment, and profile management
- **Borrowing System**: Track book loans, returns, and availability status
- **Search Functionality**: Search books by title, author, or category
- **Role-Based Permissions**: Different access levels for admins and regular users
- **RESTful API**: Well-structured REST endpoints for all operations
- **Data Validation**: Comprehensive input validation and error handling

## 🛠️ Technologies Used

### Backend Framework
- **Spring Boot 3.5.3** - Main application framework
- **Spring Security** - Authentication and authorization
- **Spring Data JPA** - Database abstraction layer
- **Spring Web** - RESTful web services

### Database
- **MySQL** - Primary database
- **Hibernate** - ORM framework

### Authentication
- **JWT (JSON Web Tokens)** - Stateless authentication
- **JJWT 0.12.6** - JWT implementation library

### Development Tools
- **Java 17** - Programming language
- **Maven** - Build automation and dependency management
- **Lombok** - Code generation library for reducing boilerplate
- **Bean Validation** - Input validation

## 📋 System Requirements

- **Java**: JDK 17 or higher
- **Maven**: 3.6+ for dependency management and building
- **MySQL**: 8.0+ database server
- **IDE**: IntelliJ IDEA, Eclipse, or VS Code (recommended)

## 🚀 Installation and Setup

### 1. Prerequisites

Ensure you have the following installed:
```bash
# Check Java version
java -version

# Check Maven version
mvn -version

# MySQL should be running on your system
```

### 2. Clone the Repository

```bash
git clone https://github.com/racheli2969/library-management-system.git
cd library-management-system
```

### 3. Database Configuration

1. **Create MySQL Database**:
```sql
CREATE DATABASE jwt_library_schema;
CREATE USER 'library_user'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON jwt_library_schema.* TO 'library_user'@'localhost';
FLUSH PRIVILEGES;
```

2. **Update Database Configuration**:
Edit `src/main/resources/application.properties`:
```properties
spring.application.name=library-management-system

# Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/jwt_library_schema
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update

# Enable SQL logging (optional, for development)
spring.jpa.show-sql=true
```

### 4. Build and Run the Application

```bash
# Install dependencies and build
mvn clean install

# Run the application
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

## 📖 API Documentation

### Authentication Endpoints

#### Login
```http
POST /login
Content-Type: application/json

{
  "username": "user@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "tokenType": "Bearer",
  "expiresIn": 3600
}
```

### Book Management Endpoints

#### Get All Books
```http
GET /books
Authorization: Bearer <token>
```

#### Add New Book (Admin Only)
```http
POST /books
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "isbn": 9780743273565,
  "category": "Fiction"
}
```

#### Search Books
```http
GET /books/search?query=gatsby
Authorization: Bearer <token>
```

#### Borrow Book
```http
POST /books/{bookId}/borrow
Authorization: Bearer <token>
```

#### Return Book
```http
POST /books/{bookId}/return
Authorization: Bearer <token>
```

### User Management Endpoints

#### Assign Role to User (Admin Only)
```http
POST /api/users/{username}/roles/{roleId}
Authorization: Bearer <token>
```

## 🔐 Authentication and Authorization

### JWT Token Usage

All protected endpoints require a valid JWT token in the Authorization header:
```
Authorization: Bearer <your-jwt-token>
```

### User Roles

- **ADMIN**: Full access to all operations including user management and book administration
- **USER**: Can search, borrow, and return books; view personal borrowing history

### Security Features

- Passwords are securely hashed
- JWT tokens have configurable expiration
- Role-based endpoint protection
- Input validation and sanitization

## 📁 Project Structure

```
src/
├── main/
│   ├── java/com/example/librarymanagementsystem/
│   │   ├── config/               # Security and JWT configuration
│   │   │   ├── JwtAuthenticationFilter.java
│   │   │   ├── JwtProperties.java
│   │   │   ├── JwtUtil.java
│   │   │   └── SecurityConfig.java
│   │   ├── controller/           # REST controllers
│   │   │   ├── AuthController.java
│   │   │   ├── BookController.java
│   │   │   └── UserController.java
│   │   ├── dto/                  # Data Transfer Objects
│   │   │   ├── BookDto.java
│   │   │   ├── LoginRequest.java
│   │   │   ├── LoginResponse.java
│   │   │   ├── StandardResponse.java
│   │   │   └── UserDto.java
│   │   ├── entity/               # JPA entities
│   │   │   ├── Book.java
│   │   │   ├── Category.java
│   │   │   ├── Role.java
│   │   │   └── User.java
│   │   ├── exceptions/           # Custom exception handling
│   │   │   ├── GlobalExceptionHandler.java
│   │   │   ├── ResourceConflictException.java
│   │   │   └── ResourceNotFoundException.java
│   │   ├── repository/           # Data access layer
│   │   │   ├── BookRepository.java
│   │   │   ├── RoleRepository.java
│   │   │   └── UserRepository.java
│   │   ├── service/              # Business logic layer
│   │   │   ├── BookService.java
│   │   │   ├── BookServiceImpl.java
│   │   │   ├── UserService.java
│   │   │   └── UserServiceImpl.java
│   │   ├── DataLoader.java       # Initial data setup
│   │   └── LibraryManagementSystemApplication.java
│   └── resources/
│       └── application.properties
└── test/                         # Test classes
```

## 🧪 Development and Testing

### Running Tests

```bash
# Run all tests
mvn test

# Run tests with coverage
mvn clean test jacoco:report
```

### Development Mode

For development, you can enable additional logging and auto-restart:

```bash
# Run with development profile
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

### Code Style

This project uses:
- **Lombok** annotations to reduce boilerplate code
- **Spring Boot** conventions for configuration
- **RESTful** design principles for API endpoints
- **JPA** best practices for data persistence

## 🔧 Configuration

### Application Properties

Key configuration options in `application.properties`:

```properties
# Server Configuration
server.port=8080

# Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/jwt_library_schema
spring.datasource.username=root
spring.datasource.password=password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# JWT Configuration (if applicable)
jwt.secret=your-secret-key
jwt.expiration=86400000
```

## 🤝 Contributing

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add some amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Coding Standards

- Follow Java naming conventions
- Use meaningful variable and method names
- Add appropriate comments for complex logic
- Write unit tests for new features
- Ensure all tests pass before submitting

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

For support and questions:
- Create an issue in the GitHub repository
- Contact the development team

## 🔄 Version History

- **v0.0.1-SNAPSHOT**: Initial development version
  - Basic CRUD operations for books and users
  - JWT authentication implementation
  - Role-based access control
  - MySQL database integration

---

**Built with ❤️ using Spring Boot and modern Java technologies**