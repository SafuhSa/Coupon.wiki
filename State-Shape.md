## Top Level State Shape
```js
{
  entities: {
    users: {
      3: {
        id: 3,
        username: 'Andy',
        email: 'Andy@email.com',
        passwordDigest: '1232mds45',
        sessionToken: '009923hmd'
      }
    },

    products: {
      1: {
        id: 1,
        productName: "hp 15' laptop N500",
        sellerId: 3,
        price: 800,
        description: 'This stylish laptop offers reliable performance and long-lasting battery life so you can easily surf, stream, and stay in touch with what matters most.',
        quantity: 12,
        category: 'Electronics',
      },
      2: {
        id: 2,
        productName: "Capurro's",
        sellerId: 3,
        price: 59,
        description: "Crab Dinner at Capurro's",
        quantity: 20,
        category: 'Restaurants'
      }
    },

    images: {
      1: {
        id: 1,
        mainImage: 'imageRst4',
        productId: 2
      }
    }, 

    orders: {
      1: {
        id: 1,
        buyerId: 3,
        quantity: 2,
        purchaseTotal: 2,
        productId: [2, 5] 
        //??  how can I have multiple products with different quantities for each product

      }
    }
  }
}

```