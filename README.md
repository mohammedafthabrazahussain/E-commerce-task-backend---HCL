# FakeStore Product Management API

Spring Boot REST API for managing products in MySQL and fetching product data from the FakeStore API (`https://fakestoreapi.com/`). Built for the HCL DA-WISE backend assignment.

## What it does
- Basic CRUD operations for products saved in MySQL
- Pagination and sorting using Spring Data JPA (`Pageable`, `Page`, `Sort`)
- Input validation with Jakarta Bean Validation (`@Valid`)
- Centralized exception handling using `@RestControllerAdvice`
- Separate FakeStore API endpoints using Spring `RestClient`
- Unit/integration tests and a Postman collection

## Tech stack
- Java 17
- Spring Boot 3.3.5 (Web, Data JPA, Validation)
- Hibernate & MySQL
- Maven
- JUnit 5, Mockito, H2 (for tests)
- Postman

## Folder structure
```
src/main/java/com/hcl/fakestore/
  config/       RestClient setup
  client/       FakeStore API client
  controller/   ProductController, FakeStoreController
  dto/          Request, response, FakeStore, and error DTOs
  entity/       Product entity
  exception/    Custom exceptions + GlobalExceptionHandler
  repository/   ProductRepository
  service/      Service interfaces
  service/impl/ Service implementations
postman/
  FakeStore_Product_API.postman_collection.json
  FakeStore_Local.postman_environment.json
```

## Database setup
Create a MySQL database (or let `createDatabaseIfNotExist=true` create it automatically):
```sql
CREATE DATABASE product_db;
```

Database settings are in `src/main/resources/application.properties` and read from environment variables so passwords are not hardcoded. See `src/main/resources/application.properties.example` for a sample config.

In PowerShell before running:
```powershell
$env:DB_URL="jdbc:mysql://localhost:3306/product_db?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC"
$env:DB_USERNAME="root"
$env:DB_PASSWORD="your_password"
```
Optional: `SERVER_PORT` (default `8080`), `FAKESTORE_BASE_URL` (default `https://fakestoreapi.com`).

## How to run
```bash
mvn clean install
mvn spring-boot:run
```
Run tests only:
```bash
mvn test
```

## Endpoints

### Product CRUD (`/api/products`)
- `POST /api/products` - create a product (201)
- `GET /api/products` - get all products (200)
- `GET /api/products?page=0&size=5` - paginated products (200)
- `GET /api/products?page=0&size=5&sort=price,asc` - paginated and sorted by `price`, `title`, `id`, `category`, or `description`
- `GET /api/products/{id}` - get product by id (200 / 404)
- `PUT /api/products/{id}` - update product (200 / 404)
- `DELETE /api/products/{id}` - delete product (204 / 404)

Sample POST / PUT body:
```json
{
  "title": "Wireless Bluetooth Headphones",
  "price": 59.99,
  "description": "Over-ear wireless headphones with noise isolation",
  "category": "electronics",
  "image": "https://fakestoreapi.com/img/81fPKd-2AYL._AC_SL1500_.jpg"
}
```

Sample response:
```json
{
  "id": 1,
  "title": "Wireless Bluetooth Headphones",
  "price": 59.99,
  "description": "Over-ear wireless headphones with noise isolation",
  "category": "electronics",
  "image": "https://fakestoreapi.com/img/81fPKd-2AYL._AC_SL1500_.jpg"
}
```

### FakeStore API (`/api/fakestore`)
- `GET /api/fakestore/products` - all products from FakeStore
- `GET /api/fakestore/products/{id}` - single product by id
- `GET /api/fakestore/categories` - list of categories
- `GET /api/fakestore/products/category/{category}` - products in a category

## Validation and errors
- `title`: required, 2-255 chars
- `price`: required, must be > 0
- `description`: required, 5-2000 chars
- `category`: required, 2-100 chars
- `image`: required, valid `http://` or `https://` URL

Errors return JSON with `timestamp`, `status`, `error`, `message`, `path`, and `validationErrors` (when validation fails).

Status codes used: `200`, `201`, `204`, `400`, `404`, `500`, `502` (bad response from FakeStore), `503` (FakeStore unreachable).

## Postman
Import both files from the `postman/` folder:
- `FakeStore_Product_API.postman_collection.json`
- `FakeStore_Local.postman_environment.json`

Select the `FakeStore Local` environment, start the app, and run the requests in order. Request 1 saves the created `productId` for later requests.

## Git push commands
```bash
git init
git add .
git commit -m "Initial commit: FakeStore Spring Boot Product API"
git branch -M main
git remote add origin <your-github-repo-url>
git push -u origin main
```
