#WinaryCode

###Summary 
WinaryCode(wc), with an intentional 'a,' inspired by binary, will be a web application where wine experts, buyers, makers and consumers can fill out a wine assessment virtually, as opposed to physical paper. WinaryCode will be used during wine tastings, where the user provides an analytical sensory evaluation of the wine, such as appearance, smell, and taste. Each user will be required to have an account that grants them access to their profile, assess wine, and the ability to keep record of the wines they have assessed, while an administrator will have visibility to all of the user's assessments. Wc will be a web based application with mobile device capabilities. 

##Functionality 
* Fill Out Wine Assessment Form 
    * A person without an account and user alike are able to fill out a wine assessment form, which is a different form depending if the wine being tasted is a white wine or a red wine; the color of wine is determined by searching for the wine (more detail under 'Search Wine in System'). 
    * Each form populates its fields with its respective primary and secondary color, aromas, and structural characteristics. 

* Register Wine Being Tasted to System
    * Before taking an assessment, the person filling out the wine assessment form will need to register a form with the wine bottle meta data, such as wine name, appellation, region, year, alcohol percentage, etc. 
    * The wine bottle data that is collected from this process will be saved as inventory using cloud storage for future users to retrieve from upon searching for a wine they are tasting (more detail under 'Search Wine in System'). 
    * If user chooses not to manually fill out form, they can take a picture of the wine bottle label, and through image detection, the fields will automatically be populated with wine meta data. 

* Search Wine Being Tasted
    * A database will be populated with an inventory of wine that have been tasted, which can be queried to find wine being tasted. 
    * Search will use a query match, but not an exact match. If you are looking for a Chardonnay wine, you can search 'Chard' and see your wine, along with it's meta data shown. 
    * Populate autosuggestion as user is typing
    * The query string will be highlighted on the list 
    * Filter search by wine bottle by meta data 
    * Upon clicking on the selected wine, you will be able to take an assessment. 

*  User Features  
    * A user of the web application will have the option to create an account and log in with their Facebook account. 
    * Once the user is logged in, they will be able to 
        * Update their account credentials on their profile page
        * View the wines they have assessed  
        * View a map that pins where the wine location of the wines they have tasted are using the Google Maps API.
        * Have access to the social media component (more detail under 'Social Media Component'). 

* Administrator Features 
    * Once the Administrator is logged in, they will be able to 
        * Update their account credentials on their profile page
        * View everyone’s assessments
        * View, Edit, and Remove wine bottle data from inventory 
        * Insert Aromas to be displayed 

* Social Media Component 
    * Open feed where newly tasted wines are posted, displaying user image, name, wine name, and assessment summary, namely the concluded wine score.   
    * A side panel of users that displays their user image.
    * Upon clicking the user image on panel, the user will be taken to that user's profile, where their tasting history is visible. 
    * Users can have a private or public account. If their account is private, their assessments will not be posted to the feed and their name and user image will not be displayed on user panel. 


Risks: An image text detection library will be needed to make registering wine bottle data onto the inventory feasible with our time scope. We also need to get familiar with unfamiliar technologies and tools such as API's such as Facebook, Google Maps, and AWS Elastic Beanstalk. 

##Midpoint Milestone Goals (10/27)
1. Register the wine they are tasting into the inventory by filling out form.
2. (Stretch) Register wine by taking a picture and performing text recognition. 
3. Search for the wine the are about to taste from inventory. 
4. User will be able to create an account, log in, and log out 
    - (Stretch) User will be able to use their Facebook account 
5. Registered user's profile 
    - Make a username or password change on their profile, upload user photo. 
6. Store registered wine bottle data and assessment data onto the cloud storage successfully.

If project is running behind schedule, we will delay the following features:Highlighted query string in populated autosuggestion, and filtering searches by wine bottle meta data  

If project is running ahead of schedule, we will begin the integration of Facebook's login API.

##Final Project Goals (12/5)

1. User will be able to create an account, log in, and log out  100%
    - User will be able to use their Facebook account
2. Keep a consistent look and feel on the GUI 100%
3. Registered user's profile 100%
    - View their tasting history 
    - (Stretch) View their geographical pins on a map. 
4. Administrator privileges will be implemented 20%
    - View every user's tasting history 
    - View, Edit, and Remove wine bottle data from inventory 
    - Insert Aromas to be displayed 
5. (Stretch) Social Media component is functional 100%
    - See other user's profile (including tasting history and map) 
    - Open public feed is posting newly tasted wines
    - Side Panel populating all users 

If project runs behind schedule: Some administrative functionality will be cut, such as viewing wine bottle data from inventory, editing wine bottle data from inventory, and inserting aromas. 

If project runs ahead of schedule: the Stretch goals above will be implemented, and we would implement a feature, which we call bottle recognition, where users are able to take photos of wine bottles as an alternate way to submit information for wine. 

##Technologies Used
* Apache server with REST Endpoints handled by PHP
   * We will be using an Apache server with PHP files that will be accessed through GET and POST HTTP requests.
   * PHP will handle the business logic and connect to the database.
* AWS cloud services
   * Our server and database will be hosted in AWS cloud services using the free tier educational option.
* Database
   * MySQL is the main database option that will store the primary app data. 
   * Data to be store will include 
      * User login credentials 
      * Wine details
      * Wine assessments
      * Wine ratings
* Web client
   * The web client will be created using Google’s Polymer as a framework utilizing Web Components/HTML/Javascript/CSS. 
* Local User Login
   * Users will be able to create an individual profile.
   * User data will persist each time they come back to the app.
* Search (using MySQL)
   * A search feature will match a query string.
   * Auto suggestions will be displayed as the search query returns possible results.
* Third Party API 
   * Facebook log will be used for user login.

##System Overview
![alt text](https://github.com/AnitaGarcia819/wc/blob/master/overview.png "System Overview")
