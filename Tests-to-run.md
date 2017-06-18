* For GET /portfolio
  - A simple get request for this endpoint.

* For GET /portfolio/holdings
  - A simple get request for this endpoint.

* For GET /portfolio/returns
  - A simple get request for this endpoint.

* For POST /portfolio/addTrade
  1. 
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

```



* For POST /portfolio/removeTrade

* For POST /portfolio/updateTrade