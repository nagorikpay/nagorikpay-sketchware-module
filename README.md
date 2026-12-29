<p align="center">
  <img src="https://raw.githubusercontent.com/nagorikpay/nagorikpay/main/assets/logo.png" alt="NagorikPay" width="340" />
</p>

# NagorikPay Sketchware Module

Accept payments in your Android app through [NagorikPay](https://nagorikpay.com) (bKash, Nagad, Rocket, Upay and bank), built with Sketchware.

## Download

Download the Sketchware project file: [`nagorikpay.swb`](nagorikpay.swb)

## Installation

1. Download `nagorikpay.swb` from this repository.
2. Open **Sketchware** (or Sketchware Pro) on your phone.
3. Go to the project list, tap the menu and choose **Restore / Import project**, then select the downloaded `nagorikpay.swb` file.
4. Open the restored project and find the API key field in the blocks.
5. Replace the placeholder with your own NagorikPay **brand API key** from the merchant panel.
6. Build and run the app to test a payment.

> Never publish your app or share your project file with your real API key inside it. Keep your key private.

## How it works

- The app creates a payment through the NagorikPay API and opens the checkout page.
- The customer pays with bKash, Nagad, Rocket, Upay or bank.
- Verify the payment status through the NagorikPay verify API / webhook on your server before delivering anything valuable.

## Support

- Website: https://nagorikpay.com
- Email: support@nagorikpay.com
- Developer docs: https://nagorikpay.com/developers
