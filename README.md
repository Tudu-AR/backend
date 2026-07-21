# Backend

Basic backend setup using Python and a virtual environment.

## Setup

### 1. Create virtual environment

python3 -m venv .venv
source .venv/bin/activate

### 2. Install dependencies

pip install -r requirements.txt

### 3. Environment variables

Create a `.env` file in the project root.

### 4. Run the server

uvicorn app.main:app --reload

## Project Structure

app/
    main.py
    core/
    api/
    models/
    schemas/
    services/

## Tests

pytest

## License

MIT
