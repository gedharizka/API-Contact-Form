# API Contact Form

![Go](https://img.shields.io/badge/Go-1.26-00ADD8?style=flat&logo=go&logoColor=white)
![Gin](https://img.shields.io/badge/Gin-1.12-brightgreen?style=flat)
![GORM](https://img.shields.io/badge/GORM-1.31-blue?style=flat)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat&logo=mysql&logoColor=white)

A RESTful API for managing contact form submissions, built with Go, Gin, and GORM. It supports full CRUD operations with soft deletes and is ready to run locally or via Docker.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [1. Clone the Repository](#1-clone-the-repository)
  - [2. Configure Environment Variables](#2-configure-environment-variables)
  - [3. Run Locally](#3-run-locally)
  - [4. Run with Docker](#4-run-with-docker)
- [Environment Variables](#environment-variables)
- [Project Structure](#project-structure)
- [API Reference](#api-reference)
  - [Health Check](#health-check)
  - [Create Contact](#create-contact)
  - [Get All Contacts](#get-all-contacts)
  - [Get Contact by ID](#get-contact-by-id)
  - [Update Contact](#update-contact)
  - [Delete Contact](#delete-contact)
- [License](#license)

---

## Features

- Submit, retrieve, update, and delete contact messages
- Soft delete support — deleted records are retained in the database
- Automatic database migration on startup via GORM
- Configurable CORS policy through environment variables
- Clean layered architecture: handlers → services → repositories

---

## Tech Stack

| Layer       | Technology                          |
|-------------|-------------------------------------|
| Language    | [Go 1.26](https://go.dev/)          |
| Framework   | [Gin v1.12](https://gin-gonic.com/) |
| ORM         | [GORM v1.31](https://gorm.io/)      |
| Database    | MySQL / MariaDB                     |
| Config      | [godotenv](https://github.com/joho/godotenv) |
| CORS        | [gin-contrib/cors](https://github.com/gin-contrib/cors) |

---

## Prerequisites

- [Go 1.21+](https://go.dev/dl/) (for running locally)
- MySQL or MariaDB instance (for running locally)
- [Docker](https://www.docker.com/) and Docker Compose (for running with Docker)

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/api-contact-form.git
cd api-contact-form
```

### 2. Configure Environment Variables

Copy the example environment file and update the values to match your setup:

```bash
cp .env.example .env
```

> See [Environment Variables](#environment-variables) for a full description of each key.

### 3. Run Locally

Make sure your MySQL/MariaDB instance is running and the credentials in `.env` are correct, then:

```bash
# Download dependencies
go mod download

# Start the server
go run main.go
```

The API will be available at `http://localhost:8080`.

### 4. Run with Docker

The Docker setup spins up the API, a MySQL database, and phpMyAdmin together:

```bash
docker compose up --build
```

| Service    | URL                        |
|------------|----------------------------|
| API        | http://localhost:8080      |
| phpMyAdmin | http://localhost:8011      |

To stop all containers:

```bash
docker compose down
```

---

## Environment Variables

Create a `.env` file in the project root. All available keys are listed below:

### Application

| Key            | Default         | Description                        |
|----------------|-----------------|------------------------------------|
| `APP_PORT`     | `8080`          | Port the HTTP server listens on    |
| `APP_TIMEZONE` | `Asia/Jakarta`  | Timezone used for timestamps       |

### Database

| Key           | Default       | Description                    |
|---------------|---------------|--------------------------------|
| `DB_HOST`     | `db`          | MySQL host address             |
| `DB_PORT`     | `3306`        | MySQL port                     |
| `DB_USER`     | `user`        | MySQL username                 |
| `DB_PASSWORD` | `password`    | MySQL password                 |
| `DB_NAME`     | `contactsdb`  | MySQL database name            |

### CORS

| Key                      | Example Value                              | Description                                  |
|--------------------------|--------------------------------------------|----------------------------------------------|
| `CORS_ALLOWED_ORIGINS`   | `http://localhost:3000`                    | Comma-separated list of allowed origins      |
| `CORS_ALLOWED_METHODS`   | `GET,POST,PUT,DELETE,OPTIONS`              | Comma-separated list of allowed HTTP methods |
| `CORS_ALLOWED_HEADERS`   | `Origin,Content-Type,Accept,Authorization` | Comma-separated list of allowed headers      |
| `CORS_ALLOW_CREDENTIALS` | `true`                                     | Whether to allow credentials                 |
| `CORS_EXPOSE_HEADERS`    | `Content-Length,Content-Type`              | Headers exposed to the browser               |

### Docker Only

These keys are used exclusively by `docker-compose.yaml` and are not read by the application itself:

| Key                   | Description                          |
|-----------------------|--------------------------------------|
| `MYSQL_ROOT_PASSWORD` | Root password for the MySQL container|
| `MYSQL_DATABASE`      | Database name for the MySQL container|
| `MYSQL_USER`          | MySQL user for the container         |
| `MYSQL_PASSWORD`      | MySQL password for the container     |
| `HOST_MARIADB_PORT`   | Host port mapped to MySQL            |
| `HOST_PHPMYADMIN_PORT`| Host port mapped to phpMyAdmin       |
| `HOST_API_PORT`       | Host port mapped to the API          |

---

## Project Structure

```
api-contact-form/
├── config/
│   ├── database.go       # Database connection and auto-migration
│   └── env.go            # Environment variable helpers
├── handlers/
│   ├── contacts_handler.go  # Contact CRUD HTTP handlers
│   ├── health_handler.go    # Health check handler
│   └── main_handler.go      # Root route handler
├── helpers/
│   ├── datetime_helper.go   # Date/time formatting utilities
│   └── env_helper.go        # Additional env parsing helpers
├── models/
│   └── contact.go        # Contact GORM model
├── repositories/
│   └── contact_repository.go # Database access layer
├── requests/
│   └── contact_request.go    # Request validation structs
├── responses/
│   └── api_response.go       # Standardized API response format
├── services/
│   └── contact_service.go    # Business logic layer
├── .env                  # Environment configuration (not committed)
├── go.mod
├── go.sum
└── main.go               # Application entry point
```

---

## API Reference

All responses follow a consistent envelope format:

```json
{
  "code": "SUCCESS",
  "message": "Human-readable message",
  "data": null
}
```

Base URL: `http://localhost:8080`

---

### Health Check

Verify the API is running.

```
GET /health
```

**Response**

```json
{
  "code": "SUCCESS",
  "message": "API is running.",
  "data": null
}
```

---

### Create Contact

Submit a new contact message.

```
POST /contacts
```

**Request Body**

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "1234567890",
  "message": "Hello, World!"
}
```

**cURL Example**

```bash
curl --location 'http://localhost:8080/contacts' \
--header 'Content-Type: application/json' \
--data-raw '{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "1234567890",
  "message": "Hello, World!"
}'
```

**Response `201`**

```json
{
  "code": "CREATED",
  "message": "Contact created successfully",
  "data": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "1234567890",
    "message": "Hello, World!",
    "created_at": "2024-10-28 17:09:13",
    "updated_at": "2024-10-28 17:09:13"
  }
}
```

---

### Get All Contacts

Fetch all submitted contacts.

```
GET /contacts
```

**cURL Example**

```bash
curl --location 'http://localhost:8080/contacts'
```

**Response `200`**

```json
{
  "code": "SUCCESS",
  "message": "Contacts retrieved successfully",
  "data": [
    {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com",
      "phone": "1234567890",
      "message": "Hello, World!",
      "created_at": "2024-10-28 17:09:13",
      "updated_at": "2024-10-28 17:09:13"
    }
  ]
}
```

---

### Get Contact by ID

Retrieve a single contact by its ID.

```
GET /contacts/:id
```

**cURL Example**

```bash
curl --location 'http://localhost:8080/contacts/1'
```

**Response `200`**

```json
{
  "code": "SUCCESS",
  "message": "Contact retrieved successfully",
  "data": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "1234567890",
    "message": "Hello, World!",
    "created_at": "2024-10-28 17:09:13",
    "updated_at": "2024-10-28 17:09:13"
  }
}
```

---

### Update Contact

Modify an existing contact's details.

```
PUT /contacts/:id
```

**Request Body**

```json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "phone": "0987654321",
  "message": "Updated Message"
}
```

**cURL Example**

```bash
curl --location --request PUT 'http://localhost:8080/contacts/1' \
--header 'Content-Type: application/json' \
--data-raw '{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "phone": "0987654321",
  "message": "Updated Message"
}'
```

**Response `200`**

```json
{
  "code": "SUCCESS",
  "message": "Contact updated successfully",
  "data": {
    "id": 1,
    "name": "Jane Doe",
    "email": "jane@example.com",
    "phone": "0987654321",
    "message": "Updated Message",
    "created_at": "2024-10-24 10:57:08",
    "updated_at": "2024-10-28 17:10:13"
  }
}
```

---

### Delete Contact

Soft-delete a contact by its ID. The record is retained in the database with a `deleted_at` timestamp.

```
DELETE /contacts/:id
```

**cURL Example**

```bash
curl --location --request DELETE 'http://localhost:8080/contacts/1'
```

**Response `200`**

```json
{
  "code": "SUCCESS",
  "message": "Contact deleted successfully",
  "data": null
}
```

---

## License

This project is licensed under the [MIT License](LICENSE).
