# ShopHub - Django E-Commerce Application

A full-featured e-commerce website built with Django, featuring multiple pages, shopping cart, payment processing with Stripe, user authentication, and a complete order management system.

---

## 🚀 Features

### Frontend & Backend
- **Responsive Design**: Bootstrap 5 with mobile-first approach
- **Multiple Pages**: Home, Products, Product Detail, Cart, Checkout, Payment, Profile
- **User Authentication**: Register, Login, Logout, Profile management
- **Product Management**: Categories, Products with images, Stock tracking
- **Shopping Cart**: Add/Remove/Update items, Session-based cart
- **Search & Filter**: Product search, category filtering, sorting
- **Payment Integration**: Stripe payment processing
- **Order Management**: Complete order tracking with status updates
- **Admin Dashboard**: Full CRUD operations for products, categories, orders

### User Features
- Browse products by category
- Search products
- View product details with image gallery
- Add to cart with quantity selection
- Update cart quantities
- Secure checkout process
- Credit card payment (Stripe)
- Order history
- User profile

---

## 📁 Project Structure

```
ecommerce/
├── core/                  # Project settings
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── store/                 # Store app (products, home)
│   ├── models.py          # Product, Category, ProductImage models
│   ├── views.py           # Product listing, details, search
│   ├── urls.py
│   ├── admin.py
│   └── management/        # Custom commands
│       └── commands/
│           └── load_sample_data.py
├── accounts/              # User authentication
│   ├── views.py           # Login, Register, Profile
│   ├── forms.py           # User forms
│   └── urls.py
├── cart/                  # Shopping cart
│   ├── cart.py            # Cart class
│   ├── views.py           # Cart operations
│   ├── context_processors.py
│   └── urls.py
├── orders/                # Order management
│   ├── models.py          # Order, OrderItem models
│   ├── views.py           # Checkout, Payment
│   ├── forms.py
│   ├── admin.py
│   └── urls.py
├── templates/             # HTML templates
│   ├── base.html
│   ├── store/
│   ├── accounts/
│   ├── cart/
│   └── orders/
├── static/                # Static files (CSS, JS, images)
├── media/                 # Uploaded files
├── manage.py
└── requirements.txt
```

---


| Page              | URL                         | Description                  |
|-------------------|-----------------------------|------------------------------|
| Home              | `/`                         | Homepage with featured items |
| Products          | `/products/`                | All products with filters    |
| Product Detail    | `/product/<slug>/`          | Single product view          |
| Category          | `/category/<slug>/`         | Products by category         |
| Cart              | `/cart/`                    | Shopping cart                |
| Checkout          | `/orders/checkout/`         | Shipping information         |
| Payment           | `/orders/payment/`          | Stripe payment form          |
| Order Success     | `/orders/payment/success/`  | Confirmation page            |
| Order Detail      | `/orders/order/<number>/`   | Order details                |
| Login             | `/accounts/login/`          | User login                   |
| Register          | `/accounts/register/`       | User registration            |
| Profile           | `/accounts/profile/`        | User profile & orders        |
| About             | `/about/`                   | About page                   |
| Contact           | `/contact/`                 | Contact page                 |
| Admin             | `/admin/`                   | Django admin panel           |

---
