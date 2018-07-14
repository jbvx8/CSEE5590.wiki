## Lab 3: Android application with Login Activity, Registration Activity, Photo Activity, Machine Learning API Activity, and News Activity
[source](https://github.com/jbvx8/CSEE5590/tree/master/Mobile/Lab3/Source) | [documentation](https://github.com/jbvx8/CSEE5590/tree/master/Mobile/Lab3/Documentation)<br><br>
The purpose of this project was to create a Mobile application for Android using Android Studio which should be able to fetch data from API and parse a JSON response using Async Task and output data in different view and layouts.

### Registration Activity
User has ability to register if they do not have Username and Password. When Sign Up button is clicked registration page open where user can fill out required fields in order to login into application. Alert will be displayed if registration was successful.  
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/IMG_8605.PNG?raw=true)    
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/IMG_8603.PNG?raw=true)    
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/IMG_8606.PNG?raw=true)    

### Login Activity
If user is already signed in he can user username and password to login into application, when login button is clicked application perform validation on credentials.  
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/IMG_8605.PNG?raw=true)    
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/IMG_8612.PNG?raw=true)    

### Social Login
User has ability to login into application using Facebook profile. After clicking Facebook Login user is redirected to Facebook login page.    
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/IMG_8607.PNG?raw=true)  
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/IMG_8608.PNG?raw=true)    
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/IMG_8609.PNG?raw=true)  
### Main Activity
After login or registration, the user is brought to the main page. There are three options: Photo, News, or Log Out.<br>
<img src="https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/Lab3_1.jpg?raw=true" width="250" height="auto"> <br><br>

Log Out redirects the user to the Login Activity page.

### Photo Activity
If the user presses the Photo button, he is redirected to the Photo Activity.  If permission to use the camera has not been granted previously, the user is prompted to give permission for the app to use the camera.<br>
<img src="https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/Lab3_2.jpg?raw=true" width="250" height="auto"> <br><br>

After permission is granted, the user can press the Take Photo button to open the device’s camera.<br>
<img src="https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/Lab3_3.jpg?raw=true" width="250" height="auto"> <br><br>
<img src="https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/Lab3_4.jpg?raw=true" width="250" height="auto"> <br><br>

After the user takes the photo (this one shows the laptop in front of me that I am working on), they can press Retry or OK.  After pressing OK, the image is returned to the Photo Activity and a new button appears for the Identify Activity.<br>
<img src="https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/Lab3_5.jpg?raw=true" width="250" height="auto"> <br><br>

### Machine Learning Activiy - Google Cloud Vision API Label Detection
If the user presses the Identify button, the Google Vision api is called, passing the image taken with the camera.  The label detection method of the api returns a list of possible descriptive labels for the photo, along with a confidence score (0 to 1) for each label. Since this is an asynchronous task, there is a spinner dialog that displays while waiting for the thread to return the result. <br>
<img src="https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/Lab3_6.jpg?raw=true" width="250" height="auto"> <br><br>

Then the list of labels is shown, along where their probability scores:<br>
<img src="https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/Lab3_7.jpg?raw=true" width="250" height="auto"> <br>

The api correctly identifies the image as a laptop, with 98% confidence.  Pressing OK will return the user to the Main Page Activity.

### News Activity
When News button is clicked on main page application perform API call to GuardianAPi which outputs latest news in listview. By parsing Json we are outputting title of the news and storing URLs.    
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/IMG_8611.JPG?raw=true)      
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab3/Documentation/IMG_8610.PNG?raw=true)  

 