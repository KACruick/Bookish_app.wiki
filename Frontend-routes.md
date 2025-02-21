# Frontend routes

AUTHENTICATION
Method | Route | Description
-- | -- | --
GET | /login | Displays a login form for users.
POST | /login | Authenticates the user and redirects to the homepage.
GET | /signup | Displays the signup form for new users.
POST | /signup | Creates a new user account and logs them in.
POST | /logout | Logs out the user and redirects to the login page.


BOOKSHELVES
Method | Route | Description
-- | -- | --
GET | /bookshelves | Displays the list of all bookshelves for the current user.
GET | /bookshelves/new | Displays a form to create a new bookshelf.
POST | /bookshelves | Creates a new bookshelf and redirects to the bookshelves list page.
GET | /bookshelves/:id | Displays a specific bookshelf's details (books inside it, etc.).
GET | /bookshelves/:id/edit | Displays a form to edit a specific bookshelf (owner only).
PUT | /bookshelves/:id | Updates the bookshelf (owner only).
DELETE | /bookshelves/:id | Deletes the bookshelf (owner only).

BOOKS
Method | Route | Description
-- | -- | --
GET | /books | Displays a list of all books in the app.
GET | /books/:id | Displays a specific book's details (author, description, reviews).
GET | /books/new | Displays a form to add a new book to the app.
POST | /books | Creates a new book and redirects to the book's details page.
GET | /books/:id/edit | Displays a form to update a book's details (owner only).
PUT | /books/:id | Updates a book's information (owner only).
DELETE | /books/:id | Deletes a book (owner only).

REVIEWS
Method | Route | Description
-- | -- | --
GET | /books/:bookId/reviews | Displays all reviews for a specific book.
POST | /books/:bookId/reviews | Creates a new review for a specific book (authorized users only).
GET | /reviews/:reviewId/edit | Displays a form to edit an existing review (owner only).
PUT | /reviews/:reviewId | Updates an existing review (owner only).
DELETE | /reviews/:reviewId | Deletes a review (owner only).


COMMUNITY ACTIVITY
Method | Route | Description
-- | -- | --
GET | /activity/friends | Displays the activity feed of the user's friends.
POST | /activity/friends/:postId/like | Likes a post in the activity feed.
POST | /activity/friends/:postId/comments | Adds a comment to a post in the activity feed.

FRIENDS
Method | Route | Description
-- | -- | --
GET | /friends | Displays the user's friend list.
POST | /friends/:userId | Sends a friend request to a user (no body required, button click).
PATCH | /friends/:userId/accept | Accepts a pending friend request.
DELETE | /friends/:userId | Removes a user from the friend list.

BOOKCLUBS
Method | Route | Description
-- | -- | --
GET | /bookclubs | Displays a list of all book clubs the user is a part of.
GET | /bookclubs/new | Displays a form to create a new book club (authorized users only).
POST | /bookclubs | Creates a new book club and redirects to the club's details page.
GET | /bookclubs/:id | Displays details of a specific book club (members, books, etc.).
GET | /bookclubs/:id/edit | Displays a form to edit a book club's details (owner only).
PUT | /bookclubs/:id | Updates a book club (owner only).
DELETE | /bookclubs/:id | Deletes a book club (owner only).

BOOKCLUB COMMENTS
Method | Route | Description
-- | -- | --
GET | /bookclubs/:id/comments | Displays all comments for a specific book club.
POST | /bookclubs/:id/comments | Adds a comment to a book club.
PUT | /bookclubs/comments/:commentId | Edits an existing comment (owner only).
DELETE | /bookclubs/comments/:commentId | Deletes a comment (owner only).


USER PROFILE
Method | Route | Description
-- | -- | --
GET | /profile | Displays the current user's profile page.
GET | /profile/edit | Displays the form to edit the user's profile.
PUT | /profile | Updates the user's profile details.

