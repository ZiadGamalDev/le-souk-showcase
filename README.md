# Le Souk | Premium E-commerce Platform

<div align="center">

![Le Souk Banner](./screenshots/01_home_hero.png)

**A production-ready, localized e-commerce marketplace built for the GCC market.**
Featuring advanced payment integration, bilingual support (Ar/En), and a powerful administration dashboard.

[Features](#key-features) • [Business Impact](#business-impact) • [Gallery](#gallery) • [Docs](#documentation)

<br>

![Laravel](https://img.shields.io/badge/Laravel-11.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React-18.x-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MyFatoorah](https://img.shields.io/badge/Payment-MyFatoorah-00C853?style=for-the-badge)

</div>

---

## Project Overview

**Le Souk** is a specialized e-commerce solution designed for high-end artisanal marketplaces. It solves common regional challenges such as right-to-left (RTL) layout consistency, local payment gateway integration (KNET/Visa), and guest-accessible shopping flows.

Unlike standard templates, this project is architected for **reliability** and **scalability**, ensuring a seamless experience from product discovery to secure checkout.

## Business Impact

This solution addresses critical business needs for GCC e-commerce:

- **Increased Conversion**: The "Guest-First" logic reduces friction, allowing checkout without forced prior registration.
- **Operational Efficiency**: Automated order workflows (Pending -> Processing -> Shipped) streamline warehouse operations.
- **Trust & Reliability**: Seamless integration with local trusted gateways (KNET) builds customer confidence.
- **Market Reach**: Native bilingual support opens the platform to both local and expat demographics instantly.

## Key Features

### Customer Experience
- **Bilingual Interface**: One-click switch between Arabic (RTL) and English (LTR).
- **Smart Cart System**: Persistent guest carts that auto-merge upon login.
- **Secure Checkout**: Integrated **MyFatoorah** gateway with real-time fee calculation.
- **Order Tracking**: Detailed history and status updates.

### Administration
- **Full-featured Dashboard**: Real-time management of products, inventory, and orders.
- **Marketing Tools**: Coupon generation and dynamic homepage banners.
- **Configurable Rules**: Shipping rates and active payment methods controllable via UI.

---

## Gallery

### Frontend Experience
|                                                    |                                                              |
| :------------------------------------------------: | :----------------------------------------------------------: |
|              **Bilingual Home (RTL)**              |                    **Categories Browser**                    |
|  ![Home AR](./screenshots/02_home_arabic_rtl.png)  |    ![Categories](./screenshots/03_categories_browser.png)    |
|                **Secure Checkout**                 |                   **Payment Integration**                    |
| ![Checkout](./screenshots/07_checkout_process.png) | ![Payment](./screenshots/08_payment_gateway_integration.png) |

### Admin Dashboard
|                                                          |                                                        |
| :------------------------------------------------------: | :----------------------------------------------------: |
|                   **Sales Analytics**                    |                  **Order Management**                  |
| ![Dashboard](./screenshots/11_admin_dashboard_stats.png) | ![Orders](./screenshots/13_admin_order_processing.png) |
|                  **Settings & Config**                   |                                                        |
| ![Settings](./screenshots/16_admin_system_settings.png)  |                                                        |

---

## Tech Stack

- **Backend**: Laravel 11.x (PHP 8.2), MySQL, Redis (Caching)
- **Frontend**: React.js, Tailwind CSS, Vite
- **Infrastructure**: Linux VPS (Ubuntu 22.04), Nginx
- **Services**: MyFatoorah (Payments), SMTP

## Documentation

Detailed guides for usage and architecture:

- [Project Guide (User & Admin)](./docs/PROJECT.md)
- [Architecture & Design](./docs/ARCHITECTURE.md)

---

<div align="center">

**Developed by Ziad Gamal**
[GitHub](https://github.com/ZiadGamalDev) • [Live Demo](https://le-souk.ziadgamal.com)

</div>
