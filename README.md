# Ecommerce Shopping

A full-stack ecommerce application with a React storefront and a Django REST API. It supports customer shopping, JWT authentication, product and order management, Razorpay payments, reviews, seller tools, and an administration portal.

## Features

- User registration, login, profiles, and role-based access
- Product browsing, categories, search, and product details
- Shopping cart and persistent order history
- Razorpay checkout and payment verification
- Product reviews and ratings
- Seller product and order management
- Admin dashboard, staff permissions, user management, audit logs, and user impersonation

## Technology

| Layer | Stack |
| --- | --- |
| Frontend | React, Vite, React Router, Tailwind CSS, Axios, Recharts |
| Backend | Django, Django REST Framework, Simple JWT |
| Database | PostgreSQL |
| Media | Cloudinary |
| Payments | Razorpay |

## Requirements

- Python 3.10 or newer
- Node.js 20.19 or newer
- PostgreSQL
- A Cloudinary account
- A Razorpay account for checkout

## Local Setup

### 1. Clone

```bash
git clone https://github.com/Clvtch720/ecommerce-shopping.git
cd ecommerce-shopping
```

### 2. Configure the backend

Create `backend/.env`:

```ini
SECRET_KEY=replace-with-a-long-random-secret
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost

DB_NAME=ecommerce
DB_USER=postgres
DB_PASSWORD=your-database-password
DB_HOST=localhost
DB_PORT=5432

CLOUDINARY_CLOUD_NAME=your-cloudinary-cloud-name
CLOUDINARY_API_KEY=your-cloudinary-api-key
CLOUDINARY_API_SECRET=your-cloudinary-api-secret

RAZORPAY_KEY_ID=your-razorpay-key-id
RAZORPAY_KEY_SECRET=your-razorpay-key-secret
```

Create the virtual environment and install dependencies:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

The API will be available at `http://127.0.0.1:8000`.

### 3. Configure the frontend

Create `frontend/.env`:

```ini
VITE_API_BASE_URL=http://127.0.0.1:8000
```

In a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

The development site will be available at `http://localhost:5173`.

## API Overview

| Area | Base path |
| --- | --- |
| Authentication | `/api/auth/` |
| JWT tokens | `/api/auth/token/` |
| Products and categories | `/api/` |
| Orders and payments | `/api/orders/` |
| Reviews | `/api/reviews/` |
| Django admin | `/admin/` |

## Project Structure

```text
backend/
  main/       Django configuration and root URLs
  users/      Accounts, authentication, staff, and audit logs
  store/      Categories and products
  orders/     Orders and payment integration
  reviews/    Product reviews
frontend/
  src/
    components/
    context/
    layouts/
    pages/
    utils/
```

## Scripts

Run Django checks and tests:

```bash
cd backend
python manage.py check
python manage.py test
```

Run frontend checks:

```bash
cd frontend
npm run lint
npm run build
```
