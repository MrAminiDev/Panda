<p align="center">
  <img src="./panda-cover-1000.png" width="360" alt="Panda mascot in a forest-green jacket above the Persian word for Panda">
  <BR>
  ( This version is experimental and is currently under development )
</p>

# Panda · Telegram VPN subscription bot

**English** · [فارسی](./readme-fa.md)

Panda lets you run a VPN subscription shop on Telegram using your own server or hosting account. Customers choose a plan, pay, and receive a connection link or QR code in the chat. When it’s time to renew, they can come back to the same bot.

## What Panda offers

| Feature | How it helps |
| --- | --- |
| **Four languages** | Customers can use the bot in Persian, English, Russian, or Chinese. Shop managers can choose from the same four languages in the web admin panel. |
| **Automatic delivery** | Connect a VPN panel and Panda creates an account when a customer buys a plan. If you sell ready-made configurations, Panda reserves one from stock for each order. |
| **Trials and bulk orders** | Group plans into categories, offer a trial to a new customer, or sell several subscriptions in one order. Supported panels can start the subscription term on the first connection. |
| **Subscription management** | Customers can renew a plan or buy more time or data. Depending on the panel, they can also change location, transfer a subscription, or request cancellation. |
| **Wallet and Mini App** | Customers can check their balance, payments, and purchased services from Telegram. |
| **Customer support** | Publish setup guides and FAQs, and let customers open a ticket when they need help. You can also enable phone verification or require channel membership. |
| **Resellers and promotions** | Give resellers their own Telegram bots. Reward customers with referral bonuses, cashback, gift codes, discounts, prize draws, or a prize wheel. |
| **Shop administration** | Assign admin roles, review receipts and sales reports, and edit the bot’s messages and buttons. Panda runs expiry reminders, payment checks, and backups on a schedule. |

## Panels and payment methods

**Supported panels** · Marzban, PasarGuard, Marzneshin, 3x-ui, Hiddify, Rebecca, Nexora, WGDashboard, WG-Mate, MikroTik, IBSng, and Panda Agent.

Choose the payment methods you want to offer in your shop.

| Payment type | Options |
| --- | --- |
| Manual review | Card-to-card transfer with a receipt, offline cryptocurrency payment |
| Card-to-card gateways | Variza, AbanGateway |
| Online gateways | Zarinpal, Aqayepardakht, IranPay |
| Cryptocurrency | NOWPayments, Plisio, CubePay |
| Telegram | Telegram Stars |

Configure credentials for the providers you enable. For transactions that need an exchange rate, Panda reads TRX and USDT prices in tomans from Wallex and caches them for 60 seconds. USDT supplies the dollar equivalent.

## Installation

Get a bot token from BotFather and have the first administrator’s numeric Telegram ID ready before you start.

| Requirement | Details |
| --- | --- |
| Domain | A domain pointing to your host or server, with HTTPS enabled |
| PHP | Version 8.4.27 or later on the 8.4 branch, or 8.5.12 or later on the 8.5 branch |
| Database | MySQL 5.7.8 or later, or MariaDB 10.2 or later |
| PHP extensions | The installer checks the required extensions, including PDO MySQL, cURL, mbstring, GD, and ZIP. |

### Shared hosting

1. Enable HTTPS and configure Apache to support `mod_rewrite` and per-directory `.htaccess` files.
2. Extract the full `panda.zip` package outside the public directory. Copy **the contents of the inner `panda/` folder** into the domain’s document root, including `.htaccess` and `vendor/`. If deploying from a source checkout, install the dependencies with `composer install --no-dev --optimize-autoloader` first.
3. Open `https://your-domain.example/install/`. Enter your bot and database details, then complete the webhook and cron setup. If your host manages cron through a control panel, use the command shown by the installer.

### Fresh Ubuntu or Debian server

The server installer configures the web server, PHP, database, and TLS certificate. Point your domain at the server, then run these commands from the directory containing the release archive.

```bash
unzip panda.zip
sudo env PANDA_ARCHIVE="$PWD/panda.zip" bash panda/install.sh install
```

For later releases, place the new `panda.zip` on the server and run the update command.

```bash
sudo env PANDA_ARCHIVE="$PWD/panda.zip" panda update
```

## Set up your first product

1. Open the bot from the administrator’s Telegram account. Send `/start`, then `/panel`.
2. Connect a VPN panel or select manual sales. Add a product with a price, traffic allowance, and duration. For a manual product, add configurations to its stock.
3. Enable a payment method and set the web admin credentials from the bot’s administration menu.
4. Open the shop from a customer account and verify that the product, payment instructions, and delivered configuration match what you intend to sell.

| Domain path | Purpose |
| --- | --- |
| `/panel/` | Web admin panel |
| `/app/` | Customer Mini App, opened from Telegram |
| `/api/index.html` | API documentation |
| `/index.php` | Telegram webhook |

## Operations and development

| Task | Command |
| --- | --- |
| Open the server management menu | `sudo panda` |
| Follow the error log | `sudo panda logs` |
| Back up the database and send a copy to the Telegram administrator | `sudo panda backup` |
| Run local checks from the project root | `php tests/runtime.php` |

**Using a reverse proxy?** Configure your web server to read Telegram’s original IP address from your trusted proxy. Panda checks both the source IP and the webhook secret when it receives an update.

**Following up on an incomplete order?** Look up the update ID in `telegram_updates` and check the payment and order status before taking action. Panda uses update IDs to recognize repeat deliveries and processes wallet changes one at a time for each user.

For development, start in `core/` for the webhook and router, `flows/` for customer workflows, `panels/` for integrations, and `cronbot/` for scheduled jobs. The local checks cover message parsing, webhook IP rules, exchange rates, and the targets for bot routes and scheduled jobs. They run without a bot token or database.
