# 🚗 Renta_Car — Car Rental REST API

REST API for a car-rental service: owners list their cars, clients book them for specific dates, and both sides chat in real time.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/DRF-A30000?logo=django&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white)

## ✨ Features

- **JWT authentication** — registration, login, token refresh (SimpleJWT)
- **Cars CRUD** with a custom `IsOwnerOrAdmin` permission — only the owner can edit their car
- **Filtering** of cars by brand, price, year, status (django-filter)
- **Bookings** with date-overlap validation — a car can't be booked twice for the same dates
- **Real-time chat** between client and owner for each booking (Django Channels + WebSockets + Redis)
- **Reviews & ratings** (1–5) — one review per completed booking
- Email notifications to users
- Car photos and **3D models (.glb)** upload
- Interactive API docs with **Swagger** (drf-yasg)

## 🗂 Data model

```
User ──< Car ──< Booking (Dogovor) ──< Message
                     │
                     └── Review (1:1)
```

## 🛠 Tech stack

Python · Django · Django REST Framework · SimpleJWT · django-filter · Django Channels · Redis · drf-yasg · Pillow

## ▶️ Run locally

```bash
git clone https://github.com/Sulaimonov287/Renta_Car.git
cd Renta_Car
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Redis is required for the WebSocket chat
docker run -d -p 6379:6379 redis

python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Swagger UI: `http://127.0.0.1:8000/swagger/`

## 🔌 Main endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/register/` | Register a new user |
| POST | `/login/` | Get JWT access & refresh tokens |
| POST | `/token/refresh/` | Refresh the access token |
| GET/POST | `/cars/` | List (with filters) / create cars |
| GET/POST | `/bookings/` | My bookings / book a car |
| GET/POST | `/messages/?dogovor=<id>` | Chat history for a booking |
| WS | `/ws/chat/<booking_id>/` | Real-time chat |
