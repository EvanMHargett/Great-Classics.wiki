[](#login)Login
---------------

As an **unauthorized user**, I want to **be able to login to the website via a form**, so that I can **access my private information**.

### [](#questions)Questions

*   Will the user enter a username or an email address to login?
    *   User will login via email and password
*   What routes should we use for login?
    *   User will login via `/users/login` route
*   Where should the user be redirected after login?
    *   User will be redirected to the `/` homepage
*   What happens if the user doesn't exist yet?
    *   Display the message `Login Failed For The Password and Email`
*   What happens if the user enters the wrong password?
    *   Display the message `Login Failed For The Password and Email`
*   Should this story include allowing a user to reset their password?
    *   Not yet -- maybe in a future story
*   Should logging in use session-based or use token-based authentication?
    *   We will use token-based auth'

### [](#acceptance-criteria)Acceptance Criteria

1.  **Given** that I'm a logged-out user and
    *   **When** I'm on the `/users/login` route
    *   **Then** there will be a login form with an email and password field and a "Login" button to submit the form.
2.  **When** I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
    *   **Then** at the top of the form, "I will see a Login Failed For The Password and Email"`
3.  **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
    *   **Then** at the top of the form, I will "Login Failed For The Password and Email"`
4.  **When** I try to fill out the form with a valid email and password and press Enter or press the "Login" button
    *   **Then** I will be redirected to the homepage at the `/` route.
5.  **Given** that I am a logged-in user
    *   **When** I refresh the homepage at the `/` route
    *   **Then** I will still be logged in

[](#demo-user)Demo User
-----------------------

As a **first-time user who just wants to demo Great Classics**, I want to **be able to try out the site with a demo user login via a single button click on the login and signup form**, so that I can **access Great Classics without having to go through the trouble of creating a new account**.

### [](#questions)Questions
*   How do I make sign in as a demo user?
    *   A demo user is accessible by a button on the login form by default.
*   What can I do as a demo user?
    *   A demo user should be able to have full access to general user tools.


### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I want to login without signing up to Great Classics with an account
    *   **When** I click the 'Demo User' button on the login page
    *   **Then** I will be given full access to Great Classics

[](#signup)Signup
-----------------

As an **unauthorized user**, I want to **be able to sign up for the website via a signup form**, so that I can **access Fitness Overflow**.

### [](#questions-1)Questions

*   Will the user enter a username and an email address to signup?
    *   Yes, a username, email, and password is required for signup
*   Will we confirm their password during signup?
    *   Yes, the password will be compared with the 'confirm password' field
*   What routes should we use for signup?
    *   The /users/signup route will be used for signup
*   Where should the user be redirected after signup?
    *   The user will be redirected to the homepage after signup
*   What happens if the user with the username or email already exists?
    *   If the user already exists, we will throw an error saying the email address is already in use 
*   What happens if the user enters the wrong password confirmation?
    *   If the user enters a wrong password confirmation we will throw an error saying 'Confirm Password does not match Password'

### [](#acceptance-criteria-1)Acceptance Criteria

1.  **Given** that I'm a user who has not signed up yet and
    *   **When** I'm on the `/users/signup` route
    *   **Then** there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.
2.  **When** I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
    *   **Then** at the top of the form, I will see a red message `User with that email or username already exists.`
3.  **When** I try to fill out the form with a password that lacks an uppercase letter, a lowercase letter, a number or a special character and press Enter or press the "Sign Up" button
    *   **Then** at the top of the form, I will see a red message `Password must contain an uppercase and lowercase letter, number and special character .`
4.  **When** I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
    *   **Then** I will be redirected to the homepage at the `/` route.
5.  **Given** that I am a user that just signed up
    *   **When** I refresh the homepage at the `/` route
    *   **Then** I will still be logged in

[](#logout)Logout
-----------------

As a **logged-in user**, I want to **logout via a button on the navigation bar**, so that I can **hide my account information to the rest of the users on this device**.

### [](#questions)Questions
*   What routes should we use for logout?
    *   The 'users/logout' route will be used to logout
*   Where should the user be redirected for logout?
    *   The user will be redirected to the '/users/login' route when logging out
*   Where will the logout button be shown?
    *   The logout button will be shown in the top right-hand corner of every page

### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user
    *   **When** I click on the logout button in the top right-hand corner
    *   **Then** the '/users/logout' route will be used
2.  **When** '/users/logout' route is used
    *   **Then** The users authentication will be revoked and they will be redirected to the '/users/login' route

[](#signup)Signup
-----------------

As an **unauthorized user**, I want to **be able to sign up for the website via a signup form**, so that I can **access Fitness Overflow**.

### [](#questions-1)Questions

*   Will the user enter a username and an email address to signup?
    *   Yes, a username, email, and password is required for signup
*   Will we confirm their password during signup?
    *   Yes, the password will be compared with the 'confirm password' field
*   What routes should we use for signup?
    *   The /users/signup route will be used for signup
*   Where should the user be redirected after signup?
    *   The user will be redirected to the homepage after signup
*   What happens if the user with the username or email already exists?
    *   If the user already exists, we will throw an error saying the email address is already in use 
*   What happens if the user enters the wrong password confirmation?
    *   If the user enters a wrong password confirmation we will throw an error saying 'Confirm Password does not match Password'

### [](#acceptance-criteria-1)Acceptance Criteria

1.  **Given** that I'm a user who has not signed up yet and
    *   **When** I'm on the `/users/signup` route
    *   **Then** there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.
2.  **When** I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
    *   **Then** at the top of the form, I will see a red message `User with that email or username already exists.`
3.  **When** I try to fill out the form with a password that lacks an uppercase letter, a lowercase letter, a number or a special character and press Enter or press the "Sign Up" button
    *   **Then** at the top of the form, I will see a red message `Password must contain an uppercase and lowercase letter, number and special character .`
4.  **When** I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
    *   **Then** I will be redirected to the homepage at the `/` route.
5.  **Given** that I am a user that just signed up
    *   **When** I refresh the homepage at the `/` route
    *   **Then** I will still be logged in

[](#bookshelves)Bookshelves
-----------------

As a **logged-in user**, I want to **be able to make bookshelves**, so that I can **organize books I want to view later**.

### [](#questions)Questions
*   What routes should we use for creating a bookshelf?
    *   The 'bookshelves' route will be used to with POST
*   Can a logged out user make a bookshelf?
    *   No
*   How should a user view a specific vault
    *   With the /vaults/:id route


[](#reviews)Reviews/Read Status
-----------------

As a **logged-in user**, I want to **review a book**, so that I can **share my thoughts on it**.

### [](#questions)Questions

*   Can a logged out user make a review?
    *   No
*   Can a user review any book?
    *   Yes
*   What does a book review contain?
    *   A rating of 1-10, and an optional written review to elaborate
*   How do I mark that I have read/am planning to read a book?
    *   Any book in a bookshelf can be marked as unread, planning to read, or read.

[](#books)Books
-----------------

As a **logged-in user**, I want to **see all the books on the site**, so that I can **use the other features of the app**.

### [](#questions)Questions

*   Can a logged out user see the books?
    *   Yes
*   Can a logged out user add a book to a bookshelf (or use other features like rating)?
    *   No
*   What route should be used?
    *   The /books route
*   What route should be used to view more details about an individual book?
    *   The /books/:id route





Fill out acceptance criteria and flesh out the questions

