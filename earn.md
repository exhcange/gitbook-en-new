---
description: >-
  Explore flexible and fixed-term Savings products, check balances and income,
  and track subscriptions and redemptions.
---

# Earn

## Getting started

All endpoints require a signed request. Enable Read (READ, 0) for GET requests. To preview or confirm a subscription or redemption, enable Allow Earn (SAVINGS, 10) on the main account’s API key. An asterisk (\*) marks a required parameter.

#### Signing requests

Use your secret key to sign the UTF-8 bytes of the following values concatenated without separators. The path starts with /sapi/v1/earn/savings/ and excludes the host.

**GET** — Timestamp + GET + request path, including the original query string. Keep the exact parameter order and URL encoding. Omit the question mark if there are no parameters.

**POST** — Timestamp + POST + request path + the exact JSON body sent. Use application/json, set Content-Length to 1–4096 bytes, and omit query parameters and Content-Encoding.

#### Reading responses

Amounts and rates are decimal strings. For example, an annual rate of 0.05 means 5%. Times are Unix timestamps in milliseconds. Examples show selected fields and illustrative values.

For paginated responses, read the array at data.data. Check data.availabilityStatus first. ENABLED means data is available. MERCHANT\_DISABLED and NOT\_CONFIGURED indicate that Savings is disabled or not configured. An empty page in either case does not mean the balance is zero.

**Preview before confirming.** Show the user the amount, terms and any interest deduction. Submit the confirmation only after the user approves. A response code of "0" means the request succeeded. Only data.status = SUCCESS confirms that the operation succeeded.

## List Savings products

**GET** `https://openapi.xxx.xx/sapi/v1/earn/savings/products`

Filter available products by asset, type or term. Check canSubscribe and subscribeDisabledReasons before requesting a preview.

#### Headers

| Name           | Type    | Description                                    |
| -------------- | ------- | ---------------------------------------------- |
| X-CH-APIKEY \* | String  | Your API key                                   |
| X-CH-SIGN \*   | String  | HMAC-SHA256 signature in lowercase hexadecimal |
| X-CH-TS \*     | Integer | Unix timestamp in milliseconds                 |

#### Query Parameters

| Name         | Type    | Description                                                                       |
| ------------ | ------- | --------------------------------------------------------------------------------- |
| coin         | String  | Asset code as returned by the product list. Up to 64 characters.                  |
| type         | String  | FLEXIBLE or FIXED. Omit to include both.                                          |
| page         | Integer | Page number, starting at 1. Default 1.                                            |
| pageSize     | Integer | Records per page, from 1 to 100. Default 20.                                      |
| durationDays | Integer | Term in days. Use 0 for flexible products or a positive integer for a fixed term. |

#### 200: OK

```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "availabilityStatus": "ENABLED",
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPage": 1,
    "data": [
      {
        "productId": "10086",
        "coin": "USDT",
        "type": "FLEXIBLE",
        "durationDays": 0,
        "minApr": "0.05",
        "maxApr": "0.05",
        "minSubscribeAmount": "1",
        "canSubscribe": true
      }
    ]
  }
}
```

weight(IP/UID): 5

## Get product details

**GET** `https://openapi.xxx.xx/sapi/v1/earn/savings/product`

Returns one product available to the current account. An invalid, delisted or unavailable product returns -1132.

#### Headers

| Name           | Type    | Description                                    |
| -------------- | ------- | ---------------------------------------------- |
| X-CH-APIKEY \* | String  | Your API key                                   |
| X-CH-SIGN \*   | String  | HMAC-SHA256 signature in lowercase hexadecimal |
| X-CH-TS \*     | Integer | Unix timestamp in milliseconds                 |

#### Query Parameters

| Name         | Type   | Description                                       |
| ------------ | ------ | ------------------------------------------------- |
| productId \* | String | Positive integer ID returned by the product list. |

#### 200: OK

```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "productId": "10086",
    "coin": "USDT",
    "type": "FLEXIBLE",
    "durationDays": 0,
    "minApr": "0.05",
    "maxApr": "0.05",
    "minSubscribeAmount": "1",
    "canSubscribe": true,
    "amountPrecision": 2,
    "maxSubscribeAmount": "5000",
    "personalRemainingQuota": "1000",
    "projectRemainingQuota": "3000",
    "kycRequired": true,
    "rateTiers": []
  }
}
```

minApr and maxApr are the annual rate bounds. For tiered rates, each entry in rateTiers includes minAmount, maxAmount and apr. otherApr applies to the remaining amount.

minSubscribeAmount and maxSubscribeAmount define the subscription limits. amountPrecision specifies the number of decimal places. personalRemainingQuota and projectRemainingQuota show the remaining limits for the user and the product. kycRequired indicates whether identity verification is required.

weight(IP/UID): 5

## Get Savings balances

**GET** `https://openapi.xxx.xx/sapi/v1/earn/savings/account`

Returns principal by asset. flexibleAmount and fixedAmount show the amounts in flexible and fixed-term products. totalAmount is their sum.

#### Headers

| Name           | Type    | Description                                    |
| -------------- | ------- | ---------------------------------------------- |
| X-CH-APIKEY \* | String  | Your API key                                   |
| X-CH-SIGN \*   | String  | HMAC-SHA256 signature in lowercase hexadecimal |
| X-CH-TS \*     | Integer | Unix timestamp in milliseconds                 |

#### Query Parameters

| Name     | Type    | Description                                                      |
| -------- | ------- | ---------------------------------------------------------------- |
| coin     | String  | Asset code as returned by the product list. Up to 64 characters. |
| type     | String  | FLEXIBLE or FIXED. Omit to include both.                         |
| page     | Integer | Page number, starting at 1. Default 1.                           |
| pageSize | Integer | Records per page, from 1 to 100. Default 20.                     |

#### 200: OK

```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "availabilityStatus": "ENABLED",
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPage": 1,
    "data": [
      {
        "coin": "USDT",
        "flexibleAmount": "10",
        "fixedAmount": "50",
        "totalAmount": "60"
      }
    ]
  }
}
```

weight(IP/UID): 5

## List Savings positions

**GET** `https://openapi.xxx.xx/sapi/v1/earn/savings/positions`

Returns the current account’s positions. Each fixed-term order has its own position. Keep productId and fixedOrderId for subsequent queries and redemptions.

#### Headers

| Name           | Type    | Description                                    |
| -------------- | ------- | ---------------------------------------------- |
| X-CH-APIKEY \* | String  | Your API key                                   |
| X-CH-SIGN \*   | String  | HMAC-SHA256 signature in lowercase hexadecimal |
| X-CH-TS \*     | Integer | Unix timestamp in milliseconds                 |

#### Query Parameters

| Name     | Type    | Description                                                      |
| -------- | ------- | ---------------------------------------------------------------- |
| coin     | String  | Asset code as returned by the product list. Up to 64 characters. |
| type     | String  | FLEXIBLE or FIXED. Omit to include both.                         |
| page     | Integer | Page number, starting at 1. Default 1.                           |
| pageSize | Integer | Records per page, from 1 to 100. Default 20.                     |

#### 200: OK

```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "availabilityStatus": "ENABLED",
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPage": 1,
    "data": [
      {
        "coin": "USDT",
        "type": "FIXED",
        "productId": "10087",
        "fixedOrderId": "501",
        "amount": "50",
        "status": 1,
        "paidIncome": "0.2",
        "canRedeem": true,
        "redeemableAmount": "50"
      }
    ]
  }
}
```

weight(IP/UID): 5

## Get position details

**GET** `https://openapi.xxx.xx/sapi/v1/earn/savings/position`

For flexible products, pass only productId. For a fixed term, also pass fixedOrderId. A response of -1132 with data.reason set to POSITION\_NOT\_FOUND means no matching position was found.

#### Headers

| Name           | Type    | Description                                    |
| -------------- | ------- | ---------------------------------------------- |
| X-CH-APIKEY \* | String  | Your API key                                   |
| X-CH-SIGN \*   | String  | HMAC-SHA256 signature in lowercase hexadecimal |
| X-CH-TS \*     | Integer | Unix timestamp in milliseconds                 |

#### Query Parameters

| Name         | Type   | Description                                                       |
| ------------ | ------ | ----------------------------------------------------------------- |
| productId \* | String | Positive integer ID returned by the product list.                 |
| fixedOrderId | String | Required for a fixed-term position. Omit for a flexible position. |

#### 200: OK

```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "coin": "USDT",
    "type": "FIXED",
    "productId": "10087",
    "fixedOrderId": "501",
    "amount": "50",
    "status": 1,
    "paidIncome": "0.2",
    "canRedeem": true,
    "redeemableAmount": "50",
    "earlyRedemptionAllowed": true,
    "applyTime": 1796000000000,
    "startInterestTime": 1796086400000,
    "maturityTime": 1798678400000
  }
}
```

amount is the principal and paidIncome is the income already paid. For fixed terms, status values 1, 5 and 6 indicate interest accrual, the subscription period and the redemption period, respectively.

Check canRedeem, redeemableAmount and redeemDisabledReasons before redeeming. earlyRedemptionAllowed indicates whether the product supports early redemption.

weight(IP/UID): 5

## Get Savings income

**GET** `https://openapi.xxx.xx/sapi/v1/earn/savings/income`

Omit both time bounds to get cumulative income by asset. paid is income already paid, pending is unpaid income and deducted is interest deducted on redemption. net equals paid minus deducted and excludes pending income.

#### Headers

| Name           | Type    | Description                                    |
| -------------- | ------- | ---------------------------------------------- |
| X-CH-APIKEY \* | String  | Your API key                                   |
| X-CH-SIGN \*   | String  | HMAC-SHA256 signature in lowercase hexadecimal |
| X-CH-TS \*     | Integer | Unix timestamp in milliseconds                 |

#### Query Parameters

| Name      | Type    | Description                                                                                         |
| --------- | ------- | --------------------------------------------------------------------------------------------------- |
| coin      | String  | Asset code as returned by the product list. Up to 64 characters.                                    |
| type      | String  | FLEXIBLE or FIXED. Omit to include both.                                                            |
| page      | Integer | Page number, starting at 1. Default 1.                                                              |
| pageSize  | Integer | Records per page, from 1 to 100. Default 20.                                                        |
| startTime | Long    | Inclusive start time in milliseconds.                                                               |
| endTime   | Long    | Exclusive end time in milliseconds. Must be positive and later than startTime if both are provided. |

#### 200: OK

```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "availabilityStatus": "ENABLED",
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPage": 1,
    "data": [
      {
        "coin": "USDT",
        "paid": "1.20",
        "pending": "0.05",
        "deducted": "0.20",
        "net": "1.00"
      }
    ]
  }
}
```

**Income for a time range**

If you supply startTime or endTime, each row contains only coin and paid, grouped by asset using the actual payment time. Assets without payments in the specified period are omitted.

`GET /sapi/v1/earn/savings/income?coin=USDT&startTime=1796083200000&endTime=1796169600000`

```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "availabilityStatus": "ENABLED",
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPage": 1,
    "data": [
      {
        "coin": "USDT",
        "paid": "0.02"
      }
    ]
  }
}
```

weight(IP/UID): 5

## Get income history

**GET** `https://openapi.xxx.xx/sapi/v1/earn/savings/income/history`

Lists income paid to the account. recordId identifies the interest payment, amount is the income paid and time is the payment time. operationType is empty. You may specify either time bound or both. Results are sorted by time and then by record ID, both descending.

#### Headers

| Name           | Type    | Description                                    |
| -------------- | ------- | ---------------------------------------------- |
| X-CH-APIKEY \* | String  | Your API key                                   |
| X-CH-SIGN \*   | String  | HMAC-SHA256 signature in lowercase hexadecimal |
| X-CH-TS \*     | Integer | Unix timestamp in milliseconds                 |

#### Query Parameters

| Name      | Type    | Description                                                                                         |
| --------- | ------- | --------------------------------------------------------------------------------------------------- |
| coin      | String  | Asset code as returned by the product list. Up to 64 characters.                                    |
| type      | String  | FLEXIBLE or FIXED. Omit to include both.                                                            |
| page      | Integer | Page number, starting at 1. Default 1.                                                              |
| pageSize  | Integer | Records per page, from 1 to 100. Default 20.                                                        |
| startTime | Long    | Inclusive start time in milliseconds.                                                               |
| endTime   | Long    | Exclusive end time in milliseconds. Must be positive and later than startTime if both are provided. |

#### 200: OK

```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "availabilityStatus": "ENABLED",
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPage": 1,
    "data": [
      {
        "recordId": "8001",
        "coin": "USDT",
        "type": "FIXED",
        "productId": "10087",
        "amount": "0.02",
        "time": 1796086400000
      }
    ]
  }
}
```

weight(IP/UID): 5

## Get subscription history

**GET** `https://openapi.xxx.xx/sapi/v1/earn/savings/subscription/history`

Lists completed subscriptions. recordId identifies the transaction, amount is the subscription amount and time is the settlement time. operationType is 0 for manual subscriptions and 1 for automatic subscriptions. You may specify either time bound or both. Results are sorted by time and then by record ID, both descending.

#### Headers

| Name           | Type    | Description                                    |
| -------------- | ------- | ---------------------------------------------- |
| X-CH-APIKEY \* | String  | Your API key                                   |
| X-CH-SIGN \*   | String  | HMAC-SHA256 signature in lowercase hexadecimal |
| X-CH-TS \*     | Integer | Unix timestamp in milliseconds                 |

#### Query Parameters

| Name      | Type    | Description                                                                                         |
| --------- | ------- | --------------------------------------------------------------------------------------------------- |
| coin      | String  | Asset code as returned by the product list. Up to 64 characters.                                    |
| type      | String  | FLEXIBLE or FIXED. Omit to include both.                                                            |
| page      | Integer | Page number, starting at 1. Default 1.                                                              |
| pageSize  | Integer | Records per page, from 1 to 100. Default 20.                                                        |
| startTime | Long    | Inclusive start time in milliseconds.                                                               |
| endTime   | Long    | Exclusive end time in milliseconds. Must be positive and later than startTime if both are provided. |

#### 200: OK

```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "availabilityStatus": "ENABLED",
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPage": 1,
    "data": [
      {
        "recordId": "8002",
        "coin": "USDT",
        "type": "FIXED",
        "productId": "10087",
        "amount": "50",
        "time": 1796000000000,
        "operationType": 0
      }
    ]
  }
}
```

weight(IP/UID): 5

## Get redemption history

**GET** `https://openapi.xxx.xx/sapi/v1/earn/savings/redemption/history`

Lists settled redemptions. recordId identifies the transaction, amount is the recorded amount and time is the settlement time. operationType is 2 for manual redemptions and 3 for automatic redemptions. History can include transactions from other channels. Use the order endpoint to check pending operations. You may specify either time bound or both. Results are sorted by time and then by record ID, both descending.

#### Headers

| Name           | Type    | Description                                    |
| -------------- | ------- | ---------------------------------------------- |
| X-CH-APIKEY \* | String  | Your API key                                   |
| X-CH-SIGN \*   | String  | HMAC-SHA256 signature in lowercase hexadecimal |
| X-CH-TS \*     | Integer | Unix timestamp in milliseconds                 |

#### Query Parameters

| Name      | Type    | Description                                                                                         |
| --------- | ------- | --------------------------------------------------------------------------------------------------- |
| coin      | String  | Asset code as returned by the product list. Up to 64 characters.                                    |
| type      | String  | FLEXIBLE or FIXED. Omit to include both.                                                            |
| page      | Integer | Page number, starting at 1. Default 1.                                                              |
| pageSize  | Integer | Records per page, from 1 to 100. Default 20.                                                        |
| startTime | Long    | Inclusive start time in milliseconds.                                                               |
| endTime   | Long    | Exclusive end time in milliseconds. Must be positive and later than startTime if both are provided. |

#### 200: OK

```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "availabilityStatus": "ENABLED",
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPage": 1,
    "data": [
      {
        "recordId": "8003",
        "coin": "USDT",
        "type": "FIXED",
        "productId": "10087",
        "amount": "50",
        "time": 1797286400000,
        "operationType": 2
      }
    ]
  }
}
```

weight(IP/UID): 5

## Preview a subscription

**POST** `https://openapi.xxx.xx/sapi/v1/earn/savings/subscribe/preview`

Use this endpoint for both flexible and fixed-term products. A preview neither transfers funds nor reserves quota. It expires after 10 minutes. Check expiresAt for the exact deadline. Repeating the preview does not extend it.

#### Headers

| Name           | Type    | Description                                    |
| -------------- | ------- | ---------------------------------------------- |
| X-CH-APIKEY \* | String  | Your API key                                   |
| X-CH-SIGN \*   | String  | HMAC-SHA256 signature in lowercase hexadecimal |
| X-CH-TS \*     | Integer | Unix timestamp in milliseconds                 |

#### Request Body

| Name             | Type   | Description                                                                                                                                             |
| ---------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| clientOrderId \* | String | Unique client order ID, 1–64 characters. Use letters A–Z or a–z, digits, underscores and hyphens only.                                                  |
| productId \*     | String | Positive integer ID returned by the product list.                                                                                                       |
| amount \*        | String | Positive decimal string. Use up to 16 digits on either side of the decimal point and respect the asset precision. Scientific notation is not supported. |

**Request example**

```json
{
  "clientOrderId": "sub_001",
  "productId": "10086",
  "amount": "10"
}
```

#### 200: OK

```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "clientOrderId": "sub_001",
    "operation": "SUBSCRIBE",
    "productId": "10086",
    "amount": "10",
    "status": "PREVIEWED",
    "previewId": "a123456789abcdef0123456789abcdef",
    "expiresAt": 1797200600000,
    "coin": "USDT",
    "availableBalance": "100",
    "estimatedBalanceAfter": "90",
    "incomeCoin": "USDT",
    "rateType": "SINGLE",
    "estimatedDailyIncome": "0.00136986",
    "product": {
      "productId": "10086",
      "coin": "USDT",
      "type": "FLEXIBLE",
      "durationDays": 0,
      "minApr": "0.05",
      "maxApr": "0.05",
      "minSubscribeAmount": "1",
      "canSubscribe": true
    }
  }
}
```

Show the user the term, amount, income rules and balance change. availableBalance and estimatedBalanceAfter are available only in the subscription preview.

For a single annual rate, estimatedDailyIncome is the estimated daily income. A fixed term may also include estimatedTotalIncome. If the estimate is unavailable, check estimateReason. A missing estimate does not mean zero income.

weight(IP/UID): 10

## Confirm a subscription

**POST** `https://openapi.xxx.xx/sapi/v1/earn/savings/subscribe`

Once the user approves the preview, submit only the three fields below before it expires. The service checks product terms, quota and available balance again.

#### Headers

| Name           | Type    | Description                                    |
| -------------- | ------- | ---------------------------------------------- |
| X-CH-APIKEY \* | String  | Your API key                                   |
| X-CH-SIGN \*   | String  | HMAC-SHA256 signature in lowercase hexadecimal |
| X-CH-TS \*     | Integer | Unix timestamp in milliseconds                 |

#### Request Body

| Name             | Type   | Description                                                        |
| ---------------- | ------ | ------------------------------------------------------------------ |
| clientOrderId \* | String | The client order ID used for the preview.                          |
| previewId \*     | String | The 32-character lowercase hexadecimal ID returned by the preview. |
| confirmed \*     | String | Pass the string "true" only after the user confirms.               |

**Request example**

```json
{
  "clientOrderId": "sub_001",
  "previewId": "a123456789abcdef0123456789abcdef",
  "confirmed": "true"
}
```

#### 200: OK

```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "clientOrderId": "sub_001",
    "operation": "SUBSCRIBE",
    "status": "SUCCESS",
    "recordId": "9001",
    "productId": "10086",
    "coin": "USDT",
    "amount": "10"
  }
}
```

If the request times out or returns PROCESSING, query the original clientOrderId with operation set to SUBSCRIBE. Do not submit the same subscription under a new ID.

weight(IP/UID): 10

## Preview a redemption

**POST** `https://openapi.xxx.xx/sapi/v1/earn/savings/redeem/preview`

Specify either amount for a flexible position or fixedOrderId for a fixed-term position. The following example shows a fixed-term redemption. The preview is valid for 10 minutes, until expiresAt.

#### Headers

| Name           | Type    | Description                                    |
| -------------- | ------- | ---------------------------------------------- |
| X-CH-APIKEY \* | String  | Your API key                                   |
| X-CH-SIGN \*   | String  | HMAC-SHA256 signature in lowercase hexadecimal |
| X-CH-TS \*     | Integer | Unix timestamp in milliseconds                 |

#### Request Body

| Name             | Type   | Description                                                                                                        |
| ---------------- | ------ | ------------------------------------------------------------------------------------------------------------------ |
| clientOrderId \* | String | Unique client order ID, 1–64 characters. Use letters A–Z or a–z, digits, underscores and hyphens only.             |
| productId \*     | String | Positive integer ID returned by the product list.                                                                  |
| amount           | String | Required for flexible products. Enter a positive decimal string up to the redeemable amount. Omit for fixed terms. |
| fixedOrderId     | String | Required for a fixed-term position. Omit for a flexible position.                                                  |

**Request example**

```json
{
  "clientOrderId": "red_001",
  "productId": "10087",
  "fixedOrderId": "501"
}
```

#### 200: OK

```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "clientOrderId": "red_001",
    "operation": "REDEEM",
    "productId": "10087",
    "fixedOrderId": "501",
    "coin": "USDT",
    "amount": "50",
    "deduction": "0.2",
    "netAmount": "49.8",
    "status": "PREVIEWED",
    "previewId": "b123456789abcdef0123456789abcdef",
    "expiresAt": 1797200600000,
    "redeemPeriodDays": 1,
    "estimatedArrivalTime": 1797286400000
  }
}
```

Show the user the estimated interest deduction (deduction), net proceeds (netAmount), settlement period in days (redeemPeriodDays) and estimatedArrivalTime before confirmation.

**Flexible redemption request example**

```json
{
  "clientOrderId": "red_flex_001",
  "productId": "10086",
  "amount": "1"
}
```

weight(IP/UID): 10

## Confirm a redemption

**POST** `https://openapi.xxx.xx/sapi/v1/earn/savings/redeem`

Submit the identifiers from the redemption preview after the user confirms. Omit productId, amount and fixedOrderId.

#### Headers

| Name           | Type    | Description                                    |
| -------------- | ------- | ---------------------------------------------- |
| X-CH-APIKEY \* | String  | Your API key                                   |
| X-CH-SIGN \*   | String  | HMAC-SHA256 signature in lowercase hexadecimal |
| X-CH-TS \*     | Integer | Unix timestamp in milliseconds                 |

#### Request Body

| Name             | Type   | Description                                                        |
| ---------------- | ------ | ------------------------------------------------------------------ |
| clientOrderId \* | String | The client order ID used for the preview.                          |
| previewId \*     | String | The 32-character lowercase hexadecimal ID returned by the preview. |
| confirmed \*     | String | Pass the string "true" only after the user confirms.               |

**Request example**

```json
{
  "clientOrderId": "red_001",
  "previewId": "b123456789abcdef0123456789abcdef",
  "confirmed": "true"
}
```

#### 200: OK

```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "clientOrderId": "red_001",
    "operation": "REDEEM",
    "productId": "10087",
    "fixedOrderId": "501",
    "coin": "USDT",
    "amount": "50",
    "deduction": "0.2",
    "netAmount": "49.8",
    "status": "PROCESSING",
    "recordId": "9002"
  }
}
```

Fixed-term redemptions may take time to settle. If the status is PROCESSING, query the original clientOrderId with operation set to REDEEM.

weight(IP/UID): 10

## Get order status

**GET** `https://openapi.xxx.xx/sapi/v1/earn/savings/order`

Returns the current account’s order for the specified client ID and operation. This example shows the fixed-term redemption above after settlement.

#### Headers

| Name           | Type    | Description                                    |
| -------------- | ------- | ---------------------------------------------- |
| X-CH-APIKEY \* | String  | Your API key                                   |
| X-CH-SIGN \*   | String  | HMAC-SHA256 signature in lowercase hexadecimal |
| X-CH-TS \*     | Integer | Unix timestamp in milliseconds                 |

#### Query Parameters

| Name             | Type   | Description                         |
| ---------------- | ------ | ----------------------------------- |
| clientOrderId \* | String | The original client order ID.       |
| operation \*     | String | SUBSCRIBE or REDEEM. Use uppercase. |

#### 200: OK

```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "clientOrderId": "red_001",
    "operation": "REDEEM",
    "productId": "10087",
    "fixedOrderId": "501",
    "coin": "USDT",
    "amount": "50",
    "deduction": "0.2",
    "netAmount": "49.8",
    "status": "SUCCESS",
    "recordId": "9002"
  }
}
```

`GET /sapi/v1/earn/savings/order?clientOrderId=red_001&operation=REDEEM`

weight(IP/UID): 5

## Order status and retries

| Status     | Meaning                | Next step                                                                                  |
| ---------- | ---------------------- | ------------------------------------------------------------------------------------------ |
| PREVIEWED  | Awaiting confirmation  | Check expiresAt and obtain user approval before confirming.                                |
| PROCESSING | Settlement in progress | Keep checking the original order.                                                          |
| SUCCESS    | Completed              | Save recordId and reconcile the settlement.                                                |
| REJECTED   | Confirmation rejected  | Check reason. For TERMS\_CHANGED, preview the new terms and ask the user to confirm again. |
| EXPIRED    | Preview expired        | Create a new preview with a new client order ID.                                           |
| FAILED     | Operation failed       | Check the final result before starting a new operation.                                    |

For the same account and operation, reuse a clientOrderId only with the original product, amount and fixed-term order ID. If confirmation times out, query the order first. If it is still PREVIEWED and has not expired, retry the same confirmation body with a fresh timestamp and signature.

## Common error codes

| Code          | Meaning                      | Next step                                                                                                                                              |
| ------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 10005         | Permission denied            | Check the API key permissions, method and path.                                                                                                        |
| -1017         | Invalid request format       | Check the POST content type, length and encoding. Remove the query string.                                                                             |
| -1021 / -1023 | Invalid or missing timestamp | Synchronize the clock and sign again.                                                                                                                  |
| -1022 / -1024 | Invalid or missing signature | Check the exact query string and raw request body.                                                                                                     |
| -1132         | Invalid parameter            | Check the product, position, amount and preview ID.                                                                                                    |
| -2013         | Order not found              | Check the account, operation and client order ID.                                                                                                      |
| -2017         | Insufficient balance         | Check available funds and adjust the amount.                                                                                                           |
| -1020         | Operation not supported      | Check data.reason. PREVIEW\_EXPIRED indicates an expired preview. CLIENT\_ORDER\_CONFLICT indicates different parameters for the same client order ID. |
| -1006         | Busy or pending              | For BUSY or PENDING, check the original order before retrying.                                                                                         |

Use code, data.status and the reason fields to handle responses. The text in msg may vary by language.
