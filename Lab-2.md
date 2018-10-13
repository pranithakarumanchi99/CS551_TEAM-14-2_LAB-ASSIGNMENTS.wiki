# Lab 2  
## Team 14 - 2  
### Gulnoza Khakimova (ID: 28) and Pranitha Saroj Karumanchi (ID: 24)   
[Youtube Video](https://youtu.be/NUHpFETCM2k)  
[Source Code](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/tree/master/Lab%202/Source)  
## Part 1  
### Objective  
The purpose of this task was to create Android application which has login and sign up page. registration page should use any of cloud services to store credentials. Home activity should use Machine learning API. Also application should use smart phone hardware features.     
### Features   
* Application has login page and login with social media feature which uses Facebook to log in
* Application has sign up page which integrates with Firebase and stores credentials which helps user to login in into application. 
* Application uses camera to take a photo and uses Deep Learning API - Clarify API to detect what is displayed on image. 
* Application has user friendly interface. 

### Styling/UI
Since UI is very important for user and success of application we did not avoided spending time on designing our application. User interface of application is user friendly. It is simple to navigate through application. We used custom settings for buttons, text fields and set neutral background image. Each page has consistent layout and design. We created Login layout, Sign Up Layout and Home Layout.
### DataBase
We used Firebase database for our project which stores user’s credentials when they sign up to use our application. We store username and password in our database so when user tried to login in we check our database to make sure that they present in it. Application makes a call to Firebase Realtime database to perform login validation. If user does not have account, they can click on sign up button and register by filling out required information. After that we store their e-mail addresses and passwords to RealTime database so next time user can use those credentials to login into application.  Please see screenshot of our database below:

![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/1.JPG?raw=true)

### Source Code

Our application is Android application which has Login Activity, Sign Up Activity, Facebook Activity and  HomePage Activity and each Activity has related to them layout. 

**Login Activity**

Login activity has two fields username and password. Where user can enter their credentials. When Login button is clicked we perform username and password validation - we make sure that they are not empty and that they are registered users by checking it in Firebase database. 
Here on create we are getting hash key do we can perform Facebook login also we are initializing buttons:
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/2.JPG?raw=true)  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/3.JPG?raw=true)

‘checkCredentials’ function is called to validate user name and password. We are getting username and password from EditText fields and comparing them agins usernames and passwords stored in Firebase Realtime database by looping through childs, if they are present we set validation flag to true:  

![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/4.JPG?raw=true)  

Below code shows how we navigate between pages by calling Intent:  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/5.JPG?raw=true)  

Facebook activity which perform login by using social media:  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/10.JPG?raw=true)  

Sign up activity which stores username and password to our database:  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/11.JPG?raw=true)  
Main Activity perform API call to Clarify to get make image recognition by URL:  

![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/12.JPG?raw=true)  


### Steps
First page of application is login page, user needs to input their username and password then click login button or login can be performed by clicking login using Facebook button. If user want to login using their social media they need to provide their credentials which gets validated and user is redirected to home page.   
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/IMG_0184.PNG?raw=true)  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/IMG_0186.PNG?raw=true)  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/IMG_0191.PNG?raw=true)  
If user does not have an account they can sign up by clicking sign up button, which will take them to registration page where user is prompt to fill out required information. After registration user can log in using their email and password.   
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/IMG_0189.PNG?raw=true)    
Home page has a button Photo which opens up camera and take a photo.    
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/IMG_0187.PNG?raw=true)  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/IMG_0188.JPG?raw=true)   
Home page also have Field where user can enter image URL so it gets detected by Clarify API and image classification will be outputted on the screen.  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/IMG_0185.PNG?raw=true)   
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/IMG_0190.PNG?raw=true)



### APIs 

We used Clarify API deep learning API to classify an image. Url of the image is send to the server where model runs and perform image recognition. Then result is returned in Json format. In order to make API call we need to get Key which will be given to us when we create account in Clarify. 

### References
1. https://clarifai.com/developer/guide/android-sdk#android-sdk
2. https://developer.android.com/reference/java/net/HttpURLConnection
3. https://console.firebase.google.com

## Part 2

### Objectives

Objective of task 2 was to create Ionic application which runs both on Android platform and Web Application. Application should use any of Machine Learning APIs and should have good design and implementation. 

### Features
* Application work on both Web and Android 
* Application has login and sign up pages
* Application perform Face detection to predict gender and age
* Application has text to speech functionality

### Styling/UI

Application has easy to navigate and good design interface which is same for both Web and Android application. It is user friendly and user custom features such as text fields with rounded corners and custom buttons. User will have good experience while using our application. 

### Source Code
We created ionic application which will work both on Android and Web browser. Here we are defining our app.ts:  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/6.JPG?raw=true)  
Declaring out modules such as login, registration and main page. Defining bootstraps and providers:  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/7.JPG?raw=true)  
Here is our index.html page where we are setting application layout:  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/8.JPG?raw=true)    
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/9.JPG?raw=true)  


### Steps

First page is login page where user is asked to enter their username and password if user does not have an account they can go to registration page and create an account.   
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/IMG_1129.jpg?raw=true)  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/IMG_1133.jpg?raw=true)  

Registration - in order to create an account we need to fill out required information such as: 
Email address and password. Alert will pop up saying that registration was successful.  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/IMG_1130.jpg?raw=true)   
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/IMG_1131.jpg?raw=true)  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/IMG_1132.jpg?raw=true)  

Home page has take a picture button which open camera and takes a picture. Then when Get Analysis button is click application perform Face detection and outputs result to the screen.   
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/IMG_1134.jpg?raw=true)  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/IMG_1135.jpg?raw=true)  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/IMG_1136.jpg?raw=true)

Result is also represented by text to speech which will read result to a user. 
In order to logout we need to click on Logout button.

### APIs

We are using Kairos API to perform Face detection which gets our image send to the server where image runs through Machine Learning model and makes a prediction. Then we get result back in Json format. In order to use Kairos API we need to create account and get application key and ID key so we can use it when making post request. If we get successful respond result gets outputted on the screen.   

### Unit testing  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/lab2-7.JPG?raw=true)  
![](https://github.com/pranithakarumanchi99/CS551_TEAM-14-2_LAB-ASSIGNMENTS/blob/master/Lab%202/Documentation/lab2-8.JPG?raw=true)  

### References
1. https://www.kdnuggets.com/2017/02/machine-learning-data-science-apis-updated.html
2. https://www.kairos.com/docs/api/
3. https://ionicframework.com

### Contribution
Gulnoza Khakimova - Task 1, Report, Wiki page, Video - 50%
Pranitha Saroj Karumanchi - Task 2, Report, Wiki Page, Video - 50%

