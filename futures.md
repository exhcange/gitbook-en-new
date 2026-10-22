# Futures

## Public

### Security: [None](/broken/pages/-MDoKoKWsdB2tB7aWQhZ#jie-kou-jian-quan-lei-xing)

Endpoints under **Public** section can be accessed freely without requiring any API-key or signatures

## &#x20;Test Connectivity

<mark style="color:blue;">`GET`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/ping`

&#x20;This endpoint checks connectivity to the host

{% tabs %}
{% tab title="200 " %}
```
{}
```
{% endtab %}
{% endtabs %}



## Check Server Time

<mark style="color:blue;">`GET`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/time`

{% tabs %}
{% tab title="200 " %}
```
{
    "serverTime":1607702400000,
    "timezone":Chinese standard time
}
```
{% endtab %}
{% endtabs %}

#### Response:

| name       | type   | example             | description      |
| ---------- | ------ | ------------------- | ---------------- |
| serverTime | long   | 1607702400000       | Server timestamp |
| timezone   | string | China standard time | Server time zone |

## Futures List

<mark style="color:blue;">`GET`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/contracts`

{% tabs %}
{% tab title="200 " %}
```
[
    {
        "symbol": "H-HT-USDT",
        "pricePrecision": 8,
        "side": 1,
        "maxMarketVolume": 100000,
        "multiplier": 6,
        "minOrderVolume": 1,
        "maxMarketMoney": 10000000,
        "type": "H",
        "maxLimitVolume": 1000000,
        "maxValidOrder": 20,
        "multiplierCoin": "HT",
        "minOrderMoney": 0.001,
        "maxLimitMoney": 1000000,
        "status": 1,
        "minLever": 1,
        "maxLever": 75,
        "openTakerFee":0.0002,
        "openMakerFee":0.0002,
        "closeTakerFee":0.0002,
        "closeMakerFee":0.0002
    }
]
```
{% endtab %}
{% endtabs %}

#### Response: <a href="#response-1" id="response-1"></a>

| name            | type   | example      | Description                                                                   |
| --------------- | ------ | ------------ | ----------------------------------------------------------------------------- |
| symbol          | string | `E-BTC-USDT` | Futures name                                                                  |
| status          | number | `1`          | Status（0：cannot trade，1：can trade                                             |
| type            | string | `S`          | Futures type, E: perpetual futures, S: test futures, others are mixed futures |
| side            | number | `1`          | Futures direction(backwards：0，1：forward)                                      |
| multiplier      | number | `0.5`        | Futures face value                                                            |
| multiplierCoin  | string | `BTC`        | Futures face value unit                                                       |
| pricePrecision  | number | `4`          | Precision of the price                                                        |
| minOrderVolume  | number | `10`         | Minimum order volume, the unit is "cont".                                     |
| minOrderMoney   | number | `10`         | Minimum order value                                                           |
| maxMarketVolume | number | `100000`     | Market price order maximum volume, the unit is "cont".                        |
| maxMarketMoney  | number | `100000`     | Market price order maximum value                                              |
| maxLimitVolume  | number | `100000`     | Limit price order maximum volume, the unit is "cont".                         |
| maxValidOrder   | number | `100000`     | Maximum valid order quantity                                                  |
| minLever        | number | `5`          | Minimum leverage multiplier                                                   |
| maxLever        | number | `5`          | Maximum leverage multiplier                                                   |
| openTakerFee    | number | `0.0002`     | Taker fee for opening a position                                              |
| openMakerFee    | number | `0.0002`     | Maker fee for opening a position                                              |
| closeTakerFee   | number | `0.0002`     | Taker fee for closing a position                                              |
| closeMakerFee   | number | `0.0002`     | Maker fee for closing a position                                              |

## Market <a href="#hang-qing-xiang-guan" id="hang-qing-xiang-guan"></a>

### Security: [None](https://exdocs.gitbook.io/v/general-info#jie-kou-jian-quan-lei-xing)​ <a href="#an-quan-lei-xing-none-1" id="an-quan-lei-xing-none-1"></a>

Market section can be accessed freely without requiring any API-key or signatures.

## Depth

<mark style="color:blue;">`GET`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/depth`

Market depth data &#x20;

#### Query Parameters

| Name         | Type    | Description                  |
| ------------ | ------- | ---------------------------- |
| limit        | integer | Default 100, Max 100         |
| contractName | string  | Futures Name E.g. E-BTC-USDT |

{% tabs %}
{% tab title="200 Successfully retrieve market depth data" %}
```java
{
  "bids": [
    [
      "3.90000000",   // price
      "431.00000000"  // quantity
    ],
    [
      "4.00000000",
      "431.00000000"
    ]
  ],
  "asks": [
    [
      "4.00000200",  // price
      "12.00000000"  // quantity
    ],
    [
      "5.10000000",
      "28.00000000"
    ]
  ]
}
```
{% endtab %}
{% endtabs %}



#### Response: <a href="#response-2" id="response-2"></a>

| name | type | example         | description              |
| ---- | ---- | --------------- | ------------------------ |
| time | long | `1595563624731` | Current Timestamp  (ms)  |
| bids | list | Look below      | Order book purchase info |
| asks | list | Look below      | Order book selling info  |

The fields bids and asks are lists of order book price level entries, sorted from best to worst.

| name | type  | example | description                               |
| ---- | ----- | ------- | ----------------------------------------- |
| ' '  | float | `131.1` | price level                               |
| ' '  | float | `2.3`   | Total order quantity for this price level |

## 24hrs ticker

<mark style="color:blue;">`GET`</mark> `https://futuersopenapi.xxx.xx/fapi/v1/ticker`

24 hour price change statistics

#### Query Parameters

| Name          | Type   | Description                  |
| ------------- | ------ | ---------------------------- |
| Contract name | string | Futures name E.g. E-BTC-USDT |

{% tabs %}
{% tab title="200 Successfully obtain ticker info" %}
```java
{
    "high": "9279.0301",
    "vol": "1302",
    "last": "9200",
    "low": "9279.0301",
    "rose": "0",
    "time": 1595563624731
}
```
{% endtab %}
{% endtabs %}

#### Response:

| name | type   | example         | description     |
| ---- | ------ | --------------- | --------------- |
| time | long   | `1595563624731` | Open time       |
| high | float  | `9900`          | Higher price    |
| low  | float  | `8800.34`       | Lower price     |
| last | float  | `8900`          | Newest price    |
| vol  | float  | `4999`          | Trade volume    |
| rose | string | +0.5            | Price variation |

## All market tickers&#x20;

<mark style="color:blue;">`GET`</mark> `https://futuersopenapi.xxx.xx/fapi/v1/ticker_all`&#x20;

{% tabs %}
{% tab title="200  Successfully retrieved ticker information" %}
```json
{"e_btcusdt":{"high": "9279.0301",
    "vol": "1302",
    "last": "9200",
    "low": "9279.0301",
    "rose": "0",
    "time": 1595563624731
},"e_ethusdt":{
    "high": "9279.0301",
    "vol": "1302",
    "last": "9200",
    "low": "9279.0301",
    "rose": "0",
    "time": 1595563624731
}}
```
{% endtab %}
{% endtabs %}

#### Response:

| name | type   | example         | description     |
| ---- | ------ | --------------- | --------------- |
| time | long   | `1595563624731` | Open time       |
| high | float  | `9900`          | Higher price    |
| low  | float  | `8800.34`       | Lower price     |
| last | float  | `8900`          | Newest price    |
| vol  | float  | `4999`          | Trade volume    |
| rose | string | +0.5            | Price variation |

## Get index/marked price

<mark style="color:blue;">`GET`</mark> `https://futuersopenapi.xxx.xx/fapi/v1/index`

#### Query Parameters

| Name         | Type   | Description                  |
| ------------ | ------ | ---------------------------- |
| contractName | string | Futures name E.g. E-BTC-USDT |
| limit        | string | Default 100, Max 100         |

{% tabs %}
{% tab title="200 " %}
```java
{
    "markPrice": 581.5,
    "indexPrice": 646.3933333333333,
    "lastFundingRate": 0.001,
    "contractName": "E-ETH-USDT",
    "time": 1608273554063
}
```
{% endtab %}
{% endtabs %}

#### **Response:**

| name              | type   | example      | Description       |
| ----------------- | ------ | ------------ | ----------------- |
| `indexPrice`      | float  | `0.055`      | Index price       |
| `markPrice`       | float  | `0.0578`     | Marked price      |
| `contractName`    | string | `E-BTC-USDT` | Contract name     |
| `lastFundingRate` | float  | `0.123`      | Current fund rate |

## Kline/charts data

<mark style="color:blue;">`GET`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/klines`

#### Query Parameters

| Name         | Type    | Description                                                                                               |
| ------------ | ------- | --------------------------------------------------------------------------------------------------------- |
| contractName | string  | Futures name E.g. E-BTC-USDT                                                                              |
| interval     | string  | K-line interval, identifies the sent value as: `1min`,`5min`,`15min`,`30min`,`1h`,`1day`,`1week`,`1month` |
| limit        | integer | Default 100, Max 300                                                                                      |

{% tabs %}
{% tab title="200 " %}
```java
[
    {
        "high": "6228.77",
        "vol": "111",
        "low": "6228.77",
        "idx": 1594640340,
        "close": "6228.77",
        "open": "6228.77"
    },
    {
        "high": "6228.77",
        "vol": "222",
        "low": "6228.77",
        "idx": 1587632160,
        "close": "6228.77",
        "open": "6228.77"
    },
    {
        "high": "6228.77",
        "vol": "333",
        "low": "6228.77",
        "idx": 1587632100,
        "close": "6228.77",
        "open": "6228.77"
    }
]
```
{% endtab %}
{% endtabs %}

#### **Response:**

| name    | type  | example         | description          |
| ------- | ----- | --------------- | -------------------- |
| `idx`   | long  | `1538728740000` | Start timestamp (ms） |
| `open`  | float | `36.00000`      | Open price           |
| `close` | float | `33.00000`      | Closing price        |
| `high`  | float | `36.00000`      | Max price            |
| `low`   | float | `30.00000`      | Min price            |
| `vol`   | float | `2456.111`      | Trade volume         |

## Trading <a href="#jiao-yi-xiang-guan" id="jiao-yi-xiang-guan"></a>

### Security: [TRADE](https://exdocs.gitbook.io/v/general-info#jie-kou-jian-quan-lei-xing)​ <a href="#an-quan-lei-xing-trade" id="an-quan-lei-xing-trade"></a>

&#x20;All interfaces under the transaction require [signature and API-key verification​](https://exdocs.gitbook.io/v/v/english/general-info#signed-trade-yu-userdata-endpoint-security)

## Order creation

<mark style="color:green;">`POST`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/order`

Creation of single new orders

#### Headers

| Name            | Type   | Description   |
| --------------- | ------ | ------------- |
| X-CH-TS         | string | Time stamp    |
| X-CH-APIKEY     | string | Your API-key  |
| X-CH-SIGN       | string | Signature     |
| futures-version | string | version:`101` |

#### Request Body

| Name          | Type   | Description                                                                                                         |
| ------------- | ------ | ------------------------------------------------------------------------------------------------------------------- |
| volume        | number | Order quantity                                                                                                      |
| price         | number | Order price                                                                                                         |
| orderUnit     | number | <p>order unit<br><code>1</code>(coin), <code>2</code>(cont) , <code>3</code>(value)<br>default : <code>2</code></p> |
| contractName  | string | Futures name E.g. `E-BTC-USDT`                                                                                      |
| type          | string | Order type, `LIMIT/MARKET`                                                                                          |
| side          | string | Trade direction, `BUY/SELL`                                                                                         |
| open          | string | Open balancing direction, `OPEN/CLOSE`                                                                              |
| positionType  | number | Hold-up position, `1 full position, 2 restrictive position`                                                         |
| clientOrderId | string | Client order identity, a string with length less than 32 bit                                                        |
| timeInForce   | string | <p>When the type is MARKET ,not need this<br><code>IOC, FOK, POST_ONLY</code></p>                                   |

{% tabs %}
{% tab title="200 " %}
```java
{
    "orderId": 256609229205684228
}
```
{% endtab %}
{% endtabs %}

#### Response:

| name    | type   | example              | description |
| ------- | ------ | -------------------- | ----------- |
| orderId | String | `256609229205684228` | Order ID    |

## Condition order creation

<mark style="color:green;">`POST`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/conditionOrder`

#### Headers

| Name            | Type   | Description    |
| --------------- | ------ | -------------- |
| X-CH-TS         | string | Time stamp     |
| X-CH-APIKEY     | string | Your API-key   |
| X-CH-SIGN       | string | Signature      |
| futures-version | string | version: `101` |

#### Request Body

| Name         | Type   | Description                                                                                                         |
| ------------ | ------ | ------------------------------------------------------------------------------------------------------------------- |
| volume       | number | Order quantity                                                                                                      |
| triggerType  | string | Trigger type `3UP/4DOWN`                                                                                            |
| triggerPrice | string | Trigger price                                                                                                       |
| positionType | number | Hold-up position, `1 full position, 2 restrictive position`                                                         |
| orderUnit    | number | <p>order unit<br><code>1</code>(coin), <code>2</code>(cont) , <code>3</code>(value)<br>default : <code>2</code></p> |
| open         | string | Open balancing direction, `OPEN/CLOSE`                                                                              |
| side         | string | Trade direction, `BUY/SELL`                                                                                         |
| type         | string | Order type, `LIMIT/MARKET`                                                                                          |
| contractName | string | Futures name E.g. `E-BTC-USDT`                                                                                      |
| price        | number | Order price                                                                                                         |

{% tabs %}
{% tab title="200: OK " %}
```javascript
{
     "orderId": 256609229205684228
}
```
{% endtab %}
{% endtabs %}

## Cancel order

<mark style="color:green;">`POST`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/cancel`

Speed limit rules: 20 times/ 2 seconds

#### Headers

| Name        | Type    | Description  |
| ----------- | ------- | ------------ |
| X-CH-SIGN   | string  | Signature    |
| X-CH-APIKEY | string  | Your API-key |
| X-CH-TS     | integer | Time stamp   |

#### Request Body

| Name         | Type   | Description                    |
| ------------ | ------ | ------------------------------ |
| contractName | string | Futures name E.g. `E-BTC-USDT` |
| orderId      | string | Order ID                       |

{% tabs %}
{% tab title="200 " %}
```java
{
    "orderId": 256609229205684228
}
```
{% endtab %}
{% endtabs %}

## Cancel all orders

<mark style="color:green;">`POST`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/cancel_all`

#### Headers

| Name        | Type    | Description   |
| ----------- | ------- | ------------- |
| X-CH-SIGN   | string  |  Signature    |
| X-CH-APIKEY | string  |  Your API-key |
| X-CH-TS     | integer |  Time stamp   |

#### Request Body

{% tabs %}
{% tab title="200 : OK A successful response has a code of 0, a code less than 0 indicates an error, and msg contains the reason for the error. " %}
```json
{ 
    "code": "0", 
    "msg": "成功", 
    "data": null 
}
```
{% endtab %}
{% endtabs %}

## Order details

<mark style="color:blue;">`GET`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/order`

#### Request Body

| Name           | Type   | Description |
| -------------- | ------ | ----------- |
| contractName\* | string |             |
| orderId\*      | string |             |
| clientOrderId  | string |             |

{% tabs %}
{% tab title="200 " %}
```
[
    {
       "side": "BUY",
       "executedQty": 0,
       "orderId": 259396989397942275,
       "price": 10000.0000000000000000,
       "origQty": 1.0000000000000000,
       "avgPrice": 0E-8,
       "transactTime": "1607702400000",
       "action": "OPEN",
       "contractName": "E-BTC-USDT",
       "type": "LIMIT",
       "status": "INIT",
       "tradeFee": 2.700,
       "realizedAmount": 10.8
    }
]


```
{% endtab %}
{% endtabs %}

#### Response:

| name             | type   | example              | description                                                                                                                                                                           |
| ---------------- | ------ | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `orderId`        | long   | `150695552109032492` | Order ID（system generated                                                                                                                                                             |
| `contractName`   | string | `E-BTC-USDT`         | Futures  name                                                                                                                                                                         |
| `price`          | float  | `10.5`               | Order price                                                                                                                                                                           |
| `origQty`        | float  | `10.5`               | Order quantity                                                                                                                                                                        |
| `executedQty`    | float  | `20`                 | Order quantity                                                                                                                                                                        |
| `avgPrice`       | float  | `10.5`               | Average transaction price                                                                                                                                                             |
| `symbol`         | string | `BHTUSDT`            | Coin pair name                                                                                                                                                                        |
| `status`         | string | `NEW`                | Order status. Possible values are：`NEW`(new order，not filled)、`PARTIALLY_FILLED`（partially filled）、`FILLED`（fully filled）、`CANCELLED`（already cancelled）and`REJECTED`（order rejected） |
| `side`           | string | `NEW`                | Order direction. Possible values can only be：BUY（buy long）and SELL（sell short）                                                                                                        |
| `action`         | string | `OPEN`               | `OPEN/CLOSE`                                                                                                                                                                          |
| `transactTime`   | long   | `1607702400000`      | Order creation time                                                                                                                                                                   |
| `tradeFee`       | float  | 2.9                  | order trade fee                                                                                                                                                                       |
| `realizedAmount` | float  | 10.6                 | order prfit                                                                                                                                                                           |

## Open order

<mark style="color:blue;">`GET`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/openOrders`

**Speed limit rules:**\
**Obtain open futures, the user's current order**

#### Query Parameters

| Name         | Type   | Description                                                                                                    |
| ------------ | ------ | -------------------------------------------------------------------------------------------------------------- |
| contractName | string | <p>If this field is not passed, all contracts will be queried.</p><p>Contract name <code>E-BTC-USDT</code></p> |

#### Headers

| Name        | Type    | Description  |
| ----------- | ------- | ------------ |
| X-CH-SIGN   | string  | signature    |
| X-CH-APIKEY | string  | Your API-key |
| X-CH-TS     | integer | time stamp   |

{% tabs %}
{% tab title="200 " %}
```java
[
    {
       "side": "BUY",
       "executedQty": 0,
       "orderId": 259396989397942275,
       "price": 10000.0000000000000000,
       "origQty": 1.0000000000000000,
       "avgPrice": 0E-8,
       "transactTime": "1607702400000",
       "action": "OPEN",
       "contractName": "E-BTC-USDT",
       "type": "LIMIT",
       "status": "INIT"
    }
]

```
{% endtab %}
{% endtabs %}

#### **Response:**

| name           | type   | example              | description                                                                                                                                                                           |
| -------------- | ------ | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `orderId`      | long   | `150695552109032492` | Order ID（system generated）                                                                                                                                                            |
| `contractName` | string | `E-BTC-USDT`         | Futures name                                                                                                                                                                          |
| `price`        | float  | `4765.29`            | Order price                                                                                                                                                                           |
| `origQty`      | float  | `1.01`               | Order quantity                                                                                                                                                                        |
| `executedQty`  | float  | `1.01`               | Filled orders quantity                                                                                                                                                                |
| `avgPrice`     | float  | `4754.24`            | Filled orders average price                                                                                                                                                           |
| `type`         | string | `LIMIT`              | Order type. Possible values can only be:`LIMIT`(limit price) and`MARKET`（market price）                                                                                                |
| `side`         | string | `BUY`                | Order direction. Possible values can only be：`BUY`（buy long）and `SELL`（sell short）                                                                                                    |
| `status`       | string | `NEW`                | Order status. Possible values are：`NEW`(new order，not filled)、`PARTIALLY_FILLED`（partially filled）、`FILLED`（fully filled）、`CANCELLED`（already cancelled）and`REJECTED`（order rejected） |
| `action`       | string | `OPEN`               | `OPEN/CLOSE`                                                                                                                                                                          |
| `transactTime` | long   | `1607702400000`      | Order creation time,                                                                                                                                                                  |

## order history

<mark style="color:green;">`POST`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/orderHistorical`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | string | signature    |
| X-CH-APIKEY | string | Your API-key |
| X-CH-TS     | string | time stamp   |

#### Request Body

| Name         | Type   | Description                          |
| ------------ | ------ | ------------------------------------ |
| contractName | string | Futures name E.g. E-BTC-USDT         |
| limit        | string | Lines per page, default 100, max 500 |
| fromId       | long   | Start retrieving from this Id        |

{% tabs %}
{% tab title="200: OK " %}
```javascript
[
    {
        "side":"BUY",
        "clientId":"0",
        "ctimeMs":1632903411000,
        "positionType":2,
        "orderId":777293886968070157,
        "avgPrice":41000,
        "openOrClose":"OPEN",
        "leverageLevel":26,
        "type":4,
        "closeTakerFeeRate":0.00065,
        "volume":2,
        "openMakerFeeRate":0.00025,
        "dealVolume":1,
        "price":41000,
        "closeMakerFeeRate":0.00025,
        "contractId":1,
        "ctime":"2021-09-29T16:16:51",
        "contractName":"E-BTC-USDT",
        "openTakerFeeRate":0.00065,
        "dealMoney":4.1,
        "status":4
    }
]
```
{% endtab %}
{% endtabs %}

## profit history

<mark style="color:green;">`POST`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/profitHistorical`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | string | signature    |
| X-CH-APIKEY | string | Your API-key |
| X-CH-TS     | string | time stamp   |

#### Request Body

| Name         | Type   | Description                                                                                                              |
| ------------ | ------ | ------------------------------------------------------------------------------------------------------------------------ |
| contractName | string | <p>Futures  name E.g. E-BTC-USDT<br>Defaults to all contracts if omitted</p>                                             |
| limit        | string | Lines per page, default 100, max 500                                                                                     |
| fromId       | long   | Start retrieving from this Id                                                                                            |
| startTime    | long   | timestemp (ms): 1735721190000                                                                                            |
| endTime      | long   | <p>timestemp (ms): 1735721190000 <br>startTime and endTime must be provided together，The query defaults to all time.</p> |

{% tabs %}
{% tab title="200: OK " %}
```javascript
[
    {
        "side":"SELL",
        "positionType":2,
        "tradeFee":-5.23575,
        "realizedAmount":0,
        "leverageLevel":26,
        "openPrice":44500,
        "settleProfit":0,
        "mtime":1632882739000,
        "shareAmount":0,
        "openEndPrice":44500,
        "closeProfit":-45,
        "volume":900,
        "contractId":1,
        "historyRealizedAmount":-50.23575,
        "ctime":1632882691000,
        "id":8764,
        "capitalFee":0
    }
]
```
{% endtab %}
{% endtabs %}



## Order record

<mark style="color:blue;">`GET`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/myTrades`

#### Query Parameters

| Name         | Type   | Description                          |
| ------------ | ------ | ------------------------------------ |
| contractName | string | Futures name E.g. E-BTC-USDT         |
| limit        | string | Lines per page, default 100, max 500 |
| fromId       | long   | Start retrieving from this tradeId   |

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | string | signature    |
| X-CH-APIKEY | string | Your API-key |
| X-CH-TS     | string | time stamp   |

{% tabs %}
{% tab title="200 " %}
```java
[
  {
    "symbol": "ETHBTC",
    "id": 100211,
    "bidId": 150695552109032492,
    "askId": 150695552109032493,
    "price": "4.00000100",
    "qty": "12.00000000",
    "time": 1499865549590,
    "isBuyer": true,
    "isMaker": false,
    "fee":"0.001"
  },...
]
```
{% endtab %}
{% endtabs %}

#### **Response:** <a href="#response-9" id="response-9"></a>

| name         | type    | example            | description                                         |
| ------------ | ------- | ------------------ | --------------------------------------------------- |
| symbol       | string  | ETHBTC             | Coin name(trade pair)                               |
| tradeId      | number  | 28457              | Trade ID                                            |
| bidId        | long    | 150695552109032492 | Buyer order ID                                      |
| askId        | long    | 150695552109032493 | Seller order ID                                     |
| bidUserId    | integer | 10024              | Buyer user ID                                       |
| askUserId    | integer | 10025              | Seller user ID                                      |
| price        | float   | 4.01               | Filled price                                        |
| qty          | float   | 12                 | Trade quantity                                      |
| amount       | float   | 5.38               | Filled amount                                       |
| time         | number  | 1499865549590      | Trade time stamp                                    |
| fee          | number  | 0.001              | Trading fees                                        |
| side         | string  | buy                | Current order direction BUY purchase, SELL  selling |
| contractName | string  | E-BTC-USDT         | Futures name                                        |
| isMaker      | boolean | true               | is it maker?                                        |
| isBuyer      | boolean | true               | is it buyer?                                        |

## Change Position Mode

<mark style="color:green;">`POST`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/edit_user_position_model`&#x20;

#### Headers

| Name        | Type    | Description   |
| ----------- | ------- | ------------- |
| X-CH-SIGN   | string  |  signature    |
| X-CH-APIKEY | string  |  Your API-key |
| X-CH-TS     | integer |  time stamp   |

**Request Body**

| Name                                            | Type    | Description                                                        |
| ----------------------------------------------- | ------- | ------------------------------------------------------------------ |
| contractName<mark style="color:red;">\*</mark>  | string  | Futures name `E-BTC-USDT`                                          |
| positionModel<mark style="color:red;">\*</mark> | integer | Position Mode (1. Net Position 2. Two-way Position) - Enter 1 or 2 |

{% tabs %}
{% tab title="200 : OK Success, code is 0. A code less than 0 indicates an error, and msg provides the reason for the error." %}
```java
{ 
    "code": "0", 
    "msg": "成功", 
    "data": null 
}
```
{% endtab %}
{% endtabs %}

## Change Margin Mode

<mark style="color:green;">`POST`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/edit_user_margin_model`&#x20;

#### Headers

| Name        | Type    | Description   |
| ----------- | ------- | ------------- |
| X-CH-SIGN   | string  |  signature    |
| X-CH-APIKEY | string  |  Your API-key |
| X-CH-TS     | integer |  time stamp   |

**Request Body**

| Name                                           | Type    | Description                                                     |
| ---------------------------------------------- | ------- | --------------------------------------------------------------- |
| contractName<mark style="color:red;">\*</mark> | string  | Futures name `E-BTC-USDT`                                       |
| marginModel<mark style="color:red;">\*</mark>  | integer | Margin Mode (1. Cross Margin 2. Isolated Margin) - Enter 1 or 2 |

{% tabs %}
{% tab title="200 : OK Success, code is 0. A code less than 0 indicates an error, and msg provides the reason for the error." %}
```java
{ 
    "code": "0", 
    "msg": "成功", 
    "data": null 
}
```
{% endtab %}
{% endtabs %}

## Adjust Position Margin

<mark style="color:green;">`POST`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/edit_position_margin`

#### Headers

| Name        | Type    | Description   |
| ----------- | ------- | ------------- |
| X-CH-SIGN   | string  |  signature    |
| X-CH-APIKEY | string  |  Your API-key |
| X-CH-TS     | integer |  time stamp   |

**Request Body**

| Name                                         | Type    | Description   |
| -------------------------------------------- | ------- | ------------- |
| positionId<mark style="color:red;">\*</mark> | integer | Position id   |
| amount<mark style="color:red;">\*</mark>     | number  | Adjust Amount |

{% tabs %}
{% tab title="200 : OK Success, code is 0. A code less than 0 indicates an error, and msg provides the reason for the error." %}
```java
{ 
    "code": "0", 
    "msg": "成功", 
    "data": null 
}
```
{% endtab %}
{% endtabs %}

## Change Leverage Ratio

<mark style="color:green;">`POST`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/edit_lever`&#x20;

#### Headers

| Name        | Type    | Description   |
| ----------- | ------- | ------------- |
| X-CH-SIGN   | string  |  signature    |
| X-CH-APIKEY | string  |  Your API-key |
| X-CH-TS     | integer |  time stamp   |

**Request Body**

| Name                                           | Type    | Description                                  |
| ---------------------------------------------- | ------- | -------------------------------------------- |
| contractName<mark style="color:red;">\*</mark> | string  | Futures name `E-BTC-USDT`                    |
| nowLevel<mark style="color:red;">\*</mark>     | integer | The leverage ratio to be modified, e.g., 50. |

{% tabs %}
{% tab title="200 : OK Success, code is 0. A code less than 0 indicates an error, and msg provides the reason for the error." %}
```java
{ 
    "code": "0", 
    "msg": "成功", 
    "data": null 
}
```
{% endtab %}
{% endtabs %}

## Account <a href="#zhang-hu" id="zhang-hu"></a>

### Security: [USER\_DATA](https://exdocs.gitbook.io/v/general-info#jie-kou-jian-quan-lei-xing)​ <a href="#an-quan-lei-xing-userdata" id="an-quan-lei-xing-userdata"></a>

All interfaces under the account require [signature and API-key verification​](https://exdocs.gitbook.io/v/v/english/general-info#signed-trade-yu-userdata-endpoint-security)

## Account info

<mark style="color:blue;">`GET`</mark> `https://futuresopenapi.xxx.com /fapi/v1/account`

#### Headers

| Name        | Type    | Description  |
| ----------- | ------- | ------------ |
| X-CH-SIGN   | string  | Signature    |
| X-CH-APIKEY | string  | Your API-key |
| X-CH-TS     | integer | time stamp   |

{% tabs %}
{% tab title="200 " %}
```java
{
    "account": [
        {
            "marginCoin": "USDT",
            "accountNormal": 999.5606,
            "accountLock": 23799.5017,
            "partPositionNormal": 9110.7294,
            "totalPositionNormal": 0,
            "achievedAmount": 4156.5072,
            "unrealizedAmount": 650.6385,
            "totalMarginRate": 0,
            "totalEquity": 99964804.560,
            "partEquity": 13917.8753,
            "totalCost": 0,
            "sumMarginRate": 873.4608,
            "positionVos": [
                {
                    "contractId": 1,
                    "contractName": "E-BTC-USDT",
                    "contractSymbol": "BTC-USDT",
                    "positions": [
                        {
                            "id": 13603,
                            "uid": 10023,
                            "contractId": 1,
                            "positionType": 2,
                            "side": "BUY",
                            "volume": 69642.0,
                            "openPrice": 11840.2394,
                            "avgPrice": 11840.3095,
                            "closePrice": 12155.3005,
                            "leverageLevel": 24,
                            "holdAmount": 7014.2111,
                            "closeVolume": 40502.0,
                            "pendingCloseVolume": 0,
                            "realizedAmount": 8115.9125,
                            "historyRealizedAmount": 1865.3985,
                            "tradeFee": -432.0072,
                            "capitalFee": 2891.2281,
                            "closeProfit": 8117.6903,
                            "shareAmount": 0.1112,
                            "freezeLock": 0,
                            "status": 1,
                            "ctime": "2020-12-11T17:42:10",
                            "mtime": "2020-12-18T20:35:43",
                            "brokerId": 21,
                            "marginRate": 0.2097,
                            "reducePrice": 9740.8083,
                            "returnRate": 0.3086,
                            "unRealizedAmount": 2164.5289,
                            "openRealizedAmount": 2165.0173,
                            "positionBalance": 82458.2839,
                            "settleProfit": 0.4883,
                            "indexPrice": 12151.1175,
                            "keepRate": 0.005,
                            "maxFeeRate": 0.0025
                        }
                    ]
                }
            ]
        }
    ]
}
```
{% endtab %}
{% endtabs %}

#### Response: <a href="#response-10" id="response-10"></a>

| name      | type | description        |
| --------- | ---- | ------------------ |
| `account` | `[]` | Balance collection |

`account` field:

| name                | type   | example | description                        |
| ------------------- | ------ | ------- | ---------------------------------- |
| marginCoin          | string | USDT    | Margin coin                        |
| accountNormal       | float  | 10.05   | Balance account                    |
| accountLock         | float  | 10.07   | Margin frozen account              |
| partPositionNormal  | float  | 10.07   | Restricted position margin balance |
| totalPositionNormal | float  | 10.07   | Full position initial margin       |
| achievedAmount      | float  | 10.07   | Profit and losses occurred         |
| unrealizedAmount    | float  | 10.05   | Unfilled profit and losses         |
| totalMarginRate     | float  | 10.05   | Full position margin rate          |
| totalEquity         | float  | 10.07   | Full position equity               |
| partEquity          | float  | 10.07   | Restricted position equity         |
| totalCost           | float  | 10.07   | Full position costs                |
| sumMarginRate       | float  | 10.07   | All accounts margin rate           |
| positionVos         | \[ ]   | ​       | Position contract record           |

`positionVos` field:

| name           | type    | example    | description        |
| -------------- | ------- | ---------- | ------------------ |
| contractId     | integer | 2          | Futures  id        |
| contractName   | string  | E-BTC-USDT | Futures  name      |
| contractSymbol | string  | BTC-USDT   | Futures  coin pair |
| positions      | \[ ]    | ​          | Position details   |

`positions` field:

| name                  | type    | example | description                                                               |
| --------------------- | ------- | ------- | ------------------------------------------------------------------------- |
| id                    | integer | 2       | Position id                                                               |
| uid                   | integer | 10023   | User ID                                                                   |
| positionType          | integer | 1       | Hold position type(1 full，2 restrictive)                                  |
| side                  | string  | SELL    | Hold position direction BUY sell long, SELL buy short                     |
| volume                | integer | 1       | Hold quantity,the unit is "sheet".                                        |
| openPrice             | float   | 1.05    | Open position price                                                       |
| avgPrice              | float   | 1.05    | Hold average price                                                        |
| closePrice            | float   | 1.05    | Balancing average price                                                   |
| leverageLevel         | integer | 1       | Leverage multiple                                                         |
| holdAmount            | float   | 1.05    | Hold position margin                                                      |
| closeVolume           | integer | 1       | Balanced quantity                                                         |
| pendingCloseVolume    | integer | 1       | The number of pending closing orders                                      |
| realizedAmount        | float   | 1.05    | Profit and losses occurred                                                |
| historyRealizedAmount | float   | 1.05    | Historic accumulated profit and losses                                    |
| tradeFee              | float   | 1.05    | Trading fees                                                              |
| capitalFee            | float   | 1.05    | Capital costs                                                             |
| closeProfit           | float   | 1.05    | Balancing profit and loss                                                 |
| shareAmount           | float   | 1.05    | Amount to share                                                           |
| freezeLock            | integer | 0       | Position freeze status: 0 normal, 1 liquidation freeze, 2 delivery freeze |
| status                | integer | 0       | Position effectiveness，0 ineffective 1 effective                          |
| ctime                 | time    | ​       | Creation time                                                             |
| mtime                 | time    | ​       | Update time                                                               |
| brokerId              | integer | 1023    | Client id                                                                 |
| lockTime              | time    | ​       | liquidation lock time                                                     |
| marginRate            | float   | 1.05    | Margin rate                                                               |
| reducePrice           | float   | 1.05    | Price reduction                                                           |
| returnRate            | float   | 1.05    | Return rate (profit rate)                                                 |
| unRealizedAmount      | float   | 1.05    | Unfilled profit and losses                                                |
| openRealizedAmount    | float   | 1.05    | Open position unfilled  profit and losses                                 |
| positionBalance       | float   | 1.05    | Position value                                                            |
| indexPrice            | float   | 1.05    | Newest marked price                                                       |
| keepRate              | float   | 1.05    | Scaled minimum kept margin rate                                           |
| maxFeeRate            | float   | 1.05    | <p>Balancing maximum fees rate<br></p>                                    |

## Account Holding Positions

<mark style="color:blue;">`GET`</mark> `https://futuresopenapi.xxx.com /fapi/v1/hold_positions`

#### Headers

| Name        | Type    | Description  |
| ----------- | ------- | ------------ |
| X-CH-SIGN   | string  | Signature    |
| X-CH-APIKEY | string  | Your API-key |
| X-CH-TS     | integer | time stamp   |

{% tabs %}
{% tab title="200 " %}
```java
{
  "positions": [
    {
      "id": 123456,
      "contractId": 1,
      "contractName": "E-BTC-USDT",
      "contractOtherName": "BTCUSDT",
      "positionSide": "BUY",
      "positionType": 1,
      "leverage": 10,
      "positionVolume": 10,
      "canCloseVolume": 7,
      "openPrice": 65000,
      "avgPrice": 65050,
      "holdAmount": 65,
      "realizedAmount": 2.5,
      "ctime": "2026-10-22T10:00:00",
      "mtime": "2026-10-22T10:30:00"
    }
  ]
}
```
{% endtab %}
{% endtabs %}

#### Response: <a href="#response-10" id="response-10"></a>

| name              | type   | description               |
| ----------------- | ------ | ------------------------- |
| `positions`       | `[]`   | Positions collection      |
| id                | number | Positions Id              |
| contractId        | number | position contract id      |
| contractName      | String | contract name             |
| contractOtherName | String | contract other name       |
| positionSide      | String | position side             |
| positionType      | String | position type             |
| leverage          | number | leverage                  |
| positionVolume    | number | position volume           |
| canCloseVolume    | number | position can close volume |
| openPrice         | number | open price                |
| avgPrice          | number | position avger price      |
| holdAmount        | number | position hold amount      |
| realizedAmount    | number | position realized amount  |
| ctime             | time   | position create time      |
| mtime             | time   | position update time      |



## Kol Account info

<mark style="color:blue;">`GET`</mark> `https://futuresopenapi.xxx.com /fapi/v1/kol_account`

#### Headers

| Name        | Type    | Description  |
| ----------- | ------- | ------------ |
| X-CH-SIGN   | string  | Signature    |
| X-CH-APIKEY | string  | Your API-key |
| X-CH-TS     | integer | time stamp   |

{% tabs %}
{% tab title="200 " %}
```java
{
    "account": [
        {
            "marginCoin": "USDT",
            "accountNormal": 999.5606,
            "accountLock": 23799.5017,
            "partPositionNormal": 9110.7294,
            "totalPositionNormal": 0,
            "achievedAmount": 4156.5072,
            "unrealizedAmount": 650.6385,
            "totalMarginRate": 0,
            "totalEquity": 99964804.560,
            "partEquity": 13917.8753,
            "totalCost": 0,
            "sumMarginRate": 873.4608,
            "positionVos": [
                {
                    "contractId": 1,
                    "contractName": "E-BTC-USDT",
                    "contractSymbol": "BTC-USDT",
                    "positions": [
                        {
                            "id": 13603,
                            "uid": 10023,
                            "contractId": 1,
                            "positionType": 2,
                            "side": "BUY",
                            "volume": 69642.0,
                            "openPrice": 11840.2394,
                            "avgPrice": 11840.3095,
                            "closePrice": 12155.3005,
                            "leverageLevel": 24,
                            "holdAmount": 7014.2111,
                            "closeVolume": 40502.0,
                            "pendingCloseVolume": 0,
                            "realizedAmount": 8115.9125,
                            "historyRealizedAmount": 1865.3985,
                            "tradeFee": -432.0072,
                            "capitalFee": 2891.2281,
                            "closeProfit": 8117.6903,
                            "shareAmount": 0.1112,
                            "freezeLock": 0,
                            "status": 1,
                            "ctime": "2020-12-11T17:42:10",
                            "mtime": "2020-12-18T20:35:43",
                            "brokerId": 21,
                            "marginRate": 0.2097,
                            "reducePrice": 9740.8083,
                            "returnRate": 0.3086,
                            "unRealizedAmount": 2164.5289,
                            "openRealizedAmount": 2165.0173,
                            "positionBalance": 82458.2839,
                            "settleProfit": 0.4883,
                            "indexPrice": 12151.1175,
                            "keepRate": 0.005,
                            "maxFeeRate": 0.0025
                        }
                    ]
                }
            ]
        }
    ]
}
```
{% endtab %}
{% endtabs %}

#### Response: <a href="#response-10" id="response-10"></a>

| name      | type | description        |
| --------- | ---- | ------------------ |
| `account` | `[]` | Balance collection |

`account` field:

| name                | type   | example | description                        |
| ------------------- | ------ | ------- | ---------------------------------- |
| marginCoin          | string | USDT    | Margin coin                        |
| accountNormal       | float  | 10.05   | Balance account                    |
| accountLock         | float  | 10.07   | Margin frozen account              |
| partPositionNormal  | float  | 10.07   | Restricted position margin balance |
| totalPositionNormal | float  | 10.07   | Full position initial margin       |
| achievedAmount      | float  | 10.07   | Profit and losses occurred         |
| unrealizedAmount    | float  | 10.05   | Unfilled profit and losses         |
| totalMarginRate     | float  | 10.05   | Full position margin rate          |
| totalEquity         | float  | 10.07   | Full position equity               |
| partEquity          | float  | 10.07   | Restricted position equity         |
| totalCost           | float  | 10.07   | Full position costs                |
| sumMarginRate       | float  | 10.07   | All accounts margin rate           |
| positionVos         | \[ ]   | ​       | Position contract record           |

`positionVos` field:

| name           | type    | example    | description        |
| -------------- | ------- | ---------- | ------------------ |
| contractId     | integer | 2          | Futures  id        |
| contractName   | string  | E-BTC-USDT | Futures  name      |
| contractSymbol | string  | BTC-USDT   | Futures  coin pair |
| positions      | \[ ]    | ​          | Position details   |

`positions` field:

| name                  | type    | example | description                                                               |
| --------------------- | ------- | ------- | ------------------------------------------------------------------------- |
| id                    | integer | 2       | Position id                                                               |
| uid                   | integer | 10023   | User ID                                                                   |
| positionType          | integer | 1       | Hold position type(1 full，2 restrictive)                                  |
| side                  | string  | SELL    | Hold position direction BUY sell long, SELL buy short                     |
| volume                | integer | 1       | Hold quantity,the unit is "sheet".                                        |
| openPrice             | float   | 1.05    | Open position price                                                       |
| avgPrice              | float   | 1.05    | Hold average price                                                        |
| closePrice            | float   | 1.05    | Balancing average price                                                   |
| leverageLevel         | integer | 1       | Leverage multiple                                                         |
| holdAmount            | float   | 1.05    | Hold position margin                                                      |
| closeVolume           | integer | 1       | Balanced quantity                                                         |
| pendingCloseVolume    | integer | 1       | The number of pending closing orders                                      |
| realizedAmount        | float   | 1.05    | Profit and losses occurred                                                |
| historyRealizedAmount | float   | 1.05    | Historic accumulated profit and losses                                    |
| tradeFee              | float   | 1.05    | Trading fees                                                              |
| capitalFee            | float   | 1.05    | Capital costs                                                             |
| closeProfit           | float   | 1.05    | Balancing profit and loss                                                 |
| shareAmount           | float   | 1.05    | Amount to share                                                           |
| freezeLock            | integer | 0       | Position freeze status: 0 normal, 1 liquidation freeze, 2 delivery freeze |
| status                | integer | 0       | Position effectiveness，0 ineffective 1 effective                          |
| ctime                 | time    | ​       | Creation time                                                             |
| mtime                 | time    | ​       | Update time                                                               |
| brokerId              | integer | 1023    | Client id                                                                 |
| lockTime              | time    | ​       | liquidation lock time                                                     |
| marginRate            | float   | 1.05    | Margin rate                                                               |
| reducePrice           | float   | 1.05    | Price reduction                                                           |
| returnRate            | float   | 1.05    | Return rate (profit rate)                                                 |
| unRealizedAmount      | float   | 1.05    | Unfilled profit and losses                                                |
| openRealizedAmount    | float   | 1.05    | Open position unfilled  profit and losses                                 |
| positionBalance       | float   | 1.05    | Position value                                                            |
| indexPrice            | float   | 1.05    | Newest marked price                                                       |
| keepRate              | float   | 1.05    | Scaled minimum kept margin rate                                           |
| maxFeeRate            | float   | 1.05    | <p>Balancing maximum fees rate<br></p>                                    |



## Account transaction info

<mark style="color:blue;">`POST`</mark> `https://futuresopenapi.xxx.com/fapi/v1/get_user_transaction`&#x20;

| Name        | Type    | Description  |
| ----------- | ------- | ------------ |
| X-CH-SIGN   | string  | Signature    |
| X-CH-APIKEY | string  | Your API-key |
| X-CH-TS     | integer | time stamp   |

**Request Body**

| Name                                        | Type    | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ------------------------------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| beginTime<mark style="color:red;">\*</mark> | string  | <p>Necessary parameter start time</p><p>Pass in the timestamp</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| endTime<mark style="color:red;">\*</mark>   | string  | <p>Necessary parameter end time</p><p>Pass in the timestamp</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| symbol<mark style="color:red;">\*</mark>    | string  | <p>The required parameter is to query the type of margin for the transaction flow<br><code>USDT</code>、<code>EXUSD</code>、<code>DOGE</code></p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| page                                        | integer | The current page, defaulting to 1.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| limit                                       | integer | The number of data displayed per page is 200 by default and 200 by maximum                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| assetType                                   | integer | <p>Query account type</p><p>Default is 0: Main account</p><p>1: Bring the order account number</p><p>2: Follow the order account</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| langKey                                     | string  | <p>The language type of the returned data</p><p>The default is: <code>en_US</code> English </p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| type                                        | string  | <p>Without passing this parameter, all transaction scenarios will be queried by default</p><p>1: "into", "2: transfer", "more than 3: clearing storehouse", "4: settlement short positions", "5: capital cost", "6: open warehouse fee", "7: unwind fees", 8: "share", "9: poundage is divided into", "give 10: a gold", "give 11: a gold recovery", "12: public and private transfer", "13: unwinding of profit and loss", "KOL transfer 18: application", "19: take single reducing balance", "20: single add balance", "21: documentary decrease balance", "22: documentary add balance", "2 3: with single into 24: ", "take a single transfer", "25: documentary into", "26: documentary transfer", "27: FenRun", "28: merchants risk reserve is divided into"</p> |

#### **Response:**

| Name              | Type   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ----------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id                | number | Transaction ID                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| contractOtherName | String | contractOtherName                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ctimeMillis       | number | The transaction generates timestamps                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| type              | String | Currently supported query flow types: 1: "into", "2: transfer", "more than 3: clearing storehouse", "4: settlement short positions", "5: capital cost", "6: open warehouse fee", "7: unwind fees", 8: "share", "9: poundage is divided into", "give 10: a gold", "give 11: a gold recovery", "12: public and private transfer", "13: unwinding of profit and loss", "KOL transfer 18: application", "19: take single reducing balance", "20: single add balance", "21: documentary decrease balance", "22: documentary add balance", "2 3: with single into 24: ", "take a single transfer", "25: documentary into", "26: documentary transfer", "27: FenRun", "28: merchants risk reserve is divided into" |
| ctime             | String | Transaction time                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| amount            | number | Transaction amount                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| afterBalance      | number | The account balance after the transfer of funds                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| scene             | number | Transaction scene id                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| page              | number | current page                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| limit             | number | page size                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| count             | number | transaction number                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |



## &#x20;**Lead Trader Single Order (Open/Close Position)**

\
<mark style="color:blue;">POST</mark> [<mark style="color:$info;">https://futuresopenapi.xxx.xx/fapi/v1/kol\_order</mark>](https://futuresopenapi.xxx.xx/fapi/v1/kol_order)

| Name            | Type   | Description                   |
| --------------- | ------ | ----------------------------- |
| X-CH-TS         | string | Timestamp                     |
| X-CH-APIKEY     | string | Your API-KEY                  |
| X-CH-SIGN       | string | Signature                     |
| futures-version | string | Version number: 101, required |

**Request Body**

| Name             | Type    | Description                                                                  | Required                                           |
| ---------------- | ------- | ---------------------------------------------------------------------------- | -------------------------------------------------- |
| volume           | number  | Order quantity                                                               | Yes                                                |
| price            | number  | Order price                                                                  | No, required when type=LIMIT                       |
| orderUnit        | number  | Order unit, 1 (coin), 2 (contract), 3 (value). Default unit: 2               | No, default: 2                                     |
| contractName     | string  | Contract name, e.g., E-BTC-USDT                                              | Yes                                                |
| type             | string  | Order type, LIMIT/MARKET                                                     | Yes                                                |
| side             | string  | Trade direction, BUY/SELL                                                    | Yes                                                |
| open             | string  | Open/close direction, OPEN/CLOSE                                             | Yes                                                |
| positionType     | number  | Position type, 1 Cross / 2 Isolated                                          | Yes                                                |
| clientOrderId    | string  | Client order identifier, string of less than 32 characters                   | No                                                 |
| timeInForce      | string  | Time in force, not required for market orders. Options: IOC, FOK, POST\_ONLY | No                                                 |
| leverageLevel    | number  | Leverage                                                                     | No / Default is the lead trader account's leverage |
| triggerPrice     | string  | Trigger price                                                                | No                                                 |
| isConditionOrder | Boolean | Whether it is a conditional order                                            | No, default false                                  |

**Response**

json

```
{
    "code": 0,
    "msg": "success",
    "data": {
        "orderId": 256609229205684228 // Order ID
    }
}
```

## **Lead Trader Assets**

\
<mark style="color:blue;">GET</mark>  [<mark style="color:$info;">https://futuresopenapi.xxx.xx/fapi/v1/kol\_balance</mark>](https://futuresopenapi.xxx.xx/fapi/v1/kol_balance)

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-TS     | string | Timestamp    |
| X-CH-APIKEY | string | Your API-KEY |
| X-CH-SIGN   | string | Signature    |

**Request Body**\
None

**Response**\
Example:

json

```
{
    "code": "0",
    "msg": "Success",
    "data": [
        {
            "coin": "USDT",
            "originCoin": "USDT",
            "marginBalance": 2000.0,
            "canAmount": 103385.267,
            "precision": 3,
            "minMarginAmount": 20.0,
            "maxMarginAmount": 100000.0,
            "minFollowAmount": 100.0,
            "maxFollowAmount": 5000.0,
            "minEveryAmount": 100.0,
            "maxEveryAmount": 5000.0,
            "maxCanAddAmount": 98000.0,
            "maxCanSubAmount": 1980.0,
            "usdtAmount": 2000.0,
            "isHold": 0
        }
    ],
    "msgData": null,
    "succ": true
}
```

**Data Structure:**

| Level | Field Path         | Type   | Description                                                   | Example Value |
| ----- | ------------------ | ------ | ------------------------------------------------------------- | ------------- |
| 1     | code               | string | Response status code                                          | "0"           |
| 1     | msg                | string | Response message                                              | "Success"     |
| 1     | data               | array  | Data list                                                     | \[...]        |
| 2     | └─ data\[0]        | object | First data object                                             | {...}         |
| 3     | ├─ coin            | string | Coin name                                                     | "USDT"        |
| 3     | ├─ originCoin      | string | Original coin name                                            | "USDT"        |
| 3     | ├─ marginBalance   | number | Lead trader account margin balance                            | 2000          |
| 3     | ├─ canAmount       | number | Master account available quantity / available position amount | 103385.267    |
| 3     | ├─ precision       | number | Precision (number of decimal places)                          | 3             |
| 3     | ├─ minMarginAmount | number | Minimum margin amount                                         | 20            |
| 3     | ├─ maxMarginAmount | number | Maximum margin amount                                         | 100000        |
| 3     | ├─ minFollowAmount | number | Minimum copy trading amount                                   | 100           |
| 3     | ├─ maxFollowAmount | number | Maximum copy trading amount                                   | 5000          |
| 3     | ├─ minEveryAmount  | number | Minimum amount per operation                                  | 100           |
| 3     | ├─ maxEveryAmount  | number | Maximum amount per operation                                  | 5000          |
| 3     | ├─ maxCanAddAmount | number | Maximum additional amount available                           | 98000         |
| 3     | ├─ maxCanSubAmount | number | Maximum reduction amount available                            | 1980          |
| 3     | ├─ usdtAmount      | number | USDT equivalent amount                                        | 2000          |
| 3     | └─ isHold          | number | Whether held (0-No, 1-Yes)                                    | 0             |



## KOL History Orders

`POST` `https://futuresopenapi.xxx.xx/fapi/v1/kol_history_orders`

**Headers**

| Name        | Type    | Description   |
| ----------- | ------- | ------------- |
| X-CH-SIGN   | string  |  Signature    |
| X-CH-APIKEY | string  |  Your API-key |
| X-CH-TS     | integer | Timestamp     |

**Request Body**

| Name         | type   | Description                                                                                                                              |
| ------------ | ------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| contractName | String | Contract name or alias of the contract, with the contract name taking precedence                                                         |
| status       | String | <p>order states: FILLED (fully executed), CANCELED (canceled), EXPIRED (abnormal/expired order).<br>Defaults to querying all states.</p> |
| page         | number | Integer; default is 1.                                                                                                                   |
| limit        | number | Integer; default is 100, maximum 1000.                                                                                                   |
| beginTime    | number | Start time (timestamp).                                                                                                                  |
| endTime      | number | End time (timestamp).                                                                                                                    |

eg.

```json
{
    "contractName": "ETHUSDT",
    "page": 1,
    "limit": 100,
    "beginTime": 1763606659000,
    "endTime": 1763608077000,
    "status": "CANCELED"
}
```

**Response:**

{% code title="200:OK" %}
```json
{
    "count": 1,
    "orderList": [
        {
            "side": "BUY",                // Order side: BUY = long, SELL = short
            "orderId": 3018790383550431319, // Order ID
            "clientId": "kol_547915",
            "avgPrice": 1842.33007463,     // Average fill price
            "tradeFee": 3.1105900980000000, // Trading fee
            "realizedAmount": 0E-16,        // Realized PnL
            "leverageLevel": 5,             // Leverage multiplier
            "type": "MARKET",               // Order price type: MARKET or LIMIT
            "mtime": 1763607594000,         // Order last-updated time
            "volume": 2000.0000000000000000, // Order quantity (in contracts)
            "remainQty": 794.0000000000000000, // Remaining unfilled quantity
            "dealVolume": 1206,             // Filled quantity
            "action": "OPEN",               // Position action: OPEN or CLOSE
            "ctime": 1763607581000,         // Order creation time
            "contractName": "ETHUSDT",      // Contract name
            "timeInForce": "",              // Limit-order TIF: IOC, FOK, or POST_ONLY
            "status": "CANCELED"            // Order status
        }
    ]
}
```
{% endcode %}



## KOL Current Orders

`POST` `https://futuresopenapi.xxx.xx/fapi/v1/kol_current_orders`&#x20;

**Headers**

| Name        | Type    | Description   |
| ----------- | ------- | ------------- |
| X-CH-SIGN   | string  | Signature     |
| X-CH-APIKEY | string  |  Your API-key |
| X-CH-TS     | integer | Timestamp     |

**Request Body**

| Name         | type   | Description                                                                      |
| ------------ | ------ | -------------------------------------------------------------------------------- |
| contractName | String | Contract name or alias of the contract, with the contract name taking precedence |
| page         | number | Integer; default is 1.                                                           |
| limit        | number | Integer; default is 100, maximum 1000.                                           |

eg.

```json
{
    "contractName": "ETHUSDT",
    "page": 1,
    "limit": 100
}
```

**Response**

{% code title="200:OK" %}
```json
{
    "count": 1,
    "orderList": [
        {
            "side": "BUY",                 // Order side: BUY = long, SELL = short
            "orderId": 3018790383550431319, // Order ID
            "clientId": "kol_547915",
            "avgPrice": 0,                 // Average fill price
            "tradeFee": 0,                 // Trading fee
            "realizedAmount": 0,           // Realized PnL
            "leverageLevel": 10,           // Leverage multiplier
            "type": "LIMIT",               // Order price type: MARKET or LIMIT
            "mtime": 1763607594000,        // Order last-updated time
            "volume": 500.0000000000000000, // Order quantity (in contracts)
            "remainQty": 500.0000000000000000, // Remaining unfilled quantity
            "dealVolume": 0,               // Filled quantity
            "action": "OPEN",              // Position action: OPEN or CLOSE
            "ctime": 1763607581000,        // Order creation time
            "contractName": "ETHUSDT",     // Contract name
            "price": 1800.00000000,        // Order price (for limit orders)
            "timeInForce": "",             // Limit-order TIF: IOC, FOK, or POST_ONLY
            "status": "NEW"                // Order status: INIT = initial, NEW = new order, PART_FILLED = partially filled
        }
    ]
}
```
{% endcode %}



## KOL History PNL

`POST` `https://futuresopenapi.xxx.xx/fapi/v1/kol_history_pnl`

**Headers**

| Name        | Type    | Description   |
| ----------- | ------- | ------------- |
| X-CH-SIGN   | string  |  Signature    |
| X-CH-APIKEY | string  |  Your API-key |
| X-CH-TS     | integer | Timestamp     |

**Request Body**

| Name         | type   | Description                                                                      |
| ------------ | ------ | -------------------------------------------------------------------------------- |
| contractName | String | Contract name or alias of the contract, with the contract name taking precedence |
| page         | number | Integer; default is 1.                                                           |
| limit        | number | Integer; default is 100, maximum 1000.                                           |
| beginTime    | number | Start time (timestamp).                                                          |
| endTime      | number | Integer; default is 100, maximum 1000.                                           |

eg.

```json
{
    "contractName": "ETHUSDT",
    "page": 1,
    "limit": 100,
    "beginTime": 1763606659000,
    "endTime": 1763608077000,
}
```

**Response:**

{% code title="200:OK" %}
```json
{
    "count": 1,
    "positionList": [
        {
            "positionId": 12345678,        // Position ID
            "contractName": "ETHUSDT",     // Contract name
            "side": "BUY",                 // Position side: BUY = long, SELL = short
            "positionType": "TOTAL",       // Position type: TOTAL = cross margin, PART = isolated margin
            "leverageLevel": 5,            // Leverage multiplier
            "openPrice": 1842.33007463,    // Average entry price
            "closePrice": 1860.50000000,   // Average close price
            "volume": 2000.0000000000000000, // Position size
            "closeVolume": 2000.0000000000000000, // Closed quantity
            "historyRealizedAmount": 15.2300000000000000, // Cumulative historical realized PnL
            "tradeFee": -0.0907943000000000, // Trading fee
            "closeProfit": 0.0180000000000000, // Close-out PnL
            "capitalFee": -13.2573458160000000, // Funding fee
            "ctime": 1763607581000,        // Open time
            "mtime": 1763608077000         // Close time
        }
    ]
}
```
{% endcode %}

## KOL Order details

<mark style="color:blue;">`GET`</mark> `https://futuresopenapi.xxx.xx/fapi/v1/kol_order`

#### Request Body

| Name           | Type   | Description |
| -------------- | ------ | ----------- |
| contractName\* | string |             |
| orderId\*      | string |             |
| clientOrderId  | string |             |

{% tabs %}
{% tab title="200 " %}
```
[
    {
       "side": "BUY",
       "executedQty": 0,
       "orderId": 259396989397942275,
       "price": 10000.0000000000000000,
       "origQty": 1.0000000000000000,
       "avgPrice": 0E-8,
       "transactTime": "1607702400000",
       "action": "OPEN",
       "contractName": "E-BTC-USDT",
       "type": "LIMIT",
       "status": "INIT",
       "tradeFee": 2.700,
       "realizedAmount": 10.8
    }
]


```
{% endtab %}
{% endtabs %}

#### Response:

| name             | type   | example              | description                                                                                                                                                                           |
| ---------------- | ------ | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `orderId`        | long   | `150695552109032492` | Order ID（system generated                                                                                                                                                             |
| `contractName`   | string | `E-BTC-USDT`         | Futures  name                                                                                                                                                                         |
| `price`          | float  | `10.5`               | Order price                                                                                                                                                                           |
| `origQty`        | float  | `10.5`               | Order quantity                                                                                                                                                                        |
| `executedQty`    | float  | `20`                 | Order quantity                                                                                                                                                                        |
| `avgPrice`       | float  | `10.5`               | Average transaction price                                                                                                                                                             |
| `symbol`         | string | `BHTUSDT`            | Coin pair name                                                                                                                                                                        |
| `status`         | string | `NEW`                | Order status. Possible values are：`NEW`(new order，not filled)、`PARTIALLY_FILLED`（partially filled）、`FILLED`（fully filled）、`CANCELLED`（already cancelled）and`REJECTED`（order rejected） |
| `side`           | string | `NEW`                | Order direction. Possible values can only be：BUY（buy long）and SELL（sell short）                                                                                                        |
| `action`         | string | `OPEN`               | `OPEN/CLOSE`                                                                                                                                                                          |
| `transactTime`   | long   | `1607702400000`      | Order creation time                                                                                                                                                                   |
| `tradeFee`       | float  | 2.9                  | order trade fee                                                                                                                                                                       |
| `realizedAmount` | float  | 10.6                 | order prfit                                                                                                                                                                           |



## Queries current active normal trigger orders of the KOL sub-account.

`POST` `https://futuresopenapi.xxx.xx/fapi/v1/kol_trigger_order_list`

**Headers**

| Name            | Type    | Description   |
| --------------- | ------- | ------------- |
| X-CH-SIGN       | string  |  Signature    |
| X-CH-APIKEY     | string  |  Your API-key |
| X-CH-TS         | integer |  Time stamp   |
| futures-version | integer |  101          |

**Request Body**

| Name         | type   | Description                                                                      |
| ------------ | ------ | -------------------------------------------------------------------------------- |
| contractName | String | Contract name or alias of the contract, with the contract name taking precedence |
| page         | number | page                                                                             |
| limit        | number | max: 1000                                                                        |

示例

```json
{
  "contractName": "BTC-USDT",
  "page": 1,
  "limit": 20
}
```

**Response:**

{% code title="200:OK" %}
```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "trigOrderList": [
      {
        "id": "10001",
        "triggerOrderId": "20001",
        "contractId": 17,
        "contractName": "BTC-USDT",
        "marginCoin": "USDT",
        "multiplier": "0.001",
        "triggerPrice": "65000",
        "price": "0",
        "pricePrecision": 2,
        "volume": "1",
        "open": "CLOSE",
        "side": "SELL",
        "expireTime": 1780000000000,
        "ctime": 1780000000000,
        "mtime": 1780000000000,
        "triggerType": 1
      }
    ],
    "count": 1
  }
}
```
{% endcode %}



## Batch creates TP/SL trigger orders for the KOL sub-account.

`POST` `https://futuresopenapi.xxx.xx/fapi/v1/kol_profitLossOrder`

**Headers**

| Name            | Type    | Description   |
| --------------- | ------- | ------------- |
| X-CH-SIGN       | string  |  Signature    |
| X-CH-APIKEY     | string  |  Your API-key |
| X-CH-TS         | integer |  Time stamp   |
| futures-version | integer | 101           |

**Request Body**

| Name                      | type   | Description                                                                                              |
| ------------------------- | ------ | -------------------------------------------------------------------------------------------------------- |
| contractName              | string | Contract name or alias of the contract, with the contract name taking precedence                         |
| side                      | string | <p>Must have</p><p>Close side: <code>BUY</code> or <code>SELL</code>.</p>                                |
| orderUnit                 | number | Order unit.Only support  `2`:CONT                                                                        |
| orderList                 | Array  | <p>TP/SL order item list. It must be a JSON array, even when there is only one item. <br>MaxSize : 5</p> |
| orderList\[].triggerType  | number | `1` stop loss, `2` take profit.                                                                          |
| orderList\[].type         | number | <p>Place order type<br><code>1</code> limit, <code>2</code> market.</p>                                  |
| orderList\[].price        | number | equired for limit orders. For market orders, omit it or pass `0`.                                        |
| orderList\[].volume       | number | Order quantity. Must be greater than `0`. Current validation requires an integer quantity.               |
| orderList\[].triggerPrice | number | Trigger price.                                                                                           |

eg.

```json
{
  "contractName": "BTC-USDT",
  "side": "SELL",
  "orderUnit": 2,
  "orderList": [
    {
      "triggerType": 2,
      "type": 1,
      "price": "69000",
      "volume": "1",
      "triggerPrice": "68800"
    },
    {
      "triggerType": 1,
      "type": 2,
      "price": "0",
      "volume": "1",
      "triggerPrice": "65000"
    }
  ]
}
```

**Response:**

{% code title="200:OK" %}
```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "triggerIds": ["123456789", "123456790"]
  }
}
```
{% endcode %}



## Cancels active normal trigger orders of the KOL sub-account under the specified contract.

`POST` `https://futuresopenapi.xxx.xx/fapi/v1/kol_cancel_trigger_order`

**Headers**

| Name            | Type    | Description  |
| --------------- | ------- | ------------ |
| X-CH-SIGN       | string  | Signature    |
| X-CH-APIKEY     | string  | Your API-key |
| X-CH-TS         | integer |  Time stamp  |
| futures-version | integer | 101          |

**Request Body**

| Name           | type   | Description                                                                                 |
| -------------- | ------ | ------------------------------------------------------------------------------------------- |
| contractName   | string | Contract name or alias of the contract, with the contract name taking precedence            |
| triggerOrderId | string | <p>Trigger order ID.<br>Do not fill in to cancel all conditions of the current contract</p> |

eg.

```json
{
  "contractName": "BTCUSDT",
  "triggerOrderId": "20001"
}
```

**Response:**

{% code title="200:OK" %}
```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "triggerOrderId": 20001
  }
}

If the request does not provide the condition order ID, the `triggerOrderId` in the response will be `null`.
```
{% endcode %}



## Create TP/SL Trigger Orders

`POST` `https://futuresopenapi.xxx.xx/fapi/v1/profitLossOrder`

**Headers**

| Name            | Type    | Description  |
| --------------- | ------- | ------------ |
| X-CH-SIGN       | string  |  Signature   |
| X-CH-APIKEY     | string  | Your API-key |
| X-CH-TS         | integer |  Time stamp  |
| futures-version | integer | 101          |

**Request Body**

<table data-search="false"><thead><tr><th>Name</th><th>type</th><th>Description</th></tr></thead><tbody><tr><td>contractName</td><td>string</td><td>Contract name or alias of the contract, with the contract name taking precedence</td></tr><tr><td>side</td><td>string</td><td>Close order side: <code>BUY</code> or <code>SELL</code></td></tr><tr><td>orderUnit</td><td>number</td><td>Order unit.Only support  <code>2</code>:CONT</td></tr><tr><td>orderList</td><td>Array</td><td>TP/SL order item list. It must be a JSON array, even when there is only one item. <br>MaxSize : 5</td></tr><tr><td>orderList[].triggerType</td><td>number</td><td><code>1</code> stop loss, <code>2</code> take profit.</td></tr><tr><td>orderList[].type</td><td>number</td><td>Place order type<br><code>1</code> limit, <code>2</code> market.</td></tr><tr><td>orderList[].price</td><td>number</td><td>equired for limit orders. For market orders, omit it or pass <code>0</code>.</td></tr><tr><td>orderList[].volume</td><td>number</td><td>Order quantity. Must be greater than <code>0</code>. Current validation requires an integer quantity.</td></tr><tr><td>orderList[].triggerPrice</td><td>number</td><td>Trigger Price.</td></tr></tbody></table>

示例

```json
{
  "contractName": "USDT1185_BTCUSDT",
  "side": "SELL",
  "orderUnit": 2,
  "orderList": [
    {
      "triggerType": 2,
      "type": 1,
      "price": "69000",
      "volume": "1",
      "triggerPrice": "68800"
    },
    {
      "triggerType": 1,
      "type": 2,
      "price": "0",
      "volume": "1",
      "triggerPrice": "65000"
    }
  ]
}

```

**Response:**

{% code title="200:OK" %}
```json
{
  "code": "0",
  "msg": "success",
  {
  "code": "0",
  "msg": "success",
  "data": {
    "triggerIds": ["123456789", "123456790"]
  }
}
```
{% endcode %}



## Cancel Trigger Order

`POST` `https://futuresopenapi.xxx.xx/fapi/v1/cancel_trigger_order`

**Headers**

| Name            | Type    | Description  |
| --------------- | ------- | ------------ |
| X-CH-SIGN       | string  |  Signature   |
| X-CH-APIKEY     | string  | Your API-key |
| X-CH-TS         | integer |  Time stamp  |
| futures-version | integer | 101          |

**Request Body**

| Name         | type    | Description                                                                      |
| ------------ | ------- | -------------------------------------------------------------------------------- |
| contractName | string  | Contract name or alias of the contract, with the contract name taking precedence |
| orderId      | Long    | Trigger order ID; one of `orderId`, `orderIds`, `clientId` is required           |
| orderIds     | long\[] | Trigger order ID list                                                            |
| clientId     | string  | Client order ID                                                                  |

eg.

```json
{
  "contractName": "BTC-USDT",
  "orderId": 123456789,
  "orderIds": [123456789, 123456790],
  "clientId": "client_order_001"
}

```

**Response:**

{% code title="200:OK" %}
```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "orderId": 123456789,
  or"orderIds": [123456789, 123456790]
  }
}
```
{% endcode %}



## &#x20; Query Current Trigger Order List

`POST` `https://futuresopenapi.xxx.xx/fapi/v1/trigger_order_list`

**Headers**

| Name            | Type    | Description  |
| --------------- | ------- | ------------ |
| X-CH-SIGN       | string  |  Signature   |
| X-CH-APIKEY     | string  | Your API-key |
| X-CH-TS         | integer |  Time stamp  |
| futures-version | integer | 101          |

**Request Body**

| Name         | type   | Description                                                                      |
| ------------ | ------ | -------------------------------------------------------------------------------- |
| contractName | string | Contract name or alias of the contract, with the contract name taking precedence |
| page         | int    | Page number                                                                      |
| limit        | int    | Page size                                                                        |

eg.

```json
{
  "contractName": "BTC-USDT",
  "page": 1,
  "limit": 20
}
```

**Response:**

{% code title="200:OK" %}
```json
{
  "code": "0",
  "msg": "success",
  "data": {
    "count": 1,
    "trigOrderList": [
      {
        "id": "123456789",
        "triggerOrderId": "123456789",
        "contractId": 1,
        "contractName": "BTC-USDT",
        "marginCoin": "USDT",
        "multiplier": "0.001",
        "triggerPrice": "68800",
        "price": "69000",
        "pricePrecision": 2,
        "volume": "1",
        "open": "close",
        "side": "SELL",
        "expireTime": 1780000000000,
        "ctime": 1780000000000,
        "mtime": 1780000000000,
        "triggerType": 2
      }
    ]
  }
}
```
{% endcode %}

1

