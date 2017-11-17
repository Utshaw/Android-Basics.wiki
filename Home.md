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
![Credentials ](https://user-images.githubusercontent.com/18516336/32936561-f159bdda-cb9e-11e7-90ac-b18930464fcd.png)