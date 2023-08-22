# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.


## Products

### Create Products

* As a logged in user, I want to be able to create new products.
  * When I'm on the `/products/new` page:
    * I can write and submit a new product.
      * So that I can share my music with the world.
    * Once I've created the product, I should be redirected to its product detail page.

### Viewing Products

* As a logged in _or_ logged out user, I want to be able to view a selection of products.
  * When I'm on the `/products` page:
    * I can view the ten most recently created products.
      * So that I can review and read other artists' products.

* As a logged in _or_ logged out user, I want to be able to view a specific product and its associated reviews and tags.
  * When I'm on the `/products/:id` page:
    * I can view the details of the product, as well as the associated reviews and tags.
      * So that I can read and interact with the products of other artists, and add my own reviews and tags.

### Updating Products

* As a logged in user, I want to be able to edit my products by clicking an Edit button associated with the products.
  * When I'm on the `/products/user` page:
    * I can click "Edit" to make permanent changes to products I have created.
      * So that I can fix any errors I make in my products.

### Deleting Products

* As a logged in user, I want to be able to delete my products by clicking a Delete button associated with the product.
  * When I'm on the `/products/user` page:
    * I can click "Delete" to permanently delete a product I have created.
      * So that when I realize I shouldn't have made my music public, I can easily remove it.
    * I want to be prompted to confirm deleting a product before it happens.


## Reviews

### Create Reviews

* As a logged in user, I want to be able to create new reviews about a product.
  * When I'm on the `/products/:id` page:
    * I can write and submit a new review as long as I haven't submitted one already on that particular product.
    * As an authenticated user, when posting a review, I want to set a star rating from 1 to 5.
    * As an authenticated user, when posting a review, if I forgot to enter text or a rating for the message, I want to see a friendly error.

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view all reviews associated with a product.
  * When I'm on the `/products/:id` page:
    * I can view all reviews associated with a product.

### Updating Reviews

* As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the review.
  * When I'm on the `/products/:id` page:
    * I can click "Edit" to make permanent changes to reviews I have created.
      * So that I can fix any errors I make in my review.

### Deleting Reviews

* As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the review.
  * When I'm on the `/products/:id` page:
    * I can click "Delete" to permanently delete a review I have created.
      * So that when I realize I shouldn't have written that review, I can easily remove it.
    * I want to be prompted to confirm deleting a product before it happens.


## Search

### Searching Products

* Users should be able to search for products by the track name and artist name  of a product in a search bar on the homepage.

### Searching Tags

* Users should be able to search for products by tags on a product in a search bar on the homepage.


## Tags

### Creating Tags

* As a logged in user, I want to be able to add a tag to an existing product.
  * When I'm on the `/products/:id` page:
    * I can use a dropdown to search tags and choose one to add to a product.

### Viewing Tags

* As a logged in or logged out user, I want to be able to view the tags on an existing product. 
  * When I'm on the `/products/:id` page:
    * I can view all tags associated with a product.
  * When I'm on the `/products/:tag_id` page:
    * I can view all products associated with a tag. 