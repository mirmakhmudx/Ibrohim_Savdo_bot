# Ibrohim Savdo

Online grocery shop with a Telegram bot, a web storefront and an admin page, all on one Laravel backend.

## Features

- **Telegram bot**: registration, profile, news and a link to the shop
- **Storefront**: products, favourites, orders and order cancellation
- **Payments by receipt**: the customer's payment screenshot is attached to the order
- **Admin page**: accept, deliver or cancel orders, manage products, users and settings, see statistics, send a broadcast
- **Notifications**: customers and admins get order updates in Telegram

## Tech stack

PHP 8.2, Laravel 12, Telegram Bot API, HTML and JavaScript front end

## Getting started

```bash
git clone https://github.com/mirmakhmudx/Ibrohim_Savdo_bot.git
cd Ibrohim_Savdo_bot
composer install
cp .env.example .env
php artisan key:generate
# set the DB_* values in .env, then:
php artisan migrate
php artisan serve
```

Then set the Telegram bot token and admin IDs, and open `/webhook/set` once to register the webhook.

## Known gaps

The admin API has no login check yet. Add authentication before putting it on a public server.

## Author

Mirmakhmud Kamilov · [GitHub](https://github.com/mirmakhmudx) · [LinkedIn](https://www.linkedin.com/in/mirmakhmud-kamilov-a2bb53335)
