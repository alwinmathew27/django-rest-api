# Django REST API

A simple RESTful API built with **Django** and **Django REST Framework (DRF)** to perform CRUD (Create, Read, Update, Delete) operations for **Students** and **Employees**.

This project was created to practice Django REST Framework concepts such as serializers, function-based views, class-based views, API endpoints, and HTTP methods.

---

## Features

* Student CRUD API
* Employee CRUD API
* Function-Based Views (FBV)
* Class-Based Views (APIView)
* Model Serializers
* JSON Request & Response
* Proper HTTP Status Codes
* RESTful API Design

---

## Tech Stack

* Python 3
* Django
* Django REST Framework
* SQLite
* Git & GitHub

---

## Project Structure

```
drf-project/
│
├── api/
│   ├── views.py
│   ├── serializers.py
│   ├── urls.py
│
├── students/
│   ├── models.py
│
├── employees/
│   ├── models.py
│
├── django_rest_main/
│
├── manage.py
└── requirements.txt
```

---

## API Endpoints

### Students

| Method | Endpoint                 | Description          |
| ------ | ------------------------ | -------------------- |
| GET    | `/api/v1/students/`      | Get all students     |
| POST   | `/api/v1/students/`      | Create a student     |
| GET    | `/api/v1/students/<id>/` | Get a single student |
| PUT    | `/api/v1/students/<id>/` | Update a student     |
| DELETE | `/api/v1/students/<id>/` | Delete a student     |

---

### Employees

| Method | Endpoint                  | Description           |
| ------ | ------------------------- | --------------------- |
| GET    | `/api/v1/employees/`      | Get all employees     |
| POST   | `/api/v1/employees/`      | Create an employee    |
| GET    | `/api/v1/employees/<id>/` | Get a single employee |
| PUT    | `/api/v1/employees/<id>/` | Update an employee    |
| DELETE | `/api/v1/employees/<id>/` | Delete an employee    |

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/alwinmathew27/django-rest-api.git
```

### 2. Go to the project directory

```bash
cd django-rest-api
```

### 3. Create a virtual environment

```bash
python -m venv env
```

### 4. Activate the virtual environment

**Windows**

```bash
env\Scripts\activate
```

**macOS/Linux**

```bash
source env/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Apply migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Start the development server

```bash
python manage.py runserver
```

The API will be available at:

```
http://127.0.0.1:8000/
```

---

## Example Request

### Create Student

**POST**

```
/api/v1/students/
```

Request Body

```json
{
    "name": "John",
    "age": 20
}
```

Response

```json
{
    "id": 1,
    "name": "John",
    "age": 20
}
```

---

## HTTP Status Codes

* 200 OK
* 201 Created
* 204 No Content
* 400 Bad Request
* 404 Not Found

---

## Concepts Practiced

* Django Models
* Django REST Framework
* Serializers
* Function-Based Views
* Class-Based Views (APIView)
* CRUD Operations
* HTTP Methods (GET, POST, PUT, DELETE)
* URL Routing
* JSON Serialization
* Request Validation
* Exception Handling

---

## Future Improvements

* Authentication using JWT
* User Registration & Login
* Permissions
* Pagination
* Filtering & Searching
* API Documentation with Swagger
* Unit Testing
* Docker Support
* PostgreSQL Integration

---

## Author

**Alwin Mathew**

* GitHub: https://github.com/alwinmathew27

---

## License

This project is open source and available under the MIT License.
