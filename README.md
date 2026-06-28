# Smart Parking System

A web-based parking management system built with Django and PostgreSQL.

## Features
- User registration and login
- View parking slot availability (color-coded)
- Reserve slots with date and time
- Online payment via JazzCash (demo mode available)
- QR code ticket generation
- Reservation history
- Admin dashboard with analytics
- Admin slot management

## Setup Instructions

### 1. Prerequisites
- Python 3.11+
- PostgreSQL 16
- Git

### 2. Create Virtual Environment
```bash
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Linux/Mac
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Database (PostgreSQL)
Create database and user:
```sql
CREATE DATABASE smart_parking_db;
CREATE USER parking_user WITH PASSWORD 'yourpassword123';
GRANT ALL PRIVILEGES ON DATABASE smart_parking_db TO parking_user;
```

### 5. Configure .env File
Edit `.env` with your actual values:
```
SECRET_KEY=your-secret-key-here
DEBUG=True
DB_NAME=smart_parking_db
DB_USER=parking_user
DB_PASSWORD=yourpassword123
DB_HOST=localhost
DB_PORT=5432
JAZZCASH_MERCHANT_ID=your_merchant_id
JAZZCASH_PASSWORD=your_jazzcash_password
JAZZCASH_INTEGRITY_SALT=your_integrity_salt
```

### 6. Run Migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Create Admin Superuser
```bash
python manage.py createsuperuser
```
Then go to http://127.0.0.1:8000/admin/ and set account_type to 'admin' for your user.

### 8. Run the Server
```bash
python manage.py runserver
```

Visit http://127.0.0.1:8000

## URLs
| URL | Description |
|-----|-------------|
| / | Redirect to slot list |
| /slots/ | View parking slots |
| /accounts/login/ | Login |
| /accounts/register/ | Register |
| /reservations/history/ | My bookings |
| /dashboard/ | Admin dashboard |
| /dashboard/slots/ | Manage slots |
| /admin/ | Django admin |

## JazzCash Integration
- For testing: use the "Simulate Successful Payment" button
- For live: add real credentials to .env and change JAZZCASH_URL in settings.py to the live URL

## Project Structure
```
smart_parking/
├── core/               # Django project settings and URLs
├── accounts/           # User authentication
├── slots/              # Parking slot management
├── reservations/       # Booking logic
├── payments/           # JazzCash payment integration
├── qr_codes/           # QR ticket generation
├── dashboard/          # Admin dashboard
├── templates/          # HTML templates
├── static/             # CSS, JS
├── media/              # QR code images
├── .env                # Environment variables (do not commit)
└── requirements.txt
```
