# Lab 2  
## Team 14 - 2  
### Gulnoza Khakimova (ID: 28) and Pranitha Saroj Karumanchi (ID: 24)   
[youtube video](https://www.youtube.com/watch?v=UUeTTSmSf_g&feature=youtu.be)
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%203/Documentation/lab31.JPG)
[source code](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/tree/master/Lab%203/Source%20Code)

## **OBJECTIVE**
The objective of this task is to integrate with the mongo database and also deploy over the server to Heroku. We created the home page where we enter the details. The homepage should use any of cloud services to store credentials and we also used custom REST services for CRUD operation in MongoDB.

## **Feature**

* Application has fields where we add the data of the car whether it is stolen or crashed.
* Application has a search option where we can search for any car which displays the details of the car like stolen or crashed.
* In this application we have a delete option so we can delete the database.

## **Styling/UI **
The UI has a major role in the application. UI gives better screening and it also helps in navigation through the application. We used text fields and buttons. We also make the best background which makes the end user feel good.

## **Database**
We used MongoDB to store the data we entered in the home page. We also search the data by license plate in the homepage, Where the data is searched in MongoDB and then displayed in the home page. Similarly, we can delete the database from the home page by clicking delete button which is deleted in the database also.

## **SOURCE CODE**

In the server code, we have three endpoints, The first one is adding data to MongoDB
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%203/Documentation/lab31.JPG)

Here is the second endpoint, where we search for data in MongoDB and the searched data is displayed on the home page.

![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%203/Documentation/lab32.JPG)

We deploy to Heroku cloud and this is the last endpoint.


![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%203/Documentation/lab33.JPG)


Here is our package JSON  file which has our dependencies and one of them is a Mongo database 

![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%203/Documentation/lab34.JPG)
 
This is our database with a URL, SO we have configurable

![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%203/Documentation/4.JPG)

This is our HTML page from where we can add information about the car search and we can also check the data is stolen or not, we have search and delete buttons.

![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%203/Documentation/lab35.JPG)


This is our javascript code from where we are making API  calls to  Heroku so in order to insert data, we are making a call to Heroku location by calling an endpoint for searching we're calling search and for deleting which are called delete endpoint.

![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%203/Documentation/lab36.JPG)


## **STEPS**
* This is our homepage where we enter details of the car like a license plate, crashed or not and whether the car is stolen or not.
* We can also check that the database is stored in the MongoDB.
* The search button is used to get the details of the car by the license plate.
* The delete button is used to delete the information.
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%203/Documentation/1.JPG)

![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%203/Documentation/2.JPG)

![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%203/Documentation/3.JPG)






