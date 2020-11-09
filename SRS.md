# **Sprint 2**

## App Title

## Author: Team Cheeots, ISIT 320 Bellevue College, Fall 2020

## __Abstract__: 
 Keeps track of and manages food reviews for just your friends and family. Exclusive food review database.

 ## __Project Statement__
  You and your friends or family eat out sometimes, that’s cool and fun. You get to a new place and want to know which dish that will be good or which to avoid.  We got you.  With Food Club, you will be able to share a strategic description of your experience based on critical elements that you and your social circle care about. 

  ## __Description__
  A mobile friendly webapp social network/social database where you can quickly find and write food reviews within your own exclusive social network within the Yip! platform. See your friends’ opinions of the dishes they recently eat in a news feed and know if you want to try that place or skip it entirely. Search for the dish that looks interesting in the menu you’re holding to see if there’s something unforgivable about it. Find the best beef teriyaki, Tonkotsu ramen, Hawaiian fried chicken sandwich, cheap good salmon sushi, or lamb gyro that your friends have tried without worrying about paid and fake reviews wasting your time and hard-earned cash. 

  One of the most differentiating aspects of this app is the ability to find relative critical opinions and minimize the need for data rejection that’s so prevalent in today’s popular review platforms. This is achieved by limiting the reviews to relevant reviews from actual people that you know and whose opinions you understand. The expected average size of social networks may be as small as 1 to as large as 20 people. No longer is cloud sourced aggregation your only source of data. 

  ## __Scope and Scale__

The Yip! web application will be designed to be readable on any desktop, laptop, or mobile web browser. This includes scaling of elements, easy to access navigation, and readability of all text. There will, however, not be a standalone mobile application developed at this time. 

Yip! contains three unique types of pages in total. The homepage, where you can navigate to the different parts of the application. The review creation page, where you can create a new review and push it to the database. And finally the view page, where any review can be viewed and edited. 

While greater integration with web features is expected, the initial launch of Yip! will be making use of hard-coded example locations, users and reviews with support for dynamically adding reviews. Despite the limited database flexibility, the web application will clearly display interactive database functionality along with a user login function. The user account provided for testing will be able to browse all parts of the web application. 

A Google API call will be utilized to provide some maps functionality to the restaurant pages. This will  allow users to get a better feel for the location. 

Important to note are features that were considered but are not being included. A personal messaging/chat system would put significant stress on our UI design as well as adding several layers of complexity to interaction with the application, so this was scrapped for now. The ability to create new user accounts is one that should absolutely be shipped with the final release, but as of now our slated release is only able to interact within a set group of users. 

## __Assumptions__

 * User has a computer or mobile phone
 * User has Internet access
 * User has Internet browser
 * User has a Yip account
 * User is an active member of his or her foodie community

 ## __User Narratives__

 Jane Doe wants to find amazing restaurants and dishes around her town, based off recommendations from her trusted group of foodies. To get her group’s reviews, Jane opens her Yip App on her smart phone. She arrives at the login page and provides her user credentials. Once authenticated, Jane arrives at the homepage. On the homepage, Jane sees a navigation menu at the top of the page. In the navigation menu, the user can see two buttons and three links. The first nav link is labeled home and on click, the user is taken back to the homepage. When the user clicks on the second link (Create), they are taken to a create review webpage. On the page, the user can see a create review form with four fields. These four fields are as follows: restaurant, date, star rating (1-5) and a comment box for the user the leave their own remarks. Upon finishing the review, the user clicks a submit button which sends the form information to a database to be saved. The user gets a message informing them that their review was successfully saved. After finishing their review, the user wants to view other saved review, so they click on the third link in the nav bar which takes the user to the view saved reviews page. From here the user can view past reviews of restaurants. The user also sees buttons named delete and edit reviews. When the user wants to delete or edit a review, they can select which review and then submit. The user’s selection is then sent to a database to make the desired changes/deletion. The buttons in the nav bar are labeled New Review and View Saved Reviews. The user can click on either of them and see that the buttons are another option to get to the second and third webpage for creating and viewing reviews. 


## Use Case Scenarios
![alt text](images/UseCaseScenarios.png)

## __List of Steps__

 1. Establish secure connection to Internet
 2. Launch app
 3. Login page
    -   Enter Username
    -   Enter Password
 4. System will bring user to Home Page
 5. Push two buttons in the navbar (New Review, View Saved Review)
 6. Click New Review
    -   System directs user to the new review page
    -   Start a new review
        -    User enters restaurant in text box
        -    User enters date in text box
        -    User chooses 1-5 in asterisks for rating a restaurant from a drop down menu
        -    User writes a review in comment box
             -     Systems connects with a local server and the review is saved on a local server
 7. User clicks View Saved review
    -   User view saved review
        -    User can delete review from the local server
        -    User can edit review from the local server
    -   Click Edit Review
        -  User connects to a local server and saves review to database 
    -    Click Delete Review
         -  Connects to a local server and delete review from database 
 8. User Closes App

 ## __Test Plan__

 ## Sequence Diagram
![Test Plan Table](tableImages/testPlan.png)

## Activity Diagram
![alt text](images/ActivityDiagram.png)
         
 ## Sequence Diagram
![alt text](images/SequenceDiagram.png)

## ERD
![alt text](images/ERD.png)

## Class Diagram
![alt text](images/ClassDiagram.png)

## Logical Database Diagram
![alt text](images/LogicalDatabase.png)

## CRC
![alt text](images/CRC.png)

## TOR
![alt text](images/TOR.png)

## State Diagram
![alt text](images/StateDiagram.jpg)
