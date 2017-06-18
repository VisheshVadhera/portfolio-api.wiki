* For GET /portfolio
  - A simple get request for this endpoint.

* For GET /portfolio/holdings
  - A simple get request for this endpoint.

* For GET /portfolio/returns
  - A simple get request for this endpoint.

* For POST /portfolio/addTrade

```
{
       tradeType: "BUY",
       price: 1500,
       count: 100,
       stock: {
          name: "HDFC",
          symbol: "HDFC"
       }
    }


Result 200
```

```
{
       tradeType: "BUY",
       count: 100,
       stock: {
          name: "HDFC",
          symbol: "HDFC"
       }
    }

Result: 422
```

```
{
       tradeType: "BUY",
       price: 1500
       stock: {
          name: "HDFC",
          symbol: "HDFC"
       }
    }


Result 422
```

```
{
       tradeType: "BUY",
       price: 1500,
       count: 100
       stock: {
          symbol: "HDFC"
       }
    }


Result 422
```

```
```
{
       tradeType: "BUY",
       price: 1500
       stock: {
          name: "HDFC"
       }
    }


Result 422
```

* For POST /portfolio/removeTrade

* For POST /portfolio/updateTrade