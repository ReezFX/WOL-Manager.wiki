## Deployment

### Docker Deployment (Recommended)

1. Clone the repository:
   ```bash
   git clone https://github.com/ReezFX/WOL-Manager.git
   cd WOL-Manager
   ```

2. Start with Docker Compose:
   ```bash
   docker compose build
   docker compose up -d
   ```

3. Access the application at `http://localhost:8008`

**Important**: For Wake-on-LAN to work properly, the Docker container must run in host network mode, which is configured in the provided docker-compose.yml file.

### Manual Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/ReezFX/WOL-Manager.git
   cd WOL-Manager
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Initialize the database:
   ```bash
   python manage.py init-db
   python manage.py create-permissions
   python manage.py create-admin
   ```

5. Run the application:
   ```bash
   gunicorn --bind 0.0.0.0:8008 wsgi:app
   ```

6. Access the application at `http://localhost:8008`

### Environment Variables

Configure the application with the following environment variables:

- `FLASK_APP`: Set to `wsgi.py` (default)
- `FLASK_ENV`: Environment (`development`, `testing`, `production`)
- `FLASK_CONFIG`: Configuration environment
- `FLASK_DEBUG`: Enable debug mode (1 for enabled, 0 for disabled)
- `SECRET_KEY`: Secret key for session management
- `LOG_LEVEL`: Logging verbosity (LOW, MEDIUM, HIGH, DEBUG)
