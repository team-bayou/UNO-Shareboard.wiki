# Actors

## Guest

A *Guest* is a user who is not registered yet and can perform one of the following basic actions: [Register](#use-case-register), [Login](#use-case-login), [Forgot Password](#use-case-forgot-password), [Reset Password](#use-case-reset-password).

## Registered User

A *Registered User* extends the functions of a [Guest](#guest) and can perform even more actions after a successful authentication, such as [View Listings](#use-case-view-listings), [Create Listing](#use-case-create-listing), [Search Listings](#use-case-search-listings), [Give Review](#use-case-give-review), and [Edit User Profile](#use-case-edit-user-profile).

## Admin

A *Admin* is a super user who can perform most of the [Registered User](#registered-user)'s actions (with some exceptions) and further administrative actions, such as [Edit User](#use-case-edit-user), [Delete User](#use-case-delete-user), [Edit Category](#use-case-edit-category), and [Delete Category](#use-case-delete-category).

# Use Cases

- [Use Case: Forgot Password](#use-case-forgot-password)
- [Use Case: Reset Password](#use-case-reset-password)
- [Use Case: Register](#use-case-register)
- [Use Case: Verify Account](#use-case-verify-account)
- [Use Case: Login](#use-case-login)
- [Use Case: View User Profile](#use-case-view-user-profile)
- [Use Case: Edit User Profile](#use-case-edit-user-profile)
- [Use Case: View Listing Details](#use-case-view-listing-details)
- [Use Case: Create Listing](#use-case-create-listing)
- [Use Case: Edit Listing](#use-case-edit-listing)
- [Use Case: Delete Listing](#use-case-delete-listing)
- [Use Case: Search Listings](#use-case-search-listings)
- [Use Case: View Listings](#use-case-view-listings)
- [Use Case: Give Review](#use-case-give-review)
- [Use Case: Edit Review](#use-case-edit-review)
- [Use Case: View Reviews](#use-case-view-reviews)
- [Use Case: View submitted Reviews](#use-case-view-submitted-reviews)
- [Use Case: View received Reviews](#use-case-view-received-reviews)
- [Use Case: Report Problem](#use-case-report-problem)
- [Use Case: Report Listing](#use-case-report-listing)
- [Use Case: Report User](#use-case-report-user)
- [Use Case: Create Category](#use-case-create-category)
- [Use Case: Edit Category](#use-case-edit-category)
- [Use Case: Delete Category](#use-case-delete-category)
- [Use Case: Search User](#use-case-search-user)
- [Use Case: Edit User](#use-case-edit-user)
- [Use Case: Delete User](#use-case-delete-user)

## Use Case: Forgot Password

The user forgot his password and wants to reset it. He clicks on the *Forgot Password* link on the landing page and gets redirected to the *Forgot Password* page. He enters the e-mail address that he registered with and clicks on *Submit*. After that, the system sends an e-mail with instructions on how to reset the password.

## Use Case: Reset Password

The user clicks on the link in the e-mail he received from [Use Case: Forgot Password](#use-case-forgot-password) and gets redirected to the *Reset Password* page. He enters the verification code sent with the previous e-mail, his new password and clicks on *Submit*.

## Use Case: Register

**Main Success Scenario:** The user wants to sign up for the web application. He switches to the *Register* tab on the landing page. He enters a valid e-mail address and chooses a password. After that, the systems sends an e-mail with instructions on how to verify his account.

**Alternative Scenario:** If the user enters a e-mail address that already exists, show an error message and request the user to enter another e-mail address.

## Use Case: Verify Account

**Main Success Scenario:** The user clicks on the link in the e-mail he received from [Use Case: Register](#use-case-register) and gets redirected to the *Verify Account* page. He enters the verification code sent with the previous e-mail and further contact information, such as account name, full name, and phone number if wanted and clicks on *Submit*.

**Alternative Scenario:** If the user enters an account name that already exists, show an error message and request the user to enter another account name.

## Use Case: Login

**Main Success Scenario:** The user wants to sign in and use the web application. He switches to the *Login* tab on the landing page. He enters the e-mail address and password that he registered with. He gets redirected to the *Home* page.

**Alternative Scenarios:**

- The user enters his account name and password that he registered with to sign in for the web application.
- If one of the user's e-mail address/account name or password is wrong, show an error message and request the user to enter his credentials again.

## Use Case: View User Profile

The user clicks on the *Profile* link in the navigation bar to get to his profile which shows the profile picture and contact information.

## Use Case: Edit User Profile

The user clicks on the *Edit Profile* link in the navigation bar to edit his user information as well as his password and the profile picture.

## Use Case: View Listing Details

The user clicks on a specific listing to get more details about it as well as the owner of that listing.

## Use Case: Create Listing

The user clicks on the *Create Listing* link in the navigation bar and gets redirected to the *Create Listing* page. He enters several information about the new listing such as title, description, price, and trade item, and chooses a category and a specific ad type the listing should belong to. He also uploads images to the new listing and clicks *Submit* to create it.

## Use Case: Edit Listing

The user clicks on the *Edit* button on his specific listing to edit information about it.

## Use Case: Delete Listing

The user clicks on the *Delete* button on his specific listing to delete it permanently.

## Use Case: Search Listings

**Main Success Scenario:** The user enters information about listings he wants to search for in the search box above the listing list and clicks *Search* to view a list of all available listings which matches the given search criteria.

**Alternative Scenario:** If no listing matches the given search criteria, show "You search returned no listings".

## Use Case: View Listings

**Main Success Scenario:** The user clicks on the *Buy/Seek* link in the navigation bar to view a list of all available listings of type *seek*.

**Alternative Scenario:** The user clicks on the *Sell/Offer* link in the navigation bar to view a list of all available listings of type *offer*.

## Use Case: Give Review

The user clicks on the *Review this user* button on the profile page of a specific user to submit a review which contains a 5-star rating and textual comments.

## Use Case: Edit Review

The user clicks on the *Edit* button on his specific, submitted review to edit it.

## Use Case: View Reviews

The user clicks on the *View this user's reviews* button on the profile page of a specific user to view a list of all available reviews this specific user received from other users.

## Use Case: View submitted Reviews

The user clicks on the *My submitted reviews* link in the navigation bar to view a list of all available reviews he submitted to other users.

## Use Case: View received Reviews

The user clicks on the *My received reviews* link in the navigation bar to view a list of all available reviews he received from other users.

## Use Case: Report Problem

The user clicks on the *Report a problem* link in the footer to send a detailed problem report to the application's developers.

## Use Case: Report Listing

The user clicks on the *Report this listing* link on the details page of a specific listing to send a detailed problem report about the listing to the application's developers.

## Use Case: Report User

The user clicks on the *Report this user* button on the profile page of a specific user to send a detailed problem report about this specific user to the application's developers.

## Use Case: Create Category

The admin creates a new category by adding a new row to the table of categories and providing a category title and description.

## Use Case: Edit Category

The admin clicks in a specific column in the table of categories, changes information about the specific category, and clicks on the *Save changes* button to edit the existing category.

## Use Case: Delete Category

The admin clicks on the *Delete* button in a specific row in the table of categories to delete the category permanently.

## Use Case: Search User

The admin enters a user's e-email address, account name, or ID in the search box on the *Admin* page and clicks *Find* to view a table with information about the user who matches the given search criteria.

## Use Case: Edit User

The admin clicks in a specific column in the table of a specific user, changes information about the specific user, and clicks on the *Save changes* button to edit the existing user.

## Use Case: Delete User

The admin clicks on the *Delete* button in the table of a specific user to delete the user permanently.

# Use Case Diagram

![Use Case Diagram](https://github.com/team-bayou/UNO-Shareboard/blob/dev/doc/use_case_diagram.png)