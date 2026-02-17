# SPA and Wellness Demonstration

SPA and Wellness is a full-stack web application designed to manage spa services, bookings, practitioners, packages, and client interactions. It features a **React frontend** and a **Laravel backend** with a RESTful API for seamless integration.

---

## 🌐 Features

### Public Features
- Browse services and packages
- View practitioners and their availability
- Read testimonials, reviews, and FAQs
- Access gallery and general information
- Currency exchange rates for international clients

### User Features (Authenticated)
- Register, login, and manage profile
- Book, reschedule, or cancel appointments
- Review practitioners and services
- Access notifications and gift cards
- Secure payments and booking management

### Admin Features
- Manage bookings, services, packages, clients, and practitioners
- Approve, feature, or delete reviews
- Manage promo codes, communications, email templates
- Dashboard with statistics, revenue charts, and reports
- Manage gallery, FAQs, and testimonials
- Update business settings and hours

---

## 🛠 Technology Stack

- **Frontend:** React.js  
- **Backend:** Laravel (PHP)  
- **Database:** MySQL / MariaDB  
- **Authentication:** Laravel Sanctum  
- **Payment Integration:** Stripe / Payment APIs  
- **Version Control:** Git & GitHub  

---

## 📁 Backend API Structure

Laravel API routes are structured as:

- **Public Routes:** Authentication, services, packages, practitioners, reviews, FAQs, gallery, settings
- **Protected Routes:** User bookings, reviews, payments, notifications, gift cards
- **Admin Routes:** Dashboard, bookings, services, practitioners, clients, packages, promo codes, communications, reports, settings, gallery, FAQs, testimonials

Example API controllers:
```php
AuthController, BookingController, ServiceController, PractitionerController,
ReviewController, PackageController, PaymentController, ClientController,
DashboardController, SettingController, CommunicationController,
GalleryController, FaqController, TestimonialController
````

---

## 🚀 Installation

### Backend (Laravel)

1. Clone the repository:

   ```bash
   git clone https://github.com/ashoknepalofficial/SPA_and_Wellness.git
   cd SPA_and_Wellness/backend
   ```
2. Install dependencies:

   ```bash
   composer install
   ```
3. Copy `.env` file and configure database and API keys:

   ```bash
   cp .env.example .env
   ```
4. Generate app key:

   ```bash
   php artisan key:generate
   ```
5. Run migrations and seeders:

   ```bash
   php artisan migrate --seed
   ```
6. Start the server:

   ```bash
   php artisan serve
   ```

### Frontend (React)

1. Navigate to the frontend folder:

   ```bash
   cd ../app
   ```
2. Install dependencies:

   ```bash
   npm install
   ```
3. Start the development server:

   ```bash
   npm start
   ```

---

## 🔗 Environment Variables

### Backend `.env`

* `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` → Database credentials
* `SANCTUM_STATEFUL_DOMAINS` → Frontend URL for authentication
* `STRIPE_KEY`, `STRIPE_SECRET` → Payment API keys

### Frontend `.env`

* `REACT_APP_API_URL` → URL of the Laravel API
* `REACT_APP_STRIPE_KEY` → Stripe public key

---

## 📦 Folder Structure

```
backend/       # Laravel backend
app/      # React frontend
README.md
```

---

## 📄 API Documentation

* **Authentication:** `/register`, `/login`, `/forgot-password`, `/reset-password`
* **Bookings:** `/bookings`, `/my-bookings`, `/bookings/{id}/cancel`, `/bookings/{id}/reschedule`
* **Services & Practitioners:** `/services`, `/practitioners`, `/services/{id}/available-slots`
* **Admin:** `/admin/dashboard`, `/admin/bookings`, `/admin/services`, `/admin/practitioners`, `/admin/clients`, `/admin/reviews`

For full API endpoints, refer to the `routes/api.php` file.

---

## 📞 Contact

For questions or support, contact **Ashok Nepal** at `ashoknepalofficial@gmail.com`.

```
