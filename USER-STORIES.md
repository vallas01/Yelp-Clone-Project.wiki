# USER STORIES
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the `/signup` page:
        * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the sign-up form.
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.

Acceptance Criteria:
* There should be a sign-up form that pops up when the user clicks on the "Sign Up" button.
* If the form is submitted with invalid data, the form should re-render with error messages.
* There should be a "Cancel" button on the form, that when clicked, redirects the user back to the home page without signing up.
* The website should log the user in after successfully submitting a sign up form, and redirect them to the songs page.

### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the `/login` page:
        * I would like to be able to enter my email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the log-in form.
    * When I enter invalid data in the log-in form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.

Acceptance Criteria:
* There should be a log in form that pops up when the user clicks on the "Log In" button.
* If the form is submitted with invalid data, the form should re-render with error messages.
* There should be a "Cancel" button on the form, that when clicked, redirects the user back to the home page without logging in.
* The website should log the user in after successful submission, and redirect them to the songs page.

### Demo Login
* As an unregistered and unauthorized user, I would like an easy to find button on homepage to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on the homepage:
        * I can click on a Demo User button to log me in and allow me access as a normal user.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.

Acceptance Criteria:
* There should be a "Demo Log In" button on the homepage.
* The website should log the user in as a test user, and redirect the user to the songs page.
* There should be a "Demo Log Out" button, that when clicked, redirects the user back to the home page without logging in.

### Log Out
* As a logged-in user, I want to log out via an easy to find `/logout` button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to the home page displaying music.
            * So that I can easily log out to keep my information secure.

Acceptance Criteria:
* There should be a "Log Out" button on the home page or profile page.
* When users click the "Log Out" button, log the user out and redirect them to the home page.






## Businesses
### Creating a Business
* As a logged in user, I can create a new business...
    * So that I can share my business with customers and get proper feedback.
    * So that I can share pictures and easy-to-access information to potential customers.

Acceptance Criteria:
* There should be a 'create a new business' button in the navbar that directs to ```user/businesses/new``` form to create a new business.
* The user can add in details about the business including: name, location, hours, category/type of restaurant, menu/food offered, photos, and description.
* If the form is submitted with invalid data the form should re-render with error messages.
* if the form is submitted correctly, the user should be redirected to the ```/business/businessId``` page.
* The form should have a 'Cancel' button that redirects the user back to the previous page.

### Viewing Businesses
* As a logged out user, I want to be able to browse the website and view all the available businesses...
    * So that I can explore and find new businesses to eat at.
    * So that I can see the reviews of businesses and decide whether I want to purchase food from a specific business.
* As a logged in user, I want to be able to browse the website and view all the available businesses...
    * So that I can rate and review a business and provide a feedback.
    * So that I can add photos of the business.

Acceptance Criteria:
* There should be a list of recently reviewed businesses on the home page.
* There should be a ```business/list``` page that shows all the businesses that match the search and filter options selected by the user.
* The user should be able to select a business of interest and see business photos and details.
* The logged in user should be able to rate and review a specific business.


### Editing Businesses
* As a logged in user, I want to be able to edit my created businesses by clicking an 'Edit' button associated with my business.
  * When I'm on the ```/businesses/:businessid``` page:
    * I can click "Edit" to make permanent changes to my business.
      * So that I can update my business's menu. 
      * So that I can update my business's hours
      * So that I can update my business's description and hours. 

Acceptance Criteria: 
 * There should be a button that opens the edit form and says 'Edit Business'.
 * Edit button should not be accessible by user that is not logged in nor by a user that is not the owner of the business.
 * Edit form should allow user to: remove a business, update the details of the business, update the logo of the song, update the menu of the business.
 * There should be a "Cancel" button on the form that closes the edit form.
 * There should be a "Save Changes" button on the form that permanently updates the business.


### Deleting Businesses
* As a logged in user, I want to be able to delete my businesses by clicking a 'Delete' button associated with the specific business.
  * When I'm on the ```/businesses/:businessId``` page:
    * I can click "Delete" to permanently delete business I have posted. 
      * So that if I shut down my business, I can remove it from the website

Acceptance Criteria:
 * There should be a confirmation form that pops up when user clicks the "delete" button with a message warning the user that the deletion will be permanent.
 * When user confirms the deletion, the business should be permanently removed from the application and the database.
 * Delete button of a business should only be accessible by the logged-in owner of the business.

### Map
* When I get a list of businesses from my search, I want to see a map showing all the business locations from my search result.
    * When I'm on the `business/list` page:
        * I want to see the map at the top of the page and a list of businesses underneath.
        * I want to be able to scroll down through the businesses without the map moving.
    * When I mouse over a business on the map, I want to see information pop up for that business:
        * I would like to see the logo, name and address of the business.
	* I would like the pop up to disappear after mouse moves away.
    * When I click on a business location on the map, I want to be redirected to a page showing the business details.

Acceptance Criteria:
* There should be a map showing locations of each business after the search parameter is submitted.
* The map should redirect the user to the individual business when the location is clicked.

## Reviews / Ratings - Create
As a logged in user, I want to be able to write and leave one review with a rating to any business. This is so that I will be able to leave helpful feedback to other users and to businesses. 

## Reviews / Ratings - Update
As a logged in user, I want to be able to update a review to my already existing review. This is so that I will be able to fix any mistakes when writing or choosing a rating.

## Reviews / Ratings - Delete
As a logged in user, I want to be able to delete my review. This is so that I will be able to remove a review if I no longer want to have that review posted on my account.

Acceptance criteria:
* When I'm on the business page, ```/business/:businessId```, there should be a box to write a review. There should also be a star rating attached.
* If I already have a review written, there should be an edit button to change the rating and description of the review. I can then save edits mdae.
* If I already have a review written, there should be a delete button so that I can delete my own review for that business. It will be permanently deleted.


### Search function
* As an unregistered and unauthorized user, I want to be able to search restaurants by putting content in the search bar and clicking the search button.
  * When I'm on the `/` or `/restaurants` pages, there should be a search bar:
    * I can click the search bar and type in any keywords
      * I can click the "Search" button to search the keyword I typed in.
      * That should redirect me to a result page that contains restaurants and categories of restaurants related to the keyword I searched.

Acceptance Criteria:
* There should be a search bar and a search button on the nav bar of the home page or restaurant page.
* Any user can type keywords into the search bar and click the search button.
* If the search bar is not empty and the user clicks the search button, the user will be redirected to a list of restaurants or a category of restaurants related to the keyword that the user typed.

### Categories
* As a logged-in user, I want to be able to upload a business and tag it with categories of restaurants.
* As any kind of user, I should be able to click on the different categories of restaurants and be redirected to a list of restaurants that belong to specific categories.

Acceptance Criteria:
* There should be a dropdown menu containing a variety of categories that a logged-in user can tag their uploaded restaurants with.
* There should be an unordered list on the home/restaurants page that any user can click on to find restaurants of a category.


### Filter
* As a logged-in user, I want to be able to update a price tag and feature tags.
* As any kind of user, I should be able to click on the different tags of restaurants to filter the result and be redirected to a list of restaurants that applies the filter.

Acceptance Criteria:
* There should be a drop-down menu on the update review page that logged-in user can click on to update the price range and the features it has.
* There should be a price tag and unordered list on the home/restaurants page that contains a variety of tags that any kind of user can select.



# BONUS
## Search Function
* As an unregistered and unauthorized user, I want to be able to search for the songs or users that match the keyword I typed in.
  * When I'm on the `/` page, there should be a search bar:
     * I can click the search bar and type in any keywords
        * I can click the "Search" button to search the keyword I typed in.
           *  That should redirect me to a result page that contains songs and users whose name contains the keyword I searched.

Acceptance Criteria:
* There should be a search bar and a search button on the nav bar of the home page.
* Any user can type keywords into the search bar and click the Search button.
* If the search bar is not empty and the user clicks the search button, the user will be redirected to a list of songs and users whose name contains the keyword that the user typed.