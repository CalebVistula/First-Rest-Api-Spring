# Products REST API with Spring Boot

**Author:** Mugisha Nkwaya Caleb  
**Student ID:** 77853  
**Group:** 5  
**Course:** Java Programming (Vistula University), Exercise 16, Task 2  
**Lecturer:** mgr inż. Dominik Bielecki

---

## Description

A **REST API for managing products**, built with Spring Boot. It supports the full **CRUD** cycle (Create, Read, Update, Delete) over HTTP with JSON.

Main features:

- **Layered architecture**: separate packages for the API (controller, request and response DTOs), domain, repository, service and support classes.
- **Interactive API documentation** with **Swagger UI** (SpringDoc OpenAPI).
- **Global exception handling**: requesting a product that does not exist returns a clean **404** JSON message instead of a 500 stack trace.
- **Database persistence** with **Spring Data JPA** and an in-memory **H2** database, inspectable through the H2 web console.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| **Java 27** | Programming language |
| **Spring Boot 4.1.3** | Application framework with auto-configuration and embedded Tomcat |
| **Spring Web MVC** | REST controller (`@RestController`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`) |
| **Spring Data JPA + Hibernate** | Object-relational mapping and the `JpaRepository` |
| **H2 Database** | In-memory SQL database, with the H2 web console |
| **SpringDoc OpenAPI (Swagger UI) 3.2.1** | Automatic API documentation and testing UI |
| **Jackson** | JSON serialisation and deserialisation |
| **Spring Boot DevTools** | Automatic restart during development |
| **Maven** | Build tool and dependency management (with Maven Wrapper) |
| **IntelliJ IDEA, Git and GitHub** | Development environment and version control |

---

## API Endpoints (Use Cases)

Base URL: `http://localhost:8080/api/v1/products`

| Method | URL | Description | Success | Error |
|---|---|---|---|---|
| `POST` | `/api/v1/products` | Create a product | **201 Created** | |
| `GET` | `/api/v1/products` | Get all products | **200 OK** | |
| `GET` | `/api/v1/products/{id}` | Get one product by id | **200 OK** | **404 Not Found** |
| `PUT` | `/api/v1/products/{id}` | Update a product's name | **200 OK** | **404 Not Found** |
| `DELETE` | `/api/v1/products/{id}` | Delete a product | **204 No Content** | **404 Not Found** |

Example request body (POST):
```json
{ "name": "one" }
```

Example request body (PUT):
```json
{ "name": "oneAfterUpdate", "id": 1 }
```

Example error response (404):
```json
{ "message": "Product with 2 not found" }
```

---

## Project Structure

```
src/main/java/pl/edu/vistula/firstrestapispring
├── FirstRestApiSpringApplication.java        # main class + OpenAPI info
├── product
│   ├── api
│   │   ├── ProductController.java            # REST endpoints
│   │   ├── request
│   │   │   ├── ProductRequest.java           # input DTO
│   │   │   └── UpdateProductRequest.java     # input DTO for PUT
│   │   └── response
│   │       └── ProductResponse.java          # output DTO
│   ├── domain
│   │   └── Product.java                      # JPA entity (table "products")
│   ├── repository
│   │   └── ProductRepository.java            # extends JpaRepository<Product, Long>
│   ├── service
│   │   └── ProductService.java               # business logic
│   └── support
│       ├── ProductMapper.java                # entity <-> DTO conversion
│       ├── ProductExceptionSupplier.java     # creates ProductNotFoundException
│       ├── ProductExceptionAdvisor.java      # @ControllerAdvice, returns 404
│       └── exception
│           └── ProductNotFoundException.java
└── shared
    └── api
        └── response
            └── ErrorMessageResponse.java     # JSON error body
```

**Request flow:** `Controller → Service → Repository → H2 database`, with `ProductMapper` converting between the `Product` entity and the request/response DTOs.

---

## Configuration (`application.properties`)

```properties
spring.h2.console.enabled=true
spring.h2.console.path=/console/
spring.datasource.url=jdbc:h2:mem:testdb
logging.level.org.hibernate.SQL=DEBUG
```

---

## How to Run

1. Clone the repository:
   ```
   git clone https://github.com/CalebVistula/First-Rest-Api-Spring.git
   ```
2. Run `FirstRestApiSpringApplication` in IntelliJ IDEA, or from the terminal:
   ```
   ./mvnw spring-boot:run
   ```
3. Open:
   - **Swagger UI:** http://localhost:8080/swagger-ui/index.html
   - **OpenAPI JSON:** http://localhost:8080/v3/api-docs
   - **H2 console:** http://localhost:8080/console (JDBC URL `jdbc:h2:mem:testdb`, user `sa`, empty password)

> The database is in memory, so the data is reset every time the application restarts.

---

## Screenshots

### 1. Swagger UI: all five endpoints
![Swagger overview](screenshots/01-swagger-overview.png)

### 2. Layered project structure in IntelliJ IDEA
![Project structure](screenshots/02-project-structure.png)

### 3. Create a product (`POST`) → 201 Created
![POST one](screenshots/03-post-create-one.png)

### 4. Create a second product (`POST`) → 201 Created
![POST two](screenshots/04-post-create-two.png)

### 5. Get all products (`GET /api/v1/products`) → 200 OK
![GET all](screenshots/05-get-all.png)

### 6. Update a product (`PUT /api/v1/products/1`) → 200 OK
The product with id `1` was renamed (here with Swagger's default value `"string"`).

![PUT](screenshots/06-put-update.png)

### 7. Delete a product (`DELETE /api/v1/products/2`) → 204 No Content
![DELETE](screenshots/07-delete-204.png)

### 8. Exception handling: product not found → 404 with a JSON message
![404](screenshots/08-get-not-found-404.png)

### 9. H2 console: table `PRODUCTS` after creating two products
![H2 after create](screenshots/09-h2-after-create.png)

### 10. H2 console: after the update (row 1 renamed)
![H2 after update](screenshots/10-h2-after-update.png)

### 11. H2 console: after the delete (row 2 removed)
![H2 after delete](screenshots/11-h2-after-delete.png)

### 12. Calling the API from PowerShell (`Invoke-WebRequest`) → 201 Created
![PowerShell POST](screenshots/12-powershell-post.png)
