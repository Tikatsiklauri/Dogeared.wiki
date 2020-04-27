# Frontend Routes
Components' Structure

* Root
  *  App
      * NavBar
      * (main content)
      * Footer

Main Component Routes

* /
  *  splash
* /login
  *  SessionForm
* /signup
  *  SessionForm
* /logout
  *  splash
* /books
  *  BookIndex
* /books/:bookId
  *  BookShow
* /users/:userId
  *  ProfileComponent 
  *  BookshelfIndex
* /user/:userId/:bookshelfId
  *  BookshelfShow
* /books/:bookId/:reviewId
  *  ReviewShow
