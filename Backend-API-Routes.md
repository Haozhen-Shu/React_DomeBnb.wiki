The app uses the following routes to update the pages dynamically for specific features.

## Users

An unregistered user can sign up for an account.
 * POST  /signup

A registered user can log in.
 * POST  /login

A logged user can log out to keep information secure
 * POST  /logout

When the user logged in, the user object will return all spots he created, and it includes the associated reviews under the specific spot.
  * GET  /api/users/userId

## Spots

A registered user can read, edit and delete spots he/she created.

 * GET   /api/users/userId/spots
 * POST   /api/users/userId/spots
 * PATCH   /api/users/userId/spots/:spotsId
 * DELETE   /api/users/userId/spots/:spotsId

## Reviews

A registered user can view, edit, and delete reviews he/she created.

 * GET   /api/users/useId/reviews
 * POST   /api/users/userId/reviews
 * PATCH   /api/users/userId/reviews/:reviewsId
 * DELETE   /api/users/userId/reviews/:reviewsId


