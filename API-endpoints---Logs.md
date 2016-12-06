##WC APIs + Logs  

## Logs  
To access logs, a member of the teams need to log on to the AWS console, and download them. We are using error_logs to track website traffic.  

## Database configuration 
#### >>Include DB
This API will connect the web page to the database. It contains a function 'getDatabaseConnection()' that will return a connection to the database. 

## Get data 
#### >>Search 
Sends an SQL query with user search query. This will search query against multiple field in the table 'wine_bottle' to retrieve the wine that the user is tasting. The result will be used on the home page. 

#### >>Red Aroma Values 
This API will return a json object of all red aromas from the table 'aromas.' It is called from index.php, where it is called. The values returned are used to populate the the drop down tags in the red assessment form. 
#### >>White Aroma Values 
This API will return a json object of all red aromas from the table 'aromas.' It is called from index.php, where it is called. The values returned are used to populate the the drop down tags in the white assessment form.  
#### >> Profile Assessment History  
This API will return a json object that will return the assessment meta data for a specified user. This will be used to populate the user's profile wine assessment history table.  
#### >> Assessment Info  
This API will return a json object that will return the assessment meta data for all users. This will be used to populate the wine assessment history table in the admin's profile.  
#### >> Complete Profile 
This API will be called when a first time user of the system registers their account through Facebook. They still need to fill out some information, which gets stored to the registered user table via this end point.  


## Store data
#### >>Assess Wine
This API is called from each wine assessment form, both the red and white. This API will insert the assessment data into the correct assessment table. 

#### >>Register Wine
This API will insert wine bottle data (Producer, Name, Region etc..) via the function insertBottle(). This function will place data into the database. There are other functions that we have associating with Wine Bottles, such as deleting and retrieving. 

#### >>Register User
This API will insert User credentials into our database via the function via the insertUser(). This function takes parameters (Username, Password, Age, etc...) and inserts into our database. There are other associated functions, such as deleteUser() and isUser(), which delete users and verify that users exist, respectively.   

## Modify Data 
#### >> Update Profile  
This API will allow the user to modify their account username or password. An SQL query will be ran to update their existing username or password to their new username or password.  