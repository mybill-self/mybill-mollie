# Mollie integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `mollie`
- Class: `Modules\PaymentGateways\Mollie\MollieGateway`
- Installed path: `modules/payment-gateways/mollie/MollieGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `api_key` (password), required — API Key. From Mollie Dashboard > Developers > API keys. A key starting with test_ creates test payments and a key starting with live_ takes real payments. Mollie decides the mode from the key, not from the test mode switch.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
