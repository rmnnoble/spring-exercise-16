# Exercise 16 - First two Spring Framework apps

Author: Ramin Sharifli

This repository contains two Spring Boot applications.

## 1. first-project-java-spring

### Description

A simple web application with one controller. It returns a plain text message on `/` and renders an HTML page with a personalised greeting and an image on `/greeting`.

### Technologies

- Java 17
- Spring Boot 3.2.5 (Spring Web)
- Thymeleaf
- Maven

### Endpoints

| Method | URL | Result |
|---|---|---|
| GET | `/` | Plain text welcome message |
| GET | `/greeting` | Page with "Hello, World!" |
| GET | `/greeting?name=Ramin` | Page with "Hello, Ramin!" |

### Screenshots

**Welcome message**

![Welcome message](screenshots/01-hello.png)

**Default greeting**

![Default greeting](screenshots/02-greeting-default.png)

**Greeting with a name**

![Greeting with a name](screenshots/03-greeting-name.png)

## 2. First-Rest-Api-Spring

### Description

A REST API for managing products. A product has an `id` and a `name`. The API can create, read, update and delete products. Data is stored in an in-memory H2 database, so it is lost when the application stops. A request for a product that does not exist returns `404 Not Found`.

### Technologies

- Java 17
- Spring Boot 3.2.5 (Spring Web, Spring Data JPA)
- Hibernate
- H2 in-memory database
- Swagger UI (springdoc-openapi 2.5.0)
- Maven

### Endpoints

| Method | URL | Description | Success status |
|---|---|---|---|
| POST | `/api/v1/products` | Create product | 201 |
| GET | `/api/v1/products/{id}` | Find product by id | 200 |
| GET | `/api/v1/products` | Find all products | 200 |
| PUT | `/api/v1/products/{id}` | Update product | 200 |
| DELETE | `/api/v1/products/{id}` | Delete product | 204 |

Example request body for POST and PUT:

```json
{ "name": "Laptop" }
```

### Screenshots

**Swagger UI overview**

![Swagger UI](screenshots/04-swagger.png)

**Create a product**

![Create product](screenshots/05-create.png)

**Find a product by id**

![Find product by id](screenshots/06-find-by-id.png)

**Find all products**

![Find all products](screenshots/07-find-all.png)

**Update a product**

![Update product](screenshots/08-update.png)

**Delete a product**

![Delete product](screenshots/09-delete.png)

**Product not found**

![Product not found](screenshots/10-not-found.png)

**H2 console**

![H2 console](screenshots/11-h2-console.png)

## How to run

Both applications use port 8080, so run one at a time.

1. Open the application folder in IntelliJ IDEA as a Maven project.
2. Run `FirstProjectJavaSpringApplication` or `FirstRestApiSpringApplication`.
3. Open one of the addresses below.

- First application: <http://localhost:8080/>
- Swagger UI: <http://localhost:8080/swagger-ui/index.html>
- H2 console: <http://localhost:8080/console/> (JDBC URL `jdbc:h2:mem:testdb`, user `sa`, empty password)
