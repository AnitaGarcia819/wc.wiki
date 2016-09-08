#WinaryCode

###Summary 
WinaryCode, with an intentional 'a,' inspired by binary, will be a web application where wine experts, buyers, makers and consumers can fill out a wine assessment virtually, as opposed to physical paper. WinaryCode will be used during wine tastings, where the user provides an analytical sensory evaluation of the wine, such as appearance, smell, and taste. Each user will be required to have an account that grants them access to their profile, assess wine, and the ability to keep record of the wines they have assessed, while an administrator will have visibility to all of the user's assessments. 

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
    * Upon clicking on the wine, you will be able to take an assessment. 

*  User Features  
    * A user of the web application will have the option to create an account and log in with their Facebook account. 
    * Once the user is logged in, they will be able to 
        * Update their account credentials on their profile page
        * View the wines they have assessed  
        * View a map that pins where the wine location of the wines they have tasted are using the Google Maps API.

* Administrator Features 
    * Once the Administrator is logged in, they will be able to 
        * Update their account credentials on their profile page
        * View everyone’s assessments
        * View wine bottle data from inventory 
        * Edit wine bottle data from inventory 
        * Insert Aromas to be displayed 

Risks: An image text detection library will be needed to make registering wine bottle data onto the inventory feasible with our time scope. 

Facebook
User Profile 
View wines tasted
Map illustrating tasting locations 
Administrators page
View everyone’s assessments
View wine bottle data from inventory 
Edit wine bottle data from inventory 
Insert Aromas
Search for wine 
Register wine 
With and without picture of label 

