# Task Management API

A simple and clean REST API for task management built with FastAPI. Features include CRUD operations, API key authentication, automatic OpenAPI documentation, and Docker support.

## Features

- ✅ **CRUD Operations** - Create, Read, Update, Delete tasks
- 🔐 **API Key Authentication** - Secure endpoints with API keys
- 📊 **Task Statistics** - Get insights about your tasks
- 🔍 **Filtering & Pagination** - Filter by status, priority, and paginate results
- 📚 **Auto-generated Documentation** - Interactive Swagger UI and ReDoc
- 🐳 **Docker Support** - Easy deployment with Docker Compose
- 💾 **SQLite Database** - Lightweight and portable

## Tech Stack

- **FastAPI** - Modern Python web framework
- **SQLAlchemy** - SQL toolkit and ORM
- **Pydantic** - Data validation
- **Uvicorn** - ASGI server
- **SQLite** - Database

## Quick Start

### Option 1: Docker (Recommended)

```bash
# Clone or download the project
cd task-management-api

# Create .env file
cp .env.example .env

# Edit .env and set your API key
# API_KEY=your-secret-api-key-here

# Run with Docker Compose
docker-compose up -d

# API is now running at http://localhost:8000
```

### Option 2: Local Installation

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Create .env file
cp .env.example .env

# Edit .env and set your API key

# Run the application
python main.py

# Or use uvicorn directly
uvicorn main:app --reload
```

## API Documentation

Once the server is running, visit:

- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

## Authentication

All endpoints (except `/` and `/health`) require an API key in the header:

```
X-API-Key: your-secret-api-key-here
```

## API Endpoints

### Root & Health

```bash
# Welcome message
curl http://localhost:8000/

# Health check
curl http://localhost:8000/health
```

### Create Task

```bash
curl -X POST http://localhost:8000/tasks \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-secret-api-key-here" \
  -d '{
    "title": "Complete project documentation",
    "description": "Write comprehensive README and API docs",
    "priority": "high"
  }'
```

**Response:**
```json
{
  "id": 1,
  "title": "Complete project documentation",
  "description": "Write comprehensive README and API docs",
  "completed": false,
  "priority": "high",
  "created_at": "2024-04-26T10:30:00",
  "updated_at": "2024-04-26T10:30:00"
}
```

### Get All Tasks

```bash
# Get all tasks
curl http://localhost:8000/tasks \
  -H "X-API-Key: your-secret-api-key-here"

# Get only completed tasks
curl "http://localhost:8000/tasks?completed=true" \
  -H "X-API-Key: your-secret-api-key-here"

# Get high priority tasks
curl "http://localhost:8000/tasks?priority=high" \
  -H "X-API-Key: your-secret-api-key-here"

# Pagination
curl "http://localhost:8000/tasks?skip=0&limit=10" \
  -H "X-API-Key: your-secret-api-key-here"
```

### Get Single Task

```bash
curl http://localhost:8000/tasks/1 \
  -H "X-API-Key: your-secret-api-key-here"
```

### Update Task

```bash
# Mark task as completed
curl -X PUT http://localhost:8000/tasks/1 \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-secret-api-key-here" \
  -d '{
    "completed": true
  }'

# Update multiple fields
curl -X PUT http://localhost:8000/tasks/1 \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-secret-api-key-here" \
  -d '{
    "title": "Updated title",
    "priority": "low",
    "completed": true
  }'
```

### Delete Task

```bash
curl -X DELETE http://localhost:8000/tasks/1 \
  -H "X-API-Key: your-secret-api-key-here"
```

### Get Statistics

```bash
curl http://localhost:8000/tasks/stats/summary \
  -H "X-API-Key: your-secret-api-key-here"
```

**Response:**
```json
{
  "total_tasks": 10,
  "completed_tasks": 6,
  "pending_tasks": 4,
  "by_priority": {
    "high": 2,
    "medium": 5,
    "low": 3
  }
}
```

## Python Client Example

```python
import requests

API_URL = "http://localhost:8000"
API_KEY = "your-secret-api-key-here"
HEADERS = {"X-API-Key": API_KEY}

# Create a task
response = requests.post(
    f"{API_URL}/tasks",
    headers=HEADERS,
    json={
        "title": "Learn FastAPI",
        "description": "Build a REST API project",
        "priority": "high"
    }
)
task = response.json()
print(f"Created task: {task['id']}")

# Get all tasks
response = requests.get(f"{API_URL}/tasks", headers=HEADERS)
tasks = response.json()
print(f"Total tasks: {len(tasks)}")

# Update task
response = requests.put(
    f"{API_URL}/tasks/{task['id']}",
    headers=HEADERS,
    json={"completed": True}
)
print("Task marked as completed")

# Get statistics
response = requests.get(f"{API_URL}/tasks/stats/summary", headers=HEADERS)
stats = response.json()
print(f"Stats: {stats}")
```

## JavaScript/Node.js Client Example

```javascript
const API_URL = 'http://localhost:8000';
const API_KEY = 'your-secret-api-key-here';

const headers = {
  'Content-Type': 'application/json',
  'X-API-Key': API_KEY
};

// Create a task
const createTask = async () => {
  const response = await fetch(`${API_URL}/tasks`, {
    method: 'POST',
    headers: headers,
    body: JSON.stringify({
      title: 'Learn FastAPI',
      description: 'Build a REST API project',
      priority: 'high'
    })
  });
  const task = await response.json();
  console.log('Created task:', task.id);
  return task;
};

// Get all tasks
const getTasks = async () => {
  const response = await fetch(`${API_URL}/tasks`, { headers });
  const tasks = await response.json();
  console.log('Total tasks:', tasks.length);
  return tasks;
};

// Update task
const updateTask = async (taskId) => {
  const response = await fetch(`${API_URL}/tasks/${taskId}`, {
    method: 'PUT',
    headers: headers,
    body: JSON.stringify({ completed: true })
  });
  console.log('Task updated');
};
```

## Data Models

### Task

| Field | Type | Description |
|-------|------|-------------|
| id | integer | Unique task identifier (auto-generated) |
| title | string | Task title (1-200 characters, required) |
| description | string | Task description (max 1000 characters, optional) |
| completed | boolean | Completion status (default: false) |
| priority | string | Priority level: "low", "medium", "high" (default: "medium") |
| created_at | datetime | Creation timestamp (auto-generated) |
| updated_at | datetime | Last update timestamp (auto-updated) |

## Configuration

Edit `.env` file to configure:

```env
# API Configuration
API_TITLE=Task Management API
API_VERSION=1.0.0
API_DESCRIPTION=Simple REST API for task management

# Database
DATABASE_URL=sqlite:///./tasks.db

# Security
API_KEY=your-secret-api-key-here

# Server
HOST=0.0.0.0
PORT=8000
```

## Error Handling

The API returns standard HTTP status codes:

- `200` - Success
- `201` - Created
- `204` - No Content (successful deletion)
- `401` - Unauthorized (invalid/missing API key)
- `404` - Not Found
- `422` - Validation Error

Example error response:
```json
{
  "detail": "Task not found"
}
```

## Development

```bash
# Install dev dependencies
pip install -r requirements.txt

# Run with auto-reload
uvicorn main:app --reload

# Run tests (if you add them)
pytest
```

## Deployment

### Docker Deployment

```bash
# Build and run
docker-compose up -d

# View logs
docker-compose logs -f

# Stop
docker-compose down
```

### Production Considerations

1. **Change the API key** in production
2. Consider using **PostgreSQL** instead of SQLite for production
3. Add **rate limiting** for public APIs
4. Enable **HTTPS** with reverse proxy (nginx/traefik)
5. Add **logging** and monitoring
6. Implement **backup strategy** for database

## Use Cases

This API is perfect for:

- Task management applications
- Todo list apps
- Project management tools
- Learning REST API development
- Portfolio projects
- Integration with other services

## License

MIT License - feel free to use this project for learning or commercial purposes.

## Author

Built with FastAPI as a portfolio project demonstrating:
- RESTful API design
- Authentication & security
- Database integration
- API documentation
- Docker containerization

---

**Need help?** Check the interactive documentation at `/docs` or `/redoc` when the server is running.
