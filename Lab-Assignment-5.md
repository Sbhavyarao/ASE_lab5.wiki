# Objective:

Create an Ionic application using firebase , one cordova plugin , Ionic.
1. Used firebase authentication Email/password and Facebook.
2. Used firebase real time data base stored searched movie data of the user.
3. Added text to speech ionic native cordova plugin to speak out the searched movie name.
4. Deployed the application.

# Features:

* In register page user can register. Registered data will be stored in firebase.
* In Login page user can log in.It will pick the login details from firebase.User can log in once he/she enters the valid 
  details. If not alert message was shown.
* Added Cordova text-to-speech plugin.

# Implementation:
1. Created an ionic project using tabs menu template.

![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/1.PNG)

2. Created firebase account.  Added firebase web app scripts to project. 

![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/2.1.PNG)


![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/2.2.PNG)


3. Enabled sign-in methods. For sign in we need to import @angular/fire module

![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/3.1.PNG)


![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/3.2.PNG)


![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/3.3.PNG)


4. We have used ionic native cordova “TexttoSpeech” plugin to speak out the searched movie.We have installed ionic cordova plugin add cordova-plugin-tts  and npm install @ionic-native/text-to-speech


![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/4.1.PNG)


5. We are storing the data in firebase real time database.

![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/5.1.PNG)

![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/5.2.PNG)


![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/5.3.PNG)

6. Finally we ran our app in emulator.Used Ionic cordova run android command.

![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/6.1.PNG)


![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/6.2.PNG)


# Design:
1. Created ionic menu bar using ionic tabs menu templates.

2. Initially login page will be shown.

![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/7.1.PNG)

3. Once the user logins he can go to movieclub page where the previously searched data for that particular user will be 
   shown

![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/7.2.PNG)

![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/7.3.PNG)


4. When the user search for any movie that data will be shown and using text to speech tha searched movie name will spoken 
   out.

![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/8.1.PNG)


![](https://github.com/Sbhavyarao/ASE_lab5/blob/master/images/8.2.PNG)


# References:

*   https://www.w3schools.com/
*   https://www.themoviedb.org/documentation/api/
*   https://www.uclassify.com/browse/uclassify/sentiment
*   https://angular.io/guide/form-validation
*   https://firebase.google.com/docs
*   https://ionicframework.com/docs/native/text-to-speech


# Conclusion:

* We got an idea about Firebase authentication and data storage  and  ionic cordova plugins 









