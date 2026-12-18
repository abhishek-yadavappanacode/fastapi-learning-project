@"
# FastAPI Backend

A REST API built with FastAPI and Python.

## Setup

    python -m venv venv
    venv\Scripts\activate
    pip install -r requirements.txt

## Run

    uvicorn main:app --reload

## API Docs

- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc
"@ | Out-File -Encoding utf8 README.md