# Users
## Feature: Sign Up
As an unregistered and unauthorized user, I want to be able to create an account via a signup form. I would like to see a signup modal with form after clicking the *create one* link located on the login modal.

### When I'm on the signup modal:
- I would like to be able to enter my first name, last name, email, username, preferred password, and skin type on a clearly laid out form. I would also like to be able to upload an image from my computer to serve as my account profile image.
- I would like the website to log me in upon successful completion of the sign-up form so that I can seamlessly access the site's functionality.
### When I enter invalid data on the sign-up form:
- I would like the website to inform me of the validations that I failed to pass and have the ability to fill out the fields again with valid information. Example: *Password must be at least 8 characters long* or *Username is already in use*.


<br>


## Feature: Log In
- As a registered and unauthorized user, I want to be able to log in to the website via a login form. I would like to see a login modal with form after clicking the *Enter* button located on the splash page.

### When I'm on the login modal:
- I would like to be able to enter my email and password on a clearly laid out form.
- I would like the website to log me in upon successful completion of the login form so that I can seamlessly access the site's functionality.
- When I enter invalid data on the login form, I would like the website to inform me of the validations I failed to pass and have the ability to fill out the fields again with valid information.


<br>


## Feature: Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on the login modal to allow me to enter the website as a demo user without needing to sign up for an account or log in.
- After logging in to the website by clicking the demo user button, I should be able to test all features and functionality of the website.


<br>


## Feature: Log Out
- As a logged in user, I want to see a "Log out" button within the navigation menu so that I am immediately logged out of my account when I click it.

### While on any page of the site:
- I can log out of my account and be redirected to the splash page (`/` route).


<br>


## Feature: Navigation
- As a logged in user, I want to see a "hamburger menu" button near the top-left corner of the screen, which when clicked, will expand to display a list of navigation items.
- When the hamburger menu button is expanded, I should be able to see my profile image as well as links to navigate to the products, collections, and favorites pages. A Log out button should also be immediately visible.
- If I click anywhere on the page outside of the navigation menu, I should see the navigation menu collapse back into a simple hamburger menu button.


<br>


## Feature: View User Products
- As a logged in user, I would like to access the products page (`/users/current/products` route) by clicking on the *products* navigation item. When I am on the products page:

### If I do not have any products added:
- I should immediately see the text "You have not added any products!" on the products page.
- Below the "Products" heading, I should see the text "0 items" as well as a "Create A Product" button and a search icon button.
### If I have added products: 
- I should immediately see all of the products I have created on the products page. I should be able to see each product's preview image, brand name, and product name. If I click on a product tile, I should see a modal appear detailing all of the information that was provided of the product upon product creation.
- Below the "Products" heading, I should see the number of products that I have created as well as a "Create A Product" button and a search icon button.


<br>


## Feature: Create A Product
- As a logged in user, I would like to be able to add a product to my account by clicking on the "Create A Product" button located on the products page:

### When I'm on the Create A Product modal:
- I would like to be able to enter information of the product I would like to track in my account. I should be able to see input fields to provide product information regarding its brand name, name, type, description, key ingredients, website link, and preview image.
- As I am entering data into the create a product form, I should see the "Create" button enabled once all pertinent fields are filled out and notice that supplying information on the product's key ingredients and website link are optional.
- If I click on the "Create" button and do not see any validation error messages, the modal should close and I should see my product created and added to the products page.

### When I enter invalid data on the create a product form:
- When I enter invalid data on the create a product form, I would like the website to inform me of the validations I failed to pass and have the ability to fill out the fields again with valid information. The modal should also not close until all validation errors have been resolved or if I decide to exit out of the form.



<br>


## Feature: Update A Product
- As a logged in user, I would like to be able to update an existing product via an update a product form by clicking on the "Edit" option. I should see the "Edit" option after clicking on the tile of the product to be edited, followed by clicking on the vertical ellipsis icon button.

### When I'm on the Update A Product modal:
- I should see an update a product form that mimics the structure of the create a product form.
- I should be able to see the selected product's current data pre-filled into the form input fields and have the ability to change any of the data on the form as desired.
- The "Update" button should be immediately visible and enabled whether product data was changed or not.
- If I click on the "Update" button and do not see any validation error messages, the modal should close and I should see my product updated on the products page.

### When I enter invalid data on the update a product form:
- When I enter invalid data on the update a product form, I would like the website to inform me of the validations I failed to pass and have the ability to fill out the fields again with valid information. The modal should also not close until all validation errors have been resolved or if I decide to exit out of the form.



<br>


## Feature: Delete A Product
- As a logged in user, I would like to be able to delete an existing product by clicking on the "Delete" option. I should see the "Delete" option after clicking on the tile of the product to be deleted, followed by clicking on the vertical ellipsis icon button.

### When I'm on the Delete A Product modal:
- I should see text that names the product to be deleted as well as a clear "Yes" and "No" button to confirm my choice to delete the selected product.
- If I click on the "Yes" button, the modal should close and the product should no longer be on the products page as it had been deleted from the database.
- If I click on the "No" button, the modal should close and I should still be on the page I was on before opening the delete a product modal.


<br>


## Feature: View User Collections
- As a logged in user, I would like to access the collections page (`/users/current/collections` route) by clicking on the *collections* navigation item. When I am on the collections page:

### If I do not have any collections added:
- I should immediately see the text "You have not added any collections!" on the collections page.
- Below the "Collections" heading, I should see the text "0 items" as well as a "Create A Collection" button and a search icon button.
### If I have added collections: 
- I should immediately see all of the collections I have created on the collections page. I should be able to see each collection's tile containing the images of the first four products in the collection as well as the collection's name. 
- If I click on a collection tile, I should see a modal appear displaying the collection's name, number of products within that collection, and tiles of each product within the selected collection. Each product tile within the selected collection modal should have a "View" button that when clicked, opens up a modal with details of that product.
- Below the "Collections" heading, I should see the number of collections that I have created as well as a "Create A Collection" button and a search icon button.


<br>


## Feature: Create A Collection
- As a logged in user, I would like to be able to create a collection by adding products I have added to it by clicking on the "Create A Collection" button located on the collections page:

### When I'm on the Create A Collection modal:
- I should be able to see an input field that would allow me to name my collection, as well as search bar to find products to add to my collection.
- As I am creating my collection, I should see the "Create Collection" button enabled once all pertinent fields are filled out.
- If I click on the "Create Collection" button and do not see any validation error messages, the modal should close and I should see my collection created and added to the collections page.

### When I enter invalid data on the create a collection form:
- When I enter invalid data on the create a collection form, I would like the website to inform me of the validations I failed to pass and have the ability to fill out the fields again with valid information. The modal should also not close until all validation errors have been resolved or if I decide to exit out of the form.



<br>


## Feature: Update A Collection
- As a logged in user, I would like to be able to update an existing collection via an update a collection form by clicking on the "Edit" option. I should see the "Edit" option after clicking on the tile of the collection to be edited, followed by clicking on the vertical ellipsis icon button.

### When I'm on the Update A Collection modal:
- I should see an update a collection form that mimics the structure of the create a collection form.
- I should be able to see the selected collections's current data pre-filled into the form input fields and have the ability to change any of the data on the form as desired.
- The "Update" button should be immediately visible and enabled whether the collection's data was changed or not.
- If I click on the "Update" button and do not see any validation error messages, the modal should close and I should see my collection updated on the collections page.

### When I enter invalid data on the update a collection form:
- When I enter invalid data on the update a collection form, I would like the website to inform me of the validations I failed to pass and have the ability to fill out the fields again with valid information. The modal should also not close until all validation errors have been resolved or if I decide to exit out of the form.



<br>


## Feature: Delete A Collection
- As a logged in user, I would like to be able to delete an existing collection by clicking on the "Delete" option. I should see the "Delete" option after clicking on the tile of the collection to be deleted, followed by clicking on the vertical ellipsis icon button.

### When I'm on the Delete A Collection modal:
- I should see text that names the collection to be deleted as well as a clear "Yes" and "No" button to confirm my choice to delete the selected collection.
- If I click on the "Yes" button, the modal should close and the collection should no longer be on the collections page as it had been deleted from the database.
- If I click on the "No" button, the modal should close and I should still be on the page I was on before opening the delete a collection modal.



<br>


## Feature: View Favorites
- As a logged in user, I should be able to view all of my favorited products and collections on a single webpage. I should be able to access the favorites page (`/users/current/favorites`) by clicking on the *favorites* navigation item. When I am on the favorites page:

### If I do not have any favorited products or favorited collections:
- I should immediately see the text "You have not favorited any products yet!" and/or "You have not favorited any collections yet!".
- Below the "Favorite Products" and "Favorite Collections" headings, I should see the text "0 items" as well as a search bar.

### If I have favorited products and/or favorited collections: 
- I should immediately see all of the favorited products and/or favorited collections on a single webpage.
- If I have any favorited products, I will see each product contained in a tile structured in the same manner as a product tile within the products page.
- If I have any favorited collections, I will see each collection contained in a tile structured in the same manner as a collection tile within the collections page.
- If I click on a favorited product or favorited collection tile, I should see details about the selected product or selected collection within a modal.



<br>


## Feature: Add A Favorite
- As a logged in user, I should be able to favorite any existing product or collection.

### If I am on the products page (`/users/current/products`):
- I should be able to click on the star icon that is contained on each product tile to add the selected product to the favorites page. When the star icon is clicked, the star should immediately be filled in with a green color.

### If I am on a product's detail modal:
- I should be able to click on the star icon that is located just above the product's detail modal to add the selected product to the favorites page. When the star icon is clicked, the star should immediately be filled in with a green color.

### If I am on the collections page (`/users/current/collections`):
- I should be able to click on the star icon that is contained on each collection tile to add the selected collection to the favorites page. When the star icon is clicked, the star should immediately be filled in with a green color.

### If I am on a collection's detail modal:
- I should be able to click on the star icon that is located just above the collection's detail modal to add the selected collection to the favorites page. When the star icon is clicked, the star should immediately be filled in with a green color.



<br>


## Feature: Remove A Favorite
- As a logged in user, I should be able to unfavorite any existing product or collection.

### If I am on the products page (`/users/current/products`):
- I should be able to click on the star icon that is contained on each product tile to remove the selected product from the favorites page. When the star icon is clicked, the star should immediately change from having a filled-in green color to being unfilled.

### If I am on a product's detail modal:
- I should be able to click on the star icon that is located just above the product's detail modal to remove the selected product from the favorites page. When the star icon is clicked, the star should immediately change from having a filled-in green color to being unfilled.

### If I am on the collections page (`/users/current/collections`):
- I should be able to click on the star icon that is contained on each collection tile to remove the selected collection from the favorites page. When the star icon is clicked, the star should immediately change from having a filled-in green color to being unfilled.

### If I am on a collection's detail modal:
- I should be able to click on the star icon that is located just above the collection's detail modal to remove the selected collection from the favorites page. When the star icon is clicked, the star should immediately change from having a filled-in green color to being unfilled.

### If I am on the favorites page (`/users/current/favorites`):
- I should be able to click on the star icon that is contained on each product and collection tile to remove the selected product or selected collection from the favorites page. When the star icon is clicked, the star should immediately change from having a filled-in green color to being unfilled.



<br>


## Feature: Search
As a logged in user, I should have the ability to search for any existing product or collection in my account.

### If I am on the products page (`/users/current/products`):
- Below the "Products" heading, I should be able to see a search icon button.
- When I click on the search icon button, a search bar should immediately appear on the screen and I should be able to type into it any product I would like to search for. To see results, I can search for a product by brand name or product name.
- If my search input is successful, I should be able to see a list of products matching my input and clicking on a search result would display a modal detailing the selected product's information.

### If I am on the collections page (`/users/current/collections`):
- Below the "Collections" heading, I should be able to see a search icon button.
- When I click on the search icon button, a search bar should immediately appear on the screen and I should be able to type into it any collection I would like to search for by collection name.
- If my search input is successful, I should be able to see a list of collections matching my input and clicking on a search result would display a modal detailing the selected collection's information.

### If I am on the favorites page (`/users/current/favorites`):
- Below the "Favorite Products" and "Favorite Collections" headings, I should be able to see a search bar.
- As I type into either search bar, I should see results appear below the search bar in the form of a product or collection tile if my search input matches at minimum the first letter of a product's brand name, a product's name, or a collection's name.
- If my search input is successful, clicking on a result should display a modal detailing either the selected product or selected collection's information.
- If my search input is unsuccessful, I should not see any results appear below the search bar.
- If I remove my input from the search bar, I should see all of the favorited products and/or favorited collections within their respective sections.