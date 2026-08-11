# Spot

## Public

Security: None

### Test Connectivity

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v2/ping`

This endpoint checks connectivity to the host

{% tabs %}
{% tab title="200: OK  Connection normal" %}
```javascript
}
```
{% endtab %}
{% endtabs %}

### Check Server Time

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v2/time`

This endpoint checks connectivity to the server and retrieves server timestamp

{% tabs %}
{% tab title="200: OK  Successfully retrieved server time" %}
```javascript
{
    "timezone": "GMT+08:00",
    "serverTime": 1595563624731
}
```
{% endtab %}
{% endtabs %}

### Pairs List

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v2/symbols`

{% tabs %}
{% tab title="200: OK " %}
````javascript
```json
{
    "symbols": [
        {
            "quantityPrecision": 3,
            "symbol": "sccadai",
            "pricePrecision": 6,
            "baseAsset": "SCCA",
            "quoteAsset": "DAI",
            "limitAmountMin": "100",
            "limitPriceMin": "123.45",
            "limitVolumeMin": "10",
            "feeRateMaker": "0.002",
            "feeRateTaker": "0.002"
        },
        {
            "quantityPrecision": 8,
            "symbol": "btcusdt",
            "pricePrecision": 2,
            "baseAsset": "BTC",
            "quoteAsset": "USDT",
            "limitAmountMin": "100",
            "limitPriceMin": "123.45",
            "limitVolumeMin": "10",
            "feeRateMaker": "0.002",
            "feeRateTaker": "0.002"
        },
        {
            "quantityPrecision": 3,
            "symbol": "bchusdt",
            "pricePrecision": 2,
            "baseAsset": "BCH",
            "quoteAsset": "USDT",
            "limitAmountMin": "100",
            "limitPriceMin": "123.45",
            "limitVolumeMin": "10",
            "feeRateMaker": "0.002",
            "feeRateTaker": "0.002"
        },
        {
            "quantityPrecision": 2,
            "symbol": "etcusdt",
            "pricePrecision": 2,
            "baseAsset": "ETC",
            "quoteAsset": "USDT",
            "limitAmountMin": "100",
            "limitPriceMin": "123.45",
            "limitVolumeMin": "10",
            "feeRateMaker": "0.002",
            "feeRateTaker": "0.002"
        },
        {
            "quantityPrecision": 2,
            "symbol": "ltcbtc",
            "pricePrecision": 6,
            "baseAsset": "LTC",
            "quoteAsset": "BTC",
            "limitAmountMin": "100",
            "limitPriceMin": "123.45",
            "limitVolumeMin": "10",
            "feeRateMaker": "0.002",
            "feeRateTaker": "0.002"
        }
    ]
}
```
````
{% endtab %}
{% endtabs %}

**weight(IP/UID): 1**

#### Response: <a href="#bi-dui-lie-biao" id="bi-dui-lie-biao"></a>

| symbol            | string  | `BTCUSDT` | Name of the symbol                      |   | Currency to name  |
| ----------------- | ------- | --------- | --------------------------------------- | - | ----------------- |
| baseAsset         | string  | `BTC`     | Underlying asset for the symbol         |   | base currency     |
| quoteAsset        | string  | `USDT`    | Quote asset for the symbol              |   | The base currency |
| pricePrecision    | integer | `2`       | Precision of the price                  |   | Price Accuracy    |
| quantityPrecision | integer | `6`       | Precision of the quantity               |   | Quantity accuracy |
| limitAmountMin    | String  | 100       | Limit order minimum order amount quote  |   |                   |
| limitPriceMin     | String  | 100       | Minimum price of a limit order          |   |                   |
| limitVolumeMin    | String  | 100       | Limit order minimum order quantity base |   |                   |
| baseAssetName     | String  | BTC       | Base Currency Display Name              |   |                   |
| quoteAssetName    | String  | USDT      | Quote Currency Display Name             |   |                   |
| SymbolName        | String  | BTC/USDT  | Trading Pair Display Name               |   |                   |
| feeRateMaker      | String  | 0.002     | Maker fee rate                          |   |                   |
| feeRateTaker      | String  | 0.002     | Taker fee rate                          |   |                   |

## Market

Security Type: None

### Exchange Symbols and Trading Rules

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v3/symbols`

#### Query Parameters

No request parameters are required.

#### Response

| Name                     | Type    | Description                                |
| ------------------------ | ------- | ------------------------------------------ |
| symbols                  | Array   | Symbol list                                |
| ├─ symbol                | String  | Symbol name                                |
| ├─ baseAsset             | String  | Base asset                                 |
| ├─ quoteAsset            | String  | Quote asset                                |
| ├─ pricePrecision        | Number  | Price precision                            |
| ├─ quantityPrecision     | Number  | Quantity precision                         |
| ├─ limitAmountMin        | String  | Minimum limit order amount in quote asset  |
| ├─ limitPriceMin         | String  | Minimum limit order price                  |
| ├─ limitVolumeMin        | String  | Minimum limit order quantity in base asset |
| ├─ baseAssetName         | String  | Base asset display name                    |
| ├─ quoteAssetName        | String  | Quote asset display name                   |
| ├─ SymbolName            | String  | Symbol display name                        |
| ├─ feeRateMaker          | String  | Maker fee rate                             |
| ├─ feeRateTaker          | String  | Taker fee rate                             |
| ├─ status                | String  | Symbol status: online, offline, listed     |
| ├─ minMarketSellQuantity | String  | Minimum market sell quantity in base asset |
| ├─ minMarketBuyNotional  | String  | Minimum market buy amount in quote asset   |
| └─ marketOrderSupported  | Boolean | Whether market orders are supported        |

```javascript
{
    "symbols": [
        {
            "quantityPrecision": 6,
            "symbol": "btcusdt",
            "pricePrecision": 2,
            "baseAsset": "BTC",
            "quoteAsset": "USDT",
            "limitAmountMin": "10",
            "limitPriceMin": "0.01",
            "limitVolumeMin": "0.000001",
            "baseAssetName": "BTC",
            "quoteAssetName": "USDT",
            "SymbolName": "BTC/USDT",
            "feeRateMaker": "0.001",
            "feeRateTaker": "0.001",
            "status": "online",
            "minMarketSellQuantity": "0.0001",
            "minMarketBuyNotional": "10",
            "marketOrderSupported": true
        }
    ]
}
```

### Depth

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v2/depth`

Market depth data

#### Query Parameters

| Name                                     | Type    | Description               |
| ---------------------------------------- | ------- | ------------------------- |
| limit                                    | integer | Default 100; Max 100      |
| symbol<mark style="color:red;">\*</mark> | String  | Symbol Name E.g. BTC/USDT |

{% tabs %}
{% tab title="200: OK  Successfully retrieved market depth data" %}
```javascript
{
  "bids": [
    [
      "3.90000000",   // price
      "431.00000000"  // vol
    ],
    [
      "4.00000000",
      "431.00000000"
    ]
  ],
  "asks": [
    [
      "4.00000200",  // price
      "12.00000000"  // vol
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

**weight(IP/UID): 5**

#### Response: <a href="#bi-dui-lie-biao" id="bi-dui-lie-biao"></a>

| time | long | `1595563624731` | Current timestamp (ms)                                          |
| ---- | ---- | --------------- | --------------------------------------------------------------- |
| bids | list | ;               | List of all bids, best bids first. See below for entry details. |
| asks | list | ;               | List of all asks, best asks first. See below for entry details. |

The fields bids and asks are lists of order book price level entries, sorted from best to worst.

| ' ' | float | `131.1` | price level                                       |
| --- | ----- | ------- | ------------------------------------------------- |
| ' ' | float | `2.3`   | The total quantity of orders for this price level |

### 24hrs ticker

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v2/ticker`

24 hour price change statistics.

* If `symbol` parameter is not provided, the API will consume a significantly higher rate limit, and the response structure will also be different.
* If the symbol is not sent, orders for all symbols will be returned in an array.

#### Query Parameters

ps: If both `symbol` and `symbols` are provided, `symbol` takes precedence. If neither is provided, ticker data for all symbols will be returned.

| Name    | Type   | Description                                                                          |
| ------- | ------ | ------------------------------------------------------------------------------------ |
| symbol  | String | Symbol Name E.g. BTC/USDT                                                            |
| symbols | String | _**Coin pair name**: Use English commas to separate multiple pairs. btcusdt,ethusdt_ |

{% tabs %}
{% tab title="200: OK  Successfully retrieved ticker data" %}
```javascript
{
    "high": "9279.0301",
    "vol": "1302",
    "last": "9200",
    "low": "9279.0301",
    "rose": "0",
    "time": 1595563624731,
    "symbol": "btcusdt",
    "amount": "3213",
    "askPrice": "123",
    "askVolume": "213213"
    "bidPrice": "12323",
    "bidVolume": "213213"
}
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="200: OK  Successfully retrieve ticker information without passing symbol." %}
```javascript
[
    {
        "high": "9279.0301",
        "vol": "1302",
        "last": "9200",
        "low": "9279.0301",
        "rose": "0",
        "time": 1595563624731
        "symbol": "btcusdt",
        "amount": "3213",
        "askPrice": "123",
        "askVolume": "213213"
        "bidPrice": "12323",
        "bidVolume": "213213"
    },{
        "high": "9279.0301",
        "vol": "1302",
        "last": "9200",
        "low": "9279.0301",
        "rose": "0",
        "time": 1595563624731,
        "symbol": "ethusdt",
        "amount": "3213",
        "askPrice": "123",
        "askVolume": "213213"
        "bidPrice": "12323",
        "bidVolume": "213213"
    }
]
```
{% endtab %}
{% endtabs %}

**weight(IP/UID): 5**

**`symbol` not provided: weight = 80**

**`symbols` not provided: weight = 80**

**`symbols` 1-20: weight = 5**

**`symbols` 21-100: weight = 40**

**`symbols` ≥ 101: weight = 80**

#### Response:

| time      | long   | `1595563624731` | Open Time                             |   |
| --------- | ------ | --------------- | ------------------------------------- | - |
| high      | float  | `9900`          | High Price                            |   |
| low       | float  | `8800.34`       | Low Price                             |   |
| open      | float  | `8700`          | Open Price                            |   |
| last      | float  | `8900`          | Last Price                            |   |
| vol       | float  | `4999`          | Trade Volume                          |   |
| rose      | float  | 0               | Price increase or Price rise          |   |
| symbol    | String | btcusdt         | symbol                                |   |
| amount    | String | 1233            | Trading Volume, Quote Currency Volume |   |
| askPrice  | String | 23321           | Best Ask Price                        |   |
| askVolume | String | 3321            | Best Ask Size                         |   |
| bidPrice  | String | 21              | Best Bid Price                        |   |
| bidVolume | String | 12              | Best Bid Size                         |   |

### Recent Trades List

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v2/trades`

#### Query Parameters

| Name                                     | Type   | Description               |
| ---------------------------------------- | ------ | ------------------------- |
| symbol<mark style="color:red;">\*</mark> | String | Symbol Name E.g. BTC/USDT |
| limit                                    | String | Default 100; Max 1000     |

{% tabs %}
{% tab title="200: OK " %}
```javascript
{
    "list":[
        {
						"price": "3.000001",
						"qty": "11.0",
						"time": 1499865549590,
						"side": "BUY",
						"id": 629861,
						"symbol": "BTC/USDT"
				}
    ]
}
```
{% endtab %}
{% endtabs %}

**weight(IP/UID): 5**

#### Response:

<table data-header-hidden><thead><tr><th width="150">name</th><th>type</th><th>example</th><th>description</th><th></th></tr></thead><tbody><tr><td>price</td><td>float</td><td><code>0.055</code></td><td>The price of the trade</td><td></td></tr><tr><td>time</td><td>long</td><td><code>1537797044116</code></td><td>Current timestamp (ms)</td><td></td></tr><tr><td>qty</td><td>float</td><td><code>5</code></td><td>The quantity traded</td><td></td></tr><tr><td>side</td><td>string</td><td><code>BUY/SELL</code></td><td>Taker side</td><td></td></tr><tr><td>id</td><td>long</td><td><code>629861</code></td><td>Transaction id</td><td></td></tr><tr><td>symbol</td><td>string</td><td><code>BTC/USDT</code></td><td>Currency pair</td><td></td></tr></tbody></table>

### Kline/candlestick data

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v2/klines`

#### Query Parameters

| Name                                       | Type    | Description                                                                                                   |
| ------------------------------------------ | ------- | ------------------------------------------------------------------------------------------------------------- |
| symbol<mark style="color:red;">\*</mark>   | String  | Symbol name, e.g. `BTC/USDT`                                                                                  |
| interval<mark style="color:red;">\*</mark> | String  | Kline interval: `1min`, `5min`, `15min`, `30min`, `60min`, `2h`, `4h`, `6h`, `12h`, `1day`, `1week`, `1month` |
| startTime                                  | long    | Start time, 13-digit timestamp                                                                                |
| endTime                                    | long    | End time, 13-digit timestamp                                                                                  |
| timezone                                   | String  | Time zone, e.g. UTC-09                                                                                        |
| limit                                      | integer | Number of klines to return                                                                                    |

{% tabs %}
{% tab title="200: OK " %}
```javascript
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

**weight(IP/UID): 1**

#### Response:

| Name  | Type  | Example         | Description                     |
| ----- | ----- | --------------- | ------------------------------- |
| idx   | long  | `1538728740000` | Start timestamp in milliseconds |
| open  | float | `36.00000`      | Open price                      |
| close | float | `33.00000`      | Close price                     |
| high  | float | `36.00000`      | Highest price                   |
| low   | float | `30.00000`      | Lowest price                    |
| vol   | float | `2456.111`      | Volume                          |

## Trade

### Security Type: TRADE

Endpoints under **Trade** require an API Key and a signature

### New Order

<mark style="color:green;">`POST`</mark> `https://openapi.xxx.xx/sapi/v2/order`

**Rate Limit: 100times/2s**

#### Query Parameters

| Name        | Type    | Description  |
| ----------- | ------- | ------------ |
| X-CH-SIGN   | string  | Sign         |
| X-CH-APIKEY | string  | Your API-key |
| X-CH-TS     | integer | timestamp    |

#### Request Body

| Name                                     | Type    | Description                                                                                                     |
| ---------------------------------------- | ------- | --------------------------------------------------------------------------------------------------------------- |
| symbol<mark style="color:red;">\*</mark> | String  | Symbol Name E.g. BTC/USDT                                                                                       |
| volume<mark style="color:red;">\*</mark> | number  | Order vol. For MARKET BUY orders, vol=amount.                                                                   |
| side<mark style="color:red;">\*</mark>   | String  | Side of the order,`BUY/SELL`                                                                                    |
| type<mark style="color:red;">\*</mark>   | String  | Type of the order, LIMIT/MARKET/FOK/POST\_ONLY/IOC/STOP                                                         |
| price<mark style="color:red;">\*</mark>  | number  | Order price, REQUIRED for LIMIT orders                                                                          |
| newClientOrderId                         | String  | Unique order ID generated by users to mark their orders                                                         |
| recvwindow                               | integer | Time window                                                                                                     |
| triggerPrice                             | number  | <p>Take Profit and Stop Loss Trigger Price<br>(When the type is STOP, price and triggerPrice are required.)</p> |

{% tabs %}
{% tab title="200: OK  Successfully post new order" %}
```javascript
{
    'symbol': 'LXTUSDT', 
    'orderId': 150695552109032492, 
    'orderIdString': '150695552109032492',//Character String Type Order ID (Recommended)
    'clientOrderId': '157371322565051',
    'transactTime': '1573713225668', 
    'price': '0.005452', 
    'origQty': '110', 
    'executedQty': '0', 
    'status': '0',
    'type': 'LIMIT', 
    'side': 'SELL'
}
```
{% endtab %}
{% endtabs %}

**weight(IP/UID): 5**

#### Response:

<table data-header-hidden><thead><tr><th>name</th><th width="150">type</th><th>example</th><th>description</th><th></th></tr></thead><tbody><tr><td>orderId</td><td>long</td><td><code>150695552109032492</code></td><td>ID of the order</td><td></td></tr><tr><td>clientOrderId</td><td>string</td><td><code>213443</code></td><td>A unique ID of the order.</td><td></td></tr><tr><td>symbol</td><td>string</td><td><code>BTCUSDT</code></td><td>Symbol Name</td><td></td></tr><tr><td>symbolName</td><td>string</td><td>BTC/USDT</td><td>Currency display name: Either <strong>symbol</strong> or <strong>symbolName</strong> must be provided.<br>Example: BTC/USDT</td><td></td></tr><tr><td>transactTime</td><td>integer</td><td><code>1273774892913</code></td><td>Time the order is placed</td><td></td></tr><tr><td>price</td><td>float</td><td><code>4765.29</code></td><td>Time the order is placed</td><td></td></tr><tr><td>origQty</td><td>float</td><td><code>1.01</code></td><td>Quantity ordered</td><td></td></tr><tr><td>executedQty</td><td>float</td><td><code>1.01</code></td><td>Quantity of orders that has been executed</td><td></td></tr><tr><td>type</td><td>string</td><td><code>LIMIT</code></td><td>Order type <code>LIMIT,MARKET</code></td><td></td></tr><tr><td>side</td><td>string</td><td><code>BUY</code></td><td>Order side：<code>BUY, SELL</code></td><td></td></tr><tr><td>status</td><td>string</td><td><code>0</code></td><td>0 = new order</td><td></td></tr></tbody></table>

### Test New Order

<mark style="color:green;">`POST`</mark> `https://openapi.xxx.xx/sapi/v2/order/test`

Test new order creation and signature/recvWindow length. Creates and validates a new order but does not send the order into the matching engine.

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-APIKEY | String | Your API-key |
| X-CH-TS     | String | timestamp    |
| X-CH-SIGN   | String | Sign         |

#### Request Body

| Name                                     | Type    | Description                                             |
| ---------------------------------------- | ------- | ------------------------------------------------------- |
| type<mark style="color:red;">\*</mark>   | String  | Type of the order, `LIMIT/MARKET`                       |
| price<mark style="color:red;">\*</mark>  | number  | Order price, REQUIRED for `LIMIT` orders                |
| volume<mark style="color:red;">\*</mark> | number  | Order vol. For MARKET BUY orders, vol=amount.           |
| side<mark style="color:red;">\*</mark>   | String  | Side of the order, `BUY/SELL`                           |
| symbol<mark style="color:red;">\*</mark> | String  | Symbol Name E.g. BTC/USDT                               |
| recvwindow                               | integer | Time window                                             |
| newClientorderId                         | String  | Unique order ID generated by users to mark their orders |

{% tabs %}
{% tab title="200: OK  Successfully test new order" %}
```javascript
{
    // Response
}
```
{% endtab %}
{% endtabs %}

**weight(IP/UID): 1**

### Batch Orders

<mark style="color:green;">`POST`</mark> `https://openapi.xxx.xx/sapi/v2/batchOrders`

**batch contains at most 10 orders**

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-APIKEY | String | Your API-key |
| X-CH-TS     | String | timestamp    |
| X-CH-SIGN   | String | Sign         |

#### Request Body

| Name                                     | Type   | Description                                                                        |
| ---------------------------------------- | ------ | ---------------------------------------------------------------------------------- |
| orders                                   | number | <p>The batch order information can contain a maximum of 10 records.</p><p><br></p> |
| symbol<mark style="color:red;">\*</mark> | String | Symbol Name E.g. BTC/USDT                                                          |

{% tabs %}
{% tab title="200: OK " %}
```javascript
{
    "idsString": [ //Character String Type Order ID (Recommended)
        "165964665990709251",
        "165964665990709252",
        "165964665990709253"
    ],
    "ids": [
        165964665990709251,
        165964665990709252,
        165964665990709253
    ]
}
```
{% endtab %}
{% endtabs %}

**weight(IP/UID): 10**

#### Resquest `orders` field:

| name      | type   | Example        | Description |
| --------- | ------ | -------------- | ----------- |
| price     | folat  | 1000           | Price       |
| volume    | folat  | 20.1           | Quantity    |
| side      | String | BUY/SELL       | Direction   |
| batchType | String | `LIMIT/MARKET` | Type        |

#### Resquest <a href="#resquest-orders-field" id="resquest-orders-field"></a>

| idsString | String  | “3213213” | A collection of order numbers of type String. |
| --------- | ------- | --------- | --------------------------------------------- |
| ids       | integer | 2100      | Collection of order numbers.                  |

### Query Order

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v2/order`

#### Query Parameters

| Name                                      | Type   | Description                                                                                      |
| ----------------------------------------- | ------ | ------------------------------------------------------------------------------------------------ |
| orderId<mark style="color:red;">\*</mark> | String | Order ID                                                                                         |
| newClientorderId                          | String | Client Order Id, Unique order ID generated by users to mark their orders. E.g. 354444heihieddada |
| symbol<mark style="color:red;">\*</mark>  | String | Symbol Name E.g. BTC/USDT                                                                        |

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-APIKEY | String | Your API-key |
| X-CH-TS     | String | timestamp    |
| X-CH-SIGN   | String | Sign         |

{% tabs %}
{% tab title="200: OK " %}
```javascript
{
    'orderId': '499890200602846976', 
    'clientOrderId': '157432755564968', 
    'symbol': 'BHTUSDT', 
    'price': '0.01', 
    'origQty': '50', 
    'executedQty': '0', 
    'avgPrice': '0', 
    'status': 'NEW', 
    'type': 'LIMIT', 
    'side': 'BUY', 
    'transactTime': '1574327555669'
}
```
{% endtab %}
{% endtabs %}

**weight(IP/UID): 1**

#### **Response:**

<table data-header-hidden><thead><tr><th>name</th><th width="150">type</th><th>Example</th><th>Description</th></tr></thead><tbody><tr><td>orderId</td><td>long</td><td><code>150695552109032492</code></td><td>Order ID (system generated)</td></tr><tr><td>clientOrderId</td><td>string</td><td><code>213443</code></td><td>Order ID (sent by yourself)</td></tr><tr><td>symbol</td><td>string</td><td><code>BTCUSDT</code></td><td>Currency Pair Name</td></tr><tr><td>price</td><td>float</td><td><code>4765.29</code></td><td>Order Price</td></tr><tr><td>origQty</td><td>float</td><td><code>1.01</code></td><td>Number of orders</td></tr><tr><td>executedQty</td><td>float</td><td><code>1.01</code></td><td>Number of orders already filled</td></tr><tr><td>avgPrice</td><td>float</td><td><code>4754.24</code></td><td>Average price of orders already filled</td></tr><tr><td>type</td><td>string</td><td>limit</td><td>The order type<code>LIMIT,MARKET</code></td></tr><tr><td>side</td><td>string</td><td><code>BUY</code></td><td>Order direction. Possible values can only be: BUY (buy long) and SELL (sell short)</td></tr><tr><td>status</td><td>string</td><td><code>NEW</code></td><td>Order status. Possible values are NEW (new order, no transaction), PARTIALLY_FILLED (partially filled), FILLED (fully filled), CANCELED (cancelled) and REJECTED (order rejected).POST</td></tr><tr><td>transactTime</td><td>string</td><td>1574327555669</td><td>Order Creation Time</td></tr></tbody></table>

### Cancel Order

<mark style="color:green;">`POST`</mark> `https://openapi.xxx.xx/sapi/v2/cancel`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-APIKEY | String | Your API-key |
| X-CH-TS     | String | timestamp    |
| X-CH-SIGN   | String | Sign         |

#### Request Body

| Name                                      | Type   | Description                                                                                      |
| ----------------------------------------- | ------ | ------------------------------------------------------------------------------------------------ |
| newClientOrderId                          | String | Client Order Id, Unique order ID generated by users to mark their orders. E.g. 354444heihieddada |
| orderId<mark style="color:red;">\*</mark> | String | Order ID                                                                                         |
| symbol<mark style="color:red;">\*</mark>  | String | Symbol Name E.g. BTC/USDT                                                                        |

{% tabs %}
{% tab title="200: OK " %}
```javascript
{
    'symbol': 'BHTUSDT', 
    'clientOrderId': '0', 
    'orderId': '499890200602846976', 
    'status': 'CANCELED'
}

```
{% endtab %}
{% endtabs %}

**weight(IP/UID): 5**

#### Response:

<table data-header-hidden><thead><tr><th>name</th><th width="150">type</th><th>example</th><th>description</th><th></th></tr></thead><tbody><tr><td>orderId</td><td>long</td><td><code>150695552109032492</code></td><td>ID of the order</td><td></td></tr><tr><td>clientOrderId</td><td>string</td><td><code>213443</code></td><td>Unique ID of the order.</td><td></td></tr><tr><td>symbol</td><td>string</td><td><code>BTCUSDT</code></td><td>Name of the symbol</td><td></td></tr><tr><td>status</td><td>string</td><td><code>NEW</code></td><td>The state of the order.Possible values include <code>NEW</code>, <code>PARTIALLY_FILLED</code>, <code>FILLED</code>, <code>CANCELED</code>, and <code>REJECTED</code>.POST<br></td><td></td></tr></tbody></table>

### Modify Spot Limit Order

<mark style="color:green;">`POST`</mark> `https://openapi.xxx.xx/sapi/v1/spot/modifyOrder`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | String | Signature    |
| X-CH-APIKEY | String | Your API key |
| X-CH-TS     | String | Timestamp    |

#### Request Body

| Name    | Type   | Required | Description                                                                                      |
| ------- | ------ | -------- | ------------------------------------------------------------------------------------------------ |
| orderId | String | Yes      | Original order id. Must be a numeric string                                                      |
| symbol  | String | Yes      | Symbol name, e.g. `BTC/USDT`                                                                     |
| price   | String | Yes      | New order price. Must be greater than 0, up to 13 characters, plain decimal only; no exponent    |
| volume  | String | Yes      | New order quantity. Must be greater than 0, up to 13 characters, plain decimal only; no exponent |

#### Response

| Name                 | Type   | Description            |
| -------------------- | ------ | ---------------------- |
| code                 | String | Response code          |
| msg                  | String | Response message       |
| data                 | Object | Response data          |
| data.originalOrderId | String | Original order id      |
| data.newOrderId      | String | New order id           |
| data.symbol          | String | Symbol name            |
| data.symbolName      | String | Symbol display name    |
| data.side            | String | Order side, `BUY/SELL` |
| data.price           | String | New order price        |
| data.volume          | String | New order quantity     |

```javascript
{
    "code": "0",
    "msg": "success",
    "data": {
        "originalOrderId": "499890200602846976",
        "newOrderId": "499890200602846977",
        "symbol": "BTCUSDT",
        "symbolName": "BTC/USDT",
        "side": "BUY",
        "price": "70000",
        "volume": "0.01"
    }
}
```

### Batch cancel orders

<mark style="color:green;">`POST`</mark> `https://openapi.xxx.xx/sapi/v2/batchCancel`

**batch contains at most 10 orders**

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-APIKEY | String | Your API-key |
| X-CH-TS     | String | timestamp    |
| X-CH-SIGN   | String | Sign         |

#### Request Body

| Name                                       | Type   | Description                           |
| ------------------------------------------ | ------ | ------------------------------------- |
| orderIds<mark style="color:red;">\*</mark> | String | Order ID collection, e.g. `[123,456]` |
| symbol<mark style="color:red;">\*</mark>   | String | Symbol Name E.g. BTC/USDT             |

{% tabs %}
{% tab title="200: OK " %}
```javascript
{
    "success": [
        165964665990709251,
        165964665990709252,
        165964665990709253
    ],
    "failed": [ //cancel fails because the order does not exist or the order state has expired
        165964665990709250  
    ]
}
```
{% endtab %}
{% endtabs %}

**weight(IP/UID): 10**

### Batch Cancel Spot Orders

<mark style="color:green;">`POST`</mark> `https://openapi.xxx.xx/sapi/v3/batchCancel`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | String | Signature    |
| X-CH-APIKEY | String | Your API key |
| X-CH-TS     | String | Timestamp    |

#### Request Body

| Name     | Type      | Required    | Description                                                                                                                                                 |
| -------- | --------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| symbol   | String    | Conditional | Symbol name, e.g. `BTC/USDT`. Required when `orderIds` is provided; when `orderIds` is not provided, omit it to cancel open orders for all symbols          |
| orderIds | String\[] | No          | Order id list to cancel. Each id must be a positive integer and must not be duplicated. If omitted, open orders are canceled by `symbol` and `side` filters |
| side     | String    | No          | Order side, `BUY/SELL`. If omitted, side is not restricted                                                                                                  |

#### Response

| Name              | Type   | Description                            |
| ----------------- | ------ | -------------------------------------- |
| code              | String | Response code                          |
| msg               | String | Response message                       |
| data              | Object | Response data                          |
| data.matchedCount | Number | Number of matched open orders          |
| data.successCount | Number | Number of successfully canceled orders |
| data.failedCount  | Number | Number of failed orders                |
| data.success      | Array  | Successfully canceled order ids        |
| data.failed       | Array  | Failed order ids                       |

```javascript
{
    "code": "0",
    "msg": "success",
    "data": {
        "matchedCount": 2,
        "successCount": 2,
        "failedCount": 0,
        "success": ["165964665990709251", "165964665990709252"],
        "failed": []
    }
}
```

### Current Open Orders

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v2/openOrders`

If `symbol` parameter is not provided, the API will consume a significantly higher rate limit.

#### Query Parameters

| Name   | Type    | Description               |
| ------ | ------- | ------------------------- |
| symbol | String  | Symbol Name E.g. BTC/USDT |
| limit  | Integer | Default 100; Max 1000     |

* If the symbol is not sent, orders for all symbols will be returned in an array.

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-APIKEY | String | Your API-key |
| X-CH-TS     | String | timestamp    |
| X-CH-SIGN   | String | Sign         |

{% tabs %}
{% tab title="200: OK " %}
```javascript
[
    {
        'orderId': 499902955766523648, 
        'orderIdString': '499902955766523648', //Character String Type Order ID (Recommended)
        'symbol': 'BHTUSDT', 
        'price': '0.01', 
        'origQty': '50', 
        'executedQty': '0', 
        'avgPrice': '0', 
        'status': 'NEW', 
        'type': 'LIMIT', 
        'side': 'BUY', 
        'time': '1574329076202',
        'stopPrice': 123321,
        'isWorking':true   
        },...
]
```
{% endtab %}
{% endtabs %}

**weight(IP/UID): 1**

**`symbol` not provided: weight = 80**

#### **Response:**

<table data-header-hidden><thead><tr><th>name</th><th width="150">type</th><th>example</th><th>description</th><th></th></tr></thead><tbody><tr><td>orderId</td><td>long</td><td><code>150695552109032492</code></td><td>ID of the order</td><td></td></tr><tr><td>orderIdString</td><td>string</td><td>"<code>150695552109032492"</code></td><td>Character String Type Order ID (Recommended)</td><td></td></tr><tr><td>clientOrderId</td><td>string</td><td><code>213443</code></td><td>Unique ID of the order.</td><td></td></tr><tr><td>symbol</td><td>string</td><td><code>BTCUSDT</code></td><td>Name of the symbol</td><td></td></tr><tr><td>price</td><td>float</td><td><code>4765.29</code></td><td>Price of the order</td><td></td></tr><tr><td>origQty</td><td>float</td><td><code>1.01</code></td><td>Quantity ordered</td><td></td></tr><tr><td>executedQty</td><td>float</td><td><code>1.01</code></td><td>Quantity of orders that has been executed</td><td></td></tr><tr><td>avgPrice</td><td>float</td><td><code>4754.24</code></td><td>Average price of filled orders.</td><td></td></tr><tr><td>type</td><td>string</td><td><code>LIMIT</code></td><td>The order type<code>LIMIT,MARKET</code></td><td></td></tr><tr><td>side</td><td>string</td><td><code>BUY</code></td><td>The order side <code>BUY,SELL</code></td><td></td></tr><tr><td>status</td><td>string</td><td><code>NEW</code></td><td>The state of the order.Possible values include <code>NEW</code>, <code>PARTIALLY_FILLED</code>, <code>FILLED</code>, <code>CANCELED</code>, and <code>REJECTED</code>.GET</td><td></td></tr><tr><td>time</td><td>string</td><td>1574327555669</td><td>Creation Time</td><td></td></tr><tr><td>stopPrice</td><td>float</td><td>21323.32</td><td><p>Take Profit and Stop Loss Trigger Price</p><p>4o</p></td><td></td></tr><tr><td>isWorking</td><td>boolean</td><td>true</td><td>Does the order appear in the order book?</td><td></td></tr></tbody></table>

### History Orders

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v3/historyOrders`

If `symbol` parameter is not provided, the API will consume a significantly higher rate limit.

#### Query Parameters

| Name      | Type    | Description                                                                                                                                                                                                                                                                                                                                                      |
| --------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| symbol    | String  | Symbol Name E.g. BTC/USDT                                                                                                                                                                                                                                                                                                                                        |
| limit     | Integer | Default 50; Max 100                                                                                                                                                                                                                                                                                                                                              |
| startTime | Long    | <p>The start timestamp (ms)</p><ul><li>startTime and endTime are not passed, return 7 days by default;</li><li>Only startTime is passed, return range between startTime and startTime+7 days</li><li>Only endTime is passed, return range between endTime-7 days and endTime</li><li>If both are passed, the rule is endTime - startTime &#x3C;= 7 day</li></ul> |
| endTime   | Long    | The end timestamp (ms)                                                                                                                                                                                                                                                                                                                                           |

* If the symbol is not sent, orders for all symbols will be returned in an array.
* Support query within the last 6 months only.

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-APIKEY | String | Your API-key |
| X-CH-TS     | String | timestamp    |
| X-CH-SIGN   | String | Sign         |

{% tabs %}
{% tab title="200: OK " %}
```javascript
[
    {
        'orderId': 499902955766523648, 
        'orderIdString': '499902955766523648', //Character String Type Order ID (Recommended)
        'symbol': 'BHTUSDT', 
        'price': '0.01', 
        'origQty': '50', 
        'executedQty': '0', 
        'avgPrice': '0', 
        'status': 'NEW', 
        'type': 'LIMIT', 
        'side': 'BUY', 
        'time': '1574329076202',
        'stopPrice': 123321,
        'isWorking':true   
        },...
]
```
{% endtab %}
{% endtabs %}

**weight(IP/UID): 20**

**`symbol` not provided: weight = 80**

#### **Response:**

<table data-header-hidden><thead><tr><th>name</th><th width="150">type</th><th>example</th><th>description</th><th></th></tr></thead><tbody><tr><td>orderId</td><td>long</td><td><code>150695552109032492</code></td><td>ID of the order</td><td></td></tr><tr><td>orderIdString</td><td>string</td><td>"<code>150695552109032492"</code></td><td>Character String Type Order ID (Recommended)</td><td></td></tr><tr><td>clientOrderId</td><td>string</td><td><code>213443</code></td><td>Unique ID of the order.</td><td></td></tr><tr><td>symbol</td><td>string</td><td><code>BTCUSDT</code></td><td>Name of the symbol</td><td></td></tr><tr><td>price</td><td>float</td><td><code>4765.29</code></td><td>Price of the order</td><td></td></tr><tr><td>origQty</td><td>float</td><td><code>1.01</code></td><td>Quantity ordered</td><td></td></tr><tr><td>executedQty</td><td>float</td><td><code>1.01</code></td><td>Quantity of orders that has been executed</td><td></td></tr><tr><td>avgPrice</td><td>float</td><td><code>4754.24</code></td><td>Average price of filled orders.</td><td></td></tr><tr><td>type</td><td>string</td><td><code>LIMIT</code></td><td>The order type<code>LIMIT,MARKET</code></td><td></td></tr><tr><td>side</td><td>string</td><td><code>BUY</code></td><td>The order side <code>BUY,SELL</code></td><td></td></tr><tr><td>status</td><td>string</td><td><code>NEW</code></td><td>The state of the order.Possible values include <code>NEW</code>, <code>PARTIALLY_FILLED</code>, <code>FILLED</code>, <code>CANCELED</code>, and <code>REJECTED</code>.GET</td><td></td></tr><tr><td>time</td><td>string</td><td>1574327555669</td><td>Creation Time</td><td></td></tr><tr><td>stopPrice</td><td>float</td><td>21323.32</td><td><p>Take Profit and Stop Loss Trigger Price</p><p>4o</p></td><td></td></tr><tr><td>isWorking</td><td>boolean</td><td>true</td><td>Does the order appear in the order book?</td><td></td></tr></tbody></table>

### Trades

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v2/myTrades`

#### Query Parameters

| Name                                     | Type   | Description               |
| ---------------------------------------- | ------ | ------------------------- |
| symbol<mark style="color:red;">\*</mark> | String | Symbol Name E.g. BTC/USDT |
| limit                                    | String | Default 100; Max1000      |
| fromId                                   | String | Trade Id to fetch from    |

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-APIKEY | String | Your API-key |
| X-CH-TS     | String | timestamp    |
| X-CH-SIGN   | String | Sign         |

{% tabs %}
{% tab title="200: OK " %}
```javascript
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
    "feeCoin": "ETH",
    "fee":"0.001",
    "bidUserId":23334,
    "askUserId":44112
  },...
]
```
{% endtab %}
{% endtabs %}

**weight(IP/UID): 1**

#### **Response:**

<table data-header-hidden><thead><tr><th>name</th><th width="150">type</th><th>example</th><th>description</th></tr></thead><tbody><tr><td>symbol</td><td>string</td><td><code>BTCUSDT</code></td><td>Name of the symbol</td></tr><tr><td>id</td><td>integer</td><td><code>28457</code></td><td>Trade ID</td></tr><tr><td>bidId</td><td>long</td><td><code>150695552109032492</code></td><td>Bid Order ID</td></tr><tr><td>askId</td><td>long</td><td><code>150695552109032492</code></td><td>Ask Order ID</td></tr><tr><td>price</td><td>integer</td><td><code>4.01</code></td><td>Price of the trade</td></tr><tr><td>qty</td><td>float</td><td><code>12</code></td><td>Quantiry of the trade</td></tr><tr><td>time</td><td>number</td><td><code>1499865549590</code></td><td>timestamp of the trade</td></tr><tr><td>isBuyer</td><td>bool</td><td><code>true</code></td><td><code>true</code>= Buyer <code>false</code>= Seller</td></tr><tr><td>isMaker</td><td>bool</td><td><code>false</code></td><td><code>true</code>=Maker <code>false</code>=Taker</td></tr><tr><td>feeCoin</td><td>string</td><td><code>ETH</code></td><td>Trading fee coin</td></tr><tr><td>fee</td><td>number</td><td><code>0.001</code></td><td>Trading fee</td></tr><tr><td>bidUserId</td><td>long</td><td>23334</td><td>Buyer UID</td></tr><tr><td>askUserId</td><td>long</td><td>44112</td><td>Seller UID</td></tr><tr><td>isSelf</td><td>bool</td><td>true</td><td>whether is self dealt</td></tr></tbody></table>

### Trades-V3

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v3/myTrades`

If `symbol` parameter is not provided, the API will consume a significantly higher rate limit.

#### Query Parameters

| Name      | Type    | Description                                                                                                                                                                                                                                                                                                                                                       |
| --------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| symbol    | String  | Symbol Name E.g. BTC/USDT                                                                                                                                                                                                                                                                                                                                         |
| limit     | Integer | Default 50; Max 100                                                                                                                                                                                                                                                                                                                                               |
| startTime | Long    | <p>The start timestamp (ms)</p><ul><li>startTime and endTime are not passed, return 7 days by default;</li><li>Only startTime is passed, return range between startTime and startTime+7 days</li><li>Only endTime is passed, return range between endTime-7 days and endTime</li><li>If both are passed, the rule is endTime - startTime &#x3C;= 7 days</li></ul> |
| endTime   | Long    | The end timestamp (ms)                                                                                                                                                                                                                                                                                                                                            |

* If the symbol is not sent, trades for all symbols will be returned in an array.
* Support query within the last 6 months only.

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-APIKEY | String | Your API-key |
| X-CH-TS     | String | timestamp    |
| X-CH-SIGN   | String | Sign         |

{% tabs %}
{% tab title="200: OK " %}
```javascript
[
  {
    "symbol": "ETH/BTC",
    "id": 100211,
    "bidId": 150695552109032492,
    "askId": 150695552109032493,
    "price": "4.00000100",
    "qty": "12.00000000",
    "time": 1499865549590,
    "isBuyer": true,
    "isMaker": false,
    "feeCoin": "ETH",
    "fee":"0.001",
    "bidUserId":23334,
    "askUserId":44112
  },...
]
```
{% endtab %}
{% endtabs %}

**weight(IP/UID): 20**

**`symbol` not provided: weight = 80**

#### **Response:**

<table data-header-hidden><thead><tr><th>name</th><th width="150">type</th><th>example</th><th>description</th></tr></thead><tbody><tr><td>symbol</td><td>string</td><td><code>BTC/USDT</code></td><td>Name of the symbol</td></tr><tr><td>id</td><td>integer</td><td><code>28457</code></td><td>Trade ID</td></tr><tr><td>bidId</td><td>long</td><td><code>150695552109032492</code></td><td>Bid Order ID</td></tr><tr><td>askId</td><td>long</td><td><code>150695552109032492</code></td><td>Ask Order ID</td></tr><tr><td>price</td><td>integer</td><td><code>4.01</code></td><td>Price of the trade</td></tr><tr><td>qty</td><td>float</td><td><code>12</code></td><td>Quantiry of the trade</td></tr><tr><td>time</td><td>number</td><td><code>1499865549590</code></td><td>timestamp of the trade</td></tr><tr><td>isBuyer</td><td>bool</td><td><code>true</code></td><td><code>true</code>= Buyer <code>false</code>= Seller</td></tr><tr><td>isMaker</td><td>bool</td><td><code>false</code></td><td><code>true</code>=Maker <code>false</code>=Taker</td></tr><tr><td>feeCoin</td><td>string</td><td><code>ETH</code></td><td>Trading fee coin</td></tr><tr><td>fee</td><td>number</td><td><code>0.001</code></td><td>Trading fee</td></tr><tr><td>bidUserId</td><td>long</td><td>23334</td><td>Buyer UID</td></tr><tr><td>askUserId</td><td>long</td><td>44112</td><td>Seller UID</td></tr><tr><td>isSelf</td><td>bool</td><td>true</td><td>whether is self dealt</td></tr></tbody></table>

## Conditional Orders

#### Security Type: TRADE

### Create Spot Conditional Order

<mark style="color:green;">`POST`</mark> `https://openapi.xxx.xx/sapi/v1/condition/order`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | String | Signature    |
| X-CH-APIKEY | String | Your API key |
| X-CH-TS     | String | Timestamp    |

#### Request Body

| Name              | Type   | Required    | Description                                                                                                 |
| ----------------- | ------ | ----------- | ----------------------------------------------------------------------------------------------------------- |
| symbol            | String | Yes         | Symbol name, e.g. `BTC/USDT`                                                                                |
| side              | String | Yes         | Order side, `BUY/SELL`                                                                                      |
| type              | Number | Yes         | Execution order type: 1 limit, 2 market                                                                     |
| triggerPrice      | number | Yes         | Trigger price. Must be greater than 0, follow the symbol price precision, and not equal to the latest price |
| price             | number | Conditional | Order price. Required and greater than 0 for `type=1` limit orders; not required for `type=2` market orders |
| volume            | number | Conditional | Order quantity. Required for `type=1` limit orders and for `type=2` market sell orders                      |
| amount            | number | Conditional | Order amount. Required for `type=2` market buy orders                                                       |
| clientConditionId | String | No          | Client conditional order id, up to 64 characters                                                            |

#### Response

| Name                   | Type   | Description                                 |
| ---------------------- | ------ | ------------------------------------------- |
| code                   | String | Response code                               |
| msg                    | String | Response message                            |
| data                   | Object | Response data                               |
| data.conditionId       | String | Conditional order id                        |
| data.clientConditionId | String | Client conditional order id                 |
| data.symbol            | String | Symbol name                                 |
| data.side              | String | Order side, `BUY/SELL`                      |
| data.type              | Number | Order type: 1 limit, 2 market               |
| data.triggerPrice      | String | Trigger price                               |
| data.triggerSide       | Number | Trigger direction: 1 upward, 2 downward     |
| data.createTimePrice   | String | Latest price when the condition was created |
| data.status            | Number | Conditional order status                    |
| data.createdAt         | long   | Created time, 13-digit timestamp            |

```javascript
{
    "code": "0",
    "msg": "Success",
    "data": {
        "conditionId": "100001",
        "clientConditionId": "client-001",
        "symbol": "BTCUSDT",
        "side": "BUY",
        "type": 1,
        "triggerPrice": "70000",
        "triggerSide": 1,
        "createTimePrice": "69000",
        "status": 0,
        "createdAt": 1786331697000
    }
}
```

***

### Query Spot Open Conditional Orders

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v1/condition/openOrders`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | String | Signature    |
| X-CH-APIKEY | String | Your API key |
| X-CH-TS     | String | Timestamp    |

#### Query Parameters

| Name   | Type    | Required | Description                                        |
| ------ | ------- | -------- | -------------------------------------------------- |
| symbol | String  | No       | Symbol name, e.g. `BTC/USDT`                       |
| limit  | Integer | No       | Default: 100. Values below 1 use 100; maximum 1000 |
| fromId | long    | No       | Start searching from this conditional order id     |

#### Response

Returns an array.

| Name              | Type   | Description                                                                            |
| ----------------- | ------ | -------------------------------------------------------------------------------------- |
| conditionId       | String | Conditional order id                                                                   |
| clientConditionId | String | Client conditional order id                                                            |
| symbol            | String | Symbol name                                                                            |
| side              | String | Order side, `BUY/SELL`                                                                 |
| type              | Number | Order type: 1 limit, 2 market                                                          |
| triggerPrice      | String | Trigger price                                                                          |
| triggerSide       | Number | Trigger direction: 1 upward, 2 downward                                                |
| createTimePrice   | String | Latest price when the condition was created                                            |
| status            | Number | Status: 0 waiting, 1 triggered, 2 execution failed, 3 completed, 4 canceled, 5 running |
| price             | String | Order price                                                                            |
| volume            | String | Order quantity                                                                         |
| amount            | String | Order amount                                                                           |
| orderId           | String | Generated order id after trigger                                                       |
| createdAt         | long   | Created time, 13-digit timestamp                                                       |

```javascript
[
    {
        "conditionId": "100001",
        "clientConditionId": "client-001",
        "symbol": "BTCUSDT",
        "side": "BUY",
        "type": 1,
        "triggerPrice": "70000",
        "triggerSide": 1,
        "createTimePrice": "69000",
        "status": 0,
        "price": "70100",
        "volume": "0.01",
        "amount": "0",
        "orderId": "",
        "createdAt": 1786331697000
    }
]
```

***

### Query Spot Historical Conditional Orders

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v1/condition/historyOrders`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | String | Signature    |
| X-CH-APIKEY | String | Your API key |
| X-CH-TS     | String | Timestamp    |

#### Query Parameters

| Name      | Type    | Required | Description                                        |
| --------- | ------- | -------- | -------------------------------------------------- |
| symbol    | String  | No       | Symbol name, e.g. `BTC/USDT`                       |
| status    | Number  | No       | Conditional order status                           |
| startTime | long    | No       | Start time, 13-digit timestamp                     |
| endTime   | long    | No       | End time, 13-digit timestamp                       |
| limit     | Integer | No       | Default: 100. Values below 1 use 100; maximum 1000 |
| fromId    | long    | No       | Start searching from this conditional order id     |

#### Response

Returns an array.

| Name              | Type   | Description                                                                            |
| ----------------- | ------ | -------------------------------------------------------------------------------------- |
| conditionId       | String | Conditional order id                                                                   |
| clientConditionId | String | Client conditional order id                                                            |
| symbol            | String | Symbol name                                                                            |
| side              | String | Order side, `BUY/SELL`                                                                 |
| type              | Number | Order type: 1 limit, 2 market                                                          |
| triggerPrice      | String | Trigger price                                                                          |
| triggerSide       | Number | Trigger direction: 1 upward, 2 downward                                                |
| triggerTradePrice | String | Trigger trade price                                                                    |
| triggerTime       | long   | Trigger time, 13-digit timestamp                                                       |
| finishTime        | long   | Finish time, 13-digit timestamp                                                        |
| createTimePrice   | String | Latest price when the condition was created                                            |
| status            | Number | Status: 0 waiting, 1 triggered, 2 execution failed, 3 completed, 4 canceled, 5 running |
| price             | String | Order price                                                                            |
| volume            | String | Order quantity                                                                         |
| amount            | String | Order amount                                                                           |
| orderId           | String | Generated order id after trigger                                                       |
| createdAt         | long   | Created time, 13-digit timestamp                                                       |
| updatedAt         | long   | Updated time, 13-digit timestamp                                                       |

```javascript
[
    {
        "conditionId": "100001",
        "clientConditionId": "client-001",
        "symbol": "BTCUSDT",
        "side": "BUY",
        "type": 1,
        "triggerPrice": "70000",
        "triggerSide": 1,
        "createTimePrice": "69000",
        "triggerTradePrice": "70000",
        "triggerTime": 1786332697000,
        "finishTime": 1786332797000,
        "status": 3,
        "price": "70100",
        "volume": "0.01",
        "amount": "0",
        "orderId": "",
        "createdAt": 1786331697000,
        "updatedAt": 1786332797000
    }
]
```

***

### Cancel Spot Conditional Order

<mark style="color:green;">`POST`</mark> `https://openapi.xxx.xx/sapi/v1/condition/cancel`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | String | Signature    |
| X-CH-APIKEY | String | Your API key |
| X-CH-TS     | String | Timestamp    |

#### Request Body

| Name              | Type   | Required     | Description                                                                                 |
| ----------------- | ------ | ------------ | ------------------------------------------------------------------------------------------- |
| conditionId       | String | One required | Conditional order id. Required if `clientConditionId` is not provided                       |
| clientConditionId | String | One required | Client conditional order id. Required if `conditionId` is not provided, up to 64 characters |

#### Response

| Name                   | Type   | Description                       |
| ---------------------- | ------ | --------------------------------- |
| code                   | String | Response code                     |
| msg                    | String | Response message                  |
| data                   | Object | Response data                     |
| data.conditionId       | String | Conditional order id              |
| data.clientConditionId | String | Client conditional order id       |
| data.status            | Number | Conditional order status          |
| data.canceledAt        | long   | Canceled time, 13-digit timestamp |

```javascript
{
    "code": "0",
    "msg": "Success",
    "data": {
        "conditionId": "100001",
        "clientConditionId": "client-001",
        "status": 4,
        "canceledAt": 1786332697000
    }
}
```

***

### Cancel All Spot Conditional Orders

<mark style="color:green;">`POST`</mark> `https://openapi.xxx.xx/sapi/v1/condition/cancelAll`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | String | Signature    |
| X-CH-APIKEY | String | Your API key |
| X-CH-TS     | String | Timestamp    |

#### Request Body

| Name   | Type   | Required | Description                                                    |
| ------ | ------ | -------- | -------------------------------------------------------------- |
| symbol | String | No       | Symbol name, e.g. `BTC/USDT`. If omitted, all symbols are used |
| side   | String | No       | Order side, `BUY/SELL`. If omitted, side is not restricted     |

#### Response

| Name              | Type   | Description                            |
| ----------------- | ------ | -------------------------------------- |
| code              | String | Response code                          |
| msg               | String | Response message                       |
| data              | Object | Response data                          |
| data.successCount | Number | Number of successfully canceled orders |
| data.failedCount  | Number | Number of failed orders                |

```javascript
{
    "code": "0",
    "msg": "Success",
    "data": {
        "successCount": 2,
        "failedCount": 0
    }
}
```

***

### Replace Spot Conditional Order

<mark style="color:green;">`POST`</mark> `https://openapi.xxx.xx/sapi/v1/condition/replace`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | String | Signature    |
| X-CH-APIKEY | String | Your API key |
| X-CH-TS     | String | Timestamp    |

#### Request Body

| Name                 | Type   | Required     | Description                                                                                                 |
| -------------------- | ------ | ------------ | ----------------------------------------------------------------------------------------------------------- |
| conditionId          | String | One required | Original conditional order id. Required if `clientConditionId` is not provided                              |
| clientConditionId    | String | One required | Original client conditional order id. Required if `conditionId` is not provided, up to 64 characters        |
| newClientConditionId | String | No           | New client conditional order id, up to 64 characters                                                        |
| symbol               | String | Yes          | Symbol name, e.g. `BTC/USDT`                                                                                |
| side                 | String | Yes          | Order side, `BUY/SELL`                                                                                      |
| type                 | Number | Yes          | Execution order type: 1 limit, 2 market                                                                     |
| triggerPrice         | number | Yes          | Trigger price. Must be greater than 0, follow the symbol price precision, and not equal to the latest price |
| price                | number | Conditional  | Order price. Required and greater than 0 for `type=1` limit orders; not required for `type=2` market orders |
| volume               | number | Conditional  | Order quantity. Required for `type=1` limit orders and for `type=2` market sell orders                      |
| amount               | number | Conditional  | Order amount. Required for `type=2` market buy orders                                                       |

#### Response

| Name                   | Type   | Description                       |
| ---------------------- | ------ | --------------------------------- |
| code                   | String | Response code                     |
| msg                    | String | Response message                  |
| data                   | Object | Response data                     |
| data.oldConditionId    | String | Original conditional order id     |
| data.oldStatus         | Number | Original conditional order status |
| data.conditionId       | String | New conditional order id          |
| data.clientConditionId | String | New client conditional order id   |
| data.symbol            | String | Symbol name                       |
| data.side              | String | Order side, `BUY/SELL`            |
| data.type              | Number | Order type: 1 limit, 2 market     |
| data.triggerPrice      | String | Trigger price                     |
| data.status            | Number | New conditional order status      |
| data.createdAt         | long   | Created time, 13-digit timestamp  |

```javascript
{
    "code": "0",
    "msg": "Success",
    "data": {
        "oldConditionId": "100001",
        "oldStatus": 4,
        "conditionId": "100002",
        "clientConditionId": "client-002",
        "symbol": "BTCUSDT",
        "side": "BUY",
        "type": 1,
        "triggerPrice": "70000",
        "status": 0,
        "createdAt": 1786331697000
    }
}
```

## Grid Trading

#### Security Type: TRADE

### Create Grid Strategy

<mark style="color:green;">`POST`</mark> `https://openapi.xxx.xx/sapi/v1/spot/grid/strategies`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | String | Signature    |
| X-CH-APIKEY | String | Your API key |
| X-CH-TS     | String | Timestamp    |

#### Request Body

| Name              | Type    | Required | Description                                                                                                          |
| ----------------- | ------- | -------- | -------------------------------------------------------------------------------------------------------------------- |
| symbol            | String  | Yes      | Symbol name, e.g. `BTC/USDT`                                                                                         |
| quantType         | integer | No       | Quant strategy type. Spot grid is fixed to 1; if omitted, the backend uses 1                                         |
| lowestPrice       | String  | Yes      | Lowest grid price. Must be greater than 0, up to 13 characters, plain decimal only; no exponent                      |
| highestPrice      | String  | Yes      | Highest grid price. Must be greater than 0, up to 13 characters, plain decimal only; no exponent                     |
| gridNumber        | integer | Yes      | Grid count, range 2 to 170                                                                                           |
| gridLineType      | integer | No       | Grid type: 1 arithmetic, 2 geometric. Default: 1                                                                     |
| totalQuoteAmount  | String  | Yes      | Invested quote asset amount. Must be greater than 0, up to 13 characters, plain decimal only; no exponent            |
| useOwnBase        | integer | No       | Whether to use own base asset: 0 no, 1 yes. Default: 0                                                               |
| totalBaseAmount   | String  | No       | Invested base asset amount. Default: 0. If provided, up to 13 characters, plain decimal only; no exponent            |
| stopLowPrice      | String  | No       | Stop loss price. 0 or omitted means disabled. If provided, up to 13 characters, plain decimal only; no exponent      |
| stopMoveDownPrice | String  | No       | Grid move-down price. 0 or omitted means disabled. If provided, up to 13 characters, plain decimal only; no exponent |
| stopMoveUpPrice   | String  | No       | Grid move-up price. 0 or omitted means disabled. If provided, up to 13 characters, plain decimal only; no exponent   |
| stopHighPrice     | String  | No       | Take profit price. 0 or omitted means disabled. If provided, up to 13 characters, plain decimal only; no exponent    |
| autoSell          | String  | No       | Whether to sell base asset on termination: 1 yes, 0 no. Default: 1                                                   |

#### Response

| Name            | Type   | Description      |
| --------------- | ------ | ---------------- |
| code            | String | Response code    |
| msg             | String | Response message |
| data            | Object | Response data    |
| data.strategyId | String | Strategy id      |

```javascript
{
    "code": "0",
    "msg": "Success",
    "data": {
        "strategyId": "2664"
    }
}
```

***

### Terminate Grid Strategy

<mark style="color:green;">`POST`</mark> `https://openapi.xxx.xx/sapi/v1/spot/grid/strategies/terminate`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | String | Signature    |
| X-CH-APIKEY | String | Your API key |
| X-CH-TS     | String | Timestamp    |

#### Request Body

| Name       | Type   | Required | Description                                                                                      |
| ---------- | ------ | -------- | ------------------------------------------------------------------------------------------------ |
| strategyId | String | Yes      | Strategy id                                                                                      |
| autoSell   | String | No       | Whether to sell base asset on termination: 1 yes, 0 no. If omitted, the strategy default is used |

#### Response

| Name | Type   | Description      |
| ---- | ------ | ---------------- |
| code | String | Response code    |
| msg  | String | Response message |
| data | Object | Response data    |

```javascript
{
    "code": "0",
    "msg": "Success",
    "data": {}
}
```

***

### Query Grid Strategy List

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v1/spot/grid/strategies`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | String | Signature    |
| X-CH-APIKEY | String | Your API key |
| X-CH-TS     | String | Timestamp    |

#### Query Parameters

| Name      | Type    | Required    | Description                                                                                                                    |
| --------- | ------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------ |
| symbol    | String  | No          | Symbol name, e.g. `BTC/USDT`. If omitted or empty, all symbols are queried                                                     |
| status    | integer | Yes         | 1 running grid, 0 historical grid                                                                                              |
| startTime | long    | Conditional | Start time, 13-digit timestamp. Must be sent together with `endTime`                                                           |
| endTime   | long    | Conditional | End time, 13-digit timestamp. Must be sent together with `startTime`, cannot be earlier than `startTime`, and cannot be future |
| page      | Integer | No          | Default: 1. Must be greater than 0                                                                                             |
| pageSize  | Integer | No          | Default: 20, range 1 to 100                                                                                                    |

#### Response

| Name                 | Type   | Description                                            |
| -------------------- | ------ | ------------------------------------------------------ |
| code                 | String | Response code                                          |
| msg                  | String | Response message                                       |
| data                 | Object | Response data                                          |
| data.count           | Number | Total count                                            |
| data.page            | Number | Page number                                            |
| data.pageSize        | Number | Page size                                              |
| data.strategyVoList  | Array  | Strategy list                                          |
| ├─ id                | String | Strategy id                                            |
| ├─ symbol            | String | Symbol name                                            |
| ├─ symbolName        | String | Symbol display name                                    |
| ├─ quantType         | Number | Strategy type. Spot grid is fixed to 1                 |
| ├─ autoSell          | String | Whether to sell base asset on termination: 1 yes, 0 no |
| ├─ makerFee          | String | Maker fee rate                                         |
| └─ configParamMap    | Object | Strategy parameters                                    |
| ├─ lowestPrice       | String | Lowest grid price                                      |
| ├─ highestPrice      | String | Highest grid price                                     |
| ├─ gridNumber        | String | Grid count                                             |
| ├─ gridLineType      | String | Grid type: 1 arithmetic, 2 geometric                   |
| ├─ totalQuoteAmount  | String | Invested quote asset amount                            |
| ├─ useOwnBase        | String | Whether to use own base asset: 0 no, 1 yes             |
| ├─ totalBaseAmount   | String | Invested base asset amount                             |
| ├─ stopLowPrice      | String | Stop loss price. 0 means disabled                      |
| ├─ stopMoveDownPrice | String | Grid move-down price. 0 means disabled                 |
| ├─ stopMoveUpPrice   | String | Grid move-up price. 0 means disabled                   |
| └─ stopHighPrice     | String | Take profit price. 0 means disabled                    |

```javascript
{
    "code": "0",
    "msg": "Success",
    "data": {
        "count": 1,
        "page": 1,
        "pageSize": 10,
        "strategyVoList": [
            {
                "id": "2664",
                "symbol": "BTCUSDT",
                "symbolName": "BTC/USDT",
                "quantType": 1,
                "autoSell": "1",
                "makerFee": "0.002",
                "configParamMap": {
                    "lowestPrice": "69000",
                    "highestPrice": "71000",
                    "gridNumber": "10",
                    "gridLineType": "1",
                    "totalQuoteAmount": "1000",
                    "useOwnBase": "0",
                    "totalBaseAmount": "0",
                    "stopLowPrice": "68000",
                    "stopMoveDownPrice": "0",
                    "stopMoveUpPrice": "0",
                    "stopHighPrice": "72000"
                }
            }
        ]
    }
}
```

## Account

Security Type: USER\_DATA

Endpoints under Account require an API-key and a signature.<br>

### Account Information

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v1/account`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-APIKEY | String | Your API-key |
| X-CH-TS     | String | timestamp    |
| X-CH-SIGN   | String | Sign         |

{% tabs %}
{% tab title="200: OK  Successfully retrieved account information." %}
```javascript
{{
    "balances": [
        {
            "uid": 32556741,
            "asset": "BTC",
            "free": "0.0000000000",
            "locked": "0.0000000000"
        }
    ]
}
```
{% endtab %}
{% endtabs %}

**weight(IP/UID): 1**

#### Response: <a href="#response-10" id="response-10"></a>

| name       | type | description  |
| ---------- | ---- | ------------ |
| `balances` | \[]  | balance list |

`balances` field:

| name     | type   | example | description                     |
| -------- | ------ | ------- | ------------------------------- |
| `uid`    | string | 10001   | 用户id                            |
| `asset`  | string | `USDT`  | Name of the asset               |
| `free`   | float  | 1000.30 | Amount available for use        |
| `locked` | float  | 400     | Amount locked (for open orders) |

### Query Account PnL

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v1/account/pnl`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | String | Signature    |
| X-CH-APIKEY | String | Your API key |
| X-CH-TS     | String | Timestamp    |

#### Query Parameters

| Name            | Type    | Required | Description                                                              |
| --------------- | ------- | -------- | ------------------------------------------------------------------------ |
| includeDailyPnl | Boolean | No       | Whether to return daily PnL details for the last 30 days. Default: false |

#### Response

| Name                       | Type   | Description                          |
| -------------------------- | ------ | ------------------------------------ |
| code                       | String | Response code                        |
| msg                        | String | Response message                     |
| data                       | Object | Response data                        |
| data.calculationTime       | long   | Calculation time, 13-digit timestamp |
| data.spotAccount           | Object | Spot account PnL                     |
| data.isolatedMarginAccount | Object | Isolated margin account PnL          |
| data.crossMarginAccount    | Object | Cross margin account PnL             |

Fields in `spotAccount`, `isolatedMarginAccount`, and `crossMarginAccount`:

| Name             | Type   | Description                                                                                                                                         |
| ---------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| todayPnlUsd      | String | Today PnL amount                                                                                                                                    |
| todayPnlRate     | String | Today PnL rate                                                                                                                                      |
| sevenDayPnlUsd   | String | Last 7-day PnL amount                                                                                                                               |
| sevenDayPnlRate  | String | Last 7-day PnL rate                                                                                                                                 |
| thirtyDayPnlUsd  | String | Last 30-day PnL amount                                                                                                                              |
| thirtyDayPnlRate | String | Last 30-day PnL rate                                                                                                                                |
| dailyPnl         | Array  | Daily PnL details for the last 30 UTC+8 calendar days. Returned only when `includeDailyPnl=true`; dates without PnL data are filled with `pnlUsd=0` |
| ├─ date          | long   | 13-digit timestamp for 00:00:00 of the UTC+8 calendar day                                                                                           |
| └─ pnlUsd        | String | PnL amount for the day                                                                                                                              |

```javascript
{
    "code": "0",
    "msg": "success",
    "data": {
        "calculationTime": 1785388800000,
        "spotAccount": {
            "todayPnlUsd": "12.34",
            "todayPnlRate": "0.0025",
            "sevenDayPnlUsd": "86.21",
            "sevenDayPnlRate": "0.0172",
            "thirtyDayPnlUsd": "301.45",
            "thirtyDayPnlRate": "0.0602",
            "dailyPnl": [
                {
                    "date": 1785340800000,
                    "pnlUsd": "12.34"
                }
            ]
        },
        "isolatedMarginAccount": {
            "todayPnlUsd": "0",
            "todayPnlRate": "0",
            "sevenDayPnlUsd": "0",
            "sevenDayPnlRate": "0",
            "thirtyDayPnlUsd": "0",
            "thirtyDayPnlRate": "0",
            "dailyPnl": [
                {
                    "date": 1785340800000,
                    "pnlUsd": "0"
                }
            ]
        },
        "crossMarginAccount": {
            "todayPnlUsd": "0",
            "todayPnlRate": "0",
            "sevenDayPnlUsd": "0",
            "sevenDayPnlRate": "0",
            "thirtyDayPnlUsd": "0",
            "thirtyDayPnlRate": "0",
            "dailyPnl": [
                {
                    "date": 1785340800000,
                    "pnlUsd": "0"
                }
            ]
        }
    }
}
```

***

### Query Spot Asset PnL

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v1/account/spotAssetPnl`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | String | Signature    |
| X-CH-APIKEY | String | Your API key |
| X-CH-TS     | String | Timestamp    |

#### Query Parameters

| Name       | Type   | Required | Description |
| ---------- | ------ | -------- | ----------- |
| coinSymbol | String | Yes      | Asset       |

#### Response

| Name                  | Type   | Description                          |
| --------------------- | ------ | ------------------------------------ |
| code                  | String | Response code                        |
| msg                   | String | Response message                     |
| data                  | Object | Response data                        |
| data.coinSymbol       | String | Asset                                |
| data.coinSymbolName   | String | Asset name                           |
| data.todayPnlUsd      | String | Today PnL amount                     |
| data.todayPnlRate     | String | Today PnL rate                       |
| data.thirtyDayPnlUsd  | String | 30-day PnL amount                    |
| data.thirtyDayPnlRate | String | 30-day PnL rate                      |
| data.calculationTime  | long   | Calculation time, 13-digit timestamp |

```javascript
{
    "code": "0",
    "msg": "success",
    "data": {
        "coinSymbol": "BTC",
        "coinSymbolName": "BTC",
        "todayPnlUsd": "12.34",
        "todayPnlRate": "0.0025",
        "thirtyDayPnlUsd": "301.45",
        "thirtyDayPnlRate": "0.0602",
        "calculationTime": 1785388800000
    }
}
```

***

### Query Current Spot Trading Fee Rate

<mark style="color:blue;">`GET`</mark> `https://openapi.xxx.xx/sapi/v1/account/commissionRates`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | String | Signature    |
| X-CH-APIKEY | String | Your API key |
| X-CH-TS     | String | Timestamp    |

#### Query Parameters

| Name   | Type   | Required | Description                  |
| ------ | ------ | -------- | ---------------------------- |
| symbol | String | Yes      | Symbol name, e.g. `BTC/USDT` |

#### Response

| Name                   | Type   | Description                          |
| ---------------------- | ------ | ------------------------------------ |
| code                   | String | Response code                        |
| msg                    | String | Response message                     |
| data                   | Object | Response data                        |
| data.symbol            | String | Symbol name                          |
| data.symbolName        | String | Symbol display name                  |
| data.baseMakerFeeRate  | String | Original maker fee rate              |
| data.baseTakerFeeRate  | String | Original taker fee rate              |
| data.finalMakerFeeRate | String | Effective maker fee rate             |
| data.finalTakerFeeRate | String | Effective taker fee rate             |
| data.calculationTime   | long   | Calculation time, 13-digit timestamp |

```javascript
{
    "code": "0",
    "msg": "success",
    "data": {
        "symbol": "BTCUSDT",
        "symbolName": "BTC/USDT",
        "baseMakerFeeRate": "0.002",
        "baseTakerFeeRate": "0.002",
        "finalMakerFeeRate": "0.0015",
        "finalTakerFeeRate": "0.0018",
        "calculationTime": 1785388800000
    }
}
```

### **Transfer**

<mark style="color:green;">`POST`</mark> `https://openapi.xxx.xx/sapi/v1/asset/transfer`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | String | Sign         |
| X-CH-APIKEY | String | Your API-key |
| X-CH-TS     | String | timestamp    |

#### Request Body

| Name                                          | Type   | Description                                                                                                |
| --------------------------------------------- | ------ | ---------------------------------------------------------------------------------------------------------- |
| coinSymbol<mark style="color:red;">\*</mark>  | String | coin                                                                                                       |
| amount<mark style="color:red;">\*</mark>      | float  | Quantity                                                                                                   |
| fromAccount<mark style="color:red;">\*</mark> | String | <p>From Account<br><strong>EXCHANGE</strong>: Spot Account<br><strong>FUTURE</strong>: Futures Account</p> |
| toAccount<mark style="color:red;">\*</mark>   | String | <p>To Account<br><strong>EXCHANGE</strong>: Spot Account<br><strong>FUTURE</strong>: Futures Account</p>   |

{% tabs %}
{% tab title="200: OK  划转成功" %}
```javascript
{
    "code": "0",
    "msg": "SUCCESS",
    "data": {
        "transferId": "1a9ec387-8b81-4789-a98e-bc6a606c8736"
    }
}
```
{% endtab %}
{% endtabs %}

**权重(IP/UID): 5**

#### Response:

<table data-header-hidden><thead><tr><th></th><th></th><th></th><th></th><th></th></tr></thead><tbody><tr><td>transferId</td><td>String</td><td><pre><code>1a9ec387-8b81-4789-a98e-bc6a606c8736
</code></pre></td><td>Transfer ID</td><td></td></tr></tbody></table>

### The transfer record query

<mark style="color:green;">`POST`</mark> `https://openapi.xxx.xx/sapi/v1/asset/transferQuery`

#### Headers

| Name        | Type   | Description  |
| ----------- | ------ | ------------ |
| X-CH-SIGN   | String | Sign         |
| X-CH-APIKEY | String | Your API-key |
| X-CH-TS     | String | timestamp    |

#### Request Body

ps:\
When transferId is not provided, fromAccount/toAccount are required.\
If startTime and endTime are not provided, the default is to return data from the last 7 days.\
Only data from the last 6 months is supported for querying.

| Name        | Type    | Description                                                                                             |
| ----------- | ------- | ------------------------------------------------------------------------------------------------------- |
| transferId  | String  | Transfer ID                                                                                             |
| coinSymbol  | String  | coinSymbol                                                                                              |
| fromAccount | String  | <p>From Account <strong>EXCHANGE</strong>: Spot Account<br><strong>FUTURE</strong>: Futures Account</p> |
| toAccount   | String  | <p>To Account <strong>EXCHANGE</strong>: Spot Account<br><strong>FUTURE</strong>: Futures Account</p>   |
| startTime   | long    | Start Time, 13-digit Timestamp                                                                          |
| endTime     | long    | End Time, 13-digit Timestamp                                                                            |
| page        | Integer | If page is not provided, the default is 1.                                                              |
| limit       | Integer | If limit is not provided, the default is 20, with a maximum of 100.                                     |

{% tabs %}
{% tab title="200: OK  划转成功" %}
```javascript
{
    "code": "0",
    "msg": "SUCCESS",
    "data": {
        "list": [
            {
                "transferId": "1a9ec387-8b81-4789-a98e-bc6a606c8736",
                "fromAccount": "EXCHANGE",
                "toAccount": "FUTURE",
                "coinSymbol": "USDT",
                "createTime": 1742369830000,
                "amount": "1",
                "status": "SUCCESS"
            }
        ]
    }
}
```
{% endtab %}
{% endtabs %}

**权重(IP/UID): 5**

#### Response:

<table data-header-hidden><thead><tr><th></th><th></th><th></th><th></th><th></th></tr></thead><tbody><tr><td>transferId</td><td>String</td><td><pre><code>1a9ec387-8b81-4789-a98e-bc6a606c8736
</code></pre></td><td>Transfer ID</td><td></td></tr><tr><td>fromAccount</td><td>String</td><td>EXCHANGE</td><td>From Account</td><td></td></tr><tr><td>toAccount</td><td>String</td><td>FUTURE</td><td>To Account</td><td></td></tr><tr><td>coinSymbol</td><td>String</td><td>USDT</td><td>coinSymbol</td><td></td></tr><tr><td>createTime</td><td>long</td><td>1742300000000</td><td>Creation Timestamp</td><td></td></tr><tr><td>amount</td><td>String</td><td>1</td><td>Quantity</td><td></td></tr><tr><td>status</td><td>String</td><td>SUCCESS</td><td>Status<br>SUCCESS = Success<br>PENDING = In Progress<br>FAILED = Failed</td><td></td></tr></tbody></table>
