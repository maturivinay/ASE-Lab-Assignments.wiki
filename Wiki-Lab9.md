# AIM
Aim of this lab is to create a REST service fro CURD operation in MONGODB using foursquare API.Along with this we can update and delete the data using REST service in MONGODB.
# MONGODB
It is the database where the data is stored in form of documents and fields.
# CURD
This is the set of operations Create Update, Read and Delete.These operations are shown in the applications as follows.
# Deployment
## First Step
Initially, a home page is created and REST services are included in it.
The home page looks as below.

![](https://github.com/maturivinay/ASE-Lab-Assignments/blob/master/Lab-9/Documentation/homepage.png)
Foursquare API has been used to make this homepage which will fetch data about the nearby restaurants and also based on the type of food.
## second step
Once the type of food item and the location are entered the nearby restaurants will be displayed as below.
![](https://github.com/maturivinay/ASE-Lab-Assignments/blob/master/Lab-9/Documentation/searchhome.png)
The obtained results will be automatically updated into the MongoDb database. The database is created in MLAB.
## Third step.
The data that is going to be stored in the database looks as follows.
As in the search homepage we got only two results, only two results will be updated in the databse as follows
![](https://github.com/maturivinay/ASE-Lab-Assignments/blob/master/Lab-9/Documentation/insertinitial.png)

## Fourth step.
We can add the data to the databse using the update button.
THe updating process looks as follows.
![](https://github.com/maturivinay/ASE-Lab-Assignments/blob/master/Lab-9/Documentation/updatehome.png)
