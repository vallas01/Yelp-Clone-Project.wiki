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