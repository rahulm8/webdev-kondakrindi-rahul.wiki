[LogDown Home Page](https://logdownproject.herokuapp.com/) <br>
**User searches for list of domain objects**: 
* A user of ROLE 1 views his profile page on logging in. 
* From the profile page, he navigates to a list of food logs that have been created by him. 
* All CRUD operations can be performed on food logs. 
* Upon navigating inside a food log, the user can search and food items to his log. 
*If he wants to add an item to the breakfast category, he will click the plus icon and then will be prompted to search for a food item by typing in the name and add the food item from Nutrionix API.

**User views details of a particular domain object listed in the search results**: 
* Upon entering a food item name, a list of top 10 matching food items with a basic information are displayed. * Upon clicking on a particular food item, the user is shown more details about the food item in an alert box at the top of the page.

**A user views all domain objects related to the user**:
* The user can view both the domain objects that are related to him namely food logs and food items. 
* He can view the food logs by navigating to the food log list page. 
* He can view the food items by navigating to a particular food log and can view all food items associated with that particular food log.

**A user related to a domain object**:
* A user is a related to a list of food logs (domain object). 
* A user contains many foodlogs. A foodlog can belong to only one user

**A domain object related to another domain object**:
* A foodlog is related to a food item. 
* A foodlog can contain many food items. 
* A food item can also belong to several foodlogs.

**Admin**:
* Upon logging in as an admin, the admin has an option to view all the users in the database.
* In the user list, he can select an existing user and either update its fields or delete the user entirely.

