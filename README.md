# FastAPI Learning Project

A simple FastAPI application to learn the basics of building REST APIs with FastAPI.

## Features

- Basic CRUD operations for todo-style items
- Root endpoint with Hello World message
- POST endpoint to create items
- GET endpoint to list items with pagination
- GET endpoint to retrieve specific items by ID
- Pydantic models for data validation

## Installation

1. Clone this repository
2. Install dependencies:
```bash
pip install fastapi uvicorn
```

## Running the Application

Start the development server with auto-reload:
```bash
uvicorn main:app --reload
```

The API will be available at `http://127.0.0.1:8000`

## API Endpoints

### Root
- **GET** `/` - Returns a welcome message

### Items
- **POST** `/items` - Create a new item
  - Body: `{"text": "string", "is_done": false}`
- **GET** `/items` - List all items (supports `limit` query parameter, default: 10)
- **GET** `/items/{item_id}` - Get a specific item by ID

## Example Usage

Create an item:
```bash
curl -X POST -H "Content-Type: application/json" -d '{"text":"Learn FastAPI"}' http://127.0.0.1:8000/items
```

List items:
```bash
curl http://127.0.0.1:8000/items
```

Get a specific item:
```bash
curl http://127.0.0.1:8000/items/0
```

## Interactive API Documentation

FastAPI automatically generates interactive API documentation:
- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

## Learning Resources

- [FastAPI Official Documentation](https://fastapi.tiangolo.com/)
- [Pydantic Documentation](https://docs.pydantic.dev/)