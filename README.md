# Mollie for MyBill

Cards, iDEAL, Bancontact, SEPA, Klarna, PayPal and more European payment methods through Mollie hosted checkout.

This is the official Mollie payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Mollie website: https://www.mollie.com
- Mollie API documentation: https://docs.mollie.com/reference/create-payment

## What it does

- Signed webhook notifications

## Supported currencies

EUR, USD, GBP, CHF, PLN, SEK, DKK, NOK, CZK, HUF, AUD, CAD, AED, BGN, BRL, HKD, ILS, ISK, JPY, MXN, MYR, NZD, PHP, RON, SGD, THB, TWD and ZAR

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Mollie** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Mollie credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |

- **API Key** — From Mollie Dashboard > Developers > API keys. A key starting with test_ creates test payments and a key starting with live_ takes real payments. Mollie decides the mode from the key, not from the test mode switch.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-mollie/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
