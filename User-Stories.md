# User Stories

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User

* As an unregistered and unauthorized user, I would like a button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

* As a logged in user, I want to log out with a log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a splash page.
      * So that I can easily log out to keep my information secure.


## Products
     
* As an authorized OR unauthorized user, at `/:deptId/productId`,  I can browse the website for tools and supplies, view details of any item, and add any item to the cart. I can browse all departments and see what items are available for either a new construction project or repairs I need to make at home. Once complete with browsing and adding the needed items to my cart, I can view all items I have added to the cart with the "cart" button in the navigation bar and be redirected to at `/cart` where I can then purchase those items.    

## Cart

* As an authorized OR unauthorized user, I can add any item to my shopping cart via a "Add to Cart" button displayed on each item. From any page on the application, I can view my cart and see all the items I have added by clicking the cart button, which will bring me to `/cart`. I can review the items I've added, click on them to see their details, update the quantity of each item, and remove items from the cart.
  * The cart will also display the subtotal for the selected items as well and the grand total, which factors in sales tax.  
  * An unauthorized user cannot checkout or complete the purchase of the items without signing up for an account first. 
* As an authorized user, I will be able to purchase the items in my cart underneath the Grand Total display via a "Checkout" button. I will receive a confirmation of my purchase and be redirected back to the home page.

## Search

* As an authorized OR unauthorized user, I can search all products using certain letters, words, or combination of words, letters, or any character. The search bar will be at the top of the page in the navigation bar. The grouping of products will change based on the search results.  The search arguments, in the search bar, will persist after the search is made, and I can update the character input as needed to modify, or fine tune the search.

## WishList

* As an authorized user, there will be times I'm looking for specific items, but I find a different item that looks like I could use, but I'm not necessarily ready to purchase it at this moment. I will be able to save the item for purchasing later via an " Add to WishList" button that is displayed on each item.
  * I can then click on the "Wishlist" in the navigation bar to view all items I've added to my wishlist. Within my wishlist, I can select and add any item to my cart, update the quantity, or delete items from my wishlist.
  * The Wishlist feature will only be activated for signed in users/member. If I try to click on the "Wishlist" button in the navigation bar, I will receive a prompt saying that I must be a logged in user to user to take advantage of this wonderful feature. 
