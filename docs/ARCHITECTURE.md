# 🏗 Architecture & Design

**Technical Reference for Developers**

## Core Principles
- **Decoupled Architecture**: Backend (Laravel API) and Frontend (React) are completely separate, allowing independent scaling.
- **Stateless Authentication**: Uses JWT (Laravel Sanctum) for secure, scalable session handling.
- **Repository Pattern**: Business logic is encapsulated in Services (e.g., `OrderService`), keeping Controllers slim.

## Key Subsystems

### 1. Payment Processing (MyFatoorah)
- **Flow**: `Checkout` -> `Initiate Payment` -> `Redirect` -> `Webhook Callback`.
- **Resilience**: A fallback local configuration ensures fee calculation works even if the gateway API experiences latency.
- **Security**: Webhook signatures are verified against a secret key to ensure data integrity.

### 2. Localization (i18n)
- **Database**: core content (Products, Categories) uses JSON columns or translation tables.
- **Frontend**: `react-i18next` handles UI strings, and Tailwind's `rtl:` modifiers handle layout mirroring automatically.

### 3. Guest Experience
- **Logic**: Guests are assigned a UUID stored in LocalStorage.
- **Merge**: Upon registration/login, the `CartService` detects this UUID and migrates pending cart items to the new User ID.

## Infrastructure
- **Stack**: Nginx, PHP 8.2-FPM, MySQL 8, Redis (Queues & Cache).
- **Deployment**: GitHub Actions pipeline deploys to VPS via SSH.
