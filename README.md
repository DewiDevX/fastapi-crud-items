# FastAPI CRUD Items

Project ini merupakan implementasi REST API sederhana menggunakan FastAPI, SQLAlchemy, dan SQLite.

## Teknologi
- FastAPI
- SQLAlchemy
- SQLite
- Pydantic
- Uvicorn

## Instalasi

Clone repository
git clone https://github.com/DewiDevX/fastapi-crud-items.git
Masuk folder
cd fastapi-crud-items
Install dependency
pip install -r requirements.txt

## Menjalankan Server

uvicorn main:app --reload
Server berjalan di
http://127.0.0.1:8000

## Dokumentasi API

Swagger UI tersedia di
http://127.0.0.1:8000/docs

## Endpoint

GET /items/

GET /items/{id}

## Contoh Response

[
 {
   "id": 1,
   "name": "Laptop",
   "description": "Laptop gaming"
 }
]
