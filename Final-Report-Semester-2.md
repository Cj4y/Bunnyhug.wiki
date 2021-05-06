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
The original application with Ruby language with a PostgreSQL database using Rails and ReactJS was rewritten due to the numerous difficulties and complexity of writing an API between Rails and ReactJS, viewable on the [featureItem](https://github.com/Cj4y/Bunnyhug/tree/featureItem)and [testing](https://github.com/Cj4y/Bunnyhug/tree/testing)branches.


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
> * Firebase database
> * Front end code: SCSS and Material-ui tables
> * Payments: Stripe
> * CI/ CD: GitHub Actions, Heroku 
> * Hosting Heroku / Firebase
> *Testing: Jest, Enzyme

## Summary of issues considered and resolved
> See [Issues](https://github.com/Cj4y/Bunnyhug/projects)

## Key requirements and technical challenges that have required discussion
> ### Storage of data
> * Prioritize back-end logic over user interface
> ### Computer vision requirement
> * Warning from Wassim that it could be challenging
> * Redefined the requirement to include only colour detection and background removal
> ### Internal system of blacklisting users
> * A field for blacklisting users was added to a listing
> ### Are users able to deactivate their Listings
> * Added a field to Listing for seller to toggle if their Listing is active or not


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
 

## Status Tracking
> To check the status of requirements see [Requirements](https://docs.google.com/document/d/17YE6KGsO0bgrSybgAEzgey409YD4jtOrBdn7RDiNp7Q/edit)
> See also [Issues](https://github.com/Cj4y/Bunnyhug/issues)
Not everything was achieved during the course of the project, due to the challenges faced and loss of development time. However, tests were completed that were helpful to validate the work completed. The state of completion is as follows.

 ### Summary of work semester 2

| Task                                             | Priority | Complete        |
|--------------------------------------------------|----------|-----------------|
| User accounts (create, edit, delete, admin type) | M        | Yes, with test  |
| User authentication                              | M        | Yes, with test  |
| Authorization                                    | M        | Partial, errors |
| Listing (create, edit, delete, show), for Seller | M        | Yes, no UI      |
| Listing display for Buyer                        | M        | No              |
| Filtering Listings                               | M        | No              |
| Order of buyer (create, edit, delete, show)      | M        | No              |
| Cart                                             | M        | Partial         |
| Filter inactive listings                         | M        | Yes             |

## Result of the customer walkthrough

## Future plans
#### Addition of requirements:
* Notifications, messaging
* Offers (price for an item) by seller and acceptance/ rejection of offers from buyers
* Shipping options, shows flat-rate shipping
* Data validation
* User profile editing
* Favourites page + filtering
* Suggestions
* Editing of products
* Implementation of image processing  (gathering colour and product category type) after a user uploads an image. 
