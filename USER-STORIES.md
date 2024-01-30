# Feature: Application Header
- As a unauthenticated user, it will shows the logo, categories, search button, sign in modal and shopping cart in every page.
- As a unauthenticated user or authenticated user, when I click the logo, it will return back to the home page.
- As a authenticated user, the sign in will change to be your account, and add a favorite button in the header.

# Feature: Log in
- As a authenticated user, I want to be able to sign in from any page.
- I want to be logged in when I click a demo user button.
- As an authenticated user, I want to refresh any page I'm on and stay signed in.

# Feature: Sign up
- As a unauthenticated user, I want to create a new account from any page, and sign in automatically.
- As a unauthenticated user, I want see the error message if I have some validation error when I create a new user.

# Feature: Log out
- As a authenticated user, I want to see the user account from any page and can log out in the user account modal.

# Feature: Product

## 1. View all the product in landing page
- As a unauthenticated user or authenticated user, I can see all the products in the landing page.
- As a unauthenticated user or authenticated user, when I click a product in the landing page, it will goes into product detail page, it will shows the product name, price description, reviews and rating, and the add to cart button. When I click the add to cart button, the product can be added in to the shopping cart.

## 2. Create a product
- As a authenticated user, I can create a new product, it need the shop name(Between 4-20 characters,No special characters, spaces, or accented letters, error message:Looks like CreamBaby is already taken./ Great thinking! This name's available!), photo, product name, desc, category, price.

- As a authenticated user, I want see the error message (Fill out all of the required fields correctly in order to save.) when I click the save and continue button.

- As a authenticated user, when I create a new product, it will navigate to the home page and see the new product on the landing page. Also, I can find my product in shop manage page, the shop manage button will also show on the header.

## 3. Update a product
- As a authenticated user, when I click the shop manage button, I can click the update button and update the product I created.

## 4. Delete a product
- As a authenticated user, when I click the shop manage button, I can delete button and delete the product I created.

# Feature: Shopping Cart

## 1. View all the product in shopping cart
- As a unauthenticated user or authenticated user, I want to view all products added to my cart.
- In the shopping cart, I can see the shop name, product name, quantity, desc, image.
- When I click the image or desc, I want redirect to the product detail page.
- I want click the check out from only this shop button to buy specify product.
- It should have a proceed to checkout button to buy all the product in shopping cart.

## 2. Add product to shopping cart
- As a unauthenticated user or authenticated user, I want to add the product to my shopping cart.
- When I add a new product to the shopping cart, it should shows on the top of the shopping cart page.
- When I add a new product to the shopping cart, the total price in shopping cart will be change.

## 3. Remove product to shopping cart
- As a unauthenticated user or authenticated user, I want to remove the product from my shopping cart.
- When I remove a product in the shopping cart, the total price in shopping cart will be change.




