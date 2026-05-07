# Title
Interactive Bookstore Application 

## 📌 Objective
Build an application that allows users to browse and search for books, view book details, add books to a shopping cart, and place an order.

## Tech stack
Frontend - React JS (React Router, Redux or React Context API, CSS or CSS frameworks, Git, and GitHub for hosting the repository.)

## Completion functionality

### Functionality

#### Must-Have:
* Build a ReactJS application with multiple pages/components, including Home, Book Listing, Book Details, Shopping Cart, and Checkout pages.
 1. Home(Header, Banner)
     
 2. Book Lists(Books List, searchBar, Filter)
    -/books
    -/books/id
    -/name of the book / author /
 3. Book Details(Book_deatil_info, Add_to_cart Button) 
 4. Shopping Cart(selected_product_details, remove_button, checkout_button )
 5. Checkout(Form, place Order Button)
* Implement features such as book search, book filtering, adding to cart, removing from cart, and order placement.

# Page
## Page: Home

## Page Details:
Header - links for pages Home, Book List, Cart
Banner - Heading, description, and “Explore Books” Button
Navigation:
Page: Book List

## Page Details:
Header - links for pages Home, Book List, Cart, Book Items (title, subtitle, image, price ), Search (by title, author), Filter (by Price)
Navigation:
"Book List" link in Header
"Explore Books" Button
"Back" Button in Book Details Page
Page: Book Details

## Page Details:
Book detailed Information (title, subtitle, image, description, price)
"Add to cart" Button
"Back" button
Navigation: Each Book Item in Book List Page
Page: Cart

## Page Details:
Cart Items (title, subtitle, image, price)
"Remove" Button
Order Summary
"Checkout" Button
Navigation:
"Cart" link in Header
"Back" Button in Checkout Page
Page: Checkout

## Page Details:
"Back" Button,
Order Form (Personal Details, Summary, Place Order)
Navigation:
Checkout in Cart

## ROUTES
|     Page     |     Route    |    Path    |
|:------------:|:------------:|:----------:|
|     Home     |     Home     |      /     |
|   Book List  |   Book List  |   /books   |
| Book Details | Book Details | /books/:id |
|     Cart     |     Cart     |    /cart   |
|   Checkout   |   Checkout   |  /checkout |
|   Not Found  |   Not Found  | /not-found |

#### Nice-to-Have:

* Bonus tasks include implementing user authentication, unit tests, and deploying the application on a hosting platform.


## Guidelines
*  Utilize GitHub
 . Commit code regularly and commit messages should be clear
 . Include a README file explaining the project setup, usage instructions, and any additional information
 . The repo should be well organized and easy to understand.
 . The code should be clean, modular, and well-structured
* The application should be visually appealing.
* The application should handle all the errors.


## Resourses
####  Design files

 1. Home
 2. Book Lists
 3. Book Details
 4. Shopping Cart
 5. Checkout

 reference: (https://www.crossword.in/)

#### APIs

Books, Book Details, Search, Filter

reference: (http://api.itbook.tore/)

#### Third-party packages
NA