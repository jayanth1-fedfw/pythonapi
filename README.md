# Flask API with Database Integration

This is a production-ready Flask API with SQLAlchemy database integration. It provides CRUD operations for items.

## Local Development

1. **Install Python** (if not already installed):
   - Download from https://www.python.org/downloads/

2. **Create a virtual environment:**
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment:**
   - Windows: `venv\Scripts\activate`
   - macOS/Linux: `source venv/bin/activate`

4. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

5. **Run the application:**
   ```bash
   python main.py
   ```
   The API will run at `http://localhost:5000`

## Production Deployment

### Deploying to Vercel

1. **Prerequisites:**
   - GitHub account with your repository pushed
   - Vercel account (sign up at https://vercel.com)

2. **Deploy:**
   - Go to [Vercel Dashboard](https://vercel.com/dashboard)
   - Click "Add New Project"
   - Import your GitHub repository
   - Vercel will automatically detect the Python project
   - Click "Deploy"

3. **Environment Variables (if needed):**
   - Go to Project Settings → Environment Variables
   - Add any environment variables your app needs

**Note:** The default SQLite database is stored in a temporary directory and won't persist between deployments. For production use, replace SQLite with a cloud database like PostgreSQL, MongoDB, or Firebase:
   - Update `SQLALCHEMY_DATABASE_URI` in `api/index.py`
   - Add the database URL as an environment variable in Vercel

### Using Docker (Recommended for local/self-hosted)

1. **Install Docker** on your system

2. **Build and run with Docker Compose:**
   ```bash
   docker-compose up --build
   ```
   The API will be available at `http://localhost:8000`

3. **Or build and run manually:**
   ```bash
   docker build -t flask-api .
   docker run -p 8000:8000 -v $(pwd)/instance:/app/instance flask-api
   ```

### Using Gunicorn directly

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Run with Gunicorn:**
   ```bash
   gunicorn --bind 0.0.0.0:8000 wsgi:app
   ```

## API Endpoints

- `GET /items` - Get all items
- `GET /items/<id>` - Get a specific item
- `POST /items` - Create a new item (requires `name` and `price`)
- `PUT /items/<id>` - Update an item
- `DELETE /items/<id>` - Delete an item
- `GET /health` - Health check

## Example Usage

**Create an item:**
```bash
curl -X POST http://localhost:8000/items \
  -H "Content-Type: application/json" \
  -d '{"name": "Laptop", "description": "Gaming laptop", "price": 999.99}'
```

**Get all items:**
```bash
curl http://localhost:8000/items
```