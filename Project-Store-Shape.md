```js
store = {
  session: {
    user: {
      userData,
    },
  },
  restaurant: {
    allRestaurants: {
      [restaurantId]: {
        restaurantData,
      },
    categoryRestaurants: {
      [restaurantId]: {
        restaurantData,
      },
    usersRestaurants: {
      [restaurantId]: {
        restaurantData,
      },
    singleRestaurant: {
      restaurantData,
    },
  menuItems: {
    allMenuItemsForRest: {
      [menuItemId]: {
        menuItemData,
      },
    singleMenuItem: {
      menuItemData,
    },
  reviews: {
    reviews: {
      [reviewId]: {
        reviewData,
        user: {
          userData,
        },
      },
  orders: {
    pastOrders: [
      {
        orderData,
        menuItems: [
          {
            menuItemData,
          },
        ],
      },
    ],
  },
}
```