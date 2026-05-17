# E-Commerce Shopping Cart System

A complete e-commerce shopping cart system built with Spring Boot and Spring Security.

## Features

- ✅ **User Authentication & Authorization** - Secure login with Spring Security
- ✅ **Product Management** - Add, update, delete products
- ✅ **Shopping Cart** - Add/remove items, manage quantities
- ✅ **Inventory Management** - Track product stock
- ✅ **Price Calculation** - Automatic total and subtotal calculations
- ✅ **Discount Application** - Apply discounts to cart
- ✅ **Cart Validation** - Validate cart before checkout
- ✅ **Exception Handling** - Comprehensive error handling
- ✅ **REST API** - Complete RESTful API
- ✅ **CORS Support** - Cross-origin request support
- ✅ **Logging** - Detailed application logging

## Technology Stack

- **Java 11+**
- **Spring Boot 2.7.14**
- **Spring Security**
- **Spring Data JPA**
- **Hibernate**
- **Maven**
- **H2 Database** (Development)
- **MySQL** (Production)
- **Lombok**

## Project Structure

```
src/main/java/com/ecommerce/
├── config/           # Configuration classes
├── controller/       # REST Controllers
├── dto/             # Data Transfer Objects
├── entity/          # JPA Entities
├── exception/       # Custom Exceptions
├── mapper/          # DTO Mappers
├── repository/      # Data Access Layer
├── service/         # Business Logic
└── ECommerceApplication.java
```

## Getting Started

### Prerequisites

- Java 11 or higher
- Maven 3.6 or higher
- MySQL (optional, H2 included for development)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/rr3498/E-COMMERCE-SHOPPING-CART-SYSTEM.git
   cd E-COMMERCE-SHOPPING-CART-SYSTEM
   ```

2. **Build the project**
   ```bash
   mvn clean install
   ```

3. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

   The application will start on `http://localhost:8080`

## API Endpoints

### Cart Endpoints

#### Get Cart
```
GET /api/v1/cart
Authorization: Bearer <token>
```

#### Add to Cart
```
POST /api/v1/cart/add
Authorization: Bearer <token>
Content-Type: application/json

{
  "productId": 1,
  "quantity": 2
}
```

#### Remove from Cart
```
DELETE /api/v1/cart/item/{cartItemId}
Authorization: Bearer <token>
```

#### Update Cart Item Quantity
```
PUT /api/v1/cart/item/{cartItemId}/quantity
Authorization: Bearer <token>

?quantity=5
```

#### Clear Cart
```
DELETE /api/v1/cart/clear
Authorization: Bearer <token>
```

#### Get Cart Summary
```
GET /api/v1/cart/summary
Authorization: Bearer <token>
```

#### Apply Discount
```
POST /api/v1/cart/discount
Authorization: Bearer <token>

?discountPercentage=10
```

#### Validate Cart
```
POST /api/v1/cart/validate
Authorization: Bearer <token>
```

## Configuration

### Application Properties

Edit `src/main/resources/application.properties`:

```properties
# Server
server.port=8080

# Database (H2 for development)
spring.datasource.url=jdbc:h2:mem:ecommercedb

# JPA
spring.jpa.hibernate.ddl-auto=update

# Logging
logging.level.com.ecommerce=DEBUG
```

### Security Configuration

Configure Spring Security in `SecurityConfig.java`:
- CORS support
- CSRF protection
- Session management
- Role-based access control

## Entities

### User
- Email, Password (encrypted)
- Personal information (name, phone, address)
- Role (ADMIN, CUSTOMER)
- Account status flags

### Product
- Product code, name, description
- Price, quantity
- Category, image URL
- Active status

### Cart
- User (one-to-one relationship)
- Cart items (one-to-many relationship)
- Total price, total quantity
- Active status

### CartItem
- Product reference
- Quantity, unit price
- Subtotal calculation

## Exception Handling

The application includes comprehensive exception handling:

- `ResourceNotFoundException` - Resource not found errors
- `InsufficientStockException` - Inventory errors
- `GlobalExceptionHandler` - Centralized exception handling

## Security Features

- **Password Encryption** - BCrypt password encoding
- **Role-Based Access Control** - ADMIN and CUSTOMER roles
- **Method Security** - @PreAuthorize annotations
- **CORS Configuration** - Configured for web applications
- **Session Management** - Stateless sessions

## Validation

- Input validation using `@Valid` annotation
- Custom validation rules
- Business logic validation

## Testing

Run tests with:
```bash
mvn test
```

## Database Schema

### Users Table
```sql
CREATE TABLE users (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  first_name VARCHAR(255) NOT NULL,
  last_name VARCHAR(255) NOT NULL,
  phone VARCHAR(20) NOT NULL,
  address VARCHAR(255) NOT NULL,
  city VARCHAR(100) NOT NULL,
  state VARCHAR(100) NOT NULL,
  zip_code VARCHAR(10) NOT NULL,
  role ENUM('ADMIN', 'CUSTOMER') DEFAULT 'CUSTOMER',
  enabled BOOLEAN DEFAULT TRUE,
  account_non_expired BOOLEAN DEFAULT TRUE,
  account_non_locked BOOLEAN DEFAULT TRUE,
  credentials_non_expired BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### Products Table
```sql
CREATE TABLE products (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  product_code VARCHAR(50) NOT NULL UNIQUE,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  price DECIMAL(10, 2) NOT NULL,
  quantity INT NOT NULL,
  category VARCHAR(100) NOT NULL,
  image_url VARCHAR(500),
  active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### Shopping Carts Table
```sql
CREATE TABLE shopping_carts (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  user_id BIGINT NOT NULL UNIQUE,
  total_price DECIMAL(10, 2) DEFAULT 0,
  total_quantity INT DEFAULT 0,
  active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### Cart Items Table
```sql
CREATE TABLE cart_items (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  cart_id BIGINT NOT NULL,
  product_id BIGINT NOT NULL,
  quantity INT NOT NULL,
  unit_price DECIMAL(10, 2) NOT NULL,
  subtotal DECIMAL(10, 2) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (cart_id) REFERENCES shopping_carts(id),
  FOREIGN KEY (product_id) REFERENCES products(id)
);
```

## Future Enhancements

- JWT Token implementation
- Payment gateway integration
- Order management system
- Wishlist functionality
- Product reviews and ratings
- Advanced search and filtering
- Caching layer (Redis)
- API documentation (Swagger/OpenAPI)

## License

This project is licensed under the MIT License.

## Author

**rr3498**

## Support

For issues and questions, please open an issue on GitHub.

---

**Happy Coding! 🚀**
