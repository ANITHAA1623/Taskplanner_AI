---AI Task Helper API

**Objective
Build an AI-powered FastAPI service that generates a structured task plan using Groq LLM.

**Features
- Generate task plan using LLM
- Structured JSON response
- Health check endpoint
- Environment variable security
- Modular clean architecture

**Tech Stack
- FastAPI
- Groq LLM
- Python
- Pydantic
- python-dotenv

**Setup Instructions

** 1. Clone repository
git clone <your-repo-link>
cd taskplanner

** 2. Create virtual environment
python -m venv myenv

Activate (Windows):
venv\Scripts\activate

### 3. Install dependencies
pip install -r requirements.txt

### 4. Add .env file
Create `.env` and add:
GROQ_API_KEY=your_api_key

### 5. Run server
uvicorn app.main:app --reload

Open:
http://127.0.0.1:8000/docs

## API Endpoints

### POST /generate-plan
Input:
{ "task": "Learn Python" }

Output:
objective, steps, estimated_time, tips

### GET /health
Returns API status.

## SOLID Principles Used
- Single Responsibility → Separate routes, services, prompts, models
- Open/Closed → New prompts can be added without modifying core logic
- Dependency Inversion → Routes depend on service abstraction

## Testing
Postman collection included.
