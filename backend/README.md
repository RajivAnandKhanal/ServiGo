# ServiGo — Backend

REST API for **ServiGo**, a service-provider marketplace that connects customers with local professionals (plumbers, electricians, tutors, cleaners and more). Customers can browse and search services, book providers, leave reviews and post service requests. Providers can list services, manage images and availability, and confirm or complete bookings.

Built with **Django + Django REST Framework**, **JWT authentication** and **PostgreSQL**.

> Part of the Kathmandu University 3rd-semester Computer Engineering project. See the [root README](../README.md) for the team.

---

## Table of Contents

1. [Features](#features)
2. [Tech Stack](#tech-stack)
3. [Project Structure](#project-structure)
4. [Getting Started](#getting-started)
5. [Configuration](#configuration)
6. [Running the Server](#running-the-server)
7. [Authentication](#authentication)
8. [API Reference](#api-reference)
   - [Conventions](#conventions)
   - [Authentication endpoints](#1-authentication--authentication)
   - [Profile](#2-profile--profile)
   - [Service categories](#3-service-categories--servicescategories)
   - [Services](#4-services--servicesservices)
   - [Bookings](#5-bookings--servicesbookings)
   - [Reviews](#6-reviews--servicesreviews)
   - [Service requests](#7-service-requests--servicesservice-requests)
   - [Dashboard stats and filter options](#8-dashboard-stats-and-filter-options)
   - [Notifications](#9-notifications--notifications)
9. [Data Models](#data-models)
10. [Booking Lifecycle](#booking-lifecycle)
11. [Error Handling](#error-handling)
12. [Testing](#testing)
13. [Known Issues and Security Notes](#known-issues-and-security-notes)
14. [Troubleshooting](#troubleshooting)
15. [Contributing](#contributing)

---

## Features

- Email-based registration and login with JWT access/refresh tokens
- Token refresh with rotation and blacklist-on-logout
- Password recovery through a **security question** flow (and an email-link flow)
- User profile with avatar upload, phone and address
- Customers can upgrade to **providers** and create a service listing in one call
- Service catalogue with categories, tags, images, availability slots, ratings and verification flag
- Search, filtering and sorting (text, category, price range, location, rating, verified-only)
- Booking workflow (create → confirm → complete / cancel) with automatic price calculation
- Reviews tied to completed bookings, with automatic service-rating updates
- Customer service requests (post a job and a budget)
- In-app notifications (list, mark one read, mark all read)
- Provider / customer dashboard statistics
- Consistent error format through a custom DRF exception handler

## Tech Stack

| Layer     | Technology                                                   |
| --------- | ------------------------------------------------------------ |
| Language  | Python 3.10+                                                 |
| Framework | Django 4.2 (project generated with 4.2.11)                   |
| API       | Django REST Framework 3.14                                   |
| Auth      | `djangorestframework-simplejwt` 5.3 (HS256, `Bearer` header) |
| Database  | PostgreSQL (via `psycopg2`)                                  |
| Filtering | `django-filter`                                              |
| CORS      | `django-cors-headers`                                        |
| Config    | `python-dotenv`                                              |
| Media     | Pillow (`ImageField`), served from `/media/` in development  |

## Project Structure

```
backend/
├── manage.py
├── requirements.txt
├── core/                   # Project settings, root URLs, WSGI/ASGI
├── authentication/         # CustomUser model, register/login/logout, password reset, become-provider
├── profilebackend/         # UserProfile model + GET/PATCH /profile/me/
├── services/               # Categories, services, images, tags, slots, bookings, reviews, requests
│   ├── filters.py          # django-filter FilterSets
│   ├── signals.py          # Rating recalculation on review save/delete
│   └── urls.py             # DRF router + extra routes
├── notification/           # Notification model + list / mark-read endpoints
├── dashboard/              # Home data + Gemini chatbot views (not mounted yet, see Known Issues)
├── bookings/               # Empty placeholder app (booking logic lives in services/)
├── utils/
│   └── exceptionhandler.py # Custom DRF exception handler
└── *.py                    # Ad-hoc helper scripts (make_booking.py, check_db_bookings.py, test_*.py)
```

---

## Getting Started

### Prerequisites

| Tool       | Version       | Check               |
| ---------- | ------------- | ------------------- |
| Python     | 3.10 or newer | `python3 --version` |
| pip        | latest        | `pip --version`     |
| PostgreSQL | 13 or newer   | `psql --version`    |
| Git        | any           | `git --version`     |

### 1. Clone the repository

```bash
git clone https://github.com/RajivAnandKhanal/ServiGo.git
cd ServiGo/backend
```

### 2. Create and activate a virtual environment

```bash
python3 -m venv venv

# Linux / macOS
source venv/bin/activate

# Windows (PowerShell)
venv\Scripts\Activate.ps1
```

> The repository contains a committed `venv/` folder. Do not use it; create your own as above.

### 3. Install dependencies

The committed `requirements.txt` pins `Django==1.11.29`, which is **incompatible** with DRF 3.14 / SimpleJWT 5.3 and with the project's settings (generated with Django 4.2). It is also missing `psycopg2` and `Pillow`. Install this working set instead:

```bash
pip install --upgrade pip
pip install "Django>=4.2,<5.0" \
            djangorestframework==3.14.0 \
            djangorestframework-simplejwt==5.3.0 \
            django-cors-headers==4.3.1 \
            django-filter \
            PyJWT==2.8.0 \
            python-dotenv \
            google-generativeai \
            psycopg2-binary \
            Pillow
```

Recommended `requirements.txt` to commit:

```txt
Django>=4.2,<5.0
djangorestframework==3.14.0
djangorestframework-simplejwt==5.3.0
django-cors-headers==4.3.1
django-filter
PyJWT==2.8.0
python-dotenv
google-generativeai
psycopg2-binary
Pillow
```

### 4. Set up PostgreSQL

```bash
# Open a psql shell as the postgres superuser
sudo -u postgres psql
```

```sql
CREATE USER servigo_user WITH PASSWORD 'change_me';
CREATE DATABASE servigo_db OWNER servigo_user;
GRANT ALL PRIVILEGES ON DATABASE servigo_db TO servigo_user;
\q
```

Verify the connection:

```bash
psql -h localhost -U servigo_user -d servigo_db
```

Then point `core/settings.py` at your database (see [Configuration](#configuration)).

### 5. Configure environment variables

Create a `.env` file in `backend/` (it is git-ignored):

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

### 6. Apply migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Create a superuser (optional)

```bash
python manage.py createsuperuser
```

Login uses **email** (`USERNAME_FIELD = "email"`); `username` is also required.

### 8. Seed service categories

Providers choose a category by name, and categories are created automatically through `become-provider`. To pre-create some, open a Django shell:

```bash
python manage.py shell
```

```python
from services.models import ServiceCategory
for name in ["Plumbing", "Electrical", "Cleaning", "Tutoring", "Carpentry", "Painting"]:
    ServiceCategory.objects.get_or_create(name=name)
```

---

## Configuration

Key settings in `core/settings.py`:

| Setting                             | Current value                  | Notes                                        |
| ----------------------------------- | ------------------------------ | -------------------------------------------- |
| `AUTH_USER_MODEL`                   | `authentication.CustomUser`    | UUID primary key, email login                |
| `DATABASES`                         | PostgreSQL on `localhost:5432` | **Edit name/user/password for your machine** |
| `SIMPLE_JWT.ACCESS_TOKEN_LIFETIME`  | 5 minutes                      | Short-lived access token                     |
| `SIMPLE_JWT.REFRESH_TOKEN_LIFETIME` | 1 day                          | Rotated and blacklisted after use            |
| `DEFAULT_PERMISSION_CLASSES`        | `IsAuthenticated`              | Public views opt out with `AllowAny`         |
| `CORS_ALLOW_ALL_ORIGINS`            | `True`                         | Restrict in production                       |
| `MEDIA_URL` / `MEDIA_ROOT`          | `/media/` → `backend/media/`   | Served only when `DEBUG=True`                |
| `GEMINI_API_KEY`                    | read from `.env`               | Used by the chatbot view                     |
| `TIME_ZONE`                         | `UTC`                          | `USE_TZ = True`                              |

### Email (password reset links)

No email backend is configured, so Django's default SMTP backend would try `localhost:25`. For local development add this to `core/settings.py`:

```python
EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"
```

Reset emails will then print to the terminal. The reset link points to `http://localhost:5173/reset-password/<uidb64>/<token>` (the Vite frontend).

## Running the Server

```bash
python manage.py runserver
```

The API is available at **http://127.0.0.1:8000/**. The React frontend (Vite) expects this address.

---

## Authentication

The API uses **JWT Bearer tokens**.

1. Register or log in to receive `tokens.access` and `tokens.refresh`.
2. Send the access token on every protected request:

   ```
   Authorization: Bearer <access_token>
   ```

3. Access tokens expire after **5 minutes**. Exchange the refresh token at `POST /authentication/token/refresh/` for a new pair (refresh tokens rotate, so store the new one).
4. Log out with `POST /authentication/logout/` to blacklist the refresh token.

---

## API Reference

### Conventions

- **Base URL:** `http://127.0.0.1:8000`
- **Content type:** `application/json`, except file uploads (`multipart/form-data`)
- **IDs:** users, categories, services, bookings, reviews and requests use **UUIDs**; notifications use integer IDs
- **Dates:** ISO 8601, e.g. `2026-12-25T10:00:00Z`
- **Pagination:** no global paginator is configured, so list endpoints return plain JSON arrays
- **Auth column:** `Public` = no token required, `Auth` = valid access token required

#### Route summary

| Method                      | Endpoint                                                | Auth                        | Purpose                               |
| --------------------------- | ------------------------------------------------------- | --------------------------- | ------------------------------------- |
| POST                        | `/authentication/register/`                             | Public                      | Create account                        |
| POST                        | `/authentication/login/`                                | Public                      | Log in                                |
| POST                        | `/authentication/logout/`                               | Auth                        | Blacklist refresh token               |
| POST                        | `/authentication/token/refresh/`                        | Public                      | Refresh tokens                        |
| POST                        | `/authentication/get-security-question/`                | Public                      | Fetch a user's security question      |
| POST                        | `/authentication/verify-security-answer/`               | Public                      | Verify answer, get reset token        |
| POST                        | `/authentication/request-reset-email/`                  | Public                      | Email a reset link                    |
| GET                         | `/authentication/password-reset/<uidb64>/<token>/`      | Public                      | Validate a reset token                |
| PATCH                       | `/authentication/password-reset-complete/`              | Public                      | Set a new password                    |
| POST                        | `/authentication/become-provider/`                      | Auth                        | Upgrade to provider + create listing  |
| GET / PATCH / PUT           | `/profile/me/`                                          | Auth                        | View / update own profile             |
| GET                         | `/services/categories/`                                 | Public                      | List categories                       |
| POST / PUT / PATCH / DELETE | `/services/categories/…`                                | Admin                       | Manage categories                     |
| GET                         | `/services/services/`                                   | Public                      | List / filter services                |
| POST                        | `/services/services/`                                   | Auth                        | Create service                        |
| GET                         | `/services/services/{id}/`                              | Public                      | Service detail                        |
| PUT / PATCH / DELETE        | `/services/services/{id}/`                              | Auth                        | Update / delete service               |
| GET                         | `/services/services/search/`                            | Public                      | Advanced search                       |
| GET                         | `/services/services/featured/`                          | Public                      | Top verified services                 |
| GET                         | `/services/services/nearby/`                            | Public                      | Services by location text             |
| GET                         | `/services/services/my_services/`                       | Auth                        | Own services                          |
| POST                        | `/services/services/{id}/toggle_availability/`          | Auth (owner)                | Toggle availability                   |
| POST                        | `/services/services/{id}/upload_image/`                 | Auth (owner)                | Upload image                          |
| DELETE                      | `/services/services/{id}/delete_image/{image_id}/`      | Auth (owner)                | Delete image                          |
| PATCH                       | `/services/services/{id}/set_primary_image/{image_id}/` | Auth (owner)                | Set primary image                     |
| GET / POST                  | `/services/bookings/`                                   | Auth                        | List / create bookings                |
| GET / PUT / PATCH / DELETE  | `/services/bookings/{id}/`                              | Auth                        | Booking detail                        |
| POST                        | `/services/bookings/{id}/confirm/`                      | Auth (provider)             | Confirm                               |
| POST                        | `/services/bookings/{id}/complete/`                     | Auth (provider)             | Complete                              |
| POST                        | `/services/bookings/{id}/cancel/`                       | Auth (customer or provider) | Cancel                                |
| GET                         | `/services/bookings/upcoming/`                          | Auth                        | Customer's upcoming bookings          |
| GET                         | `/services/bookings/provider_bookings/`                 | Auth                        | Bookings on own services              |
| GET / POST                  | `/services/reviews/`                                    | Auth                        | Own reviews / create review           |
| GET / PUT / PATCH / DELETE  | `/services/reviews/{id}/`                               | Auth                        | Review detail                         |
| GET / POST                  | `/services/service-requests/`                           | Auth                        | Own requests / create                 |
| GET / PUT / PATCH / DELETE  | `/services/service-requests/{id}/`                      | Auth                        | Request detail                        |
| GET                         | `/services/dashboard/`                                  | Auth                        | Dashboard statistics                  |
| GET                         | `/services/filter-options/`                             | Public                      | Categories, price range, sort options |
| GET                         | `/notifications/`                                       | Auth                        | List notifications                    |
| PATCH                       | `/notifications/{id}/read/`                             | Auth                        | Mark one as read                      |
| POST                        | `/notifications/mark-all-read/`                         | Auth                        | Mark all as read                      |

---

### 1. Authentication — `/authentication/`

#### Register — `POST /authentication/register/`

**Body**

| Field               | Type    | Required | Notes                                                                              |
| ------------------- | ------- | -------- | ---------------------------------------------------------------------------------- |
| `username`          | string  | yes      |                                                                                    |
| `email`             | string  | yes      | Unique                                                                             |
| `password1`         | string  | yes      | Min 8 characters                                                                   |
| `password2`         | string  | yes      | Must match `password1`                                                             |
| `security_question` | string  | yes      | One of `mother_maiden`, `first_pet`, `first_school`, `birth_city`, `favorite_book` |
| `security_answer`   | string  | yes      |                                                                                    |
| `full_name`         | string  | no       |                                                                                    |
| `phone`             | string  | no       |                                                                                    |
| `address`           | string  | no       |                                                                                    |
| `is_provider`       | boolean | no       | Default `false`                                                                    |

```json
{
  "username": "ram",
  "email": "ram@example.com",
  "password1": "StrongPass123",
  "password2": "StrongPass123",
  "full_name": "Ram Sharma",
  "phone": "9800000000",
  "address": "Dhulikhel, Kavre",
  "security_question": "first_pet",
  "security_answer": "Bruno"
}
```

**Response — `201 Created`**

```json
{
  "id": "6b1f1a3e-0c0b-4d0a-9d7c-1f0c4b5b2a11",
  "username": "ram",
  "email": "ram@example.com",
  "is_provider": false,
  "tokens": {
    "refresh": "<refresh_token>",
    "access": "<access_token>"
  }
}
```

Errors: `400` for mismatched passwords, short password, duplicate email, or invalid security question.

---

#### Login — `POST /authentication/login/`

```json
{ "email": "ram@example.com", "password": "StrongPass123" }
```

**Response — `200 OK`**

```json
{
  "id": "6b1f1a3e-0c0b-4d0a-9d7c-1f0c4b5b2a11",
  "username": "ram",
  "email": "ram@example.com",
  "is_provider": false,
  "full_name": "Ram Sharma",
  "phone": "9800000000",
  "address": "Dhulikhel, Kavre",
  "profile_image": null,
  "tokens": { "refresh": "<refresh_token>", "access": "<access_token>" }
}
```

Errors: `400` with `"Incorrect Credentials!"`.

---

#### Logout — `POST /authentication/logout/`

Auth required.

```json
{ "refresh": "<refresh_token>" }
```

**Response:** `205 Reset Content` (empty body). `400` if the token is missing or invalid.

---

#### Refresh token — `POST /authentication/token/refresh/`

```json
{ "refresh": "<refresh_token>" }
```

**Response — `200 OK`** (new pair, because rotation is on)

```json
{ "access": "<new_access_token>", "refresh": "<new_refresh_token>" }
```

---

#### Password recovery

Two flows exist. The **security-question flow** is the one the frontend is designed around.

**A. Security-question flow**

1. `POST /authentication/get-security-question/`

   ```json
   { "email": "ram@example.com" }
   ```

   → `200` `{ "question": "What was the name of your first pet?" }`
   → `404` if the user does not exist or no question is set.

2. `POST /authentication/verify-security-answer/`

   ```json
   { "email": "ram@example.com", "security_answer": "bruno" }
   ```

   Matching is case-insensitive.
   → `200` `{ "success": true, "uidb64": "<uid>", "token": "<token>" }`
   → `400` for an incorrect answer.

3. `PATCH /authentication/password-reset-complete/`

   ```json
   { "uidb64": "<uid>", "token": "<token>", "password": "NewStrongPass456" }
   ```

   `password` must be 6–68 characters.
   → `200` `{ "success": true, "message": "Password reset success" }`
   → `400` for an invalid or expired link.

**B. Email-link flow**

1. `POST /authentication/request-reset-email/`

   ```json
   { "email": "ram@example.com", "security_answer": "Bruno" }
   ```

   `security_answer` is required here too. A reset link is emailed when the answer is correct.
   → `200` `{ "success": "We have sent you a link to reset your password" }`

2. `GET /authentication/password-reset/<uidb64>/<token>/` validates the token before showing the form.
   → `200` `{ "success": true, "message": "Credentials Valid", "uidb64": "…", "token": "…" }`
   → `401` when the token is invalid.

3. Complete with `PATCH /authentication/password-reset-complete/` as above.

---

#### Become a provider — `POST /authentication/become-provider/`

Auth required. Sets `is_provider = true` and creates the user's first service listing.

| Field         | Type            | Notes                                                                     |
| ------------- | --------------- | ------------------------------------------------------------------------- |
| `name`        | string          | Service title (defaults to `"<username>'s Service"`)                      |
| `category`    | string          | Category **name**; created if it does not exist (default `Cleaning`)      |
| `price`       | string / number | e.g. `"500/hr"`, `"2000/day"`, `"1500/service"`; the number is parsed out |
| `description` | string          |                                                                           |
| `experience`  | string          | Prepended to the description                                              |

```json
{
  "name": "Home Plumbing",
  "category": "Plumbing",
  "price": "500/hr",
  "experience": "5 years",
  "description": "Leak repair, pipe fitting and bathroom installs."
}
```

**Response — `200 OK`:** the updated user (same fields as the login response, without tokens). The service's location is copied from the user's profile address, or `"Remote"` if blank. New services start with `is_verified = false`.

---

### 2. Profile — `/profile/`

#### Get / update own profile — `GET | PATCH | PUT /profile/me/`

Auth required. The profile is created automatically if missing.

**Response — `200 OK`**

```json
{
  "id": 1,
  "full_name": "Ram Sharma",
  "phone": "9800000000",
  "address": "Dhulikhel, Kavre",
  "profile_image": "/media/profiles/ram.jpg",
  "email": "ram@example.com",
  "username": "ram"
}
```

**Update fields**

| Field           | Rules                                        |
| --------------- | -------------------------------------------- |
| `full_name`     | Required if sent, at least 2 characters      |
| `phone`         | Must contain at least one digit              |
| `address`       | Free text                                    |
| `profile_image` | Image file; use `multipart/form-data`        |
| `email`         | Optional; must not belong to another account |
| `username`      | Optional; must not be taken                  |

Duplicate email/username → `400` with `{"email": ["This email is already in use by another account."]}` (or the `username` equivalent).

---

### 3. Service categories — `/services/categories/`

| Method                      | Path                         | Auth       | Notes                            |
| --------------------------- | ---------------------------- | ---------- | -------------------------------- |
| GET                         | `/services/categories/`      | Public     | Active categories, not paginated |
| GET                         | `/services/categories/{id}/` | Public     |                                  |
| POST / PUT / PATCH / DELETE | `/services/categories/…`     | Admin only |                                  |

**Response**

```json
[
  {
    "id": "c1c0b0a0-1111-4a2a-8b8b-0a0a0a0a0a0a",
    "name": "Plumbing",
    "description": "",
    "icon": "",
    "is_active": true
  }
]
```

---

### 4. Services — `/services/services/`

Only services with `is_available = true` appear in list and detail endpoints.

#### List — `GET /services/services/`

Public. Supports these query parameters:

| Param                    | Type    | Description                                                                        |
| ------------------------ | ------- | ---------------------------------------------------------------------------------- |
| `q`                      | string  | Search title, description, location, category name, tags                           |
| `search`                 | string  | DRF search over the same fields                                                    |
| `category`               | UUID    | Category ID                                                                        |
| `min_price`, `max_price` | number  | Price range                                                                        |
| `location`               | string  | Case-insensitive contains                                                          |
| `verified_only`          | boolean | Only verified services                                                             |
| `min_rating`             | number  | Minimum rating                                                                     |
| `sort_by` / `ordering`   | string  | `price`, `created_at`, `rating` (prefix `-` for descending). Default `-created_at` |

**Response item**

```json
{
  "id": "3f2c2b0e-5c1a-4a3d-9d6e-0b7a8d6f1c22",
  "title": "Home Plumbing",
  "description": "Experience: 5 years\n\nLeak repair, pipe fitting and bathroom installs.",
  "price": "500.00",
  "price_unit": "per hour",
  "location": "Dhulikhel, Kavre",
  "category": {
    "id": "…",
    "name": "Plumbing",
    "description": "",
    "icon": "",
    "is_active": true
  },
  "provider": {
    "id": "…",
    "username": "ram",
    "email": "ram@example.com",
    "first_name": "",
    "last_name": "",
    "profile_image": "http://127.0.0.1:8000/media/profiles/ram.jpg",
    "full_name": "Ram Sharma"
  },
  "rating": "4.50",
  "total_reviews": 12,
  "is_available": true,
  "is_verified": false,
  "primary_image": "http://127.0.0.1:8000/media/services/2026/12/01/pipe.jpg",
  "image": "http://127.0.0.1:8000/media/services/2026/12/01/pipe.jpg",
  "tags": [{ "id": "…", "name": "pipes" }],
  "created_at": "2026-12-01T09:30:00Z"
}
```

#### Detail — `GET /services/services/{id}/`

Public. Same as above plus `images[]`, `availability_slots[]`, `latitude`, `longitude`.

```json
"availability_slots": [
  { "id": "…", "day": "mon", "start_time": "09:00:00", "end_time": "17:00:00", "is_available": true }
]
```

#### Create — `POST /services/services/`

Auth required. Use `multipart/form-data` when sending images.

| Field                   | Type           | Required                                                                      |
| ----------------------- | -------------- | ----------------------------------------------------------------------------- |
| `category`              | UUID           | yes                                                                           |
| `title`                 | string (≤ 200) | yes                                                                           |
| `description`           | string         | yes                                                                           |
| `price`                 | decimal        | yes (≥ 0)                                                                     |
| `price_unit`            | string         | no (default `per hour`)                                                       |
| `location`              | string         | yes                                                                           |
| `latitude`, `longitude` | decimal        | no                                                                            |
| `images`                | file[]         | no (first image becomes primary)                                              |
| `tags`                  | string[]       | no                                                                            |
| `availability_slots`    | object[]       | no — `{day, start_time, end_time, is_available}`; `day` is one of `mon`…`sun` |

→ `201 Created`. The provider is set from the token.

#### Update / delete

`PUT | PATCH | DELETE /services/services/{id}/` — authentication required (see the ownership warning in [Known Issues](#known-issues-and-security-notes)).

#### Search — `GET /services/services/search/`

Public. Validated query parameters:

| Param                    | Type    | Notes                                                                                 |
| ------------------------ | ------- | ------------------------------------------------------------------------------------- |
| `q` / `search`           | string  | Free text                                                                             |
| `category`               | UUID    |                                                                                       |
| `min_price`, `max_price` | decimal | ≥ 0                                                                                   |
| `location`               | string  |                                                                                       |
| `radius`                 | integer | 1–100 (accepted, currently unused)                                                    |
| `sort_by`                | enum    | `newest`, `oldest`, `price_low`, `price_high`, `rating` are accepted by the validator |
| `min_rating`             | integer | 1–5                                                                                   |
| `verified_only`          | boolean |                                                                                       |
| `page`, `page_size`      | integer | Accepted; no paginator is active                                                      |

Invalid parameters → `400` with field errors.

#### Featured — `GET /services/services/featured/`

Up to 10 available, verified services with rating ≥ 4.0, ordered by rating then review count.

#### Nearby — `GET /services/services/nearby/?location=Kathmandu`

Up to 20 available services whose `location` contains the text. `location` is required (`400` otherwise). This is a text match, not a geographic distance query.

#### My services — `GET /services/services/my_services/`

Auth required. All services owned by the caller (including unavailable ones).

#### Toggle availability — `POST /services/services/{id}/toggle_availability/`

Owner only (`403` otherwise).

```json
{
  "id": "…",
  "is_available": false,
  "message": "Service availability set to False"
}
```

#### Upload image — `POST /services/services/{id}/upload_image/`

Owner only. `multipart/form-data`:

| Field        | Type                 | Notes                             |
| ------------ | -------------------- | --------------------------------- |
| `image`      | file                 | Required                          |
| `is_primary` | `"true"` / `"false"` | The first image is always primary |

→ `201` `{ "id": "…", "image_url": "http://…", "is_primary": true }`; `400` if no image.

#### Delete image — `DELETE /services/services/{id}/delete_image/{image_id}/`

Owner only. `204 No Content`. If the primary image is deleted, another image is promoted.

#### Set primary image — `PATCH /services/services/{id}/set_primary_image/{image_id}/`

Owner only. → `200` `{ "message": "Image set as primary" }`.

---

### 5. Bookings — `/services/bookings/`

All booking endpoints require authentication. Users only see bookings where they are the **customer** or the **provider** of the booked service.

#### Create — `POST /services/bookings/`

| Field              | Type     | Required | Notes                 |
| ------------------ | -------- | -------- | --------------------- |
| `service`          | UUID     | yes      | Must be available     |
| `booking_date`     | datetime | yes      | Must be in the future |
| `duration`         | integer  | yes      | Hours                 |
| `notes`            | string   | no       |                       |
| `customer_address` | string   | no       |                       |
| `contact_phone`    | string   | no       |                       |

`total_price` is calculated as `service.price × duration`. Initial status is `pending`.

```json
{
  "service": "3f2c2b0e-5c1a-4a3d-9d6e-0b7a8d6f1c22",
  "booking_date": "2026-12-25T10:00:00Z",
  "duration": 2,
  "notes": "Kitchen sink is leaking",
  "customer_address": "Dhulikhel, Kavre",
  "contact_phone": "9800000000"
}
```

→ `201 Created`. Errors: `400` for a past date or an unavailable service.

#### List / retrieve — `GET /services/bookings/` and `GET /services/bookings/{id}/`

```json
{
  "id": "…",
  "customer": "<user-uuid>",
  "customer_name": "Ram Sharma",
  "service": "<service-uuid>",
  "service_details": { "…": "full service list object" },
  "provider_name": "Hari Thapa",
  "booking_date": "2026-12-25T10:00:00Z",
  "booking_time": "10:00:00",
  "duration": 2,
  "total_price": "1000.00",
  "notes": "Kitchen sink is leaking",
  "customer_address": "Dhulikhel, Kavre",
  "contact_phone": "9800000000",
  "status": "pending",
  "payment_status": "pending",
  "created_at": "2026-12-12T08:00:00Z",
  "updated_at": "2026-12-12T08:00:00Z"
}
```

`customer`, `total_price` and `payment_status` are read-only.

#### Actions

| Endpoint                                 | Who                  | Rule                                                                     | Response                             |
| ---------------------------------------- | -------------------- | ------------------------------------------------------------------------ | ------------------------------------ |
| `POST /services/bookings/{id}/confirm/`  | Provider             | Booking must be `pending`                                                | `{id, status: "confirmed", message}` |
| `POST /services/bookings/{id}/complete/` | Provider             | Booking must be `in_progress`                                            | `{id, status: "completed", message}` |
| `POST /services/bookings/{id}/cancel/`   | Customer or provider | Not already `completed` / `cancelled`. Optional body `{ "reason": "…" }` | `{id, status: "cancelled", message}` |

Other users get `403`; invalid state transitions get `400`.

#### Upcoming — `GET /services/bookings/upcoming/`

The caller's bookings (as customer) with a future date and status `pending` or `confirmed`, soonest first.

#### Provider bookings — `GET /services/bookings/provider_bookings/`

All bookings on services owned by the caller, newest first.

---

### 6. Reviews — `/services/reviews/`

Auth required. The list only returns reviews **written by the caller**.

#### Create — `POST /services/reviews/`

| Field     | Type    | Rules                                                                           |
| --------- | ------- | ------------------------------------------------------------------------------- |
| `booking` | UUID    | Must be the caller's own booking, with status `completed`, and not yet reviewed |
| `rating`  | integer | 1–5                                                                             |
| `comment` | string  | Required                                                                        |

```json
{ "booking": "…", "rating": 5, "comment": "Fast and professional." }
```

`customer` and `service` are filled in automatically. The service's `rating` and `total_reviews` are recalculated after a review is saved or deleted.

---

### 7. Service requests — `/services/service-requests/`

Auth required. Customers post a job; the list shows the caller's own requests.

| Field              | Type           | Required                                              |
| ------------------ | -------------- | ----------------------------------------------------- |
| `title`            | string (≤ 200) | yes                                                   |
| `description`      | string         | yes                                                   |
| `location`         | string         | yes                                                   |
| `preferred_budget` | decimal        | no                                                    |
| `category`         | —              | read-only in the current serializer (returned nested) |

```json
{
  "id": "…",
  "title": "Need a painter for 2 rooms",
  "description": "Interior walls, white paint.",
  "category": null,
  "preferred_budget": "8000.00",
  "location": "Banepa",
  "customer": {
    "id": "…",
    "username": "ram",
    "full_name": "Ram Sharma",
    "…": "…"
  },
  "is_active": true,
  "created_at": "…",
  "updated_at": "…"
}
```

---

### 8. Dashboard stats and filter options

#### `GET /services/dashboard/`

Auth required. Returns provider-style statistics for the caller:

```json
{
  "total_services": 3,
  "active_bookings": 2,
  "total_earnings": "4500.00",
  "average_rating": "4.50"
}
```

The view also has a customer branch (`total_bookings`, `completed_bookings`, `pending_reviews`), but it checks `hasattr(user, 'services')`, which is true for every user, so that branch is never reached. Customers therefore receive the same provider-style fields, with zeros.

#### `GET /services/filter-options/`

Public. Data to drive the search UI.

```json
{
  "categories": [{ "id": "…", "name": "Plumbing" }],
  "price_range": { "min": 200.0, "max": 5000.0 },
  "sort_options": [
    { "value": "newest", "label": "Newest First" },
    { "value": "oldest", "label": "Oldest First" },
    { "value": "price_low", "label": "Price: Low to High" },
    { "value": "price_high", "label": "Price: High to Low" },
    { "value": "rating", "label": "Highest Rated" }
  ]
}
```

---

### 9. Notifications — `/notifications/`

Auth required.

| Method | Path                            | Description                                                        |
| ------ | ------------------------------- | ------------------------------------------------------------------ |
| GET    | `/notifications/`               | Caller's notifications, newest first                               |
| PATCH  | `/notifications/{id}/read/`     | Mark one as read (`403` if not the recipient)                      |
| POST   | `/notifications/mark-all-read/` | Mark every unread notification as read → `{ "status": "success" }` |

```json
{
  "id": 7,
  "recipient": "<user-uuid>",
  "sender": null,
  "title": "Booking confirmed",
  "message": "Your booking for Home Plumbing was confirmed.",
  "notification_type": "booking_status",
  "is_read": false,
  "created_at": "2026-12-12T08:05:00Z",
  "related_link": "/bookings/…"
}
```

`notification_type` is one of `booking_status`, `new_message`, `system_alert`, `promotion`. There is currently no endpoint that creates notifications and no code that generates them automatically.

---

## Data Models

```
CustomUser ──1:1── UserProfile
     │
     ├──1:N── Service ──N:1── ServiceCategory
     │            ├──1:N── ServiceImage
     │            ├──1:N── ServiceTag
     │            └──1:N── AvailabilitySlot
     │
     ├──1:N── Booking ──N:1── Service
     │            └──1:1── Review
     ├──1:N── ServiceRequest ──N:1── ServiceCategory (optional)
     └──1:N── Notification (recipient / sender)
```

| Model              | Key fields                                                                                                                                                           |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CustomUser`       | `id` (UUID), `email` (unique, login), `username`, `is_provider`, standard Django user fields                                                                         |
| `UserProfile`      | `full_name`, `phone`, `address`, `profile_image`, `security_question`, `security_answer`                                                                             |
| `ServiceCategory`  | `name` (unique), `description`, `icon`, `is_active`                                                                                                                  |
| `Service`          | `provider`, `category`, `title`, `description`, `price`, `price_unit`, `location`, `latitude`, `longitude`, `is_available`, `is_verified`, `rating`, `total_reviews` |
| `ServiceImage`     | `service`, `image`, `is_primary`                                                                                                                                     |
| `ServiceTag`       | `service`, `name` (unique per service)                                                                                                                               |
| `AvailabilitySlot` | `service`, `day` (`mon`–`sun`), `start_time`, `end_time`, `is_available`                                                                                             |
| `Booking`          | `customer`, `service`, `booking_date`, `duration` (hours), `total_price`, `status`, `payment_status`, `payment_id`, `cancellation_reason`, contact/address/notes     |
| `Review`           | `booking` (1:1), `customer`, `service`, `rating` (1–5), `comment`, `is_verified`                                                                                     |
| `ServiceRequest`   | `customer`, `title`, `description`, `category`, `preferred_budget`, `location`, `is_active`                                                                          |
| `Notification`     | `recipient`, `sender`, `title`, `message`, `notification_type`, `is_read`, `related_link`                                                                            |

## Booking Lifecycle

```
pending ──confirm──▶ confirmed ──(set to in_progress)──▶ in_progress ──complete──▶ completed
   │                     │                                    │
   └────────────── cancel (customer or provider) ─────────────┘──▶ cancelled
                         rejected (status value exists)
```

Available statuses: `pending`, `confirmed`, `in_progress`, `completed`, `cancelled`, `rejected`.

There is no dedicated endpoint for the `confirmed → in_progress` step. Because `status` is writable on the booking serializer, it can currently be changed with `PATCH /services/bookings/{id}/` (`{"status": "in_progress"}`).

## Error Handling

Errors are returned as JSON by DRF's exception handler, which also adds a `status_code` field to every error body.

```json
{ "email": ["user with this email already exists."], "status_code": 400 }
```

Unauthenticated requests to protected endpoints return:

```json
{ "error": "Please login to proceed!", "status_code": 401 }
```

| Code                  | Meaning                                      |
| --------------------- | -------------------------------------------- |
| 200 / 201 / 204 / 205 | Success / created / no content / logout      |
| 400                   | Validation error or invalid state transition |
| 401                   | Missing, expired or invalid token            |
| 403                   | Authenticated but not allowed                |
| 404                   | Resource not found                           |

When an access token expires, call the refresh endpoint and retry.

## Testing

The repository contains standalone helper scripts in `backend/` (not a formal test suite). They load Django directly and assume particular users or data already exist in your database, so read them before running:

```bash
python make_booking.py          # create a sample booking
python check_db_bookings.py     # inspect bookings in the DB
python test_api_endpoint.py     # exercise BookingViewSet
python debug_bookings_api.py
```

The standard Django test runner is available, but the per-app `tests.py` files are mostly empty:

```bash
python manage.py test
```

### Quick manual check with cURL

```bash
# Register
curl -X POST http://127.0.0.1:8000/authentication/register/ \
  -H "Content-Type: application/json" \
  -d '{"username":"ram","email":"ram@example.com","password1":"StrongPass123","password2":"StrongPass123","security_question":"first_pet","security_answer":"Bruno"}'

# Login and copy the access token
curl -X POST http://127.0.0.1:8000/authentication/login/ \
  -H "Content-Type: application/json" \
  -d '{"email":"ram@example.com","password":"StrongPass123"}'

# Call a protected endpoint
curl http://127.0.0.1:8000/profile/me/ \
  -H "Authorization: Bearer <access_token>"

# Public search
curl "http://127.0.0.1:8000/services/services/search/?q=plumber&min_price=100&sort_by=price"
```

---

## Known Issues and Security Notes

These were found while reading the code for this document. Fix the security items before any deployment.

### Security (fix first)

1. **Secrets are committed in `core/settings.py`.** The Django `SECRET_KEY`, the database credentials, and a fallback **Gemini API key** are hard-coded. Treat the Gemini key as compromised: revoke it, create a new one, and load every secret from `.env` (`os.getenv(...)`) with no hard-coded fallback. A test account's credentials are also left in a comment in `core/urls.py`.
2. **`DEBUG = True`, `ALLOWED_HOSTS = []`, `CORS_ALLOW_ALL_ORIGINS = True`.** Development-only. Set an explicit host list and CORS origin list for production.
3. **Service update/delete has no ownership check.** `ServiceViewSet` only requires authentication for `PUT/PATCH/DELETE`, so any logged-in user could modify or delete another provider's service. Add an object-level permission (`obj.provider == request.user`).
4. **Booking `status` is writable.** Participants can PATCH the status directly and bypass the confirm/complete rules. Make `status` read-only and route changes through the action endpoints.
5. **Security answers are stored in plain text** (`UserProfile.security_answer`) and compared case-insensitively. Hash them like passwords. The security-question endpoints also reveal whether an email is registered and have no rate limiting.
6. **The chatbot endpoint is public** and calls a paid API. Add authentication or throttling.
7. **A `venv/` directory is committed.** Remove it from the repository (`git rm -r --cached backend/venv`) and add it to `.gitignore`.

### Functionality

1. **`requirements.txt` is wrong**: it pins `Django==1.11.29` and omits `psycopg2` and `Pillow`. Use the list in [Install dependencies](#3-install-dependencies).
2. **The `dashboard` app is not wired up.** It is missing from `INSTALLED_APPS` and from `core/urls.py`, so `home/` and `chat/` (the Gemini chatbot) are not reachable. To enable it, add `'dashboard'` to `INSTALLED_APPS` and `path('dashboard/', include('dashboard.urls'))` to `core/urls.py`. The chat route is also declared twice in `dashboard/urls.py`, and the model name `gemini-1.5-flash` may need updating.
3. **Missing imports in `services/views.py`**: `ServiceImageSerializer` (used by `upload_image`) and `Min` / `Max` (used by `filter_options`) are not imported, so those endpoints will raise errors until fixed.
4. **Review rating update looks broken.** `Review.save()` calls `self.service.update_rating()`, which is not defined on `Service`, and `services/signals.py` uses `models.Avg` without importing `models`. Creating a review may fail until one of these is corrected, and the two mechanisms duplicate each other.
5. **`/services/bookings/provider/`** appears to be shadowed by the router's detail route; use `/services/bookings/provider_bookings/`.
6. **No pagination** is configured, so `page` / `page_size` are accepted by `search` but ignored, and all lists return full arrays.
7. **Notifications are never created.** The endpoints exist, but nothing writes `Notification` rows.
8. **No verification workflow.** Services start with `is_verified = false` and nothing sets it to true, and the Django admin route is commented out in `core/urls.py`. As a result `featured/` and `verified_only` return nothing until you enable the admin (or add a verification endpoint).
9. **Review listing is private.** Customers only see their own reviews, so there is no public endpoint to show reviews on a service page.
10. **Access tokens last only 5 minutes**; the frontend must handle refresh.
11. The empty `bookings/` app and the test-style scripts in the project root can be removed or moved into proper tests.

---

## Troubleshooting

| Problem                                               | Fix                                                                                             |
| ----------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `ModuleNotFoundError: psycopg2`                       | `pip install psycopg2-binary`                                                                   |
| `ImportError … Pillow` / `ImageField` error           | `pip install Pillow`                                                                            |
| `django.db.utils.OperationalError: could not connect` | Start PostgreSQL and check `DATABASES` in `core/settings.py`                                    |
| `FATAL: password authentication failed`               | Re-create the DB user or fix the password in settings                                           |
| `relation … does not exist`                           | Run `python manage.py migrate`                                                                  |
| `ModuleNotFoundError: dotenv`                         | `pip install python-dotenv`                                                                     |
| Password-reset email fails with a connection error    | Use the console email backend (see [Email](#email-password-reset-links))                        |
| `401` on every request                                | Access token expired; refresh it, and check the `Bearer ` prefix                                |
| Images 404                                            | Make sure `DEBUG=True` and that `media/` exists; files are only served by Django in development |
| Chatbot returns "having trouble connecting"           | Check `GEMINI_API_KEY` and that the `dashboard` app is mounted                                  |

## Contributing

1. Fork the repository and create a feature branch: `git checkout -b feature/my-change`
2. Keep secrets out of commits and use `.env`
3. Run `python manage.py makemigrations --check` before pushing model changes
4. Open a pull request against `main`

### Team

| Name               | GitHub                                                   |
| ------------------ | -------------------------------------------------------- |
| Rajiv Anand Khanal | [@RajivAnandKhanal](https://github.com/RajivAnandKhanal) |
| Nawaraj Pathak     | [@navraj11-ku](https://github.com/navraj11-ku)           |
| Sudip Bayalkoti    | [@Sudiip49](https://github.com/Sudiip49)                 |
| Vipraja Dahal      | [@viprajadahal](https://github.com/viprajadahal)         |
| Bandana Gyawali    | [@bg3529](https://github.com/bg3529)                     |

LICENSE
