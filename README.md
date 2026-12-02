# Kkkonrad_FreeShippingBar

"Do darmowej dostawy brakuje Ci X" — a small progress bar in the cart summary,
right above the checkout button, that tells the customer how much more to spend
for free shipping. Works with Hyvä and Luma.

| Below the threshold | Threshold reached |
|---|---|
| ![Progress state](docs/images/bar-progress.png) | ![Done state](docs/images/bar-done.png) |

## Features

- Remaining amount and a thin progress bar
- Turns green with "Masz darmową dostawę!" once the threshold is reached
- Hidden for an empty cart and for a virtual-only cart (nothing to ship)
- Threshold per website or store view

## Requirements

- Magento 2.4, PHP 8.1+ (`Magento_Checkout`)
- Hyvä or Luma

## Installation

```bash
git clone https://github.com/kkraszy/magento-2-free-shipping-bar.git app/code/Kkkonrad/FreeShippingBar
bin/magento module:enable Kkkonrad_FreeShippingBar
bin/magento setup:upgrade
bin/magento cache:flush
```

## How to use

1. **Stores → Configuration → Sales → Checkout → Free Shipping Bar.**
2. Set **Free shipping from (base currency)**, e.g. `50`. The amount is compared with the
   cart subtotal **before discounts**. Empty or `0` hides the bar.
3. Make sure something actually grants free shipping at that amount — the bar is
   **display only**. Typically a cart price rule ("Subtotal equals or greater than 50" →
   *Free Shipping: For shipment with matching items*) or the Free Shipping carrier's
   *Minimum Order Amount*. Keep the two numbers equal.

From the command line:

```bash
bin/magento config:set checkout/free_shipping_bar/threshold 50
bin/magento cache:flush
```

## Tests

```bash
vendor/bin/phpunit app/code/Kkkonrad/FreeShippingBar/Test/Unit
```

## Not included

- Reading the threshold from shipping rules automatically.
- The bar in the minicart or on product pages.
