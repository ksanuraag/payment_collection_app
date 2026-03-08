# Loan Payment Collection App

A full-stack web application for managing loan customers and collecting EMI payments.

The system allows administrators to manage loan accounts, track EMI dues, record payments, and view payment history.

---

## Tech Stack

### Backend

* Django
* Django REST Framework
* PostgreSQL
* Gunicorn

### Frontend

* React.js
* Axios

### Deployment

* AWS EC2
* Nginx
* Gunicorn
* PostgreSQL

---

## Project Structure

```
payment_collection_app
│
├── backend
│   ├── loan_app
│   ├── project
│   ├── manage.py
│   └── requirements.txt
│
└── frontend
    ├── public
    ├── src
    ├── package.json
    └── package-lock.json
```

---

## Features

* View loan customers
* Track EMI due and status
* Record loan payments
* View payment history
* Django admin dashboard
* REST API for loan management

---

## Backend Setup (Django)

Navigate to backend directory:

```
cd backend
```

Create virtual environment:

```
python -m venv venv
source venv/bin/activate
```

Install dependencies:

```
pip install -r requirements.txt
```

Run migrations:

```
python manage.py migrate
```

Run development server:

```
python manage.py runserver
```

---

## Frontend Setup (React)

Navigate to frontend directory:

```
cd frontend
```

Install dependencies:

```
npm install
```

Run development server:

```
npm start
```

Build for production:

```
npm run build
```

---

## API Endpoints

| Endpoint                       | Description        |
| ------------------------------ | ------------------ |
| `/bank/customer/`              | List all customers |
| `/bank/payments/`              | Make a payment     |
| `/bank/payments/{account_no}/` | Payment history    |

---

## Deployment Architecture

```
Browser
   ↓
Nginx
   ↓
React Frontend
   ↓
Gunicorn
   ↓
Django Backend
   ↓
PostgreSQL
```

---

## Access URLs

Frontend

```
http://<server-ip>
```

Django Admin

```
http://<server-ip>/admin
```

API

```
http://<server-ip>/bank/
```

---

## Author

Anuraag K S

---
