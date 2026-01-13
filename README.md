# 🏪 Le Souk | Premium E-commerce Platform

<div align="center">

![Le Souk Banner](./screenshots/01_home_hero.png)

**A production-ready, localized e-commerce marketplace built for the GCC market.**
Featuring advanced payment integration, bilingual support (Ar/En), and a powerful administration dashboard.

[Features](#-key-features) • [Tech Stack](#-tech-stack) • [Gallery](#-gallery) • [Docs](#-documentation)

<br>

![Laravel](https://img.shields.io/badge/Laravel-11.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React-18.x-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MyFatoorah](https://img.shields.io/badge/Payment-MyFatoorah-00C853?style=for-the-badge)

</div>

---

## 🚀 Project Overview

**Le Souk** is a specialized e-commerce solution designed for high-end artisanal marketplaces. It solves common regional challenges such as right-to-left (RTL) layout consistency, local payment gateway integration (KNET/Visa), and guest-accessible shopping flows.

Unlike standard templates, this project is architected for **reliability** and **scalability**, ensuring a seamless experience from product discovery to secure checkout.

## ✨ Key Features

### 🛍️ Customer Experience
- **Bilingual Interface**: One-click switch between Arabic (RTL) and English (LTR) with deep localization.
- **Smart Cart System**: Persistent cart storage allows guests to shop freely, automatically merging items upon login.
- **Secure Checkout**: Integrated **MyFatoorah** gateway supporting KNET and Credit Cards with real-time fee calculation.
- **Order Tracking**: Detailed history and status updates for registered users.

### 🛠️ Administration & Control
- **Full-featured Dashboard**: Manage products, categories, and inventory in real-time.
- **Order Lifecycle**: Workflow to track orders from "Pending" to "Shipped" with automated status validations.
- **Marketing Tools**: Create discount coupons, manage homepage sliders, and feature collections.
- **System Config**: Dynamic control over banners, shipping rules, and site settings without code changes.

---

## 📸 Gallery

### Frontend Experience
|                                                          |                                                              |
| :------------------------------------------------------: | :----------------------------------------------------------: |
|                 **Bilingual Home (RTL)**                 |                    **Categories Browser**                    |
|     ![Home AR](./screenshots/02_home_arabic_rtl.png)     |    ![Categories](./screenshots/03_categories_browser.png)    |
|                  **Product Filtering**                   |                        **Smart Cart**                        |
| ![Products](./screenshots/04_product_grid_filtering.png) |           ![Cart](./screenshots/06_smart_cart.png)           |
|                   **Secure Checkout**                    |                   **Payment Integration**                    |
|    ![Checkout](./screenshots/07_checkout_process.png)    | ![Payment](./screenshots/08_payment_gateway_integration.png) |

### Admin Dashboard
|                                                                  |                                                         |
| :--------------------------------------------------------------: | :-----------------------------------------------------: |
|                       **Sales Analytics**                        |                  **Order Management**                   |
|     ![Dashboard](./screenshots/11_admin_dashboard_stats.png)     | ![Orders](./screenshots/13_admin_order_processing.png)  |
|                       **Product Control**                        |                  **Settings & Config**                  |
| ![Products Admin](./screenshots/12_admin_product_management.png) | ![Settings](./screenshots/16_admin_system_settings.png) |

---

## 🛠 Tech Stack

- **Backend**: Laravel 11.x (PHP 8.2), MySQL, Redis (Caching)
- **Frontend**: React.js, Tailwind CSS, Vite
- **Infrastructure**: Verified on Linux VPS (Ubuntu 22.04), Nginx, PHP-FPM
- **Services**: MyFatoorah (Payments), SMTP (Emails)

## 📚 Documentation

For detailed usage instructions, please refer to the documentation:

- [📖 User Guide](./docs/USER_GUIDE.md) - How to shop, track orders, and manage profile.
- [🔧 Admin Guide](./docs/ADMIN_GUIDE.md) - Managing the store, products, and orders.

---

<div align="center">

**Developed by Ziad Gamal**
[GitHub](https://github.com/ZiadGamalDev) • [Contact](mailto:ziadgamaldev@gmail.com)

</div>
