# CSEE5590/CS490 APS  
## Programming for Web/Cloud/Mobile Applications  

### Lab Assignment 4
[source](https://github.com/jbvx8/CSEE5590/tree/master/Mobile/Lab4/Source) | [documentation](https://github.com/jbvx8/CSEE5590/tree/master/Mobile/Lab4/Documentation)
### Shopping List  

**Objective**  
The purpose of this project was to create a Shopping List mobile application which scans barcode of the product and finds it in stores. If product is found product description will be shown to the user, so user can add item to shopping list, by adding it to Firebase database. <br>  
**Features**  
 Application has main page from where user can open barcode scanner by clicking on Scan button. When product’s barcode is scanned application make an API call to find the product by UPC number, if product is found user will be presented with product details, such as: image, description and link to the store. From there user can add item to shopping list by clicking Add to shopping list button, which stores data to Firebase database and outputs shopping list in listview by getting all products from database. User can delete product from shopping list by long tapping on item list.<br><br>
This project meets the requirements of the assignment:
1. Storage: Firebase storage for the shopping list
2. Service: Android device’s camera for barcode scanning
3.  API: Google Mobile Vision Barcode API and Semantics3 Product UPC API
4. Grid Layout: MainActivity and ProductsActivity have Grid Layout
5. Good UI/UX: buttons and control flow easy to read and makes sense.
<br>
  
**Steps**<br>
**1. Barcode Scanner**  
**2. Product Description**  
**3. Firebase Database**  
When user click on “Add to shopping list” button product gets added to Firebase realtime database user “product”, by passing Json object to database. First we establish connection with database and then call function to find “products” database where object can be added.  
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab4/Documentation/g1.JPG?raw=true)  
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab4/Documentation/g2.JPG?raw=true)  
**4. Shopping List**  
Shopping list shows all items in database but reading all items from it and list is outputted in listview by using adapter. User can delete item from shopping list by long tapping on product name, item will be removed from shopping list and database.   

**Code behind**  
**3.Firebase Database**  
First we have to register out application (“package name”) in Firebase database and create realtime database. From our application we establish connection with database first and then get reference of database by name, in our case “products”. We implemented function which will add object to database, read from database and delete object from database.  
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab4/Documentation/g3.JPG?raw=true)  
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab4/Documentation/g4.JPG?raw=true)  
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab4/Documentation/g5.JPG?raw=true)  


**4.Shopping List**  
Shopping list is implemented using ArrayAdapter which output data in listview. List items are populated by reading Firebase database. Item can be deleted from shopping list and database by long tapping on it.   
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab4/Documentation/g6.JPG?raw=true)  
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab4/Documentation/g7.JPG?raw=true)  
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab4/Documentation/g8.JPG?raw=true)


**Configuration**      
1. Android Studio  
2. FireBase database   

**Limitations**   
Our application uses Firebase realtime database which might cause deadlock if multiple users try to make changes in database at the same time.   
 
**References**  
1. https://console.firebase.google.com    
2. In Class lectures and use cases  


