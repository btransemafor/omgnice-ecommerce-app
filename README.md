# OMGNICE – Beverage E-commerce App

OMGNICE is a mobile app for ordering drinks online in just a few steps. It supports two roles: **customer** and **seller (admin)**.

[View demo](https://drive.google.com/drive/folders/1Zij3l4-yOJ26DuHOO_blaBVp4LK1BBuf?usp=sharing) | [Test cases and bug report](TestCases_BugReport_OMGNICE.xlsx)

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Testing](#testing)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Author](#author)

## Features

### Customer

| Area | Description |
|---|---|
| Authentication | Sign up, sign in, forgot password, change password |
| Cart | Add, remove and update items (size, quantity) |
| Payment | payOS integration, QR code scanning |
| Orders | Track order status, cancel orders under specific conditions |
| Search | Keyword search, filter by size and rating, sorting |
| Support | AI chatbot, feedback and complaints |
| Promotions | Vouchers |

### Seller (Admin)

Admins have all customer features, plus:

- Order approval
- Product management dashboard with charts
- User management: assign roles, block users, send gifts
- Banner management: add, edit, delete

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Flutter (Dart) |
| Backend | Node.js, Express |
| Database | PostgreSQL, Sequelize |
| Authentication | JWT, Firebase Google Sign-In |

## Testing

- Designed 107 test cases covering registration, login, password reset, drink ordering, reviews, search and promotions.
- Executed 95 test cases and reported 11 defects with reproduction steps, severity and priority.
- Performed API testing with Postman.

Details: [TestCases_BugReport_OMGNICE.xlsx](TestCases_BugReport_OMGNICE.xlsx)

## Getting Started

### Prerequisites

- Node.js >= 20.12.2
- Flutter >= 3.x
- PostgreSQL

### Database

Create a PostgreSQL database and note its name, host, port and password.

### Backend

```bash
cd backend
npm install
cp example.env .env
```

Update the `.env` file:

```env
PORT=8081
JWT_SECRET=your_jwt_secret_key
# ... database connection settings
```

Start the server, then check `http://localhost:8081`:

```bash
node server.js
```

### Frontend

```bash
cd frontend
flutter pub get
```

Set the API base URL in `lib/core/network/dio_client.dart`:

```dart
// iOS simulator
static const String baseUrl = 'http://localhost:8081';

// Android emulator
// static const String baseUrl = 'http://10.0.2.2:8081';

// Physical device: replace YOUR_IP with your computer's LAN IP
// static const String baseUrl = 'http://YOUR_IP:8081';
```

Run the app:

```bash
flutter devices
flutter run                  # or: flutter run -d <device_id>
flutter run --verbose        # for debugging
```

**Physical devices:** the computer and phone must be on the same Wi-Fi network, and the firewall must not block the port. On Windows, run `ipconfig` to find your LAN IP.

## Project Structure

### Frontend (Clean Architecture)

```
lib/
├── core/                   # Router, network, constants, theme, utils
│   ├── app_router.dart
│   ├── dio_client.dart
│   ├── errors/
│   ├── theme/
│   └── utils/
├── features/               # Each feature is an independent module
│   ├── auth/
│   │   ├── data/           # models, repositories, sources
│   │   ├── domain/         # entities, repositories, usecases
│   │   ├── presentation/   # pages, provider, widgets
│   │   └── auth_export.dart
│   ├── product/
│   ├── cart/
│   ├── order/
│   └── ...
└── main.dart
```

### Backend

```
backend/
├── config/         # Database, dotenv, logger
├── controllers/    # Request and response handling
├── models/         # Sequelize models
├── routes/         # API endpoints
├── middlewares/    # Auth, validation, error handling
├── services/       # Business logic
├── utils/          # JWT, email, upload
├── migrations/
├── seeders/        # Sample data
├── server.js
├── example.env
└── package.json
```

## Author

**Vo Ngoc Bao Tran**

- Email: vongocbaotran754@gmail.com
- GitHub: [btransemafor](https://github.com/btransemafor/)
- LinkedIn: [tranvo](https://www.linkedin.com/in/tran-vo-79923b266/)

