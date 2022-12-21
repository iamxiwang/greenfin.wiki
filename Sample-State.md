```js
  {
    entities: {
      stocks: {
        1: {
          id: 1,
          name: "Starbucks",
          ticker: "SBUX",
          price: 52.00
        },
        2: {
          id: 2,
          name: "Twitter",
          ticker: "TWTR",
          price: 31.96
        },
        3: {
          id: 3,
          name: "Microsoft",
          ticker: "MSFT",
          price: 106.43
        },
      },
      users: {
        1: {
          id: 1,
          username: "Warren Buffett",
          imgUrl: "https://s3.amazonaws.com/easytrade/filename"
        },
        2: {
          id: 2,
          username: "Jordan Belfort",
          imgUrl: "https://s3.amazonaws.com/easytrade/filename"
        }
      },
      watches: { // joins table between stocks and users
        1: {
          id: 1,
          stockId: 3,
          userId: 1
        },
        2: {
          id: 2,
          stockId: 1,
          userId: 3
        },
        3: {
          id: 3,
          stockId: 3,
          userId: 2
        }
      },
    },
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Incorrect username/password combination"],
      tradeForm: ["Not enough buying power"],
    },
    session: { currentUserId: 1 }
  }
```

---