# Laravel Clean Architecture Boilerplate

A reusable **Laravel 12** REST API starter template built on **Clean Architecture** principles for dashboards, SaaS backends, and mobile APIs. Includes a complete **Demo Product CRUD** module demonstrating every layer end-to-end, along with pre-installed support for **JWT Authentication**, **Laravel Reverb WebSockets**, **PDF generation (with Arabic shaping)**, and **Excel exports**.

---

## Key Features

- **Dynamic Route Autoloading (`routes/api/v1/`):** Any `.php` file placed inside `routes/api/v1/...` is automatically loaded with its nested directory path applied as the URL prefix (e.g., `routes/api/v1/demo/products.php` -> `/api/v1/demo/...`).
- **Invokable Single-Action Controllers:** Each controller class handles one focused action (`__invoke`), improving readability, maintainability, and testability.
- **Service Layer Pattern:** Business logic and database operations are encapsulated in dedicated services (`app/Services/`), keeping controllers thin.
- **Standardized JSON Responses (`ApiResponse` Trait):** Consistent response envelopes (`success`, `data`, `message`, `meta`, and pagination `links`/`meta`) across all endpoints.
- **Form Requests & API Resources:** Strict request validation (`StoreProductRequest`, `UpdateProductRequest`) and structured output transformation (`ProductResource`).
- **Localization Middleware:** `SetApiLanguage` middleware handling `Accept-Language` (`en`, `ar`).
- **Pre-Installed Production Packages:**
  - `php-open-source-saver/jwt-auth` (`2.8`) — Stateless JWT authentication
  - `laravel/reverb` (`1.10`) — First-party WebSocket broadcasting server
  - `barryvdh/laravel-dompdf` + `khaled.alshamaa/ar-php` (`7.0`) — PDF generation with Arabic text shaping
  - `maatwebsite/excel` — Excel import/export workflows

---

## Technology Stack

- **Runtime & Framework:** PHP `^8.2`, Laravel `^12.0`
- **Auth & Real-Time:** JWT Auth (`php-open-source-saver/jwt-auth`), Laravel Reverb
- **Reporting & Exports:** Laravel DomPDF, Ar-PHP, Maatwebsite Excel
- **Dev & Quality:** Laravel Pint, Laravel Sail, PHPUnit `^11.5`

---

## Project Structure

```text
├── app/
│   ├── Helpers/ApiResponder.php
│   ├── Http/
│   │   ├── Controllers/Api/V1/Demo/
│   │   │   ├── ListProductsController.php
│   │   │   ├── ShowProductController.php
│   │   │   ├── StoreProductController.php
│   │   │   ├── UpdateProductController.php
│   │   │   └── DeleteProductController.php
│   │   ├── Middleware/SetApiLanguage.php
│   │   ├── Requests/Api/V1/Demo/
│   │   │   ├── StoreProductRequest.php
│   │   │   └── UpdateProductRequest.php
│   │   └── Resources/Api/V1/Demo/
│   │       └── ProductResource.php
│   ├── Models/DemoProduct.php
│   ├── Services/Demo/ProductService.php
│   └── Traits/ApiResponse.php
├── database/migrations/
│   └── 2026_06_12_124655_create_demo_products_table.php
└── routes/
    ├── api.php                    # Dynamic recursive v1 route loader
    └── api/v1/demo/products.php   # Auto-prefixed to /api/v1/demo
```

---

## Requirements

- PHP `>= 8.2`
- Composer `>= 2.x`
- SQLite or MySQL

---

## Installation & Setup

1. **Use this template** on GitHub (or clone it directly):
   ```bash
   git clone https://github.com/Abdallah257/laravel-clean-architecture-boilerplate.git my-api
   cd my-api
   ```

2. **Install dependencies**
   ```bash
   composer install
   ```

3. **Configure environment & keys**
   ```bash
   cp .env.example .env
   php artisan key:generate
   php artisan jwt:secret
   ```

4. **Run migrations**
   ```bash
   php artisan migrate
   ```

5. **Start the development server**
   ```bash
   php artisan serve
   ```

---

## Demo CRUD Endpoints (`/api/v1/demo`)

> Note: Demo product routes are left unauthenticated out of the box so you can test the architecture immediately after setup. Attach `auth:api` (JWT) middleware when adapting for production modules.

| Method | Endpoint | Payload / Notes |
| :--- | :--- | :--- |
| `GET` | `/api/v1/demo/products` | Paginated product list (`15` per page by default) |
| `GET` | `/api/v1/demo/products/{id}` | Retrieve a single product by ID |
| `POST` | `/api/v1/demo/products` | Create a product (`name`: required string, `price`: required numeric >= 0, `description`: optional string) |
| `PUT` | `/api/v1/demo/products/{id}` | Update an existing product |
| `DELETE` | `/api/v1/demo/products/{id}` | Delete an existing product |

---

## Extending the Boilerplate

1. Create a new folder under `routes/api/v1/<domain>/` (e.g., `routes/api/v1/orders/orders.php`) — it is automatically registered under `/api/v1/orders`.
2. Add single-action controllers under `app/Http/Controllers/Api/V1/<Domain>/`.
3. Place validation in `app/Http/Requests/Api/V1/<Domain>/`, business logic in `app/Services/<Domain>/`, and output formatting in `app/Http/Resources/Api/V1/<Domain>/`.

---

## License

This project is open-sourced under the [MIT License](LICENSE).
