```javascript
{
  entities: {
    orders: {
      1: {
        id: 1,
        userId: 11,
        productId: 1,
        purchaseNum: "ABXGSC710",
        quantity: 1
      },
    2: {
        id: 2,
        userId: 11,
        productId: 2,
        purchaseNum: "NRTNLT510",
        quantity: 2
      }
    },
    products: {
      1: {
        id: 1,
        name: "Half Ounce Jar Ice Cream Cake",
        price: 120.00,
      },
    2: {
        id: 2,
        name: "Sour Watermelon Fruit Chews - 100 mg THC",
        price: 16.00,
      },
    3: {
        id: 3,
        name: "Sauce - Gelato 41",
        price: 50.00,
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 11 
        id: 11,
        username: "420goblincore", 
        email: "blaséit@hotmail.com"
      },
    },
}