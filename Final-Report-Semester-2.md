### View the website
[Bunnyhug](https://bunnyhug-f68c7.web.app/)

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


## Cycle 4 Summary:

## Cycle 5 Summary:

### Fat marker sketches
![Fat markers](https://github.com/Cj4y/Bunnyhug/blob/master/fatmarkers_v1.PNG)

### Breadboard final version
![breadboard](https://github.com/Cj4y/Bunnyhug/blob/master/breadboard2.PNG)

### Class diagram ideal version
![Class diagram ideal version](https://github.com/Cj4y/Bunnyhug/blob/master/class_diag_v2.PNG)

### Class diagram for current code
![Class diagram current code]()

### Previous high-level architecture
[Link]()

### UI diagrams
[UI diagrams]()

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

## Key requirements and technical challenges that have required discussion
> ### Storage of data
> * Prioritize back-end logic over user interface
> ### Usability of photo uploads by link
> * Ameya suggested the next top priority should be image upload
> * This was researched and will be accomplished with Cloudinary cloud image storage, with the URI stored in the Firebase database
> ### Are users able to deactivate their Listings
> * In the previous website version `testing`, a field to Listing for seller to toggle if their Listing is active or not


## Time spent on the project
| Contribution                                                                                                                                      | Time Spent              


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
* Issue #! User registration with email and password does not always work unlike Google account sign-in
* Issue #! Filter of listings by category does not update UI display
* Issue #! Users are able to delete other listings
   -add userID field to listing 
* Issue #! 
* Issue #!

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
