##WC APIs

## Database configuration 
#### >>Include DB
This API will connect the web page to the database. It contains a function 'getDatabaseConnection()' that will return a connection to the database. 

## Get data 
#### Red Aroma Values 
This API will populate the the drop down tags in the red assessment form. 
#### >>White Aroma Values 
This API will populate the the drop down tags in the white assessment form.
#### >>Assess Wine
This API will insert the assessment data into the assessment table.  

## Store data
 
#### >>Register Wine
This API will insert wine bottle data (Producer, Name, Region etc..) via the function insertBottle(). This function will place data into the database. There are other functions that we have associating with Wine Bottles, such as deleting and retrieving. 

#### >>Register User
This API will insert User credentials into our database via the function via the insertUser(). This function takes parameters (Username, Password, Age, etc...) and inserts into our database. There are other associated functions, such as deleteUser() and isUser(), which delete users and verify that users exist, respectively.   

