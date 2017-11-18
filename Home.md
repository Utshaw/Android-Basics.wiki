# Welcome to the Android-Basics wiki!

# Tutorial
## [Maps](Maps_API)
1. **Generate SHA-1 Key**<br>
In Mac/Linux:
`keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android ` <br>
For windows: <br>
* Navigate to your jdk directory on the terminal (example)<br>
 `cd C:\Program Files\Java\jdk1.7.0_05\bin`<br>
* Use the following command:<br>
` keytool -list -v -keystore c:\users\your_user_name\.android\debug.keystore -alias androiddebugkey -storepass android -keypass android`<br>
2. Go to [google developers console](https://console.developers.google.com/apis/dashboard) and create a new project 
![Create a new project in google developers console](https://user-images.githubusercontent.com/18516336/32933002-74b377cc-cb93-11e7-8a11-8ebc1f887285.png)<br>
3. Go to creadentials page --> API Key --> Restrict that key for Android --> Put your package name & SHA - 1 key accordingly <br>
![Credentials ](https://user-images.githubusercontent.com/18516336/32936561-f159bdda-cb9e-11e7-90ac-b18930464fcd.png)<br>
4. Create an extra file for putting API key inside your app (This will help to gitignore API key) . Add API key to string resource. <br>
5. Add this into your app's manifest:<br>
    `<uses-feature`<br>
    `android:glEsVersion="0x00020000"`<br>
    `android:required="true"/>`<br>

[Check the updated code here](https://developers.google.com/maps/documentation/android-api/config#specify_requirement_for_opengl_es_version_2)<br>
6. Enable Google Maps Android API (For showing the map) & Google Places API for Andorid (For PlacePicker and Place Auto Complete)
7. [Add API Key to your manifest file](https://developers.google.com/maps/documentation/android-api/signup#add_the_api_key_to_your_application) <br>
8. [Set location permission](https://stackoverflow.com/questions/6656258/access-fine-location-androidmanifest-permissions-not-being-granted)<br>
9. [MainActivity.java](https://github.com/Utshaw/Android-Basics/blob/master/Maps_API/app/src/main/java/io/github/utshaw/maps_api/MainActivity.java) <br>
10. [activity_main.xml](https://github.com/Utshaw/Android-Basics/blob/master/Maps_API/app/src/main/res/layout/activity_main.xml)<br>
11. Launch the app. Make sure to give location permission. 
## Firebase
1. Follow this tutorial: [Udacity](https://classroom.udacity.com/courses/ud0352/lessons/daa58d76-0146-4c52-b5d8-45e32a3dfb08/concepts/30f87781-896d-4ba4-8e5a-6ac95dbde072) <br>
2. If you face problem with keystore follow process told in the Maps Section in this wiki page.