# User Stories



## Restaurants (Create, Read, Update, Delete)

### Viewing restaurants (all users)
As a logged in or logged out user, I want to be able to view all restaurants. 
* When I’m on the `/restaurants` page:
  * I can view all restaurant categories.
  * I can view cards for all restaurants, which include:
    * An image
    * Name
    * Category
    * Price range
    * Address
  * I can click a restaurant to navigate to its page at `/restaurants/:restaurant_id/menu`.

### Viewing restaurants (owners)
As a logged in user who owns one or more restaurants, I want to be able to view all restaurants that I own. 
* When I’m on the `/account` page:
  * I can see a left sidebar with a “Manage Restaurants” button.
  * When I click “Manage Restaurants”, I can see each of my restaurants displayed as a card with:
    * An image
    * Name
    * Category
    * Price range
    * Address
    * "Edit Restaurant" button
    * "Edit Menu" button
    * "Delete" button
    * "Go To Restaurant Page" button

### Creating restaurants
As a logged in user, I want to be able to create a restaurant. 
* When I’m on the `/account` page:
  * I can see a left sidebar with a “Create Restaurant” button.
  * When I click “Create Restaurant”, I can see a form with the following fields:
    * Name
    * Category
    * Price range
    * Street address
    * Image file
  * On the form, I can see a “Next” button.
    * When I click “Next”, I am redirected to an "Edit Menu" page at `/restaurants/:restaurant_id/menu/manage`.
    * On the "Edit Menu" page, I can see an "Add Item" button to create a new menu item.

### Updating restaurants
As a logged in user who owns a restaurant, I want to be able to update my restaurant. 
* When I’m on the `/account` page:
  * I can see a left sidebar with a “Manage Restaurants” button.
  * When I click “Manage Restaurants”, I can see each of my restaurants displayed as a card with:
    * An image
    * Name
    * Category
    * Price range
    * Address
    * "Edit Restaurant" button
    * "Edit Menu" button
    * "Delete" button
    * "Go To Restaurant Page" button
  * When I click “Edit Restaurant”, the restaurant card transforms into a form with fields to edit:
    * Name
    * Category
    * Price range
    * Address
    * Image file

### Deleting restaurants
As a logged in user who owns a restaurant, I want to be able to delete my restaurant.
* When I’m on the `/account` page:
  * I can see a left sidebar with a “Manage Restaurants” button.
  * When I click “Manage Restaurants”, I can see each of my restaurants displayed as a card.
  * Each restaurant card has a "Delete" button.
  * When I click “Delete”, a modal opens with two buttons:
    * "No, keep" button
      * When I click "No", the modal closes.
    * "Yes, delete" button
      * When I click "Yes", the modal closes, and the deleted restaurant's card is no longer displayed.



## Menu Items (Create, Read, Update, Delete)

### Read Menu Items
As a logged in or logged out user, I want to be able to view the menu items for a restaurant.
* When I'm on the `/restaurants/:restaurant_id/menu` page:
  * I can see all menu items grouped by type:
    * Appetizers
    * Entrees
    * Desserts
    * Beverages
  * For each item, I can see:
    * Image
    * Name
    * Price
  * I can click an item to go to its details page at `/menu-items/:menu_item_id`, where I can see:
    * A breadcrumb link back to the restaurant menu page
    * Image
    * Name
    * Price
    * Description
    * “Add to order” button (if cart is empty, or cart already has items from this restaurant)
    * “Remove from order” button (if in cart)

### Create Menu Items
As a logged in restaurant owner, I want to be able to add menu items to my restaurant.
* When I’m on the `/account` page:
  * I can see a left sidebar with a “Manage Restaurants” button.
  * When I click “Manage Restaurants”, I can see each of my restaurants displayed as a card.
  * Each restaurant card has an "Edit Menu" button.
  * When I click “Edit Menu”, I go to the "Edit Menu" page at `/restaurants/:restaurant_id/menu/manage`.
  * On the "Edit Menu" page, I can see an "Add Item" button.
    * When I click "Add Item", a modal form opens with fields for:
      * Name
      * Type
      * Price
      * Description (optional)
      * Image file    
    * I can also see an "Add" button on the modal form. 
    * When I click "Add", the modal closes, and the new item displays on the "Edit Menu" page, organized by type:
      * Appetizers
      * Entrees
      * Desserts
      * Beverages

### Update Menu Items
As a logged in restaurant owner, I want to be able to edit menu items for my restaurant.
* When I’m on the `/account` page:
  * I can see a left sidebar with a “Manage Restaurants” button.
  * When I click “Manage Restaurants”, I can see each of my restaurants displayed as a card.
  * Each restaurant card has an "Edit Menu" button.
  * When I click “Edit Menu”, I go to the "Edit Menu" page at `/restaurants/:restaurant_id/menu/manage`.
  * On the "Edit Menu" page, I can see each menu item displayed as a card, organized by type:
      * Appetizers
      * Entrees
      * Desserts
      * Beverages
  * Each menu item card has an "Update" button.
    * When I click "Update", a modal form opens with fields for:
      * Name
      * Type
      * Price
      * Description (optional)
      * Image file    
    * I can also see an "Update" button on the modal form. 
    * When I click "Update", the modal closes, and the updated item displays on the "Edit Menu" page.

### Delete Menu Items:
As a logged in restaurant owner, I want to be able to delete menu items from my restaurant.
* When I’m on the `/account` page:
  * I can see a left sidebar with a “Manage Restaurants” button.
  * When I click “Manage Restaurants”, I can see each of my restaurants displayed as a card.
  * Each restaurant card has an "Edit Menu" button.
  * When I click “Edit Menu”, I go to the "Edit Menu" page at `/restaurants/:restaurant_id/menu/manage`.
  * On the "Edit Menu" page, I can see each menu item displayed as a card, organized by type:
      * Appetizers
      * Entrees
      * Desserts
      * Beverages
  * Each menu item card has an "Delete" button.
  * When I click “Delete”, a modal opens with two buttons:
    * "No, keep" button
      * When I click "No", the modal closes.
    * "Yes, delete" button
      * When I click "Yes", the modal closes, and the deleted item's card is no longer displayed.



## Shopping Cart (Create, Read, Update, Delete)

### Read Cart Items
As a logged in user, I want to be able to view all items added to my cart.
* When I’m on any page, I can see a “Cart” button in the navigation bar, in the upper right corner.
* When I click the “Cart” button, I can see a cart modal open on the right side of the page.
* In the cart modal:
  * I can see the total number of items.
  * I can see the name of each item.
  * I can see the price of each item.
  * I can see the total cost of all items.
  * I can see a "Go to checkout" button.
    * When I click "Go to checkout", I go to the checkout page at `/checkout`, where I can see an order summary.
  * I can see an "Add items" button.
    * When I click "Add items", I go to the restaurant page at `/restaurants/:restaurant_id/menu`, where I view the menu for the restaurant and add more items from it.

### Create Cart Items
As a logged in user, I want to be able to add items to my shopping cart.
* When I am viewing a restaurant's page at `/restaurants/:restaurant_id/menu`:
  * I can see cards for all menu items.
  * When I click an item, I go to the item's page at `/menu-items/:menu_item_id`.
  * If my cart is empty, or contains items from the same restaurant:
    * I can see an "Add to order" button.
    * When I click "Add to order":
      * The item is added to my cart.

### Delete Cart Items
As a logged in user, I want to be able to delete items from my shopping cart.
* When I am viewing a restaurant's page at `/restaurants/:restaurant_id/menu`:
  * I can see cards for all menu items.
  * When I click an item, I go to the item's page at `/menu-items/:menu_item_id`.
  * If my cart contains the item:
    * I can see a "Remove from order" button.
    * When I click "Remove from order":
      * The item is removed from my cart.
* If I click the "Cart" button in the navigation bar, in the upper right corner:
  * I can see a shopping cart modal on the right side of the page.
  * In the modal, I can see each item in the cart.
  * Next to each item, I can see a trashcan button.
  * When I click the trashcan button, the item is removed from the cart.

### Shopping Cart Checkout
As a logged in user, I want to be able place an order for the items in my cart.
* If I click the "Cart" button in the navigation bar, in the upper right corner:
  * I can see a shopping cart modal on the right side of the page.
  * In the modal, I can see a "Go to checkout" button.
  * When I click "Go to checkout", I go to the checkout page at `/checkout`.
  * On the checkout page, I can see a "Place Order" button.
  * When I click "Place Order":
    * I can see an alert that says "Order successfully placed".
    * I am redirected to the "Past Orders" page at `/past-orders`.
    * I can click "Cart" in the navigation bar again, and see that the cart is now empty.



## Past Orders (Create, Read)

### View Past Orders
As a logged in user, I can see all my past orders on the "Past Orders" page at `/past-orders`.
* On the "Past Orders" page, I can see a card for each order.
* On each order card:
  * I can see the restaurant image.
  * I can see the restaurant name.
  * I can see the order total cost.
  * I can see the order date.
  * I can see the order items.

### Create New Past Orders
As a logged in user, I can re-order my past orders, assuming all menu items within that order still exist and have not been removed or updated by the restaurant.

As a logged in user, I can see all my past orders on the "Past Orders" page at `/past-orders`.
* On the "Past Orders" page, I can see a card for each order.
* On each order card, I can see a "Reorder" button.
* When I click "Reorder":
  * I go to the checkout page at `/checkout`.
  * I can click the "Cart" button in the navigation bar and see the cart modal pre-populated with the order data.
    * I can see the total number of items.
    * I can see each item in the order.
    * I can see the price of each item.
    * I can see the order subtotal.
  * On the checkout page, I can see the order summary pre-populated with the order data.
    * I can see the total number of items.
    * I can see each item in the order.
    * I can see the price of each item.
    * I can see the order subtotal, fees, taxes, and total.
    * I can see a "Place Order" button.
    * When I click "Place Order":
      * I can see an alert that says "Order successfully placed".
      * I am redirected to the "Past Orders" page at `/past-orders`.
      * I can click "Cart" in the navigation bar again, and see that the cart is now empty.


## Reviews (Create, Read, Delete)

### Read Reviews
As a logged in or logged out user, I want to be able to see the reviews for each restaurant.
* When I’m on the ‘/restaurants/:restaurant_id/menu’ page:
  * I can see a list of all reviews at the bottom of the restaurant page.
  * I can see the most recent reviews at the top of the review list.
  * For each review:
    * I can see the reviewer's first name.
    * I can see the review's star rating.
    * I can see the review's date.
    * I can see the review's text.

### Create Reviews
* When I’m on the ‘/restaurants/:restaurant_id/menu’ page:
  * If I have ordered from the restaurant in the past, I can see a "Leave a review" button beneath the menu items.
    * When I click "Leave a review", I can see a review form modal open up.
    * In the review form modal:
      * I can see a text field to write a review in.
      * I can see stars to give a rating of 1-5 stars.
      * I can see a "Submit Your Review" button.
      * When I click "Submit Your Review", the modal closes and the review displays at the top of the reviews.

### Delete Reviews
* When I’m on the ‘/restaurants/:restaurant_id/menu’ page:
  * If I have left a review in the past, I can see a "Delete Review" button on my review.
    * When I click "Delete Review", I can see a modal open up to confirm the deletion.
    * In the review deletion modal I can see two buttons:
      * I can see a "Delete My Review" button.
        * When I click "Delete My Review", the modal closes, the review is no longer displayed on the page, and the "Leave a review" button appears again.
      * I can see a "Keep My Review" button.
        * When I click "Keep My Review", the modal closes and the review is still displayed on the page.