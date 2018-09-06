`{

  entities: {

    trades: {

      1: {

        id: 1,

        user_id: 1,

        security_id: 1,

        position: 2,

        price: 190.00

      },

      2: {
        id: 2,
        user_id: 1,
        security_id: 2,
        position: 1,
        price: 85.00
      }
    }
    watches: {
      1: {
        id: 1,
        user_id: 1,
        security_id: 3
    }
    users: {
      1: {
        id: 1,
        username: "jack",
        net_worth: 1000.00,
        buying_power: 500.00
      }
    }
    securities: {
      1: {
        id: 1,
        symbol: "SPY",
        current_price: 200.00,
        prev_close: 199.00
      },
      2: {
        id: 2,
        symbol: "QQQ",
        current_price: 100.00,
        prev_close: 98.00
      },
      3: {
        id: 3,
        symbol: "AAPL",
        current_price: 220.00,
        prev_close: 215.00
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
}`