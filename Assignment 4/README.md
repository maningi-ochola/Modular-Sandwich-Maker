
# Assignment 4 - FastAPI Implementation

## Description
This project demonstrates a simple API built using FastAPI.

## Endpoints
- GET / - Returns a Hello World message.
- GET /items/{item_id} - Returns an item ID and optional query parameter.
- PUT /items/{item_id} - Updates an item using a request body.

## Running the Application
Install the required packages:

pip install fastapi
pip install "uvicorn[standard]"

Run the server:

uvicorn main:app --reload

Open the interactive API documentation:

http://127.0.0.1:8000/docs
