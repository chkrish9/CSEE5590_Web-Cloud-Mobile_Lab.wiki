# Lab - 1 : Online website design using Bootstrap, jQuery and javascript.

**Name :** Murali Krishna Sai Chukka.

**Class Id :** 05

**Partner Name :** Venkatesh Ponduri.

**Partner Class Id :** 23

## Objective :  

To design a responsive online shopping website using bootstrap, jQuery and JavaScript.

## Approach : 

For online shopping website, we need so much data like images, product names, product description, and product cost. For this, we collect some data from Amazon (data like images, product details etc.,). After that, we need to store this information. we used local storage on the client side and load that data when home page load. We used same local storage while registration and selected items etc., We used bootstrap for responsive web design.

## Modules List : 

1. Home Page. 

2. Products page. 

3. Item Page.

4. Transaction page.

5. Orders page.

6. Profile page. 
 
## Demo : 

https://youtu.be/o5hTRqpOop8

## Source code : 

https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/tree/master/Lab_1

## Screenshots :

### Web Pages : 

**1. Homepage before login** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/1.home_page_without_login.PNG "Home page before login")

**2. Login Page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/2.login_page.PNG "Login Page")

**3. Registration Page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/3.register_page.PNG "Registration Page")

**4. Registration Page with error message** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/4.register_page_with_error.PNG "Registration Page with error message")

**5. Login Page with error message** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/5.login_page_with_error.PNG "Login Page with error message")

**6. Home Page after login** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/6.home_page_after_login.PNG "Home Page after login")

**7. Product page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/7.products_page.PNG "Product page")

**8. Item page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/8.selected_item_page.PNG "Item page")

**9. Transaction page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/9.transaction_page.PNG "Transaction page")

**10. Order page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/10.orders_page.PNG "Order page")

**11. Profile page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/web_pages/11.profile_page.PNG "Profile page")

### Mobile page : 

**1. Mobile Home page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/1.mobile_home_page.PNG "Mobile Home page")

**2. Mobile Login page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/2.mobile_login_page.PNG "Mobile Login page")

**3. Mobile Registration page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/3.mobile_register_page.PNG "Mobile Registration page")

**4. Mobile Registration page with error** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/4.mobile_register_page_with_error.PNG "Mobile Registration page with error")

**5. Mobile Login page with error** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/5.mobile_login_with_error.PNG "Mobile Login page with error")

**6. Mobile Home page after login** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/6.mobile_home_after_login.PNG "Mobile Home page after login")

**7. Mobile Products page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/7.mobile_products_page.PNG "Mobile Products page")

**8. Mobile Selected Item page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/9.mobile_item_detail_page.PNG "Mobile Selected Item page")

**9. Mobile Transaction page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/10.mobile_transaction_page.PNG "Mobile Transaction page")

**10. Mobile Order page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/11.mobile_order_page.PNG "Mobile Order page")

**11. Mobile Profile page** 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/mobile_pages/12.mobile_profile_page.PNG "Mobile Profile page")

## Code Explanation : 

**1. Home Page**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/code/1.Home_Html_Code.PNG "Home page Html")

* We have two menus one for web and other for mobile. If you observe the mobile home don't have a search bar on the top only the menu will display in the collapsed form. We used **"hidden-sm hidden-xs"** bootstrap classes to hide menu in mobile and table.**"hidden-md hidden-lg"** bootstrap classes to hide menu in desktop and TV.
 
* After the menu, we used a **bootstrap image carousel**. We used three images in the carousel.

* After that, we used the **bootstrap panel and thumbnail** to display today's deals.

* After today's deal panel, we kept footer where we are displaying the social websites and address.

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/code/2.Home_Js_Code.PNG "Home page Js")

In the home.js, we are doing the following operation.

* Loading the Initial data by using **loadInitialData()** function.

* Checking whether the user logged in or not by using **if(localStorage.getItem("loggedInUser") !== null)**.

* When user logging in, we are checking the user exists or not. If the user exists then we are storing the user in the local storage with key name **loggedInUser** else we are throwing an error.

* When user registering, we are check all details or not and password matches or not.

* When the user clicks on any product category like Phones, Mobile etc., we are storing the selected category in local storage with key **selectedCatName** and navigating the page to products page.

* When the user clicks on logout, we are clearing the local storage key **loggedInUser**.

**2. Products Page**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/code/3.Products_Html_code.PNG "Products code Html")

* In the products page, we divide the container into 2 columns (**col-sm-2 and col-sm-10**). One for displaying the price range and sorting dropdown and other to display products of the selected category.

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/code/4.Product_Js_Code.PNG "Products code Js")

* On loading of the products page we are getting the selected category name from local storage and then, getting all products of that category by using the function **"getProductsByCatName(itemCat)"**. 

* When the user selects the product then we are storing the selected product in local storage with key **selectedProduct** and then navigating the user to the item.html page.

**3. Item Page**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/code/5.Item_Html_Code.PNG "Item code Html")

* In Item Page, the container is divided into 2 equal columns (**col-sm-6 and col-sm-6**). In one column we are displaying the image of the selected product and other we are displaying the product name, price, and description. In addition to that, we create a Buy button with a bootstrap class **"btn-success"**. 

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/code/6.Item_Js_Code.PNG "Item code Js")

* On Page load, we are getting the selected product from local storage and pass the value into **"getItemDetails(item)"** method to get the details of the product.
* When the user clicks on the buy button, we are navigating to the transaction.html page. 

**4. Transaction Page**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/code/7.Transaction_Html_Code.PNG "Transaction code Html")

* In Transaction page, we created two bootstrap panels. One to display order details and other for Payment options.

* The User can check the details of the order and pay amount via cash on delivery or Paypal.

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/code/8.Transaction_Js_Code.PNG "Transaction code Js")

* On Page load, we are getting the product details from local storage and pass the value to the **"FillOrderDetails(selectedItem)"** function. 

* Once the user clicks on pay button, we are creating the order number and navigate to the order page.

**5. Order Page**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/code/9.Order_Html_Code.PNG "Order code Html")

* In the order page, we are creating the bootstrap panel with all order details.

* We are displaying the order id in the panel header and other details in panel body.

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/code/10.Order_Js_Code.PNG "Order code Js")

* On Page load, we get the logged in user from the local storage and pass the user to **"loadOrders(user)"** function to get all order details.

* On we got the order details we are creating the panel with them.

**6. Profile Page**

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/code/11.Profile_Html_Code.PNG "Profile code Html")

* In the Profile page, we are displaying the logged in user details. 

* He can able change his name, email, phone number, and password.

* We added save button in the end.

![alt text](https://github.com/chkrish9/CSEE5590_Web-Cloud-Mobile_Lab/blob/master/Lab_1/documentation/code/12.Profile_Js_Code.PNG "Profile code Js")

* On Page load, we are getting the user data from load storage and pass user to **"loadUser(user)"** function.

* This function will populate the user details.


 ***

<h2 align="center">Thank you</h2>

  
