```
{
  entities: {
    trades: {
      1: {
        id: 1,
        userId: 1,
        securityId: 1,
        position: 2,
        price: 190.00
      },
      2: {
        id: 2,
        userId: 1,
        securityId: 2,
        position: 1,
        price: 85.00
      }
    }
    users: {
      1: {
        id: 1,
        username: "jack",
        net_worth: 1000.00,
        buyingPower: 500.00,
        watches: [3]
      }
    }
    securities: {
      1: {
        id: 1,
        symbol: "SPY",
        currentPrice: 200.00,
        prevClose: 199.00
      },
      2: {
        id: 2,
        symbol: "QQQ",
        currentPrice: 100.00,
        prevClose: 98.00
      },
      3: {
        id: 3,
        symbol: "AAPL",
        currentPrice: 220.00,
        prevClose: 215.00
    }
    ui:{
      loading: true/false
    },
    errors: {
      login: ["Bad username/password"],
      searchForm: ["Search can't be blank"],
      tradeForm: ["You don't have enough buying power"]
    },
    session: { currentUserId: 1}
}
```