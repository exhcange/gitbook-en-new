---
description: Latest Update： 2026-08-11
---

# CHANGELOG

## 2026-08-11

Added and updated the following OpenAPI V2 capabilities:

* Market data and trading rules: added symbol trading-rule query capabilities, including symbol status, market-order limits, and additional Kline intervals.
* Spot account and trading: added account PnL, asset PnL, actual fee-rate query, batch cancellation, and limit-order modification capabilities.
* Spot grid trading: added grid strategy creation and termination capabilities, including price range, grid count, investment amount, and take-profit/stop-loss settings.
* Spot conditional orders: added conditional order creation, query, cancellation, batch cancellation, and replacement capabilities.
* Margin accounts and borrow/repay: added cross/isolated margin symbols, account assets, price index, borrow/repay, max borrowable/transferable amount, and borrow/repay record query capabilities.
* Margin orders: added margin regular order, historical order, batch cancellation, and liquidation order query capabilities.
* Margin conditional orders: added margin conditional order creation, query, cancellation, batch cancellation, and replacement capabilities for cross and isolated margin scenarios.

## 2026-02-09

Added: WebSocket push support for asset changes and order update events.

## 2025-03-28

* `https://openapi.xxx.xx/sapi/v2/symbols`. Return value Add "feeRateMaker" "feeRateTaker"

## 2025-03-26

* Added a new historyOrders data RESTful API URL `https://openapi.xxx.xx/sapi/v3/historyOrders`.
* Added a new myTrades data RESTful API URL `https://openapi.xxx.xx/sapi/v3/myTrades`.

## 2025-02-12

Updated the spot trading API symbol parameter to support both the real currency name and the display name.

## 2025-02-10

Updated the expiration time of the X-CH-TS timestamp in the request headers from 1 second to 3 seconds.
