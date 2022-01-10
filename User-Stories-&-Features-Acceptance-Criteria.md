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

#### Acceptance Criteria

- [ ] A link appears in the navigation to register as a new user (only when not logged in)
- [ ] A link appears on the login page to register as a new user (only when not logged in)
- [ ] When an unregistered user clicks on the registration link/button, they are prompted to enter a desired username, email address, and password, and to confirm their password.
- [ ] If the registration information is invalid, the unregistered user is alerted of the errors in their input(s).
- [ ] If the registration information is valid, a new user is created and the user is logged in.
- [ ] Once successfully registered and logged in, the user is redirected to their profile/splash page and links to post reviews, view their reviews, post recipes, view their recipes, view their collections will appear.

### Log In

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email or username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log in form.
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

#### Acceptance Criteria

- [ ] User can enter email and password in a login form.
- [ ] Upon successful completion of the log-in form, the website will redirect user to the homepage of the website.
- [ ] When user enters invalid data on the login form, the page will inform user of the failed validations and repopulate the form with the valid entries (except password), so that the user can try again without needing to refill every input field.
- [ ] When clicking the add or update information, the page will render a form for the user to update the information.
- [ ] When a user submits the form, they will be able to view their new profile information without needing to refresh the page.
- [ ] A user may not update profile features of other users.

### Log Out

* As a logged in user, I can log out of my account so I can ensure that it isn’t used without my permission.
    * When I am on any page and I am logged in, I would like to be able to click a button in the navigation bar to log out.
* When I click the log out button and navigate to a different page, I should remain logged out.
* When I am logged out, I can log in with a different account.
* When I am logged out, I should be able to log back in.

#### Acceptance Criteria

- [ ] When the user is logged in, a button appears in the navigation bar to log out.
- [ ] When the user clicks this button, the session ends and the user is logged out.
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in.
- [ ] The logged out user can log in with a separate account without issue.

### Demo User Enablement

* As an unregistered and unauthorized user who wants to demo Recipeople, I can enter the site via a single-button click on the login and signup form
    * so that I can view features of the website without creating an account.

#### Acceptance Criteria
- [ ] On the login page, any user can view a “Log in as Demo User” button.
    - [ ] Upon clicking the button, the user can access all features of the site with session-based authentication.

## Images

### Create Images
* As a logged in user, when I am on the `/images` page, I can upload images to share with other users.
    * I can see a `Upload Image` button when I am on the `/image` page.
* When I click the `Upload Image` button, I see a form for uploading a new image.
* When I enter invalid data on the `Upload Image` form, the page will inform me of the failed validations and repopulate the form with the valid entries
    * so that I can try again without needing to refill every input field.
* I can see a button to submit the image.

#### Acceptance Criteria.
- [ ] A logged in user who is on the `/images` page, the users sees a `Upload Image` button.
- [ ] When clicking the button, takes user to a form for uploading image
- [ ] Form has inputs where the user can enter the name of the image and the image URL.
- [ ] When user enters invalid data on the login form, the page will inform user of the failed validations and repopulate the form with the valid entries (except password), so that the user can try again without needing to refill every input field.
- [ ] A button to submit the image will appear at the bottom of the form.
- [ ] When a user submits the image, the user will be redirected to `/images/:imagesId`, where it can be viewed by other users.

### Viewing images
* As a logged in or logged out user, I can view the most recently posted images.
* If I am not the creator of the image, I will not be able to edit the image.

#### Acceptance Criteria
- [ ] When any user is on home page, the user can see most recent 9 images.
- [ ] The user can click on a image to view its details (name, description).
- [ ] Only the user who created the image can edit the image if they are logged in.

### Editing Images
* As a logged in user visiting `/images/:imageId`, I can edit the images that I have created
    * so that I can fix any errors or make changes to the image.
* I should not be able to edit any images that I have not created.

#### Acceptance Criteria
- [ ] When the user is viewing a image that they have created, the user can click a button to edit the image.
- [ ] When pressing the button, the user will be taken to a pre-filled form with the image’s information. The user can then change any of the sections that the user would like.
- [ ] When the user presses the submit button, the image will update and the changes will be shown on the website.
- [ ] When viewing a image that the user did not create, the user will not be able to edit the image.

### Deleting Images
* As a logged in user visiting `/images/:imageId`, I can delete the images that I have created
    * so that when I no longer want to share an image with others, I can remove it.
* I should not be able to delete any images that I have not created.

#### Acceptance Criteria
- [ ] When the user is viewing a image that they have created, the user can click a button to delete their image.
- [ ] The image will be deleted from the database and will no longer appear on the app.