# SecureProxy

> A network proxy service with C-based packet inspection, logging, and access policies

## ✨ Features
- User authentication with JWT tokens
- Complete CRUD operations for resources
- RESTful API with proper HTTP status codes
- Database migrations and schema management
- Docker containerization with docker-compose
- Professional error handling and validation
- API documentation and testing

## 🧰 Tech Stack
Go, Redis, MySQL, REST API

## 🏗️ Architecture
Modern Go Gin backend with HTML/CSS/JavaScript frontend, RESTful API, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/secureproxy
cd secureproxy

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
