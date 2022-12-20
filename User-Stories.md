# Users

### Sign Up
* I want to be able to create a new account for the site as an un-registered user.
 * When I am on the /signup page:
  * I can enter my email address and password to create an account
  * After the above, I will be given another form in which to enter my name
  * Website should log me in upon new account creation.
 * When I enter invalid data into the sign-up form:
  * I would like the website to inform me of invalid data I have input
  * I would like the website to outline the requirements for the password as I begin to type it in, validating as I go!

### Login
* I want to be able to log into the site when visiting after account creation.
* I would like to use my email address and password to log into the site.
* When I enter invalid data on the login form:
* I would like the site to inform me about invalid input in a clear manner.

### Demo User
* I would like to have access to a demo user account that can be accessed by a button on signup or login:
 * The demo user should have the privileges of an administrative user in order to test all features of the site.

### Logout
* I would like to have a logout button accessible on the account drop-down tab in the navbar.
* Upon logout I should be redirected to the home page.


## Shipping Info (Feature 1: User -> CRUD)

### Read Shipping Info
* When on my account page, i'd like to page to display a table with my Shipping Info entries in it.

### Create a new entry in the Shipping Info table for yourself
* When logged in, I would like to be able to access my account info on a page /myaccount
* I would like a button on my account page that allows me to create new shipping info for myself.

### Update Shipping
* When on my account page, I would like to see an edit button next to each entry in the Shipping Info table.
* Upon pressing the edit button, I should be redirected to a page that is identical to the original form but has been pre-populated with the info for that entry in the table.

### Delete Shipping Info
* When on my account page, I'd like a button to delete an entry that should be rendered on the edit page.
* Shipping form should have error handling.


## Billing Info (Feature 2: User -> CRUD)

### Read Billing Info
* When on my account page, i'd like to page to display a table with my Billing Info entries in it.

### Create a new entry in the Billing Info table for yourself
* When logged in, I would like to be able to access my account info on a page /myaccount
* I would like a button on my account page that allows me to create new billing info for myself.

### Update Billing
* When on my account page, I would like to see an edit button next to each entry in the Billing Info table.
* Upon pressing the edit button, I should be redirected to a page that is identical to the original form but has been pre-populated with the info for that entry in the table.

### Delete Billing Info
* When on my account page, I'd like a button to delete an entry that should be rendered on the edit page.

* Billing form should have error handling.


## Inventory (Feature 3: User -> Read)

### View Inventory
* Regardless of being logged in or not, I'd like to be able to navigate the site to see the available inventory.


## Reviews (Feature 4: User -> CRUD)

### Create a Review
* When logged in, I would like to be able to leave a review on a product page. If I am not logged in and I click on the review button I should be redirected to the login page.
* Reviews should be implemented with a button on the product page.
* Review form should have error handling

### View Reviews for a product
* When on the product page, the most recent 5 reviews should be displayed on the page.

### Edit a Review that you own
* When logged in I should be able to edit a review that I have left.

### Delete a Review that you own
* When logged into the site I should be able to delete a review that I left.

## Shopping Cart (Feature 5: User -> CRUD)
***All new users will have a unique cart with id generated for them upon account signup***

### View Cart
* When logged in I should be able to click on my cart to review it's contents.

### Add to Cart
* When logged in I should be able to add items to my cart.

### Update Cart
* When logged in I should be able to change the quantity of each type of item in my cart.

### Delete Cart Contents
* When logged in I should be able to delete an item or the entire contents of the cart.

Bonus: 
### Checkout
* I should be able to press a checkout button in the cart page to complete my order.



# Administrator

## Inventory (Feature 3: Admin -> CRUD)

### Add new items to Inventory
* While logged in as an admin I should be able to add new items to the inventory table.

### Edit items in Inventory
* While logged in as an admin I should be able to edit the info for a particular item.

### Delete items from Inventory
* While logged in as an admin I should be able to delete an item from the inventory.


## Sales Engineers (Feature 6: Admin -> CRUD)

### View current sales team
* All users should be able to visit the sales persons page /sales

### Add a new sales person to the team
* While logged in as an admin I should be able to add new sales team members.

### Edit sales person info
* While logged in as an admin I should be able to edit the info for members of the sales team.

### Delete a sales engineer
* While logged in as an admin I should be able to remove members of the sales team.


## Product Images (Feature 7: Admin -> CRUD)

### View product images
* Product images should be rendered on the product page and be viewable by all users of the site.

### Add new images for a product
* While logged in as an admin I should be able to be able to add pictures for each product.

### Edit an image for a product
* While logged in as an admin I should be able to replace an image url with new one.

### Delete images for a product
* While logged in as an admin I should be able to remove images for a product.


# BONUS

## Search Bar

**Enable search functionality for the site!!**


## Help Bot

**Create a Help Bot for the site where you can chat live with a representative**