# Lara-Vue CRUD

A simple CRUD app built with **Laravel 12** backend and **Vue 3** frontend using **Inertia.js**

## Tech Stack

- **Backend:** Laravel 12, PHP 8.2+
- **Frontend:** Vue 3, TypeScript, Tailwind CSS
- **UI Components:** shadcn/ui-style (custom built)
- **Icons:** Lucide Vue Next
- **Framework Integration:** Inertia.js
- **Build Tool:** Vite 7
- **Database:** SQLite/MySQL

## Quick Start

### Prerequisites

- PHP 8.2+
- Node.js 18+
- Composer
- SQLite or MySQL

### Installation & Setup

```bash
# Install packages
composer install
npm install


# Database
php artisan migrate

# Start development
composer run dev
```

## Commands

```bash
php artisan migrate           # Run migrations
npm run build                # Production build
php artisan serve            # Start server (after building)
composer run dev             # Start dev server
```

## Features

- **Authentication:** Registration, login
- **Product Management:** Create, read, update, delete products
- **Responsive Design:** Tailwind CSS with light/dark theme
- **Type-Safe:** Full TypeScript support
- **Accessible:** WAI-ARIA compliant components
