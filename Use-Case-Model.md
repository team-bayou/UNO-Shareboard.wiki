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

The user clicks on the *Create Listing* link in the navigation bar and gets redirected to the *Create Listing* page. He enters several information about the new listing such as title, description, price, and trade item, and chooses a category and an specific ad type the listing should belong to. He also uploads images to the new listing and clicks *Submit* to actually create it.

## Use Case: Edit Listing

The user clicks on the *Edit* button on his listing to edit information about it.

## Use Case: Delete Listing

The user clicks on the *Delete* button on his listing to delete it permanently.

## Use Case: Search Listings

## Use Case: View Listings

## Use Case: Give Review

## Use Case: Edit Review

## Use Case: View Reviews

## Use Case: View submitted Reviews

## Use Case: View received Reviews

## Use Case: Report Problem

## Use Case: Report Listing

## Use Case: Report User

## Use Case: Create Category

## Use Case: Edit Category

## Use Case: Delete Category

## Use Case: Search User

## Use Case: Edit User

## Use Case: Delete User

# Use Case Diagram

![Use Case Diagram](https://github.com/team-bayou/UNO-Shareboard/blob/dev/doc/use_case_diagram.png)