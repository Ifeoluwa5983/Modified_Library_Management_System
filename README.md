# Library Management System (Modified)

A Spring Boot REST API for managing libraries, the books they hold and their readers, backed by MySQL. It is set up to deploy to Heroku (Procfile, `system.properties` and the Heroku Maven plugin).

## Features

- Libraries: create, list, find by id, update and delete
- Books: create, list, find by id, update (availability and library) and delete
- Readers: create, list, find by id, update and delete
- Each book can belong to a library, and a library has a list of books
- Custom exceptions for invalid entities and missing records
- Repository, service and controller tests (`src/test`) using `@SpringBootTest` and MockMvc

Known issue: in the controllers, the error responses for failed requests are built but not returned, so failed calls still reply with a success status.

## Tech stack

- Java 11
- Spring Boot 2.4 (Web, Data JPA, Thymeleaf starter)
- MySQL (MySQL Connector/J), with `spring.jpa.hibernate.ddl-auto=update`
- Lombok
- JUnit 5, Spring REST Docs MockMvc
- Maven (wrapper included), Heroku Maven plugin

## Project structure

```
src/main/java/com/library/libraryManagementSystem/
  data/model/          Book, Library, Reader entities and the IsAvailable enum
  data/repository/     Spring Data JPA repositories
  data/exception/      Custom exceptions
  service/             Book, Library and Reader services
  web/controllers/     REST controllers
src/main/resources/
  application.properties   Database connection settings
  db/setup_db.sql          Creates the MySQL user and the librarydb database
  db/insert.sql            Clears the book and library tables (used by tests)
```

## Data model

| Entity | Fields |
|--------|--------|
| `Library` | id, name, books |
| `Book` | id, title, author, isAvailable (`TRUE` or `FALSE`), library |
| `Reader` | id, firstName, lastName, email, phoneNumber |

## API endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/library/allLibraries` | List all libraries |
| POST | `/library/createLibrary` | Create a library |
| GET | `/library/findLibraryById/{id}` | Get a library by id |
| PATCH | `/library/updateLibrary` | Update a library (JSON body with `id`) |
| DELETE | `/library/deleteLibraryById/{id}` | Delete a library |
| GET | `/book/allBooks` | List all books |
| POST | `/book/createBook` | Create a book |
| GET | `/book/findBookById/{id}` | Get a book by id |
| PATCH | `/book/updateBook` | Update a book (JSON body with `id`) |
| DELETE | `/book/deleteBookById/{id}` | Delete a book |
| GET | `/reader/allReaders` | List all readers |
| POST | `/reader/createReader` | Create a reader |
| GET | `/reader/findReaderById/{id}` | Get a reader by id |
| PATCH | `/reader/updateReader` | Update a reader (JSON body with `id`) |
| DELETE | `/reader/deleteReaderById/{id}` | Delete a reader |

Example body for creating a book:

```json
{
  "title": "Things Fall Apart",
  "author": "Chinua Achebe",
  "isAvailable": "TRUE"
}
```

## Getting started

Prerequisites: JDK 11 and a running MySQL server.

1. Create the database and user. `src/main/resources/db/setup_db.sql` creates a `library` user and a `librarydb` database; set your own password in that script before running it:

   ```bash
   mysql -u root -p < src/main/resources/db/setup_db.sql
   ```

2. Make sure the connection settings in `src/main/resources/application.properties` match your database:

   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/librarydb?serverTimezone=UTC
   spring.datasource.username=<your-username>
   spring.datasource.password=<your-password>
   ```

3. Run the application:

   ```bash
   ./mvnw spring-boot:run
   ```

   Tables are created automatically on startup. The API runs at http://localhost:8080.

4. Run the tests (they need the same MySQL database):

   ```bash
   ./mvnw test
   ```

## Deployment

The `Procfile` runs the built jar with `java -Dserver.port=$PORT -jar target/*.jar`, and `system.properties` selects Java 11, so the app can be deployed to Heroku. The database settings would need to point at a hosted MySQL instance.
