# Users

### Sign Up
* I want to be able to create a new account for the site as an un-registered user.
* When I am on the /signup page:
  * I can enter my email address and password to create an account
    * After the above, I will be given another form in which to enter my name
    * Website should log me in upon new account creation.
  * When I enter invalid data into the sign-up form:
    * I would like the website to inform me of invalid data I have input and indicate the bounds of that input.
    * I would like the website to outline the requirements for the password as I begin to type it in, validating as I go!

### Login
* I want to be able to log into the site when visiting after account creation.
* When I am on the /login_form page:
  * I would like to use my email address and password to log into the site.
  * When I enter invalid data on the login form:
    * I would like the site to inform me that I have entered Invalid Credentials without being too specific.

### Logout
* I would like to have a logout button accessible on the account drop-down tab in the navbar.
* Upon logout I should be redirected to the home page.

### Demo User
* I would like to have access to a demo user account that can be accessed by a button on signup or login:
* The demo user should possess all privileges necessary to test all features of the site.


# Shopping Cart (Feature 1: CRUD)
***All new users will have a unique cart with id generated for them upon account signup***

### When on the /cart page:
### View Cart
* When logged in I should be able to click on my cart to review it's contents.

### Add to Cart
* When logged in I should be able to add items to my cart.

### Update Cart
* When logged in I should be able to change the quantity of each particular item in my cart.
  * I should be informed of any invalid quantities I enter into the cart interface.

### Delete Cart Contents
* As a logged in user I should be able to delete an item or the entire contents of the cart.

### Place an Order
* As a logged in user I would like to ultimately place an order for the items in my shopping cart.

# Shipping Info (Feature 2: CRUD)

### When on the /account page:

### Read Shipping Info
* When on my account page, I'd like to see a table with my Shipping Info entries in it.

### Create a new entry in the Shipping Info table
* I would like a button on my account page that allows me to create new shipping info entries.
* Form should inform me of input errors and clarify the bounds of those inputs!

### Update Shipping
* When on my account page, I would like to see an edit button next to each entry in the Shipping Info table.
* Upon pressing the edit button, I should be redirected to a page that is identical to the original form but has been pre-populated with the info for that entry in the table.
* Form should inform me of input errors and clarify the bounds of those inputs!

### Delete Shipping Info
* When on my account page, I'd like a button to delete an entry that should be rendered on the edit page.
* Shipping form should have error handling.
* Form should inform me of input errors!

# Billing Info (Feature 3: CRUD)

### When on the /account page:

### Read Billing Info
* When on my account page, I'd like to see a table with my Billing Info entries in it.

### Create a new entry in the Billing Info table
* I would like a button on my account page that allows me to create new shipping info entries.
* Form should inform me of input errors and clarify the bounds of those inputs!

### Update Billing
* When on my account page, I would like to see an edit button next to each entry in the Shipping Info table.
* Upon pressing the edit button, I should be redirected to a page that is identical to the original form but has been pre-populated with the info for that entry in the table.
* Form should inform me of input errors and clarify the bounds of those inputs!

### Delete Billing Info
* When on my account page, I'd like a button to delete an entry that should be rendered on the edit form.
* Billing form should have error handling.
* Form should inform me of input errors and clarify the bounds of those inputs!
