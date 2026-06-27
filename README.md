# digital-art-canvas

eShop v4.4.8 — multipurpose e-commerce platform (CodeIgniter 3 + MySQL) customized under K² Adexos Global Technologies.

Source: CodeCanyon eShop package (PHP web + admin v4.4.8). Includes storefront (classic + modern themes), admin panel, delivery boy panel, and REST API for the mobile app.

## Stack

- **Backend:** PHP 7.3+, CodeIgniter 3.1.13 (via Composer `jaysparmar/codeigniter3`)
- **DB:** MySQL (`mysqli` driver)
- **Frontend:** Bootstrap 5, jQuery, FontAwesome 6, Ionicons; Gulp 4 build pipeline
- **Payments scaffolded:** Razorpay, Flutterwave, Stripe, PayTM, PhonePe, COD
- **Notifications:** FCM push + SMS gateway adapters
- **Auth:** Ion Auth

## Layout

```
application/
  controllers/       Home, Products, Cart, Checkout, Payment, My_account...
    admin/           62 admin controllers (CRUD + settings + payments)
    app/v1/          REST API for mobile app (Api.php, Chat_Api.php)
    delivery_boy/    Delivery boy panel
  models/            41 models
  views/
    front-end/{classic,modern}/   Storefront themes
    admin/                        Admin panel views
    delivery_boy/                 Delivery panel
  config/            CI3 config (database.php, routes.php, config.php)
assets/              CSS/JS/fonts for admin + storefront themes
install/             First-run installer (purchase-code style)
uploads/             User-generated content (gitignored)
vendor/              Composer deps (gitignored — run `composer install`)
```

## Local setup

1. **Clone & install deps**
   ```bash
   git clone https://github.com/karthikeyadev2025-cloud/digital-art-canvas.git
   cd digital-art-canvas
   composer install
   npm install   # optional, for gulp build
   ```

2. **Configure env**
   ```bash
   cp .env.example .env
   # edit .env with your DB credentials
   ```

3. **Database**
   - Create DB matching `database=` in `.env`
   - Import schema: `eshop - blank database - v4.4.8.sql` (kept separately; not in repo root)
   - Import seed: `countries.sql`
   - Or run the web installer at `/install/`

4. **Serve**
   - Point a vhost at the project root, or `php -S localhost:8000`
   - Admin: `/admin` — default credentials are set by the installer
   - Storefront: `/`
   - Mobile API base: `/app/v1/`

## API docs

- Storefront/mobile: `api-doc.txt`
- Admin: `admin-api-doc.txt`
- Delivery boy: `delivery-boy-api-doc.txt`

## Notes

- `.env` is gitignored — never commit credentials.
- `uploads/` and `application/logs/` are gitignored.
- Two storefront themes ship: `classic` and `modern`. Switch via Admin → Themes.
- The installer (`/install/`) checks a purchase code on first run.
