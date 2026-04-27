# MamaCare AI

A digital health platform for maternal and child wellness that combines Laravel, web interfaces, and WhatsApp integration to support pregnant women, new mothers, and caregivers in Tanzania and East Africa.

---

## Overview

MamaCare AI is a hybrid health management system built for low-resource settings. It supports:

- mother intake and registration via web forms
- WhatsApp-based confirmation and outreach
- mother dashboard access for ongoing health tracking
- an administrative panel for finance, CRM, healthcare records, and reporting

The platform is designed to connect community health workflows with digital tools and mobile messaging.

---

## Key Capabilities

- **Mother Registration** – capture maternal intake data, location, pregnancy status, due date, and child details.
- **WhatsApp Integration** – send registration confirmation and notifications through the WhatsApp bot service.
- **Role-Based Access** – separate mother-facing dashboard and admin console.
- **Admin Operations** – manage vouchers, customers, suppliers, accounts, imports, sales, and reports.
- **Multi-language Support** – the system supports Swahili and English flows.
- **Health Workflow Foundation** – designed for pregnancy tracking, appointment planning, and maternal support.

---

## Technology Stack

| Layer | Technology |
|-------|------------|
| Backend | Laravel 13 (PHP) |
| Frontend Build | Vite, Tailwind CSS, Bootstrap |
| Bot Service | Node.js / WhatsApp Web.js |
| Database | SQLite / MySQL compatible |
| Auth | Laravel authentication |
| Queue | Laravel queue / database |

---

## Project Structure

- `app/Http/Controllers` – core controllers for mother intake, auth, admin pages, and API webhook handling
- `routes/web.php` – public landing pages, mother auth, admin routes, and webhook endpoints
- `resources/` – frontend assets and styling
- `whatsapp-bot/` – Node.js WhatsApp bot service and integration layer
- `database/seeders/` – initial demo data and admin/test accounts

---

## Running the Project

```bash
cd /Users/ai4dlab/Desktop/MamaCare
composer install
npm install --legacy-peer-deps
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan db:seed
npm run dev
```

---

## Access Points

- **Admin login:** `http://localhost:8000/login`
- **Mother login:** `http://localhost:8000/mother/login`
- **Admin dashboard:** `http://localhost:8000/admin/dashboard`

---

## Demo Credentials

For local testing, the seeders create the following user accounts:

- **Admin**: `info@malkia.co.tz` / `Admin@123`
- **Test user**: `test@example.com` / `password`

---

## WhatsApp Integration

The platform uses a separate `whatsapp-bot` service to send messages via WhatsApp. The Laravel backend stores message records and dispatches them through the bot API.

---

## Notes

This project is a working prototype designed to support maternal health intake, digital notifications, and administrative workflows. It is built for rapid adaptation and extension.

---

## License

This project is released under the MIT License.


