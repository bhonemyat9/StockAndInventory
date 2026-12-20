# StockPilot

StockPilot is a Laravel 12 inventory workspace with warehouse stock tracking, sales and purchasing, demand forecasts, and purchasing tools.

## Run locally

Use PHP 8.2+ with Composer and MySQL 8+ or SQLite. Python 3.10+ is optional for the FastAPI forecasting service.

1. Run `composer install`. On Windows, run `Copy-Item .env.example .env` to create the local configuration, then run `php artisan key:generate`.
2. For MySQL, create a database named smart_inventory and update the DB settings in `.env`. For SQLite, create an empty database file, set `DB_CONNECTION=sqlite`, and set `DB_DATABASE` to its absolute path.
3. Run `php artisan migrate --seed` to create the tables and demo accounts.
4. For the assignment demo, run `php artisan db:seed --class=DemoOperationsSeeder` once on a local database to add sample sales, stock movements, and open purchase orders. This makes the dashboard and forecasting page useful immediately.
5. Run `php artisan serve` and open [StockPilot on localhost](http://127.0.0.1:8000).

The local demonstration account is `admin@stockpilot.test` with password `password`. The sample seeder also creates manager and inventory staff accounts. Use your own account credentials for a shared installation.

### Optional Python forecasting service

In the `forecasting-service` directory, create and activate a Python virtual environment, install dependencies with `pip install -r requirements.txt`, and run `uvicorn main:app --port 8001`. Laravel calls the service at `http://127.0.0.1:8001` by default. If it is unavailable, Laravel uses a moving-average estimate and shows that method in the forecast output.

## Demo walkthrough

1. **Overview** shows inventory value, active products, reorder alerts, open purchase orders, and confirmed sales over 7, 14, or 30 days.
2. **Products → Add product → Look up barcode** uses Open Food Facts. Try barcode `3017620422003` to look up a packaged food item.
3. **Purchasing tools** estimates a supplier quote in another currency, checks three days of receiving weather, and lists upcoming national holidays in the selected supplier market.
4. **Demand forecasting** uses confirmed sales to suggest a reorder quantity. Try the demo product **Kraft Mailer**. The stock target takes the selected forecast period, supplier lead time, safety stock, and current inventory into account.

## API integrations

| API | Use in StockPilot |
| --- | --- |
| [Open Food Facts](https://openfoodfacts.github.io/documentation/docs/Product-Opener/v2/products/get-product-by-code/) | Looks up a product name and brand from a barcode. Configure `OPENFOODFACTS_BASE_URL` and optionally `OPENFOODFACTS_USER_AGENT`. |
| [Frankfurter](https://frankfurter.dev/) | Provides dated reference exchange rates for a purchasing estimate. Configure `FRANKFURTER_BASE_URL`. |
| [Open-Meteo](https://open-meteo.com/en/docs) | Provides a three-day weather forecast for the receiving location. The default location is the demo warehouse in Yangon. Configure `RECEIVING_LOCATION`, `RECEIVING_LATITUDE`, and `RECEIVING_LONGITUDE`. |
| [Nager.Date](https://nagerholidays.com/api) | Returns upcoming national public holidays for Singapore, China, Japan, and Indonesia. StockPilot uses the v3 NextPublicHolidays endpoint and displays up to four holidays in the next 60 days. |
| StockPilot FastAPI service | Receives daily quantity history and a forecast horizon through `POST /forecast` and returns estimated daily demand. Configure `FORECAST_API_URL`. |
| StockPilot Inventory API | Exposes `GET /api/inventory/summary` and `GET /api/products/{product}/stock` as read-only JSON endpoints protected by Laravel Sanctum. |

Purchasing requests are made by Laravel and cached to reduce provider calls. A failed request displays a message within the relevant tool while the inventory workspace remains available.

## Tests

Run `php vendor/bin/phpunit` after installing the development dependencies. The feature tests use an in-memory SQLite database and simulated provider responses.

## Sign-in artwork

The sign-in page uses the supplied warehouse image at [public/images/login-warehouse.png](public/images/login-warehouse.png).

> Photorealistic editorial photograph, vertical 4:5 crop for the dark left panel of a modern inventory management web login. A beautifully organized mid-size distribution warehouse, eye-level view down the central aisle with steel pallet shelves and tidy kraft cartons, softly illuminated overhead, slate blue shadows, muted warm cardboard, subtle cinematic contrast. Strong central vanishing point with usable darkness along the lower quarter for overlaying website text separately. Authentic warehouse, premium architectural photography, no people, no words, no logos, no signage, no watermarks.
