# AIM
The aim of this lab is to create a REST service fro CURD operation in MongoDB using Foursquare API.Along with this we can update and delete the data using REST service in MongoDB.
# MongoDB
It is the database where the data is stored in form of documents and fields.
# CURD
This is the set of operations Create Update, Read and Delete.These operations are shown in the applications as follows.
# Deployment
## Home Page
Initially, a home page is created and REST services are included in it.
The home page looks as below.

![](https://github.com/maturivinay/ASE-Lab-Assignments/blob/master/Lab-9/Documentation/homepage.png)
Foursquare API has been used to make this homepage which will fetch data about the nearby restaurants and also based on the type of food.
## Search food
Once the type of food item and the location are entered the nearby restaurants will be displayed as below.
![](https://github.com/maturivinay/ASE-Lab-Assignments/blob/master/Lab-9/Documentation/searchhome.png)
The obtained results will be automatically updated into the MongoDB database. The database is created in MLAB.
## Database Storage
The data that is going to be stored in the database looks as follows.
As in the search homepage, we got only two results, only two results will be updated in the database as follows
![](https://github.com/maturivinay/ASE-Lab-Assignments/blob/master/Lab-9/Documentation/insertinitial.png)

## Update Database
We can add the data to the database using the update button.
The updating process looks as follows.
![](https://github.com/maturivinay/ASE-Lab-Assignments/blob/master/Lab-9/Documentation/updatehome.png)

## Updated Database
Once the data is updated using update button, the database looks as follows.
![](https://github.com/maturivinay/ASE-Lab-Assignments/blob/master/Lab-9/Documentation/updateDB.png)
## Delete data in database
We can delete the data in the database from homepage using delete button as follows.
![](https://github.com/maturivinay/ASE-Lab-Assignments/blob/master/Lab-9/Documentation/deletehome.png)
## Deleted data in the database.
Once the data is deleted using the delete button the database looks as follows.
![](https://github.com/maturivinay/ASE-Lab-Assignments/blob/master/Lab-9/Documentation/DeleteDB.png)

Finally, the data is updated and deleted in MongoDb using REST CURD operations through Foursquare API.
