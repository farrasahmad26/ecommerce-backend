# RevoShop

A RESTful API backend for an e-commerce platform built with Flask and PostgreSQL. RevoShop manages products, categories, users, orders, authentication, checkout, and inventory.

## Project Links

- **Live Website:** [RevoShop](https://revocoffee.vercel.app/)
- **Backend API:** [Render](https://module-2-farrasahmad26.onrender.com)
- **Backend Repository:** [GitHub](https://github.com/farrasahmad26/ecommerce-backend)
- **API Documentation:** [Postman Collection](https://documenter.getpostman.com/view/57322437/2sBYApzD2K)

## Overview

RevoShop is a REST API backend for a simple e-commerce platform. It provides product, category, user, and order management through JSON-based HTTP endpoints.

The API includes JWT authentication, role-based authorization, soft deletion, product slugs, checkout details, server-calculated shipping costs, and automatic inventory management.

## Features Implemented

- Public user registration and JWT login at `/auth/login`.
- Role-based access control for `admin` and `user` roles.
- Admin-only CRUD operations for products and categories.
- Admin-only user management and order deletion.
- Soft deletion and restore endpoints for users, products, categories, and orders.
- Unique product slugs, with ID-safe fallback slugs for numeric names.
- Many-to-many relationship between orders and products through `order_items`, including quantity and `price_at_order`.
- Server-calculated regular, fast, and cargo shipping costs.
- **Inventory Management:**
  - Automatic stock reduction after successful order creation.
  - Stock availability validation before checkout.
  - Rejection of checkout requests when stock is insufficient.
  - Transactional stock updates during order creation.
  - Automatic stock restoration when an order is cancelled.
  - Prevention of duplicate stock restoration.
- Checkout field validation, including Indonesian phone numbers and 5-digit postal codes.
- Public endpoints only expose active resources by default; admins can include inactive resources with `include_inactive=true`.
- Error handling for database constraints, insufficient stock, invalid requests, and authorization failures.
- Deletion guards for products and categories that are still in use.

## Technologies Used

- Python
- Flask
- Flask-CORS
- Flask-JWT-Extended
- Flask-Migrate
- SQLAlchemy
- PostgreSQL
- pgAdmin
- pytest
- Locust
- python-dotenv
- Gunicorn

## Database Overview

RevoShop uses PostgreSQL with the following tables:

| Table | Description |
|---|---|
| `users` | Registered users with username, email, password hash, role, active status, and soft-delete timestamp |
| `categories` | Product categories with description, image, active status, and soft-delete timestamp |
| `products` | Products with name, slug, description, price, stock quantity, category, image, and soft-delete timestamp |
| `orders` | Customer orders with owner, total price, shipping cost, status, checkout details, and soft-delete timestamp |
| `order_items` | Association table linking orders to products, with quantity and price at order time |

Valid order statuses are `pending`, `completed`, and `cancelled`.

## Entity Relationship Diagram (ERD)

![RevoShop Database ERD](screenshot-sql-diagram.png)

## Repository Structure

```text
.
├── app.py
├── configuration/
│   └── extensions.py
├── model/
│   └── models.py
├── routes/
│   ├── auth_route.py
│   ├── categories_route.py
│   ├── orders_route.py
│   ├── products_route.py
│   └── users_route.py
├── validation/
│   ├── categories_validation.py
│   ├── orders_validation.py
│   ├── products_validation.py
│   ├── users_validation.py
│   └── validate.py
├── tests/
│   ├── conftest.py
│   ├── test_categories.py
│   ├── test_cors.py
│   ├── test_orders.py
│   ├── test_products.py
│   └── test_users.py
├── locustfile.py
├── requirements.txt
├── queries.sql
├── schema.sql
├── seed.sql
├── migrations/
├── migrations-copy/
├── Procfile
├── .env.example
└── .gitignore
```

## Setup / Installation

### Prerequisites

- Python 3.x
- PostgreSQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/farrasahmad26/ecommerce-backend.git
cd ecommerce-backend
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
```

**Windows:**

```bash
venv\Scripts\activate
```

**macOS / Linux:**

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file from the example:

**Windows:**

```bash
copy .env.example .env
```

**macOS / Linux:**

```bash
cp .env.example .env
```

Configure the required environment variables:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/revoshop_db
JWT_SECRET_KEY=replace-with-a-long-random-secret-key
FLASK_DEBUG=True
CORS_ORIGINS=http://localhost:3000,https://revocoffee.vercel.app
```

`CORS_ORIGINS` accepts a comma-separated list of frontend origins. Trailing slashes are removed automatically.

Never commit your `.env` file or expose production credentials.

### 5. Create the PostgreSQL database

```sql
CREATE DATABASE revoshop_db;
```

### 6. Apply database migrations

Run the existing Flask-Migrate migrations:

```bash
flask db upgrade
```

This applies the database schema using the project's migration history.

The repository also includes `schema.sql` and `seed.sql` for manual database setup and seeding. Use the appropriate setup method for your database rather than applying both methods blindly.

### 7. Run the application

```bash
flask run
```

The development server starts at:

```text
http://localhost:5000
```

## Deployment

The application is deployed using the following services:

| Component | Platform | URL |
|---|---|---|
| Frontend | Vercel | [revocoffee.vercel.app](https://revocoffee.vercel.app/) |
| Backend API | Render | [module-2-farrasahmad26.onrender.com](https://module-2-farrasahmad26.onrender.com) |
| Database | Supabase | PostgreSQL |

The Render/Gunicorn process is defined in `Procfile`:

```text
web: gunicorn "app:create_app()"
```

On Render's free tier, the service may take several seconds to start after being idle.

## API Endpoints

Full API documentation: [View Postman Documentation](https://documenter.getpostman.com/view/57322437/2sBYApzD2K)

Endpoints protected by JWT require:

```text
Authorization: Bearer <access_token>
```

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/auth/login` | Public | Authenticate with email and password; returns a JWT and user object |
| POST | `/users` | Public/Admin | Register a user. Public registration always creates a `user`; an admin may create an admin |
| GET | `/users` | Admin | Get users. Add `?include_inactive=true` to include deactivated users |
| GET | `/users/<id>` | Admin | Get a user. Add `?include_inactive=true` to include inactive users |
| PUT | `/users/<id>` | Admin | Update a user's profile, password, or role |
| DELETE | `/users/<id>` | Admin | Deactivate a user; an admin cannot deactivate their own account |
| PUT | `/users/restore/<id>` | Admin | Restore a deactivated user |
| GET | `/categories` | Public | Get active categories. Admins may add `?include_inactive=true` |
| GET | `/categories/<id>` | Public/Admin | Get a category. Admins may include inactive categories |
| POST | `/categories` | Admin | Create a category |
| PUT | `/categories/<id>` | Admin | Update a category |
| DELETE | `/categories/<id>` | Admin | Soft-delete a category when it has no active products |
| PUT | `/categories/restore/<id>` | Admin | Restore a category |
| GET | `/products` | Public/Admin | Get active products. Supports `category_id`; admins may add `include_inactive=true` |
| GET | `/products/<id>` | Public/Admin | Get a product by ID. Admins may include inactive products |
| GET | `/products/<slug>` | Public | Get an active product by slug |
| POST | `/products` | Admin | Create a product and generate or validate a unique slug |
| PUT | `/products/<id>` | Admin | Update a product |
| DELETE | `/products/<id>` | Admin | Soft-delete a product unless it is used by an active order |
| PUT | `/products/restore/<id>` | Admin | Restore a product |
| GET | `/orders` | JWT | Users see their own orders; admins see all orders |
| GET | `/orders/<id>` | JWT/Admin | Get an order if the caller owns it or is an admin |
| POST | `/orders` | JWT | Create an order, validate stock, calculate shipping, and reduce stock |
| PUT | `/orders/<id>` | Owner/Admin | Update an order status. Only admins may set `completed`; cancelling restores stock |
| DELETE | `/orders/<id>` | Admin | Soft-delete an order |

## Shipping Costs

Shipping costs are calculated by the backend and cannot be supplied by the client:

- `regular`: `5` below subtotal `50`; free when subtotal is at least `50`.
- `fast`: `15`.
- `cargo`: `8`.

## Authentication and Authorization

- Access tokens expire after one day.
- A stale token is invalidated if the user is deactivated or their role changes.
- Public registration cannot assign the `admin` role.
- Admins cannot change their own role or deactivate their own account.
- A deactivated account cannot log in or use an existing token.
- Product and category write operations require the `admin` role.
- Customers can only access and cancel their own orders.

## Testing

Run the automated test suite:

```bash
pytest -v
```

The test suite covers API behavior, authentication, authorization, product and category management, order management, and stock management.

### Stock Management Test Scenarios

- Successful checkout decreases product stock.
- Checkout with insufficient stock returns an error.
- Failed checkout does not create an order or modify stock.
- Order cancellation restores product stock.
- Repeated cancellation does not restore stock twice.

### Pytest Results

![Pytest Results 1](screenshot-pytest-1.png)

![Pytest Results 2](screenshot-pytest-2.png)

![Pytest Results 3](screenshot-pytest-3.png)

## Performance Testing

Locust is used for load testing and evaluating API performance under simulated user traffic.

### Locust Load Test Results

![Locust Load Test Results](total_requests_per_second_1787921696.681.png)

## Author

**Farras Ahmad F**

GitHub: [@farrasahmad26](https://github.com/farrasahmad26)
