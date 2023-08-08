# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, phone number, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the user menu.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the splash page.
      * So that I can easily log out to keep my information secure.

## ShoppingCarts

### Add Dishes to Cart

* As a logged in user, I want to add dishes to my shopping cart.
  * When I'm on the `/stores/:storeId/dishes/:dishId` page:
    * I can click an "Add 1 to order" button in the dish detail page.
      * So that I can select the dish I want to purchase.
    * After clicking "Add 1 to order":
      * The dish I desired is added in the cart and will be ready to purchase.
  * When I'm on the `/stores/:storeId` page:
    * I can click an "+" button next to a dish.
      * So that I can select dishes I want to purchase.
     * After clicking "Add 1 to order":
      * The dish I desired is added in the cart and will be ready to purchase.




### View Cart

* As a logged in user, I want to view all the dishes in my shopping cart.
  * When I'm on the home page and press the cart button on the right of the navigation bar:
    * A modal will pop up and I can see a list of all the shopping carts from different stores and dishes I've added.
      * When I click  a specific shopping cart inside my shopping carts menu:
        * I can see a list of all dishes I've added, including their quantities and prices.
        * So that I can review my selections and make any necessary changes before purchasing.

### Update Cart Quantity

* As a logged-in user, I want to change the quantity of a dish in my shopping cart.
  * When I'm on the home page and press the cart button on the right of the navigation bar:
    * A modal will pop up and I can see a list of all the shopping carts from different stores and dishes I've added.
      * When I click  a specific shopping cart inside my shopping carts menu:
        * Next to each dish, I can adjust the quantity using arrow buttons.
          * So that I can decide on the exact number of portions I want to purchase.

### Remove Dishes or Clear Cart

* As a logged-in user, I want to remove individual dishes or clear my entire cart.
  * When I'm on the home page and press the cart button on the right of the navigation bar:
    * A modal will pop up and I can see a list of all the shopping carts from different stores and dishes I've added.
      * When I click  a specific shopping cart inside my shopping carts menu:
        * Next to each dish, I can remove the dish using arrow buttons.
        * When I click a "..." button next to the store name:
          * I can find and click a "Clear Cart" button to remove all dishes.

### Checkout and Complete Order

* As a logged-in user, I want to proceed to checkout and finalize my purchase.
  * On the shopping cart detail page:
    * I can click a "Checkout" button to review my final order.
    * I can then click a "Complete Order" button to finalize my purchase.
      * So that I can confirm my order and get my dishes delivered to me.

## Comments

### Post Comments(On Stores)

* As a logged-in user, I want to post comments on stores or dishes.
  * When I'm on the `/stores/:storeId` page:
    * I can see a comment input field where I can type and submit my comment.
      * So that I can share my thoughts and feedback about the store or dish with other users.

### View Comments(On Stores)

* As a logged-in or logged-out user, I want to view comments left by other users on stores and dishes.
  * When I'm on the `/stores/:storeId` page:
    * I can see a list of comments left by other users.
      * So that I can learn about the experiences and opinions of other users.

### Edit or Delete Comments(On Stores)

* As the author of a comment, I want to be able to edit or delete my comments.
  * When I view a comment I've posted:
    * I can click an "Edit" button to modify my comment.
    * I can click a "Delete" button to remove my comment.
      * So that I can correct mistakes or change my feedback if I change my mind.

## Stores

### Viewing Store

* As a logged in or logged out user, I want to be able to view a selection of the stores.
  * When I'm on the `/stores` page:
    * I can view the stores.
      * So that I can select a store I want to start an order.

* As a logged in or logged out user, I want to be able to view a specific store and its associated food items and comments.
  * When I'm on the `/stores/:id` page:
    * I can view the details of the store, as well as the associated food items and comments.
      * So that I can select the dishes I want to order, or add a comment for the store.


## Dishes

    
### Viewing Dishes

* As a logged in or logged out user, I want to be able to view a selection of the dishes.
  * When I'm on the `/store/:id` page:
    * I can view all the dishes offered by this store.
      * So that I can select the dishes I want to order.

* As a logged in or logged out user, I want to be able to view a specific dish and the store it belongs to.
  * When I'm on the `/stores/:storeId/dishes/:dishId` page:
    * I can view the details of this dish, as well as the store name it belongs to.
      * So that I can order this dish.

