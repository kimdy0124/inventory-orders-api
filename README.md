# Inventory & Orders API (Laravel)

A backend API project built with Laravel to manage products, inventory, and customer orders.

## 🚀 Features

- Product CRUD API
- Order creation API
- Inventory validation (stock check)
- Automatic stock deduction after order
- Relational database design (Products, Orders, OrderItems)
- RESTful API architecture

## 🛠 Tech Stack

- PHP (Laravel)
- SQLite (can be switched to MySQL)
- Eloquent ORM
- REST API

## 📦 API Endpoints

### Products

- GET /api/products
- POST /api/products
- GET /api/products/{id}
- PUT /api/products/{id}
- DELETE /api/products/{id}

### Orders

- GET /api/orders
- POST /api/orders

## 📥 Example Request (Create Product)

```json
POST /api/products
{
  "name": "Vitamin C",
  "sku": "VIT-C-001",
  "price": 19.99,
  "stock": 100
}

📥 Example Request (Create Order)

POST /api/orders
{
  "customer_name": "David Kim",
  "items": [
    {
      "product_id": 1,
      "quantity": 2
    }
  ]
}

📤 Example Response

{
  "id": 1,
  "customer_name": "David Kim",
  "total_amount": 39.98,
  "items": [
    {
      "product_id": 1,
      "quantity": 2
    }
  ]
}

💡 Key Concepts Learned
Laravel MVC architecture
Eloquent relationships (hasMany, belongsTo)
Request validation
Database transactions
RESTful API design
🧪 How to Run
git clone <your-repo-url>
cd inventory-orders-api

composer install
cp .env.example .env
php artisan key:generate

php artisan migrate

php -S 127.0.0.1:9001 router.php
📌 Author

DongYun (David) Kim