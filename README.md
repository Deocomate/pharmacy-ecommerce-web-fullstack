# Pharmacy E-commerce — Full-stack Online Pharmacy

Group coursework project (E-commerce Systems Development, class 21CN1): an online pharmacy with a customer website, a mobile app, a REST API and an admin back office.

## Architecture

| Folder | Role | Stack |
|---|---|---|
| `api-backend/` | REST API for the website and the mobile app | Java 21, Spring Boot 3.4, Spring Data JPA, Validation, Mail, MapStruct, Lombok, MySQL |
| `client-frontend/` | Customer storefront | Next.js, React, Redux Toolkit, Tailwind CSS, Radix UI, Axios |
| `mobile/pharmacy-app/` | Customer mobile app | React Native (Expo Router), NativeWind, React Navigation |
| `admin-backend/` | Admin back office (server-rendered) | PHP 8.2, Laravel 11, Blade, CKFinder |

All three clients share one MySQL database.

## Features

- **Catalogue:** products with image galleries, categories and brands.
- **Shopping:** cart, wishlist, checkout, orders and payment.
- **Accounts:** registration, login and customer profiles.
- **Content:** blog with categories, product comments and replies, customer-care requests.
- **Admin:** manage products, categories, brands, orders, blog, comments, customer care, homepage content and admin users.

## Running locally

**API** (`api-backend/`)
```bash
# set the MySQL connection in src/main/resources/application.properties
./mvnw spring-boot:run
```

**Website** (`client-frontend/`)
```bash
npm install
npm run dev
```

**Mobile app** (`mobile/pharmacy-app/`)
```bash
npm install
npx expo start
```

**Admin** (`admin-backend/`)
```bash
composer install
cp .env.example .env && php artisan key:generate
php artisan migrate --seed
php artisan serve
```

## Docs

Module notes live in `admin-backend/docs/`, `api-backend/docs/` and `client-frontend/docs/`.
