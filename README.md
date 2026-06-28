# Smart Parking System

**Final Year Project** by **Timsal Zainab**

A full-stack web-based parking management system built with Django and PostgreSQL, featuring real-time slot availability, online payments via JazzCash, and QR code ticket generation.

---

## Features

- User registration and login
- Real-time parking slot availability (color-coded: available / reserved)
- Reserve slots with date and time selection
- Online payment via JazzCash (demo + live mode)
- QR code ticket generation upon booking
- Reservation history for users
- Admin dashboard with analytics
- Admin panel for slot management

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.11+, Django |
| Database | PostgreSQL 16 |
| Frontend | HTML, CSS, JavaScript |
| Payments | JazzCash API |
| QR Codes | Python qrcode library |

---

## Getting Started

### Prerequisites
- Python 3.11+
- PostgreSQL 16
- Git

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/smart-parking-system.git
cd smart-parking-system
```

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

### 4. Configure Environment Variables

Copy the example env file and fill in your values:
```bash
cp .env.example .env
```

Then edit `.env`:
```
SECRET_KEY=your-random-secret-key-here
DEBUG=True
DB_NAME=smart_parking_db
DB_USER=parking_user
DB_PASSWORD=your_db_password
DB_HOST=localhost
DB_PORT=5432
JAZZCASH_MERCHANT_ID=your_merchant_id
JAZZCASH_PASSWORD=your_jazzcash_password
JAZZCASH_INTEGRITY_SALT=your_integrity_salt
```

To generate a Django secret key:
```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

### 5. Set Up PostgreSQL Database
```sql
CREATE DATABASE smart_parking_db;
CREATE USER parking_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE smart_parking_db TO parking_user;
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
Then visit `http://127.0.0.1:8000/admin/` and set `account_type` to `admin` for your user.

### 8. Run the Server
```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000`

---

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
├── static/             # CSS, JS assets
├── media/              # Generated QR code images
├── .env.example        # Environment variable template
└── requirements.txt    # Python dependencies
```

---

## URL Reference

| URL | Description |
|-----|-------------|
| `/` | Redirect to slot list |
| `/slots/` | View parking slots |
| `/accounts/login/` | Login |
| `/accounts/register/` | Register |
| `/reservations/history/` | My bookings |
| `/dashboard/` | Admin dashboard |
| `/dashboard/slots/` | Manage slots |
| `/admin/` | Django admin panel |
| `/payments/callback/` | JazzCash payment callback |

---

## JazzCash Integration

- **Demo mode:** Click "Simulate Successful Payment" to test the full booking flow without real credentials.
- **Live mode:** Add your real JazzCash credentials to `.env` and update `JAZZCASH_URL` in `settings.py` to the production URL.

---

## Development Note

This project was developed with the assistance of AI tools as part of a Final Year Project. All logic, design decisions, and integration were guided and implemented by the developer.

---

## Developer

**Timsal Zainab**
Final Year Project — BS Computer Science

---

## License

This project is for academic purposes.

