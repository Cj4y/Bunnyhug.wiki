### View the website
[Bunnyhug](https://bunnyhug-f68c7.web.app/)

***See code on the [rewrite](https://github.com/Cj4y/Bunnyhug/tree/rewrite) branch

### The main functions of "Bunnyhug"
* Market platform for second-hand clothing
* Transactions between “buyer” and “seller” users
* Able to buy items in a cart

### Challenges
* Problems with dependencies:

[Website displayed nothing error origin](https://dev.to/cseeman/what-s-up-with-mimemagic-breaking-everything-he1)

This particular issue inspired the re-write of the web application, due to the incompatibilities of updating the Rails version (6.1), and the time sink of rolling back database changes in Rails.

* API incompatibility:

Ruby on Rails as API with ReactJS Front-End
Other solutions exist, (react on rails, rails react.. ) but were found to cause deployment issues, have limited support


#### Important to note:*** 
The original application with Ruby language with a PostgreSQL database using Rails and ReactJS was rewritten due to the numerous difficulties and complexity of writing an API between Rails and ReactJS.

However, there was not enough time to integrate existing code with the new rewritten website. 

The current website code is viewable on branch [rewrite](https://github.com/Cj4y/Bunnyhug/tree/rewrite)

The previous website code is viewable on the (stable) [featureItem](https://github.com/Cj4y/Bunnyhug/tree/featureItem)and [testing](https://github.com/Cj4y/Bunnyhug/tree/testing)branches.


# Summary of the work completed

## Cycle 3 Summary:
* Listing display accepted
* Set up of database and Cloudinary
* Listing querying pushed to lower priority
* Add listing to favourites pushed to lower priority
 
## Cycle 4 Summary:
* UI design work
* Cart
*CI/ CD set up Heroku, Github Actions
* Instant messaging functionality pushed to lower priority
* Offers pushed to lower priority
* Listing filters pushed

## Cycle 5 Summary:
* rewrite of entire application
* tests
* order and my closet (add a product) pages added for logged in users
* Add ability to track trending hashtags pushed to lower priority
* view the *Collection page of a certain user pushed to lower priority
* tracked known bugs
* upload of images by user would take to long to build, would need to switch to Firebase's realtime data base and test code

### Architecture of old application
[Old architecture](https://github.com/Cj4y/Bunnyhug/blob/master/archprevious.PNG)

### [Architecture of current application](https://github.com/Cj4y/Bunnyhug/blob/master/newarch.PNG)
![](https://github.com/Cj4y/Bunnyhug/blob/master/newarch.PNG)

### To manage UI state, react, redux, hooks and external libraries are used: axios, reselect and more

They follow this architecture
![](https://github.com/Cj4y/Bunnyhug/blob/master/reactmoredetails.PNG)

### Database Security Rules (Firestore)
![](https://github.com/Cj4y/Bunnyhug/blob/master/FirebaseRules.PNG)

### Fat marker sketches
![Fat markers](https://github.com/Cj4y/Bunnyhug/blob/master/fatmarkers.PNG)

### Breadboard final version (ideal)
![breadboard](https://github.com/Cj4y/Bunnyhug/blob/master/breadboard%20V3.PNG)

### Data model
![model](https://github.com/Cj4y/Bunnyhug/blob/master/model.PNG)

### Class diagram for current code
![Class diagram current code]()

### Examples of data validation [One](https://github.com/Cj4y/Bunnyhug/blob/master/validation.PNG)  [Two (scroll right)](https://github.com/Cj4y/Bunnyhug/blob/master/registervalidation2.png)


### [Sample images from project Cloudinary](https://github.com/Cj4y/Bunnyhug/blob/master/cloudinary.PNG)

### [Database index shown with products collection](https://github.com/Cj4y/Bunnyhug/blob/master/productsDB.PNG)

### [Github Actions (CD)](https://github.com/Cj4y/Bunnyhug/actions)

### [Heroku CI (scroll right)](https://github.com/Cj4y/Bunnyhug/blob/master/CI.PNG)

### Installations: 
> * ReactJS
> * Firebase database (configuration in `/firebase`)
> * Front end code: SCSS and Material-ui tables
> * Payments: Stripe `/stripe`
> * CI/ CD: GitHub Actions, Heroku 
> * Hosting Heroku / Firebase
> * Testing: Jest, Enzyme (see `spec.js` files per react component in `src/components`)

## **Issues ** based on requirements - status tracking
> See [Issues](https://github.com/Cj4y/Bunnyhug/issues?q=is%3Aissue+is%3Aclosed)
> [Original requirements](https://docs.google.com/document/d/17YE6KGsO0bgrSybgAEzgey409YD4jtOrBdn7RDiNp7Q/edit)

## Key requirements and technical challenges that have required discussion
> ### Storage of data
> * Prioritize back-end logic over user interface was the logic in the first semester
> * However, this proved challenging because of the API to talk between the Rails backend and React front end of the application
> * User authentication was done in two different ways through the evolution of the app, through Devise which did not play well with React,
then with JWT token authentication and looking at session-based which was unfamiliar technically, this later worked better with pure javascript in the new application technology stack.
> ### Usability of photo uploads by link
> * Ameya reconfirmed that the next top priority should be image upload
> * There was not enough time to perform this, but it was enough to add a link to hosted images on product upload for the MVP 
> * This was researched and will be accomplished with Cloudinary cloud image storage, with the URI stored in the Firebase database
> * [Cloudinary plan](https://docs.google.com/presentation/d/1-pDW4JNS7f_RMiHirBXCQraXC_md8DjIbVVA8RO3Ejc/edit?usp=sharing)
> ### Are users able to deactivate their Listings
> * In the previous website version `testing`, a field to Listing for seller to toggle if their Listing is active or not


## Time spent on the project
| Contribution                 | Time Spent  |
|------------------------------|-------------|
|Cycle 3| 15 hours|  
|Meetings|1 hour|  
|Cycle 4|30 hours|  
|Meetings|30 minutes|  
|Cycle 5| 45 hours|  
|Meetings|30 minutes|  
|Final report|1.5 hours|  
|Presentations and diagrams|1.5 hours|
|Total time| 95 hours| 
    

## Meeting notes
[Meetings notes](https://docs.google.com/document/d/1yYOa656nIEVd7R6eUlaK-jUBmGIYTrjat84k2LgZ0Yk/edit)


## Links to documents - Wiki 
* [Architecture: Class diagrams and Data Model](https://github.com/Cj4y/Bunnyhug/wiki/Architecture:-Class-diagrams-and-Data-Model)
* [Meeting notes](https://github.com/Cj4y/Bunnyhug/wiki/Meeting-notes)
* [Requirements](https://github.com/Cj4y/Bunnyhug/wiki/Requirements)
* [Breadboard](https://github.com/Cj4y/Bunnyhug/wiki/Breadboard)
* [Cycles](https://github.com/Cj4y/Bunnyhug/wiki/Cycles)
* [Proposal](https://github.com/Cj4y/Bunnyhug/wiki/Proposal)
 
Not everything was achieved during the course of the project, due to the challenges faced and loss of development time. However, tests were completed that were helpful to validate the work completed. The state of completion is as follows.

 ### Summary of work semester 2
See [Issues](https://github.com/Cj4y/Bunnyhug/issues?q=is%3Aissue+is%3Aclosed) for all tasks completed.
After discussion with the client, the incomplete M priority requirements were changed to S due to the deadline.

| Task                                             | Priority | Complete        |
|--------------------------------------------------|----------|-----------------|
| User accounts (create, delete, admin type) | M        | Yes             |
| User authentication                              | M        | Yes  |
| Authorization  (hiding checkout, etc from non-registered users)| M        | Yes|
| Add and delete items to cart | M        | Yes   |
| Cart page                                             | M        | Partial         |
| Checkout page      | M        | Yes              |
| Checkout address component      | M        | Yes              |
| Checkout shipping options      | M        | No             |
| Payment information (credit card) with Stripe      | M        | Yes              |
| Page with orders of buyer (show)      | M        | Yes              |
| Listing (create, delete, show), for Seller | M        | Yes  *bug    |
| Listing display for non registered users | M        | Yes              |
| Filtering Listings                               | M        | Yes              |
| Add listing to favourites                         | M        | Not yet integrated from `featureItem` |
| Filter inactive listings                         | M        | Not yet integrated from `featureItem` |
| Add fake data | M | Partial, 4393 images exist on the Cloudinary storeage, but not integrated [Screenshot] () |
| offers (price for an item) acceptance/ rejection | M        | No              |
| Search | M        | No              |
|Add UI for displaying listings after filters applied | M | No|
|Add ability to track trending hashtags|M|No|
|Allow users to view the *Collection page of a certain user|M|No|
|Allow user to buy multiple items from a seller at once	|M|Yes|
|Hide listing when buyer confirms their order	|M|No|
|Add notification functionality	|M|No|
|Usability testing|M|Yes|
|Add auto filling of listing fields with image processing (colour, background extraction) after image upload|S|No|
|Component testing|M|Yes|
|Integration testing|M|Partial|


#### Important bugs:
* Issue #97 User registration with email and password does not always work unlike Google account sign-in
* Issue #98 Filter of listings by category does not update UI display
* Issue #100 Users are able to delete other listings
   -add userID field to listing 
* Issue #94 Products not deleted after bought
* Issue #99 Checkout page does not clear to order confirmation page

## Result of the customer usability testing walkthrough
* next top priority should be image upload, this is a usability issue
* will there be an option to pick a size 
    -no, it is built for people selling their second hand items, so it is rare someone would have two of the same item, so it is safe to let them just create a new listing
* images are different sizes on the explore page, it does not look good by design
   -this will be fixed by Material-ui grid's 

## Future plans
#### Addition of requirements:
* Notifications, messaging
* Offers (price for an item) by seller and acceptance/ rejection of offers from buyers
* Shipping options, shows flat-rate shipping
* More UI showing data validation
* User profile editing
* Favourites page + filtering of these favourited listings
* Suggested items
* Editing of products
* Implementation of image processing  (gathering colour and product category type) after a user uploads an image. 
     -this was tested using the method outlined [here](https://medium.com/data-science-insider/clothing-dataset-5b72cd7c3f1f), but not integrated
