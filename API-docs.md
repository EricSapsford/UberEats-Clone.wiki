## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication
All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": ["Unauthorized"]
    }
    ```


### Get current user

Authenticates current user and returns their information as a dictionary

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/auth
  * Body: none
* Successful response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "username": "demo",
      "email": "demo@user.io",
      "firstName": "Demo",
      "lastName": "Lition",
      "streetAddress": "123 Main St",
      "wallet": "818947.57",
      "createdAt": "Sun, 03 Sep 2023 00:00:00 GMT",
      "updatedAt": "Sun, 03 Sep 2023 00:00:00 GMT",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "errors": [
      "Unauthorized"
     ]
  }
  ```


### Log in a user

Logs in a current user with valid credentials and returns the current user's information

* Require Authentication
* Request
  * Method: POST
  * URL: /api/auth/login
  * Body:

  ```json
  {
    "email": "demo@user.io",
    "password": "password"
  }
  ```

* Successful response
  * Status Code: 200
  * Headers
    * Content-Type: application/json
  * Body:

  ```json
    {
      "id": 1,
      "username": "demo",
      "email": "demo@user.io",
      "firstName": "Demo",
      "lastName": "Lition",
      "streetAddress": "123 Main St",
      "wallet": "818947.57",
      "createdAt": "Sun, 03 Sep 2023 00:00:00 GMT",
      "updatedAt": "Sun, 03 Sep 2023 00:00:00 GMT",
    }
  ```

* Error response: Body validation errors
  * Status Code: 401
  * Headers
    * Content-Type: application/json
  * Body:

  ```json
  {
    "errors": [
      "email: email was incorrect",
      "password: Password was incorrect."
    ]
  }
  ```

### Log out a user

Logs out current user

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/auth/login
  * Headers:
    * Content-Type: application/json
  * Body: None

  * Successful response:

    ```json
    {
      "message": {
        "User logged out"
      }
    }
    ```

### Sign up a user

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "username": "testo",
      "email": "test@gmail.com",
      "password": "password",
      "first_name": "Testo",
      "last_name": "Test",
      "street_address": "1 E South Street"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 9,
      "username": "test_11",
      "email": "email@gmail.com",
      "firstName": "e",
      "lastName": "mail",
      "streetAddress": "1 E South Street",
      "wallet": "29022.12",
      "createdAt": "Mon, 04 Sep 2023 00:00:00 GMT",
      "updatedAt": "Mon, 04 Sep 2023 00:00:00 GMT"
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": [
        "email : Email address is already in use."
      ]
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": [
        "username : Username is already in use."
      ]
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": [
        "username : This field is required."
        "password : This field is required."
        "first_name : This field is required."
        "last_name : This field is required."
        "street_address: This field is required."
        "email : Please enter a valid email."
      ]
    }
    ```


## RESTAURANTS

### Get all restaurants with at least one menu item

Returns all restaurants that have at least one menu item

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/restaurants
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "restaurants": [
      {
        "id": 1,
        "name": "Gusanoz",
        "ownerId": 1,
        "priceRange": 1,
        "category": "Mexican",
        "imageUrl": "https://vancouber-eats.s3.us-west-2.amazonaws.com/res1-main-image.jpg",
        "streetAddress": "59 Main St",
        "createdAt": "Sun, 03 Sep 2023 00:00:00 GMT",
        "updatedAt": "Sun, 03 Sep 2023 00:00:00 GMT"
      }
    ]
  }
  ```

### Get all restaurants by category

Returns all restaurants of a particular category

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/restaurants/category/:category
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "restaurants": [
      {
        "id": 8,
        "name": "Mike's Grill",
        "ownerId": 6,
        "priceRange": 4,
        "category": "Fast_Food",
        "imageUrl": "https://vancouber-eats.s3.us-west-2.amazonaws.comrest8-mainImage--credit-victoria-shes.jpg",
        "streetAddress": "876 Oak Rd, Grilleville",
        "createdAt": "Sun, 03 Sep 2023 00:00:00 GMT",
        "updatedAt": "Sun, 03 Sep 2023 00:00:00 GMT"
      }
    ]
  }
  ```

### Get all restauratns by current user

Returns all restaurants owned and managed by current user

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/restaurants/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "restaurants": [
      {
        "id": 1,
        "name": "Gusanoz",
        "ownerId": 1,
        "priceRange": 1,
        "imageUrl": "https://vancouber-eats.s3.us-west-2.amazonaws.com/res1-main-image.jpg",
        "category": "Mexican",
        "streetAddress": "59 Main St",
        "createdAt": "Sun, 03 Sep 2023 00:00:00 GMT",
        "updatedAt": "Sun, 03 Sep 2023 00:00:00 GMT"
      },
   ]
  }
  ```


### Get details of one restaurant

Returns details of a restaurant specified by id

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/restaurants/:restaurantId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "restaurant": {
      "id": 1,
      "name": "Gusanoz",
      "ownerId": 1,
      "priceRange": 1,
      "imageUrl": "https://vancouber-eats.s3.us-west-2.amazonaws.com/res1-main-image.jpg",
      "category": "Mexican",
      "streetAddress": "59 Main St",
      "createdAt": "Sun, 03 Sep 2023 00:00:00 GMT",
      "updatedAt": "Sun, 03 Sep 2023 00:00:00 GMT"
    }
  }
  ```


### Create a restaurant

Creates and returns a restaurant

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/restaurants/new
  * Body:

  ```json
  {
    "name": "The Local lol",
    "street_address": "824 Hinton Ave",
    "category": "Fast_Food",
    "price_range": 3,
    "image_url": "https://upload.wikimedia.org/wikipedia/commons/a/ac/No_image_available.svg"
  }
  ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "restaurant": {
      "id": 12,
      "name": "The Local lol",
      "ownerId": 1,
      "priceRange": 3,
      "imageUrl": "https://upload.wikimedia.org/wikipedia/commons/a/ac/No_image_available.svg",
      "category": "Fast_Food",
      "streetAddress": "824 Hinton Ave",
      "createdAt": "Mon, 04 Sep 2023 00:00:00 GMT",
      "updatedAt": "Mon, 04 Sep 2023 00:00:00 GMT"
    }
  }
  ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "errors": [
      "name : This field is required.",
      "name : Field must be between 1 and 255 characters long.",
      "street_address : This field is required.",
      "street_address : Field must be between 5 and 255 characters long.",
      "category : This field is required.",
      "price_range : This field is required.",
      "price_range : Number must be between 1 and 4.",
      "image_url : This field is required.",
      "image_url : Invalid URL",
    ]
  }
  ```


### Update a restaurant

Updates and returns a restaurant by id

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/restaurants/:restaurantId/update
  * Body:

  ```json
  {
    "name": "The Local - Update",
    "street_address": "824 Hinton Ave",
    "category": "Fast_Food",
    "price_range": 3,
    "image_url": "https://upload.wikimedia.org/wikipedia/commons/a/ac/No_image_available.svg"
  }
  ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "restaurant": {
      "id": 12,
      "name": "The Local - update",
      "ownerId": 1,
      "priceRange": 3,
      "imageUrl": "https://upload.wikimedia.org/wikipedia/commons/a/ac/No_image_available.svg",
      "category": "Fast_Food",
      "streetAddress": "824 Hinton Ave",
      "createdAt": "Mon, 04 Sep 2023 00:00:00 GMT",
      "updatedAt": "Mon, 04 Sep 2023 00:00:00 GMT"
    }
  }
  ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "errors": [
      "name : This field is required.",
      "name : Field must be between 1 and 255 characters long.",
      "street_address : This field is required.",
      "street_address : Field must be between 5 and 255 characters long.",
      "category : This field is required.",
      "price_range : This field is required.",
      "price_range : Number must be between 1 and 4.",
      "image_url : This field is required.",
      "image_url : Invalid URL",
    ]
  }
  ```


### Delete a Restaurant

Delete a restaurant and return a successful message

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/restaurants/:restaurantId/delete
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "id": 13,
    "message": "Successfully deleted restaurant"
  }
  ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "message": "Unable to delete"
  }
  ```



## MENU ITEMS

### Get all menu items for a restaurant

Returns all menu items for a restaurant determined by id

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/restaurants/:restaurantId/menu
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "menu_items": [
      {
        "id": 1,
        "name": "Chips and Guac",
        "description": "fresh and made in house",
        "imageUrl": "https://vancouber-eats.s3.us-west-2.amazonaws.com/id1.jpg",
        "price": 11.0,
        "restaurantId": 1,
        "type": "MenuItemEnum.appetizer",
        "createdAt": "Sun, 03 Sep 2023 00:00:00 GMT",
        "updatedAt": "Sun, 03 Sep 2023 00:00:00 GMT"
      },
    ]
  }
  ```

### Create menu item

Creates and returns a new menu item for a restaurant determined by id

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/restaurants/:resaurantId/menu/new
  * Body:

  ```json
  {
    "name": "testo",
    "type": "entree",
    "price": 20.00,
    "description": "no",
    "image_url": "https://imagesite.com"
  }
  ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "id": 111,
    "name": "testo",
    "description": "no",
    "imageUrl": "https://imagesite.com",
    "price": 20.0,
    "restaurantId": 1,
    "type": "MenuItemEnum.entree",
    "createdAt": "Mon, 04 Sep 2023 00:00:00 GMT",
    "updatedAt": "Mon, 04 Sep 2023 00:00:00 GMT"
  }
  ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "errors": {
        "image_url": [
            "This field is required."
            "Invalid URL."
        ],
        "name": [
            "This field is required."
        ],
        "price": [
            "This field is required."
        ],
        "type": [
            "This field is required."
        ]
    }
  }
  ```


### Update a menu item

Updates and returns updated menu item for a restaurant

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/menu-items/:menuItemId/update
  * Body:

  ```json
  {
    "name": "testo - update",
    "type": "entree",
    "price": 20.00,
    "description": "no",
    "image_url": "https://imagesite.com"
  }
  ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "id": 112,
    "name": "testo - update",
    "description": "no",
    "imageUrl": "https://imagesite.com",
    "price": 20.0,
    "restaurantId": 1,
    "type": "MenuItemEnum.entree",
    "createdAt": "Mon, 04 Sep 2023 00:00:00 GMT",
    "updatedAt": "Mon, 04 Sep 2023 00:00:00 GMT"
  }
  ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "errors": {
        "image_url": [
            "This field is required."
            "Invalid URL."
        ],
        "name": [
            "This field is required."
        ],
        "price": [
            "This field is required."
        ],
        "type": [
            "This field is required."
        ]
    }
  }
  ```

### Delete a menu item

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/menu-items/:menuItemId/delete
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "id": 13,
    "message": "Successfully deleted menu item"
  }
  ```

* Error Response: None



## REVIEWS

### Get reviews for a restaurant

Returns all reviews for a restaurant determined by id

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/restaurants/:resaurantId/reviews
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "reviews": [
      {
        "id": 1,
        "restaurantId": 1,
        "stars": 5,
        "reviewText": "Delicious food and a great ambiance! I would recommend the al pastor tacos, they're great and are served with very generous portions of sides.",
        "userId": 2,
        "user": {
          "createdAt": "Sun, 03 Sep 2023 00:00:00 GMT",
          "email": "jane@gmail.com",
          "firstName": "Jane",
          "id": 2,
          "lastName": "Doe",
          "streetAddress": "45 Oak Ave",
          "updatedAt": "Sun, 03 Sep 2023 00:00:00 GMT",
          "username": "jane_doe",
          "wallet": "143850.87"
        },
        "createdAt": "Sun, 03 Sep 2023 00:00:00 GMT",
        "updatedAt": "Sun, 03 Sep 2023 00:00:00 GMT"
      },
    ]
  }
  ```


### Create a review for a restaurant

Creates and returns a review for a restaurant determined by id

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/restaurants/:resaurantId/reviews
  * Body:

  ```json
  {
    "review_text": "testo",
    "stars": 5
  }
  ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "id": 31,
    "restaurantId": 1,
    "stars": 5,
    "reviewText": "testo",
    "userId": 1,
    "user": {
      "createdAt": "Sun, 03 Sep 2023 00:00:00 GMT",
      "email": "user@demo.io",
      "firstName": "Demo",
      "id": 1,
      "lastName": "Lition",
      "streetAddress": "123 Main St",
      "updatedAt": "Sun, 03 Sep 2023 00:00:00 GMT",
      "username": "demolition",
      "wallet": "818947.57"
    },
    "createdAt": "Mon, 04 Sep 2023 00:00:00 GMT",
    "updatedAt": "Mon, 04 Sep 2023 00:00:00 GMT"
  }
  ```

* Error response: User already submitted a review for a specific restaurant
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "message": "You can only submit one review for a restaurant"
  }
  ```

* Error response: User tried submitting a review for a restaurant for which they do not have a past order
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "You must have ordered from a restaurant to create a review"
    }
    ```

* Error Response: Body validation error
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "errors": [
      "review_text : This field is required",
      "review_text : Field must be between 5 and 800 characters long.",
      "stars : This field is required",
      "stars : Number must be between 1 and 5"
    ]
  }
  ```

### Delete a review

Deletes a review and returns a success message

* Require Authentication: true
* Require proper authorization: User must have been the one to create the review
* Request
  * Method: DELETE
  * URL: /api/reviews/:reviewId/delete
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "message": "success"
  }
  ```

* Error Response: Review could not be deleted for any reason
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "message": "Review couldn't be found"
  }
  ```


## Order Routes

### Get past orders

Returns all past orders for a user determined by Id

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/orders/:orderId
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "past_orders": [
      {
        "id": 1,
        "userId": 1,
        "restaurantId": 1,
        "totalCost": 11.0,
        "menuItems": [
          {
            "id": 1,
            "name": "Chips and Guac",
            "restaurantId": 1,
            "description": "fresh and made in house",
            "imageUrl": "https://vancouber-eats.s3.us-west-2.amazonaws.com/id1.jpg",
            "price": 11.0,
            "type": "MenuItemEnum.appetizer",
            "createdAt": "Sun, 03 Sep 2023 00:00:00 GMT",
            "updatedAt": "Sun, 03 Sep 2023 00:00:00 GMT"
          },
        ],
        "createdAt": "Sun, 03 Sep 2023 00:00:00 GMT"
      },
    ]
  }
  ```

### Create a past order

Creates and returns a past order

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/orders/new
  * Body:

  ```json
  {
    // "menu_items": "1,13,85", // if you wanted to order multiple items
    "menu_items": "1",
    "total_cost": 14.50,
    "restaurant_id": 1
  }
  ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "id": 11,
    "userId": 1,
    "restaurantId": 1,
    "totalCost": 14.5,
    "menuItems": [
      {
        "createdAt": "Sun, 03 Sep 2023 00:00:00 GMT",
        "description": "fresh and made in house",
        "id": 1,
        "imageUrl": "https://vancouber-eats.s3.us-west-2.amazonaws.com/id1.jpg",
        "name": "Chips and Guac",
        "price": 11.0,
        "restaurantId": 1,
        "type": "MenuItemEnum.appetizer",
        "updatedAt": "Sun, 03 Sep 2023 00:00:00 GMT"
      }
    ],
    "createdAt": "Mon, 04 Sep 2023 00:00:00 GMT"
  }
  ```

* Error Response: Body validation error
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
  {
    "errors": {
      "menu_items": [
        "This field is required",
      ],
      "review_text": [
        "Field may be no longer than 255 characters.",
      ],
      "total_cost": [
        "This field is required",
      ],
      "restaurant_id": [
        "This field is required"
      ]
    }
  }
  ```
