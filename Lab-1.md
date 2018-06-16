# CSEE5590/CS490 APS  
## Programming for Web/Cloud/Mobile Applications  

### Lab Assignment 1  
### Course Registration Website
[source](https://github.com/jbvx8/CSEE5590/tree/master/Web/Lab1/Source/Lab1) | [screenshots](https://github.com/jbvx8/CSEE5590/tree/master/Web/Lab1/Documentation)
***

 
**Objective**  

The purpose of this project was to create a Web Application which helps UMKC students to enroll into classes by choosing different level of education (e.g. Undergraduate, Graduate), semester (e.g. Spring, Summer, Fall) and major (e.g. Computer Science, Biology, Math etc.). After selections are made, the list of available classes with information about it will be presented to a student. User will be able to to enroll in class and see number of available seats. Web page needs to be responsive and user friendly which should be achieved by using CSS for styling. HTML, CSS and JavaScript was used to implement application.   

**Features**  
  
Application is for UMKC students who wants to register for a courses. User will be able to see list of available courses during selected semester and major. Information about a class will be presented to user, like name of instructor who is offering a course, prerequisites, timing, description of the course, room where class will take place, number of credit hours also each course will display reviews from students who previously took selected course. Student is able to click on name or image of the course to get more information about course which will also show number of available seats and number of already enrolled students.  In order to register for a class user will have “Enroll” button available and after clicking on it student can see pop up message if enrollment was completed successfully.   
  
**Steps**  

Course registration application takes you to selection page, where user can search for a class. Web page has following filtering options:  
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab0.JPG?raw=true)
1. Course Career
 * undergraduate 
 * graduate
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab1.png?raw=true)
2. Subject
 * Anthropology
 * Biology
 * Computer Science
 * History
 * Mathematics
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab2.png?raw=true)
3. Semester
 * Summer 2018
 * Fall 2018
 * Spring 2019
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab3.png?raw=true)
After required fields are selected and search button is clicked user will be presented with list of available course which will lay under requirements. Each course will have information relevant information such as:

* Name of the course
* Number of the course
* Credit Hours
* Timing
* Room where class will take place
* Instructor name
* Image related to offered course
* Three reviews regarding a course from students

If user wants to change searching criterias Web Application has “New Search” button which will redirect a user to source selection page.

Output example when course career selected as: Undergraduate, Subject: Biology and Semester: 2018 Summer:	

![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab4.JPG?raw=true)

Output example when course career selected as: Undergraduate, Subject: Computer Science and Semester: 2018 Fall:

![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab5.JPG?raw=true)
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab6.JPG?raw=true)
Output example when course career selected as: Graduate, Subject: Mathematics and Semester: 2019 Spring:

![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab7.JPG?raw=true)
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab8.JPG?raw=true)

User can click either on Course number or an image in order to see more information regarding a course which will have information about total and available seats, also number of already enrolled students will be visible for the user. Enroll button is presented as well. If students decides to register for class “Enroll” button needs to be clicked which will output a message saying enrollment was successful and number of seats will be reflected dynamically. 
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab9.JPG?raw=true)

Example of a message which shows us that registration for a course was successfully done:

![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab10.JPG?raw=true)

After getting a message about successful enrollment number of available seats will be changed and enrolled number of students will be updated:
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab11.JPG?raw=true)

If course was selected by mistake or user wants to go back to list of courses - there is a “Back” button available to do that. 

**Code behind**
Assignment implemented using WebStorm IDE version 2018.1.4. We utilized several techniques in order to meet requirements, such as HTML - to define a structure of Web pages, CSS - to present a content of web pages and JavaScript programming language -  to make page interactive. All pages are responsive - pages are automatically resized based on screen size. 

_HTML_

 There are three HTML pages:

1. Index.html
2. Enroll.html
3. Result.html

_Index.html_ pages defines welcome page which give an option to make a selection for course search. Added UMKC logo using `<img>` tag. Defined classes for `<div>` to make content of the page more user friendly. There are three selectors with multiple choice options in them. `<Select>` is bind to a CSS class. “Search” button calls `search()` method on click from JS.    

![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab12.JPG?raw=true)
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab13.JPG?raw=true)
_Result.html_ page shows list of classes which met search criteria. `ReadArray()` method is automatically called on page load which displays results of the page in `<body>`. At the top page shows search terms also there is a `<button>` “New Search” which takes a user to index.html page. 

![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab14.JPG?raw=true)


_Enroll.html_ page displays more information about selected class. `Enroll()` method is called when `<body>` of the page is loaded. Also using defined classes in CSS to make page more user friendly. 

![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/LAB15.JPG?raw=true)


_CSS_
 
_Style.css_ pages defines content of the page. Classes, IDs, header and body’s design is specified in following code. Setting colors, margin values, background color, padding, text - align, border radius and etc. for different sections of the page.   
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab16.JPG?raw=true)    
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab17.JPG?raw=true)  
   
_JAVASCRIPT_

_Script.js_ class helps our application to be interactive. Defining Course function which has following parameters:

* Career
* Subject
* Number
* Name
* Semesters
* Instructor
* Hours
* Description
* Prerequisites
* Times
* Rooms
* Seats
* Reviews
* Logo   

Created several classes and defined parameters by creating new “Course” object.   

![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/Lab18.JPG?raw=true)  

`Search()` method performs a search of a course from a given array by getting career, subject and semester values which were picked by user. String results into “results” variable and saving it by invoking `sessionStorage.SetItem` method. Results are presented in results.html page which is done by redirecting a user from index.html to results.html page using `window.location` method.  
 
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab19.JPG?raw=true)  

`getResults()` function loops through array of courses and returns courses with matching criteria.  
 
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab20.JPG?raw=true)  

`readArray()` function gets all values from array of courses and outputs in into table view. Called when body of html page is loaded.  
 
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab21.JPG?raw=true)  
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/Lab22.JPG?raw=true)  

`gotoenroll()` function is called when Number or Image of a course is selected. Saves course object using `sessionStrorage.setItem` and redirects a user to “enroll.html” page.  
 
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/Lab23.JPG?raw=true)  

`enroll()` function is responsible for outputting information about selected course in a table view and gives an ability to enroll for class. If `Enroll` button is clicked number of enrolled students and number of available seats are reflected dynamically. If registration was successful `alert `is displayed saying that user was enrolled for course.   

![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab24.JPG?raw=true)  
![](https://github.com/jbvx8/CSEE5590/blob/master/Web/Lab1/Documentation/lab25.JPG?raw=true)  


**Configuration**

1. IDE: WebStorm version 2018.1.4.
2. HTML 5
3. CSS 3
4. JavaScript
5. Bootstrap 4.1.1
6. JQuery 3.1.1

**Limitation**

Since we did not have access to Course database, classes were hard-coded with all parameters listed and application does not insert a record into database of university for enrolling a student. It does not have login page, so we are not differentiating users and not using security checks - not performing validation on username and password. 

**References**  

1. https://www.w3schools.com
2. https://umkc.umsystem.edu 
3. http://www.ratemyprofessors.com
4. In class lectures
5. in Class Use cases and ICPs
