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

[Replace with home page screenshot]

### Product Browsing

[Replace with product categories screenshot]

[Replace with product details screenshot]

### User Account

[Replace with registration screenshot]

[Replace with profile screenshot]

### Shopping Cart and Wishlist

[Replace with cart screenshot]

[Replace with wishlist screenshot]

### Checkout and Orders

[Replace with checkout screenshot]

[Replace with order history screenshot]

## Database Design

The following class diagram illustrates the main entities and their relationships in the application.

[Replace with class diagram image]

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
└── .gitignore
```

## Payment Integration

Razorpay is integrated in test mode to demonstrate the online payment workflow. No real transactions are processed.

API credentials are kept outside the public repository.

