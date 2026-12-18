# Grocery Express

A Django-based multi-vendor grocery e-commerce web application that allows customers to browse products, manage their shopping carts, place orders, and make online payments.

## Features

- **User Authentication:** Customer registration, login, logout and profile management.
- **Product Browsing:** Browse grocery products across different categories.
- **Product Search:** Search for products and view product details.
- **Shopping Cart:** Add products, update quantities and manage cart items.
- **Wishlist:** Save products for later.
- **Address Management:** Add and manage delivery addresses.
- **Order Management:** Place orders and view order history.
- **Payment Integration:** Razorpay test-mode payment integration.
- **Vendor Management:** Vendor-related product management.
- **Admin Management:** Manage customers, products, categories and orders.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django | Web framework |
| SQLite3 | Database |
| HTML5 | Page structure |
| CSS3 | Styling |
| JavaScript | Frontend functionality |
| Bootstrap | UI components |
| Razorpay | Test payment integration |

## Screenshots

### Home Page

![Home Page](screenshots/home.png)

### Product Browsing

![Categories](screenshots/categories.png)

![Product Details](screenshots/product-details.png)

### User Account

![Registration](screenshots/registration.png)

![Profile](screenshots/profile.png)

### Shopping Cart and Wishlist

![Cart](screenshots/cart.png)

![Wishlist](screenshots/wishlist.png)

### Checkout and Orders

![Checkout](screenshots/checkout1.png)
![Checkout](screenshots/checkout2.png)

![Orders](screenshots/orders.png)

## Database Design

The following class diagram illustrates the main entities and their relationships in the application.

![Class Diagram](screenshots/class-diagram.png)

## Databases

The following screenshots show the database tables used in Grocery Express.

### Users and Customers
![Users](screenshots/db-users.png)

![Customers](screenshots/db-customers.png)

### Products
![Products](screenshots/db-products.png)

### Orders and Payments
![Orders](screenshots/db-orders-placed.png)

![Payments](screenshots/db-payments.png)

### Wishlists
![Wishlists](screenshots/db-wishlists.png)

### Database Overview
![Database Overview](screenshots/db.png)

## Testing

The application was tested against the following scenarios.

| Test Case | Expected Result | Status |
|---|---|---|
| Customer registration | Customer account is created | Passed |
| Product search | Relevant products are displayed | Passed |
| Add to cart | Selected product is added to cart | Passed |
| Wishlist management | Products can be added to wishlist | Passed |
| Address management | Delivery address is saved | Passed |
| Order placement | Customer order is placed | Passed |
| Order history | Previous orders are displayed | Passed |
| Payment integration | Test payment flow is processed | Passed |

## Project Structure

```text
Grocery-Express/
│
├── screenshots/
│
├── ge/
│   ├── app/
│   │   ├── migrations/
│   │   ├── static/
│   │   ├── templates/
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── forms.py
│   │   └── urls.py
│   │
│   ├── ge/
│   │   ├── settings.py
│   │   ├── urls.py
│   │   ├── asgi.py
│   │   └── wsgi.py
│   │
│   └── manage.py
│
├── .gitignore
└── README.md
```

## Payment Integration

Razorpay is integrated in test mode to demonstrate the online payment workflow. No real transactions are processed.

API credentials are kept outside the public repository.

