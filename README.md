# Chatbot Project

A full-stack chatbot application with a React frontend and Python FastAPI backend.

## Project Structure

```
chatbot-project/
├── frontend/       # React + Vite frontend
├── backend/        # Python FastAPI backend
├── .gitignore
└── README.md
```

## Getting Started

### Backend

1. Navigate to the backend directory:

```bash
cd backend
```

2. Create a virtual environment and activate it:

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Start the server:

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at http://localhost:8000.

### Frontend

1. Navigate to the frontend directory:

```bash
cd frontend
```

2. Install dependencies:

```bash
npm install
```

3. Start the development server:

```bash
npm run dev
```

The app will be available at http://localhost:5173.

## API Endpoints

### POST /chat

Send a message to the chatbot.

**Request:**

```json
{
  "message": "Hello!"
}
```

**Response:**

```json
{
  "reply": "You said: Hello! -- I'm a simple chatbot. I echo your messages for now!"
}
```
