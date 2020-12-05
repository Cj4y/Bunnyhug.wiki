# Summary of the work completed

## Cycle 1 Summary:
* Cycle 1:  [Pitch/ shaping](https://docs.google.com/document/d/1qRB2kx53qGYxOhEzCSiA1noLmeQIZEzV4-O7tGJZttw/edit?usp=sharing), [Breadboard version 1](https://github.com/Cj4y/Bunnyhug/wiki/Breadboard), [Class diagram version 1](https://github.com/Cj4y/Bunnyhug/blob/master/class_diag_v1.PNG)

* Completed the react example app, and g-one-done app to familiarize with Ruby on Rails and React
* Listing (add, delete, show, edit) functionality
* Testing of Listing controller and model

Controller
![](https://github.com/Cj4y/Bunnyhug/blob/master/listing_controller_test.PNG)

Model
![](https://github.com/Cj4y/Bunnyhug/blob/master/listing_model_test.PNG)
* Seed database with fake data for Listing and User
* Validation of Listing:  price is >$ 0.01, image is .jpg, .png, .gif only
* Display of Listing and add, delete, edit button UI in plain SCSS
![](https://github.com/Cj4y/Bunnyhug/blob/master/listing_goned.PNG)
* Display of User login, logout
![login_v1](https://github.com/Cj4y/Bunnyhug/blob/master/login.PNG)
* Validation of User, testing custom authorization, helper and session
![](https://github.com/Cj4y/Bunnyhug/blob/master/custom_auth_testhelper.PNG)
![](https://github.com/Cj4y/Bunnyhug/blob/master/custom_auth_session.PNG)
* [Model Relationships mockup based on ActiveRecord syntax](https://github.com/Cj4y/Bunnyhug/blob/master/model_relationships_v2.txt)
* Migration of other classes that are not yet implemented and need to be changed
![](https://github.com/Cj4y/Bunnyhug/blob/master/successful_migration.PNG)

## Cycle 2 Summary:
* Cycle 2: [Shaping](https://github.com/Cj4y/Bunnyhug/wiki/Cycles), 
Breadboard version 2, fat marker sketches, class diagram version 2

### Fat marker sketches
![Fat markers v1](https://github.com/Cj4y/Bunnyhug/blob/master/fatmarkers_v1.PNG)

### Breadboard version 2
![breadboard version 2](https://github.com/Cj4y/Bunnyhug/blob/master/breadboard2.PNG)

### Class diagram version 2
![Class diagram version 2](https://github.com/Cj4y/Bunnyhug/blob/master/class_diag_v2.PNG)

* Listing - changed data stored
* Implemented Devise for user authentication which is more comprehensive, tested, and open-source 
* Changed Listing display for seller and User UI to use React 
* Added filter for active and inactive Listings
Add Listing
![](https://github.com/Cj4y/Bunnyhug/blob/master/add_listing.PNG)
List of Listings
![listing display for seller](https://github.com/Cj4y/Bunnyhug/blob/master/listings_list.PNG)
Login screen
![](https://github.com/Cj4y/Bunnyhug/blob/master/loginscreen_react.PNG)
Sign up screen
![](https://github.com/Cj4y/Bunnyhug/blob/master/signup.PNG)
* Seed database with fake Listing and User data
![](https://github.com/Cj4y/Bunnyhug/blob/master/bunhug_seed.PNG).
* Add error messages logic (including unauthorized  401) and UI validation
![](https://github.com/Cj4y/Bunnyhug/blob/master/password_valid.PNG)
![](https://github.com/Cj4y/Bunnyhug/blob/master/validation_bunhug.PNG)

## In short, what was expected this semester before the presentation (see last section of this document for tasks for the rest of December)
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
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |
|                                                  |          |                 |

### Installations: 
>* Ruby language.
>* Rails framework.
>* JavaScript package manager Yarn.
> * ChromeDriver for automated testing
> * VS code as an editor
> * MySQL database

## Summary of issues considered and resolved
> See [Issues](https://github.com/Cj4y/Bunnyhug/projects)| Issue | Solution |
| Issue                                                                            | Solution                                                                                                                                                                   |
|----------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Windows system for Linux (WSL) has too many issues for Ruby on Rails development | Use a remote server (Hetzner) with a non-default port remotely over ssh in Visual Studio Code Secured port connections with firewall                                       |
| Which database solution to use?                                                  | Whichever works at this point in development Secured MySQL database after trying PostgreSQL                                                                                |
| Implemented custom authentication                                                | Switched over to Devise since it is too complicated to deal with custom authentication                                                                                     |
| Spent too much time on Ruby, Rails and React tutorials                           | A better workflow is needed, and was developed by the beginning of December after becoming familiar with language, development and testing tools Follow the issue tracking |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |
|                                                                                  |                                                                                                                                                                            |                                                               |                                                                                                                                                                            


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
| Contribution                                                                                                                                      | Time Spent              |
|---------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|
| Gathering Requirements                                                                                                                            | 2.5 hours               |
| Finding clients                                                                                                                                   | 1.5 hours               |
| Writing proposal                                                                                                                                  | 3 hours                 |
| Problems with setup, using Heroku and development environment                                                                                     | 10 hours                |
| Set up environment, Docker and remote linux environment                                                                                           | 10 hours                |
| Learning Ruby                                                                                                                                     | 4 hours                 |
| Learning Ruby on Rails                                                                                                                            | 5 hours                 |
| Learning vim then switching to vs code                                                                                                            | 2 hours                 |
| Design of breadboard version 1                                                                                                                    | 2 hours                 |
| Meeting 1 with Ameya                                                                                                                              | 30 minutes              |
| Meeting 1 with Yask                                                                                                                               | 20 minutes              |
| Meeting with end-user Emma (seller of used clothing)                                                                                              | 2 hours                 |
| Refining requirements                                                                                                                             | 3 hours                 |
| Design of data model version 1                                                                                                                    | 3 hours                 |
| Design of Fat Markers version 1                                                                                                                   | 1 hour                  |
| Get-one-done rails app (g-one-done) User authentication (normal user and administrator) Listing (add, delete, show, edit, create) Listing testing | 8 hours                 |
| React example app                                                                                                                                 | 3 hours                 |
| Meeting 2  Ameya                                                                                                                                  | 30 minutes              |
| Meeting 2 Yask                                                                                                                                    | 20 minutes              |
| Meeting 3 Yask                                                                                                                                    | 20 minutes              |
| Meeting 3 Ameya                                                                                                                                   | 20 minutes              |
| Main application (bunhug):                                                                                                                        |                         |
| Design of breadboard version 2                                                                                                                    | 10 minutes              |
| Design of data model, class diagram mockup versions 2                                                                                             | 30 minutes              |
| Meetings with Yask and Ameya                                                                                                                      | 20 minutes              |
| Implementation of devise for User                                                                                                                 | 30 minutes              |
| UI for User (React)                                                                                                                               | 1 hour                  |
| Testing of User                                                                                                                                   | 30 minutes              |
| Implementation of Listing with updated attributes, JSON partial                                                                                   | 2 hours                 |
| UI of Listing (React) and Error message UI                                                                                                        | 1.5 hours               |
| Testing of Listing                                                                                                                                | 1 hour                  |
| Seed database with fake data                                                                                                                      | 30 minutes              |
| Dealing with other errors during development, rabbithole reading too far into security of web applications                                        | 3 hours                 |
| Meeting 5 with Ameya                                                                                                                              | 10 minutes              |
| Total hours                                                                                                                                       | 72 hours and 40 minutes |


## Interactions with customers, users and others
### Main contributions:
> For more details see [Meetings notes](https://docs.google.com/document/d/1yYOa656nIEVd7R6eUlaK-jUBmGIYTrjat84k2LgZ0Yk/edit)

### Ameya (4 meetings):
* Suggested ”rss feed” style page for styles - put in can have requirements
* Simplify, don't have people pick their styles on their profile
* Logic if buyer bought from certain seller, allow them to review the seller
* think about types of reviews (size accurate, messaged quickly) and simple star system with comments
* This resulted in a star-rating object
* A needed feature would be the ability to flag inappropriate posts
* There should be some kind of internal system to blacklist users, as an example, these can be users who do not send items that were as advertised, or post inappropriate listings
* This discussion led to a change in requirements, and adding an administrator-type user that is able to see how many listings are on the website, that will have the ability to see further functions in the future

### Yask (4 meetings):
* GraphQL can be implemented
* Do a small rails app in a weekend to get started
* MySQL is acceptable to use, focus on implementation rather than perfect environment setup

### Professor Garzon (2 meetings):
* Keep meetings notes, task tracking organized from the beginning
* Reach out to Wassim for ML or computer vision suggestions
* Have login and listing for demo in the first presentation

### Wassim (Teaching assistant) (1 meetings):
* Reviewed the first presentation
* Applying computer vision is not simple (this is his research topic)
* This led to defining the task of adding computer vision as image processing, to autofill simple categories when a user uploads a photo of a listing such as colour and item type
 
### Emma Hamilton (end-user, vintage clothing seller, costume designer) (1 meeting):
* Suggested a trending tags page where sellers can find trends on based on website traffic to market their items more effectively: Ie: #cottagecore
* Resulted in an addition of a requirement of S, “should do” priority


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
Not everything was achieved for the first semester, due to the challenges faced resulting in a loss of development time. The main losses were
 
## Plans for the next semester 
> Below are the proposed cycle pitches
* Meetings with clients are held approximately once a week

| Date     | Task                                                                                                        | Priority |
|----------|-------------------------------------------------------------------------------------------------------------|----------|
| December | Verify testing of Listing is complete                                                                       | M        |
|          | Implement query of Listings with GraphQL                                                                    | M        |
|          | Merge cart from get-one-done rails app to master app                                                        | M        |
|          | Merge administration account authorization logic from get-one-done rails app to master app                  | M        |
|          | Add UI for Listing display (homepage)                                                                       | M        |
|          | Add ability to add listings to favourites                                                                   | M        |
| January  | Allow user to view their favourite listings                                                                 | M        |
|          | Complete fat marker sketches                                                                         | S        |
|          | Add instant messaging functionality                                                                         | S        |
|          | Add submission of offers (price for an item) by seller and acceptance/ rejection of offers from buyers      | M        |
|          | Add fake data                                                                                               | M        |
|          | Add search                                                                                                  | S        |
|          | Testing of added functions in January                                                                       | M        |
| February | Add UI for displaying listings after filters or search are applied                                          | M        |
|          | Add auto filling of listing fields with image processing (colour, background extraction) after image upload | S        |
|          | Add user profile page UI                                                                                    | M        |
|          | Allow user to edit their information                                                                        | M        |
|          | Add ability to deal with payments                                                                           | M        |
|          | Add more fields to User (messaging, payments, address)                                                      | M        |
| March    | Testing of February functionality                                                                           | M        |
|          | Add ability to track trending hashtags                                                                      | S        |
|          | Allow users to view the *Collection page of a certain user                                                  | M        |
|          | Allow user to buy multiple items from a seller at once                                                      | M        |
|          | Hide listing when buyer confirms their order                                                                | M        |
| April    | Add notification functionality                                                                              | M        |
|          | Add notification UI                                                                                         | M        |
|          | Usability testing                                                                                           | M        |





















 

