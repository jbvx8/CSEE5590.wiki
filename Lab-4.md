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
**1. Barcode Scanner**<br>
The Main Activity opens up with a page for using the Barcode scanner:<br>
<img src="https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab4/Documentation/screen1.jpg?raw=true" width="250" height="auto"> <br><br>

The user can check the boxes to auto focus the camera or use the flash with the camera.  When pressing the Read Barcode button at the bottom, the camera preview and barcode tracker open up.<br>
<img src="https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab4/Documentation/screen2.jpg?raw=true" width="250" height="auto"> <br><br>

A toast at the bottom of the screen (not shown) gives instruction to tap the barcode or pinch to zoom.  After the user taps the barcode, the product results are shown.  Here, I am scanning a bottle of kombucha.<br>
  
**2. Product Description**<br>
<img src="https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab4/Documentation/screen3.jpg?raw=true" width="250" height="auto"> <br><br>

If the user clicks on any of the description text, s/he is brought to the page for the store.  This example is found at target.com, so clicking the text opens a browser window.<br>
<img src="https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab4/Documentation/screen4.jpg?raw=true" width="250" height="auto"> <br><br>

If the user clicks the “Add to Shopping List” button on the product info page, the product is added to the shopping list database and the user is brought to the shopping list screen.<br>


**3. Firebase Database**  
When user click on “Add to shopping list” button product gets added to Firebase realtime database user “product”, by passing Json object to database. First we establish connection with database and then call function to find “products” database where object can be added.  
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab4/Documentation/g1.JPG?raw=true)  
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab4/Documentation/g2.JPG?raw=true)  
**4. Shopping List**  
Shopping list shows all items in database but reading all items from it and list is outputted in listview by using adapter. User can delete item from shopping list by long tapping on product name, item will be removed from shopping list and database.   
![](https://github.com/jbvx8/CSEE5590/blob/master/Mobile/Lab4/Documentation/IMG_8745.PNG?raw=true)    

