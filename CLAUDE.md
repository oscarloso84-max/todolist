# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Structure

### Main Directories
- `/frontend`: Contains Python-based frontend components and screens.
- `/backend`: Contains Python backend logic, including API endpoints.
- `/db`: Contains the JSON database file (`db/db.json`).
- `/venv`: Python virtual environment.

### Key Files
- **`/frontend`**:
  - `todo_screen.py`: Main screen for todo management.
  - `auth_screen.py` and `profile_screen.py`: User authentication and profile management.
  - `api_client.py`: Handles API calls to the backend.

- **`/backend`**:
  - `main.py`: Backend entry point.
  - `api_user.py`: Handles user-related API endpoints.
  - `api_todo.py`: Handles todo-related API endpoints.

- **`/db`**:
  - `db/db.json`: Stores user and todo data in JSON format.

## Development Commands

### Backend
```bash
# Activate virtual environment (required for backend development)
source venv/bin/activate

# Run backend server
python backend/main.py

# Seed initial data (example)
python -c "from backend.api_todo import seed_data; seed_data()"
```

### Testing
```bash
# Run tests (assumes pytest is installed)
pytest tests/
```

### Frontend
```bash
# Run frontend application
python frontend/todo_screen.py
```

## Architecture

### Frontend
- Python-based user interface with separate screens for different functionalities.
- Uses `api_client.py` to communicate with the backend.

### Backend
- Python-based server using Flask (assumed from `requirements.txt`).
- RESTful API endpoints for user and todo management.
- Database operations handled in `db/db.json`.

## Tips for Future Instances

1. **Virtual Environment**: Always activate the virtual environment before working on the backend or running commands.
2. **Code Structure**: The project follows a clear separation of frontend and backend logic, with a simple database structure.
3. **Key Files**:
   - `/backend/main.py`: Entry point for the backend server.
   - `/db/db.json`: Contains all user and todo data.
   - `/frontend/todo_screen.py`: Main frontend screen for todo management.
4. **Development Flow**:
   - Make changes to either the frontend or backend.
   - Test changes using the appropriate commands.
   - Keep the project structure clean and modular.

This CLAUDE.md provides a high-level overview to help future instances of Claude Code understand and work with this project efficiently.