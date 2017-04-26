# Actors

## Guest

A *Guest* is a user who is not registered yet and can perform one of the following basic actions: [Login](#use-case-login), [Register](#use-case-register), [Reset Password](#use-case-reset-password), [Forgot Password](#use-case-forgot-password).

## Registered User

A *Registered User* extends the functions of a [Guest](#guest) and can perform even more actions after a successful authentication, such as [View Listings](#use-case-view-listings), [Create Listing](#use-case-create-listing), [Search Listings](#use-case-search-listings), [Give Review](#use-case-give-review), and [Edit User Profile](#use-case-edit-user-profile).

## Admin

A *Admin* is a super user who can perform most of the [Registered User's](#registered-user) actions (with some exceptions) and further administrative actions, such as [Edit User](#use-case-edit-user), [Delete User](#use-case-delete-user), [Edit Category](#use-case-edit-category), and [Delete Category](#use-case-delete-category).

# Use Cases

## Use Case: Reset Password

## Use Case: Forgot Password

## Use Case: Login

## Use Case: Register

# Use Case Diagram

![Use Case Diagram](https://github.com/team-bayou/UNO-Shareboard/blob/dev/doc/use_case_diagram.png)