# BlissBox Django Project

A Django-based dessert ordering platform with DIY ingredient box customization.

## Setup Instructions

1. **Create Virtual Environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run Migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

4. **Create Superuser**
   ```bash
   python manage.py createsuperuser
   ```

5. **Collect Static Files**
   ```bash
   python manage.py collectstatic --noinput
   ```

6. **Run Development Server**
   ```bash
   python manage.py runserver
   ```

7. **Access the Application**
   - Main site: http://127.0.0.1:8000/
   - Admin panel: http://127.0.0.1:8000/admin/

## Project Structure

```
blissbox_project/
├── blissbox_project/       # Project settings
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── desserts/               # Main app
│   ├── migrations/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
├── templates/              # HTML templates
│   └── desserts/
│       ├── index.html
│       ├── piespage.html
│       ├── cupcakespage.html
│       ├── productpage.html
│       ├── wishlist.html
│       ├── payment.html
│       ├── Receipt_page.html
│       ├── signin.html
│       └── signup.html
├── static/                 # Static files
│   ├── css/
│   └── images/
├── media/                  # User uploads
├── manage.py
└── requirements.txt
```

## Features

- 🏠 Homepage with featured desserts
- 🥧 Product listings (Pies, Cupcakes)
- 📦 Product detail pages
- ❤️ Wishlist functionality
- 🛒 Shopping cart
- 💳 Payment processing
- 📄 Order receipts
- 👤 User authentication (Sign in/Sign up)
- 🔐 Admin panel for content management

## Models

- **Category**: Product categories (Pies, Cupcakes, etc.)
- **Product**: Dessert products with details
- **Wishlist**: User wishlist items
- **Order**: Customer orders
- **OrderItem**: Individual items in orders

## Admin Panel

Access the admin panel at `/admin/` to:
- Add/edit products
- Manage categories
- View orders
- Manage users
- Track wishlists

## Notes

- All CSS files are preserved exactly as provided
- Static files are served from the `static/` directory
- Media files (product images) are stored in `media/`
- Default database is SQLite (easily switchable to PostgreSQL/MySQL)

## Production Deployment

Before deploying to production:
1. Change `DEBUG = False` in settings.py
2. Set a secure `SECRET_KEY`
3. Configure `ALLOWED_HOSTS`
4. Use a production database (PostgreSQL recommended)
5. Set up proper static file serving (WhiteNoise or CDN)
6. Configure HTTPS

## Support

For issues or questions, refer to Django documentation:
https://docs.djangoproject.com/
