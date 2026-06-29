# Employee CRUD API using FastAPI, SQLAlchemy & Pydantic

A complete step-by-step guide to building an **Employee Management CRUD API** using **FastAPI**, **SQLAlchemy**, **Pydantic**, and **SQLite**.

This project demonstrates how to build a clean REST API with proper project structure, database integration, request validation, response serialization, dependency injection, and a placeholder for an employee onboarding workflow.

---

# Table of Contents

* Project Overview
* Technology Stack
* Features
* Project Structure
* Step 1 - Create Project
* Step 2 - Create Virtual Environment
* Step 3 - Install Dependencies
* Step 4 - Project Structure
* Step 5 - Configure Database
* Step 6 - Create Database Models
* Step 7 - Create Pydantic Schemas
* Step 8 - Database Dependency
* Step 9 - Create CRUD Router
* Step 10 - Create FastAPI Application
* Step 11 - Run the Application
* API Endpoints
* Testing with Swagger UI
* Request Flow
* How Partial Update Works
* Onboarding Workflow
* Future Improvements

---

# Project Overview

This project is a REST API that manages employee records.

The API allows users to:

* Create Employees
* View All Employees
* View Single Employee
* Update Employee Information
* Delete Employees

Whenever a new employee is created, the application provides a place to trigger an onboarding workflow such as:

* Sending welcome emails
* Creating company accounts
* Creating HR records
* Sending notifications
* Calling another microservice

---

# Technology Stack

| Technology | Purpose                       |
| ---------- | ----------------------------- |
| FastAPI    | REST API Framework            |
| SQLAlchemy | ORM                           |
| Pydantic   | Request & Response Validation |
| SQLite     | Development Database          |
| Uvicorn    | ASGI Server                   |

---

# Features

* Clean project structure
* RESTful CRUD API
* SQLAlchemy ORM
* Request validation
* Automatic response serialization
* Dependency Injection
* SQLite database
* Swagger Documentation
* Ready for PostgreSQL/MySQL
* Ready for Background Tasks

---

# Project Structure

```
employee-crud/
│
├── app/
│   ├── __init__.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   │
│   └── routers/
│       ├── __init__.py
│       └── employees.py
│
├── main.py
├── requirements.txt
└── README.md
```

---

# Step 1 — Create Project

Create a new project folder.

```bash
mkdir employee-crud
cd employee-crud
```

---

# Step 2 — Create Virtual Environment

### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv

source venv/bin/activate
```

After activation your terminal should display

```
(venv)
```

---

# Step 3 — Install Dependencies

Create a file named

```
requirements.txt
```

Add:

```txt
fastapi
uvicorn[standard]
sqlalchemy
pydantic
```

Install

```bash
pip install -r requirements.txt
```

Verify installation

```bash
pip list
```

Expected packages include

```
fastapi
sqlalchemy
uvicorn
pydantic
```

---

# Step 4 — Create Project Structure

Create the folders

```
app/

app/routers/
```

Create the files

```
main.py

app/database.py

app/models.py

app/schemas.py

app/routers/employees.py

app/__init__.py

app/routers/__init__.py
```

---

# Step 5 — Configure Database

Create

```
app/database.py
```

This file is responsible for

* Creating the database engine
* Creating sessions
* Creating the Base class
* Providing database dependency

```python
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker, Session

SQLALCHEMY_DATABASE_URL = "sqlite:///./employee.db"

engine = create_engine(
    SQLALCHEMY_DATABASE_URL,
    connect_args={"check_same_thread": False}
)

SessionLocal = sessionmaker(
    autocommit=False,
    autoflush=False,
    bind=engine
)

Base = declarative_base()

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

## Explanation

### Engine

The engine creates a connection to the database.

```
Application
     ↓
 SQLAlchemy Engine
     ↓
 SQLite
```

---

### SessionLocal

Each API request receives a new database session.

```
Request
     ↓
SessionLocal()
     ↓
Database
```

---

### Base

Every SQLAlchemy model inherits from Base.

```
Base

↓

Employee
```

---

# Step 6 — Create Employee Model

Create

```
app/models.py
```

The Employee model defines the database table.

Fields include

* id
* first_name
* last_name
* email
* job_title
* department
* salary
* document_status
* created_at
* updated_at

Each attribute becomes a database column.

---

# Step 7 — Create Pydantic Schemas

Create

```
app/schemas.py
```

Create four schemas.

## EmployeeBase

Shared fields.

## EmployeeCreate

Used for POST requests.

## EmployeeUpdate

Used for PUT requests.

All fields are optional to support partial updates.

## EmployeeOut

Returned to the client.

Contains

* id
* timestamps

Uses

```python
from_attributes = True
```

to convert SQLAlchemy objects into JSON automatically.

---

# Why Multiple Schemas?

Instead of one schema, each operation has its own purpose.

```
POST

↓

EmployeeCreate

-----------------

PUT

↓

EmployeeUpdate

-----------------

GET

↓

EmployeeOut
```

This prevents exposing unwanted fields.

---

# Step 8 — Database Dependency

FastAPI uses Dependency Injection.

```python
db: Session = Depends(get_db)
```

Every request

```
Create Session

↓

Execute Query

↓

Return Response

↓

Close Session
```

No connections remain open.

---

# Step 9 — Create CRUD Router

Create

```
app/routers/employees.py
```

The router contains five endpoints.

## Create Employee

```
POST /employees
```

Flow

```
Client

↓

Pydantic Validation

↓

SQLAlchemy Model

↓

Database

↓

Response
```

After saving

```python
db.refresh(db_employee)
```

returns generated values like

* id
* created_at

---

## Read All Employees

```
GET /employees
```

Supports pagination

```python
skip

limit
```

---

## Read Single Employee

```
GET /employees/{id}
```

If employee doesn't exist

```
404
```

is returned.

---

## Update Employee

```
PUT /employees/{id}
```

Uses

```python
exclude_unset=True
```

Only submitted fields are updated.

Example

Client sends

```json
{
    "job_title": "Senior Developer"
}
```

Only

```
job_title
```

changes.

Everything else remains unchanged.

---

## Delete Employee

```
DELETE /employees/{id}
```

Returns

```
204 No Content
```

after successful deletion.

---

# Step 10 — Create FastAPI Application

Create

```
main.py
```

Responsibilities

* Create FastAPI app
* Create database tables
* Register routers

```python
Base.metadata.create_all(bind=engine)
```

creates the SQLite tables automatically.

---

# Step 11 — Run the Project

Run

```bash
uvicorn main:app --reload
```

Server

```
http://127.0.0.1:8000
```

Swagger

```
http://127.0.0.1:8000/docs
```

ReDoc

```
http://127.0.0.1:8000/redoc
```

---

# API Endpoints

| Method | Endpoint        | Description       |
| ------ | --------------- | ----------------- |
| POST   | /employees      | Create Employee   |
| GET    | /employees      | Get All Employees |
| GET    | /employees/{id} | Get Employee      |
| PUT    | /employees/{id} | Update Employee   |
| DELETE | /employees/{id} | Delete Employee   |

---

# Testing Using Swagger

## Create Employee

```json
{
  "first_name": "Jane",
  "last_name": "Smith",
  "email": "jane@example.com",
  "job_title": "Software Engineer",
  "department": "Engineering",
  "salary": 75000,
  "document_status": "pending"
}
```

Expected response

```json
{
  "id": 1,
  "first_name": "Jane",
  "last_name": "Smith",
  "email": "jane@example.com",
  "job_title": "Software Engineer",
  "department": "Engineering",
  "salary": 75000,
  "document_status": "pending",
  "created_at": "...",
  "updated_at": null
}
```

---

## Get Employees

```
GET /employees
```

Returns

```json
[
   ...
]
```

---

## Update Employee

```
PUT /employees/1
```

```json
{
  "department":"IT"
}
```

Only

```
department
```

changes.

---

## Delete Employee

```
DELETE /employees/1
```

Returns

```
204
```

---

# Complete Request Flow

```
Client

↓

FastAPI Router

↓

Pydantic Validation

↓

Database Dependency

↓

SQLAlchemy ORM

↓

SQLite Database

↓

SQLAlchemy Object

↓

Pydantic Response

↓

JSON Response
```

---

# How Partial Update Works

Example

Current employee

```
Name = John

Department = HR

Salary = 40000
```

Client sends

```json
{
   "salary":50000
}
```

Generated dictionary

```python
updated_employee.model_dump(exclude_unset=True)
```

becomes

```python
{
   "salary":50000
}
```

SQLAlchemy updates only

```
salary
```

Everything else stays unchanged.

---

# Onboarding Workflow

After employee creation

```python
db.commit()

db.refresh(db_employee)
```

place onboarding logic

```python
background_tasks.add_task(
    start_onboarding,
    db_employee.id
)
```

Possible onboarding tasks

* Send Welcome Email
* Create HR Record
* Create Slack Account
* Create GitHub Account
* Assign Manager
* Generate Employee ID
* Notify HR Team

For enterprise applications you may replace BackgroundTasks with

* RabbitMQ
* Kafka
* Redis Streams
* Celery
* AWS SQS

---

# Error Handling

If employee is not found

```
404
```

is returned

```json
{
    "detail":"Employee not found"
}
```

---

# Future Improvements

* PostgreSQL Support
* MySQL Support
* Alembic Database Migrations
* JWT Authentication
* Role Based Access Control (RBAC)
* Docker Support
* Environment Variables
* Logging
* Unit Testing with Pytest
* Async SQLAlchemy
* File Uploads
* Employee Profile Images
* Search & Filtering
* Pagination
* Sorting
* Background Workers
* Email Notifications
* CI/CD Pipeline
* Kubernetes Deployment

---

# Summary

This project demonstrates how to build a production-style REST API using FastAPI.

It includes:

* Clean architecture
* SQLAlchemy ORM
* Pydantic validation
* CRUD operations
* Dependency Injection
* Automatic API documentation
* Response models
* Error handling
* Partial updates
* Database session management
* Onboarding workflow integration

This foundation can easily be extended into a full Human Resource Management (HRM) or Employee Management System.
