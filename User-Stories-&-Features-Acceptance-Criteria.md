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

### User Profile Pages

* As an authenticated user, I want to be able to see other user's profile pages.
  * When I'm on the `/users/:userId` page:
    * I would like to be able to see their username, profile icon, description, photostream, and their albums (if any).
    * I should not be able to edit the profile of a person who is not me.
* When I am logged in, I want to see a button to navigate to my own user profile (`/users/:userId`).
* When I navigate to my own user profile (`/users/:userId`), I would like to be able to see a button to edit my profile.
* When I click on the button, I would like to see a form to edit my profile. The form will pre-populate with my current data.
  * When I enter invalid data on the `Edit Profile` form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

#### Acceptance Criteria

- [ ] A link appears in the navigation to register as a new user (only when not logged in)
- [ ] When a user creates an image, a link appears in the `/images/:imagesId` page that directs to that person's user profile.
- [ ] When an authorized user navigates to their user profile page (`/users/:userId`), they will see a button to edit their user profile.
    - [ ] An unauthorized user will not be able to edit a profile.
- [ ] When editing their profile, if any information is invalid, the user is alerted of the errors in their input(s).
    - [ ] The user will not be able to submit the form if invalid data are present in the `Edit Profile` form.
- [ ] Once the user's profile is successfully updated, the user is redirected to their profile/splash page.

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

## Albums

### Creating an Album
* As a logged in user, I can create albums in which to store images.
* When I am viewing my profile page, in order to create a new album, I can click a button to create a new album and a `Create a New Album` form will appear.
* When I am viewing a image and don't have any albums, I can see a button to create a new album.
    * When I click this button, a `Create a New Album` form will pop up and allow me to create a new album.
* When I enter invalid data on the `Create a New Album` form, the page will inform me of the failed validations and repopulate the form with the valid entries
    * so that I can try again without needing to refill every input field.

#### Acceptance Criteria
- [ ] As a user I can go to my user page and click a button to create a new album.
- [ ] The button will pop up a form for the user to put the name in for the new album.
- [ ] A user can also create an album if they don’t have any albums when viewing an image. A create album button will appear instead of the option to add to an album.


### Adding Images to a Album
* As a logged in user, and I am viewing my own images on the `/images/imageId` page, I can add images to an album.
* When I am viewing an image, I have the option to use a dropdown menu to add the image to an existing album of mine.
    * I should be able to see an `Add to Album` button.
* When I click the `Add to Album` button, the image will be saved to the album that I selected.

#### Acceptance Criteria
- [ ] When viewing an image on the `/images/:imageId` page, the user has the option to use a dropdown to select an existing album of theirs.
- [ ] When the user clicks an `Add` button, the image will be added to the selected album.

### Removing Recipes from a Album
* As a logged in user and viewing a specific album of mine on the `/albums/:albumId` page, I can remove images from an album.
* I will see a `Remove from Album` button.
    * When I click this button, the image will disappear from the album.
* If I change my mind, I can add the image to the same album again when I am viewing the image on the `/images/:imageId` page.

#### Acceptance Criteria
- [ ] When viewing an album on the `/albums/:albumId` page, the user can remove images from the album.
- [ ] When the user clicks the `Remove from Album` button, the image will disappear from the album.
- [ ] The user can add the image back to the same album when they are viewing the image on the `/images/:imageId` page.

### Deleting a Album
* As a logged in user and viewing my album on the `/albums/:albumId` page, I can delete the entire album when I no longer have a use for it.
* I will only see a `Delete Album` button if I am the user who created the album.
* When I click the `Delete Album` button, the album will no longer exist.
    * but the images contained within the album will still exist.
* If I try to navigate to the URL of the album that I have deleted, I will get a `404` error.
* I will not be able to delete the albums that other users have created.
* I will be able to create a new album with the same name as the album that I have deleted.

#### Acceptance Criteria
- [ ] When a user is viewing an album that they have created on the `/albums/:albumId` page, a `Delete Album` button appears.
- [ ] The user will only see a `Delete Album` button if they are the user who created the album.
- [ ] When the user clicks the `Delete Album` button, the album will be deleted.
    - [ ] When the user clicks the `Delete Album` button, images contained within the album will not be deleted and will no longer be assigned to an album.
- [ ] If the user tries to navigate to the URL of the album that they have deleted, they will get a `404` error.
- [ ] A user cannot delete an album that they have not created.
- [ ] A user will be able to create a new album with the same name as the album that they have previously deleted.