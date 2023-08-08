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
    * I can log out of my account and be redirected to a page displaying the landing page.
      * So that I can easily log out to keep my information secure.

## store

### Create Store

* As a logged in user, I want to be able to register new store.
  * When I'm on the `/stores/register` page:
    * I would like to be able to enter my store's details on a clearly laid out form.
    * I can register and submit a new store.
      * So that I can start to serve dishes though the store.
    * I will be redirected to my newly created store page after i successfully created one.
  * When I enter invalid data on the store-register form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
      * So that I can try again without needing to refill forms I entered valid data into.
    

### Viewing Store

* As a logged in or logged out user, I want to be able to view a selection of the stores.
  * When I'm on the `/stores` page:
    * I can view the stores.
      * So that I can select a store I want to start an order.
  * When I'm on the `/:username/stores` pages:
    * I can view the stores owned by myself.

* As a logged in or logged out user, I want to be able to view a specific store and its associated food items and comments.
  * When I'm on the `/stores/:id` page:
    * I can view the details of the store, as well as the associated food items and comments.
      * So that I can select the dishes I want to order, or add a comment for the store.

### Updating Store

* As a logged in user and store owner, I want to be able to edit my store by clicking an Edit button associated with the store.
  * When I'm on the  `/stores/:id`, or `/:username/stores` pages:
    * I can click "Edit" to make permanent changes to store I have registered.
      * So that I can fix any errors I make in my restaurant.
      * I will be redirected to my newly updated store page after I successfully updated it.

### Deleting Store

* As a logged in user and store owner, I want to be able to delete my store by clicking a Delete button associated with the store.
  * When I'm on the  `/stores/:id`, or `/:username/stores` pages:
    * I can click "Delete" to permanently delete a store I have registered.
      * So that when I need to shut down my store, I can remove it.
    * I will be redirect to the view all owned store page after I successfully delete the store.


## dish

### Create Dish

* As a logged-in user, I want to add dishes offered by my store.
  * When I'm on the `/store/:id/dishes/new` page:
    * I would like to be able to enter my dish's details on a clearly laid out form.
    * I can add submit a new dish for a store.
      * So that I can start to serve this dish though the store.
    * I will be redirected to my newly created dish detail page after i successfully created one.
  * When I enter invalid data on the new dish form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
      * So that I can try again without needing to refill forms I entered valid data into.
    

### Viewing Dishes

* As a logged in or logged out user, I want to be able to view a selection of the dishes.
  * When I'm on the `/store/:id` page:
    * I can view all the dishes offered by this store.
      * So that I can select the dishes I want to order.

* As a logged in or logged out user, I want to be able to view a specific dish and the store it belongs to.
  * When I'm on the `/stores/:storeId/dishes/:dishId` page:
    * I can view the details of this dish, as well as the store name it belongs to.
      * So that I can order this dish.

### Updating Dish

* As a logged in user and store owner, I want to be able to edit the dish belongs to my store by clicking an Edit button associated with this dish.
  * When I'm on the  `/stores/:storeId/dishes/:dishId` pages:
    * I can click "Edit" to make permanent changes to dish I have added.
      * So that I can fix any errors I make in this dish.
    * I will be redirected to my newly updated dish detail page after i successfully updated one.

### Deleting Dish

* As a logged in user and store owner, I want to be able to delete my dish by clicking a Delete button associated with the dish detail page.
  * When I'm on the  `/stores/:storeId/dishes/:dishId` pages:
    * I can click "Delete" to permanently delete a dish offered my store.
      * So that when my store is no longer offer this dish, I can remove it.
    * I will be redirected to the store page after I successfully delete a dish belongs to the store.