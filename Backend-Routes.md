# Backend Routes
## HTML
* <code>GET /</code> <code>StaticPagesController#root</code>
## API Endpoints
### <code>users</code>
* <code>POST/api/users</code> - Sign Up
* <code>GET/api/users</code> - Users index (all users)
* <code>GET/api/users/:id</code> - Single user
### <code>session</code>
* <code>POST/api/session</code> - Sign In
* <code>POST/api/session</code> - Sign Out
### <code>books</code>
* <code>GET/api/books</code> - Return/browse books
* <code>GET/api/book/:id</code> - Returns a specific book
### <code>bookshelves</code>
* <code>GET/api/bookshelves</code> - Returns all three shelves of the current user
* <code>GET/api/bookshelves/:id</code> - Returns single shelf
* <code>POST/api/bookshelves</code> - Creates a bookshelf (adds bookshelf on top of 3 preset ones)
* <code>PATCH/api/bookshelves/:id</code> - Edits bookshelf (rename and such)
* <code>DELETE/api/bookshelves/:id</code> - Removes a bookshelf
* <code>DELETE/api/bookshelves</code> - Deletes all of current user's bookshelves
### <code>reviews</code>
* <code>POST/api/books/:book_id/review</code> - Writes a review on a book
* <code>PATCH/api/books/:book_id/review</code> - Edits a review
* <code>DELETE/api/books/:book_id/review</code> - Deletes a review